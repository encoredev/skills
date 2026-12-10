---
name: encore-run
description: Run and verify an Encore Cloud SDK app locally - `encore run` sessions, service-set expressions for `--services`, `encore check`, local URLs, parallel worktrees, the development dashboard, logs, traces, scripts with `encore exec`, error codes and infra namespaces. Use when starting, restarting or stopping the app, checking a change end to end, or debugging a startup failure.
---

# Run an app locally

`encore run` opens a **session** in Encore's background daemon. The session starts the services, the gateways, the frontends and the local infrastructure: Postgres, Redis, the Pub/Sub broker and object storage. Encore downloads whatever is missing on first use. Docker isn't needed.

## Sessions

| Command | Effect |
| --- | --- |
| `encore run` | Attach to this checkout's session, or open one. Quitting detaches and leaves the session running. |
| `encore run attach [REF]` | Attach to an open session; fail if there is none. |
| `encore run new` | Replace the session with this shell's environment and flags. Clears in-memory Pub/Sub and Redis, keeps database data. |
| `encore run stop [REF]` | Stop the session and everything it runs. Database data is kept. |
| `encore run list` | Open sessions on this machine, with their app port. |
| `encore status` | What is running, idle (`cold`) or out of date (`stale`), the app port and gateway URLs, and active errors. |

- Run `encore run` in the background: it keeps running and streams activity. Add `--ui plain` (or `--json`) for output a program can read.
- The session serves requests whether or not `encore run` is attached. A service starts when a request, a call, a Pub/Sub delivery or a cron trigger first reaches it, and stops after 15 idle minutes. An idle session with no clients closes after 30 minutes.
- `--services` (`-s`) takes a service-set expression, such as `'users | billing'` or `'orders::'` (orders and everything it calls). Those start right away and stay up; the rest start on demand. Read `references/service-sets.md` for the syntax. The same expressions work with `encore test`, `encore build`, `encore gen clients` and `encore gen openapi`.
- Files are watched, and a save rebuilds and restarts only the affected services. Editing a `.env` file restarts the services it applies to. `--watch=false` turns this off. Files in `.gitignore` or `.encoreignore` never trigger a reload.
- A session keeps the environment of the client that opened it. After changing environment variables in the shell, or when a change doesn't take effect, run `encore run new`.
- When you are done, run `encore run stop`, unless the person wants the app kept running. Say what is still running.

## Local URLs

One app port serves every component by name. It is 4000 for the main checkout, but a worktree's session takes the next free port, so read the port from `encore status` or the `encore run` output.

- `http://<gateway>.localhost:4000/<path>` or `http://localhost:4000/<gateway>/<path>`: a gateway, which serves exposed routes only.
- `http://localhost:4000/<service>/<path>`: a service directly, with every route, exposed or not.
- `http://<frontend>.localhost:4000/`: a frontend's dev server, started when first opened.
- `http://localhost:4000/` lists them.

Use the path form where `*.localhost` doesn't resolve, such as server-side code on macOS before 26. The app port has no authentication. Keep it on loopback, as it is by default. `--port` and `--listen` apply only when a session opens; `encore run new --port 4100` replaces an open one.

## Verify a change

```bash
encore check 'curl /orders -i'
encore check <<'EOF'
curl /orders -X POST -H 'Content-Type: application/json' -d '{"item":"book"}' -i
curl /orders/missing --no-fail -w '%{http_code}\n'
EOF
```

`encore check` boots a throwaway instance on its own ports, so it never collides with `encore run`, but it uses the checkout's local data. It runs each `curl` line against the app's default gateway (paths start with `/`), and shuts down. A status of 400 or above fails the line unless you pass `--no-fail`. With no spec, it only checks that the app starts. Exit 0 means every curl succeeded, not that the response is right: read the status, the body and the side effects.

Then run `encore test` (`encore-testing`).

## Inspect

| Need | Command |
| --- | --- |
| What Encore parsed: services, routes, resources | `encore debug meta --format json` |
| Logs (no running app needed) | `encore logs --errors`, `encore logs --svc orders --since 5m`, `encore logs req/4f2a91c0` |
| Traces | `encore trace list`, `encore trace get <id>` (`--include-internal` adds Encore's own spans) |
| Metrics | `encore metrics get <service>.<metric> --since 5m` |
| Dashboard: API explorer, traces, architecture, database explorer | `encore dashboard` (prints its URL) |
| An error code | `encore explain ENC0020` |
| Postgres, Pub/Sub, buckets, cron | The resource's skill, or `encore postgres --help`, `encore pubsub --help`, `encore object --help`, `encore cron --help` |

Poll asynchronous effects, such as a subscriber writing a row, with a bounded retry rather than a single sleep.

## Scripts and one-off commands

`encore exec -- <command>` runs a command against the local session, opening it if needed: seeds, backfills, REPLs, a framework's management commands. For example, `encore exec -- npx tsx scripts/seed.ts` or `encore exec -- go run ./cmd/seed`. The SDK inside the command uses the session's databases, buckets, Pub/Sub and Redis, and can call the app's services. It runs in the current directory and gets the app's `.env` variables, but no connection strings.

Tools that don't load the SDK (`psql`, Drizzle Kit, Prisma, Alembic) take a connection string instead: `DATABASE_URL="$(encore postgres conn-uri -d <db>)"`. Add `--shadow` for Prisma Migrate's shadow database. Encore applies migrations itself, so these tools are only needed to generate migration files.

## Worktrees and local data

Each git worktree or jj workspace gets its own session, app port and infra namespace, named after its directory. A new namespace starts as a copy of the `default` namespace's data. Reach another checkout's session by its reference, `<app-id>#<worktree>`, as the APP and WORKSPACE columns of `encore run list` show it:

```bash
encore run list
encore run stop 'my-app#checkout-redesign'
encore worktree list
cd "$(encore worktree resolve 'my-app#checkout-redesign' --root)"
```

Manage namespaces with `encore namespace list`, `encore namespace fork <parent> <name>` and `encore namespace empty <name>`. `encore postgres reset --database <db>` (or `--all`) resets local databases.

To back one resource with something Encore doesn't run, such as a shared Postgres, an S3 or GCS bucket, or an NSQ that other programs publish to, map it by its Encore name in the settings (`encore settings edit --app` for this checkout, `--user` for every app): `[resources.postgres]` (`postgres://host:5432/db?user=app&password=$DB_PASS`), `[resources.objects]` (`s3://bucket?region=...`, `gs://bucket`) or `[resources.pubsub]` (`nsq://host:4150`, `nsqlookupd://host:4161`). Secret options must be `$ENV` references. The run prints where each mapped resource is; `encore pubsub` and the dashboard refuse a mapped topic.

## When it won't start

1. Read the first error in the `encore run` output or `encore status`, and run `encore explain` on any `ENC` code.
2. **Parse errors** (a manifest field, a resource declared inside a function, a non-literal name): `encore debug meta` shows them without starting anything.
3. **The service starts but never becomes ready:** the server isn't listening on `ENCORE_LISTEN_ADDR`, or its start command is wrong (`encore-service`).
4. **`--port` refused:** the session is already open on another port. Use the port it has, or `encore run new --port <port>`. Never stop a process you didn't start.
5. **A route returns 404 through the gateway but works on the service URL:** it isn't exposed (`encore-api`).
