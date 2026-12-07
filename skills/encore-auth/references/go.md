# Authentication in Go

```go
import (
	"sdk.encore.dev/v2/gateway"
	"sdk.encore.dev/v2/reqctx"
	"sdk.encore.dev/v2/secrets"
)
```

Middleware fields, matchers and the `*gateway.Request` API are in `encore-gateway`.

## Gateway service

```go
// edge/main.go
package main

import (
	"context"
	"log"
	"net/http"
	"strings"

	"sdk.encore.dev/v2/gateway"
	"sdk.encore.dev/v2/reqctx"
)

type User struct {
	ID    string `json:"id"`
	Email string `json:"email"`
}

var CurrentUser = reqctx.NewField[User]("user", reqctx.FieldConfig{PubSub: true, Trace: true})

var auth = &gateway.Middleware{
	Name:  "auth",
	Match: gateway.AnyOf(gateway.PathPrefix("/orders"), gateway.PathPrefix("/admin")),
	OnRequest: func(ctx context.Context, req *gateway.Request) error {
		token, ok := strings.CutPrefix(req.Header("Authorization"), "Bearer ")
		if !ok {
			return gateway.Reject(gateway.Unauthenticated, "missing token")
		}
		user, err := verifyToken(ctx, strings.TrimSpace(token))
		if err != nil {
			return gateway.Reject(gateway.Unauthenticated, "invalid token")
		}
		req.DelHeader("Authorization") // services see the user, not the token
		return gateway.Set(req, CurrentUser, user)
	},
}

var adminOnly = &gateway.Middleware{
	Name:  "admin-only",
	Match: gateway.PathPrefix("/admin"),
	OnRequest: func(ctx context.Context, req *gateway.Request) error {
		user, ok := gateway.Get(req, CurrentUser)
		if !ok || !isAdmin(ctx, user.ID) { // a lookup in the gateway's own store
			return gateway.Reject(gateway.PermissionDenied, "admins only")
		}
		return nil
	},
}

func main() {
	if err := gateway.Serve(auth, adminOnly); err != nil { // OnRequest runs in this order
		log.Fatal(err)
	}
}
```

Return `nil` to forward the request. Any error other than a `Reject` or `Respond`, a panic or a timeout follows `OnError`; leave it at the default, `gateway.FailClosed`. `gateway.Set` returns an error past the size limits: return it, so the request fails closed.

## Providers

`verifyToken` returns the user, or an error for any token it can't verify.

**Any JWT issuer (Auth0, Okta, Cognito, WorkOS)** with [`go-oidc`](https://github.com/coreos/go-oidc). `Verify` checks the signature against the issuer's JWKS (cached, refetched for an unknown key id), the issuer, the audience (`ClientID`) and expiry:

```go
import "github.com/coreos/go-oidc/v3/oidc"

const issuer = "https://example.us.auth0.com/"

var verifier = oidc.NewVerifier(
	issuer,
	oidc.NewRemoteKeySet(context.Background(), issuer+".well-known/jwks.json"),
	&oidc.Config{ClientID: "https://api.example.com"}, // the API's audience
)

func verifyToken(ctx context.Context, raw string) (User, error) {
	tok, err := verifier.Verify(ctx, raw)
	if err != nil {
		return User{}, err
	}
	var claims struct {
		Email string `json:"email"`
	}
	if err := tok.Claims(&claims); err != nil {
		return User{}, err
	}
	return User{ID: tok.Subject, Email: claims.Email}, nil
}
```

`github.com/MicahParks/keyfunc` with `golang-jwt` does the same.

**Firebase Authentication:** the Admin SDK (`firebase.google.com/go/v4`) has `VerifyIDToken`. Keep the service-account JSON in a secret: `var firebaseKey = secrets.New[string]("FirebaseServiceAccount")`.

**Clerk:** its session tokens are JWTs signed with keys from your Clerk instance's JWKS. Use Clerk's Go SDK, or the JWKS recipe with the Clerk issuer, and check the `azp` claim against your frontend origins.

**Session cookies.** `lookupSession` reads a database or Redis the gateway can reach (`encore-database`, `encore-redis`), or calls the service that owns the sessions:

```go
var session = &gateway.Middleware{
	Name:  "session",
	Match: gateway.PathPrefix("/app"),
	OnRequest: func(ctx context.Context, req *gateway.Request) error {
		id, ok := req.Cookie("session")
		if !ok {
			return gateway.Respond(http.StatusFound, http.Header{"Location": {"/signin"}}, nil)
		}
		user, err := lookupSession(ctx, id)
		if err != nil {
			return gateway.Respond(http.StatusFound, http.Header{"Location": {"/signin"}}, nil)
		}
		if req.Method != http.MethodGet && req.Header("X-Requested-With") != "fetch" {
			return gateway.Reject(gateway.PermissionDenied, "missing CSRF header")
		}
		return gateway.Set(req, CurrentUser, user)
	},
}
```

## Read the user in a service

```go
// billing/main.go
type User struct {
	ID    string `json:"id"`
	Email string `json:"email"`
}

var currentUser = reqctx.Named[User]("user") // same JSON shape as the declaration

func main() {
	mux := http.NewServeMux()
	mux.HandleFunc("GET /invoices", func(w http.ResponseWriter, r *http.Request) {
		user, ok := currentUser.Get(r.Context())
		if !ok {
			http.Error(w, "unauthenticated", http.StatusUnauthorized)
			return
		}
		json.NewEncoder(w).Encode(map[string]string{"owner": user.ID})
	})
	encore.Run(mux)
}
```

Fields reach `r.Context()` under `encore.Run`, `tracing.Middleware` or `reqctx.Handler` (`encore-service`). `Get` returns `false` when the field is unset or doesn't decode as `User`.

Act as a user, or clear it, for the calls made with a context: `ctx = currentUser.With(ctx, User{ID: "system"})`, `ctx = currentUser.Without(ctx)`. `With` panics past the size limits.

## Tests

In a system test suite (a package with `encore.systest.json`):

```go
func TestOrdersRequiresToken(t *testing.T) {
	ctx := encoretest.Begin(t)
	req, err := http.NewRequestWithContext(ctx, "GET", system.URL(ctx, "edge")+"/orders", nil)
	if err != nil {
		t.Fatal(err)
	}
	req.Header = system.Headers(ctx)
	// For the signed-in case: req.Header.Set("Authorization", "Bearer "+testToken)
	resp, err := http.DefaultClient.Do(req)
	if err != nil {
		t.Fatal(err)
	}
	if resp.StatusCode != http.StatusUnauthorized {
		t.Fatalf("status = %d, want 401", resp.StatusCode)
	}
}

func TestBillingListsCallersInvoices(t *testing.T) {
	ctx := currentUser.With(encoretest.Begin(t), User{ID: "grace", Email: "grace@example.com"})
	resp, err := services.NewClient("billing").Get(ctx, "/invoices")
	if err != nil {
		t.Fatal(err)
	}
	defer resp.Body.Close()
	// decode and check owner == "grace"
}
```

Imports: `sdk.encore.dev/v2/encoretest`, `sdk.encore.dev/v2/encoretest/system`, `sdk.encore.dev/v2/services`. In a service's own tests, pass `currentUser.With(encoretest.Begin(t), user)` to the code under test.

## Gotchas

- The gateway service declares no `api` and no cron jobs (ENC0042).
- Declare the field with `NewField` once in the app. Use `Named` everywhere else, in any language.
- Never set `Trace: true` on a field that holds a token.
- Pass the hook's `ctx` to network calls in `OnRequest`: it ends when the hook times out.
