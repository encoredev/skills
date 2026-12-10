---
name: encore-create-app
description: Create an Encore Cloud SDK app, or add Encore to an existing TypeScript, Go, Python or Rust backend without rewriting it - `encore app new`, `encore app init`, service templates, the first gateway and the agent rules file. Use for a new app, a starter template, or making an existing project run under `encore run`.
---

# Create an app, or add Encore to a project

An app is a directory with `encore.app.json`. Everything else stays ordinary code in the project's own framework.

## A new app

```bash
encore app new my-app --template hello-world-typescript --llm-rules claudecode   # creates ./my-app (the directory must not exist or be empty)
cd my-app
encore service new --ui plain --lang typescript   # lists service templates: go, typescript, python, rust
encore service new billing --template typescript-hello-world --ui plain
```

- `--template` starts the app from an app template, with a service and a gateway: `hello-world-go`, `hello-world-typescript`, `hello-world-python` or `hello-world-rust`. Without it, a terminal asks which template to start from, and anything else gets an empty app.
- `--llm-rules` writes the rules file for your agent: `claudecode` (`.claude/CLAUDE.md`), `cursor`, `vscode`, `zed` or `agentsmd` (`AGENTS.md`). Read the file it writes before writing code.
- For each further service, start from the service template `<lang>-hello-world` unless one already does what the person asked for. `--describe "stripe checkout"` matches service templates to a description.
- `encore app new` inside an existing git repository adds the app as a subdirectory.
- To link the app to an app that already exists on the Encore Platform, pass `--attach <app-id-or-slug>` to `encore app new` or `encore app init`.

Service templates add a service with no gateway. Until a service is exposed on one (below), call it directly on the local app port: `http://localhost:4000/<service>/<route>`.

## An existing project

The goal is only to get the project starting under `encore run`, with as few changes as possible. Keep its framework, routes, dependencies, scripts and infrastructure as they are. Moving its database or queues to Encore comes later, and only if the person wants it (`encore-migrate`).

1. `git status`. If there are uncommitted changes, ask the person what to do with them. Then branch: `git switch -c encore`.
2. At the repository root, or at the backend's own directory in a larger monorepo (such as `apps/backend/`): `encore app init --llm-rules <tool>`. It writes `encore.app.json`, adds `/.encore/*` (keeping `.encore/migration/`, the `encore migrate` record), `/dist`, `secrets.user.toml`, `secrets.test.user.toml` and `*.user.config.*` to `.gitignore`, runs `git init` if needed, and leaves the code alone.
3. Find each backend that runs on its own: how it starts, and which port it listens on. Each becomes a service. Tell the person in a few lines what you found.
4. Add `encore.service.json` to each service's directory, and serve the app through the SDK's `run`, which listens on `ENCORE_LISTEN_ADDR` (`encore-service`). Name it with a DNS label (`encore-service`), and keep the project's package manager and workspace files (`encore-architecture`). To see a working manifest for the language, create a template service in a scratch app and read it.
5. Add the gateway and expose the routes that were public before (below).
6. `encore run` (in the background), and iterate until it starts. Read each error, adjust the manifest or the startup, and try again. Encore reads `.env` and `.env.local` at the app root and beside each `encore.service.json`, so variables in those files reach the services. If the project needs something else to start, such as a database from its Compose file, provide it the way the project already does.

## The gateway

Nothing is reachable from outside until a gateway exists and a service exposes routes on it. `gateway/encore.gateway.json`:

```json
{ "name": "api" }
```

The `api` section of the service's `encore.service.json` (strict JSON, no comments):

```json
"api": {
  "specs": [{ "type": "http", "prefix": "/", "name": "app" }],
  "expose": [{ "gateway": "api", "path": "/{*rest}" }]
}
```

A gateway file sits in its own directory or in a service's own directory, never inside or above another service's directory (ENC0020). With a single service at the app root, put the gateway file at the root too. `encore-api` covers expose rules, and `encore-gateway` covers CORS and auth.

## Done when

- `encore debug meta --format json` lists the services and the gateway.
- `encore check 'curl /<a route> -i'` returns the expected status and body through the gateway.
- `encore test` passes, if the project has tests.

Commit the new and changed files. Check `git status` first: never commit `secrets.user.toml`, `.env.local`, or a `.env` file that holds credentials. A committed `.env` also reaches deployed environments, so it holds only defaults that are safe to share.

## Rules files for an existing app

`encore llm-rules init --llm-rules <tool>` writes the rules file into an app that doesn't have one. It detects the languages from service manifests and dependency files, and accepts `--lang` to choose them. It keeps existing files unless you pass `--force`.
