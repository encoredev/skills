---
name: encore-deploy
description: Deploy an Encore Cloud SDK app through the Encore Platform, to Encore Cloud or the person's own AWS or GCP - log in, link the app, push to deploy from the Encore remote or GitHub, follow and fix deploys, set secrets, env vars and config per environment, preview environments. Use for any Platform deploy, redeploy, failed deploy, or question about environments.
---

# Deploy

The Encore Platform builds the app, runs its tests, provisions what the code declares, and rolls it out. It deploys to an Encore Cloud environment (hosted by Encore, free to start), or into the person's own AWS or GCP account. Nobody writes Terraform, Dockerfiles or a CI pipeline for it.

To run the app without the Encore Platform (Docker images on Kubernetes, Compose, ECS), use `encore-self-host`.

Signing up, logging in, choosing an organization, connecting GitHub and connecting a cloud account are the person's steps. Give them the URL and what to do there, then wait. Never ask them to paste a credential or secret value into the chat.

## 1. Log in

```bash
encore auth whoami     # skip the login if this shows a user
encore auth login      # run in the background
```

`encore auth login` prints a pairing code and a URL, and opens a browser when it can. Give the person both, and ask them to check that the code matches and sign up or log in. They're done when the command prints `Logged in as …`.

CI and machines without a browser use an auth key, created in the Platform Dashboard: `echo "$KEY" | encore auth login --auth-key`. Other commands also read `$ENCORE_AUTH_KEY` directly.

## 2. Link the app

The link decides how the app deploys:

- **Push to Encore** (default): `encore platform link --name <app-name>`. Adds an `encore` git remote, and a push to it deploys.
- **From GitHub:** `encore platform link --name <app-name> --github` uses the repository `origin` points at, or creates one. Confirm the repository with the person first: linking a repository that already has code can deploy its default branch straight away. The first time, the command stops with a URL where the person installs Encore's GitHub app. When they're done, run the command again, and run any `Next:` command it prints.
- **An app that already exists on the Encore Platform** (created in the dashboard, or a fresh clone): `encore platform link --attach <app-id-or-slug>`.

`encore cloud` is an alias of `encore platform`.

Linking records the app's `id` in `encore.app.json`. The name is permanent, and Encore appends four characters to make the slug. Commit `encore.app.json`.

## 3. Deploy and follow it

```bash
git push encore <branch>                                 # or: git push origin <branch> with GitHub
encore deploy wait <deploy URL or ID> --logs             # follow until it finishes; non-zero on failure
encore deploy new --env <env> --branch <branch> --wait   # deploy a pushed branch on demand
encore deploy new --env <env> --redeploy --wait          # same commit again, e.g. after setting a secret
encore deploy list                                       # recent deploys
encore env list                                          # environment names
```

- A push to `encore` that starts a deploy prints `remote: <branch>: triggered deploy https://app.encore.dev/...`. No such line means nothing deployed: see `references/troubleshooting.md`.
- Use an environment's name exactly as `encore env list` or the person gives it. Never guess one: an app's primary environment is usually production.
- Failing tests block the deploy. Run `encore test` before pushing.
- After the deploy, call a route on the environment's URL (from its page in the Platform Dashboard) and compare it with the local result.
- `encore logs --env <env>` streams the environment's logs.

## Secrets, env vars and config per environment

Every secret the app declares needs a value in the environment before a deploy there succeeds. The person sets each one, and the command reads the value from stdin:

```bash
encore secret set --type development,preview MySecret   # all environments of these types
encore secret set --type production MySecret
encore secret set --env staging orders.StripeKey         # one environment; a service-scoped secret
encore secret list                                       # which secrets have values where
```

The environment types are `local`, `development`, `preview` and `production`. More in `encore-secret`.

The Platform Dashboard's **Config** section holds the runtime inputs of each environment: **Secrets**, **Env Vars** (app-wide `NAME` or `<service>/NAME`, over the committed `.env` files) and **Values** (overrides of typed config, `encore-config`).

- Every change becomes a numbered config commit. A deploy uses the latest commit when it starts, so a change reaches an environment only on its next deploy: `encore deploy new --env <env> --redeploy --wait`.
- **Staging:** config overrides are always staged, and secrets and env vars are staged when the app turns it on (**Settings → Config**). Then `encore secret set` only adds a draft, and nothing changes until the person commits it under **Config → Pending changes**. The CLI can't commit drafts; the Encore Platform MCP server can (`encore-mcp`).
- Deploying an older build doesn't restore older config. To undo a change, commit the previous value again and redeploy.

## Environments and infrastructure

- New apps get a `staging` development environment on Encore Cloud's free hosting.
- The person creates more environments in the Platform Dashboard (**Environments → Create environment**): its type, cloud and region, which branch deploys to it, whether infrastructure changes need approval, and how services are grouped into processes.
- Capacity, instance sizes, networking and backups are configured per environment in the dashboard, not in code.
- With GitHub connected, each pull request can get a **preview environment**, with databases optionally branched from a seed environment (Neon).
- When a deploy waits for infrastructure approval, give the person the link. They approve in the dashboard.
- A deployed database is private. Reach it through the CLI: `encore postgres shell --database <db> --env <env>` (read-only unless `--write`, `--admin` or `--superuser`), `encore postgres conn-uri --database <db> --env <env>`, or `encore postgres proxy --env <env>` for GUI clients.
- Traces, logs and metrics go to the Platform Dashboard, and can also be exported to Datadog, Grafana and other OpenTelemetry tools per environment (`encore-observability`).

## Branches

| Need | Read |
| --- | --- |
| Connect AWS or GCP and deploy there | `references/own-cloud.md` |
| A deploy failed or didn't start | `references/troubleshooting.md` |

For deployed traces, metrics, build logs and config drafts through an agent, use the Encore Platform MCP server (`encore-mcp`).
