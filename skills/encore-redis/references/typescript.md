# Redis in TypeScript

```ts
import { Database } from "@encore.dev/sdk/storage/redis";
```

Alias it (`import { Database as RedisDatabase } ...`) when the file also imports the Postgres `Database`.

## Declare a database

```ts
const cache = new Database("orders-cache");                 // evictable cache (default)
const ledger = new Database("ledger", { persistent: true }); // durable, never evicted
```

Declare at module scope with a kebab-case literal name. Options are literals: `persistent`, `tags`. Bind one declared elsewhere (any language) with `Database.named("sessions")`; it takes no options.

## Commands

Commands live in groups: `generic`, `string`, `bitmap`, `hash`, `list`, `set`, `sortedSet`, `geo`, `stream`, `hyperloglog`, `pubsub`. The SDK's own command names, not another client's:

```ts
await cache.string.set(`name:${user}`, "Ada");
await cache.string.setEx(`otp:${user}`, code, 300);                // seconds
const isNew = await cache.string.setNx(`lock:${user}`, "1");        // boolean
const ok = await cache.string
  .setOptions(`lock:${user}`, "1", { condition: "nx", expiry: { ex: 30 } })
  .text();                                                          // "OK" or null
const visits = await cache.string.incr(`visits:${user}`, 1);        // delta is required
await cache.generic.expire(`visits:${user}`, 60);
await cache.generic.del(`name:${user}`, `otp:${user}`);

await cache.hash.hset(`user:${user}`, "seen", Date.now());
await cache.hash.hsetMultiple(`user:${user}`, { plan: "pro", seats: 3 });
await cache.sortedSet.zadd("leaderboard", user, 42);               // member, then score
await cache.list.lpush("queue", "job-1");

for await (const key of cache.generic.scan({ pattern: "user:*" })) {
  // keys come back without Encore's internal prefix
}
```

Values (`RedisArg`) are `string | number | bigint | Buffer | Uint8Array`. Serialize objects yourself (`JSON.stringify`) and read them back with `.json<T>()`.

Call each command in the same expression that names its group. Encore reads the command name statically to grant read or write access, so storing `cache.string` in a variable or passing it around is an error.

## Reading replies

Commands with a fixed reply resolve to it (`incr` → `number`, `setNx` → `boolean`, `strlen` → `number`). The rest return a `ReplyPromise`; pick a converter. Missing keys give `null`:

```ts
const name = await cache.string.get("name:1").text();                // string | null
const n = await cache.string.get("visits:1").number();               // number | null
const profile = await cache.string.get("profile:1").json<Profile>(); // Profile | null
const many = await cache.string.mget("a", "b").optionalTexts();      // (string | null)[]
const fields = await cache.hash.hgetall("user:1").textMap();         // Record<string, string>
const top = await cache.sortedSet.zrevrangeWithscores("leaderboard", 0, 9).scoredMembers();
```

Other converters: `bytes()`, `bigint()`, `bool()`, `value()`, `replies()`, `texts()`, `numbers()`, `bools()`, `streamEntries()`, `streams()`, `streamPending()`, `streamInfo()`, `streamAutoClaim()`, `geoPositions()`, `geoRadius()`.

Blocking commands (`list.blpop(keys, timeoutSeconds)`, `sortedSet.bzpopmin`, `stream.xreadBlock`) use a dedicated connection and resolve to `null` on timeout.

## Pipelines and transactions

```ts
const pipe = cache.pipeline();          // one round trip, not atomic
pipe.string.get("name:1");
pipe.string.get("name:2");
const [first, second] = await pipe.exec();
first.text(); // Reply converters are synchronous

const tx = ledger.transaction();        // MULTI/EXEC; nothing is sent until exec()
tx.string.incr("hits", 1);
tx.hash.hset("user:1", "seen", Date.now());
const [hits] = await tx.exec();

const remaining = await ledger.watch(["balance"], async (conn, wtx) => {
  const balance = (await conn.string.get("balance").number()) ?? 0;
  wtx.string.set("balance", balance - 10);
  return balance - 10;
}); // retries if "balance" changes before EXEC
```

Queuing a command returns its group again (so calls chain), not a result; read results from `exec()`, in queue order. For manual WATCH/UNWATCH, `await using conn = await ledger.acquire()`.

## Lua scripts and raw commands

```ts
import { Script } from "@encore.dev/sdk/storage/redis";

const decrIfPositive = new Script(`
  local v = tonumber(redis.call("GET", KEYS[1]) or "0")
  if v <= 0 then return 0 end
  return redis.call("DECR", KEYS[1])
`); // Script.readOnly(src) for scripts that run on read handles

const left = await ledger.script(decrIfPositive).key("stock:sku-1").invoke().number();
const freq = await cache.command("OBJECT").arg("FREQ").key("hot").invoke().number();
```

Pass every key through `.key()` so Encore prefixes it. `command()` needs a literal name and refuses commands that touch connection state or other databases (`MULTI`, `SUBSCRIBE`, `EVAL`, `SCAN`, `FLUSHALL`).

## Channels

```ts
await cache.pubsub.publish("chat:lobby", "hello");

const sub = await cache.pubsub.subscribe("chat:lobby"); // psubscribe for patterns
for await (const msg of sub) {
  console.log(msg.channel, msg.text()); // msg.payload is a Buffer; msg.json<T>() parses
}
// leaving the loop or sub.close() closes the connection
```

Channels are fire-and-forget. Use `encore-pubsub` for durable messages.

## Handles

```ts
import { type ReadOnlyDatabaseRef } from "@encore.dev/sdk/storage/redis";

function nameOf(db: ReadOnlyDatabaseRef, user: string) {
  return db.string.get(`name:${user}`).text();
}
await nameOf(cache.read(), "u1"); // readPrimary() skips replicas; write() gives a DatabaseRef
```

## Errors

Server errors throw `ServerError` with `code` (`"WRONGTYPE"`) and `serverMessage`. Pipeline and transaction failures throw `BatchError` with every reply in `replies`.

## Gotchas

- `connectionString` (on `Database` and `DatabaseRef`) hands an external client the server, but it bypasses the key prefix and tracing: keys it writes won't match keys the SDK writes.
- Under `encore test`, each test gets its own key namespace; nothing carries over between tests.
- Don't port ioredis/node-redis calls one to one: names and argument orders differ (`incr(key, delta)`, `zadd(key, member, score)`, `scan({ pattern })`). Check the installed declarations.
