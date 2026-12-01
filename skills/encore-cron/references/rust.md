# Cron jobs in Rust

```rust
use encore::cron::{Job, Schedule, IDEMPOTENCY_KEY_HEADER, TRIGGER_HEADER};
```

## Declare

```rust
/// Removes sessions nobody has used in a month.
static CLEANUP: Job = Job::new("session-cleanup", "/internal/cleanup", Schedule::Cron("0 4 * * *"))
    .title("Nightly session cleanup");

static REFRESH: Job = Job::new("refresh-rates", "/internal/rates", Schedule::Every("30m"))
    .run_in_local(true);
```

- A module-level `static` inside the service whose path it calls. `Job::new(name, path, schedule)` takes string literals, and the schedule is written inline: `Schedule::Cron("…")` (five fields, UTC) or `Schedule::Every("…")` (`"30m"`, `"6h"`, `"1h30m"`; must divide 24 hours).
- Options: `.title("…")`, `.run_in_local(true)` (run on schedule while `encore run` is active; default `false`), `.tag("key", "value")`.
- The path starts with `/`. A worker-only service (`"api": false`) can't declare cron jobs.

## Serve the path

Encore sends a `POST` with no body to the path on the declaring service. Route the job's own path so the two can't drift:

```rust
use axum::http::{HeaderMap, StatusCode};
use axum::routing::post;
use axum::Router;

async fn cleanup(headers: HeaderMap) -> StatusCode {
    let execution_id = headers.get(IDEMPOTENCY_KEY_HEADER).and_then(|v| v.to_str().ok());
    let manual = headers.get(TRIGGER_HEADER).and_then(|v| v.to_str().ok()) == Some("manual");
    match remove_stale_sessions(execution_id).await {
        Ok(()) => StatusCode::OK,
        Err(err) => {
            tracing::error!(err = %err, "cleanup failed");
            StatusCode::INTERNAL_SERVER_ERROR
        }
    }
}

let app = Router::new()
    .route(CLEANUP.path(), post(cleanup))
    .route(REFRESH.path(), post(refresh_rates));
```

- `IDEMPOTENCY_KEY_HEADER` (`x-encore-cron-execution`) stays the same across retries of one run. Deduplicate on it.
- `TRIGGER_HEADER` (`x-encore-cron-trigger`) is `"scheduled"` or `"manual"`.
- Gateways strip both headers from external requests. The path is still reachable from other services and from the local app port, so keep it off `api.expose` and don't trust it for anything an outside caller could abuse.
- Encore requests exactly `CLEANUP.path()`. Register it on the top-level router, not inside a `nest("/billing", ..)` router, which would serve it at `/billing/internal/cleanup` instead.

## Gotchas

- `Job::path()`, `name()`, `schedule()` and `runs_in_local()` are `const`; `CLEANUP.path()` works in a router built at start-up.
- Return a 2xx status only once the work is done, and an error status when it fails. `encore cron trigger` exits with an error on a non-2xx response.
- Under `encore test`, jobs never run. Test by calling the handler function, or sending a `POST` to the router.
