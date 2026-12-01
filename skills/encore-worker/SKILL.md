---
name: encore-worker
description: Encore Cloud SDK workers - long-running background processes of a service that serve no HTTP, declared in `encore.service.json`, consuming Pub/Sub, running loops, Temporal workers or leader-only reconcilers, and worker-only services, in TypeScript, Go, Python or Rust. Use for background processing outside the request path, queue consumers, or a single-instance loop.
---

# Workers

A worker is a long-running process of a service that serves no HTTP requests. It runs beside the service's main process, from its own entrypoint in the service's code. At runtime it *is* the service: it has the same secrets, configs, databases and permissions, and calls other services the same way.

Read `references/<lang>.md` for the app's language (`typescript`, `go`, `python`, `rust`). It covers the entrypoint, shutdown handling and assigning subscriptions.

## Declare

Workers need no feature flag. An old `"features": ["workers"]` in `encore.app.json` only produces a deprecation warning (ENC0047), so remove it. Declare workers in the service's `encore.service.json`:

```json
"workers": {
  "fulfillment": { "entry": "fulfillment-worker.ts" },
  "reconciler": { "entry": "reconciler.ts", "instances": "one", "shutdown_timeout": "10m" }
}
```

| Field | Meaning |
| --- | --- |
| `entry` | The worker's entrypoint, relative to the service directory. Required unless `dev` and `start` say how to run it. |
| `instances` | `any` (the default), or `one` for code that must not run twice at once. Best effort: take a lock where correctness depends on it. |
| `shutdown_timeout` | How long it may take to stop, such as `"30s"`. Defaults to the deployment's graceful shutdown timeout. |
| `args`, `dev`, `start`, `description` | As for a service. |

Worker names follow the service-name rule. In the app they are `<service>.<worker>`, such as `orders.fulfillment`.

## What a worker does

- **Consume Pub/Sub:** set the subscription's worker option to the worker's name. The worker's entrypoint imports the module that declares the subscription.
- **Run a loop:** poll, reconcile or run a Temporal worker. Watch the SDK's shutdown signal and hold shutdown while a unit of work is in flight (`encore-service`).
- **Cron jobs can't target a worker.** The cron handler in the main process publishes a message that the worker consumes.

A service with only workers sets `"api": false`. It has no main process, so no `entry`, `dev`, `start`, specs, expose rules, gateway, frontend or cron jobs, and every subscription it owns must name a worker.

## Local and deployed

- A worker gets no `ENCORE_LISTEN_ADDR`: it serves no HTTP.
- Under `encore run`, workers start with the session and keep running. Unlike the main process, a worker is never stopped for being idle. A worker counts as started after staying up for 250 ms.
- Logs and traces carry `encore.worker.name`. The metadata API returns the worker's name inside a worker process.
- `encore build docker` packages workers in the service's image. Deployments can also run them in their own containers.
- On request-billed compute that throttles CPU between requests (Cloud Run by default), a worker sharing a container needs CPU allocated continuously.

## Verify

1. `encore debug meta --format json` lists the worker under its service.
2. `encore run` shows `<service>.<worker>` as running, and `encore logs --svc <service>` shows its output.
3. Publish a message (`encore pubsub publish`, or the route that publishes), and confirm the worker handled it in the trace.
