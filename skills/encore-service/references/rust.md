# Services in Rust

```shell
cargo add encore-dev@=<version>   # the version `encore version` prints
cargo add tokio --features rt-multi-thread,macros,net
cargo add axum serde --features serde/derive
```

Name the version. The Cargo package is `encore-dev`; its library is `encore`. Keep that library name: the SDK's macros (`#[encore::test]`, `#[encore::pubsub::register]`) refer to `encore`. `encore run`, `encore test` and `encore build` pin the dependency to the CLI's own version (`encore-dev = "=<version>"`), and fail if it is newer than the CLI.

The SDK covers infrastructure only. Build routes with a Tower-based framework (axum, tonic) and pass them to `encore::run`; serve any other framework (actix-web) yourself, as in [Your own server](#your-own-server). The examples here use axum.

## Rust fields in `encore.service.json`

| Field | Meaning |
| --- | --- |
| `bin` | The `[[bin]]` that runs as the service. Without it, `encore run` runs the binary `cargo run` would pick (the only one, or `default-run`), and `encore build` takes the one binary no worker names as its `bin`. |
| `args` | Arguments appended to the derived command. |
| `dev.cmd`, `build.cmd`, `test.cmd` | Replace `cargo build`/run, `cargo build --release`, `cargo test`. Encore adds no features to a custom `cmd`. |

Encore enables `encore-dev`'s provider features (`local` for `encore run`/`encore test`, `aws`/`gcp` for `encore build`) through the name your `Cargo.toml` gives the dependency. Depend on `encore-dev` directly or through `workspace = true`. Don't enable `aws` or `gcp` yourself. Enable `protobuf`, `gateway` or `chromiumoxide` only when you use them.

When more than one binary is left after the workers' (tools, a second server), set `bin`: `encore build` ignores `default-run`. Put one-off programs in `examples/` and run them with `encore exec cargo run --example seed`.

## Start-up

```rust
use axum::{routing::get, Router};

#[tokio::main]
async fn main() -> Result<(), encore::Error> {
    let users = Router::new().route("/hello", get(|| async { "hello" }));
    // The service receives the full path, its http prefix ("/users") included.
    let app = Router::new().nest("/users", users);
    encore::run(app).await
}
```

`encore::run` takes any Tower service (`axum::Router`, `tonic::service::Routes`). It binds `encore::listen_addr()` over HTTP/1.1 and h2c, installs Encore's logging and tracing subscriber and the OpenTelemetry globals, records a server span per request with its Request Context, starts the subscriptions marked `#[encore::pubsub::register]`, and drains on SIGTERM or SIGINT before it returns. `encore::builder()` opts out of parts: `.without_logging()`, `.without_tracing()`, `.without_signals()`, `.without_subscriptions()`, then `.run(app)`.

Started with plain `cargo run`, the process prints `encore: failed to initialize the SDK runtime` and exits. Use `encore run`, or `encore exec <cmd>` for scripts.

### Your own server

```rust
#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    encore::start()?; // runtime, logging, tracing, OpenTelemetry globals, subscriptions
    let app = axum::Router::new()
        .route("/users/hello", axum::routing::get(|| async { "hello" }))
        .layer(encore::telemetry::http::layer()); // server span + Request Context
    let listener = tokio::net::TcpListener::bind(encore::listen_addr()).await?;
    axum::serve(listener, app)
        .with_graceful_shutdown(encore::shutdown::signal())
        .await?;
    std::process::exit(encore::shutdown::drained().await.code());
}
```

- `encore::listen_addr()` returns `ENCORE_LISTEN_ADDR`, else `0.0.0.0:$PORT`, else `0.0.0.0:8080`.
- Without `encore::telemetry::http::layer()` (or `start_span` per request), queries and calls in a handler start traces of their own and `Field::get()` returns `None`.
- `start()` installs no signal handlers; `signal()` does. Without it, SIGTERM kills the process before requests drain or telemetry flushes.

## Graceful shutdown

`encore::run` and `encore::run_worker` drain for you. With your own server, `encore::shutdown::signal()` resolves on SIGTERM or SIGINT. Calling it makes shutdown cooperative: Encore stops Pub/Sub intake, then waits for `drained()` (or the deadline) before it closes connections and flushes telemetry. `drained()` returns a `ShutdownResult`; exit with its `code()`.

- Call `signal()` at start-up, before a signal can arrive. Passing it to `with_graceful_shutdown` does that.
- `encore::shutdown::begin(true)` starts a cooperative shutdown from code; finish with `drained()`.
- Under `encore test` no signal handling is installed: a test that awaits `signal()` hangs.

A service's main process listens on `encore::listen_addr()`. A service with no HTTP server sets `"api": false` and runs its subscriptions from a worker's binary (`encore-worker`):

```rust
#[tokio::main]
async fn main() -> Result<(), encore::Error> {
    encore::run_worker().await // starts registered subscriptions, waits for shutdown, drains
}
```

## Calling another service

```rust
use encore::clients::{self, ServiceClient};
use serde::{Deserialize, Serialize};

static BILLING: ServiceClient = ServiceClient::new("billing");

#[derive(Serialize)]
struct NewInvoice<'a> { order_id: &'a str, cents: i64 }

#[derive(Deserialize)]
struct Invoice { id: String }

async fn create_invoice(order_id: &str, cents: i64) -> Result<Invoice, clients::reqwest::Error> {
    BILLING
        .post("/invoices")
        .json(&NewInvoice { order_id, cents })
        .send()
        .await?
        .error_for_status()?
        .json()
        .await
}
```

`ServiceClient` has `get`, `post`, `put`, `patch`, `delete`, `head` and `request(method, path)`. The builder takes `header`, `query`, `json`, `form`, `body`, `timeout`, `bearer_auth`, and `map(|rb| ...)` for anything else on `reqwest::RequestBuilder`. `send()` returns a `reqwest::Response`. All clients share one connection pool.

For your own HTTP or gRPC client, use `encore::env::service("billing").url` and add `encore::clients::PropagateLayer` (a Tower layer) so trace and Request Context propagate.

### Generated clients

With `"clients": ["catalog"]` in the manifest, Encore writes typed clients to `src/encore_gen/` (not the service root). Declare the module at the crate root:

```rust
mod encore_gen;
use encore::clients::UnlessNotFound;
use encore_gen::clients::catalog;

async fn product(id: &str) -> Result<Option<catalog::openapi::Product>, encore::Error> {
    // Module per spec entry: `openapi`, `grpc`, `graphql`, or the entry's `name`.
    Ok(catalog::openapi::get_product(id).await.unless_not_found()?)
}
```

A call is a builder: chain optional arguments and `.timeout(...)`/`.header(...)`, then `.await`. It fails with `encore::clients::CallError` (`code`, `message`, `status`, `graphql_errors`, `grpc_details`), which `?` converts into `encore::Error` with the same code. Pass `.into_future()` where a plain `Future` is needed, such as `tokio::spawn`.

## Context in spawned tasks

`tokio::spawn` doesn't carry the trace or Request Context. Attach it:

```rust
use encore::opentelemetry::trace::FutureExt;

tokio::spawn(send_receipt(order_id).with_current_context());
```

## Gotchas

- Pass service, gateway and frontend names as string literals, directly to `ServiceClient::new`, `encore::env::service`, `encore::env::gateway` and `encore::env::frontend`, inside a service. Encore reads these calls to record dependencies (ENC0038).
- `env::service`, `env::gateway` and `env::frontend` panic for an unknown name; a `ServiceClient` panics on first use.
- In a Cargo workspace, each service is still its own package. A path dependency on a shared library crate is part of that service's build.
- Don't hold a `tracing` span guard or OpenTelemetry `ContextGuard` across `.await`. Use `Instrument` or `with_context`.
