# Reviewing a TypeScript Cloud SDK app

Work through each section. Each item says what correct code looks like; flag code that doesn't match.

## Imports and packages

- [ ] Encore code imports from `@encore.dev/sdk/...` (or `@encore.dev/framework` in `"type": "encore-api"` services). Any `encore.dev/...` or `~encore/...` import is v1 code (see `encore-migrate`).
- [ ] The SDK is loaded with `import`, never `require()` (ENC0046). Files that use it are ES modules (`"type": "module"` or `.mjs`/`.mts`).
- [ ] `package.json` pins `@encore.dev/sdk` to a version, not `latest` or `*`.
- [ ] `@opentelemetry/api` is a dependency wherever code imports it; gRPC callers list `@bufbuild/protobuf`, `@connectrpc/connect` and `@connectrpc/connect-node`.

## Resource declarations

- [ ] Every `new Database`, `new Topic`, `new Subscription`, `new Bucket`, `new CronJob`, `secret()`, `config<T>()`, metric and `new Field` sits at module scope, assigned to a variable (ENC0004). None inside functions, classes, conditionals, loops or factories.
- [ ] Names and options are literals (ENC0003, ENC0002): no variables, template literals with `${}`, spreads, or computed `tags`.
- [ ] Options use `key: value`. Shorthand (`{ handler }`) and method syntax (`handler(msg) { ... }`, `decode(raw) { ... }`) are rejected by the parser.
- [ ] `config<T>()` has its type argument, and `T` uses only supported types (ENC0040): no `Date`, classes, tuples, `Map`, package types.
- [ ] Durations are `DurationString`s with units up to `h` (`"168h"`, not `"7d"`).
- [ ] Modules that declare subscriptions are imported from the entry (or the worker's entry), and that entry calls `run(...)`, `start()` or `gateway.serve(...)`; otherwise they consume nothing.

## Resource use

- [ ] Resources aren't aliased, returned or passed as values (ENC0034). Helpers receive handles: `db.read()`/`db.write()` (typed `Queryable`), `topic.ref<Publisher<T>>()`, `bucket.ref<Uploader>()`, Redis `read()`/`write()`, `metric.ref()`.
- [ ] Code outside every service directory doesn't call resources directly (ENC0035); the calling service creates and passes the handle.
- [ ] Redis commands are called in the same expression as their group (`cache.string.get(...)`), never through a stored `cache.string`.
- [ ] Cross-service resources use `.named("...")` at module scope instead of importing another service's internals.
- [ ] `client("billing")`, `baseUrl(...)`, `gateways.url(...)`, `frontends.url(...)` get a string literal and are called directly (ENC0038).

## Async correctness

- [ ] Every query, publish, upload, Redis command and service call is awaited or returned. Look for floating promises in route handlers, `forEach(async ...)`, and fire-and-forget publishes.
- [ ] Background work that must outlive a request is wrapped in `waitUntil(promise)` or a Pub/Sub publish, not left floating.
- [ ] Transactions use `await using tx = await db.begin()` with an explicit `await tx.commit()`, and every statement in them runs on `tx`.
- [ ] `download()` results are read with `.bytes()` or `.stream()`; Redis `ReplyPromise`s are converted (`.text()`, `.number()`, `.json()`).

## HTTP server

- [ ] The entry ends with `await run(app)` from `@encore.dev/sdk`. A bare fetch function is passed as `run({ fetch: handler })`; `run` serves any function as a Node listener.
- [ ] A server the app owns instead calls `await start()`, binds `listenAddr()` (no hardcoded port), wraps the listener with `instrumentHTTP` (`@encore.dev/sdk/tracing/node` for Node listeners and Fastify's `serverFactory`, `@encore.dev/sdk/tracing` for fetch handlers), and drains in `onShutdown` (`server.close`, `app.close()`, `server.stop()`). Without `instrumentHTTP`, traces break and Request Context fields read `undefined`.
- [ ] The app installs no `SIGTERM` handler of its own (NestJS: no `enableShutdownHooks()`).
- [ ] The manifest has `entry` or `dev`; otherwise `encore run` starts a stub answering `200`.

## Validation, errors and security

- [ ] Request bodies, query strings and Pub/Sub payloads are validated at runtime (Zod, the framework's validator, or a subscription `decode`); type parameters alone don't validate.
- [ ] SQL uses tagged templates or `raw*` with `$n` parameters. No SQL built with `+` or `${}` inside a plain string.
- [ ] `DatabaseError`/`ErrorCode`, `ObjectNotFound`, `CallError` are mapped to status codes; unexpected errors aren't swallowed.
- [ ] Webhook routes verify signatures over the raw body, registered before any global JSON parser.
- [ ] Endpoints that need auth check the Request Context field (or a gateway middleware matches them). Exposure isn't authentication.
- [ ] Secrets are called at use (`apiKey()`), not read at module load, logged, or put in `trace: true` fields.
- [ ] Cron routes are `POST` handlers at the job's exact `path`, idempotent on `IDEMPOTENCY_KEY_HEADER`, and not exposed publicly.

## Pub/Sub

- [ ] Handlers read `msg.data`, are idempotent, and throw to retry instead of swallowing errors.
- [ ] `OrderedTopic.publish(msg, key, attrs?)` gets a non-empty key.
- [ ] `filter` and `worker` are string literals; a `worker` names a worker in the same service.

## Observability

- [ ] Logging uses `@encore.dev/sdk/log` with a constant message and a fields object; errors are logged as `log.error(err, "msg", fields)`, once.
- [ ] Nothing calls `trace.setGlobalTracerProvider(tracerProvider())` or sets a propagator after `run`/`start`: those register Encore's tracer provider, propagator and context manager, and a later registration is refused. Metrics libraries get `meterProvider()` explicitly or via `metrics.setGlobalMeterProvider`.

## Tests

- [ ] The runner loads the Encore adapter (`@encore.dev/sdk/testing/vitest`, `/jest`, `/bun`, `/node`).
- [ ] No resource use at module load or in `beforeAll`; seeding happens per test or in a `fixture`.
- [ ] Pub/Sub flows are tested with `published()` and `deliver()`; calls to other services are mocked or covered by a system test.

Verify with `encore debug meta` (parser errors print their `ENC` code; `encore explain ENC00xx` describes the fix), the project's typecheck, and `encore test`.
