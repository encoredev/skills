# Workers in TypeScript

A worker is its own entry file in the service directory, named in the manifest (`"workers": { "fulfillment": { "entry": "fulfillment-worker.ts" } }`). It runs with the service's `runtime` (`node` or `bun`) and is bundled with the service by `encore build`. TypeScript-specific worker fields: `entry`, `args`, `dev` (`script` or `cmd`, plus `before`/`after`), and `start` for a release whose `build` uses `script` or `cmd`.

## A worker that consumes Pub/Sub

Assign the subscription to the worker by name:

```ts
// orders/subscriptions.ts
import { Subscription } from "@encore.dev/sdk/pubsub";
import { orders } from "./topics.ts";

export const fulfilOrders = new Subscription(orders, "fulfil-orders", {
  worker: "fulfillment", // literal; must name a worker of this service
  handler: async (msg) => {
    await fulfil(msg.data);
  },
});
```

The worker entry imports the module and calls `run()` without an app, which starts the subscriptions, handles shutdown signals and keeps the process alive:

```ts
// orders/fulfillment-worker.ts
import { run } from "@encore.dev/sdk";
import "./subscriptions";

await run();
```

Only the `fulfillment` process takes these messages. The main process and other workers may import the same file without consuming them. A subscription without `worker` is consumed by the main process.

## A worker with its own loop

Call `start()` and `watchSignals()`, stop taking new work when shutdown starts, and hold shutdown while a unit of work runs:

```ts
// orders/reconciler.ts
import * as shutdown from "@encore.dev/sdk/shutdown";
import { start } from "@encore.dev/sdk";
import { appMeta } from "@encore.dev/sdk/env";
import log from "@encore.dev/sdk/log";

function sleep(ms: number, signal: AbortSignal) {
  return new Promise<void>((resolve) => {
    const timer = setTimeout(resolve, ms);
    signal.addEventListener("abort", () => { clearTimeout(timer); resolve(); }, { once: true });
  });
}

async function main() {
  await start();
  shutdown.watchSignals();
  log.info("worker started", { worker: appMeta().deploy.worker });
  while (!shutdown.signal.aborted) {
    {
      using _ = shutdown.hold(); // released at the end of this block
      await reconcileOnce(shutdown.signal);
    }
    await sleep(60_000, shutdown.signal);
  }
}

void main();
```

`appMeta().deploy.worker` is the worker's name in a worker process and `undefined` in the main process. Use it when shared startup code must behave differently.

For a third-party worker library (Temporal, BullMQ), call `await start()`, start the library, and stop it in `onShutdown(() => worker.shutdown())`.

## A service with only workers

With `"api": false` the service has no main process and no `entry`/`dev`/`start` of its own; each worker has them. Every subscription it owns must set `worker`, and it can't declare cron jobs. To run scheduled work in a worker, declare the cron job in a service with a main process and have its handler publish a message the worker consumes.

## Gotchas

- A worker must stay up: an entry that returns with nothing pending exits, and one that exits within 250 ms counts as failed to start. End it with `await run()` or keep a loop alive.
- Subscriptions handle messages only after `run()` or `start()`; an entry that only imports them logs a warning and consumes nothing.
- Workers serve no HTTP requests. Don't start a server in one; nothing routes to it.
- Keep the main entry's server startup out of modules the worker imports, or the worker starts a second server.
- `using` needs TypeScript 5.2+, and native support when Node runs `.ts` directly (Node 24+).
