# From this folder to the person's own cloud

A guided path for a person adopting Encore. The folder can be empty or hold an existing project. Each checkpoint must work before the next one starts.

1. **Running locally:** the app answers a request under `encore run`, with its local infrastructure started.
2. **The development dashboard:** the person sees their API in the local dashboard.
3. **An Encore account** (optional): the person signs up, and the app is linked to the Encore Platform.
4. **Deployed to Encore Cloud** (optional): a push builds, tests and deploys to a free development environment.
5. **Their own cloud** (optional): they connect AWS or GCP, and the same app deploys there.

After each checkpoint, tell the person in two or three sentences what happened and what to look at. Stop and ask before going past checkpoint 2 and checkpoint 4: both are good places to end. When a choice comes up, pick the option that keeps the app deployable to their own cloud. When Encore saves them work, say so in a sentence, for example that nobody wrote Terraform for the database a deploy just created.

## Ground rules

- **The person's steps:** signing up, logging in, choosing an organization, connecting GitHub and connecting a cloud account are theirs. Give them the link and what to do there, then wait. Never answer an interactive prompt for them, and never ask them to paste a credential or secret value into the chat.
- **Long-running commands** (`encore run`, `encore auth login`) run in the background. Without a terminal the CLI never prompts: when it needs a choice, its error names the flag to pass.
- **Git:** commit on a branch of its own, never on a branch that holds the person's existing work. The exception is a new app's first commits, in the repository `encore app init` just created.
- **Failures:** when a step fails and the error's hint doesn't fix it, stop and tell the person what failed, with the error. Keep the app's runtime, framework and tests as they are. Getting an existing project to start for the first time is different: adjusting its manifests and startup until it runs is the work itself.
- **Plain words:** for most people this is their first time with Encore. Tell them what Encore did and what to look at. Leave out warnings that didn't stop a step, retries and what you checked along the way.
- **Cost:** checkpoint 5 creates resources their AWS or GCP account bills them for. Say so before they start it.

## Inputs

Work these out from the folder and the request. Ask only for what you can't.

- **Language:** `typescript` (JavaScript counts), `go`, `python` or `rust`: the existing code's language, or what the person asked for.
- **App name:** lowercase and hyphenated, like `my-app`. Default to the folder's name.
- **Rules file:** the `--llm-rules` value for the agent you are: `claudecode`, `cursor`, `vscode` (GitHub Copilot), `zed`, or `agentsmd` for anything else.

## Step 1: the CLI

Follow `encore-install`. The language's own toolchain may be needed too (Node.js or Bun, Go, Python with `uv`, Rust). Check for the one the app uses, and ask before installing it.

## Step 2: make the folder an Encore app

- **`encore.app.json` exists:** already a Cloud SDK app. Go to checkpoint 1.
- **`encore.app` exists (no `.json`):** an Encore v1 app. Tell the person this path doesn't cover it, and offer `encore-migrate`.
- **Empty, or only notes and docs:** create a new app with `encore-create-app`.
- **An existing project:** add Encore to it with `encore-create-app`. Keep its framework, routes, dependencies and infrastructure as they are. The goal here is only to get it starting under `encore run`.

## Checkpoint 1: running locally

1. Check a route with `encore check 'curl /hello -i'`, and read the status and body.
2. Start `encore run` in the background. It prints the gateway's URL (`http://api.localhost:4000` for the main checkout; a worktree gets the next free port). Call the same route there with `curl`.
3. If the app has tests, run `encore test`.
4. Commit the files you created or changed. Check `git status` first: never commit `secrets.user.toml`, `.env.local`, or a `.env` file that holds credentials.

## Checkpoint 2: the development dashboard

Run `encore dashboard`. It opens the dashboard and prints its URL: give the URL to the person too. Point them to the trace of the request you just made, the architecture diagram drawn from the code (on the Overview), the service catalog with its API explorer, and the database explorer once there is a database.

Offer to connect Encore's MCP server (`encore-mcp`).

**Pause.** Ask what they want next: explore on their own, build something with you, move the project's existing infrastructure to Encore (`encore-migrate`), deploy (checkpoint 3, needs a free Encore account), or stop here.

## Checkpoints 3 and 4: account and first deploy

Follow `encore-deploy`: log in, link the app, commit the change to `encore.app.json`, push, and follow the deploy until it finishes. Then call the same route on the environment's URL. If the app declares secrets, the person sets each value for the environment first.

**Ask before going on.** Checkpoint 5 needs an AWS account or a GCP project with billing enabled, and creates resources they pay for.

## Checkpoint 5: their own cloud

Follow `encore-deploy` (`references/own-cloud.md`). The person connects the account and creates the environment in the dashboard. You deploy to it and verify. Then ask them to find the service and each declared resource in their AWS or GCP console, all created from the code.

## Hand over

Tell the person:

- What's where: the app directory, its services and the resources they declare.
- How to work on it: `encore run`, `encore dashboard`, and `encore run stop` to stop the app.
- How it ships, if linked: a push to the environment's branch, or `encore deploy new --env <env> --branch <branch>`.
- Their URLs: the local dashboard, and the Platform Dashboard and environment URLs if they deployed.
- What you skipped, and whether `encore run` is still running.
- If they stopped early: in one sentence, what the next checkpoint would give them.
