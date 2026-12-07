# ClickHouse in Rust

```rust
use encore::storage::clickhouse::{self, Database, DatabaseRef};
```

## Declare

```rust
// src/db.rs
pub static EVENTS: Database = Database::new("events").migrations("./migrations").tag("data", "pii");
```

A module-level `static` built by the `const` constructor, with the options chained onto it. Bind a database declared in another service with `Database::named("events")`, which takes no options.

## Query

Name each parameter and its type in the SQL and give the value with `.param`. `.setting(name, value)` (both strings) and `.query_id(id)` chain onto the same call:

```rust
#[derive(serde::Serialize, serde::Deserialize)]
struct Event {
    id: u64,
    kind: String,
    at: chrono::DateTime<chrono::Utc>,
}

async fn of_kinds(kinds: Vec<String>, since: chrono::DateTime<chrono::Utc>) -> Result<Vec<Event>, clickhouse::Error> {
    EVENTS
        .read()
        .query("SELECT id, kind, at FROM events WHERE kind IN {kinds:Array(String)} AND at >= {at:DateTime64(6)} ORDER BY at")
        .param("kinds", kinds)
        .param("at", since)
        .setting("max_execution_time", "30")
        .query_id("events-of-kinds")
        .fetch_all()
        .await
}
```

- `.fetch_all()` reads all rows. `.fetch_one()` returns `Error::NoRows` or `Error::TooManyRows` unless there is exactly one. `.fetch_optional()` reads at most one. `.fetch()` returns a `RowStream`; dropping it cancels a read-only query.
- Rows deserialize into `clickhouse::Row` or any `serde::Deserialize` type: a struct or map by column name (`#[serde(rename = "…")]` for another name), a tuple by position, a scalar from a one-column row (`fetch_one::<u64>()` for `SELECT count()`).
- Read timestamps as `chrono::DateTime<Utc>`, not `NaiveDateTime`: they decode as UTC text with a trailing `Z`. `Decimal` and `Int256` read as `String`. `Date` reads as `chrono::NaiveDate`, `UUID` as `uuid::Uuid`, `Nullable(T)` as `Option<T>`.
- `.param` takes integers, floats, `bool`, strings, bytes, `uuid::Uuid`, `chrono` timestamps and dates, IP addresses, `Option`, `Vec`, maps, or a `clickhouse::Value` for anything else.
- `EVENTS.exec(sql).param(..).await` runs a statement and returns an `ExecResult` (`rows_written`, `bytes_written`, `rows_read`, `query_id`).

## Insert

```rust
async fn record(rows: &[Event]) -> Result<(), clickhouse::Error> {
    EVENTS
        .insert("events", rows)
        .setting("async_insert", "1")
        .await?;
    Ok(())
}
```

- Any `serde::Serialize` struct or map maps fields to columns. Columns are the union across the batch. A skipped field takes the column default, and `None` sends `NULL`.
- Bytes are sent as text and non-UTF-8 bytes change. Insert binary data with a parameterized `INSERT … VALUES` through `exec`.

## Handles and errors

```rust
static REPORTS: DatabaseRef = EVENTS.read();

async fn kinds() -> Result<Vec<(String, u64)>, clickhouse::Error> {
    REPORTS.query("SELECT kind, count() FROM events GROUP BY kind").fetch_all().await
}
```

- `read()`, `write()` and `admin()` are `const` and return a `DatabaseRef`, so a handle can be a `static` too. Calls on `EVENTS` itself are write. Pass a `DatabaseRef` to helpers, never `&Database`.
- `EVENTS.read().connection_string()?` returns a URL for another HTTP client. Those queries aren't traced.
- `clickhouse::Error` is `Server { code, name, message }`, `Unavailable`, `Canceled`, `Decode`, `InvalidArgument`, `NoRows` or `TooManyRows`. It doesn't convert into `encore::Error`, so a bare `?` doesn't compile in a function returning `encore::Error`. Map it:

```rust
async fn first_seen(id: u64) -> Result<Option<String>, encore::Error> {
    match EVENTS
        .read()
        .query("SELECT toString(min(at)) FROM events WHERE id = {id:UInt64} HAVING count() > 0")
        .param("id", id)
        .fetch_optional()
        .await
    {
        Ok(at) => Ok(at),
        Err(clickhouse::Error::Server { name, .. }) if name == "UNKNOWN_TABLE" => Ok(None),
        Err(err) => Err(encore::Error::internal(err.to_string())),
    }
}
```

## Tests

Each `#[test]`, `#[tokio::test]` or `#[encore::test]` under `encore test` (or `cargo test` in the service) gets its own migrated database (`encore-testing`). Seed rows in the test.
