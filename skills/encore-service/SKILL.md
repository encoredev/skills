---
name: encore-service
description: Encore Cloud SDK services in TypeScript, Go, Python or Rust - the `encore.service.json` manifest, how a service starts, builds and tests, serving Express, Hono, net/http, FastAPI, Django or Axum with the SDK's `run`, trace propagation, graceful shutdown, and calls between services with generated typed clients. Use when adding a service, fixing one that won't start, or calling another service.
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
| `name` | A DNS label: lowercase letters, digits and hyphens, starting with a letter, not ending with a hyphen, no `--`, at most 63 characters. `all` and `shared` are reserved. Unique across services, gateways and frontends. |
| `lang` | `typescript`, `go`, `python` or `rust`. |
| `description` | Shown in Encore's tools. |
| `dev` | How `encore run` starts it, when the language default doesn't fit. Takes `before` and `after` shell hooks. |
| `build`, `start` | How `encore build` builds it, and the command a release starts it with. A custom build command needs a `start`. `build.docker.base_image` sets the image base. |
| `test` | How `encore test` runs its tests. |
| `api` | `specs` (what it serves) and `expose` (what gateways route to it): see `encore-api`. Set `"api": false` for a service with no HTTP or gRPC server; it then needs at least one worker. |
| `clients` | Services it calls. Encore generates typed clients, for those with an API spec or `encore-api` endpoints, into the service's `encore_gen/` directory. |
| `workers` | Background processes (`encore-worker`). |
| `gateway` | Makes the service host a gateway with its own middleware (`encore-gateway`). |
| `frontend` | Makes the service host a frontend, such as Next.js (`encore-frontend`). |
| `tags` | Labels for policies (`encore-policy`). |

Each language has its own fields for choosing what runs: TypeScript `entry` and `runtime` (`node` or `bun`), Go `package` (such as `"./cmd/api"`), Python `module` (run as `python -m`), and Rust `bin`. The language reference has the defaults.

To create one from a template: `encore service new <name> --template <id> --ui plain`. Run `encore service new --ui plain --lang <lang>` to list the templates. `encore service list` lists the app's services.

## Starting the server

Encore passes the address to listen on in `ENCORE_LISTEN_ADDR` (`host:port`). Hand the framework's app or handler to the SDK's `run` (`run(app)` in TypeScript, `encore.Run(h)` in Go, `encore.run(app)` in Python, `encore::run(app).await` in Rust). It does everything below in one call:

1. Listens on `ENCORE_LISTEN_ADDR` over HTTP/1.1 and h2c.
2. Starts the SDK: the Pub/Sub subscriptions, and Encore's OpenTelemetry tracer provider and propagator as the globals (an app's own, registered first, is kept; Rust replaces it, so register yours after `start`).
3. Traces each request and extracts Request Context for the handlers.
4. Drains in-flight requests on shutdown, then returns or exits.

To keep the app's own server, do those steps by hand: listen on the SDK's listen address (`ENCORE_LISTEN_ADDR`, never a hardcoded port), call the SDK's `start` before serving, wrap the handler with its tracing instrumentation, and drain with its shutdown hooks.

Keep the framework's own validation, error handling and routing. Validate untrusted input explicitly: type annotations don't validate data at runtime.

The service receives the full request path, prefix included. `encore run`, `encore test` and `encore build` pin the SDK dependency to the CLI's own version. An SDK newer than the CLI is an error: upgrade the CLI (`encore-install`).

## Calling another service

Use the SDK, not a plain HTTP client, so traces and Request Context propagate:

- **Generated clients:** list the callee in `"clients"`. Encore generates a typed client per API spec of the callee (OpenAPI, gRPC, GraphQL), or for an `encore-api` service's endpoints, into the caller's `encore_gen/clients/` (in Rust, `src/encore_gen/`). `encore gen clients` regenerates them, and `encore run` keeps them current. Don't edit `encore_gen/` or `.encore/` by hand.
- **Service client by name:** the SDK's `clients` module makes HTTP requests to a service by name, for routes without a typed spec. For another HTTP library, wrap its transport with the SDK's helper or build URLs from the SDK's base-URL lookup.

Pass the service name as a string literal, directly to the SDK function, from code inside a service (ENC0038). Encore reads these calls into the app model, where policies see them as `service_link`s (`encore-policy`).

A generated client fails with one error type, `CallError`, carrying an Encore error code (`not_found`, `unavailable`, ...). The callee's code is not passed on to your own caller: translate the codes you expect into your own response.

A service reaches another service's routes whether or not they are exposed. Calls skip gateway middleware and CORS, and carry the verified user as Request Context. A handler that needs authentication checks the Request Context itself (`encore-auth`).

When the caller doesn't need the answer, publish an event instead of calling (`encore-pubsub`). Work that outlives the request must keep the request's context, or its calls lose the trace and Request Context: the language reference shows how.

To build external links in code, such as webhook callbacks and password-reset links, use the SDK's gateway and frontend lookups in its `env` module, never a hardcoded host.

## Verify

1. `encore debug meta --format json` lists the service and its routes.
2. `encore check 'curl /orders -i'` returns the expected response through the gateway. Locally, `http://localhost:4000/<service>/<path>` reaches the service directly, exposed or not.
3. In `encore dashboard`, a call between services shows as one trace across both. Under `encore run`, the MCP `propagation` tool lists calls that lost their trace or Request Context, with the caller and a fix.

In a service's own tests, calls to other services answer `501` unless mocked; a system test runs them for real (`encore-testing`).

If the service never becomes ready, check that it listens on `ENCORE_LISTEN_ADDR` and that `dev` starts the right command. `encore logs --svc <name>` shows its output.
