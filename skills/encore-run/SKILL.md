---
name: encore-run
description: Run and verify an Encore Cloud SDK app locally - `encore run` sessions, `encore check` against a fresh instance, local URLs, the development dashboard, logs, traces, metrics, scripts with `encore exec`, error codes and infra namespaces. Use to start, restart or stop the app, check a change end to end, or debug a startup failure.
---

# Run an app locally

`encore run` opens a **session** in Encore's background daemon. The session starts the services, the gateways and the local infrastructure: Postgres, Redis, the Pub/Sub broker and object storage. Encore downloads whatever is missing on first use. Docker isn't needed.

## Sessions

| Command | Effect |
| --- | --- |
| `encore run` | Attach to the workspace's session, or open one. Quitting detaches and leaves the session running. |
| `encore run new` | Replace the session. Picks up new environment variables and flags, clears in-memory Pub/Sub and Redis, keeps database data. |
| `encore run stop` | Stop the session, its services and its local infrastructure. Database data is kept. |
| `encore run list` | Open sessions on this machine. |
| `encore status` | What is running, cold or stale, where it listens, and active errors. |

- Run `encore run` in the background: it keeps running and streams activity. Add `--ui plain` (or `--json`) for output a program can read.
- Files are watched, and a change rebuilds the affected services. A new resource or a manifest change still needs `encore run new`.
- `--services 'users | billing'` keeps only those services running. The rest start on demand when called and wind down when idle.
- Each git worktree or jj workspace gets its own session and its own local data, so parallel branches don't collide.
- When you are done, run `encore run stop`, unless the person wants the app kept running. Say what is still running.

## Local URLs

One app port (4000 by default) serves every component by name:

- `http://localhost:4000/<gateway>/<path>` or `http://<gateway>.localhost:4000/<path>`: a gateway, which serves exposed routes only.
- `http://localhost:4000/<service>/<path>`: a service directly, with every route, exposed or not.
- `http://localhost:4000/` lists them.

The app port has no authentication. Keep it on loopback, as it is by default.

## Verify a change

```bash
encore check 'curl /orders -i'
encore check <<'EOF'
curl /orders -X POST -H 'Content-Type: application/json' -d '{"item":"book"}' -i
curl /orders/missing --no-fail -w '%{http_code}\n'
EOF
```

`encore check` boots a fresh instance on its own ports, so it never collides with `encore run`. It runs each `curl` line against the app's only gateway (paths start with `/`), and shuts down. A status of 400 or above fails the line unless you pass `--no-fail`. With no spec, it only checks that the app starts. A zero exit means curl succeeded, not that the response is right: read the status, the body and the side effects.

Then run `encore test` (`encore-testing`).

## Inspect

| Need | Command |
| --- | --- |
| What Encore parsed: services, routes, resources | `encore debug meta --format json` |
| Logs (no running app needed) | `encore logs --errors`, `encore logs --svc orders --since 5m`, `encore logs req/4f2a91c0` |
| Traces | `encore trace list`, `encore trace get <id>` |
| Metrics | `encore metrics get <service>.<metric> --since 5m` |
| Dashboard: API explorer, traces, architecture, database explorer | `encore dashboard` (prints its URL) |
| An error code | `encore explain ENC0020` |
| Postgres | `encore postgres shell --database <db>`, `encore postgres query --database <db> '<sql>'` |
| Pub/Sub | `encore pubsub list`, `encore pubsub history`, `encore pubsub queue`, `encore pubsub release` |
| Buckets | `encore objects list-buckets`, `encore objects list`, `encore objects cat` |
| Cron | `encore cron trigger <job>` |

Poll asynchronous effects, such as a subscriber writing a row, with a bounded retry rather than a single sleep.

## Scripts and one-off commands

`encore exec <command>` runs a command against the local app: seeds, migrations of data, REPLs. For example, `encore exec node scripts/seed.ts` or `encore exec go run ./cmd/seed`. The command shares the session's databases, buckets, Pub/Sub and Redis, and can call the app's services.

## Local data

Infra namespaces keep separate local data sets: `encore namespace list`, `encore namespace fork <parent> <name>`, `encore namespace empty <name>`. `encore postgres reset --database <db>` (or `--all`) resets local databases.

## When it won't start

1. Read the first error in the `encore run` output or `encore status`, and run `encore explain` on any `ENC` code.
2. **Parse errors** (a manifest field, a resource declared inside a function, a non-literal name): `encore debug meta` shows them without starting anything.
3. **The service starts but never becomes ready:** the server isn't listening on `ENCORE_LISTEN_ADDR`, or its start command is wrong (`encore-service`).
4. **Port in use:** `encore run new --port 4100`. Never stop a process you didn't start.
5. **A route returns 404 through the gateway but works on the service URL:** it isn't exposed (`encore-api`).
