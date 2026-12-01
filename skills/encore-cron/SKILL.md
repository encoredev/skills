---
name: encore-cron
description: Encore Cloud SDK cron jobs - declare a scheduled job in code (`every` interval or cron `schedule`), serve its POST route in the app's framework, deduplicate runs with the execution header, and trigger it locally, in TypeScript, Go, Python or Rust. Use for periodic, daily, hourly or nightly work, cleanups, syncs and reports.
---

# Cron jobs

A cron job is a declaration plus an ordinary route. Encore sends a `POST` to the job's `path` on the declaring service on schedule, and a `2xx` response marks the run as succeeded. Encore Cloud handles the scheduling, retries and the run history in the dashboard.

Read `references/<lang>.md` for the app's language (`typescript`, `go`, `python`, `rust`).

## Declare it

Every field is a literal, because Encore reads them without running the code:

| Field | Meaning |
| --- | --- |
| id (first argument) | Unique and stable. Encore tracks the job by it, so moving the code keeps the job's history. |
| `title` | Shown in the dashboard. |
| `every` | An interval that divides 24 hours evenly (`10m`, `1h`, `6h`, not `7h`). Runs around the clock from midnight UTC. |
| `schedule` | A cron expression in UTC, such as `"0 4 15 * *"`, for specific days or times. Use either `every` or `schedule`. |
| `path` | The route Encore POSTs to, on the declaring service. |
| `tags` | For policies. |
| Run locally | `RunIn{Local: true}` and its equivalent in each SDK: schedule the job under `encore run` too. Off by default. The MCP `cron_set` tool overrides it per checkout. |

Then register `POST <path>` in the service's web framework.

- The path doesn't need to be exposed on a gateway: Encore calls the service directly. Keep it unexposed.
- A cron job can't target a worker, and can't live in a service with `"api": false`.

## Make the handler idempotent

A run can be delivered more than once. Encore sends two headers, both available as constants in the SDK:

- `x-encore-cron-execution`: an execution id that stays the same across retries of one run. Use it to skip a run you have already processed. Gateways strip it from external requests.
- `x-encore-cron-trigger`: `scheduled` or `manual`.

Keep long work out of the request: process in batches, or publish to Pub/Sub and return.

## Where it runs

| Environment | Behavior |
| --- | --- |
| `encore run` | Not on schedule unless the job opts in to running locally. Trigger by hand. |
| Preview environments | Not on schedule. |
| Encore Cloud, free plan | At most hourly, at a randomized minute. |
| Pro plan or own cloud | As scheduled. |
| Self-hosted | Nothing triggers it: POST to the path from your own scheduler, and protect the path (`encore-deploy`). |

## Trigger and verify

```bash
encore cron trigger cleanup                          # run it now against the local app
encore cron trigger cleanup --execution-id run-1     # replay the same run, like a retry
```

1. `encore debug meta --format json` lists the job with its schedule and path.
2. `encore cron trigger <id>`, then check the side effect and the trace (`encore logs --since 1m`).
3. Trigger again with the same `--execution-id` and confirm the handler does nothing the second time.
4. Run `encore test` for the handler's own logic.
