# Observability in Rust

Encore traces Postgres, ClickHouse, Redis, object storage and Pub/Sub calls on its own. It installs no global logger, subscriber or OpenTelemetry provider: the app does that in `main`.

## Logging

Choose one path.

**With `tracing`** (needs `tracing`, `tracing-subscriber` with `registry`, and `tracing-log` to forward `log` records):

```rust
use tracing_subscriber::prelude::*;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    encore::initialize();
    // The level filter keeps library spans (h2, hyper) from each becoming a trace of their own.
    let layer = encore::telemetry::tracing::layer().with_filter(tracing_subscriber::filter::LevelFilter::INFO);
    let subscriber = tracing_subscriber::registry().with(layer);
    tracing::subscriber::set_global_default(subscriber)?;
    tracing_log::LogTracer::init()?; // optional: forward `log` crate records
    // ...
    Ok(())
}
```

`layer()` = `logs_layer()` (console logs in Encore's format) + `traces_layer()` (spans into Encore's traces, activating each entered span's OpenTelemetry context). Use only the one you need.

**With the `log` facade only:**

```rust
encore::log::set_logger(encore::telemetry::log::logger())?;
encore::log::set_max_level(encore::log::LevelFilter::Info);
```

Don't install both the direct logger and `LogTracer`.

Write fields, not interpolated messages:

```rust
tracing::info!(order_id = %order.id, total = order.total, "order created");
tracing::error!(err = %err, customer_id = %customer_id, "payment authorization failed");
encore::log::info!(order_id = order.id.as_str(), total = order.total; "order created"); // log crate: fields, then `;`
```

- Info and above are emitted by default. The SDK's own events follow `RUST_LOG` or `ENCORE_RUNTIME_LOG`.
- Records carry the current trace and span ids, so they link to the trace.
- Running a logger without the Encore runtime (a standalone tool), call `encore::telemetry::log::flush()` before exiting. Shutdown flushes otherwise.

## Request spans

A service owns its HTTP server, so it must start the request's server span. The minimal axum middleware is in `encore-service` (`encore::telemetry::http::start_span`). With tower-http's `TraceLayer` and `layer()`, build the span's parent from the caller's headers:

```rust
use encore::opentelemetry::trace::TraceContextExt;
use encore::opentelemetry::Context;
use tracing_opentelemetry::OpenTelemetrySpanExt;

fn request_span(req: &axum::extract::Request) -> tracing::Span {
    let span = tracing::info_span!("request", otel.kind = "server", http.request.method = %req.method());
    let header = |name: &str| req.headers().get(name).and_then(|v| v.to_str().ok());
    let parent = header("traceparent")
        .and_then(|tp| encore::telemetry::parse_traceparent(tp, header("tracestate")))
        .map(|remote| Context::new().with_remote_span_context(remote))
        .unwrap_or_default();
    let _ = span.set_parent(encore::reqctx::extract(&parent, req.headers()));
    span
}
// .layer(tower_http::trace::TraceLayer::new_for_http().make_span_with(request_span))
```

Use `tracing-opentelemetry` 0.34, the version `encore-dev` uses.

## Your own spans

```rust
use tracing::Instrument;

async fn handler() -> Result<String, encore::Error> {
    load_greeting().instrument(tracing::info_span!("load greeting")).await
}

#[tracing::instrument(skip_all, fields(order_id = %order_id))]
async fn ship(order_id: &str) -> Result<(), encore::Error> { /* ... */ Ok(()) }
```

With the OpenTelemetry API directly (re-exported as `encore::opentelemetry`, so versions match):

```rust
use encore::opentelemetry::trace::{FutureExt, TraceContextExt, Tracer as _};
use encore::opentelemetry::Context;

async fn charge(order: &Order) -> Result<(), encore::Error> {
    let tracer = encore::telemetry::tracer("billing");
    let cx = Context::current_with_span(tracer.start("charge order"));
    record_charge(order).with_context(cx).await // queries inside are children of "charge order"
}
```

- Carry context into spawned tasks: `tokio::spawn(fut.with_current_context())`.
- Never hold a `tracing` `Entered` guard or OpenTelemetry `ContextGuard` across `.await`.
- Encore sets the context for Pub/Sub handlers itself.

## OpenTelemetry libraries

Pass Encore's providers explicitly: `encore::telemetry::tracer_provider()` and `encore::metrics::meter_provider()`. For libraries that only read the global provider: `encore::opentelemetry::global::set_tracer_provider(encore::telemetry::tracer_provider())`.

## Metrics

```rust
use encore::metrics::{Counter, CounterGroup, Gauge, Histogram, Labels, UpDownCounter};

/// Orders placed. (The doc comment is the description.)
static ORDERS: Counter = Counter::new("orders_placed");
static QUEUED: UpDownCounter = UpDownCounter::new("jobs_queued").unit("{job}");
static OVEN: Gauge = Gauge::new("oven_temperature").unit("Cel");
static LATENCY: Histogram = Histogram::new("order_latency").unit("s").buckets(&[0.05, 0.1, 0.5, 1.0]);
static BYTES: Counter<f64> = Counter::new("bytes_sent").unit("By");
static SIGNUPS: Counter = Counter::new("signups").shared(); // app-wide name

#[derive(Labels)]
struct Outcome {
    method: &'static str,
    status: u16,
}
/// Requests handled, by method and status.
static REQUESTS: CounterGroup<Outcome> = CounterGroup::new("requests_handled");

fn record(started: std::time::Instant) {
    ORDERS.increment();
    QUEUED.add(12);
    QUEUED.decrement();
    OVEN.set(180.5);
    LATENCY.record(started.elapsed().as_secs_f64());
    REQUESTS.with(&Outcome { method: "GET", status: 200 }).increment();
}
```

- Value types: `Counter` `u64` (default) or `f64`; `UpDownCounter` `i64` or `f64`; `Gauge` `f64`, `i64` or `u64`; `Histogram` `f64`.
- Scope: plain `new` belongs to the service and exports as `<service>.<name>`; `.shared()` and `.global()` export the bare name. Bind a shared metric from elsewhere with `named("...")`.
- Keep labels low-cardinality: never user ids.
- To pass a metric to helpers, use `ORDERS.reference()`. Recording is a no-op under `encore test`.
