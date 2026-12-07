# ClickHouse in TypeScript

```ts
import { Database, DatabaseError, Queryable, TooManyRowsError, typed } from "@encore.dev/sdk/storage/clickhouse";
```

## Declare

```ts
// analytics/db.ts
export const events = new Database("events", { migrations: "./migrations", tags: { data: "pii" } });
```

Bind a database declared in another service with `Database.named("events")`.

## Query

`query`, `queryAll`, `queryRow` and `exec` are tagged templates. Each `${value}` becomes a `{p0:Type}` placeholder bound on the server:

```ts
const since = new Date(Date.now() - 24 * 3600 * 1000);
const top = await events.read().queryAll<{ name: string; n: number }>`
  SELECT name, count() AS n FROM events
  WHERE at > ${since} AND user_id = ${typed(userId, "UUID")}
  GROUP BY name ORDER BY n DESC`;
```

| Value | Bound as |
| --- | --- |
| `boolean` | `Bool` |
| integer `number` | `Int64` (other numbers `Float64`) |
| `bigint` | `Int64`, or `UInt64` and wider up to 256 bits |
| `string`, `Buffer`, `Uint8Array` | `String` |
| `Date` | `DateTime64(6, 'UTC')` |
| `Decimal` (`@encore.dev/sdk/types`) | `Decimal(76, s)` |
| array | `Array(T)` from its first non-null element |
| plain object, `Map` | `Map(K, V)` |
| `null`, `undefined` | `Nullable(String)` |

Wrap a value in `typed(value, "Type")` to bind another type, such as `UUID` or `Array(UInt32)`. A `Date` typed as `DateTime` truncates to whole seconds.

`rawQuery`, `rawQueryAll`, `rawQueryRow` and `rawExec` take named placeholders, a params object and options. Only they and `insert` take `{ settings, queryId }`:

```ts
const rows = await events.read().rawQueryAll(
  "SELECT * FROM events WHERE user_id = {user:UUID} AND at > {since:DateTime64(3)}",
  { user: userId, since },
  { settings: { max_execution_time: 5, max_threads: 4 }, queryId: `report-${reportId}` },
);
```

- `query`/`rawQuery` stream with `for await`. Breaking out cancels a read-only query.
- `queryAll`/`rawQueryAll` return an array. `queryRow`/`rawQueryRow` return the row, `null` for none, or throw `TooManyRowsError`.
- Results: integers beyond ±(2^53−1) and 128/256-bit integers are `bigint`. `Decimal`, `Date` and `Date32` are exact strings (`"12.30"`, `"2024-05-01"`). `DateTime`/`DateTime64` are `Date` (millisecond precision). `UUID`, `Enum` and IP addresses are strings.

## Insert

```ts
await events.insert("events", [
  { id: 1, user_id: userId, name: "signup", at: new Date(), props: { plan: "pro" } },
  { id: 2, user_id: userId, name: "login", at: new Date() },
], { settings: { async_insert: true } });

await events.exec`INSERT INTO blobs (id, data) VALUES (${id}, ${bytes})`; // binary data
```

`exec`, `rawExec` and `insert` return `{ rowsWritten, bytesWritten, rowsRead, queryId }`. Boolean settings are sent as `1`/`0`.

## Handles and errors

```ts
const reader = events.read(); // a DatabaseRef, at module scope or in a function

async function countFor(db: Queryable, name: string): Promise<number> {
  const row = await db.queryRow<{ n: number }>`SELECT count() AS n FROM events WHERE name = ${name}`;
  return row?.n ?? 0;
}

const signups = await countFor(reader, "signup");
```

- `read()`, `write()` and `admin()` return a `DatabaseRef`. Type helper parameters as `Queryable`. `Database` deliberately isn't one.
- `events.read().connectionString` is a URL for `@clickhouse/client`'s `url` option. Those queries aren't traced.
- Errors throw `DatabaseError` with `kind` (`server`, `unavailable`, `canceled`, `decode`, `invalid_argument`, `too_many_rows`), `code` and `codeName`:

```ts
try {
  await events.rawExec("INSERT INTO nope VALUES (1)");
} catch (err) {
  if (err instanceof DatabaseError && err.codeName === "UNKNOWN_TABLE") { /* ... */ }
  throw err;
}
```

## Gotchas

- Write queries as tagged templates or `raw*` with a params object. A SQL string built with `+` or a template literal and passed to a `raw*` method sends input as SQL text.
- Await every call. A floating `exec` or `insert` swallows errors and may run after the response.
