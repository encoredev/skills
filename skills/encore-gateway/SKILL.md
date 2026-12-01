---
name: encore-gateway
description: Encore Cloud SDK gateways - declare the public entry point (`encore.gateway.json`), route requests to services, configure CORS, and write authentication, authorization or rate-limit middleware in a service-hosted gateway that passes the user downstream as Request Context, in TypeScript, Go, Python or Rust. Use for auth, login, JWT or API-key checks, 401/403, CORS errors, or edge middleware.
---

# Gateways, middleware and auth

A gateway is a named entry point. Only routes exposed on a gateway are reachable from outside the app, and an app has only the gateways it declares. Gateway names follow the service-name rule and are unique across services, gateways and frontends.

Two kinds:

- **Built-in:** `encore.gateway.json`, with no code. Encore's gateway routes, handles CORS and records edge traces.
- **Service-hosted:** a `gateway` section in a service's `encore.service.json`. The service runs middleware on public requests: authentication, authorization, rate limiting, header changes, metering.

For middleware and Request Context code, read `references/<lang>.md` for the gateway service's language (`typescript`, `go`, `python`, `rust`).

## Declare a gateway

```json
{ "name": "api" }
```

Put `encore.gateway.json` in a directory of its own (`gateway/`) or in a service's own directory, never in a directory inside or above a service's (ENC0020). Keys: `name`, `expose` (rules naming a `service`), `cors`, `tags`. Unknown keys are rejected, and the old `"default": true` is refused (ENC0025).

Locally, every gateway is at `http://localhost:4000/<gateway>/<path>` and `http://<gateway>.localhost:4000/<path>`. When the app has one gateway, `encore check`, the MCP `call` tool and system tests use it. With several, `encore check` picks one of them, so test a particular gateway with `curl http://<gateway>.localhost:<port>/<path>` under `encore run`.

## Route to services

Rules live in a service's `api.expose` (naming the `gateway`) or in the gateway's `expose` (naming the `service`). Both take the same forms (`path`, `src` + `dst`, `grpc`) and merge into one route table. See `encore-api`.

```json
{
  "name": "api",
  "expose": [
    { "service": "users", "path": "/users/{id}" },
    { "service": "blog", "src": "/blog/{*rest}", "dst": "/{*rest}" }
  ]
}
```

## CORS

CORS lives on the gateway, under `cors`, in `snake_case`:

```json
{
  "name": "api",
  "cors": {
    "allow_origins_with_credentials": ["https://app.example.com", "https://*.example.com"],
    "allow_headers": ["x-tenant-id"],
    "expose_headers": ["x-request-id"]
  }
}
```

- By default, requests without credentials are allowed from any origin. Requests with credentials (cookies, `Authorization`) need the origin in `allow_origins_with_credentials` or an app frontend that lists the gateway (`encore-frontend`).
- A bare `"*"` is refused for credentialed origins. One `*` inside an entry is allowed.
- Headers declared by exposed OpenAPI endpoints are allowed and exposed automatically (`auto_allow_headers`, `auto_expose_headers`).
- Locally, loopback origins are allowed. `cors.local` holds overrides that apply only under `encore run`.
- `"cors": false` turns gateway CORS off, and preflights reach the service.
- `"debug": true` logs why each CORS decision was made.

## Middleware in a service-hosted gateway

```json
{
  "name": "edge",
  "lang": "typescript",
  "entry": "main.ts",
  "gateway": {
    "expose": [{ "service": "orders", "path": "/api/orders/{*rest}" }],
    "cors": { "allow_origins_with_credentials": ["https://app.example.com"] }
  }
}
```

- The gateway takes the service's name. Its `gateway` section takes the same keys as `encore.gateway.json` except `name`.
- The service serves the gateway and nothing else, so it can't declare an `api`. Put endpoints in other services and route them here. It can use databases, Redis, secrets, config and Pub/Sub, and call services.
- Middleware runs only on public requests the gateway routes. Calls between services, Pub/Sub deliveries, unexposed routes and CORS preflights skip it.
- Hooks: on-request (inspect, edit headers, set Request Context, reject, or respond directly), the request and response body observers, on-response (in reverse order), and on-complete (off the request path, for logging and metering). Each middleware can declare a **match** (path, prefix, glob, route, method, service, header, query, cookie) so that unmatched requests skip it at no cost.
- On-request and on-response time out after 5 seconds by default. The error policy decides what a timeout, overload or crash does: **fail closed** (the default: 503 or 500) for auth, and **fail open** for optional middleware such as a rate limiter.
- Encore hides `x-encore-*` headers from middleware, and refuses edits to trace, CORS and HTTP framing headers.

## Request Context: passing the user downstream

Request Context carries typed values, such as the authenticated user or tenant, from the gateway to every service the request reaches.

- Declare a field once at module scope with a kebab-case literal name (`"user"`). Other services, in any language, reference it by that name.
- Encore strips client-supplied Request Context where requests enter the app, and signs it between containers. Clients can't forge it.
- Options: carry the field on Pub/Sub messages published while it is set, and record it on spans as `encore.ctx.<name>`. Never record secrets on spans.
- Each field encodes to at most 4 KiB (1 KiB on Pub/Sub), and all fields on a request together to at most 8 KiB. Store an id and a few claims, not whole profiles.
- A service receives the fields only when its HTTP server is wrapped with the SDK's tracing instrumentation (`encore-service`).

**Authorization stays with the owner of the data:** the gateway authenticates and sets the user, and the service that owns a record decides who may act on it. Unexposed routes are reachable by other services, so a handler that must be protected checks the Request Context itself.

## Verify

```bash
encore check <<'EOF'
curl /api/orders/1 --no-fail -w '%{http_code}\n'
curl /api/orders/1 -H 'Authorization: Bearer <test token>' -i
EOF
```

The first request should be rejected (401) and the second should reach the service (no 401). If the app has other gateways too, run the same requests with `curl` against `http://edge.localhost:<port>` under `encore run`. In `encore dashboard`, the trace shows the middleware span and the field on downstream spans when `trace` is on.
