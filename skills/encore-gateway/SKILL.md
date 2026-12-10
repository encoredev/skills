---
name: encore-gateway
description: Encore Cloud SDK gateways - declare the public entry point (`encore.gateway.json`), route requests to services, configure CORS, CSRF and path handling, and write middleware in a service-hosted gateway (matching, hooks, rate limits, header edits) that passes values downstream as Request Context, in TypeScript, Go, Python or Rust. Use for gateway routing, CORS or CSRF refusals, or edge middleware.
---

# Gateways and middleware

A gateway is a named entry point. Only routes exposed on a gateway are reachable from outside the app, and an app has only the gateways it declares. Gateway names follow the service-name rule and are unique across services, gateways and frontends.

Two kinds:

- **Built-in:** `encore.gateway.json`, with no code. Encore's gateway routes, handles CORS, refuses untrusted cross-origin writes, validates paths, bridges gRPC-Web and records edge traces.
- **Service-hosted:** a `gateway` section in a service's `encore.service.json`. The service runs middleware on public requests: authentication, authorization, rate limiting, header changes, metering.

For middleware and Request Context code, read `references/<lang>.md` for the gateway service's language (`typescript`, `go`, `python`, `rust`).

## Declare a gateway

```json
{ "name": "api" }
```

Put `encore.gateway.json` in a directory of its own (`gateway/`) or in a service's own directory, never in a directory inside or above a service's (ENC0020). Keys: `name`, `expose` (rules naming a `service`), `cors`, `csrf`, `paths`, `tags`. Unknown keys are rejected, and the old `"default": true` is refused (ENC0025).

Locally, every gateway is at `http://localhost:4000/<gateway>/<path>` and `http://<gateway>.localhost:4000/<path>`. When the app has one gateway, `encore check`, the MCP `call` tool and system tests use it.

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

### gRPC from browsers

A gateway bridges gRPC-Web to gRPC for the gRPC APIs it exposes. A browser, or a frontend's generated client, calls with `application/grpc-web`, and the service gets a plain gRPC call over HTTP/2, so any gRPC server works (grpc-go, tonic, grpcio, grpc-js, Connect). Middleware sees a gRPC call. CORS allows gRPC-Web's request headers and exposes its status headers by itself. Not bridged: `application/grpc-web-text` and client or bidirectional streams.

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
- `"cors": false` turns gateway CORS off, and preflights reach the service. `"cors": true` is refused: leave `cors` out or give `{}` for the default.
- WebSocket upgrades are checked against the same policy: a cross-origin handshake with cookies or `Authorization` needs an origin allowed with credentials. With `"cors": false`, the service checks the `Origin` itself.

To diagnose a CORS or CSRF refusal, call the MCP `cors_check` tool under `encore run`: it shows each gateway's effective policy and where each rule comes from, and with an `origin` (plus `method`, `path`, `credentials` for a write) it simulates the browser request and explains a block. A refused request's gateway span records the reason as `encore.cors.refusal`. For logs, run with `ENCORE_GATEWAY_LOG=encore_gateway::cors=debug`.

## Cross-origin writes (CSRF)

Every gateway refuses, with `403 permission_denied`, a browser request with an unsafe method (not `GET`, `HEAD`, `OPTIONS`) sent from another origin's page (a sibling subdomain counts), unless the origin is trusted or the path is exempt. It checks before middleware and routing. Requests without `Sec-Fetch-Site` and `Origin` (curl, servers, webhooks, native apps) and same-origin pages pass.

- **Trusted origin:** one the CORS policy allows for what the request carries (with cookies or `Authorization`: `allow_origins_with_credentials` or a frontend that lists the gateway; without them, any origin the policy allows without credentials, by default every one), or one in `csrf.trusted_origins`. Write each exactly as a browser sends `Origin`: `https://app.example.com`, no path or trailing `/`, no `*`.
- **Exempt path:** `csrf.insecure_bypass_patterns`, for flows where another site posts on purpose (SAML ACS, OAuth or Sign in with Apple `form_post`, 3-D Secure returns). `/a/b` matches that path, `/a/` everything under it. No `{param}` wildcards.
- `"csrf": false` turns the check off, for a service that does its own. `"csrf": true` is refused: leave it out or give `{}`.
- With `"cors": false`, only `trusted_origins` is trusted, and `encore run` warns until `csrf` is set (`{}` keeps the check).

```json
{ "name": "api", "csrf": { "trusted_origins": ["https://partner.example.com"], "insecure_bypass_patterns": ["/auth/saml/acs"] } }
```

## Paths

Every gateway refuses with `400 invalid_argument` a path with a backslash (raw or `%5C`), a control character, a malformed escape or invalid UTF-8, a dot segment (`.`, `..`, also encoded), or an encoded unreserved character (`%73ecure`). Encoded slashes (`%2F`) and duplicate slashes (`//`) are refused too, unless `paths` normalizes them:

```json
{ "name": "api", "paths": { "encoded_slashes": "normalize", "duplicate_slashes": "normalize" } }
```

Routes and middleware `match` path predicates see the decoded path (`/a:b`, not `/a%3Ab`). The service gets the path as it arrived, except that `%2F` and `//` are rewritten where `paths` normalizes them. A `{id}` segment can't hold a slash: use a `{*rest}` catch-all.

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
- Hooks: on-request (inspect, edit headers, set Request Context, reject, or respond directly), the request and response body observers, on-response (in reverse order), and on-complete (off the request path, for logging and metering). Each middleware can declare a **match** (path, prefix, glob, route, method, service, header, query, cookie) so that unmatched requests skip it at no cost. A match on `GET` also takes `HEAD`, because the gateway routes `HEAD` wherever it routes `GET` and services answer it with the `GET` handler.
- On-request and on-response time out after 5 seconds by default. The error policy decides what a timeout, overload or crash does: **fail closed** (the default: 503 or 500) for auth, and **fail open** for optional middleware such as a rate limiter.
- Encore hides `x-encore-*` headers (spelled with `-` or `_`) from middleware, and refuses edits to trace, CORS and HTTP framing headers.

## Request Context: passing the user downstream

Request Context carries typed values, such as the authenticated user or tenant, from the gateway to every service the request reaches.

- Declare a field once at module scope with a kebab-case literal name (`"user"`). Other services, in any language, reference it by that name.
- Encore strips client-supplied Request Context where requests enter the app, and signs it between containers. Clients can't forge it. The SDK's clients send it only to the app's own services, never to third-party hosts.
- Options: carry the field on Pub/Sub messages published while it is set, and record it on spans as `encore.ctx.<name>`. Never record secrets on spans.
- Each field encodes to at most 4 KiB (1 KiB on Pub/Sub), and all fields on a request together to at most 8 KiB. Store an id and a few claims, not whole profiles.
- A service receives the fields when it serves through the SDK's `run`, or wraps its own server with the SDK's tracing instrumentation (`encore-service`).

## Authentication

To authenticate users, verify their tokens or sessions in this middleware and pass them to services as Request Context: see `encore-auth`.

## Verify

```bash
encore check 'curl /api/orders/1 -i'
```

The request goes through the gateway and reaches the service, with any headers the middleware sets in on-response. With several gateways, `encore check` picks one, so run the same request with `curl -i http://edge.localhost:<port>/api/orders/1` under `encore run`. The service proxy at `http://localhost:4000/<service>/<path>` skips gateway middleware: test middleware through the gateway. `encore trace list`, then `encore trace get <id> --include-internal`, shows the middleware span (an Encore runtime span, hidden without the flag) and, with `trace` on, Request Context fields on downstream spans.
