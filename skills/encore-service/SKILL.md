---
name: encore-service
description: Encore Cloud SDK services in TypeScript, Go, Python or Rust - the `encore.service.json` manifest, how a service starts, builds and tests, binding `ENCORE_LISTEN_ADDR` in Express, Hono, net/http, FastAPI, Django or Axum, trace propagation, graceful shutdown, and calls between services with generated typed clients. Use to add a service, fix one that won't start, or call another service.
---

# Services

A service is a directory with `encore.service.json`. Everything in that directory and below it belongs to the service. Services can't nest. The service keeps its own framework and toolchain (`package.json`, `go.mod`, `pyproject.toml`, `Cargo.toml`), and services in different languages can sit side by side in one app.

Read `references/<lang>.md` for the app's language (`typescript`, `go`, `python`, `rust`). It covers installing the SDK, the start-up code for each framework, trace instrumentation, shutdown and service calls.

## The manifest

`encore.service.json` is strict JSON: no comments, no trailing commas.

```json
{
  "name": "orders",
  "lang": "typescript",
  "dev": { "script": "start" },
  "api": {
    "specs": [{ "type": "http", "prefix": "/orders" }],
    "expose": [
      { "gateway": "api", "path": "/orders" },
      { "gateway": "api", "path": "/orders/{*rest}" }
    ]
  },
  "clients": ["billing"]
}
```

| Field | Meaning |
| --- | --- |
| `name` | Lowercase letters, digits and hyphens, starting with a letter, at most 63 characters. Unique across services, gateways and frontends. |
| `lang` | `typescript`, `go`, `python` or `rust`. |
| `description` | Shown in Encore's tools. |
| `dev` | How `encore run` starts it, when the language default doesn't fit. Takes `before` and `after` shell hooks. |
| `build`, `start` | How `encore build` builds it, and the command a release starts it with. A custom build command needs a `start`. `build.docker.base_image` sets the image base. |
| `test` | How `encore test` runs its tests. |
| `api` | `specs` (what it serves) and `expose` (what gateways route to it): see `encore-api`. Set `"api": false` for a service with no HTTP or gRPC server. |
| `clients` | Services it calls. Encore generates typed clients for them into the service's `encore_gen/` directory. |
| `workers` | Background processes (`encore-worker`). |
| `gateway` | Makes the service host a gateway with its own middleware (`encore-gateway`). |
| `frontend` | Makes the service host a frontend, such as Next.js (`encore-frontend`). |
| `tags` | Labels for policies (`encore-policy`). |

Each language has its own fields for choosing what runs: TypeScript `entry` and `runtime` (`node` or `bun`), Go `package` (such as `"./cmd/api"`), Python `module` (run as `python -m`), and Rust `bin`. The language reference has the defaults.

To create one from a template: `encore service new <name> --template <id> --ui plain`. Run `encore service new --ui plain --lang <lang>` to list the templates. `encore service list` lists the app's services.

## Starting the server

Encore passes the address to listen on in `ENCORE_LISTEN_ADDR` (`host:port`). Every service must:

1. Listen on `ENCORE_LISTEN_ADDR`, not a hardcoded port. Keeping a fallback for runs outside Encore is fine.
2. Start the SDK and wrap the HTTP handler with its tracing instrumentation, so incoming traces and Request Context reach the handlers. In Go, Python and Rust, starting the SDK also starts the Pub/Sub subscriptions.
3. Drain in-flight requests on shutdown with the SDK's shutdown hooks, and keep the app's own start-up and shutdown handling.

| Language | The usual way |
| --- | --- |
| TypeScript | `createServer(instrumentHTTP(app)).listen(port, host)` (`@encore.dev/sdk/tracing/node`), or `instrumentHTTP` from `@encore.dev/sdk/tracing` for fetch handlers (Hono, Bun) |
| Go | End `main` with `encore.Run(mux)`, which listens, traces, starts subscriptions and drains. With a server of your own: `tracing.Middleware(handler)` and `encore.Start()`. |
| Python | `encore.run(app)` for an ASGI app (FastAPI, Starlette), or Flask through `a2wsgi.WSGIMiddleware`. With a server of your own: `await encore.start()` in the startup hook. |
| Rust | `encore::initialize()` at startup, bind `ENCORE_LISTEN_ADDR`, `with_graceful_shutdown(encore::shutdown::signal())`, then exit with `encore::shutdown::drained()` |

Keep the framework's own validation, error handling and routing. Validate untrusted input explicitly: type annotations don't validate data at runtime.

The service receives the full request path, prefix included. `encore run`, `encore test` and `encore build` pin the SDK dependency to the CLI's own version. An SDK newer than the CLI is an error: upgrade the CLI (`encore-install`).

## Calling another service

Use the SDK, not a plain HTTP client, so traces and Request Context propagate:

- **Generated clients:** list the callee in `"clients"`. Encore generates a typed client per API spec of the callee (OpenAPI, gRPC, GraphQL) into the caller's `encore_gen/clients/` (in Rust, `src/encore_gen/`). `encore gen clients` regenerates them, and `encore run` keeps them current. Don't edit `encore_gen/` or `.encore/` by hand.
- **Service client by name:** the SDK's `services` module makes HTTP requests to a service by name, for routes without a typed spec. For another HTTP library, wrap its transport with the SDK's helper or build URLs from the SDK's base-URL lookup.

Pass the service name as a string literal, directly to the SDK function, from code inside a service (ENC0038). Encore reads these calls into the app model, where policies see them as `service_link`s (`encore-policy`).

A generated client fails with one error type, `CallError`, carrying an Encore error code (`not_found`, `unavailable`, ...). The callee's code is not passed on to your own caller: translate the codes you expect into your own response.

A service can reach another service's routes whether or not they are exposed on a gateway. Calls go straight to the callee: gateway middleware and CORS don't run, and the user the gateway verified travels as Request Context (`encore-gateway`). Calls between containers are signed, and the container hosting a gateway treats an unsigned call as public. Exposure doesn't authorize anything: a handler that needs authentication checks the Request Context itself.

When the caller doesn't need the answer, publish an event instead of calling (`encore-pubsub`). Work that outlives the request must keep the request's context, or its calls lose the trace and Request Context: the language reference shows how.

To build external links in code, such as webhook callbacks and password-reset links, use the SDK's gateway and frontend URL lookups, never a hardcoded host.

## Verify

1. `encore debug meta --format json` lists the service and its routes.
2. `encore check 'curl /orders -i'` returns the expected response through the gateway. Locally, `http://localhost:4000/<service>/<path>` reaches the service directly, exposed or not.
3. In `encore dashboard`, a call between services shows as one trace across both. Under `encore run`, the MCP `propagation` tool lists calls that lost their trace or Request Context, with the caller and a fix.

Under `encore test`, a service runs alone and its calls to other services answer `501 Not Implemented`: mock them, or write a system test (`encore-testing`).

If the service never becomes ready, check that it listens on `ENCORE_LISTEN_ADDR` and that `dev` starts the right command. `encore logs --svc <name>` shows its output.
