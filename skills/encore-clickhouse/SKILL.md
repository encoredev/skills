---
name: encore-clickhouse
description: Encore Cloud SDK ClickHouse databases - declare analytics databases in code, migrations without rollback, typed server-side parameters, bulk inserts, per-call settings, read/write/admin access and the `encore clickhouse` CLI, in TypeScript, Go, Python or Rust. Use for events, logs, metrics and other append-heavy tables you aggregate over, or a dirty ClickHouse migration.
---

# ClickHouse

A ClickHouse database holds analytical data: events, logs and metrics in append-heavy tables you aggregate over. Keep rows you update or look up by key in PostgreSQL (`encore-database`). Like Postgres, a ClickHouse database is declared in code with its migrations. Encore provisions it, migrates it, traces every call and grants each service only the access its code uses.

Read `references/<lang>.md` for the app's language (`typescript`, `go`, `python`, `rust`). It covers the declaration, queries, inserts, settings, handles, errors and tests.

## Declare it

```text
analytics/
├── encore.service.json
├── db.ts                       # new Database("events", { migrations: "./migrations" })
└── migrations/
    ├── 1_create_events.up.sql
    └── 2_add_country.up.sql
```

```sql
CREATE TABLE IF NOT EXISTS events (
    id      UInt64,
    user_id UUID,
    name    LowCardinality(String),
    at      DateTime64(3, 'UTC'),
    props   Map(String, String)
) ENGINE = MergeTree
ORDER BY (name, at);
```

- Declare it at module or package scope with a literal name of lowercase letters, digits and hyphens. The name is unique among ClickHouse databases and may equal a Postgres database's. Renaming a deployed database creates a new, empty one.
- `migrations` is a path relative to the declaring file, inside its directory. The directory must exist (ENC0011).
- `tags` classify the database for policies (`encore-policy`).
- Another service references it with the SDK's `named` constructor, which takes no migrations or tags.
- ClickHouse needs no feature flag. A leftover `"clickhouse"` in `encore.app.json`'s `features` only warns (ENC0047): remove it.
- Each call is an independent HTTP request. There are no transactions, and `SET` or a temporary table doesn't carry over to the next call. Pass settings on the call that needs them.

## Migrations

- File names: `<number>_<description>.up.sql`, numbered upward, with an optional `.down.sql` beside each. Encore applies new `up` files in order when the database is first used under `encore run`, under `encore test`, and on every deploy.
- A file runs one statement at a time, split on `;`, with `mutations_sync = 1` and `alter_sync = 1`, so an `ALTER … UPDATE` finishes before the next statement starts.
- Nothing rolls back. A failed statement leaves the earlier ones applied and the version **dirty**, and Encore refuses to migrate that database again until the version is set by hand. Write every statement so it can run twice: `CREATE TABLE IF NOT EXISTS`, `ADD COLUMN IF NOT EXISTS`, `DROP TABLE IF EXISTS`.
- Versions are rows in `schema_migrations` (`version Int64, dirty UInt8, sequence UInt64`), in golang-migrate's format. Never edit a migration that has run anywhere: add a new one.
- `.down.sql` files run only when asked, through the MCP `clickhouse_migrate` tool (`down` or `to`).
- The `encore clickhouse` commands and the MCP tools reach local databases only. Run every new migration locally before you deploy it.

Recover a dirty local database:

1. The MCP `clickhouse_migrations` tool (`encore-mcp`) shows the version and the dirty flag. `clickhouse_tables` shows what the failed file left behind.
2. Undo the failed file's applied statements in `encore clickhouse shell <db>` (or `clickhouse_execute`), fix the file, then call `clickhouse_migrate` with `operation: "set"` and `count: <n-1>`, the last version that fully applied. Call it again with `operation: "up"`.
3. Or discard the local data: `encore clickhouse reset <db>` drops the database and runs every migration again.

## Queries and inserts

