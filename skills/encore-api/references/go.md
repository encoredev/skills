# APIs in Go

```go
import (
	encore "sdk.encore.dev/v2"
	"sdk.encore.dev/v2/clients"
)
```

A Go service serves its API with `net/http` or the app's router, passed to `encore.Run` (see `encore-service`). The specs in `encore.service.json` describe what that router serves. With `"type": "encore-api"`, an `api.Service` tree declares the endpoints instead (see "Encore's API framework" below).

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

## Encore's API framework

Set `"type": "encore-api"` in `encore.service.json` and add the module with `go get framework.encore.dev/v2`. Declare exactly one package-level `api.Service[S]` (or `api.Stateless`) anywhere in the service's directory, bind it in `main`, and pass the server to `encore.Run`:

```go
import (
	"framework.encore.dev/v2/api"
	"framework.encore.dev/v2/errs"
)

type Service struct{ db postgres.DatabaseRef } // a *postgres.Database can't be stored (ENC0034)

var API = api.Service[*Service]{
	Routes: api.Routes[*Service]{
		"GET /users/{id}":           {Expose: []string{"api"}, Tags: api.Tags{"access": "public"}, Handle: api.Handler((*Service).Get)},
		"POST /users":               {Expose: []string{"api"}, Handle: api.Handler((*Service).Create)},
		"POST /webhooks/{provider}": {Expose: []string{"api"}, BodyLimit: 10 * api.MiB, Handle: api.Raw((*Service).Webhook)},
	},
}

type GetParams struct {
	ID int64 `path:"id"`
}

type CreateParams struct {
	Name string `json:"name"`
}

// Validate runs after the request is decoded, before Create.
func (p *CreateParams) Validate() error {
	if p.Name == "" {
		return &errs.Error{Code: errs.InvalidArgument, Message: "name is required"}
	}
	return nil
}

func (s *Service) Get(ctx context.Context, p *GetParams) (*User, error)       { /* ... */ }
func (s *Service) Create(ctx context.Context, p *CreateParams) (*User, error) { /* ... */ }
func (s *Service) Webhook(w http.ResponseWriter, r *http.Request)             { /* ... */ }

func main() {
	if err := encore.Run(API.Bind(&Service{db: db.Write()})); err != nil {
		log.Fatal(err)
	}
}
```

- Route keys are `"METHOD /path"`, `"GET,POST /path"` or `"/path"`. `{id}` binds a field tagged `path:"id"`, and a final `{*rest}` the rest of the path. `Groups` nest routes under a prefix and pass down `Expose`, `Tags`, `Sensitive`, `BodyLimit` and `Use` (middleware). `Expose: []string{}` keeps one route internal inside an exposed group.
- Adapters: `api.Handler`, `api.NoReq`, `api.NoResp`, `api.Void`, `api.Raw` (a plain `net/http` handler) and `api.HandleStreamIn*`, `Out*`, `InOut*` for WebSocket streams. `api.Stateless` takes the `api.Func*` versions for package-level functions.
- Request fields tagged `path`, `query`, `header` or `cookie` are read from there. Other fields are query parameters on GET, HEAD and DELETE, and JSON body fields otherwise. Response fields tagged `header`, `cookie` or `encore:"httpstatus"` set those, and the rest is the JSON body. Tag a field `encore:"sensitive"` to redact it in traces.
- Return an `*errs.Error` for a specific code. `postgres.ErrNoRows` (`not_found`), SQLSTATE errors and context errors map by themselves. Any other error, and a panic, answers 500 `internal` and is logged.
- A raw route's body is limited too: past 2 MiB by default, reading `r.Body` fails with `*http.MaxBytesError`. Set `BodyLimit` on routes that take large uploads, or `api.NoBodyLimit`.
- `API.Bind` returns an `http.Handler`, so a test can serve it with `httptest.NewServer(API.Bind(svc))`.

## Generated typed clients

List the target in `"clients"`. Encore writes one package per API to `<service dir>/encore_gen/clients/<service><api>` (for example `catalogopenapi`, `cataloggrpc`, or `usersapi` for a framework service). Import it by module path. Each operation is a package-level function taking `ctx`, an input pointer and `clients.CallOption`s:

```go
import (
	"example.com/shop/orders/encore_gen/clients/catalogopenapi"
	"sdk.encore.dev/v2/clients"
)

func loadUser(ctx context.Context, id int64) (*catalogopenapi.User, error) {
	user, err := catalogopenapi.GetUser(ctx, &catalogopenapi.GetUserInput{ID: id},
		clients.WithTimeout(2*time.Second))
	switch clients.Code(err) {
	case clients.OK:
		return user, nil
	case clients.NotFound:
		return nil, ErrNoUser
	default:
		return nil, err
	}
}
```

- Failed calls return `*clients.CallError` (`Code`, `Message`, `Status`, `Err`; `GraphQLErrors` and gRPC `Details`). Read the code with `clients.Code(err)`.
- `clients.UnlessNotFound(catalogopenapi.GetUser(ctx, in))` turns a NotFound into a zero value and `nil` error.
- Per-call options: `clients.WithHeader(name, value)`, `clients.WithTimeout(d)`, and `clients.WithResponseInfo(&info)`, which fills a `clients.ResponseInfo` with the response's `Status`, `Header` and `Trailer`, error responses included.
- Shared settings: `&catalogopenapi.Client{Timeout: 10 * time.Second}` (fields `BaseURL`, `Timeout`, `Header`, `Transport`) and call its methods. Setting `BaseURL` skips discovery, which helps mocks in tests.
- A framework stream's function connects and returns a `streamclient.Stream`, `Receiver`, `Sender` or `Caller` (`Send`, `Recv`, `All`, `Close`), from `sdk.encore.dev/v2/clients/streamclient`.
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
