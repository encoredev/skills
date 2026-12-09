---
name: encore-api
description: Expose an Encore Cloud SDK service's API - `api.specs` (HTTP passthrough, OpenAPI, gRPC, GraphQL) and `api.expose` rules that route gateway paths to it, rewrites, route conflicts, sensitive endpoints, typed clients, and inbound webhooks, in TypeScript, Go, Python or Rust. Use for a new endpoint or route, a 404 through the gateway, OpenAPI/gRPC/GraphQL, or receiving Stripe or GitHub webhooks.
---

# Expose APIs

Routes are written in the service's own web framework. `encore.service.json` tells Encore what the service serves (`api.specs`) and where it is reachable from outside (`api.expose`). For framework code, validation and webhooks in the app's language, read `references/<lang>.md` (`typescript`, `go`, `python`, `rust`).

A TypeScript or Go service can instead declare typed endpoints with Encore's API framework: `"type": "encore-api"` in the manifest, no `api.specs`, and endpoints from `@encore.dev/framework` or `framework.encore.dev/v2/api`. Encore derives the specs, catalog and clients from the code, and its endpoints take policy `tags`. Route them with `api.expose` rules; Go can also name gateways in each route's `Expose`. Prefer the app's existing framework; use this for new services that want typed endpoints, or to keep v1-style endpoints in a move from Encore v1.

## Specs: what the service serves

| `type` | Keys | Notes |
| --- | --- | --- |
| `http` | `prefix` (required), `name`, `methods`, `sensitive` | Everything at or below `prefix`, served by the framework. `name` defaults to the last segment of the prefix and must be an identifier: set it for `/` or a segment with `-` or `.`, as in `"name": "static_files"`. |
| `openapi` | `spec` (required), `name` | A self-contained OpenAPI 3.x file (not Swagger 2.0). Every operation needs an `operationId` that is an identifier. Path parameters span whole segments. |
| `grpc` | `protos` (required), `services`, `name` | `.proto` files under that directory. Shared proto roots go in `encore.app.json` as `"api": {"protos": ["proto"]}`. |
| `graphql` | `schema` (required), `path` (default `/graphql`), `name`, `sensitive` | An SDL schema with type definitions only. |

A second spec of the same type in one service needs its own `name`. Specs feed the service catalog, the generated clients and trace redaction. They don't expose anything.

## Expose: what gateways route here

Routes are internal by default: a request from outside the app gets 404. Other services, cron jobs, Pub/Sub deliveries and the local service proxy at `http://localhost:4000/<service>/<path>` still reach them. The proxy reaches the service as another service's call would, so gateway middleware doesn't run. Each `expose` rule names its gateway (there is no default gateway, and the gateway must be declared, see `encore-gateway`) and has one of three forms:

```json
"expose": [
  { "gateway": "api", "path": "/products/{id}" },
  { "gateway": "api", "src": "/v1/products/{id}", "dst": "/products/{id}" },
  { "gateway": "admin", "grpc": ["catalog.v1.AdminService", "users.v1.UserService.GetUser"] }
]
```

- **`path`:** a template, routed to the same path on the service. `{name}` matches one segment, and a final `{*rest}` matches the rest, including nothing. `/web/{*rest}` matches `/web/` but not `/web`, so expose a prefix with both `/web` and `/web/{*rest}`. Use `/{*rest}` for a service at `/`.
- **`src` and `dst`:** a rewrite. `dst` may use only parameters that `src` binds. The query string is kept.
- **`grpc`:** fully qualified services or single methods from the service's `grpc` specs.

A gateway routes every HTTP method of an exposed path. The service decides which methods it answers. A gateway can also hold rules in its own `encore.gateway.json` `expose` list, naming `service` instead of `gateway`.

**Exposure is routing, not authorization.** Authenticate in gateway middleware or in the handler (`encore-auth`).

### Route conflicts (ENC0029)

One path on one gateway goes to one service:

- `/users/{id}` and `/users/{userId}` conflict, because parameter names don't count.
- `/users/{id}` and `/users/me` don't conflict: the literal segment wins.
- `/{*rest}` and `/users` don't conflict: the literal wins over the catch-all.

To resolve a conflict, give one route another public path with `src`/`dst`, use another gateway, or drop the rule.

## Sensitive data

In deployed traces, a sensitive endpoint keeps only its method, route, name, status and timing:

- **HTTP and GraphQL:** `"sensitive": true` on the spec.
- **OpenAPI:** `x-encore: { sensitive: true }` on the document, path or operation.
- **gRPC:** `option (encore.sensitive) = true;` on the method, from `import "encore/annotations.proto"`.

To redact single values: `x-encore: { sensitive: true }` on an OpenAPI schema, parameter or header, or `[debug_redact = true]` on a protobuf field. Local runs record payloads as sent unless `encore run --redact` is used.

## Typed clients

Each OpenAPI, gRPC or GraphQL spec gets a typed client: for other services through their `clients` list (`encore-service`), and for frontends through the gateway (`encore-frontend`). A plain `http` route has none; call it through the SDK's service client by name.

## Webhooks

A webhook endpoint (Stripe, GitHub, Slack) is an ordinary framework route under an `http` spec, exposed on a gateway at the path the provider calls. Verify the signature against the **raw** request body, before any JSON parsing, using a signing secret declared with `encore-secret`. Return 2xx quickly, and hand slow work to Pub/Sub (`encore-pubsub`). The language reference shows how to get the raw body in each framework.

## Verify

1. `encore debug meta --format json` lists the endpoints and the gateway routes.
2. `encore check 'curl /products/1 -i'` returns the expected status and body through the gateway. A 404 there, while `http://localhost:4000/<service>/products/1` works, means the route isn't exposed.
3. An unexposed route answers 404 through the gateway: `encore check 'curl /internal/reindex --no-fail -w "%{http_code}\n"'`.
