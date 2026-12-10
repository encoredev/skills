# Redis in Go

```go
import "sdk.encore.dev/v2/storage/redis"
```

## Declare

```go
var cache = redis.NewDatabase("cache", redis.DatabaseConfig{})

var ledger = redis.NewDatabase("ledger", redis.DatabaseConfig{Persistent: true})
```

Without `Persistent`, the database is a cache: keys may be evicted or lost on restart. Reference a database declared elsewhere with `redis.Named("cache")`.

## Commands

Commands live on typed groups: `String`, `Hash`, `List`, `Set`, `SortedSet`, `Stream`, `Geo`, `Bitmap`, `HyperLogLog`, `Pubsub` and `Generic` (any key). Methods are named after the Redis command.

```go
if err := cache.String.SetEx(ctx, "user:"+id, body, 300); err != nil { // TTL in seconds
	return err
}
name, err := cache.String.Get(ctx, "user:"+id).Text()
if errors.Is(err, redis.ErrNil) {
	// cache miss
} else if err != nil {
	return err
}

visits, err := cache.String.Incr(ctx, "visits:"+id, 1)
created, err := cache.String.SetNx(ctx, "lock:"+id, "owner-1")
reply := cache.String.SetOptions(ctx, "k", "v", redis.SetOptions{Condition: redis.NX, Expiry: redis.SetExpiryEx(60)})
_, err = cache.Generic.Expire(ctx, "visits:"+id, 3600)
_, err = cache.Generic.Del(ctx, "user:"+id)

_, err = cache.Hash.Hset(ctx, "user:1", "name", "Ada")
fields, err := cache.Hash.Hgetall(ctx, "user:1").TextMap()
_, err = cache.SortedSet.Zincr(ctx, "leaderboard", "ada", 10)
top, err := cache.SortedSet.ZrangeWithscores(ctx, "leaderboard", 0, 9).ScoredMembers()
n, err := cache.List.Rpush(ctx, "jobs", "a", "b")

for key, err := range cache.Generic.Scan(ctx, redis.ScanOptions{Pattern: "user:*"}) {
	if err != nil {
		return err
	}
	slog.InfoContext(ctx, "cached user", "key", key)
}
```

Commands with one reply type return it directly (`Incr` returns `int64`). Others return a `redis.Reply`; decode it with `Text`, `Bytes`, `Int64`, `Float64`, `Bool`, `Texts`, `TextMap`, `OptionalTexts`, `ScoredMembers`, ... A missing key gives `redis.ErrNil`.

For a command without a typed method, use `Command` and mark keys with `Key`:

```go
freq, err := cache.Command("OBJECT").Arg("FREQ").Key("hot").Invoke(ctx).Int64()
```

## Pipelines and transactions

A pipeline sends queued commands in one round trip. It is not atomic:

```go
pipe := cache.Pipeline()
pipe.String.Get("page:home")
pipe.String.Get("page:about")
replies, err := pipe.Exec(ctx) // replies in queue order; err is the first command's error, and each reply has its own
```

A transaction (MULTI/EXEC) runs atomically:

```go
tx := ledger.Transaction()
tx.String.Incr("balance:a", -10)
tx.String.Incr("balance:b", 10)
_, err := tx.Exec(ctx)
```

For read-modify-write, `Watch` retries the body until no watched key changed:

```go
err := ledger.Watch(ctx, []string{"balance"}, func(ctx context.Context, conn *redis.Conn, tx *redis.WatchedTransaction) error {
	balance, err := conn.String.Get(ctx, "balance").Int64()
	if err != nil {
		return err
	}
	if balance < amount {
		return errors.New("insufficient funds")
	}
	tx.String.Set("balance", balance-amount)
	return nil
})
```

## Lua scripts

Declare the script at package scope and pass every key through `Key`:

```go
var release = redis.NewScript(`
	if redis.call("get", KEYS[1]) == ARGV[1] then
		return redis.call("del", KEYS[1])
	end
	return 0
`)

func unlock(ctx context.Context, job, token string) (bool, error) {
	return cache.Script(release).Key("lock:" + job).Arg(token).Invoke(ctx).Bool()
}
```

`redis.NewReadOnlyScript` declares a script that can run on a read-only handle.

## Channels

```go
_, err := cache.Pubsub.Publish(ctx, "events", "hello")

sub, err := cache.Pubsub.Subscribe(ctx, "events")
if err != nil {
	return err
}
defer sub.Close()
for {
	msg, err := sub.Next(ctx) // or range over sub.Messages()
	if err != nil {
		return err
	}
	slog.InfoContext(ctx, "got", "channel", msg.Channel, "payload", string(msg.Payload))
}
```

Redis channels reach only subscribers connected at that moment. Use `encore-pubsub` for durable delivery.

## Pass the database to helpers

```go
func nameOf(ctx context.Context, db redis.ReadOnlyDatabaseRef, id string) (string, error) {
	return db.String.Get(ctx, "name:"+id).Text()
}

func greet(ctx context.Context, id string) (string, error) {
	return nameOf(ctx, cache.Read(), id)
}
```

`cache.Write()` returns a `redis.DatabaseRef`; `cache.Read()` and `cache.ReadPrimary()` return a `redis.ReadOnlyDatabaseRef`, which refuses writes.

## Gotchas

- Call commands on the group field directly: `cache.String.Get(...)`. Storing `cache.String` in a variable or passing `*redis.Database` fails to parse (ENC0034).
- Encore prefixes every key per database. A script that touches a key not passed through `Key` bypasses the prefix. A client opened from `ConnectionString()` sees the raw, prefixed keys.
- Expiry arguments are whole seconds (`SetEx`, `Expire`) or milliseconds (`Pexpire`, `SetExpiryPx`), not `time.Duration`. Blocking commands such as `Blpop` take a `time.Duration` timeout.
- `Command` refuses MULTI, SUBSCRIBE, EVAL, SCAN, FLUSHALL and similar with an error wrapping `redis.ErrRefused`. Use the dedicated APIs.
- Separate `redis.ErrNil` (missing) from other errors. Treat other errors as infrastructure failures.
