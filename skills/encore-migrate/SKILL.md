---
name: encore-migrate
description: Move a backend onto the Encore Cloud SDK - adopt an Express, Fastify, NestJS, FastAPI, Django, net/http or Axum app in place, replace its Compose databases, queues and buckets with SDK declarations one resource at a time, run the `encore migrate` assistant, or upgrade an Encore v1 app (`encore.app`, `api()`, `//encore:api`) to the Cloud SDK. Use for any migration to Encore or from Encore v1.
---

# Migrate to the Cloud SDK

Encore runs ordinary framework apps, so a migration keeps the framework, routes and business logic. It changes three things: manifests, how the server starts, and how resources are declared. Work on a branch of its own.

Pick the path:

| Starting point | Path |
| --- | --- |
| A backend with no Encore in it | **A**, then **B** for its infrastructure |
| An Encore v1 app: `encore.app` with no `.json`, `encore.dev/...` imports, `//encore:api` | **C** |
| A large system moving gradually | **A** for one service at a time, starting with a low-risk, frequently changed service with clear boundaries. Unmoved parts stay where they are and talk to it over HTTP or gRPC. |

## A. Run the existing app under Encore

Follow `encore-create-app` (an existing project): `encore app init`, an `encore.service.json` per backend, `ENCORE_LISTEN_ADDR`, a gateway that exposes the routes that were public before. Provide what it needs to start, such as a database from its Compose file or variables from its `.env`, the way it already does. Done when `encore check` reaches its routes through the gateway and its tests pass under `encore test`.

## B. Move its infrastructure to Encore, one resource at a time

Once Encore provides a resource, Encore runs it locally and provisions it in every environment. Until then, a deployed app doesn't have it. For each resource:

1. Declare it with the SDK at module scope (`encore-database`, `encore-pubsub`, `encore-bucket`, `encore-redis`, `encore-cron`, `encore-secret`, `encore-config`).
2. Point the code at it: the SDK client, or the connection string the SDK exposes for an ORM.
3. Remove what it replaces: the Compose service, the environment variable, the hand-rolled scheduler.
4. Run `encore test` and `encore check`. Move to the next resource only when both pass.

Notes:

- **Existing migrations:** Encore applies numbered SQL files (`1_init.up.sql`). An ORM that writes its own migrations (Prisma, Drizzle, Django) keeps doing so: see the language reference in `encore-database`.
- **Data:** existing data stays where it is. Moving it is a separate decision for the person.
- **Scripts:** once a resource is Encore's, the project's own `npm test` or `pytest` that uses it only works under `encore test`. Tell the person, and suggest switching CI to `encore test`.
- **Environment variables:** an existing `.env` keeps working. Encore reads `.env` files at the app root and beside each service manifest, for `encore run` and deploys. Replace secret values in it with `${secret:Name}` references (`encore-config`).
- **Authentication:** keep the existing middleware, or move it to the gateway (`encore-gateway`).

### The migration assistant

`encore migrate` opens a migration view in the development dashboard. There, the person picks a coding agent that speaks ACP (Claude Code, Codex, Gemini CLI). The agent analyzes the services and infrastructure, proposes phases, migrates each service in its own git worktree, verifies it under `encore run`, and merges each phase back. Progress lives in `.encore/migration/`. From the terminal: `encore migrate status`, `encore migrate answer`, `encore migrate pause`, `encore migrate resume` and `encore migrate complete`. It needs an initialized app (`encore app init`) in a git repository.

Offer it when the person wants a hands-off, phased migration. Do the work yourself, resource by resource, when they want it in this conversation.

## C. Encore v1 to the Cloud SDK

The Cloud SDK CLI still runs a v1 app as it is (it hands v1 apps to a pinned v1 component), so the app keeps working while it migrates. `encore migrate` (above) also handles v1 apps.

1. **App manifest:** rename `encore.app` to `encore.app.json` (still HuJSON). Remove `global_cors`: CORS moves to the gateway.
2. **Gateway:** v1 had an implicit gateway. Create `gateway/encore.gateway.json` with `{"name": "api"}` and the old `global_cors` settings in its `cors` object, in `snake_case`.
3. **Services:** replace each `encore.service.ts`, or Go package with `//encore:api`, with an `encore.service.json` (`name`, `lang`, `api.specs`, `api.expose`). Expose `/orders` and `/orders/{*rest}` to route a prefix and everything below it.
4. **APIs:** move `api(...)` endpoints and `//encore:api` functions onto a web framework (Express, Hono, Fastify, `net/http`, Chi, Gin). Keep the paths, so clients don't notice.
5. **Service calls:** replace `~encore/clients` and cross-service Go calls with generated clients (`"clients": ["billing"]`) or the SDK's service client.
6. **Auth handlers and middleware:** they move to a service-hosted gateway (`encore-gateway`). Auth data passes to services as Request Context.
7. **Resources:** new import paths and constructors. Migrations stay where they are. Pub/Sub handlers receive a message wrapper. Cache clusters and keyspaces become Redis databases. The v1 `secrets` struct becomes explicit declarations. CUE config becomes `<name>.config.toml`.
8. **CLI:** `encore app create` → `encore app new` or `encore app init`; `encore app link` → `encore cloud link`; `encore db` → `encore postgres`; `encore gen client` → `encore gen clients`, driven by `clients`; `encore mcp start` → the daemon's HTTP MCP server (`encore-mcp`).

For the construct-by-construct mapping, read `references/from-v1-<lang>.md` for the app's language (`typescript` or `go`; v1 had no Python or Rust).

Migrate one service at a time. After each one: `encore debug meta --format json` shows it with its routes and resources, `encore check` reaches its exposed routes, and `encore test` passes.
