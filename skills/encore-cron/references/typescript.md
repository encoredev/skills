# Cron jobs in TypeScript

```ts
import { CronJob, IDEMPOTENCY_KEY_HEADER, TRIGGER_HEADER } from "@encore.dev/sdk/cron";
```

## Declare a job

```ts
const cleanup = new CronJob("cleanup", {
  title: "Delete expired sessions",
  every: "1h",            // must divide 24h evenly
  path: "/internal/cleanup",
});

const accounting = new CronJob("accounting-sync", {
  title: "Monthly accounting sync",
  schedule: "0 4 15 * *", // cron expression, UTC
  path: "/internal/accounting-sync",
  runIn: { local: true }, // also run on schedule during `encore run`
});
```

- Declare at module scope, in a service that has a main process. Every option is a literal.
- Give either `every` (a `DurationString`: `"30m"`, `"6h"`) or `schedule`, not both.
- `runIn.local` defaults to `false`: locally the job runs only when triggered. Deployed environments always run it.
- Optional `tags` for policies.

## Register the route

Encore sends `POST <path>` to the declaring service. Register that route on the app's framework; it needs no gateway exposure. Reuse `job.cfg.path` so the two can't drift:

```ts
import express from "express";
import { Database } from "@encore.dev/sdk/storage/postgres";

const db = new Database("jobs", { migrations: "./migrations" });
const app = express();

app.post(cleanup.cfg.path, async (req, res) => {
  const execution = req.get(IDEMPOTENCY_KEY_HEADER); // same across retries of one run
  const trigger = req.get(TRIGGER_HEADER);           // "scheduled" or "manual"

  const run = await db.exec`
    INSERT INTO cron_runs (execution) VALUES (${execution}) ON CONFLICT DO NOTHING`;
  if (run.rowsAffected === 0n) return res.json({ skipped: true }); // already handled

  await db.exec`DELETE FROM sessions WHERE expires_at < now()`;
  res.json({ trigger });
});
```

Hono or another fetch-style framework:

```ts
app.post(accounting.cfg.path, async (c) => {
  const execution = c.req.header(IDEMPOTENCY_KEY_HEADER);
  await syncAccounting(execution);
  return c.json({ ok: true });
});
```

A `2xx` response marks the run as succeeded; anything else as failed.

## Test it locally

Trigger the job by name with `encore cron trigger cleanup` (`--execution-id <id>` replays a run to test deduplication), or send `POST /internal/cleanup` to the service through the app port.

## Gotchas

- The header constants are lowercase names (`x-encore-cron-execution`, `x-encore-cron-trigger`). Express's `req.get` and Hono's `c.req.header` match case-insensitively; a plain object lookup on `req.headers` needs the lowercase name.
- Answer only after the work finishes. Returning early and continuing in the background hides failures; if the work must outlive the request, publish a Pub/Sub message instead.
- Gateway middleware doesn't run on cron calls. Keep cron paths outside the exposed routes. If one must sit under an exposed prefix, refuse requests without `IDEMPOTENCY_KEY_HEADER`, which gateways strip from client requests.
- A cron job can't target a worker or live in a worker-only service (`"api": false`).
- `job.cfg` is frozen. Change the schedule in the declaration, not at runtime.
