---
name: encore-architecture
description: Design an Encore Cloud SDK app's structure - one service or several, where service boundaries go, calls versus Pub/Sub, who owns which data, domains for grouping, mixing languages, and process allocation. Use when planning a new backend, splitting or merging services, laying out a monorepo or workspace, or reviewing a proposed boundary.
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

A service is a code and API boundary. Whether services run in one process or separately is **process allocation**, set per environment in the Platform Dashboard. Use it for isolation and independent scaling instead of adding services. Self-hosted, image groups in `encore.build.toml` do the same (`encore-self-host`).

## How services talk

| Need | Use |
| --- | --- |
| The caller needs the answer now | A service call. When the target declares an OpenAPI, gRPC or GraphQL spec in `api.specs`, or is an `encore-api` service, list it in the caller's `"clients": ["billing"]` to get a typed client (`encore-api`). Otherwise call it by name with the SDK's service client (`serviceClient("billing")`, `clients.NewServiceClient`, `clients.service_client`, `ServiceClient::new`). Both propagate traces and Request Context (`encore-service`). |
| The caller doesn't wait for the effect, or several consumers react | A Pub/Sub topic (`encore-pubsub`). Handlers must be idempotent: messages can be delivered more than once. |
| A long chain of synchronous calls | Restructure. Each hop makes the request depend on one more service. |

A database transaction and a publish are separate operations. When both must happen together, use an outbox: write the event to a table in the same transaction, and publish it from a worker or cron job (`encore-worker`, `encore-cron`).

## Data ownership

Each database belongs to the service that declares it, and that service owns its schema, migrations and writes. Other services use its API or its events.

Shared access is possible (`Database.named`, `postgres.Named`, `Database::named`; `encore-database`). It fits reporting, incremental migrations, or cases where an API adds more complexity than it removes. Before sharing, decide who owns migrations and writes. Shared schema access couples the readers to every schema change. When reporting queries start to compete with transactions, give reporting its own read model, fed from events.

## Layout

- Group services in directories. Grouping directories change neither APIs nor deployment. An `encore.domain.json` declares a domain over what's below it, for policies and tags (`encore-policy`), and the architecture diagram draws each service inside its domain.
- Components can't nest: services, gateways, frontends and system test suites each sit in their own sibling directory (ENC0020). A standalone `encore.gateway.json` may share a service's directory, but not sit inside or above it. Domains do nest.
- Services, gateways and frontends share one namespace of names, each a DNS label (`encore-service`).
- `encore.app.json` doesn't have to be at the repository root: the app can sit in a subdirectory of a larger monorepo.

## Languages and workspaces

Each language keeps its own package manager and workspace files, so a TypeScript and a Go service can sit side by side:

- **TypeScript:** a service uses the nearest `package.json` at or above its directory within the app. npm, pnpm, Yarn and Bun workspaces work; `encore run` installs a service's missing packages from the workspace root.
- **Go:** services share one `go.mod` at the app root or have one each. A `go.work` applies.
- **Python:** give each service its own project and lockfile (`uv.lock`, `poetry.lock`, `Pipfile.lock`, `pdm.lock`). A uv workspace member without its own lockfile runs with plain `python3`, without its dependencies: set its `dev` and `test` commands to go through `uv run`, and give it a `build` command and `start`.
- **Rust:** each service is its own Cargo package; the packages can share a Cargo workspace.

Shared code outside a service, such as a workspace package or a path dependency, is part of each service that imports it: changing it rebuilds them. Use it for types and helpers, not to share a database or bypass a service's API.

## The external interface

Frontends and external clients reach services only through a gateway (`encore-gateway`, `encore-frontend`). Calls between services skip it, so gateway middleware doesn't run on them.

Exposure decides what a gateway routes, not who may call: other services reach unexposed routes, so the service that owns a record checks who may act on it (`encore-auth`). Public paths don't have to change when the implementation moves to another service: a gateway rewrite rule maps the old path (`encore-api`).

## Review a proposed boundary

- Does the service own a cohesive capability? Which operations and schema changes are its?
- Which calls and events cross the boundary? What does a caller do when it's down?
- Does the caller need an immediate result?
- Would most changes still touch both services?
- Could process allocation meet the scaling or isolation need without a new service?

To split a service, move the operations and their data together, replace direct calls across the new boundary with service calls or events, and decide data access during the transition. Then check the result in the architecture diagram (`encore dashboard`: on the Overview and in the Service Catalog), which draws the calls between services and the routes each gateway serves. Run the callers' tests with `encore test -s '::<service>'`, which tests a service and every service that calls it (`encore-run` covers the expressions); they mock the new service's client, since a call to another service answers 501 under `encore test`. Test the real call across the boundary in a system test (`encore-testing`; `encore test -s 'kind(suite)'`).
