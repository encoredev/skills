# Services in Rust

```shell
cargo add encore-dev@=<version>   # the version `encore version` prints
cargo add tokio --features rt-multi-thread,macros,net
cargo add axum serde --features serde/derive
```

Name the version. The Cargo package is `encore-dev`; its library is `encore`. Keep that library name: the SDK's macros (`#[encore::test]`, `#[encore::pubsub::register]`) refer to `encore`. `encore run`, `encore test` and `encore build` pin the dependency to the CLI's own version (`encore-dev = "=<version>"`), and fail if it is newer than the CLI.

The SDK covers infrastructure only. Serve HTTP with the app's framework (axum, actix-web, hyper, ...). The examples here use axum.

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
use axum::extract::Request;
use axum::middleware::{self, Next};
use axum::response::Response;
use axum::routing::get;
use axum::Router;
use encore::opentelemetry::trace::{FutureExt, TraceContextExt};

/// Continues the caller's trace and makes Request Context fields readable in handlers.
async fn encore_context(req: Request, next: Next) -> Response {
    let cx = encore::telemetry::http::start_span(&req);
    let res = next.run(req).with_context(cx.clone()).await;
    cx.span().end();
    res
}

#[tokio::main]
async fn main() {
    // Fails fast if the runtime isn't configured, and starts the
    // subscriptions marked #[encore::pubsub::register].
    encore::initialize();

    let users = Router::new().route("/hello", get(|| async { "hello" }));
    // The service receives the full path, its http prefix ("/users") included.
    let app = Router::new()
        .nest("/users", users)
        .layer(middleware::from_fn(encore_context));

    let addr = std::env::var("ENCORE_LISTEN_ADDR").unwrap_or_else(|_| "127.0.0.1:8080".into());
    let listener = tokio::net::TcpListener::bind(&addr).await.expect("bind");
    axum::serve(listener, app)
        .with_graceful_shutdown(encore::shutdown::signal())
        .await
        .expect("serve");
    std::process::exit(encore::shutdown::drained().await.code());
}
```

- `ENCORE_LISTEN_ADDR` is `host:port`. `PORT` carries the same port for libraries that read only that.
- `encore::telemetry::http::start_span` reads `traceparent` and the Request Context headers and starts a server span. Without it, queries and calls in a handler start traces of their own and `Field::get()` returns `None`. If the app already uses tower-http's `TraceLayer` with `encore::telemetry::tracing::layer()`, set the span's parent from `encore::telemetry::parse_traceparent` plus `encore::reqctx::extract` instead (`encore-observability`).
- Started with plain `cargo run`, the process prints `encore: failed to initialize the SDK runtime` and exits. Use `encore run`, or `encore exec <cmd>` for scripts.

## Graceful shutdown

`encore::shutdown::signal()` resolves on SIGTERM or SIGINT. Calling it makes shutdown cooperative: Encore stops Pub/Sub intake, then waits for `drained()` (or the deadline) before it closes connections and flushes telemetry. `drained()` returns a `ShutdownResult`; exit with its `code()`.

- Call `signal()` at start-up, before a signal can arrive. Passing it to `with_graceful_shutdown` does that.
- Without `signal()`, Encore exits the process on the signal and cuts off in-flight requests.
- Under `encore test` no signal handling is installed: a test that awaits `signal()` hangs.

A service with no HTTP server (only subscriptions) uses a synchronous `main`:

```rust
fn main() {
    encore::run_blocking(); // starts registered subscriptions, blocks, drains, exits
}
```

Never call `run_blocking()` inside `#[tokio::main]`: it blocks on Encore's own runtime and panics there. In an async `main`, await `signal()` then `drained()`.

## Calling another service

```rust
use encore::services;
use serde::{Deserialize, Serialize};

static BILLING: services::Client = services::client("billing");

#[derive(Serialize)]
struct NewInvoice<'a> { order_id: &'a str, cents: i64 }

#[derive(Deserialize)]
struct Invoice { id: String }

async fn create_invoice(order_id: &str, cents: i64) -> Result<Invoice, services::reqwest::Error> {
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

`Client` has `get`, `post`, `put`, `patch`, `delete`, `head` and `request(method, path)`. The builder takes `header`, `query`, `json`, `form`, `body`, `timeout`, `bearer_auth`, and `map(|rb| ...)` for anything else on `reqwest::RequestBuilder`. `send()` returns a `reqwest::Response`. All clients share one connection pool.

For your own HTTP or gRPC client, use `encore::services::base_url("billing")` and add `encore::services::PropagateLayer` (a Tower layer) so trace and Request Context propagate.

### Generated clients

With `"clients": ["catalog"]` in the manifest, Encore writes typed clients to `src/encore_gen/` (not the service root). Declare the module at the crate root:

```rust
mod encore_gen;
use encore::services::UnlessNotFound;
use encore_gen::clients::catalog;

async fn product(id: &str) -> Result<Option<catalog::openapi::Product>, encore::Error> {
    // Module per spec entry: `openapi`, `grpc`, `graphql`, or the entry's `name`.
    Ok(catalog::openapi::get_product(id).await.unless_not_found()?)
}
```

A call is a builder: chain optional arguments and `.timeout(...)`/`.header(...)`, then `.await`. It fails with `encore::services::CallError` (`code`, `message`, `status`, `graphql_errors`, `grpc_details`), which `?` converts into `encore::Error` with the same code. Pass `.into_future()` where a plain `Future` is needed, such as `tokio::spawn`.

## Context in spawned tasks

`tokio::spawn` doesn't carry the trace or Request Context. Attach it:

```rust
use encore::opentelemetry::trace::FutureExt;

tokio::spawn(send_receipt(order_id).with_current_context());
```

## Gotchas

- Pass service, gateway and frontend names as string literals, directly to `services::client`, `services::base_url`, `encore::gateways::url` and `encore::frontends::url`, inside a service. Encore reads these calls to record dependencies (ENC0038).
- Under `encore test`, other services don't run: a call returns `501 Not Implemented`. Mock the call or write a system test (`encore-testing`).
- `base_url`, `gateways::url` and `frontends::url` panic for an unknown name.
- In a Cargo workspace, each service is still its own package. A path dependency on a shared library crate is part of that service's build.
- Don't hold a `tracing` span guard or OpenTelemetry `ContextGuard` across `.await`. Use `Instrument` or `with_context`.
