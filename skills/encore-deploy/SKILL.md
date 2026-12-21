---
name: encore-deploy
description: Deploy an Encore Cloud SDK app through the Encore Platform, to Encore Cloud or the person's own AWS or GCP - log in, link the app, push to deploy from the Encore remote or GitHub, follow and fix deploys, set secrets, env vars and config per environment, preview environments. Use for any Platform deploy, redeploy, failed deploy, or question about environments.
---

# Deploy

The Encore Platform builds the app, runs its tests, provisions what the code declares, and rolls it out. It deploys to an Encore Cloud environment (hosted by Encore, free to start), or into the person's own AWS or GCP account.

To run the app without the Encore Platform (Docker images on Kubernetes, Compose, ECS), use `encore-self-host`.

Signing up, logging in, choosing an organization, connecting GitHub and connecting a cloud account are the person's steps. Give them the URL and what to do there, then wait. Never ask them to paste a credential or secret value into the chat.

For an AWS or GCP request, read `references/own-cloud.md` before linking or pushing. Confirm the provider, account or project, region and environment. Linking a new app can create Encore-hosted staging and connecting a repository can deploy immediately. Check that the person accepts those settings.

## 1. Log in

```bash
encore auth whoami     # skip the login if this shows a user
encore auth login      # run in the background
```

`encore auth login` prints a pairing code and a URL, and opens a browser when it can. Give the person both, and ask them to check that the code matches and sign up or log in. They're done when the command prints `Logged in as …`.

CI and machines without a browser use an auth key, created in the Platform Dashboard: `echo "$KEY" | encore auth login --auth-key`. Other commands also read `$ENCORE_AUTH_KEY` directly.

## 2. Link the app

The link decides how the app deploys:

- **Push to Encore** (default): `encore platform link --name <app-name>`. Adds an `encore` Git remote.
- **From GitHub:** `encore platform link --name <app-name> --github` uses the repository `origin` points at, or creates one. Confirm the repository with the person first: linking a repository that already has code can deploy its default branch straight away. The first time, the command stops with a URL where the person installs Encore's GitHub app. When they're done, run the command again, and run any `Next:` command it prints.
- **An app that already exists on the Encore Platform** (created in the dashboard, or a fresh clone): `encore platform link --attach <app-id-or-slug>`.

A new app goes to the person's personal account. To create it in a team's organization, ask which one and add `--org <org-id-or-slug>`; on a terminal, the command asks when the person can create apps in other organizations.

`encore cloud` is an alias of `encore platform`.

Linking records the app's `id` in `encore.app.json`. The name is permanent, and Encore appends four characters to make the slug. Commit `encore.app.json`.

## 3. Deploy and follow it

By default, `staging` deploys from the app's main branch. If the app has no main branch yet, the first branch you push to the `encore` remote becomes the main branch, even if it's a feature branch. This is how `encore platform link` works when it creates an app with Encore's managed Git repository. The Platform's `app_create` tool sets `main` at creation.

If the person wants to deploy only to another environment, have them select **staging → Settings → Deployment → Manual deployment** in the Platform Dashboard before the first push.

```bash
git push encore <branch>                                 # or: git push origin <branch> with GitHub
encore deploy wait <deploy URL or ID> --logs             # follow until it finishes; non-zero on failure
encore deploy new --env <env> --branch <branch> --wait   # deploy a pushed branch on demand
encore deploy new --env <env> --redeploy --wait          # same commit again, e.g. after setting a secret
encore deploy list                                       # recent deploys
encore env list                                          # environment names and their gateway and frontend URLs
```

- A push to `encore` that starts a deploy prints `remote: <branch>: triggered deploy https://app.encore.dev/...`. No such line means nothing deployed: see `references/troubleshooting.md`.
- Use an environment's name exactly as `encore env list` or the person gives it. Never guess one: an app's primary environment is usually production.
- Failing tests block the deploy. Run `encore test` before pushing.
- After the deploy, call a route on the environment's gateway URL and compare it with the local result. A successful `encore deploy wait` or `encore deploy new --wait` prints the environment's gateway and frontend URLs, and `encore env list` shows them too.
- `encore logs --env <env>` streams the environment's logs.

## Secrets, env vars and config per environment

Every secret the app declares needs a value in the environment before a deploy there succeeds. The person sets each one with `encore secret set` (`encore-secret`).

The Platform Dashboard's **Config** section holds the runtime inputs of each environment: **Secrets**, **Env Vars** (app-wide `NAME` or `<service>/NAME`, over the committed `.env` files) and **Values** (overrides of typed config, `encore-config`).

- Every change becomes a numbered config commit. A deploy uses the latest commit when it starts, so a change reaches an environment only on its next deploy: `encore deploy new --env <env> --redeploy --wait`.
- **Staging:** config overrides are always staged, and secrets and env vars are staged when the app turns it on (**Settings → Config**). Then `encore secret set` only adds a draft, and nothing changes until the person commits it under **Config → Pending changes**. The CLI can't commit drafts; the MCP Platform tool `inputs_drafts_commit` can (`encore-mcp`).
- Deploying an older build doesn't restore older config. To undo a change, commit the previous value again and redeploy.

## Environments and infrastructure

- New apps get a `staging` development environment on Encore Cloud's free hosting.
- The person creates more environments in the Platform Dashboard (**Environments → Create environment**): its type, cloud and region, which branch deploys to it, whether infrastructure changes need approval, and how services are grouped into processes.
- Capacity, instance sizes, networking and backups are configured per environment in the dashboard, not in code.
- With GitHub connected, each pull request can get a **preview environment**, with databases optionally branched from a seed environment (Neon).
- When a deploy waits for infrastructure approval, give the person the link. They approve in the dashboard.
- A deployed database is private: reach it with `encore postgres ... --env <env>` (`encore-database`).
- Telemetry export to Datadog, Grafana or other OpenTelemetry tools is set per environment (`encore-observability`).

## Branches

| Need | Read |
| --- | --- |
| Connect AWS or GCP and deploy there | `references/own-cloud.md` |
| A deploy failed or didn't start | `references/troubleshooting.md` |

For deployed traces, metrics, build logs and config drafts through an agent, use the Encore MCP server's Platform tools after `encore mcp login` (`encore-mcp`).
