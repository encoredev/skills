# Gateways and Request Context in Go

```go
import (
	"sdk.encore.dev/v2/gateway"
	"sdk.encore.dev/v2/reqctx"
)
```

## Service-hosted gateway

Add `"gateway": {}` (with any `expose`, `cors`, `csrf`, `paths` or `tags`) to the service's `encore.service.json`. Its `main` passes the middleware to `gateway.Serve` and serves nothing else:

```go
func main() {
	if err := gateway.Serve(authenticate, requireLogin, limit, meter); err != nil {
		log.Fatal(err)
	}
}
```

`gateway.Serve` starts the runtime, logging and subscriptions as `encore.Start()` does (but registers no OpenTelemetry globals), runs until shutdown, drains in-flight requests and pending `OnComplete` hooks, and returns `nil`, `shutdown.ErrTimeout` or `shutdown.ErrFailed`. Encore adds the `encore_gateway` build tag itself when the manifest has `gateway`.

## Declare a Request Context field

Declare each field once, at package scope, in a package both the gateway and the services import:

```go
package auth

import "sdk.encore.dev/v2/reqctx"

type User struct {
	ID   string `json:"id"`
	Plan string `json:"plan"`
}

// CurrentUser is the authenticated user, set by the edge gateway.
var CurrentUser = reqctx.NewField[User]("user", reqctx.FieldConfig{PubSub: true})
```

`FieldConfig` takes `PubSub` (carry the field on messages published while it is set), `Trace` (record `encore.ctx.<name>` on spans) and `Tags`. Set them as literals.

## Authentication middleware

```go
var authenticate = &gateway.Middleware{
	Name: "authenticate",
	Match: gateway.All(
		gateway.PathPrefix("/api"),
		gateway.Not(gateway.PathPrefix("/api/public")),
	),
	OnRequest: func(ctx context.Context, req *gateway.Request) error {
		token, ok := strings.CutPrefix(req.Header("Authorization"), "Bearer ")
		if !ok {
			return gateway.Reject(gateway.Unauthenticated, "missing bearer token")
		}
		user, err := verify(ctx, token)
		if err != nil {
			return gateway.Reject(gateway.Unauthenticated, "invalid token")
		}
		req.SetAttributes(attribute.String("user.id", user.ID))
		return gateway.Set(req, auth.CurrentUser, user)
	},
}
```

`OnRequest` returns `nil` to forward the request, or a rejection to answer it:

- `gateway.Reject(code, msg)`: an Encore JSON error with the status for `code` (`Unauthenticated` 401, `PermissionDenied` 403, `ResourceExhausted` 429, ...). Add headers with `.WithHeader(name, value)`.
- `gateway.Respond(status, header, body)`: any response, such as a redirect.

Any other error, a panic or a timeout follows `OnError`: `gateway.FailClosed` (default, 500 or 503) or `gateway.FailOpen` (forward unchanged).

```go
var requireLogin = &gateway.Middleware{
	Name:  "require-login",
	Match: gateway.All(gateway.PathPrefix("/app"), gateway.Cookie("session", gateway.Absent())),
	OnRequest: func(ctx context.Context, req *gateway.Request) error {
		return gateway.Respond(http.StatusFound, http.Header{"Location": {"/login"}}, nil)
	},
}

var limit = &gateway.Middleware{
	Name:    "rate-limit",
	OnError: gateway.FailOpen,
	OnRequest: func(ctx context.Context, req *gateway.Request) error {
		user, _ := gateway.Get(req, auth.CurrentUser) // set by an earlier middleware
		if !allow(ctx, user.ID) {
			return gateway.Reject(gateway.ResourceExhausted, "too many requests").WithHeader("Retry-After", "10")
		}
		return nil
	},
}

var meter = &gateway.Middleware{
	Name: "meter",
	OnResponse: func(ctx context.Context, req *gateway.Request, resp *gateway.Response) {
		resp.SetHeader("X-Served-By", "edge")
	},
	OnComplete: func(ctx context.Context, done *gateway.Completed) {
		user, _ := gateway.Get(done.Request, auth.CurrentUser)
		slog.InfoContext(ctx, "request done", "user", user.ID, "route", done.Request.Route,
			"status", done.Status, "rejected_by", done.RejectedBy, "duration", done.Duration)
	},
}
```

## Middleware reference

- Hooks: `OnRequest`, `OnRequestBody`, `OnResponse`, `OnResponseBody`, `OnComplete`. Set only the ones you need.
- `Name`: kebab-case, unique in the gateway. `Timeout`: bounds `OnRequest` and `OnResponse` (default 5s).
- `Match` builders: `Path`, `PathPrefix`, `PathGlob`, `Route(method, template)`, `Method` (`"GET"` also matches HEAD), `Service`, `Header`/`Query`/`Cookie` with `Present`, `Absent`, `Equals`, `Prefix`, `OneOf`, `Regexp`; combine with `All`, `AnyOf`, `Not`. The zero `Matcher` matches everything.
- `*gateway.Request`: `Method`, `Host`, `Path`, `Service`, `Route`, `Header`, `HeaderValues`, `Query`, `Cookie`, `PathParam`, `ClientIP`, `SetHeader`/`AddHeader`/`DelHeader`, `SetAttributes`, `Skip(hooks)`, `SetState`/`State`.
- Mutations (headers, `gateway.Set`, attributes, `Skip`) work only in `OnRequest`. Setting `x-encore-*`, trace, CORS or framing headers panics.

## Read fields in a service

```go
// The field the edge gateway declares, referenced by name.
var currentUser = reqctx.Named[User]("user")

func listOrders(w http.ResponseWriter, r *http.Request) {
	user, ok := currentUser.Get(r.Context())
	if !ok {
		http.Error(w, "unauthenticated", http.StatusUnauthorized)
		return
	}
	// ...
}
```

Import the declaring package and use `auth.CurrentUser`, or reference the field by name with `reqctx.Named[T]("user")` (works across languages). `Get` returns a fresh copy and `false` when the field is unset or doesn't decode as `T`.

Set or clear a field for the calls a service makes: `ctx = tenant.With(ctx, "acme")`, `ctx = currentUser.Without(ctx)`. `With` panics past the size limits.

Fields reach `r.Context()` when the handler runs under `encore.Run` or `tracing.Middleware`, or under `otelhttp` with `tracing.Propagator()`. Otherwise wrap the handler with `reqctx.Handler(h)` or call `reqctx.Extract(ctx, r.Header)`. Outgoing calls carry them through `clients.NewServiceClient`, generated clients and `clients.Transport` (`sdk.encore.dev/v2/clients`).

## Gotchas

- A gateway service declares no `api` of its own and no cron jobs (ENC0042). Put the endpoints in another service and route them with the gateway's `expose`.
- Declare the field name as a kebab-case string literal at package scope. Use `NewField` once per app; use `Named` everywhere else.
- Middleware sees only public requests routed by the gateway. Service-to-service calls and Pub/Sub deliveries skip it, so services that need the user must still check `Get`'s `ok`.
- Never set `Trace: true` on a field that holds secrets or tokens.
- `Request.SetAttributes` takes `go.opentelemetry.io/otel/attribute` values.
