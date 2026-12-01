# APIs in Go

```go
import (
	encore "sdk.encore.dev/v2"
	"sdk.encore.dev/v2/services"
)
```

A Go service serves its API with `net/http` or the app's router, passed to `encore.Run` (see `encore-service`). The specs in `encore.service.json` describe what that router serves. Nothing in Go code declares a route to Encore.

## HTTP passthrough

The gateway forwards the request path unchanged, prefix included. Register the full path:

```go
// encore.service.json: "specs": [{ "type": "http", "prefix": "/web" }]
func main() {
	mux := http.NewServeMux()
	mux.HandleFunc("GET /web/{$}", index)
	mux.Handle("GET /web/static/", http.StripPrefix("/web/static/", http.FileServer(http.Dir("static"))))
	encore.Run(mux)
}
```

## OpenAPI

Implement each operation as a handler at the spec's path. The `operationId` names the endpoint in traces and in generated clients (`getProduct` becomes `GetProduct`). Map errors to status codes yourself:

```go
var db = postgres.NewDatabase("catalog", postgres.DatabaseConfig{Migrations: "./migrations"})

func main() {
	mux := http.NewServeMux()
	mux.HandleFunc("GET /products/{id}", getProduct)  // operationId: getProduct
	mux.HandleFunc("POST /products", createProduct)   // operationId: createProduct
	mux.HandleFunc("POST /internal/reindex", reindex) // not in api.expose: internal
	encore.Run(mux)
}

func getProduct(w http.ResponseWriter, r *http.Request) {
	var p Product
	err := db.QueryRow(r.Context(), "SELECT id, name FROM products WHERE id = $1", r.PathValue("id")).Scan(&p.ID, &p.Name)
	switch {
	case errors.Is(err, postgres.ErrNoRows):
		writeError(w, http.StatusNotFound, "not_found", "no such product")
		return
	case err != nil:
		writeError(w, http.StatusInternalServerError, "internal", "internal error")
		return
	}
	writeJSON(w, http.StatusOK, p)
}

func createProduct(w http.ResponseWriter, r *http.Request) {
	var p Product
	dec := json.NewDecoder(http.MaxBytesReader(w, r.Body, 1<<20))
	dec.DisallowUnknownFields()
	if err := dec.Decode(&p); err != nil || p.ID == "" || p.Name == "" {
		writeError(w, http.StatusBadRequest, "invalid_argument", "id and name are required")
		return
	}
	_, err := db.Exec(r.Context(), "INSERT INTO products (id, name) VALUES ($1, $2)", p.ID, p.Name)
	if postgres.ErrCode(err) == sqlerr.UniqueViolation {
		writeError(w, http.StatusConflict, "already_exists", "product exists")
		return
	} else if err != nil {
		writeError(w, http.StatusInternalServerError, "internal", "internal error")
		return
	}
	writeJSON(w, http.StatusCreated, p)
}
```

Decoding into a struct checks types, not values. Check required fields and ranges in the handler or with a validation library.

## gRPC and GraphQL

`encore.Run` serves HTTP/1.1 and unencrypted HTTP/2 (h2c), so pass it any `http.Handler` that speaks gRPC, such as a connect-go handler. Generate server code from the same `.proto` files the spec points at. Mount a GraphQL handler at the spec's `path` (default `/graphql`).

## Generated typed clients

List the target in `"clients"`. Encore writes one package per API to `<service dir>/encore_gen/clients/<service><api>` (for example `catalogopenapi`, `cataloggrpc`). Import it by module path. Each operation is a package-level function taking `ctx`, an input pointer and `services.CallOption`s:

```go
import (
	"example.com/shop/orders/encore_gen/clients/catalogopenapi"
	"sdk.encore.dev/v2/services"
)

func loadUser(ctx context.Context, id int64) (*catalogopenapi.User, error) {
	user, err := catalogopenapi.GetUser(ctx, &catalogopenapi.GetUserInput{ID: id},
		services.WithTimeout(2*time.Second))
	switch services.Code(err) {
	case services.OK:
		return user, nil
	case services.NotFound:
		return nil, ErrNoUser
	default:
		return nil, err
	}
}
```

- Failed calls return `*services.CallError` (`Code`, `Message`, `Status`, `Err`; `GraphQLErrors` and gRPC `Details`). Read the code with `services.Code(err)`.
- `services.UnlessNotFound(catalogopenapi.GetUser(ctx, in))` turns a NotFound into a zero value and `nil` error.
- Per-call options: `services.WithHeader(name, value)` and `services.WithTimeout(d)`.
- Shared settings: `&catalogopenapi.Client{Timeout: 10 * time.Second}` (fields `BaseURL`, `Timeout`, `Header`, `Transport`) and call its methods. Setting `BaseURL` skips discovery, which helps mocks in tests.
- gRPC clients are values per gRPC service: `cataloggrpc.ProductService.GetProduct(ctx, &shopv1.GetProductRequest{...})`. Messages are protobuf-go types under `encore_gen/protos/<proto package path>`.
- Regenerate with `encore gen clients`. Don't edit `encore_gen/`.

Translate a `CallError` before returning it to your own caller. Its code describes the upstream call, not your endpoint.

## Receiving webhooks

Read the raw body once, verify the signature over those exact bytes, then parse:

```go
// GitHub webhook secret, set in the repository's webhook settings.
var githubSecret = secrets.New[string]("GitHubWebhookSecret")

func githubHook(w http.ResponseWriter, r *http.Request) {
	body, err := io.ReadAll(http.MaxBytesReader(w, r.Body, 1<<20))
	if err != nil {
		http.Error(w, "cannot read body", http.StatusBadRequest)
		return
	}
	sig, ok := strings.CutPrefix(r.Header.Get("X-Hub-Signature-256"), "sha256=")
	want, err := hex.DecodeString(sig)
	if !ok || err != nil {
		http.Error(w, "bad signature", http.StatusUnauthorized)
		return
	}
	mac := hmac.New(sha256.New, []byte(githubSecret.Value()))
	mac.Write(body)
	if !hmac.Equal(want, mac.Sum(nil)) {
		http.Error(w, "bad signature", http.StatusUnauthorized)
		return
	}
	// Parse body here, from the verified bytes.
	w.WriteHeader(http.StatusNoContent)
}
```

Expose the webhook path on a gateway, and publish to a topic if the work is slow, so the sender gets a quick 2xx.

## Gotchas

- Bind only through `encore.Run`/`encore.Serve` or `ENCORE_LISTEN_ADDR`. A hardcoded port is unreachable.
- Compare signatures with `hmac.Equal`, never `==` or `bytes.Equal`.
- Locally, an unset secret's `Value()` is `""`, so every signature check fails until you set it. In deployed environments, `Value()` panics when the secret is unset.
- With a router other than `ServeMux`, call `tracing.SetRoute` with the route template so spans aren't all named after the method.
- Encore's API framework (`framework.encore.dev/v2`, `"type": "encore-api"`, `//encore:api` methods) exists for Go but is not in the public docs yet. Prefer the app's own framework for new code. See `encore-migrate` for v1 code.
