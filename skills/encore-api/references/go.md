# APIs in Go

```go
import (
	encore "sdk.encore.dev/v2"
	"sdk.encore.dev/v2/services"
)
```

A Go service serves its API with `net/http` or the app's router, passed to `encore.Run` (see `encore-service`). The specs in `encore.service.json` describe what that router serves. Only a service with `"type": "encore-api"` declares its routes in Go (see the last section).

## HTTP passthrough

The gateway forwards the request path unchanged, prefix included. Register the full path:

```go
// encore.service.json: "specs": [{ "type": "http", "prefix": "/web" }]
func main() {
	mux := http.NewServeMux()
	mux.HandleFunc("GET /web/{$}", index)
	mux.Handle("GET /web/static/", http.StripPrefix("/web/static/", http.FileServer(http.Dir("static"))))
	if err := encore.Run(mux); err != nil {
		log.Fatal(err)
	}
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
	if err := encore.Run(mux); err != nil {
		log.Fatal(err)
	}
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

- Bind only through `encore.Run` or `encore.ListenAddr()`. A hardcoded port is unreachable.
- Compare signatures with `hmac.Equal`, never `==` or `bytes.Equal`.
- Locally, an unset secret's `Value()` is `""`, so every signature check fails until you set it. In deployed environments, `Value()` panics when the secret is unset.
- With a router other than `ServeMux`, call `tracing.SetRoute` with the route template so spans aren't all named after the method.

## The API framework (`"type": "encore-api"`)

A service whose manifest sets `"type": "encore-api"` declares typed endpoints with `framework.encore.dev/v2/api` (`go get framework.encore.dev/v2`). Declare exactly one package-level `api.Service[S]` (or `api.Stateless`) anywhere in the service directory, bind it in the service's own `main`, and pass the `*api.Server` to `encore.Run`:

```go
type Service struct{ store Store }

var API = api.Service[*Service]{
	Expose: []string{"api"},
	Routes: api.Routes[*Service]{
		"GET /users/{id}":           {Tags: api.Tags{"access": "public"}, Handle: api.Handler((*Service).Get)},
		"POST /users":               {BodyLimit: 64 * api.KiB, Handle: api.Handler((*Service).Create)},
		"POST /webhooks/{provider}": {Handle: api.Raw((*Service).Webhook)}, // raw: no body limit
	},
	Groups: api.Groups[*Service]{
		"/admin": {Expose: []string{"admin"}, Tags: api.Tags{"access": "admin"}, Routes: adminRoutes},
	},
}

type GetParams struct {
	ID     int64  `path:"id"`
	Locale string `header:"Accept-Language"`
	Fields []string // untagged: query on GET/HEAD/DELETE, JSON body otherwise
}

func (p *GetParams) Validate() error { // optional; runs before the handler
	if p.ID <= 0 {
		return &errs.Error{Code: errs.InvalidArgument, Message: "bad id"}
	}
	return nil
}

func (s *Service) Get(ctx context.Context, p *GetParams) (*User, error) { return s.store.Find(ctx, p.ID) }

func main() {
	if err := encore.Run(API.Bind(&Service{store: newStore()})); err != nil {
		log.Fatal(err)
	}
}
```

- Route keys are `"METHOD /path"`, `"M1,M2 /path"` or `"/path"`; `{name}` binds a `path:"name"` field and a final `{*name}` takes the rest. Request fields also take `query`, `header` and `cookie` tags; response fields take `header`, `cookie` and `encore:"httpstatus"`, and the rest is the JSON body.
- Adapters: `api.Handler`, `api.NoReq`, `api.NoResp`, `api.Void`, `api.Raw` and `api.HandleStream{In,Out,InOut}*` (WebSocket); `api.Func*` for `api.Stateless`, bound with `API.Bind()`. Mount a subpackage's `api.Group[C]` with `api.Sub`.
- `Expose`, `Tags` (key-value, read by policies and middleware), `Sensitive`, `BodyLimit` (default 2 MiB, `api.NoBodyLimit` for none; not on raw or stream routes) and `Use` inherit from service to group to route; a route's `Expose: []string{}` makes it internal. `api.expose` rules in the manifest still apply. Mark one field sensitive with `encore:"sensitive"`.
- Return `*errs.Error` from `framework.encore.dev/v2/errs`. Other errors become `500 internal`, apart from those `errs.Code` maps (`sql.ErrNoRows`, SQLSTATE, context errors).
- Middleware: `srv.Use(mw)` for every request, `srv.UseFor(api.Tag("access", "admin"), mw)` for matching endpoints (`api.Exposed`, `api.Gateway`, `api.HasTag`, `api.And`/`Or`/`Not`), `api.EndpointFromContext(ctx)` for the matched endpoint's tags.
- `API.Bind` returns an `*api.Server`, an `http.Handler`, so tests use `httptest.NewServer(API.Bind(svc))` or call the methods directly; `framework.encore.dev/v2/api/apitest` makes in-memory streams. Don't wrap the server in `otelhttp`.
- `//encore:api` directives are Encore v1, and the parser rejects them here; see `encore-migrate`.
