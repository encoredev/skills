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
| `type` | `"encore-api"` only for a service written with Encore's API framework (`framework.encore.dev/v2`). Leave it out otherwise. |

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
	"net/http"

	encore "sdk.encore.dev/v2"
)

func main() {
	mux := http.NewServeMux()
	mux.HandleFunc("GET /orders/{id}", getOrder)
	mux.HandleFunc("POST /orders", createOrder)
	encore.Run(mux)
}
```

`encore.Run` does all of this:

- Listens on `ENCORE_LISTEN_ADDR` (outside Encore: `PORT`, else `:8080`), over HTTP/1.1 and h2c.
- Calls `encore.Start()`, which starts the service's Pub/Sub subscriptions.
- Wraps the handler in `tracing.Middleware`: one server span per request, named after the route it matched (through a gateway, the gateway's route, such as `POST /orders/{*rest}`), with trace and Request Context in `r.Context()`.
- On SIGTERM or SIGINT, drains in-flight requests, lets Encore close the infrastructure, and exits: 0 if the shutdown finished in time, else 1.

`encore.Run` never returns, so deferred calls in `main` don't run. When `main` has work after the service stops, use `encore.Serve`, which returns `nil`, `shutdown.ErrTimeout` or `shutdown.ErrFailed`:

```go
err := encore.Serve(mux, encore.WithServer(func(s *http.Server) {
	s.ReadTimeout = 30 * time.Second
}))
flushAnalytics()
if err != nil {
	log.Fatal(err)
}
```

Options: `encore.WithServer(fn)` configures the `http.Server` (Encore sets `Addr` and `Handler` after `fn`). `encore.WithoutTracing()` leaves tracing to the handler, for example `otelhttp`. `encore.Run(nil)` runs a service with no HTTP server, such as one that only handles Pub/Sub messages.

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
encore.Run(r)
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
encore.Run(r)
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
encore.Run(e)
```

With `otelhttp`, pass Encore's providers and turn off the built-in wrapper, so each request gets one server span:

```go
h := otelhttp.NewHandler(mux, "server",
	otelhttp.WithTracerProvider(tracing.TracerProvider()),
	otelhttp.WithPropagators(tracing.Propagator()),
)
encore.Run(h, encore.WithoutTracing())
```

## Run your own `http.Server`

Keep an existing server and its startup code. Wrap the handler once, register the drain, and call `encore.Start()` before serving:

```go
func main() {
	defer shutdown.Exit()

	mux := http.NewServeMux()
	mux.HandleFunc("GET /orders/{id}", getOrder)

	srv := &http.Server{Addr: os.Getenv("ENCORE_LISTEN_ADDR"), Handler: tracing.Middleware(mux)}
	shutdown.OnShutdown(srv.Shutdown)
	encore.Start()

	if err := srv.ListenAndServe(); !errors.Is(err, http.ErrServerClosed) {
		slog.Error("server failed", "err", err)
	}
}
```

`shutdown.Exit()` waits for the drains, lets Encore close databases and flush telemetry, and exits with the shutdown's code. `shutdown` also has `Started()`, `Cleanup()`, `DrainContext()`, `CurrentPhase()`, `Begin(err)` and `Finish()`.

## Call other services

Use `sdk.encore.dev/v2/services`. It resolves the address in every environment and forwards the trace and Request Context.

```go
var billing = services.NewClient("billing")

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

A `*services.Client` has `Get`, `Post`, `Put`, `Patch`, `Delete`, `Head`, `NewRequest` and `Do`. For a library that wants an `*http.Client`, pass `billing.BaseURL()` and `billing.HTTPClient()`. For your own client, wrap its transport:

```go
var httpClient = &http.Client{Transport: services.Transport(nil)}

req, err := http.NewRequestWithContext(ctx, "GET", services.BaseURL("users")+"/users/"+id, nil)
```

`services.Transport` adds Request Context headers only on calls to the app's services and strips them from calls to other hosts.

When the target serves an OpenAPI, gRPC or GraphQL spec, list it in `"clients"` and call the generated package instead. See `encore-api`.

Look up frontend and gateway URLs with `frontends.URL("web")` and `gateways.URL("api")`.

## Gotchas

- Pass the name to `services.NewClient`, `services.BaseURL`, `frontends.URL` and `gateways.URL` as a string literal, in a direct call inside the service directory (ENC0038).
- Make sure `main` imports every package that declares a subscription. Declared but unimported subscriptions get no handler.
- A `main` that serves without `encore.Run`/`encore.Serve` and never calls `encore.Start()` receives no Pub/Sub messages. Databases and buckets still work, because they connect on first use.
- Wrap the handler once. Don't combine `tracing.Middleware` with `otelhttp.NewHandler` on the same handler.
- For a goroutine that outlives the request, pass `context.WithoutCancel(ctx)` so trace and Request Context stay attached.
- Under `encore test` (outside system tests), calls to other services return 501. Mock them.
- Use `http.ResponseController` for flush, hijack and deadlines. Type assertions on the wrapped `ResponseWriter` don't reflect the underlying writer.
