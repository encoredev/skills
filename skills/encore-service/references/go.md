# Services in Go

```shell
go get sdk.encore.dev/v2
```

The SDK needs a recent Go (its `go.mod` says `go 1.27.4`); `go get` raises the app's `go` line when needed. An app can share one `go.mod` or give each service its own.

## Manifest fields Go adds

A Go service needs no build or run settings. Encore builds and runs the `main` package in the service directory, and `encore test` runs `go test ./...` there.

| Field | Go meaning |
|---|---|
| `package` | The `main` package `encore run` runs and `encore build` builds, relative to the service root. Default `"."`. |
| `test.packages` | Packages `encore test` tests. Default `["./..."]`. |
| `build.cmd` | Replaces `go build`. Write the output to `$ENCORE_OUTPUT_DIR` and set top-level `start`. |

```json
{
  "name": "orders",
  "lang": "go",
  "package": "./cmd/server",
  "test": { "packages": ["./internal/..."] }
}
```

## Serve HTTP with `encore.Run`

End `main` with `encore.Run`. Keep `net/http` or the app's router.

```go
package main

import (
	"log"
	"net/http"

	encore "sdk.encore.dev/v2"
)

func main() {
	mux := http.NewServeMux()
	mux.HandleFunc("GET /orders/{id}", getOrder)
	mux.HandleFunc("POST /orders", createOrder)
	if err := encore.Run(mux); err != nil {
		log.Fatal(err)
	}
}
```

`encore.Run` does all of this:

