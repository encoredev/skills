# Encore Skills

Agent skills for building backends with the [Encore Cloud SDK](https://encore.dev/docs), in TypeScript, Go, Python and Rust.

Encore runs the infrastructure your code declares. Your app keeps its own web framework (Express, Hono, Fastify, `net/http`, Chi, FastAPI, Django, Axum, ...), and the SDK adds Postgres, Pub/Sub, object storage, Redis, cron jobs, secrets and config. `encore run` starts all of it locally, and the Encore Platform deploys it to Encore Cloud or to your own AWS or GCP account.

These skills teach a coding agent to set up Encore, build with each primitive in your language, verify changes end to end, and deploy. An agent with them installed can take an empty folder, or an existing backend, all the way to production.

> **On Encore v1?** If your app has an `encore.app` file (no `.json`), or uses `encore.dev/api` or `//encore:api`, it is an Encore v1 app. Install the [Encore v1 skills](https://github.com/encoredev/skills-v1) instead, or move to the Cloud SDK with the `encore-migrate` skill.

## Install

```bash
npx skills add encoredev/skills
```

Works with Claude Code, Cursor, Codex, OpenCode, GitHub Copilot and [many more agents](https://github.com/vercel-labs/skills). To install everything without prompts:

```bash
npx skills add encoredev/skills --skill '*' -a claude-code -y        # this project
npx skills add encoredev/skills --skill '*' -a claude-code -g -y     # all your projects
npx skills add encoredev/skills --list                               # see the skills first
```

In Claude Code, you can install them as a plugin instead:

```bash
claude plugin marketplace add encoredev/skills
claude plugin install encore-skills@encore-skills
```

Restart your agent after installing.

### Upgrading from the Encore v1 skills

Before the Cloud SDK, this repository held the Encore v1 skills (`encore-go-api`, `encore-webhook`, ...). In a terminal, one command moves them to the Cloud SDK skills:

```bash
npx skills update --discover                         # add -g for skills installed globally
```

It updates the skills that kept their names, asks to remove the ones that were dropped, and installs the new ones. Run without prompts (`-y`, CI or an agent), `npx skills update` keeps the dropped skills. Then, or to stay on Encore v1, remove the old set and install again:

```bash
npx skills remove encoredev/skills                   # every skill installed from this repository
npx skills add encoredev/skills --skill '*'          # then either this, for Cloud SDK apps
npx skills add encoredev/skills-v1 --skill '*'       # or this, for Encore v1 apps
```

Add `-g` to both commands for skills installed globally. If `remove` finds nothing to remove (an install with no skills lock file), run `npx skills remove` and pick the old Encore skills.

With the Claude Code plugin, run `claude plugin update encore-skills@encore-skills` and restart Claude Code. To stay on Encore v1, install `encore-skills-v1` from `encoredev/skills-v1` instead.

## How the skills are organized

There is one skill per topic, not one per language. Each `SKILL.md` covers what every language shares: the concept, the manifest fields, the CLI and the rules. Code for each language lives in `references/typescript.md`, `go.md`, `python.md` and `rust.md`, and the agent reads only the file for your app's language.

Start with `encore-getting-started`: it checks which Encore version the app uses, and explains the app model and the work loop.

## Skills

### Setup and workflow

| Skill | What it does |
| --- | --- |
| `encore-getting-started` | Read first: the app model, the version check, the work loop, and the path from an empty folder to your own cloud |
| `encore-install` | Install or upgrade the CLI |
| `encore-create-app` | Create an app, or add Encore to an existing project without rewriting it |
| `encore-run` | Run locally, check changes with `encore check`, read logs, traces and metrics, run a subset of services |
| `encore-deploy` | Log in, link the app, deploy, fix failed deploys, connect AWS or GCP |
| `encore-self-host` | Build Docker images, write the infra config, and run the app on your own infrastructure |
| `encore-mcp` | Connect `encore mcp` to your agent and sign in to its Platform tools |
| `encore-migrate` | Adopt Encore in an existing backend, or upgrade an Encore v1 app |

### Building

| Skill | What it does |
| --- | --- |
| `encore-service` | Service manifests, framework start-up, tracing, shutdown, calls between services |
| `encore-api` | Expose routes on gateways, OpenAPI, gRPC, GraphQL, typed clients, webhooks |
| `encore-gateway` | Gateways, CORS, CSRF and path checks, middleware, Request Context |
| `encore-auth` | Sign-in in gateway middleware, JWTs, sessions, the user in services and tests |
| `encore-database` | Postgres, migrations, queries, transactions, ORMs |
| `encore-clickhouse` | ClickHouse analytics databases, migrations, parameterized queries, bulk inserts |
| `encore-pubsub` | Topics, subscriptions, ordered topics, filters, retries, dead letters |
| `encore-cron` | Scheduled jobs |
| `encore-bucket` | Object storage, uploads, public and signed URLs |
| `encore-redis` | Caching, rate limits, counters and other Redis data structures |
| `encore-secret` | API keys and credentials, per environment |
| `encore-config` | Typed configuration per environment, app metadata |
| `encore-worker` | Background processes that serve no HTTP |
| `encore-observability` | Logs, metrics and custom spans |
| `encore-testing` | Isolated per-test infrastructure, system tests, CI |
| `encore-frontend` | Web frontends, generated gateway clients, CORS |

### Design and review

| Skill | What it does |
| --- | --- |
| `encore-architecture` | Service boundaries, data ownership, calls versus events |
| `encore-policy` | Rules over the app model, checked against the code |
| `encore-code-review` | Review an Encore change before merging |

## Contributing

See [AGENTS.md](AGENTS.md) for the layout, the frontmatter rules and how to check each skill against the SDK.

## License

Apache-2.0
