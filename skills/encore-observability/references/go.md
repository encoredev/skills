# Observability in Go

```go
import (
	"log/slog"

	"sdk.encore.dev/v2/metrics"
	"sdk.encore.dev/v2/tracing"
)
```

No OpenTelemetry setup is needed. `encore.Run` and `encore.Start()` install Encore's log handler as `slog`'s default and register its tracer provider and propagator as OpenTelemetry's globals. The SDK records infrastructure spans and exports metrics.

## Logging

Use `log/slog` with the request's context, so each line carries the trace and span IDs:

```go
slog.InfoContext(ctx, "order placed", "order_id", id, "total", total)
slog.ErrorContext(ctx, "order failed", "order_id", id, "err", err)
```

Pass variable data as key-value pairs, not in the message. `slog.With(...)` returns a logger with shared fields. The standard `log` package also works.

For a separate logger with its own name, level or source location:

```go
var billingLog = slog.New(env.NewLogHandler(&env.LogHandlerOptions{
	Name:      "billing",
	Level:     slog.LevelDebug,
	AddSource: true,
}))
```

`env` is `sdk.encore.dev/v2/env`. `ENCORE_LOG_FORMAT` (`pretty`, `json`, `gcp`, `off`) and `ENCORE_NOLOG` change the output.

## Tracing

Requests served through `encore.Run` or `tracing.Middleware` get a server span (see `encore-service`). Database, Redis, bucket, Pub/Sub and service calls get spans automatically when you pass the request's `ctx`. Add spans for your own operations:

```go
func placeOrder(ctx context.Context, id string) error {
	ctx, span := tracing.Start(ctx, "place_order")
	defer span.End()
	span.SetAttributes(tracing.String("order.id", id))

	if err := save(ctx, id); err != nil {
		span.RecordError(err) // exception event + error status
		slog.ErrorContext(ctx, "order failed", "order_id", id, "err", err)
		return err
	}
	return nil
}
```

Attribute constructors: `tracing.String`, `Bool`, `Int`, `Int64`, `Float64`. Keep span names fixed; put IDs in attributes. With a router other than `ServeMux`, name request spans with `tracing.SetRoute(ctx, "/orders/{id}")`.

## Metrics

Declare metrics in package-level `var`s. The doc comment is the description.

```go
// Orders placed.
var ordersPlaced = metrics.NewCounter[uint64]("orders_placed", metrics.CounterConfig{Unit: "{order}"})

// Orders currently being processed.
var inFlight = metrics.NewUpDownCounter[int64]("orders_in_flight")

// Size of the work queue.
var queueDepth = metrics.NewGauge[int64]("queue_depth")

type Outcome struct {
	Method string
	Status int
}

// Time to place an order, by outcome.
var placeLatency = metrics.NewHistogramGroup[Outcome]("place_latency", metrics.HistogramConfig{
	Unit:    "s",
	Buckets: []float64{0.01, 0.05, 0.1, 0.5, 1, 5},
})
```

```go
ordersPlaced.Increment(ctx)
inFlight.Increment(ctx)
defer inFlight.Decrement(ctx)
queueDepth.Set(ctx, 3)
placeLatency.With(Outcome{Method: "POST", Status: 201}).Record(ctx, time.Since(start).Seconds())
```

| Type | Constructor | Values | Record |
|---|---|---|---|
| Counter | `NewCounter[V]`, `NewCounterGroup[L, V]` | `uint64`, `float64` | `Increment`, `Add` |
| UpDownCounter | `NewUpDownCounter[V]`, `NewUpDownCounterGroup[L, V]` | `int64`, `float64` | `Increment`, `Decrement`, `Add` |
| Gauge | `NewGauge[V]`, `NewGaugeGroup[L, V]` | `int64`, `uint64`, `float64` | `Set` |
| Histogram | `NewHistogram`, `NewHistogramGroup[L]` | `float64` | `Record` |

- Label structs: string, bool or integer fields; each becomes a snake_case label. Keep cardinality low: no user IDs.
- Scope: `Service` (default; exported as `<service>.<name>`), `Shared` or `Global` in the config's `Scope`. Bind a shared or global metric declared elsewhere with `metrics.NamedCounter[uint64]("name")` and the other `Named*` functions.
- Pass a metric to helpers with `.Ref()`, which records the usage for the calling service.

## OpenTelemetry libraries

`encore.Run` and `encore.Start()` register `tracing.TracerProvider()` and `tracing.Propagator()` as OpenTelemetry's globals, each only if the app registered none first, so libraries that read the globals (`otelhttp`, database drivers) record into Encore's traces. `encore.WithoutTracing()` skips this; then pass the providers explicitly. The meter provider is never global: pass `metrics.MeterProvider()`, or call `otel.SetMeterProvider(metrics.MeterProvider())` yourself.

For an instrumented HTTP client, wrap the OTel transport inside `clients.Transport` (`sdk.encore.dev/v2/clients`) so Request Context still reaches the app's services. Pin `otelhttp` at v0.72.0 or older: v0.73.0 removed `otelhttp.Transport`, and the SDK then fails to build.

```go
var client = &http.Client{Transport: clients.Transport(otelhttp.NewTransport(http.DefaultTransport))}
```

Native and OTel spans nest in either direction.

## Gotchas

- Pass `ctx` through every call. A `context.Background()` deep in a helper starts a new trace and drops Request Context.
- Use one server tracer per handler: either Encore's (`encore.Run`, `tracing.Middleware`) or `otelhttp.NewHandler` with `encore.WithoutTracing()` and Encore's providers passed explicitly.
- `span.End()` must run: `defer` it right after `tracing.Start`.
- Metric names and config fields are literals. A service metric name can't reuse a shared or global metric's name.
- Let the process finish shutdown (`encore.Run`, or `defer shutdown.Exit()`), or the last spans and metrics are lost.
- Under `encore test`, metrics are recorded locally and not exported.
