# Workers in Go

```go
import (
	encore "sdk.encore.dev/v2"
	"sdk.encore.dev/v2/shutdown"
)
```

## Declare

A Go worker is a `main` package inside the service directory. Point the worker's `package` at it:

```json
{
  "name": "orders",
  "lang": "go",
  "workers": {
    "fulfillment": { "package": "./cmd/fulfillment" },
    "reconciler": { "package": "./cmd/reconciler", "instances": "one" }
  }
}
```

The service's own `main` stays where its top-level `package` says (default `.`). A worker's `args`, `dev` and `start` work as the service's do.

## A worker that consumes Pub/Sub

Assign the subscription to the worker with `Worker`:

```go
package subscriptions

var _ = pubsub.NewSubscription(Orders, "fulfill-orders", pubsub.SubscriptionConfig[*OrderEvent]{
	Worker:  "fulfillment",
	Handler: fulfill,
})
```

The worker's `main` imports the package that declares it and runs without an HTTP server:

```go
// Command fulfillment consumes the subscriptions assigned to this worker.
package main

import (
	"log"

	encore "sdk.encore.dev/v2"

	_ "example.com/shop/orders/subscriptions"
)

func main() {
	if err := encore.Run(nil); err != nil {
		log.Fatal(err)
	}
}
```

`encore.Run(nil)` starts the runtime and the subscriptions, waits for shutdown, drains the handlers in flight, and returns `nil`, `shutdown.ErrTimeout` or `shutdown.ErrFailed` once cleanup finishes. Only the named worker consumes the subscription, even if the main process imports the same package.

## A worker with its own loop

```go
// Command reconciler runs a loop until shutdown begins.
package main

import (
	"context"
	"log/slog"
	"time"

	encore "sdk.encore.dev/v2"
	"sdk.encore.dev/v2/shutdown"
)

func main() {
	defer shutdown.Exit()
	encore.Start()

	ctx := shutdown.DrainContext()
	ticker := time.NewTicker(time.Minute)
	defer ticker.Stop()
	for {
		select {
		case <-shutdown.Started():
			return
		case <-ticker.C:
			if err := reconcile(ctx); err != nil {
				slog.ErrorContext(ctx, "reconcile failed", "err", err)
			}
		}
	}
}
```

- `shutdown.Started()` closes when shutdown begins. Stop taking new work then.
- `shutdown.DrainContext()` is canceled when the drain deadline passes. Pass it to work that should finish during shutdown.
- `defer shutdown.Exit()` first in `main`: it waits for the drain, lets Encore close databases and flush telemetry, and exits with the right code (2 after a panic).
- `encore.Start()` starts the subscriptions assigned to this worker. Call it once the loop's dependencies are ready.

`env.AppMeta().Deploy.Worker` (from `sdk.encore.dev/v2/env`) is the worker's name in a worker process and `""` in the main process.

## Gotchas

- Name the worker in `Worker` with a string literal that matches a key under `workers` (ENC0052 otherwise).
- In a service with `"api": false`, every subscription must set `Worker`, and the service has no top-level `package`.
- Don't `os.Exit` or return from `main` before shutdown begins. A worker that exits within 250 ms of starting counts as a failed start, and a crashed worker stays down until the next rebuild under `encore run`.
- `"instances": "one"` is best effort. Take a lock (for example a Postgres advisory lock or a Redis `SetNx`) where two copies would corrupt data.
- Cron jobs can't target a worker. Publish a message from the cron handler and consume it in the worker.
