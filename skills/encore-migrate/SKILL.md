---
name: encore-migrate
description: Move a backend onto the Encore Cloud SDK - adopt an Express, Fastify, NestJS, FastAPI, Django, net/http or Axum app in place, replace its Compose databases, queues and buckets with SDK declarations one resource at a time, run the `encore migrate` assistant, or upgrade an Encore v1 app (`encore.app`, `api()`, `//encore:api`) to the Cloud SDK. Use for any migration to Encore or from Encore v1.
---

# Migrate to the Cloud SDK

Encore runs ordinary framework apps, so a migration keeps the framework, routes and business logic. It changes three things: manifests, how the server starts, and how resources are declared. Work on a branch of its own.

## First, ask how the person wants to migrate

Before changing any code, give the person the choice:

1. **The migration assistant in the development dashboard** (`encore migrate`). A guided, interactive flow: a coding agent the person picks analyzes the services and their infrastructure and proposes phases, and the person decides what moves and when. It fits a backend with several services, or a person who wants to review and commit each step themselves. See *The migration assistant* below.
2. **In this conversation.** You do the work with the paths below, one resource at a time. It fits a single service, or a person who wants it done here.

Then follow their choice. Don't run both on the same checkout at once: the assistant's agents and your edits would change the same files.

## The migration assistant

Needs: an Encore app (`encore.app.json`; run `encore app init` first), a git repository (uncommitted changes are fine), and a coding agent that speaks ACP (Claude Code, Codex, Gemini CLI, Copilot, Cursor, OpenCode, ...) installed and signed in on this machine. Services in TypeScript, Go, Python and Rust move; other services and frontends are listed with the reason and stay as they are.

Run `encore migrate` from a shell that has the `PATH` and API keys the person's agent needs: the migration agent starts in the environment of the shell that ran it. If yours lacks them, ask the person to run it in their own terminal. It opens the Migration page of the development dashboard and prints its URL; give the person the URL. On that page the person:

1. Picks the agent and clicks **Start**. The agents run inside the Encore daemon, so the migration goes on when the page or terminal is closed.
2. Reviews the plan. A lead agent reports each service (framework, how it starts, its infrastructure, grouped into domains) and proposes **phases**, with the services others depend on first. Each resource has a fit: *compatible* is swapped without asking, *not compatible* (Kafka offset replay, S3 lifecycle rules, Redis streams) only if the person approves, and *none* (Elasticsearch, MongoDB) is kept. The person can reorder phases, move services to later, and mark resources to keep. Approving the plan starts the first phase.
3. Answers questions as they come: an incompatible swap, anything that copies or deletes data, a baseline check that fails. Permission requests from the agent can only be answered in the dashboard.
4. Follows the phase. Each service moves in its own git worktree under `~/.encore/worktrees/`: it gets an `encore.service.json` and listens on `PORT`, passes a baseline check, then swaps one resource at a time, each checked against the baseline (starts within 120 seconds, smoke requests answer as expected, tests pass). Then Encore merges the worktrees into the checkout (keeping edits made meanwhile), checks every service moved so far, and stops.
5. Reviews and commits the phase (the page drafts a commit message; the agents never commit, push, move production data or deploy), and starts the next phase.

While it runs, leave the code to the assistant: the checkout changes only when a phase merges. From the terminal:

```bash
encore migrate status [--json]               # services and open questions, with their IDs
encore migrate answer <question> <answer>    # an option number, its label, or free text
encore migrate pause                         # then: encore migrate resume
encore migrate complete                      # between phases; unmoved services stay as they are
```

- The record is in `.encore/migration/` (`journal.jsonl`, `notes/`). Only Encore writes it. It is meant to be committed, but `encore app init` ignores `/.encore`: to commit it, replace that `.gitignore` line with `/.encore/*` and `!/.encore/migration/`.
- If the daemon restarts, the migration stops. Run `encore migrate` and continue from the dashboard. There's no discard command: pause it, or complete it between phases, and revert merged changes with git.
- An agent outside the ACP registry, or one started differently, goes in the user settings (`encore settings edit --user`) as `[migrate.agents.<id>]` with `name`, `command` and `args`.

Done when every service the person picked has moved and `encore migrate complete` has run. Then check the result as in A and B: review the manifests and the SDK declarations that replaced the clients, and run `encore check` and `encore test`.

## Pick the path

When migrating in this conversation:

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
- **Authentication:** keep the existing middleware, or move it to the gateway (`encore-auth`).

## C. Encore v1 to the Cloud SDK

The Encore CLI still runs a v1 app as it is (it hands v1 apps to a pinned v1 component), so the app keeps working while it migrates. To run one of Encore v1's commands outside the app, prefix it with `encore v1` (`encore v1 app clone`). The assistant (`encore migrate`, above) also moves v1 apps, but needs `encore.app.json`: do step 1 first.

1. **App manifest:** rename `encore.app` to `encore.app.json` (still HuJSON). Remove `global_cors`: CORS moves to the gateway.
2. **Gateway:** v1 had an implicit gateway. Create `gateway/encore.gateway.json` with `{"name": "api"}` and the old `global_cors` settings in its `cors` object, in `snake_case`.
3. **Services:** replace each `encore.service.ts`, or Go package with `//encore:api`, with an `encore.service.json` (`name`, `lang`, `api.specs`, `api.expose`). Expose `/orders` and `/orders/{*rest}` to route a prefix and everything below it.
4. **APIs:** move `api(...)` endpoints and `//encore:api` functions onto a web framework (Express, Hono, Fastify, `net/http`, Chi, Gin). Keep the paths, so clients don't notice.
5. **Service calls:** replace `~encore/clients` and cross-service Go calls with generated clients (`"clients": ["billing"]`) or the SDK's service client.
6. **Auth handlers and middleware:** they move to a service-hosted gateway (`encore-auth`). Auth data passes to services as Request Context.
7. **Resources:** new import paths and constructors. Migrations stay where they are. Pub/Sub handlers receive a message wrapper. Cache clusters and keyspaces become Redis databases. The v1 `secrets` struct becomes explicit declarations. CUE config becomes `<name>.config.toml`.
8. **CLI:** `encore app create` → `encore app new` or `encore app init`; `encore app link` → `encore platform link`; `encore db` → `encore postgres`; `encore gen client` → `encore gen clients`, driven by `clients`; `encore mcp start` → `encore mcp` (stdio, local and Encore Platform tools) or the daemon's HTTP MCP server (`encore-mcp`).

For the construct-by-construct mapping, read `references/from-v1-<lang>.md` for the app's language (`typescript` or `go`; v1 had no Python or Rust).

Migrate one service at a time. After each one: `encore debug meta --format json` shows it with its routes and resources, `encore check` reaches its exposed routes, and `encore test` passes.
