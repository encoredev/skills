# Reviewing a Rust Encore app

Check each item against the diff. Most of these compile fine and fail only when Encore parses the app or at runtime.

## Declarations the parser must read

- [ ] Every resource (`Database`, `clickhouse::Database`, `Bucket`, `Topic`, `OrderedTopic`, `Subscription`, `redis::Database`, `Job`, `Secret`, `Config`, metrics, `reqctx::Field`, `redis::Script`) is a module-level `static` built by its `const` constructor. Not a `let`, not inside a function, not behind `LazyLock`, `OnceLock`, `cfg!` or a helper function.
- [ ] Names, paths, schedules, filters, worker names and tags are literals written in the declaration. No `const` indirection, `concat!` or `format!`.
- [ ] Options chain directly onto `new(..)`. `named(..)` bindings carry no options.
- [ ] Subscription options use `Duration::from_secs(..)`/`from_millis(..)` and integer literals; `max_attempts` is 1-100.
- [ ] `Config<T>`'s `T` derives `Deserialize` and `ConfigType`, and uses no `#[serde(untagged)]`, `deserialize_with`, tuples, `&str` or `std::time::Duration` (use `encore::config::Duration`).
- [ ] Resources are used by calling methods on the `static`. Code that needs a resource elsewhere takes a handle: `DB.read()`/`write()`/`admin()`, `BUCKET.reference::<perms::...>()`, `TOPIC.reference::<perms::Publisher>()`, `REDIS.read()`/`write()`. No `&DB` passed to your own functions, no group stored in a variable (`let s = CACHE.string();`).
- [ ] Each handle asks for the least access the code needs (a read-only report takes `DB.read()`).
- [ ] Service-scoped secrets, configs and metrics, cron jobs and subscriptions are declared inside the service that owns them.
- [ ] `clients::ServiceClient::new`, `env::service`, `env::gateway` and `env::frontend` get a string literal and are called directly (ENC0038).

## Start-up and shutdown

- [ ] `main` serves with `encore::run(app).await` (HTTP), `encore::run_worker().await` (no HTTP), or `encore::start()?` before its own server or `gateway::serve`. No deprecated `encore::initialize()` or `encore::run_blocking()`. Without one of these (or `gateway::serve`), `#[encore::pubsub::register]` subscriptions never start.
- [ ] Its own server binds `encore::listen_addr()`, not a hardcoded port, and drains: `.with_graceful_shutdown(encore::shutdown::signal())`, then `std::process::exit(encore::shutdown::drained().await.code())`.
- [ ] Its own server runs each request inside the request's context: `.layer(encore::telemetry::http::layer())` or `start_span`. Otherwise traces break and `Field::get()` is always `None`.
- [ ] Subscriptions declared in a library target are linked into the binary that should run them (`use crate_name::module as _;`), with `.worker("...")` when a worker consumes them.
- [ ] Exactly one logging setup. `run`, `run_worker` and `start` install Encore's subscriber; code with its own `tracing` subscriber starts with `encore::builder().without_logging().without_tracing()`, code using `encore::telemetry::log::logger()` with `.without_logging()`.

## Async correctness

- [ ] No blocking calls in async handlers: `std::thread::sleep`, `std::fs`, blocking HTTP clients, CPU-heavy loops. Use `tokio::fs`, `tokio::time::sleep` or `spawn_blocking`.
- [ ] No `tracing` `Entered` guard or OpenTelemetry `ContextGuard` held across `.await`. Use `.instrument(span)` or `.with_context(cx)`.
- [ ] `tokio::spawn` of work that uses Encore resources or calls services wraps the future with `.with_current_context()`.
- [ ] Gateway `on_complete`, `on_request_body`, `on_response_body` and `Config::on_change` callbacks don't block or await; they hand work to a channel or `tokio::spawn`.
- [ ] Redis blocking commands (`blpop`, `xread_block`) are bounded by a timeout or a `select!` with shutdown.

## Errors and data

- [ ] `postgres::Error`, `objects::Error`, `clickhouse::Error` and `reqctx::Error` are mapped to a fitting `encore::Error` code or HTTP status, not flattened to 500 for not-found or conflict cases. No `unwrap()`/`expect()` on input-driven results.
- [ ] Server errors don't return internal messages to clients.
- [ ] SQL uses `$1` parameters (`{name:Type}` for ClickHouse). `format!` never puts input into SQL, and `batch_execute`/`simple_query` never see input.
- [ ] `row.get(..)` is used only where the column type is certain; elsewhere `try_get`.
- [ ] Multi-step writes use `DB.transaction()` and end with `tx.commit().await`.
- [ ] Download code calls `.bytes()` or streams; it doesn't treat `Download` as the data.
- [ ] Redis scripts pass every key through `.key(..)`.

## Pub/Sub and cron

- [ ] Handlers are idempotent (dedupe on `msg.id` or a business key) and return `Err` only for failures worth retrying.
- [ ] Ordered-topic publishes pass a non-empty key.
- [ ] Cron routes use `JOB.path()`, dedupe on `IDEMPOTENCY_KEY_HEADER`, and aren't exposed on a gateway.

## Secrets and config

- [ ] Secrets carry a doc comment or `.description(..)` saying what they are, who issues them and how to rotate them.
- [ ] Secret values are read with `.value()` where used, never logged, cached in a `static`, or put in span attributes or Request Context fields with `.trace()`.
- [ ] Code doesn't compare `EnvironmentType`/`CloudProvider` with `==` (no `PartialEq`); it uses `matches!`.

## Tests and dependencies

- [ ] Tests that publish check `encore::testing::published`, and run handlers with `deliver`, rather than expecting subscriptions to fire.
- [ ] Fixture loads come before the test's first resource use.
- [ ] `Cargo.toml` depends on `encore-dev` directly (or via `workspace = true`), keeps the library name `encore`, and doesn't enable `aws` or `gcp` by hand.
- [ ] No edits under `src/encore_gen/` or `.encore/`.

Run `cargo fmt --check`, `cargo clippy`, `encore check` and `encore test` before approving.
