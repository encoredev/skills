# Encore skills: maintainer guide

This repository holds agent skills for the **Encore Cloud SDK**, for apps in TypeScript, Go, Python and Rust. Skills for Encore v1 (`encore.app` without `.json`, `encore.dev/api`, `//encore:api`) live in a separate repository and do not belong here.

## Layout

```text
skills/<name>/SKILL.md                 # what every language shares
skills/<name>/references/<lang>.md     # code for one language: typescript, go, python, rust
skills/<name>/references/<topic>.md    # a branch only some runs need
skills/.claude-plugin/plugin.json      # Claude Code plugin, lists each skill directory
.claude-plugin/marketplace.json        # points to ./skills
```

The directory name equals the skill's `name`, and every name starts with `encore-`. A new skill also goes into `skills/.claude-plugin/plugin.json`, the relevant group in `skills.sh.json` and the tables in `README.md`. Bump `skills/.claude-plugin/plugin.json`'s `version` on every release.

The AWS and Google Cloud assessment also installs on its own through the Claude Directory. Its manifest in `skills/encore-assess-aws-gcp-deployment/.claude-plugin/` reads the same `SKILL.md` as the full collection. Bump that manifest’s version when the assessment changes.

## Frontmatter

```yaml
---
name: encore-pubsub
description: Encore Pub/Sub topics and subscriptions in TypeScript, Go, Python or Rust - publish events, subscribe, ordered topics, filters, retries and dead letters. Use for events, queues, fan-out and async work between services.
---
```

Only `name` and `description` (the Agent Skills spec also allows `license`, `compatibility`, `metadata`, `allowed-tools`). The description is the only text an agent sees before it loads the skill, and the text `npx skills add` shows a person choosing what to install, so it carries both jobs in one or two sentences, under 400 characters:

1. What the skill covers, leading with the Encore concept (`Encore Pub/Sub ...`).
2. `Use for ...` / `Use when ...`: one trigger per distinct case. Collapse synonyms.

## Body

- **SKILL.md holds what every run needs**: the concept, the manifest fields, the CLI commands, the rules and the gotchas that apply in every language. Aim for 60-150 lines.
- **Language code goes in `references/<lang>.md`**. SKILL.md says which file to read: ``Read `references/<lang>.md` for the app's language`` (`typescript`, `go`, `python`, `rust`), and keeps at most one short example inline.
- **Steps end on something checkable**: a command whose output shows the work is done (`encore check`, `encore test`, `encore debug meta`), not "make sure it works".
- **State the target behavior.** Write "Parameterize SQL with the driver's placeholders", not a list of things to avoid; keep a prohibition only for a hard guardrail and pair it with what to do.
- **Point at the environment** rather than copying it: `encore <command> --help`, the installed SDK's declarations, the rules file `encore app init` writes. Copy only what the agent can't find by looking.
- **Cross-link skills by name** (`encore-gateway`), never by path.
- Short sentences, plain words, imperative mood. No marketing.
- Call the product the **Encore Cloud SDK** and its CLI the **Encore CLI**. Never "Encore v2" or "Cloud SDK CLI". The older version is "Encore v1".
- The service that links apps, deploys them and runs their environments is the **Encore Platform**, and its web UI at `app.encore.dev` is the **Platform Dashboard**. **Encore Cloud** means only Encore-hosted environments, next to the person's own AWS or GCP. The dashboard `encore run` serves is the local development dashboard.

## Accuracy

Every API, manifest field, flag and command must exist in the current Cloud SDK. Sources, most authoritative first:

1. The SDK and CLI source in `encoredev/encore` (branch `main`; Encore v1 is on `v1`): `sdk/ts`, `sdk/go`, `sdk/py`, `sdk/rs`, `sdk/frontend`, and the `*_llm_instructions.txt` rules files at the repo root.
2. `encore --help` and `encore <command> --help` from the Encore CLI (2.x).
3. The Cloud SDK docs in `encoredev/www` under `content/docs/` (not `content/docs/v1/`).

When the docs disagree with the source or the CLI, follow the source and note the disagreement in the PR.

## CLI name

Skills write `encore`. They ship with the general release of the Cloud SDK, so they describe only the released CLI and SDKs: no pre-release binary names, npm dist-tags, pre-release version numbers or notes about older SDK releases.
