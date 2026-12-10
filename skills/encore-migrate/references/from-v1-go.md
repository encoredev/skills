# Migrating Encore Go v1 to the Cloud SDK

A v1 Go app has `encore.app` (no `.json`), imports `encore.dev/...`, and declares endpoints with `//encore:api`. The Cloud SDK module is `sdk.encore.dev/v2`. Run `go get sdk.encore.dev/v2`, then move each construct below. Parse after each service with `encore debug meta --format json`. The parser names leftover `//encore:` directives only in an `encore-api` service; elsewhere they are plain comments, so `grep -rn "//encore:"` for them.

## Map of constructs

| Encore v1 | Cloud SDK (Go) |
|---|---|
| `encore.app` | `encore.app.json`; `global_cors` moves to the gateway's `cors` |
| Service = package with `//encore:api` | `encore.service.json` with `"lang": "go"` in the service directory |
| Implicit gateway | `encore.gateway.json` with `{"name": "api"}`, plus `api.expose` rules |
| `//encore:api public\|private\|auth` function | `net/http` handler served by `encore.Run(mux)`; exposure in `api.expose` |
| `//encore:service` struct + `initService` | Build dependencies in `main` |
| `//encore:authhandler`, `auth.UserID()`, `auth.Data()` | Service-hosted gateway middleware + `reqctx` field (`encore-auth`) |
| `//encore:middleware` | `net/http` middleware around the mux, or gateway middleware |
| Calling `users.Get(ctx, p)` across services | `clients.NewServiceClient("users")`, or generated clients via `"clients"` |
| `encore.dev/beta/errs` | Status codes written by your handlers |
| `encore.dev/storage/sqldb` | `sdk.encore.dev/v2/storage/postgres` |
| `encore.dev/pubsub` | `sdk.encore.dev/v2/pubsub` |
| `encore.dev/cron` | `sdk.encore.dev/v2/cron` |
| `encore.dev/storage/objects` | `sdk.encore.dev/v2/storage/objects` |
| `encore.dev/storage/cache` | `sdk.encore.dev/v2/storage/redis` |
| `var secrets struct { ... }` | One `secrets.New[string]("Name")` per secret |
| `encore.dev/config` (CUE, `config.Load`) | `config.New[T]("name")` with TOML or JSON files |
| `encore.dev/rlog` | `log/slog` |
| `encore.dev/metrics` | `sdk.encore.dev/v2/metrics` |
| `encore.Meta()` | `env.AppMeta()` from `sdk.encore.dev/v2/env` |
| `encore.dev/et` | `sdk.encore.dev/v2/encoretest` |

## Endpoints

v1:

```go
//encore:api public method=GET path=/users/:id
func Get(ctx context.Context, id int64) (*User, error)
```

Cloud SDK: a handler on the service's router, and the route in `encore.service.json` (`"api": {"specs": [{"type": "http", "prefix": "/users"}], "expose": [{"gateway": "api", "path": "/users/{id}"}]}`):

```go
func main() {
	mux := http.NewServeMux()
	mux.HandleFunc("GET /users/{id}", getUser)
	if err := encore.Run(mux); err != nil {
		log.Fatal(err)
	}
}

func getUser(w http.ResponseWriter, r *http.Request) {
	id, err := strconv.ParseInt(r.PathValue("id"), 10, 64)
	if err != nil {
		http.Error(w, `{"code":"invalid_argument","message":"bad id"}`, http.StatusBadRequest)
		return
	}
	u := &User{ID: id}
	err = db.QueryRow(r.Context(), "SELECT name FROM users WHERE id = $1", id).Scan(&u.Name)
	if errors.Is(err, postgres.ErrNoRows) {
		http.Error(w, `{"code":"not_found","message":"no such user"}`, http.StatusNotFound)
		return
	} else if err != nil {
		slog.ErrorContext(r.Context(), "get user failed", "err", err)
		http.Error(w, `{"code":"internal","message":"internal error"}`, http.StatusInternalServerError)
		return
	}
	w.Header().Set("Content-Type", "application/json")
	_ = json.NewEncoder(w).Encode(u)
}
```

- v1 path parameters `:id` become `{id}`; wildcards `*rest` become `{rest...}` in `ServeMux`.
- v1 decoded and validated request structs for you. Decode JSON, read query and headers, and validate in the handler.
- `private` endpoints are routes left out of `api.expose`. Other services can still call them.
- `raw` endpoints already are `http.HandlerFunc`s: register them unchanged.
- To publish an OpenAPI spec instead of an HTTP prefix, see `encore-api`.

## Keeping typed endpoints: the Go API framework

Only for an existing v1 app, to keep its endpoints with the smallest diff; new services, including ones added to this app later, use `net/http` or the app's router (`encore-service`). `framework.encore.dev/v2/api` keeps v1-style typed handlers (`go get framework.encore.dev/v2`), declared in Go instead of directives, which the parser rejects in these services:

- Set `"type": "encore-api"` in `encore.service.json`.
- Turn the endpoints into methods of a service type (or keep functions and use `api.Stateless` with `api.Func`), and list them in one package-level `api.Service[S]`. Path parameters become `{id}`, bound to request fields tagged `path:"id"`.
- `public` → `Expose: []string{"api"}` (name the gateway); `private` is the default; `auth` doesn't exist: authenticate in gateway middleware. v1 `tag:name` → a key-value entry in `Tags: api.Tags{...}`.
- `//encore:service` and `initService` → build the value in `main` and serve it with `encore.Run(API.Bind(svc))`.
- Errors come from `framework.encore.dev/v2/errs` (`&errs.Error{Code: errs.NotFound, Message: "..."}`). `//encore:middleware` → `Use` on the tree or `srv.UseFor(api.Tag(...), mw)`.
- Callers list the service in `"clients"` and use its generated `api` client (Go package `<service>api`), or call it with `clients.NewServiceClient`.

