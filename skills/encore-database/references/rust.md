# Databases in Rust

```rust
use encore::storage::postgres::{self, Database, DatabaseRef, Queryable};
```

## Declare

```rust
pub static DB: Database = Database::new("todo").migrations("./migrations");
```

- A module-level `static`, built by the `const` constructor, with a string-literal name.
- `.migrations(path)` is relative to the file that declares the database. Declared in `src/main.rs`, the files go in `src/migrations/`. Chain `.tag("key", "value")` for policies.
- Another service's database (any language): `static TODO_DB: Database = Database::named("todo");`. A named database takes no options.

## Query

Query methods have tokio-postgres names and parameters, and return `Result<_, postgres::Error>`. Parameters are `$1, $2, ...` with a slice of references:

```rust
async fn add(title: &str) -> Result<i64, postgres::Error> {
    let row = DB
        .query_one("INSERT INTO todo_item (title) VALUES ($1) RETURNING id", &[&title])
        .await?;
    Ok(row.get("id"))
}

async fn find(id: i64) -> Result<Option<String>, postgres::Error> {
    let row = DB.query_opt("SELECT title FROM todo_item WHERE id = $1", &[&id]).await?;
    Ok(row.map(|row| row.get("title")))
}

async fn open_titles() -> Result<Vec<String>, postgres::Error> {
    let rows = DB.query("SELECT title FROM todo_item WHERE NOT done ORDER BY id", &[]).await?;
    Ok(rows.iter().map(|row| row.get("title")).collect())
}

async fn complete(id: i64) -> Result<bool, postgres::Error> {
    let changed = DB.execute("UPDATE todo_item SET done = true WHERE id = $1", &[&id]).await?;
    Ok(changed == 1)
}
```

| Method | Returns |
| --- | --- |
| `query` | `Vec<Row>` |
| `query_one` | exactly one `Row`, else `Error::NoRows` / `Error::TooManyRows` |
| `query_opt` | `Option<Row>`, else `Error::TooManyRows` |
| `query_raw` | a `RowStream` (`next().await`, or a `Stream`) |
| `query_typed`, `query_typed_raw` | as above, with each parameter's `Type` given |
| `execute`, `execute_raw` | rows changed (`u64`) |
| `batch_execute`, `simple_query` | run SQL text with no parameters |

- `row.get("col")` or `row.get(0)` panics on a missing column or a type mismatch; `row.try_get(...)` returns an error. `NULL` reads into `Option<T>`.
- Types: integers, floats, `bool`, `String`/`&str`, `Vec<u8>`, arrays as `Vec<T>`, plus `serde_json::Value`, `uuid::Uuid`, `chrono` types, `cidr` and `geo-types`. Add the crate to `Cargo.toml` to use its types. Custom types implement `ToSql`/`FromSql` from `encore::storage::postgres::types`.
- Never build SQL text from input, least of all for `batch_execute` and `simple_query`.

## Transactions

```rust
async fn move_items(from: i64, to: i64) -> Result<(), postgres::Error> {
    let tx = DB.transaction().await?;
    tx.execute("UPDATE todo_item SET list_id = $2 WHERE list_id = $1", &[&from, &to]).await?;
    tx.execute("DELETE FROM todo_list WHERE id = $1", &[&from]).await?;
    tx.commit().await // dropping `tx` without commit rolls back
}
```

`DB.build_transaction().isolation_level(IsolationLevel::Serializable).read_only(true).start().await?` sets the characteristics. Prepared statements and `COPY` need one connection: `DB.acquire().await?` gives a `Connection` with `prepare`, `copy_in`, `copy_out` and `transaction`.

## Pass the database to other code

A `Database` can't be passed by value: Encore reads access from calls on the `static`. Make a `DatabaseRef` (`Copy`, and `const`, so it can be a `static`) and write helpers against `Queryable`, which `DatabaseRef`, `Transaction` and `Connection` implement:

```rust
static REPORTS: DatabaseRef = DB.read();

async fn open_count(db: &impl Queryable) -> Result<i64, postgres::Error> {
    let row = db.query_one("SELECT count(*) FROM todo_item WHERE NOT done", &[]).await?;
    Ok(row.get(0))
}

async fn report() -> Result<i64, postgres::Error> {
    open_count(&REPORTS).await
}
```

`DB.read()` (may use a replica), `DB.read_primary()`, `DB.write()`, `DB.admin()` set the access Encore grants. Query methods on `DB` itself count as write. A read handle's writes fail with `ErrorCode::ReadOnlyTransaction`. `Database` doesn't implement `Queryable`, so `open_count(&DB)` doesn't compile.

## Errors

`postgres::Error` has `Database(DatabaseError)` (with `code: ErrorCode`, such as `UniqueViolation`, `ForeignKeyViolation`, `ConnectionFailure`), `NoRows`, `TooManyRows` and `Other`. It doesn't convert into `encore::Error`. Map it where the function returns `encore::Error`:

```rust
use encore::storage::postgres::{DatabaseError, ErrorCode};

async fn register(email: &str) -> Result<i64, encore::Error> {
    match DB.query_one("INSERT INTO users (email) VALUES ($1) RETURNING id", &[&email]).await {
        Ok(row) => Ok(row.get("id")),
        Err(postgres::Error::Database(DatabaseError { code: ErrorCode::UniqueViolation, .. })) => {
            Err(encore::Error::new(encore::ErrCode::AlreadyExists, "email is taken"))
        }
        Err(err) => Err(encore::Error::internal(err.to_string())),
    }
}
```

## sqlx, Diesel, SeaORM

`DB.connection_string()?` returns a read-write connection string (through Encore's local proxy); `DB.read().connection_string()?` a read-only one. Under `encore test` it points at the test's own database. Keep schema changes in Encore's migration files, not the ORM's migrator.

```rust
let pool = sqlx::postgres::PgPool::connect(&DB.connection_string()?).await?;
```

## ClickHouse

No feature flag is needed.

```rust
use encore::storage::clickhouse::{self, Database};

static EVENTS: Database = Database::new("events").migrations("./migrations");

#[derive(serde::Serialize, serde::Deserialize)]
struct Event {
    id: u64,
    kind: String,
    at: chrono::DateTime<chrono::Utc>, // not NaiveDateTime
}

async fn record(events: &[Event]) -> Result<(), clickhouse::Error> {
    EVENTS.insert("events", events).await?;
    Ok(())
}

async fn of_kind(kind: &str) -> Result<Vec<Event>, clickhouse::Error> {
    EVENTS
        .read()
        .query("SELECT id, kind, at FROM events WHERE kind = {kind:String} ORDER BY at")
        .param("kind", kind)
        .fetch_all()
        .await
}
```

- Parameters bind on the server: name the type in SQL (`{id:UInt64}`), give the value with `.param`.
- `fetch_all`, `fetch_one`, `fetch_optional`, `fetch` (a stream). Rows deserialize by column name (struct), position (tuple) or as one value (`u64` for `count()`).
- `EVENTS.exec(sql).param(..).await` runs statements. No transactions and no session state: pass settings per call with `.setting("max_execution_time", "30")`.
- `read()`, `write()`, `admin()` return a `DatabaseRef`; calls on `EVENTS` itself are write.
- `clickhouse::Error` (`Server { code, name, .. }`, `NoRows`, ...) doesn't convert into `encore::Error`.

## Gotchas

- A bare `?` on a database call doesn't compile in a function returning `encore::Error`. Map the error.
- Seed development data idempotently: check `matches!(encore::app_meta().environment.cloud, encore::env::CloudProvider::Local)` first.
- Each test gets its own migrated database (`encore-testing`); use fixtures for seed data.
