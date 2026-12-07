---
name: encore-architecture
description: Design an Encore Cloud SDK app's structure - one service or several, where service boundaries go, calls versus Pub/Sub, who owns which data, domains for grouping, mixing languages, and process allocation. Use when planning a new backend, splitting or merging services, or reviewing a proposed boundary.
---

# App structure

One Encore app holds the whole backend: its services, gateways, frontends and resources, in any mix of TypeScript, Go, Python and Rust. Encore only runs, provisions, traces and draws what is inside the app, so keep the backend in one app. Parts not yet moved to Encore stay where they are and talk to it over their APIs.

## Start with one service

A new app starts with one service. Direct function calls and database transactions are easier to change than interfaces between services. Directories, modules and packages organize code without a service boundary.

Add a service when one of these holds:

- It owns a cohesive capability with its own operations and data.
- Its failure isolation, scaling or security needs differ from the rest.
- An existing external system already gives it a network interface.

Keep behavior together when most changes touch both sides, one transaction must cover the operation, or neither side can do useful work alone. Splitting `handlers`, `logic` and `database` into services only turns local calls into network calls.

A service is a code and API boundary. Whether services run in one process or separately is **process allocation**, set per environment in the Platform Dashboard. Use it for isolation and independent scaling instead of adding services.

## How services talk

| Need | Use |
| --- | --- |
| The caller needs the answer now | A service call: `"clients": ["billing"]` in the caller's `encore.service.json` generates a typed client, or the SDK's service client calls by name. Both propagate traces and Request Context (`encore-service`). |
| The caller doesn't wait for the effect, or several consumers react | A Pub/Sub topic (`encore-pubsub`). Handlers must be idempotent: messages can be delivered more than once. |
| A long chain of synchronous calls | Restructure. Each hop makes the request depend on one more service. |

A database transaction and a publish are separate operations. When both must happen together, use an outbox: write the event to a table in the same transaction, and publish it from a worker or cron job.

## Data ownership

Each database belongs to the service that declares it, and that service owns its schema, migrations and writes. Other services use its API or its events.

Shared access is possible (`Database.named`, `postgres.Named`, `Database::named`; `encore-database`). It fits reporting, incremental migrations, or cases where an API adds more complexity than it removes. Before sharing, decide who owns migrations and writes. Shared schema access couples the readers to every schema change. When reporting queries start to compete with transactions, give reporting its own read model, fed from events.

## Layout

```text
my-app/
├── encore.app.json
├── gateway/encore.gateway.json
├── commerce/                 # a grouping directory
│   ├── encore.domain.json    # optional: a domain for policies and grouping
│   ├── orders/encore.service.json
│   └── payments/encore.service.json
└── identity/
    └── users/encore.service.json
```

- Services can't nest: each directory belongs to at most one service (ENC0020).
- Services, gateways and frontends share one namespace of names. A name becomes a local hostname (`orders.localhost`) and the base of cloud resource names, so it is a DNS label: lowercase letters, digits and hyphens, starting with a letter, not ending with a hyphen, no `--`, at most 63 characters. `all` and `shared` are reserved. `encore explain` covers the error codes a bad name gets.
- Grouping directories change neither APIs nor deployment. `encore.domain.json` declares a domain over what's below it, for policies and tags (`encore-policy`). The architecture diagram draws each service inside its domain.
- `encore.app.json` doesn't have to be at the repository root: the app can sit in a subdirectory of a larger monorepo.

## Languages and workspaces

Each language keeps its own package manager and workspace files, so a TypeScript and a Go service can sit side by side:

- **TypeScript:** a service uses the nearest `package.json` at or above its directory within the app. npm, pnpm, Yarn and Bun workspaces work; `encore run` installs a service's missing packages from the workspace root.
- **Go:** services share one `go.mod` at the app root or have one each. A `go.work` applies.
- **Python:** give each service its own project and lockfile (`uv.lock`, `poetry.lock`, `Pipfile.lock`, `pdm.lock`). A uv workspace member without its own lockfile needs `dev`, `test` and `build` commands that go through `uv`.
- **Rust:** each service is its own Cargo package; the packages can share a Cargo workspace.

Shared code outside a service, such as a workspace package or a path dependency, is part of each service that imports it: changing it rebuilds them. Use it for types and helpers, not to share a database or bypass a service's API.

## The external interface

A service's routes are internal by default. `api.expose` rules publish routes on a gateway (`encore-api`). CORS and authentication run at the gateway (`encore-gateway`, `encore-auth`), which can set typed Request Context that follows the request into downstream calls. Exposure decides what a gateway routes, not who may call: other services can reach unexposed routes, so the service that owns a record still checks who may act on it.

Public paths don't have to change when the implementation moves to another service. A gateway rewrite rule maps the old path.

## Review a proposed boundary

- Does the service own a cohesive capability? Which operations and schema changes are its?
- Which calls and events cross the boundary? What does a caller do when it's down?
- Does the caller need an immediate result?
- Would most changes still touch both services?
- Could process allocation meet the scaling or isolation need without a new service?

To split a service, move the operations and their data together, replace direct calls across the new boundary with service calls or events, and decide data access during the transition. Then check the result in the architecture diagram (`encore dashboard`: on the Overview and in the Service Catalog), which draws the calls between services and the routes each gateway serves. Test the calls that now cross the boundary: `encore test -s '::<service>'` tests a service and every service that calls it (`encore-run` covers the expressions).
