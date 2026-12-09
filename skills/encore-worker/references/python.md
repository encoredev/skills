# Workers in Python

A Python worker is a module of the service that Encore runs as `python -m <module>` in the service directory, through the same package manager as the main process.

```json
"workers": {
  "fulfillment": { "module": "fulfillment_worker" },
  "reconciler": { "module": "jobs.reconciler", "instances": "one" }
}
```

`module` is a dotted module name, not a file path. Use a worker's `dev.cmd` or `start` only when the module form doesn't fit.

## A worker that consumes Pub/Sub

Name the worker on the subscription, and have the worker import the module that declares it:

```python
# orders/subscriptions.py
from encore import pubsub

from events import Order, orders


async def fulfil(message: pubsub.Message[Order]) -> None:
    ...


fulfil_orders = pubsub.Subscription[Order](
    orders, "fulfil-orders", handler=fulfil, worker="fulfillment"
)
```

```python
# orders/fulfillment_worker.py
import encore

import subscriptions  # noqa: F401  declares the subscriptions this worker consumes

encore.run()
```

`encore.run()` without an app starts the subscriptions, waits for `SIGTERM`/`SIGINT`, and drains in-flight handlers before cleanup. Only the named worker consumes a subscription with `worker=`, even when the main process imports the same module. `worker` must be a string literal naming a declared worker.

## A worker with a loop of its own

Run the loop until shutdown starts, then let it finish before Encore closes resources:

```python
# orders/jobs/reconciler.py
import asyncio
import signal

import encore
from encore import shutdown


async def reconcile(stop: asyncio.Event) -> None:
    while not stop.is_set():
        ...  # compare and fix state with Encore resources
        try:
            await asyncio.wait_for(stop.wait(), timeout=60)
        except asyncio.TimeoutError:
            pass


async def main() -> int:
    await encore.start()
    stop = asyncio.Event()
    asyncio.get_running_loop().add_signal_handler(signal.SIGTERM, stop.set)
    task = asyncio.create_task(reconcile(stop))

    await stop.wait()
    shutdown.begin(cooperative=True)     # stop Pub/Sub intake, wait for us
    await task
    return (await shutdown.finish()).code()   # mark drained, wait for cleanup


if __name__ == "__main__":
    raise SystemExit(asyncio.run(main()))
```

- Call `encore.start()` on the loop that runs the work; it sets up logging and tracing and starts any subscriptions this worker owns.
- `shutdown.begin(cooperative=True)` keeps resources open until `shutdown.finish()` (or `mark_application_drained()`) or the deadline.
- `loop.add_signal_handler` is Unix-only. On Windows, use `signal.signal`.
- For a worker that hosts another runtime (a Temporal worker), start Encore the same way and stop that runtime when `stop` is set.

## Which process am I

```python
from encore.env import app_meta

worker = app_meta().deploy.worker      # "fulfillment", or None in the main process
```

## Gotchas

- A worker-only service sets `"api": false` and gives every subscription a `worker`. Its cron jobs are errors: only a main process serves HTTP.
- Start one process per worker. Don't fork after importing `encore`; each process initializes its own runtime.
- Keep `asyncio.run(main())` alive until `shutdown.finish()` returns. Closing the loop early stops the subscriptions mid-message.
- `instances: "one"` is best effort. Take a lock (a Postgres advisory lock, say) where running twice would be wrong.
