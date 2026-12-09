# ClickHouse in Go

```go
import "sdk.encore.dev/v2/storage/clickhouse"
```

## Declare

```go
var Events = clickhouse.NewDatabase("events", clickhouse.DatabaseConfig{
	Migrations: "./migrations",
	Tags:       map[string]string{"data": "pii"},
})
```

Call `NewDatabase` in a package-level `var` with literal arguments. Bind a database declared in another service with `clickhouse.Named("events")`.

## Query

Name each parameter and its type in the SQL and pass the value with `clickhouse.Param`. `clickhouse.Settings{...}` and `clickhouse.QueryID(id)` go among the same trailing arguments:

```go
func TopPaths(ctx context.Context, userID uint64, since time.Time) (map[string]uint64, error) {
	rows, err := Events.Read().Query(ctx, `
		SELECT path, count() AS views
		FROM page_views
		WHERE user_id = {user:UInt64} AND at >= {since:DateTime64(3)}
		GROUP BY path`,
		clickhouse.Param("user", userID),
		clickhouse.Param("since", since),
		clickhouse.Settings{"max_execution_time": 10, "max_threads": 4},
		clickhouse.QueryID("top-paths-"+strconv.FormatUint(userID, 10)))
	if err != nil {
		return nil, err
	}
	defer rows.Close()
	out := map[string]uint64{}
	for rows.Next() {
		var path string
		var views uint64
		if err := rows.Scan(&path, &views); err != nil {
			return nil, err
		}
		out[path] = views
	}
	return out, rows.Err()
}
```

- A positional argument is an error: every value goes through `clickhouse.Param`.
- `Param` takes `nil` (for `Nullable`), bools, numbers, strings, `[]byte`, `time.Time`, `[16]byte` or a `TextMarshaler` (UUID), `net.IP`/`netip.Addr`, `*big.Int`, `json.RawMessage`, slices, maps, pointers and `driver.Valuer`. Pass decimals as strings.
- `Settings` values may be strings, bools (sent as `1`/`0`), numbers or `time.Duration` (sent in seconds).
- `Query` streams rows. Close `rows` (`defer rows.Close()`) and check `rows.Err()`. Closing early or canceling `ctx` cancels a read-only query.
- `QueryRow(...).Scan(...)` returns `clickhouse.ErrNoRows` (also matches `sql.ErrNoRows`) or an error of kind `clickhouse.TooManyRows`.
- `Exec` runs a statement and returns an `ExecResult`.

## Insert

```go
type PageView struct {
	At      time.Time `ch:"at"`
	UserID  uint64    `ch:"user_id"`
	Path    string    `ch:"path"`
	Referer *string   `ch:"referer"`
}

func Record(ctx context.Context, views []PageView) error {
	_, err := Events.Insert(ctx, "page_views", views,
		clickhouse.Settings{"async_insert": 1, "wait_for_async_insert": 1})
	return err
}
```

- `rows` is a slice of structs, struct pointers or `map[string]any`. Fields map by `ch` tag, then `json` tag, then field name. `"-"` skips a field. A missing key or `nil` takes the column default.
- Options are `clickhouse.Settings` and `clickhouse.QueryID`. Pass `Date` columns as `"2006-01-02"` strings, not `time.Time`.
- Binary data: `Exec` a parameterized `INSERT … VALUES`.
- `Insert` and `Exec` return `ExecResult` with `RowsWritten`, `BytesWritten`, `RowsRead`, `BytesRead`, `ResultRows`, `Elapsed` and `QueryID`.

## Handles and errors

```go
func countViews(ctx context.Context, db clickhouse.DatabaseRef) (n uint64, err error) {
	err = db.QueryRow(ctx, "SELECT count() FROM page_views").Scan(&n)
	return n, err
}

n, err := countViews(ctx, Events.Read())
```

- `Read()`, `Write()` and `Admin()` return a `clickhouse.DatabaseRef`. Pass that to helpers. Don't alias `Events` or pass `*clickhouse.Database`.
- `Events.Read().ConnectionString()` returns a URL for `clickhouse-go` over HTTP. Those queries aren't traced.
- Errors are `*clickhouse.Error` with `Kind` (`Server`, `Unavailable`, `Canceled`, `Decode`, `InvalidArgument`, `NoRows`, `TooManyRows`), `Code` and `Name`. A canceled `ctx` returns the context's error.

```go
if errors.Is(err, &clickhouse.Error{Kind: clickhouse.Server, Name: "UNKNOWN_TABLE"}) {
	// the table is missing
}
```

## Tests

A test that calls `encoretest.Begin(t)` and passes its `ctx` gets its own migrated database (`encore-testing`).
