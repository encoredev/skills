# Databases in TypeScript

```ts
import { Database } from "@encore.dev/sdk/storage/postgres";

export const db = new Database("todo", { migrations: "./migrations" });
```

Declare at module scope with a literal name. `migrations` is relative to the declaring file and can't leave its directory. Omit it when another tool owns the schema. Put the declaration in its own module (`db.ts`) so tests can import it without starting the HTTP server.

## Query

Tagged templates bind every `${value}` as a parameter:

```ts
interface Todo { id: number; title: string; done: boolean }

const todo = await db.queryRow<Todo>`SELECT id, title, done FROM todo_item WHERE id = ${id}`; // Todo | null
const open = await db.queryAll<Todo>`SELECT id, title, done FROM todo_item WHERE done = ${false}`;
for await (const t of db.query<Todo>`SELECT id, title, done FROM todo_item`) {
  // streams rows one at a time
}
const { rowsAffected } = await db.exec`UPDATE todo_item SET done = true WHERE id = ${id}`; // bigint
await db.queryAll`SELECT * FROM todo_item WHERE id = ANY(${ids})`; // arrays bind as arrays
```

`rawQuery`, `rawQueryRow`, `rawQueryAll` and `rawExec` take a SQL string with `$1, $2, ...` and the values as extra arguments: `db.rawQueryRow("SELECT title FROM todo_item WHERE id = $1", id)`. Use them only when the SQL text itself is dynamic, and never build that text from request input.

`queryRow` returns `null` for no rows and throws `TooManyRowsError` for more than one.

## Transactions

```ts
await using tx = await db.begin(); // optional { isolation: "serializable", readOnly, deferrable }
await tx.exec`INSERT INTO todo_item (title) VALUES (${a})`;
await tx.exec`INSERT INTO todo_item (title) VALUES (${b})`;
await tx.commit(); // leaving the scope without commit() rolls back
```

Run every statement on `tx`, not `db`. `await using` needs TypeScript 5.2+ (add `"ESNext.Disposable"` to `lib` if the compiler complains). When Node runs `.ts` files directly it must support the syntax natively (Node 24+); Bun does.

## Dedicated connections

When statements must share a session (advisory locks):

```ts
await using conn = await db.acquire();
await conn.exec`SELECT pg_advisory_lock(${lockId})`;
try {
  await conn.exec`UPDATE todo_item SET done = true WHERE id = ${id}`;
} finally {
  await conn.exec`SELECT pg_advisory_unlock(${lockId})`;
}
```

Session settings are reset before the pool reuses a connection. For per-transaction settings (row-level security), use `set_config(name, value, true)` or `SET LOCAL` inside a transaction.

## Handles and other services

```ts
import { Database, type Queryable } from "@encore.dev/sdk/storage/postgres";

async function findTodo(q: Queryable, id: number) {
  return q.queryRow<Todo>`SELECT * FROM todo_item WHERE id = ${id}`;
}

await findTodo(db.read(), 1);                  // read-only, may hit a replica
await findTodo(db.read({ primary: true }), 1); // read-only on the primary
await findTodo(db.write(), 1);                 // read-write; db.admin() for DDL
```

A `Database` is not a `Queryable`, so passing `db` itself to a helper fails to typecheck. Create the handle in the calling service, which is the service granted the access.

Use a database declared elsewhere (any language) with `const billing = Database.named("billing")` at module scope.

## Errors

```ts
import { DatabaseError, ErrorCode } from "@encore.dev/sdk/storage/postgres";

try {
  await db.exec`INSERT INTO users (email) VALUES (${email})`;
} catch (err) {
  if (err instanceof DatabaseError && err.code === ErrorCode.UniqueViolation) {
    // 409
  }
  throw err;
}
```

`DatabaseError` also has `sqlState`, `severity`, `detail`, `constraintName`, `tableName`, `columnName`. Writes through a `read()` handle fail with `ErrorCode.ReadOnlyTransaction`.

## Value types

Row type arguments describe results; they don't convert values.

- `bytea` arrives as `ArrayBuffer`. Use `Buffer.from(row.data)` before `toString()` or Buffer APIs. Pass a `Buffer` to write one.
- `int8` beyond ±(2^53 − 1) arrives as `bigint`; smaller values are `number`.
- `numeric` arrives as `Decimal` (`@encore.dev/sdk/types`), `timestamp`/`timestamptz` as `Date`.
- `interval` arrives as an ISO 8601 string. Parse with `Interval.parse(s)` (`Interval` from `@encore.dev/sdk/storage/postgres`); bind with `new Interval(months, days, microseconds)`.
- Types without a decoder (`money`, ranges, `tsvector`, extension types) arrive as text.

## ORMs and drivers

Pass `db.connectionString` (or `db.read().connectionString`) to the ORM's driver. These queries bypass the SDK and aren't traced as Encore database spans. Close the ORM's pool in `onShutdown`.

Drizzle (Encore applies the SQL `drizzle-kit generate` writes):

```ts
import { Database } from "@encore.dev/sdk/storage/postgres";
import { drizzle } from "drizzle-orm/node-postgres";

const db = new Database("users", {
  migrations: { path: "./drizzle", source: "drizzle" }, // "drizzle/v1" for Drizzle Kit v1
});
export const orm = drizzle(db.connectionString);
```

Prisma (Encore applies the SQL `prisma migrate` writes):

```ts
import { Database } from "@encore.dev/sdk/storage/postgres";
import { PrismaPg } from "@prisma/adapter-pg";
import { PrismaClient } from "./generated/prisma/client";

const db = new Database("users", {
  migrations: { path: "./prisma/migrations", source: "prisma" },
});
export const prisma = new PrismaClient({
  adapter: new PrismaPg({ connectionString: db.connectionString }),
});
```

For `prisma migrate dev`, point the shadow database at `encore postgres conn-uri --database users --shadow`. Kysely, Knex and TypeORM take a `pg` pool built from the same connection string.

## ClickHouse

No feature flag is needed.

```ts
import { Database, DatabaseError, typed } from "@encore.dev/sdk/storage/clickhouse";

const events = new Database("events", { migrations: "./migrations" });

await events.insert("events", [{ id: 1, name: "signup", at: new Date() }]);

const rows = await events.read().queryAll<{ name: string; n: number }>`
  SELECT name, count() AS n FROM events
  WHERE at > ${since} AND user_id = ${typed(userId, "UUID")}
  GROUP BY name`;

await events.rawQueryAll("SELECT * FROM events WHERE id = {id:UInt64}", { id: 1 },
  { settings: { max_execution_time: 5 } });
```

- Template values bind as `{p0:Type}` with an inferred type (integer → `Int64`, `Date` → `DateTime64(6, 'UTC')`). Wrap with `typed(value, "Type")` for anything else.
- No transactions or sessions: pass `settings` per call (raw methods and `insert`). Batch inserts.
- Returned 64-bit integers beyond 2^53 are `bigint`, `Decimal` is a string, `Date` is `YYYY-MM-DD`, `DateTime` is a `Date`.
- Errors throw `DatabaseError` with `kind`, `code` and `codeName` (`"UNKNOWN_TABLE"`).
- Migrations run statement by statement with no rollback; write `IF NOT EXISTS`.
- Handles (`read()`, `write()`, `admin()`) and `Database.named()` work as in Postgres.

## Gotchas

- Write queries as tagged templates. A SQL string built with `+` or a template literal and passed to a `raw*` method sends input as SQL text; only the tagged form and `raw*` parameters bind values.
- Await every query. A floating `db.exec` swallows errors and may run after the response.
- Don't call the database at module load in code tests import: outside a test it throws under `encore test`.
