# Databases in Go

```go
import (
	"sdk.encore.dev/v2/storage/postgres"
	"sdk.encore.dev/v2/storage/postgres/sqlerr"
)
```

## Declare

```go
var db = postgres.NewDatabase("orders", postgres.DatabaseConfig{
	Migrations: "./migrations",
})
```

`Migrations` is relative to the declaring package's directory and cannot contain `../`. Files are named `1_create_orders.up.sql`, `2_add_status.up.sql`. Reference a database declared elsewhere with `var users = postgres.Named("users")`.

## Query

Parameters are `$1`, `$2`, ... Pass the request's `ctx` so the query joins its trace.

```go
func getOrder(ctx context.Context, id int64) (*Order, error) {
	o := &Order{ID: id}
	err := db.QueryRow(ctx, "SELECT status FROM orders WHERE id = $1", id).Scan(&o.Status)
	if errors.Is(err, postgres.ErrNoRows) {
		return nil, ErrNotFound
	}
	return o, err
}

func listOrders(ctx context.Context, status string) ([]Order, error) {
	rows, err := db.Query(ctx, "SELECT id, status FROM orders WHERE status = $1 ORDER BY id", status)
	if err != nil {
		return nil, err
	}
	defer rows.Close()
	var out []Order
	for rows.Next() {
		var o Order
		if err := rows.Scan(&o.ID, &o.Status); err != nil {
			return nil, err
		}
		out = append(out, o)
	}
	return out, rows.Err()
}

func createOrder(ctx context.Context, id int64) error {
	_, err := db.Exec(ctx, "INSERT INTO orders (id, status) VALUES ($1, 'new')", id)
	if postgres.ErrCode(err) == sqlerr.UniqueViolation {
		return ErrExists
	}
	return err
}
```

`Exec` returns an `ExecResult` with `RowsAffected()`.

## Transactions

```go
func shipOrder(ctx context.Context, id int64) error {
	tx, err := db.Begin(ctx)
	if err != nil {
		return err
	}
	defer tx.Rollback() // returns an error after Commit; ignore it

	res, err := tx.Exec(ctx, "UPDATE orders SET status = 'shipped' WHERE id = $1 AND status = 'paid'", id)
	if err != nil {
		return err
	}
	if res.RowsAffected() == 0 {
		return ErrNotFound
	}
	if _, err := tx.Exec(ctx, "INSERT INTO shipments (order_id) VALUES ($1)", id); err != nil {
		return err
	}
	return tx.Commit()
}
```

`db.BeginTx(ctx, postgres.TxOptions{Isolation: postgres.Serializable, ReadOnly: true})` sets isolation, read-only and deferrable.

## Pass the database to helpers

Call methods on the `*postgres.Database` variable directly, or pass a handle that states its privileges: `db.Read()`, `db.ReadPrimary()`, `db.Write()` or `db.Admin()`. Helpers accept `postgres.Queryable`, which both handles and `*postgres.Tx` implement:

```go
func countOrders(ctx context.Context, q postgres.Queryable) (n int64, err error) {
	err = q.QueryRow(ctx, "SELECT count(*) FROM orders").Scan(&n)
	return n, err
}

func report(ctx context.Context) (int64, error) {
	return countOrders(ctx, db.Read())
}
```

A `Read()` handle may use a replica and rejects writes (SQLSTATE 25006).

## Errors

- No row: `errors.Is(err, postgres.ErrNoRows)` (the same value as `sql.ErrNoRows`).
- Classified errors: `postgres.ErrCode(err)` returns a `sqlerr.Code`: `UniqueViolation`, `ForeignKeyViolation`, `NotNullViolation`, `CheckViolation`, `ConnectionFailure`, ... or `sqlerr.Other`.
- Server details: `errors.As(err, &pgErr)` with `var pgErr *postgres.Error` gives `DatabaseCode` (SQLSTATE), `ConstraintName`, `TableName`, `Detail`.

## pgx, database/sql and ORMs

`ConnectionString()` returns a DSN through Encore's local proxy, for pgx, `database/sql`, sqlc, GORM or bun. Queries through it are not traced. Open the pool once:

```go
var (
	poolOnce sync.Once
	pool     *pgxpool.Pool
	poolErr  error
)

func pgxPool(ctx context.Context) (*pgxpool.Pool, error) {
	poolOnce.Do(func() {
		dsn, err := db.ConnectionString()
		if err != nil {
			poolErr = err
			return
		}
		pool, poolErr = pgxpool.New(ctx, dsn)
	})
	return pool, poolErr
}
```

For `database/sql`, import `_ "github.com/jackc/pgx/v5/stdlib"` and `sql.Open("pgx", dsn)`. A read handle's `ConnectionString()` connects read-only. Under `encore test`, `ConnectionString()` called from a test returns that test's database; a pool opened at package init shares one database across the package's tests.

Keep schema changes in Encore's migration files, not in GORM's `AutoMigrate`. The files use golang-migrate's naming, so tools that write it fit:

- sqlc reads the schema straight from the directory (`schema: migrations` in `sqlc.yaml`) and skips down files. Give the generated package a `pgxpool.Pool` opened on the DSN.
- Atlas generates a migration from a desired schema, planning against the shadow database:

```bash
atlas migrate hash --dir "file://migrations?format=golang-migrate"   # once
atlas migrate diff add_created_at --dir "file://migrations?format=golang-migrate" \
  --to file://schema.sql --dev-url "$(encore postgres conn-uri --database orders --shadow)"
```

Encore applies a new migration on the next `encore run`, or with `encore postgres migrate --database orders --up` while the app runs. It ignores `atlas.sum`.

## Gotchas

- Declare databases in a package-level `var` with literal arguments. A `NewDatabase` call inside a function fails to build.
- Don't alias the database variable or pass `*postgres.Database` to a function (ENC0034). Pass `db.Read()`/`db.Write()` instead.
- Parameterize every value. Never build SQL with `fmt.Sprintf` or `+` from input.
- Close `Rows` (`defer rows.Close()`) and check `rows.Err()` after the loop.
- Under `encore test`, call `encoretest.Begin(t)` and pass its `ctx` so each test gets its own database (see `encore-testing`).
