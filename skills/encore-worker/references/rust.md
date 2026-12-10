# Workers in Rust

A Rust worker is a `[[bin]]` of the service's Cargo package. Name it in the worker's `bin` field, and give the service's own binary in the top-level `bin` (or `default-run`) when the package has several:

```json
{
  "name": "orders",
  "lang": "rust",
  "bin": "orders",
  "api": { "specs": [{ "type": "http", "prefix": "/orders" }] },
  "workers": {
    "fulfillment": { "bin": "fulfillment-worker" },
    "reconciler": { "bin": "reconciler", "instances": "one" }
  }
}
```

```toml
[[bin]]
name = "orders"
path = "src/main.rs"

[[bin]]
name = "fulfillment-worker"
path = "src/bin/fulfillment_worker.rs"

[[bin]]
name = "reconciler"
path = "src/bin/reconciler.rs"
```

`encore run` builds each worker with `cargo build --bin <bin>`. A release builds the whole package; the service's binary is the one no worker names. Share code between the binaries through the package's library target (`src/lib.rs`).

## A worker that consumes Pub/Sub

Assign the subscription to the worker with `.worker("name")` (a string literal naming a worker the service declares):

```rust
// src/subscriptions.rs, in the library target
use encore::pubsub::{Message, Subscription};
use crate::topics::{Order, ORDERS};

#[encore::pubsub::register]
static FULFIL_ORDERS: Subscription<Order> =
    Subscription::new(&ORDERS, "fulfil-orders", fulfil).worker("fulfillment");

async fn fulfil(msg: Message<Order>) -> Result<(), encore::Error> {
    Ok(())
}
```

```rust
// src/bin/fulfillment_worker.rs
#[allow(unused_imports)]
use orders::subscriptions as _; // links the module so its registration is seen

#[tokio::main]
async fn main() -> Result<(), encore::Error> {
    encore::run_worker().await // starts registered subscriptions, waits for shutdown, drains
}
```

Only the named worker's process takes those messages, even when other binaries link the module. Without `.worker(...)`, the service's main process consumes the subscription.

## A worker with its own loop

```rust
// src/bin/reconciler.rs
#[tokio::main]
async fn main() -> Result<(), encore::Error> {
    encore::start()?; // runtime, logging, tracing, subscriptions
    let stop = encore::shutdown::signal(); // call before a signal can arrive
    tokio::pin!(stop);
    loop {
        tokio::select! {
            _ = &mut stop => break,
            _ = tokio::time::sleep(std::time::Duration::from_secs(60)) => {
                reconcile().await; // uses Encore resources like any service code
            }
        }
    }
    std::process::exit(encore::shutdown::drained().await.code());
}
```

- On the signal, finish the current unit of work within the worker's `shutdown_timeout`, then exit with `drained().await.code()`. Infrastructure stays open until `drained()` is called.
- `encore::env::app_meta().deploy.worker` is `Some("reconciler")` in the worker process and `None` in the main process.
- `instances: "one"` is best effort. Take a lock (a Postgres advisory lock or a Redis `SET NX` key) where running twice would be wrong.

## Gotchas

- A worker serves no HTTP: use `run_worker`, not `run`, and bind no listener (`ENCORE_LISTEN_ADDR` isn't set). Cron jobs can't target a worker.
- A worker binary that doesn't link the module declaring its subscription starts nothing: `#[encore::pubsub::register]` registers at link time.
- A worker that exits within 250 ms counts as failed to start. Under `encore run`, a crashed worker stays down until the next rebuild.
