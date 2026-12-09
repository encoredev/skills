# Redis in Python

```python
from encore.storage import redis
```

## Declare

```python
# sessions/cache.py
from encore.storage import redis

cache = redis.Database("cache")                       # may evict and lose data
sessions = redis.Database("sessions", persistent=True)
```

`Database(name, /, *, persistent=False, tags=None)`. Reference another service's database with `redis.Database.named("cache")` at module scope.

## Commands

Commands live on families: `generic`, `string`, `bitmap`, `geo`, `hash`, `json`, `list`, `set`, `sorted_set`, `stream`, `hyperloglog`, `pubsub`. All are async. Keep family and command together in one expression (`cache.string.get(...)`) so Encore can work out the permissions.

```python
async def remember(user_id: str, token: str) -> None:
    await sessions.string.set(f"session:{user_id}", token, ex=3600)


async def lookup(user_id: str):
    return await sessions.string.get[str](f"session:{user_id}")   # str | None


async def hit(page: str) -> int:
    return await cache.string.incr(f"hits:{page}")


async def forget(user_id: str) -> int:
    return await sessions.generic.delete(f"session:{user_id}")
```

- Keys are `str`. Values accept `bytes`, `str`, `int`, `float` or a `RedisValue` class. `bool` is not a value.
- Reads return `bytes` by default. Pick a decoder with a subscript: `get[str]`, `get[int]`, `get[float]`, `lrange[str]`, `hgetall[User]`.
- `string.set(key, value, *, ex, px, exat, pxat, keepttl, nx, xx, get)` returns `None`; with `nx` or `xx` it returns `b"OK"` or `None`; with `get=True` the previous value.
- Multi-value commands are variadic with tuples for pairs: `hash.hset("user:1", ("name", "Ada"), ("plan", "pro"))`, `string.mget("a", "b")`.
- Blocking pops (`list.blpop`, `sorted_set.bzpopmin`, ...) take a keyword-only `timeout` in seconds and return `None` on timeout.
- `generic.scan_iter()`, `hash.hscan_iter`, `set.sscan_iter`, `sorted_set.zscan_iter` iterate a cursor to the end.

A `RedisValue` is any class with `encode(self) -> bytes` and a classmethod `decode(cls, data: bytes)`:

```python
import json
from dataclasses import dataclass


@dataclass
class Profile:
    name: str

    def encode(self) -> bytes:
        return json.dumps({"name": self.name}).encode()

    @classmethod
    def decode(cls, data: bytes) -> "Profile":
        return cls(**json.loads(data))


async def save_profile(user_id: str, profile: Profile):
    await cache.string.set(f"profile:{user_id}", profile)
    return await cache.string.get[Profile](f"profile:{user_id}")
```

## Pipelines and transactions

```python
async def count_visit(page: str) -> int:
    pipe = cache.pipeline()               # one round trip, not atomic
    hits = pipe.string.incr(f"hits:{page}")
    pipe.generic.expire(f"hits:{page}", 86400)
    await pipe.execute()
    return hits.value


async def publish_price(sku: str, price: int) -> None:
    tx = cache.transaction()              # MULTI/EXEC: all or nothing
    tx.string.set(f"price:{sku}", price)
    tx.string.incr("prices:version")
    await tx.execute()
```

Queued commands return `Queued` handles; read `.value` after `execute()`. A failed command makes `execute()` raise `redis.BatchError`, and its `.value` raises the command's own error. Blocking commands can't be queued.

For optimistic locking, `await cache.watch(["balance"], body)` runs `body(conn, tx)` and retries when a watched key changes. `async with cache.acquire() as conn:` checks out a dedicated connection.

## Scripts and raw commands

```python
RELEASE = redis.Script(
    'if redis.call("get", KEYS[1]) == ARGV[1] then '
    'return redis.call("del", KEYS[1]) end return 0'
)


async def release(job: str, token: str):
    return await cache.script(RELEASE).key(f"lock:{job}").arg(token).invoke()


async def freq(key: str):
    return await cache.command("OBJECT").arg("FREQ").key(key).invoke()
```

- Declare a `Script` at module scope; `read_only=True` runs it with `EVALSHA_RO`.
- Pass every key with `.key()`: only those get Encore's key prefix.
- `command(name)` takes a string literal. The runtime raises `redis.CommandRefused` for a key not passed through `.key()`, a command that escapes the database, or one with a dedicated API (`MULTI`, `SUBSCRIBE`, `EVAL`, `SCAN`, ...). Server errors raise `redis.ServerError` with `.code` (such as `"WRONGTYPE"`).

## Channels

```python
async def announce(message: str) -> int:
    return await cache.pubsub.publish("events", message)


async def listen() -> None:
    async with await cache.pubsub.subscribe[str]("events") as messages:
        async for message in messages:
            print(message.channel, message.payload)
```

Use `psubscribe` for glob patterns. Redis channels are fire-and-forget and separate from `encore.pubsub` topics; use a topic for durable delivery.

## Handles

Pass handles, not the declaration: `cache.read()` returns a `ReadOnlyDatabaseRef` that reads from a replica when one is configured and rejects write commands; `cache.read(primary=True)` reads only from the primary; `cache.write()` returns a `DatabaseRef`. Store a family in a variable only from a handle (`strings = cache.read().string`).

## Gotchas

- `cache.connection_string` grants broad access and skips key prefixes and tracing. Prefer the SDK.
- The local emulator does not implement RedisJSON; the `json` family needs a server that has it.
- Typed reads raise on bad data (malformed UTF-8, a non-integer for `get[int]`) instead of returning `None`.
