# Databases in Python

```python
from encore.storage import postgres
```

## Declare

Assign at module scope, in a file inside the service directory:

```python
# orders/db.py
from encore.storage import postgres

db = postgres.Database("orders", migrations="./migrations")
```

- The name is the only positional argument, a string literal.
- `migrations` is keyword-only, a literal path relative to this file. Leave it out when another tool (Django, Alembic) owns the schema.
- `tags={...}` takes a dict of string literals for policies.
- Use another service's database with `orders_db = postgres.Database.named("orders")`, at module scope. Do not import the other service's module.

## Query

All I/O is async. Parameters are positional, `$1`, `$2`, ...; rows are `dict`s keyed by column name.

```python
async def create_order(customer: str, total: int) -> int:
    row = await db.query(
        "INSERT INTO orders (customer, total) VALUES ($1, $2) RETURNING id",
        customer,
        total,
    ).one()
    return row["id"]


async def find_order(order_id: int):
    return await db.query("SELECT * FROM orders WHERE id = $1", order_id).first()


async def recent(customer: str) -> list[dict]:
    return await db.query(
        "SELECT id, total FROM orders WHERE customer = $1 ORDER BY id DESC LIMIT 10",
        customer,
    ).all()


async def ship(order_id: int) -> bool:
    result = await db.exec("UPDATE orders SET status = 'shipped' WHERE id = $1", order_id)
    return result.rows_affected == 1
```

`query()` returns a `Cursor` and runs nothing until consumed. Consume it once:

- `await cursor.one()`: exactly one row. Raises `postgres.NoRowsError` (also a `LookupError`) or `postgres.TooManyRowsError`.
- `await cursor.first()`: the first row or `None`.
- `await cursor.all()`: a list.
- `async for row in cursor`: stream. To stop early, use `async with db.query(...) as rows:` so the cursor closes.

Types follow asyncpg/psycopg: `numeric` is `Decimal`, `timestamptz` an aware UTC `datetime`, `jsonb` decoded, `uuid` a `str`, arrays `list`. Bind `postgres.Interval(months=1)` when an interval's months matter.

## Transactions and connections

```python
async def transfer(src: int, dst: int, amount: int) -> None:
    async with db.begin() as tx:          # commits on clean exit, rolls back on raise
        await tx.exec("UPDATE accounts SET balance = balance - $1 WHERE id = $2", amount, src)
        await tx.exec("UPDATE accounts SET balance = balance + $1 WHERE id = $2", amount, dst)


async def report() -> list[dict]:
    async with db.read().begin(isolation="serializable", read_only=True, deferrable=True) as tx:
        return await tx.query("SELECT * FROM totals").all()
```

- `begin(isolation=..., read_only=..., deferrable=...)`; isolation is `"read_committed"`, `"repeatable_read"` or `"serializable"`.
- `tx = await db.begin()` then `await tx.commit()` / `await tx.rollback()` works too.
- `async with db.acquire() as conn:` holds one connection for session state (advisory locks). `conn.begin()` starts a transaction on it. Undo session state before the block ends.

## Handles

Using the declaration directly records read-write access. To pass the database to other code, take a handle; passing or aliasing `db` itself is an error (ENC0034):

```python
async def find(conn: postgres.Queryable, order_id: int):
    return await conn.query("SELECT * FROM orders WHERE id = $1", order_id).first()


async def show(order_id: int):
    return await find(db.read(), order_id)
```

`db.read(primary=False)`, `db.write()` and `db.admin()` return a `DatabaseRef`. `DatabaseRef`, `Connection` and `Transaction` implement `postgres.Queryable`; `Database` deliberately does not, so a type checker catches passing it. Writes through `read()` fail with `ErrorCode.READ_ONLY_TRANSACTION`.

## Errors

```python
async def try_create(email: str) -> bool:
    try:
        await db.exec("INSERT INTO users (email) VALUES ($1)", email)
    except postgres.DatabaseError as err:
        if err.code is postgres.ErrorCode.UNIQUE_VIOLATION:
            return False
        raise
    return True
```

`DatabaseError` (an `encore.EncoreError`) has `.code` (`ErrorCode`: `UNIQUE_VIOLATION`, `FOREIGN_KEY_VIOLATION`, `NOT_NULL_VIOLATION`, `SERIALIZATION_FAILURE`, `DEADLOCK_DETECTED`, `CONNECTION_FAILURE`, `OTHER`, ...), `.sql_state`, `.message`, `.detail`, `.constraint_name` and the other Postgres fields. Caller mistakes, such as an unsupported parameter type or a reused cursor, raise plain `encore.EncoreError`.

## ORMs and other drivers

`db.connection_string` (or a handle's) is a `postgresql://` URL to a proxy inside the process. It is only valid in a process running the SDK, and those queries skip Encore's tracing.

Django: declare the database without `migrations` and use the backend in `encore.django` (Django's PostgreSQL backend on psycopg 3). It resolves the connection when each connection opens, so it follows per-test databases:

```python
# config/settings.py
from encore.django import database
from storage.resources import db

DATABASES = {"default": database(db.admin(), CONN_MAX_AGE=0)}
```

Use `db.admin()` when Django's migrations create tables, `db.write()` otherwise. Run management commands through Encore: `encore exec -- uv run python manage.py migrate`.

SQLAlchemy (psycopg 3; add `sqlalchemy[asyncio]` and `psycopg[binary]` to the dependencies, since `create_async_engine` needs `greenlet`): read the connection string when each connection opens, not at import, so the engine follows each test's database:

```python
import psycopg
from sqlalchemy import create_engine
from sqlalchemy.ext.asyncio import create_async_engine

db = postgres.Database("inventory")  # Alembic owns the schema


def connect():
    return psycopg.connect(db.admin().connection_string)


async def connect_async():
    return await psycopg.AsyncConnection.connect(db.admin().connection_string)


engine = create_engine("postgresql+psycopg://", creator=connect)
async_engine = create_async_engine("postgresql+psycopg://", async_creator=connect_async)
```

Alembic: point `alembic/env.py`'s `run_migrations_online` at this `engine` and `Base.metadata`. Encore doesn't run Alembic, so the service runs `command.upgrade(Config("alembic.ini"), "head")` before `encore.run(app)`. Generate revisions with `encore exec -- uv run alembic revision --autogenerate -m "add sku"`. Under `encore test`, upgrade in a function-scoped fixture and create the engines with `poolclass=NullPool`, so no pooled connection carries one test's database into the next.

## Gotchas

- Store the declaration at module scope and call methods on it directly: `q = db.query` is a method value and fails to parse.
- Under `encore test`, a query outside a test (at import time, or in a session- or module-scoped fixture) raises. Keep queries inside functions.
- A connection runs one operation at a time. Close a streaming cursor before reusing its connection or transaction.
- Retry on `ErrorCode.SERIALIZATION_FAILURE` when using `"serializable"`.
