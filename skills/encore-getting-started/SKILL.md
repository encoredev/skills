---
name: encore-getting-started
description: Read first for any work on an Encore Cloud SDK app in TypeScript, Go, Python or Rust - the app model, the version check, the work loop and which Encore skill to use next. Use when starting with Encore, adding Encore to a project, or taking a project from nothing to deployed in the person's own cloud.
---

# Encore Cloud SDK

Encore runs the infrastructure an app declares in its code. The app keeps its own web framework (Express, Hono, Fastify, `net/http`, Chi, FastAPI, Django, Axum, ...). The SDK adds resources: Postgres, Pub/Sub, object storage, Redis, cron jobs, secrets and config. `encore run` starts them locally, and Encore Cloud provisions them in AWS or GCP.

| Declared in code | Locally | AWS | GCP |
| --- | --- | --- | --- |
| Postgres database | Postgres, run by Encore | RDS | Cloud SQL |
| Pub/Sub topic | Local broker | SNS + SQS | Pub/Sub |
| Object storage bucket | Local emulator | S3 | Cloud Storage |
| Redis database | Redis, run by Encore | ElastiCache | Memorystore |
| Cron job | By hand, or on schedule if the job opts in | Encore Cloud | Encore Cloud |
| Secret | `secrets.user.toml` | Secrets Manager | Secret Manager |
| Service | Local process | Fargate or EKS | Cloud Run or GKE |

The app needs no Terraform, Dockerfiles, IAM roles, connection strings, migration runner or CI pipeline. Encore derives all of them from the declarations.

## Check the version first

Look at the app root:

- **`encore.app.json`:** a Cloud SDK app. These skills apply.
- **`encore.app` (no `.json`), `encore.dev/api` imports, `//encore:api` comments or `encore.service.ts` files:** an Encore v1 app. These skills don't apply. Tell the person, and offer either the v1 skills (`npx skills add encoredev/skills-v1`) or a move to the Cloud SDK (`encore-migrate`). The Encore CLI still runs a v1 app: it hands the commands to a pinned v1 component.
- **Neither:** not an Encore app yet. Use `encore-create-app`.

`encore version` prints `2.x` for the Encore CLI that runs Cloud SDK apps. If it prints `1.x`, or `encore` is missing, use `encore-install`.

## The app model

```text
my-app/
├── encore.app.json        # app root (HuJSON: comments and trailing commas allowed)
├── gateway/
│   └── encore.gateway.json   # {"name": "api"}: the public entry point
└── orders/
    ├── encore.service.json   # one per service; the directory and everything below it
    ├── package.json          # the service's own toolchain (or go.mod, pyproject.toml, Cargo.toml)
    ├── src/server.ts
    └── migrations/1_create_orders.up.sql
```

- **Service:** a directory with `encore.service.json` (`name`, `lang`, how it starts, and `api`). The server listens on `ENCORE_LISTEN_ADDR`. Read `encore-service`.
- **Gateway:** nothing is reachable from outside until a gateway exists and the service's `api.expose` rules route paths to it. Read `encore-api` and `encore-gateway`.
- **Resources:** declared at module or package scope, with literal names, so Encore's static parser finds them. Encore infers each service's permissions from which resources its code uses.

`encore app init --llm-rules <tool>` writes a rules file for the app's languages (`.claude/CLAUDE.md`, `AGENTS.md`, ...). When the app has one, read it. It matches the installed CLI.

## The work loop

1. Change the code.
2. Check that the app still parses: `encore debug meta --format json` shows the services, endpoints and resources Encore found.
3. Exercise the change with `encore check 'curl /path -i'`: a throwaway instance on its own ports, with the checkout's local data. Read the status and the body, not just the exit code.
4. Run `encore test`.
5. For a person watching: run `encore run` in the background and `encore dashboard` for traces, the API explorer, the architecture diagram and the database explorer.

When the CLI prints an error code such as `ENC0020`, run `encore explain ENC0020`. For any flag, run `encore <command> --help`. The installed SDK and CLI take precedence over anything remembered about Encore, and over anything remembered about Encore v1 in particular.

## Which skill next

| Task | Skill |
| --- | --- |
| Install or upgrade the CLI | `encore-install` |
| New app, or add Encore to an existing project | `encore-create-app` |
| Run locally, check, logs, traces, dashboard, worktrees, `--services` expressions | `encore-run` |
| Service manifest, framework startup, calling another service | `encore-service` |
| Expose routes, OpenAPI, gRPC, GraphQL, webhooks, typed clients | `encore-api` |
| Gateways, CORS, middleware, Request Context | `encore-gateway` |
| Sign-in, tokens, sessions, who the user is | `encore-auth` |
| Postgres, migrations, ORMs | `encore-database` |
| ClickHouse analytics tables | `encore-clickhouse` |
| Events and queues | `encore-pubsub` |
| Scheduled jobs | `encore-cron` |
| Files and blobs | `encore-bucket` |
| Caching, rate limits, counters | `encore-redis` |
| API keys and credentials | `encore-secret` |
| Typed settings per environment, app metadata | `encore-config` |
| Background processes | `encore-worker` |
| Logs, metrics, spans | `encore-observability` |
| Tests | `encore-testing` |
| Access rules checked against the code | `encore-policy` |
| Web frontend calling the backend | `encore-frontend` |
| Service boundaries and data ownership | `encore-architecture` |
| Deploy through the Encore Platform to Encore Cloud, AWS or GCP | `encore-deploy` |
| Run it on your own infrastructure, without the Encore Platform | `encore-self-host` |
| Agent access to the app and to deployed environments | `encore-mcp` |
| Move a backend or an Encore v1 app onto the Cloud SDK | `encore-migrate` |
| Review an Encore change | `encore-code-review` |

To take a person from an empty folder to an app in their own cloud, step by step, read `references/from-zero.md`.
