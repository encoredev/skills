---
name: encore-mcp
description: Connect a coding agent to Encore's MCP server - one `encore mcp` stdio server, added at user scope, serves the local tools (services, endpoints, traces, logs, databases, Pub/Sub, buckets, Redis, cron, config) and, after `encore mcp login`, the Encore Platform tools for deployed environments. Use when setting up MCP in an agent, signing in to the Platform tools, or inspecting an app through MCP.
---

# Encore MCP server

An agent needs one Encore MCP server: `encore mcp`, a stdio server added once at user scope. It serves every Encore app on the machine, and it proxies the Platform tools to deployed environments once the person has signed in with `encore mcp login`.

Check the agent's MCP config in every scope first (Claude Code: user, project and local). The goal is one user-scope entry that runs `encore mcp` and no other Encore entries. Offer to remove the rest: project- or local-scope entries (they shadow the user entry), and any entry named `encore-cloud` or pointing at `http://127.0.0.1:9400/mcp` or `https://api.encore.dev/mcp`, or running Encore v1's `mcp run` or `mcp start`. Add or change a server only with the person's OK, and use MCP tools only when they are available in the session. The CLI covers the same local ground (`encore-run`).

## Set it up

| Agent | Command or config |
| --- | --- |
| Claude Code | `claude mcp add --transport stdio --scope user encore -- encore mcp` |
| Codex | `codex mcp add encore -- encore mcp` |
| Cursor | `~/.cursor/mcp.json`: `{"mcpServers": {"encore": {"command": "encore", "args": ["mcp"]}}}` |
| Other agents | A user-level stdio MCP server that runs `encore mcp` |

Local tools about an app take an absolute path to the app root or a directory in it as the `app` argument. Tools start the services or databases they need, so `encore run` doesn't need to be open. A worktree path gets that worktree's own session and data.

Agents load MCP servers when a session starts. To check a new server, start a fresh session that calls a read-only tool, for example `claude -p "Call the encore MCP server's services_list tool for the app in $(pwd) and print what it returns." --allowedTools mcp__encore__services_list`. If it lists the app's services, tell the person it works and that this session gets it after a restart. `encore mcp list` shows the clients that have connected.

## Platform tools

Platform tools say so in their descriptions. Where one has the same name as a local tool, it gets a `cloud_` prefix (`cloud_config_list`, `cloud_cron_trigger`).

- **Sign in:** `encore mcp login` prints a URL and opens the browser when it can. There the person chooses the apps and permissions the server gets. The grant is separate from `encore auth login`, and the running server picks it up without a restart. Run it again to review or change the permissions. It waits up to five minutes for approval, so run it in the background, give the person the URL, and wait for `Encore MCP authorization saved.`
- **`login_required`:** returned with an authorization link when there's no grant yet, or when the tool needs a permission the grant lacks. Show the link, wait for the person to approve, then retry the call. If the same tool asks again after approval, the person's Platform role likely lacks the permission: an app or organization admin has to grant it.
- **`permission_denied`:** the grant or the person's Platform access doesn't cover the call. Offer `encore mcp login` to grant the app or permission. If their Platform role lacks it, an app admin has to give them access.
- **`cloud_unavailable`:** the Encore Platform can't be reached, or another authorization is still waiting for approval (only one waits at a time, across all agents). Finish that one, or let it time out after five minutes, then retry.
- **Plan, then apply:** when a tool's description calls for a plan (`app_create`, `env_undeploy`, ...), send `dry_run=true` and show the plan. Only after the person confirms, apply with the same arguments, `dry_run=false` and the returned `plan_id`.

Platform tools cover environments and rollouts, build and rollout logs, deployed traces, logs and metrics, read-only database queries, config and secrets, and CI test results. `inputs_drafts_commit` commits staged config and secret drafts, which the CLI can't.

## Local tools

Read the connected server's tool descriptions for the full list. Tools whose job isn't obvious from their names:

- `propagation`: service-to-service calls that lost their trace context or Request Context, when traces break apart or a service misses a Request Context field.
- `job`: the output of a long `test` or `validate` run.
- `cron_set`: turns a job's local schedule on or off for this checkout.
- `cors_check`: with the page's `origin` (and `method`, `path`, `credentials` for a write), simulates the browser request and explains a CORS or CSRF refusal.
- `namespace_fork`, `namespace_empty`: copy a local data namespace (databases, Redis, objects) into a new one, or delete its data.
- `docs_get`, `docs_search`: the installed SDK's guidance.

The local tools can run queries and call endpoints against local data. Use the write tools (`postgres_execute`, `objects_write`, `pubsub_publish`, `*_reset`, `namespace_empty`) when the task calls for them, and say what you changed. Never ask the person to paste a secret value into the chat: in hosts that show MCP Apps, `secrets_list` shows a form where they enter values themselves, and `config_ask` and `env_ask` ask them for config and environment values the same way. Otherwise they run `encore secret set` (`encore-secret`).
