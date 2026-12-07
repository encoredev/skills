---
name: encore-mcp
description: Connect a coding agent to Encore's MCP servers - the local server in the Encore daemon (services, endpoints, traces, logs, databases, Pub/Sub, buckets, Redis, cron, config) and the Cloud MCP server for deployed environments. Use to set up MCP in Claude Code, Codex, Cursor or another agent, or to pick the MCP tool for an inspection.
---

# Encore MCP servers

| Server | URL | Gives the agent |
| --- | --- | --- |
| Local | `http://127.0.0.1:9400/mcp` | Every Encore app on this machine: app model, calls, traces, logs, metrics, databases, Pub/Sub, buckets, Redis, cron, secrets metadata, config, policies, namespaces |
| Cloud | `https://api.encore.dev/mcp` | Deployed environments on Encore Cloud: deploys and build logs, traces, metrics, infrastructure |

Add the servers only with the person's OK, and only when the session doesn't already have them: check the agent's MCP list first. Use MCP tools only when they are actually available in the session. The CLI covers the same ground (`encore-run`).

## Local server

The Encore daemon serves it over Streamable HTTP. `encore status` prints the URL. One endpoint serves every app: each tool takes the app directory as its `app` argument. Calling a tool starts the services or databases it needs, so `encore run` doesn't need to be open.

| Agent | Command or config |
| --- | --- |
| Claude Code | `claude mcp add --transport http --scope user encore-local http://127.0.0.1:9400/mcp` |
| Codex | `codex mcp add encore-local --url http://127.0.0.1:9400/mcp` |
| Cursor | `.cursor/mcp.json`: `{"mcpServers": {"encore-local": {"url": "http://127.0.0.1:9400/mcp"}}}` |
| Other agents | An HTTP (Streamable HTTP) MCP server at the URL above |

Agents load MCP servers when a session starts. To check a new server, start a fresh session that calls a read-only tool, for example `claude -p "Call the encore-local MCP server's services_list tool and print what it returns." --allowedTools mcp__encore-local__services_list`. If it lists the app's services, tell the person it works and that this session gets it after a restart. `encore mcp list` shows the clients that have connected.

## Cloud server

```bash
claude mcp add --transport http encore-cloud https://api.encore.dev/mcp
```

The first call opens a browser for OAuth: the person signs in. In Claude Code, they can also run `/mcp`, select `encore-cloud` and choose **Authenticate**. For CI, the person generates an API key in the Platform Dashboard (**Settings → API Keys**) and adds it as a header: `--header "Authorization: Bearer <key>"`. They paste the key themselves, and it stays out of source control.

## Local tools by task

| Task | Tools |
| --- | --- |
| What the app is, and whether it parses | `status`, `metadata`, `services_list`, `rebuild` |
| Call an endpoint and see what it caused | `call`, then `traces_list`, `traces_get`, `logs`, `propagation` |
| Tests and checks | `test`, `validate`, `validation_get` |
| Metrics | `metrics_list`, `metrics_get` |
| Postgres | `postgres_query`, `postgres_execute`, `postgres_migrations`, `postgres_migrate`, `postgres_reset` |
| ClickHouse | `clickhouse_query`, `clickhouse_execute`, `clickhouse_tables`, `clickhouse_migrate` |
| Buckets | `objects_buckets`, `objects_list`, `objects_read`, `objects_write`, `objects_delete` |
| Redis | `redis_keys`, `redis_get`, `redis_delete` |
| Pub/Sub | `pubsub_publish`, `pubsub_queues`, `pubsub_history`, `pubsub_message`, `pubsub_release` |
| Cron | `cron_trigger` |
| Secrets (names only, never values) and config | `secrets_list`, `config_list`, `config_show`, `config_set` |
| Policies and namespaces | `policy_check`, `policy_eval`, `namespace_list`, `namespace_fork` |

The local tools can run queries and call endpoints against local data. Use the write tools (`postgres_execute`, `objects_write`, `pubsub_publish`, `*_reset`) when the task calls for them, and say what you changed.