- Parameters bind on the server as typed `{name:Type}` placeholders. Values never enter the SQL text. TypeScript tagged templates write the placeholders and infer each type. The other SDKs, and TypeScript's `raw*` methods, take the placeholders in the SQL and the values by name. Where the type comes from the value and the value doesn't decide it (a UUID in a TypeScript template, a Python `dict` for a `JSON` column rather than a `Map`), wrap it in the SDK's typed wrapper.
- Write rows with `insert(table, rows)`: many rows per call, sent as `JSONEachRow`. A missing field takes the column default. For many small inserts, pass the `async_insert` setting so the server batches them.
- `insert` sends JSON, so non-UTF-8 bytes don't survive. Insert binary data with a parameterized `INSERT … VALUES` statement.
- Settings and a query ID go on the call itself; the reference lists which calls take them. Common settings: `max_execution_time`, `max_threads`, `async_insert`. An unknown setting is a server error. The query ID shows in `system.query_log`, `system.processes` and the MCP `clickhouse_queries` tool.
- Read rows as a stream, all at once, or as one row. The one-row form fails on more than one row. Leaving a stream early cancels a read-only query on the server.
- The SDKs can't decode `Dynamic` or `AggregateFunction` columns. Cast them in SQL.
- Errors carry ClickHouse's exception code and name (`UNKNOWN_TABLE`, `ACCESS_DENIED`). Map them to the API's error codes rather than a bare 500.

## Access

| Handle | Allows |
| --- | --- |
| `read()` | `SELECT`, `SHOW` (runs with `readonly = 2`) |
| `write()` | Read, plus `INSERT`, `ALTER … UPDATE/DELETE` and lightweight `DELETE` |
| `admin()` | Everything in the database: DDL, `TRUNCATE`, `OPTIMIZE`, views |

- Calls on the declaration itself use write access.
- Encore reads which handles each service's code uses and grants that service's ClickHouse user, `svc_<service>`, the highest level among them.
- Pass a handle to helpers. Passing the declaration as a value, or storing one of its methods in a variable, fails the build (ENC0034).
- Change the schema in migrations. Runtime DDL needs `admin()`.

## Connect other tools

- From code, a handle's connection string (`http://user:password@host:port/database`) carries that handle's access level. Use it with an HTTP client such as `@clickhouse/client`, `clickhouse-connect` or `clickhouse-go`. Encore doesn't trace those queries.
- From a terminal, `encore clickhouse conn-uri <db> --access read` prints a local connection string for a GUI or a script.

## CLI

`encore clickhouse` (alias `encore ch`) works on the local server. `-n <namespace>` picks an infra namespace (`encore-run`). The database argument may be left out when the app has only one.

| Need | Command |
| --- | --- |
| `clickhouse client` shell, as superuser | `encore clickhouse shell [db]` |
| Connection string | `encore clickhouse conn-uri [db] --access read\|write\|admin` (superuser without `--access`) |
| Drop and re-migrate | `encore clickhouse reset <db>...` or `encore clickhouse reset --all` |
| Fetch the server ahead of time | `encore component add clickhouse` |

The local server is the native ClickHouse binary on macOS and Linux and Docker on Windows. Switch with `encore settings set --user clickhouse.driver docker`.

## Testing

Under `encore test`, each test gets its own database, cloned from one with every migration applied and dropped when the test ends. In Go, a test must call `encoretest.Begin(t)` and pass its `ctx`. Seed rows inside the test (`encore-testing`).

## Verify

1. `encore debug meta --format json` lists the database and its migrations under `resources.clickhouseDatabases`. Each service's `def.resourceUsage.clickhouseDatabases` shows the access its code takes (`READ_ACCESS`, `WRITE_ACCESS`, `ADMIN_ACCESS`).
2. `encore run`, then the MCP `clickhouse_migrations` tool shows every migration applied and the version not dirty. `echo 'SHOW CREATE TABLE events' | encore clickhouse shell <db>` or `clickhouse_tables` shows the schema.
3. `encore check` exercises a route that inserts and then aggregates. The trace shows each ClickHouse call.
4. `encore test` runs against a fresh, migrated database per test.