```go
var API = api.Service[*Service]{
	Routes: api.Routes[*Service]{
		"GET /users/{id}": {Expose: []string{"api"}, Handle: api.Handler((*Service).Get)},
	},
}

func (s *Service) Get(ctx context.Context, p *GetParams) (*User, error)
```

- `API.Bind(svc)` returns an `*api.Server` (an `http.Handler`): pass it to `encore.Run`, or to `httptest.NewServer` in tests. `framework.encore.dev/v2/api/apitest` tests stream endpoints in memory.
- Adapters: `api.Handler`, `api.NoReq`, `api.NoResp`, `api.Void`, `api.Raw`, `api.HandleStream{In,Out,InOut}*`; `api.Func*` for `api.Stateless`. Request structs may define `Validate() error`, which runs before the handler. `BodyLimit` defaults to 2 MiB (`api.NoBodyLimit` for none).

## Auth handlers

Move the auth handler's token check into `OnRequest` of a service-hosted gateway, and replace v1 auth data with a Request Context field:

- `auth.Data()` / `auth.UserID()` → `CurrentUser.Get(ctx)` where `var CurrentUser = reqctx.NewField[User]("user", reqctx.FieldConfig{})`.
- Returning `errs.Unauthenticated` → `gateway.Reject(gateway.Unauthenticated, "...")`.

See `encore-gateway` for the full middleware.

## Infrastructure

- **Databases:** `sqldb.NewDatabase` → `postgres.NewDatabase` with the same `DatabaseConfig{Migrations: ...}`. `sqldb.Named` → `postgres.Named`; `sqldb.ErrNoRows` → `postgres.ErrNoRows`. Pass helpers `db.Read()`/`db.Write()` instead of `*sqldb.Database`. For pgx or ORMs, use `db.ConnectionString()`. Migration files stay.
- **Pub/Sub:** the handler takes `pubsub.Message[T]` instead of `T`; read `msg.Data`. `DeliveryGuarantee: pubsub.ExactlyOnce` → `TopicConfig{ExactlyOnce: true}`. `OrderingAttribute` and `pubsub-attr` tags → `pubsub.NewOrderedTopic` and `Publish(ctx, msg, key)`; filter attributes are passed as `pubsub.Attributes` at publish. `RetryPolicy{MinBackoff, MaxBackoff, MaxRetries}` → `MinBackoff`, `MaxBackoff`, `MaxAttempts` on `SubscriptionConfig` (`MaxAttempts` counts the first delivery, so it is `MaxRetries + 1`, between 1 and 100; `pubsub.InfiniteRetries` and `pubsub.NoRetries` are gone). `pubsub.MethodHandler` → a closure over the service value. `main` must start delivery with `encore.Run`/`encore.Start()`.
- **Cron:** `JobConfig{Endpoint: SendWelcomeEmail}` → `JobConfig{Path: "/internal/welcome-email"}` plus a `POST` route on the router.
- **Object storage:** change the import. `NewBucket`, `Upload`, `Download`, `List`, `Remove`, `Attrs`, `BucketRef` and `ErrObjectNotFound` keep their names. Check `Close()` on writers.
- **Cache:** a cluster with typed keyspaces → one `redis.NewDatabase` with command groups. Build keys from the old `KeyPattern` yourself (`"requests/" + userID`). Keyspace `Get`/`Set`/`Increment` → `db.String.Get(...).Text()`, `db.String.Set`, `db.String.Incr`. `cache.Miss` → `redis.ErrNil`. `DefaultExpiry: cache.ExpireIn(d)` → `SetEx(ctx, key, v, seconds)` or `Generic.Expire`. A v1 `EvictionPolicy` cluster is the default non-persistent database.
- **Secrets:** each field of `var secrets struct { StripeKey string }` → `var stripeKey = secrets.New[string]("StripeKey")` with a doc comment; `secrets.StripeKey` → `stripeKey.Value()`.
- **Config:** `var cfg = config.Load[*Config]()` and CUE files → `var cfg = config.New[Config]("name")` and `<name>.config.toml`. `config.Value[T]` fields become plain fields; read with `cfg.Get()`. `et.SetCfg` → `encoretest.SetConfig`.
- **Logging:** `rlog.Info("msg", "k", v)` → `slog.InfoContext(ctx, "msg", "k", v)`; `rlog.With` → `slog.With`.
- **Tests:** `et` helpers → `encoretest.Begin(t)` per test (isolated databases, buckets, Redis), `encoretest.Published`/`Deliver`, `SetSecret`, `SetConfig`.

## Gotchas

- The Encore CLI delegates to v1 while `encore.app` exists without `encore.app.json`. Create `encore.app.json` to switch.
- v1 services could import each other's packages and call functions; Cloud SDK services are separate programs. Replace each cross-service call with an HTTP call and handle `*clients.CallError`.
- Nothing is public until a gateway exists and an `api.expose` rule names it.
- v1 traced every endpoint automatically. Keep tracing by serving through `encore.Run`, or `tracing.Middleware`.