- Listens on `encore.ListenAddr()` (`ENCORE_LISTEN_ADDR`; outside Encore `PORT`, else `:8080`), over HTTP/1.1 and h2c.
- Calls `encore.Start()`, which installs Encore's `slog` handler as the default, registers `tracing.TracerProvider()` and `tracing.Propagator()` as OpenTelemetry's globals (each only if the app registered none), and starts the service's Pub/Sub subscriptions.
- Wraps the handler in `tracing.Middleware`: one server span per request, named after the route it matched (through a gateway, the gateway's route, such as `POST /orders/{*rest}`), with trace and Request Context in `r.Context()`.
- On SIGTERM or SIGINT, drains in-flight requests, lets Encore close the infrastructure, and returns `nil`, `shutdown.ErrTimeout` or `shutdown.ErrFailed`. Deferred calls and code after it in `main` then run.

Options: `encore.WithServer(fn)` configures the `http.Server` (Encore sets `Addr` and `Handler` after `fn`). `encore.WithoutTracing()` registers no OpenTelemetry globals and adds no server span, for a handler that traces itself. `encore.WithoutLogging()` keeps `slog`'s default. `encore.WithoutSignals()` leaves signals to the app, which calls `shutdown.Begin(err)`. `encore.WithoutSubscriptions()` defers subscriptions to a later `encore.Start()`. `encore.Run(nil)` serves no HTTP, for a worker's `main` that only handles Pub/Sub messages (`encore-worker`). A service's main process serves HTTP; a service without one sets `"api": false` and needs a worker.

## Other routers

chi, gin and echo routers are `http.Handler`s: pass them to `encore.Run` instead of calling their own `Run`/`Start`. `tracing.Middleware` reads only `ServeMux` patterns, so name the span from the router's middleware with `tracing.SetRoute` and the route template, never the raw path.

```go
// chi: the full pattern is known only after routing.
r := chi.NewRouter()
r.Use(func(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, req *http.Request) {
		next.ServeHTTP(w, req)
		tracing.SetRoute(req.Context(), chi.RouteContext(req.Context()).RoutePattern())
	})
})
r.Get("/orders/{id}", getOrder)
```

```go
// gin
r := gin.New()
r.Use(func(c *gin.Context) {
	if route := c.FullPath(); route != "" {
		tracing.SetRoute(c.Request.Context(), route)
	}
	c.Next()
})
r.GET("/orders/:id", getOrder)
```

```go
// echo: e.Use middleware runs after routing, so c.Path() is set.
e := echo.New()
e.Use(func(next echo.HandlerFunc) echo.HandlerFunc {
	return func(c echo.Context) error {
		tracing.SetRoute(c.Request().Context(), c.Path())
		return next(c)
	}
})
e.GET("/orders/:id", getOrder)
```

With `otelhttp`, turn off the built-in wrapper so each request gets one server span. Pin `otelhttp` at v0.72.0 or older (`go get go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp@v0.72.0`): v0.73.0 removed `otelhttp.Transport`, and the SDK then fails to build. `WithoutTracing` also skips the OpenTelemetry globals, so pass Encore's providers:

```go
h := otelhttp.NewHandler(mux, "server",
	otelhttp.WithTracerProvider(tracing.TracerProvider()),
	otelhttp.WithPropagators(tracing.Propagator()),
)
err := encore.Run(h, encore.WithoutTracing())
```

## Run your own `http.Server`

Keep an existing server and its startup code. Listen on `encore.ListenAddr()`, wrap the handler once, register the drain, and call `encore.Start()` before serving:

```go
func main() {
	defer shutdown.Exit()

	mux := http.NewServeMux()
	mux.HandleFunc("GET /orders/{id}", getOrder)

	srv := &http.Server{Addr: encore.ListenAddr(), Handler: tracing.Middleware(mux)}
	shutdown.OnShutdown(srv.Shutdown)
	encore.Start()

	if err := srv.ListenAndServe(); !errors.Is(err, http.ErrServerClosed) {
		slog.Error("server failed", "err", err)
	}
}
```

`encore.Start()` sets up logging, the OpenTelemetry globals and subscriptions as `encore.Run` does. `shutdown.Exit()` waits for the drains, lets Encore close databases and flush telemetry, and exits with the shutdown's code. `shutdown` also has `Started()`, `Cleanup()`, `DrainContext()`, `CurrentPhase()`, `Begin(err)` and `Finish()`.

## Call other services

Use `sdk.encore.dev/v2/clients`. It resolves the address in every environment and forwards the trace and Request Context.

```go
var billing = clients.NewServiceClient("billing")

func createInvoice(ctx context.Context, orderID string) error {
	body, err := json.Marshal(map[string]string{"order_id": orderID})
	if err != nil {
		return err
	}
	resp, err := billing.Post(ctx, "/invoices", "application/json", bytes.NewReader(body))
	if err != nil {
		return err
	}
	defer resp.Body.Close()
	if resp.StatusCode >= 400 {
		return fmt.Errorf("billing: %s", resp.Status)
	}
	return nil
}
```

A `*clients.ServiceClient` has `Get`, `Post`, `Put`, `Patch`, `Delete`, `Head`, `NewRequest` and `Do`. For a library that wants an `*http.Client`, pass `billing.BaseURL()` and `billing.HTTPClient()`. For your own client, wrap its transport:

```go
var httpClient = &http.Client{Transport: clients.Transport(nil)}

req, err := http.NewRequestWithContext(ctx, "GET", env.Service("users").URL.JoinPath("users", id).String(), nil)
```

`clients.Transport` adds Request Context headers only on calls to the app's services and strips them from calls to other hosts. `env.Service` (from `sdk.encore.dev/v2/env`) returns the service's base URL as a `*url.URL`.

When the target serves an OpenAPI, gRPC or GraphQL spec, list it in `"clients"` and call the generated package instead. See `encore-api`.

Look up frontend and gateway URLs with `env.Frontend("web").URL` and `env.Gateway("api").URL`.

## Gotchas

- Pass the name to `clients.NewServiceClient`, `env.Service`, `env.Frontend` and `env.Gateway` as a string literal, in a direct call inside the service directory (ENC0038).
- Make sure `main` imports every package that declares a subscription. Declared but unimported subscriptions get no handler.
- A `main` that serves without `encore.Run` and never calls `encore.Start()` receives no Pub/Sub messages, and its `slog` lines carry no trace IDs. Databases and buckets still work, because they connect on first use.
- Wrap the handler once. Don't combine `tracing.Middleware` with `otelhttp.NewHandler` on the same handler.
- For a goroutine that outlives the request, pass `context.WithoutCancel(ctx)` so trace and Request Context stay attached.
- Use `http.ResponseController` for flush, hijack and deadlines. Type assertions on the wrapped `ResponseWriter` don't reflect the underlying writer.
