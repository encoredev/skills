---
name: encore-deploy
description: Deploy an Encore Cloud SDK app - log in, link the app to Encore Cloud, push to deploy from the Encore remote or GitHub, follow and fix deploys, set secrets per environment, connect AWS or GCP, preview environments, or self-host with Docker images. Use for any deploy, redeploy, failed deploy, or question about environments.
---

# Deploy

Encore Cloud builds the app, runs its tests, provisions what the code declares, and rolls it out. It deploys to a free Encore Cloud environment, or into the person's own AWS or GCP account. Nobody writes Terraform, Dockerfiles or a CI pipeline for it.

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

- **Push to Encore** (default): `encore cloud link --name <app-name>`. Adds an `encore` git remote, and a push to it deploys.
- **From GitHub:** `encore cloud link --name <app-name> --github` uses the repository `origin` points at, or creates one. Confirm the repository with the person first: linking a repository that already has code can deploy its default branch straight away. The first time, the command stops with a URL where the person installs Encore's GitHub app. When they're done, run the command again, and run any `Next:` command it prints.
- **An app that already exists on Encore Cloud** (created in the dashboard, or a fresh clone): `encore cloud link --attach <app-id-or-slug>`.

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

## Secrets per environment

Every secret the app declares needs a value in the environment before a deploy there succeeds. The person sets each one, and the command reads the value from stdin:

```bash
encore secret set --type development,preview MySecret   # all environments of these types
encore secret set --type production MySecret
encore secret set --env staging orders.StripeKey         # one environment; a service-scoped secret
encore secret list                                       # which secrets have values where
```

The environment types are `local`, `development`, `preview` and `production`. More in `encore-secret`.

## Environments and infrastructure

- New apps get a `staging` development environment on Encore Cloud's free hosting.
- The person creates more environments in the Platform Dashboard (**Environments → Create environment**): its type, cloud and region, which branch deploys to it, whether infrastructure changes need approval, and how services are grouped into processes.
- Capacity, instance sizes, networking and backups are configured per environment in the dashboard, not in code.
- With GitHub connected, each pull request can get a **preview environment**, with databases optionally branched from a seed environment (Neon).
- When a deploy waits for infrastructure approval, give the person the link. They approve in the dashboard.

## Branches

| Need | Read |
| --- | --- |
| Connect AWS or GCP and deploy there | `references/own-cloud.md` |
| A deploy failed or didn't start | `references/troubleshooting.md` |
| Run without Encore Cloud: Docker images and infra config | `references/self-host.md` |

For deployed traces, metrics and build logs through an agent, use the Cloud MCP server (`encore-mcp`).
