# Code review for Python

Check each item against the diff. Run `encore check`, `encore test` and the project's linters (`ruff`, `ty`/`mypy`) before approving.

## Declarations

- [ ] Every resource is a module-level assignment: `db = postgres.Database(...)`, not inside a function, class, `if` or `try`, and not a bare expression.
- [ ] Names and options are literals: no f-strings, variables or constants for `name`, `migrations`, `path`, `every`, `filter`, `max_attempts`, `tags`, `buckets`.
- [ ] Generic declarations carry their type argument: `Secret[str](...)`, `Config[Settings](...)`, `pubsub.Topic[Order](...)`, `pubsub.Subscription[Order](...)`, `metrics.CounterGroup[Labels](...)`. An annotation alone (`key: Secret[str] = Secret("K")`) doesn't count.
- [ ] Declarations sit in files inside the service directory that owns them. Shared library code outside services takes handles, not declarations.
- [ ] Another service's resources are bound with `.named("...")` at module scope (`postgres.Database.named`, `pubsub.Topic.named`, `Secret[str].named`), not imported from that service's modules.
- [ ] Subscriptions set `max_attempts` (1-100) for the retry limit.

## Resource use

- [ ] Methods are called on the declaration directly. No aliasing (`other = db`), returning, or passing the declaration; no method values (`q = db.query`, `async_to_sync(bucket.download)`).
- [ ] Helpers receive handles: `db.read()` / `db.write()` / `db.admin()`, `cache.read()` / `cache.write()`, `bucket.ref(objects.Downloader)`, `topic.ref(pubsub.Publisher)`, `metric.ref()`.
- [ ] Type hints for handles use the protocol types: `postgres.Queryable`, `redis.ReadOnlyDatabaseRef`, `objects.Uploader`, `pubsub.Publisher[T]`.
- [ ] SQL uses `$1`, `$2` placeholders with arguments. No f-strings or `%` with user input. ClickHouse uses `{name:Type}` and a params dict.
- [ ] Redis scripts pass every key with `.key()`; `command("...")` takes a literal name.
- [ ] `encore.clients` adapters (`service_client("billing")`), `encore.env.service`/`gateway`/`frontend` and generated clients take the name as a literal (ENC0038).

## Async

- [ ] Every SDK I/O call is awaited: `await db.exec(...)`, `await bucket.upload(...)`, `await topic.publish(...)`. A missing `await` leaves a coroutine that never runs.
- [ ] Metric recording (`increment`, `set`, `record`), `secret.value`, `config.value`, `bucket.public_url` and `bucket.list(...)` are not awaited.
- [ ] No blocking calls inside `async def` handlers or subscription handlers: no `requests`, `time.sleep`, sync DB drivers or heavy CPU. Use `asyncio.to_thread` or async clients.
- [ ] Sync views (Django, Flask) reach the SDK through an `async def` helper and `async_to_sync`, or are made `async def`.
- [ ] `threading.Thread` and executor work that uses resources or logs runs under `contextvars.copy_context().run(...)`, so trace and Request Context follow.
- [ ] Cursors that stop early are closed: `async with db.query(...) as rows:`. Downloads and listings left early use `contextlib.aclosing`.
- [ ] `aiohttp` adapter clients are created inside a coroutine, not at module scope.

## Startup and shutdown

- [ ] The entry point runs `encore.run(app)` under `if __name__ == "__main__":` (Flask through `a2wsgi.WSGIMiddleware`), or `encore.run()` for a service without HTTP.
- [ ] An app that keeps its own server binds `encore.listen_addr()`, awaits `encore.start()` in its lifespan, adds `encore.server.asgi.Middleware`, and awaits `shutdown.finish()` in the lifespan shutdown while the loop is alive.
- [ ] Modules that declare subscriptions are imported before `encore.run` / `encore.start()`.
- [ ] No hard-coded port, `uvicorn --reload` or Django `runserver`, and no fork after `import encore` (Gunicorn `--preload`, `multiprocessing` with fork).
- [ ] Worker loops stop on `SIGTERM`, call `shutdown.begin(cooperative=True)`, drain, then await `shutdown.finish()`.
- [ ] No `trace.set_tracer_provider(tracer_provider())` or root `StructuredLogHandler` setup: `run` and `start` do both. An app's own tracer provider is registered before them, or OpenTelemetry refuses it.
- [ ] Gateway services await `encore.start()` then `gateway.serve(...)`; auth middleware stays `ErrorPolicy.FAIL_CLOSED`.

## Correctness

- [ ] Pub/Sub handlers are idempotent; payload types are top-level Pydantic models, JSON or `bytes`, never dataclasses.
- [ ] Untrusted input is validated by the framework (Pydantic models, Django forms), not trusted from type hints.
- [ ] SDK errors map to HTTP responses: `postgres.NoRowsError` and `objects.ObjectNotFound` to 404, `postgres.ErrorCode.UNIQUE_VIOLATION` to 409, `CallError.code` checked before re-raising.
- [ ] `.one()` is used only where exactly one row is guaranteed; `.first()` otherwise.
- [ ] Secrets are read with `.value` at use, and an empty local value is handled. Secret values are never logged or put on `reqctx.Field(..., trace=True)`.
- [ ] Logs pass data as fields (`logs.info("charged", order_id=id)`), not inside f-strings.
- [ ] Cron handlers accept `POST` at `job.path` and deduplicate on `cron.IDEMPOTENCY_KEY_HEADER`.

## Tests and generated files

- [ ] Tests use the module-level resources inside test functions, not at import or in session-scoped fixtures; shared state uses `testing.Fixture`.
- [ ] Calls to other services are mocked in unit tests; cross-service flows live in a system test suite.
- [ ] `encore_gen/` and `.encore/` are not hand-edited. The lockfile is committed.
