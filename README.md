# Encore Skills

Evaluate how to deploy a TypeScript, Go, Python or Rust backend to **your own AWS or Google Cloud (GCP) account**. Try the [Encore Cloud SDK](https://encore.dev/docs) locally with your existing framework, or start a new service.

Already on AWS or GCP? The assessment compares your current workflow with a small local trial. It flags which resources your team already manages and what would change in your code. It leaves infrastructure, data and deployment pipelines untouched.

With the SDK, `encore run` starts the infrastructure you declare in code, such as Postgres and Pub/Sub. Local development is free. Automated deployment to [your own cloud](https://encore.dev/docs/platform/deploy/own-cloud) requires a [paid Encore Platform plan](https://encore.dev/pricing) after any trial, plus your cloud bill. You can also build images and operate them yourself.

> **On Encore v1?** If your app has an `encore.app` file (no `.json`), or uses `encore.dev/api` or `//encore:api`, it is an Encore v1 app. Install the [Encore v1 skills](https://github.com/encoredev/skills-v1) instead, or move to the Cloud SDK with the `encore-migrate` skill.

## Evaluate deployment options

Install just the read-only assessment in your project.

```bash
npx skills add encoredev/skills --skill encore-assess-aws-gcp-deployment
```

Try either request in your agent.

- “Compare ways to deploy a new FastAPI service with Postgres and a background worker to our AWS account.”
- “We deploy this API to Cloud Run. How could we test a new queue consumer locally while keeping Terraform in charge of production?”

The agent should explain which option fits, cite relevant files when available, and outline a reversible test. The assessment needs no cloud credentials and makes no changes. Installing the skill itself adds files to your project.

## Choose skills or install the full collection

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

If you are comparing options, start with `encore-assess-aws-gcp-deployment`. For work on an Encore app, `encore-getting-started` checks the version and explains how to build and test changes.

## Skills

### Setup and workflow

| Skill | What it does |
| --- | --- |
| `encore-assess-aws-gcp-deployment` | Compare deployment and local testing options for AWS or Google Cloud before changing an app |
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

## Tools and data

The plugin contains instructions and examples. It includes no executable hooks, embedded credentials or bundled MCP server. The assessment is read-only. Further work depends on your requests, the client’s permissions and the tools you enable.

- Claude can read source files, service definitions, tests and deployment configuration using the tools you provide. It can consult public documentation. Exclude secrets, production data and credentials from prompts and test inputs.
- For implementation, Claude can edit files, use Git, run project commands and tests, install approved dependencies and start local services. [The Encore CLI](https://encore.dev/docs/installation) can fetch runtimes, local infrastructure and emulators. Running project code can contact any external services the project is configured to use.
- You can optionally [connect Encore tools](https://encore.dev/docs/mcp) through the CLI. Local tools can inspect and change local data, invoke endpoints, and return traces, logs and query results to Claude. Check the target and use isolated test data.
- Linking a repository, pushing code, or using authorized Platform tools can send source code, build inputs, configuration or requests to Encore, your connected Git provider and the configured cloud. Linking an existing repository can trigger a deployment. Platform tools may read telemetry and change resources within their authorization. Check the account, environment, approval policy and costs before deploying. Sign in through the provided authorization flows and enter secrets directly in the appropriate tool.

See [Encore documentation](https://encore.dev/docs), [source and issues](https://github.com/encoredev/skills), and the [Apache 2.0 license](LICENSE).
