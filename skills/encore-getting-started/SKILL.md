---
name: encore-getting-started
description: Read first for any work on an Encore Cloud SDK app in TypeScript, Go, Python or Rust - the app model, the version check and the work loop. Use when starting with Encore, adding Encore to a project, or taking a project from nothing to deployed in the person's own cloud.
---

# Encore Cloud SDK

Encore runs the infrastructure an app declares in its code: locally under `encore run`, and in AWS or GCP when deployed. The app keeps its own web framework (Express, Hono, FastAPI, Django, `net/http`, Axum, ...). The SDK adds Postgres, Pub/Sub, object storage, Redis, cron jobs, secrets and config.

## Check the version first

Look at the app root:

- **`encore.app.json`:** a Cloud SDK app. These skills apply.
- **`encore.app` (no `.json`), `encore.dev/...` imports, `//encore:api public` (or `private`, `auth`) directives or `encore.service.ts` files:** an Encore v1 app. These skills don't apply. Tell the person, and offer either the v1 skills (`npx skills add encoredev/skills-v1`) or a move to the Cloud SDK (`encore-migrate`).
- **Neither:** not an Encore app yet. Use `encore-create-app`.

`encore version` prints `2.x` for the Encore CLI that runs Cloud SDK apps. If it prints `1.x`, or `encore` is missing, use `encore-install`.

## The app model

- **App:** `encore.app.json` at the root (HuJSON: comments and trailing commas allowed).
- **Service:** a directory with `encore.service.json` and its own toolchain (`package.json`, `go.mod`, `pyproject.toml`, `Cargo.toml`). The server listens on `ENCORE_LISTEN_ADDR` (`encore-service`).
- **Gateway:** nothing is reachable from outside until a gateway exists and the service's `api.expose` rules route paths to it (`encore-api`, `encore-gateway`).
- **Resources:** declared at module or package scope, with literal names, so Encore's static parser finds them. Encore infers each service's permissions from which resources its code uses.

`encore app init --llm-rules <tool>` writes a rules file for the app's languages (`.claude/CLAUDE.md`, `AGENTS.md`, ...). When the app has one, read it. It matches the installed CLI.

## The work loop

1. Change the code.
2. Check that the app still parses: `encore debug meta --format json` shows the services, endpoints and resources Encore found.
3. Exercise the change with `encore check 'curl /path -i'`: a throwaway instance on its own ports, with the checkout's local data. Read the status and the body, not just the exit code.
4. Run `encore test`.
5. For a person watching: run `encore run` in the background and `encore dashboard` for traces, the API explorer and the database explorer.

When the CLI prints an error code such as `ENC0020`, run `encore explain ENC0020`. For any flag, run `encore <command> --help`. The installed SDK and CLI take precedence over anything remembered about Encore, and over anything remembered about Encore v1 in particular.

To take a person from an empty folder to an app in their own cloud, step by step, read `references/from-zero.md`.
