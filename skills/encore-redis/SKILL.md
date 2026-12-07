---
name: encore-redis
description: Encore Cloud SDK Redis databases - declare a cache or a persistent Redis in code and use typed command groups (strings, hashes, lists, sets, sorted sets, streams), pipelines, transactions, Lua scripts and channels, in TypeScript, Go, Python or Rust. Use for caching, rate limiting, sessions, counters, leaderboards, locks, TTLs and short-lived queues.
---

# Redis

A Redis database is declared at module or package scope with a kebab-case literal name. `encore run` runs Redis locally. The cloud gets ElastiCache on AWS or Memorystore on GCP. Every command is traced, and Encore grants each service read or write access based on the commands its code calls.

Read `references/<lang>.md` for the app's language (`typescript`, `go`, `python`, `rust`). Each SDK has its own command surface and reply conversions: use the installed SDK's API, not that of another Redis client.

## Declare it

- `persistent: true` for data that must survive and never be evicted, such as sessions, counters or queues. Leave it out for a cache whose keys may be evicted or lost on restart.
- `tags` for policies.
- Don't rename a deployed database: a new name creates a new, empty database.
- Another service, in any language, references it by name with the SDK's `named` constructor, which takes no options.

## Commands

Commands are grouped by data type: generic (keys, TTL, scan, del), string (get, set, incr, ...), bitmap, hash, list, set, sorted set, geo, stream, HyperLogLog, and channels.

- Call a command directly on its group, in one expression (`cache.string.get(key)` in TypeScript). Encore reads the command name statically to grant permissions. Storing a group in a variable is reported as an error.
- Missing keys read as null, None or an empty option.
- A read handle refuses writes and reads from a replica when one is configured. Use the SDK's read-primary handle when a read must see a write just made.
- Blocking commands (`blpop`, `bzpopmin`, `xread` with block) use a dedicated connection and return empty on timeout.
- For a command the groups don't cover, use the SDK's raw command with a literal name, marking each key argument so that the key prefix applies. Commands that change connection or server state (`FLUSHALL`, `MULTI`, `SUBSCRIBE`, `EVAL`, `SCAN` through the raw API) are refused: use the dedicated APIs.
- Pipelines batch commands into one round trip without atomicity. Transactions (`MULTI`/`EXEC`) are atomic, and optimistic transactions (`WATCH`) retry on conflict. Lua scripts have their own API.
- Use a key prefix per purpose (`ratelimit:<user>`, `session:<id>`), and always set a TTL on cache entries.

## Patterns

- **Cache-aside:** read the key. On a miss, load from Postgres, then set it with a TTL. Invalidate on write.
- **Rate limit:** `INCR` a per-window key and set its expiry when the count is 1, in a transaction or pipeline. Reject over the limit with 429.
- **Distributed lock:** `SET key token NX` with an expiry. Release only when the token matches, with a script.

Use Pub/Sub topics (`encore-pubsub`), not Redis lists or channels, for work that must survive restarts and be retried.

## Verify

1. `encore debug meta --format json` lists the Redis database.
2. Exercise the route twice with `encore check`, and confirm the second call hits the cache. The trace shows the Redis commands.
3. Inspect keys with the MCP `redis_keys` and `redis_get` tools (`encore-mcp`), or through the dashboard.
4. `encore run new` clears local Redis. Data marked persistent survives only in deployed environments.
