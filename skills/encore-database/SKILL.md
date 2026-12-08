---
name: encore-database
description: Encore Cloud SDK PostgreSQL databases - declare databases in code, numbered SQL migrations, parameterized queries, transactions, read-only handles, sharing a database between services, extensions, ORMs and the `encore postgres` CLI, in TypeScript, Go, Python or Rust. Use for tables, schemas, migrations, SQL queries, Postgres errors, dirty migrations or connecting an ORM.
---

# Databases

A database is declared in code at module or package scope, with a literal name. `encore run` starts Postgres locally (no Docker needed) and applies the migrations. Each cloud environment gets RDS, Cloud SQL or Neon, with credentials and connections wired up by Encore.

Read `references/<lang>.md` for the app's language (`typescript`, `go`, `python`, `rust`). It covers the declaration, queries, transactions, errors and ORMs.

For ClickHouse databases (events, logs, metrics you aggregate over), use `encore-clickhouse`.

## Declaration and migrations

```text
orders/
├── encore.service.json
├── db.ts                       # declares the "orders" database, migrations: "./migrations"
└── migrations/
    ├── 1_create_orders.up.sql
    └── 2_add_status.up.sql
```

- The `migrations` path is relative to the file that declares the database, and stays inside that file's directory.
- File names: `<number>_<description>.up.sql`, numbered upward (`0001_` padding is fine). Optional `.down.sql` files only run by hand, with `encore postgres migrate --database <db> --down`.
- Encore applies new `up` migrations in order on `encore run`, `encore test` and every deploy. A failed migration is rolled back, and in a deploy it aborts the deploy.
- Applied migrations are recorded in `schema_migrations` (`version`, `dirty`). Never edit a migration that has run anywhere: add a new one.
- Leave `migrations` out when another tool owns the schema, such as Prisma Migrate or Django migrations.
- Every declaration takes `tags` for policies.

Adding a database or a migration directory needs a restart: `encore run new`.

## Queries

- Parameterize every value: tagged templates in TypeScript, `$1, $2` placeholders in Go, Python and Rust. Never build SQL strings from input.
- Encore records least-privilege access per service. To pass a database to a helper, or to read only, use a handle: `read()`, `write()` or `admin()`. A read handle uses read-only connections and a read replica when one exists.
- Unique violations and other Postgres errors come back as typed errors with the SQLSTATE code. Map them to the framework's 409 or 400, not 500.

## Sharing a database

The declaring service owns the schema and migrations. Another service can reference the same database by name (`Database.named("orders")` in TypeScript, `postgres.Named("orders")` in Go, `postgres.Database.named("orders")` in Python, `Database::named("orders")` in Rust) without declaring migrations. Decide who writes before sharing (`encore-architecture`).

## Postgres extensions

Enable an extension with `CREATE EXTENSION` in a migration. Locally, Encore runs its own Postgres build without Docker, with the common extensions (`vector`, `hstore`, `citext`, `pg_trgm`, ...). PostGIS (`postgis`, `postgis_topology`, `postgis_raster`, `postgis_sfcgal`) is an optional component, `postgres/postgis`, that Encore downloads when a migration creates it; `encore component add postgres/postgis` fetches it ahead of time. Only `postgis_tiger_geocoder` and `address_standardizer` need the Docker driver: `encore settings set --user postgres.driver.docker.type docker` and `encore settings set --user postgres.default-driver docker`. The full list is at https://encore.dev/docs/postgres-extensions.

## CLI

| Need | Command |
| --- | --- |
| List databases | `encore postgres list` |
| psql shell | `encore postgres shell --database <db>` |
| One query | `encore postgres query --database <db> "SELECT count(*) FROM orders"` (SQL only; psql commands such as `\d` need `shell`) |
| Connection string (for an ORM or GUI) | `encore postgres conn-uri --database <db>`. Add `--shadow` for an empty shadow database for Prisma Migrate or Atlas. |
| A deployed environment's database | Add `--env <env>` to `shell`, `conn-uri` or `proxy`. It connects read-only; add `--write`, `--admin` or `--superuser` for more. |
| Migration state | `encore postgres version --database <db>`; apply pending ones with `encore postgres migrate --database <db> --up` |
| Fix a dirty version | `encore postgres migrate --database <db> --set=<n>` after fixing the schema by hand |
| Reset local data | `encore postgres reset --database <db>` (or `--all`) |
| Several local data sets | `encore namespace fork <parent> <name>` (`encore-run`) |

## Verify

1. `encore debug meta --format json` lists the database under its service.
2. `encore run new`, then `echo '\d <table>' | encore postgres shell --database <db>` or the dashboard's database explorer shows the schema.
3. `encore check 'curl /orders -X POST --json <body> -i'` (the app's own write route) succeeds, and `encore postgres query --database <db> '<select by the id it returned>'` shows the row. The trace shows each SQL query.
4. `encore test` runs against a fresh, migrated test database.
