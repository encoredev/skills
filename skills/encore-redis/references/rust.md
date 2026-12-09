# Redis in Rust

```rust
use encore::storage::redis::{self, Database, Json};
```

## Declare

```rust
static SESSIONS: Database = Database::new("sessions");
static LEDGER: Database = Database::new("ledger").persistent(); // never evicted
static CACHE: Database = Database::named("cache");              // declared by another service
```

Module-level `static`, string-literal name. Options: `.persistent()`, `.tag(k, v)`. Without `.persistent()` the database behaves as a cache: entries may be evicted or lost on restart.

## Commands

Commands are grouped by type: `string()`, `hash()`, `list()`, `set()`, `sorted_set()`, `stream()`, `geo()`, `bitmap()`, `hyperloglog()`, `pubsub()`, and `generic()` for key commands. Names follow the `redis` crate. Every call returns `Result<_, encore::Error>`, so `?` works in handlers that return `encore::Error`. Choose the return type at the call site:

```rust
async fn touch(user: &str) -> Result<Option<String>, encore::Error> {
    SESSIONS.string().set_ex(format!("sess:{user}"), "token", 3600).await?;
    let visits: i64 = SESSIONS.string().incr(format!("visits:{user}"), 1).await?;
    SESSIONS.generic().expire(format!("visits:{user}"), 86_400).await?;
    SESSIONS.hash().hset("user:1", "name", "ada").await?;
    let fields: std::collections::HashMap<String, String> = SESSIONS.hash().hgetall("user:1").await?;
    SESSIONS.generic().del(format!("old:{user}")).await?;
    SESSIONS.string().get(format!("name:{user}")).await // Option<_> tells a missing key apart
}
```

Store structs as JSON with the `Json` wrapper. A missing key decodes as `null`, so read `Json<Option<T>>`:

```rust
SESSIONS.string().set(format!("session:{id}"), Json(&session)).await?;
let Json(session): Json<Option<Session>> = SESSIONS.string().get(format!("session:{id}")).await?;
```

`set_options(key, value, redis::SetOptions::default().conditional_set(redis::ExistenceCheck::NX).with_expiration(redis::SetExpiry::EX(30)))` covers `SET NX EX` and friends. Iterate keys with `SESSIONS.generic().scan::<String>(redis::ScanOptions::default().pattern("sess:*"))` and `next().await`; `hscan`, `sscan`, `zscan` work the same.

Call each command directly on the group expression (`SESSIONS.string().get(..)`). Storing a group in a variable is a parse error: Encore reads the calls to grant access.

## Pipelines and transactions

```rust
let mut pipe = SESSIONS.pipeline(); // one round trip, not atomic
pipe.string().get("name:1");
pipe.string().get("name:2");
let (first, second): (Option<String>, Option<String>) = pipe.exec().await?;

let mut tx = LEDGER.transaction(); // MULTI/EXEC; nothing is sent until exec
tx.string().incr("hits", 1);
tx.hash().hset("user:1", "seen", now);
let (hits, _): (i64, u64) = tx.exec().await?;
```

Optimistic locking with `WATCH`: `watch` retries the body until the watched keys stay unchanged (up to 64 attempts, then `ErrCode::Aborted`):

```rust
let left: i64 = LEDGER
    .watch("balance", async |conn, tx| {
        let balance: i64 = conn.string().get("balance").await?;
        tx.string().set("balance", balance - 10);
        Ok(balance - 10)
    })
    .await?;
```

## Lua scripts

```rust
use encore::storage::redis::Script;

static RELEASE: Script = Script::new(r#"
    if redis.call("get", KEYS[1]) == ARGV[1] then
        return redis.call("del", KEYS[1])
    end
    return 0
"#);

async fn release(job: &str, token: &str) -> Result<bool, encore::Error> {
    SESSIONS.script(&RELEASE).key(format!("lock:{job}")).arg(token).invoke().await
}
```

Pass every key the script touches through `.key(..)`: only `KEYS` get the database's key prefix. A key hardcoded in the script or built from `ARGV` escapes isolation. `Script::read_only(..)` declares a script that can run on a read handle.

## Channels

```rust
let receivers: u64 = SESSIONS.pubsub().publish("chat:lobby", "hi").await?;
let mut sub = SESSIONS.pubsub().subscribe("chat:lobby").await?; // or psubscribe("chat:*")
while let Some(msg) = sub.next().await {
    let text: String = msg.payload()?;
    tracing::info!(channel = %msg.channel, text = %text, "message");
}
```

A message reaches only current subscribers. Dropping the subscription unsubscribes. For delivery that survives restarts, use Encore Pub/Sub (`encore-pubsub`).

## Other commands and handles

- `SESSIONS.command("OBJECT").arg("FREQ").key("hot").invoke::<i64>().await?` runs a command without a typed method. The name is a string literal, and every key goes through `.key(..)`. `MULTI`, `SUBSCRIBE`, `EVAL`, `SCAN`, `FLUSHALL` and similar are refused.
- To pass the database to other code: `SESSIONS.write()` (`DatabaseRef`), `SESSIONS.read()` or `SESSIONS.read_primary()` (`ReadOnlyDatabaseRef`, which refuses writes before sending them).
- Blocking commands (`blpop`, `bzpopmin`, `xread_block`) run on a connection of their own; dropping the future cancels them. They can't go in a pipeline or transaction.

## Gotchas

- Keys are prefixed per database and per test, and the prefix is stripped from replies. `connection_string()` bypasses the prefix: an external client sees the raw prefixed keys.
- Server errors (`WRONGTYPE`, script errors) are `ErrCode::Internal`; connection failures `ErrCode::Unavailable`; an aborted transaction `ErrCode::Aborted`.
- Under `encore test` each test gets an empty database of its own.
