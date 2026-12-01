# Code review in Go

Parse the app first (`encore debug meta --format json`): the parser rejects most declaration mistakes with an `ENCxxxx` code, and `encore explain <code> --lang go` describes the fix. Then read the diff for what the parser can't see.

## Imports and framework

- [ ] Imports come from `sdk.encore.dev/v2/...`. Flag `encore.dev/...` (v1), `encore.dev/rlog`, `encore.dev/beta/errs` and `//encore:service`/`//encore:authhandler`/`//encore:middleware` directives. See `encore-migrate`.
- [ ] `//encore:api` methods appear only in a service with `"type": "encore-api"`, on exported methods of a named type, with `expose=<gateway>` rather than `public` (ENC0045, ENC0028).
- [ ] No edits under `encore_gen/` or `.encore/`. Regenerate with `encore gen clients`.
- [ ] `gofmt` is clean.

## Declarations

- [ ] Every `NewDatabase`, `NewBucket`, `NewTopic`, `NewSubscription`, `cron.NewJob`, `secrets.New`, `config.New`, `metrics.New*`, `reqctx.NewField`, `redis.NewDatabase` and `Named` call is the value of a package-level `var` (ENC0004).
- [ ] Names are string literals, and config structs use inline constants: `Every: 6 * cron.Hour`, not a named constant (ENC0007).
- [ ] Service-scoped secrets and configs sit inside a service directory (ENC0031, ENC0039).
- [ ] Each resource is used inside a service directory (ENC0035).
- [ ] `services.NewClient`, `services.BaseURL`, `frontends.URL` and `gateways.URL` get a literal name in a direct call (ENC0038).

## Passing resources around

- [ ] No `*postgres.Database`, `*objects.Bucket`, `*pubsub.Topic`, `*redis.Database`, `*secrets.Secret` or Redis command group (`cache.String`) is assigned, returned or passed as an argument (ENC0034).
- [ ] Helpers take a handle that states the permission: `db.Read()`/`db.Write()`, `objects.BucketRef[objects.Uploader](b)`, `pubsub.TopicRef[pubsub.Publisher[T]](t)`, `cache.Read()`, `metric.Ref()`.
- [ ] Read handles are used where only reads happen, so the service isn't granted writes it doesn't need.

## `main` and serving

- [ ] `main` ends with `encore.Run(handler)` or `encore.Serve(handler)`, or a gateway's `gateway.Serve(...)`.
- [ ] A hand-rolled server listens on `ENCORE_LISTEN_ADDR`, wraps the handler once with `tracing.Middleware`, registers `shutdown.OnShutdown(srv.Shutdown)`, calls `encore.Start()` before serving, and has `defer shutdown.Exit()` first in `main`.
- [ ] No hardcoded port, and no `gin.Run()`, `echo.Start()` or `http.ListenAndServe(":8080", ...)` under Encore.
- [ ] `main` imports every package that declares a subscription. A worker's `main` imports the packages of the subscriptions assigned to it.
- [ ] With chi, gin or echo, a middleware calls `tracing.SetRoute(ctx, <route template>)`. Never a raw `r.URL.Path`.
- [ ] Only one server tracer per handler: `otelhttp.NewHandler` goes with `encore.WithoutTracing()`.
- [ ] Code after `encore.Run` or deferred in its `main` is unreachable; it needs `encore.Serve`.

## Context

- [ ] Handlers pass `r.Context()` to every database, Redis, bucket, Pub/Sub and service call. No `context.Background()` or `context.TODO()` in request paths.
- [ ] Goroutines that outlive the request use `context.WithoutCancel(ctx)`.
- [ ] Logs use `slog.InfoContext(ctx, ...)`/`slog.ErrorContext(ctx, ...)` with key-value pairs, not `fmt.Println` or interpolated messages.

## Data access

- [ ] SQL uses `$1, $2` parameters. No `fmt.Sprintf` or `+` with input in SQL. ClickHouse uses `{name:Type}` with `clickhouse.Param`.
- [ ] `defer rows.Close()` after `Query`, and `rows.Err()` checked after the loop.
- [ ] Missing rows use `errors.Is(err, postgres.ErrNoRows)`. Constraint errors use `postgres.ErrCode(err)` with `sqlerr` codes, not string matching.
- [ ] Transactions `defer tx.Rollback()` and return `tx.Commit()`.
- [ ] Bucket writers check `Close()` and call `Abort(err)` on failure; readers are closed; missing objects use `errors.Is(err, objects.ErrObjectNotFound)`.
- [ ] Redis misses use `errors.Is(err, redis.ErrNil)`, separate from real failures. Scripts get every key through `Key`.
- [ ] New migrations are new numbered files. Applied migration files are not edited.

## Pub/Sub, cron, gateways

- [ ] Subscription handlers are idempotent, return errors instead of swallowing them, and don't hand work to a goroutine before returning `nil`.
- [ ] Filters reference attributes that publishers actually set with `pubsub.Attributes`.
- [ ] Every cron job's `Path` has a `POST` route on the same service, and the handler deduplicates on `cron.IdempotencyKeyHeader`.
- [ ] Cron routes aren't in `api.expose`.
- [ ] Gateway middleware authenticates; services still check `field.Get`'s `ok` for calls that bypass the gateway.
- [ ] No Request Context field holding a token or secret has `Trace: true`.

## Secrets, config, errors

- [ ] Every secret has a doc comment: what it is, who issues it, how to rotate it. No secret values in code, `secrets.test.toml` or logs.
- [ ] `secret.Value()` and `config.Get()` are called where used, not cached in package-level variables.
- [ ] HTTP error responses don't leak internal error text or SQL.
- [ ] `*services.CallError` from another service is translated, not passed through as the caller's status.

## Tests

- [ ] Tests call `encoretest.Begin(t)` and pass its `ctx`.
- [ ] Pub/Sub flows assert with `encoretest.Published` and run handlers with `encoretest.Deliver`.
- [ ] Unit tests fake other services; cross-service flows live in a system test with `system.Settled`.
- [ ] `encore test` passes.
