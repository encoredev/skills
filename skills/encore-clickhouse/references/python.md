# ClickHouse in Python

```python
from encore.storage import clickhouse
```

## Declare

```python
# analytics/db.py
events = clickhouse.Database("events", migrations="./migrations", tags={"data": "pii"})
```

Assign it at module scope with literal arguments. Bind a database declared in another service with `clickhouse.Database.named("events")`, also at module scope.

## Query

Name each parameter and its type in the SQL and pass the values as a dict. `settings` and `query_id` are keyword-only:

```python
async def recent(user_id: int) -> list[clickhouse.Row]:
    return await events.read().query(
        "SELECT id, name, at FROM events WHERE user_id = {id:UInt64} ORDER BY at DESC LIMIT 10",
        {"id": user_id},
        settings={"max_execution_time": 5},
        query_id=f"recent-{user_id}",
    ).all()
```

`query()` returns a lazy `Cursor` that runs when consumed, once:

- `await cursor.all()`: every row, as a list of dicts.
- `await cursor.one()`: exactly one row, or raises `clickhouse.NoRowsError` / `clickhouse.TooManyRowsError`.
- `await cursor.first()`: the first row or `None`.
- `async with events.read().query(...) as rows:` then `async for row in rows:` streams. Leaving early cancels a read-only query.

`await events.exec(sql, params, settings=..., query_id=...)` runs a statement that returns no rows.

Values: integers bind as `Int64` (or the narrowest wider type that fits), naive `datetime` is UTC. Rows decode to `int`, `float`, `decimal.Decimal`, `str` (`bytes` if not UTF-8), `uuid.UUID`, `datetime.date`, aware `datetime.datetime`, `timedelta`, IP addresses, `list`, `tuple`, `dict` and `None`.

Wrap a value whose Python type is ambiguous in `clickhouse.Typed(value, "Type")`: a `dict` for a `JSON` column rather than a `Map`, a `datetime` for a `DateTime` column (whole seconds), a `list` for a `Tuple`, a `str` for a `UUID`.

```python
await events.exec(
    "INSERT INTO docs VALUES ({id:UInt64}, {doc:JSON})",
    {"id": 1, "doc": clickhouse.Typed({"a": [1, 2]}, "JSON")},
)
```

## Insert

```python
await events.insert(
    "events",
    [
        {"id": 1, "name": "signup", "at": datetime.now(UTC)},
        {"id": 2, "name": "login", "at": datetime.now(UTC)},
    ],
    settings={"async_insert": 1},
)
```

- Columns are the union of the rows' keys. A missing key takes the column default. `None` sends `NULL`.
- `insert` takes `settings` but no `query_id`. Insert raw `bytes` with a parameterized `exec`.
- `exec` and `insert` return an `ExecResult` with `rows_written`, `bytes_written`, `rows_read` and `query_id`.

## Handles and errors

- `events.read()`, `.write()` and `.admin()` return a `DatabaseRef`. Pass a handle to helpers, not `events`.
- `events.read().connection_string` is a URL for `clickhouse-connect` or another HTTP client. Those queries aren't traced.
- Errors raise `clickhouse.DatabaseError` with `.kind` (`ErrorKind.SERVER`, `UNAVAILABLE`, `CANCELED`, `DECODE`, `INVALID_ARGUMENT`, `NO_ROWS`, `TOO_MANY_ROWS`), `.code` and `.name`:

```python
try:
    await events.exec("INSERT INTO nope VALUES (1)")
except clickhouse.DatabaseError as e:
    if e.name == "UNKNOWN_TABLE":
        ...
    raise
```

## Gotchas

- Call methods on the declaration or a handle directly. `q = events.query` is a method value and fails to parse.
- A cursor is consumed once. Consume or close it before the function returns.
- Under `encore test`, each pytest test gets its own migrated database (`encore-testing`). Keep queries inside functions, not at import time.
