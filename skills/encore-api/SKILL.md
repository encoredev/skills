---
name: encore-api
description: Expose an Encore Cloud SDK service's API - `api.specs` (HTTP, OpenAPI, gRPC, GraphQL), Encore's API framework, `api.expose` gateway routes, route conflicts, sensitive endpoints, typed clients and webhooks, in TypeScript, Go, Python or Rust. Use for a new endpoint or route, an `encore-api` service's endpoints, a 404 through the gateway, OpenAPI/gRPC/GraphQL, or receiving Stripe or GitHub webhooks.
---

# Expose APIs

A service serves its routes with its own web framework. Go and TypeScript endpoints moved from Encore v1 can instead keep Encore's API framework (below). `encore.service.json` tells Encore what the service serves (`api.specs`) and where it is reachable from outside (`api.expose`). For framework code, validation and webhooks in the app's language, read `references/<lang>.md` (`typescript`, `go`, `python`, `rust`).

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
- **`src` and `dst`:** a rewrite. `dst` may use only parameters that `src` binds, and a catch-all in `src` can fill only a catch-all in `dst`. A gRPC method can't be a `dst`, because gRPC clients call it at its own path (ENC0068): expose it with `grpc`. The query string is kept.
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

## Encore's API framework (Go and TypeScript)

A Go or TypeScript service can set `"type": "encore-api"` in `encore.service.json` and declare its endpoints in code instead of a spec: Go in one `api.Service` tree from `framework.encore.dev/v2/api`, TypeScript as exported `api()` constants from `@encore.dev/framework`. Encore reads the endpoints from the code. It exists for endpoints moved from Encore v1 (`encore-migrate`) and for services that already use it. Build a new service, or new endpoints outside such a service, on a web framework.

- Request fields come from the path, query, headers, cookies or JSON body, by struct tag (Go) or type marker (TypeScript). Invalid input answers 400 `invalid_argument` before the handler runs.
- Request bodies are limited to 2 MiB by default, raw endpoints included. A larger body answers 413. Raise or lift the limit per endpoint (Go `BodyLimit` or `api.NoBodyLimit`, TypeScript `bodyLimit` or `null`).
- Exposure still names a gateway: an `api.expose` rule, or in Go a route's `Expose: []string{"api"}`, which routes only that endpoint's methods. TypeScript's `expose: true` is refused (ENC0028).
- Endpoints take key-value `tags`, merged from domain to service to endpoint, which policies (`encore-policy`) and targeted middleware read.

## Typed clients

Each OpenAPI, gRPC or GraphQL spec, and a framework service's endpoints, get a typed client: for other services through their `clients` list (`encore-service`), and for frontends through the gateway (`encore-frontend`). A framework service's client is named `api` (`users.api.get(...)`, Go package `usersapi`). A plain `http` route has none; call it through the SDK's service client by name.

- A GraphQL client has a typed function for each named operation in the `.graphql` files the caller lists, as in `"clients": [{"service": "catalog", "graphql": "queries/*.graphql"}]`, plus `execute` and `subscribe` for raw documents.
- `encore gen openapi` writes one OpenAPI 3.1 document of the framework endpoints and OpenAPI specs, for API docs or other generators. `-g api` describes what the `api` gateway exposes, at its public paths.

## Webhooks

A webhook endpoint (Stripe, GitHub, Slack) is an ordinary framework route under an `http` spec, exposed on a gateway at the path the provider calls. Verify the signature against the **raw** request body, before any JSON parsing, using a signing secret declared with `encore-secret`. Return 2xx quickly, and hand slow work to Pub/Sub (`encore-pubsub`). The language reference shows how to get the raw body in each framework.

- Locally, an unset secret reads `""`, so every signature check fails until you set it (`encore-secret`). Deployed, reading an unset secret fails.
- Leave the webhook path out of the auth middleware's `match` (`encore-auth`): the provider sends a signature, not a user's credential.
- Handle each event idempotently: providers redeliver.

## Verify

1. `encore debug meta --format json` lists the endpoints and the gateway routes.
2. `encore check 'curl /products/1 -i'` returns the expected status and body through the gateway. A 404 there, while `curl http://localhost:4000/<service>/products/1` under `encore run` works, means the route isn't exposed. `encore check` boots its own copy of the app and targets the app's only (or first) gateway; test another gateway under `encore run` at its URL.
3. An unexposed route answers 404 through the gateway: `encore check 'curl /internal/reindex --no-fail -w "%{http_code}\n"'`.
