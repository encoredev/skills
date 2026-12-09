# Testing in Go

```go
import (
	"sdk.encore.dev/v2/encoretest"
	"sdk.encore.dev/v2/encoretest/system" // system tests only
)
```

Write ordinary `go test` tests and run them with `encore test`, which provisions the infrastructure. `encore test` runs `go test ./...` in each service (or its `test.packages`). To pass flags, give the command: `encore test go test -v -run TestPlaceOrder ./orders/...`.

## Isolate each test

`encoretest.Begin(t)` gives the test its own databases, Redis databases, buckets and Pub/Sub recorder, and returns a context bound to them. Pass that `ctx` to everything:

```go
func TestPlaceOrder(t *testing.T) {
	t.Parallel()
	ctx := encoretest.Begin(t)

	if err := placeOrder(ctx, "o1"); err != nil {
		t.Fatal(err)
	}

	msgs := encoretest.Published(ctx, OrdersPlaced)
	if len(msgs) != 1 || msgs[0].Data.OrderID != "o1" {
		t.Fatalf("published %+v", msgs)
	}
	if n, err := encoretest.Deliver(ctx, SendReceipt); err != nil || n != 1 {
		t.Fatalf("delivered %d, %v", n, err)
	}

	var sent bool
	if err := db.QueryRow(ctx, "SELECT receipt_sent FROM orders WHERE id = $1", "o1").Scan(&sent); err != nil || !sent {
		t.Fatalf("receipt_sent = %v, %v", sent, err)
	}
}
```

Databases start empty and migrated. A subtest shares its parent's resources unless it calls `Begin` itself. A call with `context.Background()` still finds the test from the test's goroutines, but fails when several tests run in parallel; pass `ctx`.

## Test HTTP handlers

Call the handler directly with a request built from the test's context:

```go
func TestHandler(t *testing.T) {
	ctx := encoretest.Begin(t)
	req := httptest.NewRequestWithContext(ctx, "POST", "/orders/o2", nil)
	req.SetPathValue("id", "o2")
	rec := httptest.NewRecorder()
	handlePlace(rec, req)
	if rec.Code != http.StatusCreated {
		t.Fatalf("status %d: %s", rec.Code, rec.Body)
	}
}
```

Set path values with `req.SetPathValue` when calling a `ServeMux` handler directly, or route through the mux with `mux.ServeHTTP(rec, req)`.

In an `encore-api` service, call the methods directly, or serve the bound tree with `httptest.NewServer(API.Bind(svc))`. Test stream endpoints in memory with `apitest.StreamIn`, `StreamOut` and `StreamInOut` from `framework.encore.dev/v2/api/apitest`.

## Pub/Sub

In unit tests, publishing records messages and nothing is delivered. `encoretest.Published(ctx, topic)` returns `[]pubsub.Message[T]`. `encoretest.Deliver(ctx, sub)` runs the handler on undelivered messages in order and returns how many it handled; it stops at the first handler error, which leaves that message for the next `Deliver` with `DeliveryAttempt` raised. Keep the subscription in a variable (`var SendReceipt = pubsub.NewSubscription(...)`) so the test can name it.

## Secrets and config

Tests read `secrets.test.toml` and `<name>.test.config.toml`. Override one test's values:

```go
encoretest.SetSecret(t, stripeKey, "sk_test_123")
c := checkout.Get() // start from the current value: the override must pass the config's validation
c.MaxItems = 1
encoretest.SetConfig(t, checkout, c)
```

Overrides last until the test ends. They are per test when the test called `Begin`; without `Begin` they are process-wide and can't be used in parallel tests.

## Fixtures

```go
var seeded = encoretest.NewFixture("orders.seeded", func(ctx context.Context) error {
	_, err := db.Exec(ctx, "INSERT INTO orders (id) VALUES ('o1'), ('o2')")
	return err
})

func TestWithFixture(t *testing.T) {
	t.Parallel()
	ctx := encoretest.Begin(t, encoretest.WithFixture(seeded))
	// both orders exist in this test's own copy
}
```

Setup runs once per run; each test gets a writable copy. `seeded.Extend(name, fn)` builds on a fixture. `encoretest.UseFixture(f)` in `TestMain` or `init` sets a default; `encoretest.WithoutFixture()` opts out.

## Calls to other services

Unit tests run one service. Calls through `services.NewClient` or generated clients return 501. Inject the dependency behind an interface and fake it, returning `services.NewCallError(services.NotFound, "no such user")` for error paths. Or point a generated client at an `httptest.Server`: `&catalogopenapi.Client{BaseURL: srv.URL}`.

## System tests

A directory with `encore.systest.json` (`{"name": "checkout", "lang": "go"}`) holds tests that run against the whole app. Services start on demand; subscriptions deliver for real.

```go
var orders = services.NewClient("orders")
var ordersDB = postgres.Named("orders")

func TestCheckout(t *testing.T) {
	t.Parallel()
	ctx := encoretest.Begin(t)

	resp, err := orders.Post(ctx, "/orders/o1", "application/json", strings.NewReader("{}"))
	if err != nil {
		t.Fatal(err)
	}
	resp.Body.Close()
	if resp.StatusCode != http.StatusCreated {
		t.Fatalf("status %d", resp.StatusCode)
	}

	system.Settled(ctx, system.Within(10*time.Second)) // fails the test on timeout

	var sent bool
	if err := ordersDB.QueryRow(ctx, "SELECT receipt_sent FROM orders WHERE id = $1", "o1").Scan(&sent); err != nil || !sent {
		t.Fatalf("receipt_sent = %v, %v", sent, err)
	}
	if errs := system.Telemetry(ctx).Errors(); len(errs) > 0 {
		t.Fatalf("errors: %v", errs)
	}
}
```

- `system.URL(ctx, "api")` and `system.Headers(ctx)` reach a gateway or frontend with your own HTTP client.
- `system.Telemetry(ctx)` returns `Requests()`, `Deliveries()`, `Queries()`, `Publishes()`, `Errors()`, `LostContext()` and `Shape()`.
- `system.Browser(ctx)` drives a managed headless Chromium (with `encoretest/system/chromedp`).
- `Published`, `Deliver`, `SetSecret` and `SetConfig` don't work in system tests. Services read `secrets.test.toml` and test config files.
- Set `"data": "shared"` in `encore.systest.json` when tests rely on background workers.

## Gotchas

- Run tests with `encore test`. Plain `go test` has no infrastructure, and `Begin` fails.
- Call `Begin` before touching any resource, and pass its `ctx`.
- `t.Parallel()` is safe with `Begin`. Don't use `SetSecret`/`SetConfig` without `Begin` in parallel tests.
- Retries, ack deadlines and dead letters don't apply to `Deliver`. Test retry logic by calling `Deliver` again after an error.
- A goroutine started by a handler that drops the request `ctx` loses the test's resources in system tests. Use `context.WithoutCancel(ctx)`.
