---
name: encore-mcp
description: Connect a coding agent to Encore's MCP server - `encore mcp` serves the local tools (services, endpoints, traces, logs, databases, Pub/Sub, buckets, Redis, cron, config) and the Encore Platform tools for deployed environments over one stdio connection. Use to set up MCP in Claude Code, Codex, Cursor or another agent, or to pick the MCP tool for an inspection.
---

# Encore MCP server

| Server | How to reach it | Gives the agent |
| --- | --- | --- |
| `encore mcp` (recommended) | stdio command | The local tools and the Encore Platform tools in one connection |
| Local daemon | `http://127.0.0.1:9400/mcp` (Streamable HTTP; `encore status` prints it) | The local tools only |
| Encore Platform | `https://api.encore.dev/mcp` (Streamable HTTP) | The Platform tools only, for CI or a machine without the Encore CLI |

Add a server only with the person's OK, and only when the session doesn't already have one: check the agent's MCP list first. Use MCP tools only when they are actually available in the session. The CLI covers the same local ground (`encore-run`).

## Set it up

| Agent | Command or config |
| --- | --- |
| Claude Code | `claude mcp add --transport stdio --scope user encore -- encore mcp` |
| Codex | `codex mcp add encore -- encore mcp` |
| Cursor | `.cursor/mcp.json`: `{"mcpServers": {"encore": {"command": "encore", "args": ["mcp"]}}}` |
| Other agents | A stdio MCP server that runs `encore mcp` |

One server covers every Encore app on the machine: each local tool takes the app directory as its `app` argument. Calling a tool opens the checkout's session and starts the services or databases it needs, so `encore run` doesn't need to be open. A worktree path gets that worktree's own session and data.

Agents load MCP servers when a session starts. To check a new server, start a fresh session that calls a read-only tool, for example `claude -p "Call the encore MCP server's services_list tool for the app in $(pwd) and print what it returns." --allowedTools mcp__encore__services_list`. If it lists the app's services, tell the person it works and that this session gets it after a restart. `encore mcp list` shows the clients that have connected.

## Platform tools

Platform tools say so in their descriptions. Where one has the same name as a local tool, it gets a `cloud_` prefix (`cloud_config_list`, `cloud_cron_trigger`).

- **Authorization:** the first Platform call starts a browser authorization, separate from `encore auth login`. When a tool returns an authorization link, show it to the person, wait for them to approve, then retry. `encore mcp login` signs in ahead of time, or reviews and changes the permissions granted.
- **Plan, then apply:** `app_create`, `env_undeploy` and other consequential tools take `dry_run=true` first and return a plan. Show the plan to the person and apply it only after they confirm.

For the HTTP endpoint (CI, hosted agents), add it with `claude mcp add --transport http encore-cloud https://api.encore.dev/mcp`. The first call opens a browser for OAuth. For CI, the person generates an API key in the Platform Dashboard (**Settings → API Keys**) and adds it as a header: `--header "Authorization: Bearer <key>"`. They paste the key themselves, and it stays out of source control.

| Task | Platform tools |
| --- | --- |
| Environments and deploys | `env_list`, `rollout_list`, `rollout_get`, `rollout_watch`, `rollout_logs`, `rollout_trigger`, `build_list`, `build_logs` |
| Traces, logs, metrics | `telemetry_traces_list`, `trace_details`, `telemetry_logs_list`, `telemetry_metrics_list`, `metrics_query` |
| Deployed APIs and data | `api_describe`, `api_call`, `db_query` (read-only), `db_schema`, `db_migrations_list` |
| Config and secrets | `cloud_config_list` (`config_list` over HTTP), `secret_list`, `config_stage`, `inputs_drafts_commit` |
| Tests in CI | `tests_list`, `tests_get`, `tests_history`, `tests_coverage` |

## Local tools by task

| Task | Tools |
| --- | --- |
| What the app is, and whether it parses | `status`, `metadata`, `services_list`, `rebuild` |
| Sessions | `sessions_open`, `sessions_list`, `sessions_stop`, `services_stop`, `worktree_resolve` |
| Call an endpoint and see what it caused | `call`, then `traces_list`, `traces_get`, `logs`, `propagation` |
| Tests and checks | `test`, `job` (a long run's output), `validate`, `validation_get` |
| Scaffolding and clients | `service_templates`, `service_create`, `gen_clients` |
| Metrics and attributes | `metrics_list`, `metrics_get`, `attributes_list`, `attributes_get` |
| Postgres | `postgres_query`, `postgres_execute`, `postgres_migrations`, `postgres_migrate`, `postgres_reset` |
| ClickHouse | `clickhouse_query`, `clickhouse_execute`, `clickhouse_tables`, `clickhouse_migrate` |
| Buckets | `objects_buckets`, `objects_list`, `objects_read`, `objects_write`, `objects_delete` |
| Redis | `redis_keys`, `redis_get`, `redis_delete` |
| Pub/Sub | `pubsub_publish`, `pubsub_queues`, `pubsub_history`, `pubsub_message`, `pubsub_release` |
| Cron | `cron_list`, `cron_trigger`, `cron_set` (local schedule on or off for this checkout) |
| Secrets (names only, never values), config, env vars | `secrets_list`, `config_list`, `config_show`, `config_set`, `config_validate`, `env_set` |
| CORS errors from a frontend | `cors_check` with the page's `origin` |
| Policies and namespaces | `policy_check`, `policy_eval`, `namespace_list`, `namespace_fork`, `namespace_empty` |
| The installed SDK's guidance | `docs_get`, `docs_search` |

The local tools can run queries and call endpoints against local data. Use the write tools (`postgres_execute`, `objects_write`, `pubsub_publish`, `*_reset`, `namespace_empty`) when the task calls for them, and say what you changed. Never ask the person to paste a secret value into the chat: in hosts that show MCP Apps, `secrets_list` shows a form where they enter values themselves, and `config_ask` and `env_ask` ask them for config and environment values the same way. Otherwise they run `encore secret set` (`encore-secret`).
