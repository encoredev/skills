---
name: encore-config
description: Encore Cloud SDK configuration - typed config in code with values in `<name>.config.toml`, overlays per environment type or environment, constraints, scopes, live reload, secrets in config, the `encore config` CLI, and app metadata (environment name, type, cloud), in TypeScript, Go, Python or Rust. Use for settings, feature flags, per-environment limits, or checking the environment.
---

# Configuration and app metadata

A config is a typed value declared in code at module or package scope, with a literal name. Its values live in TOML or JSON files. Encore validates every file against the type before the service starts, and under `encore run` pushes edits to running services without a restart.

Read `references/<lang>.md` for the app's language (`typescript`, `go`, `python`, `rust`). It covers the declaration, supported types and constraints, live-change listeners and the metadata API.

Use config for settings, and secrets for credentials (`encore-secret`). A config can contain secret fields, which read a declared secret. Secret values never go in config files.

## Files and overlays

Values for a config named `checkout` merge in this order (JSON Merge Patch, later wins):

1. `checkout.config.toml`: the base, for every environment.
2. `checkout.<type>.config.toml`: one environment type: `local`, `test`, `development`, `preview` or `production`.
3. `checkout.@<env>.config.toml`: one named environment, such as `checkout.@prod-eu.config.toml`.
4. `checkout.user.config.toml`: the developer's own overrides. Gitignored, used only by their `encore run`, and never by tests.

Any layer can be `.json` instead of `.toml`. A service-scoped config's files sit beside the service's `encore.service.json`. Shared and global configs' files sit beside `encore.app.json`.

## Scopes

| Scope | Value | Files beside |
| --- | --- | --- |
| `service` (default) | The declaring service's own | `encore.service.json` |
| `shared` | One for the app. Encore records which services read it. | `encore.app.json` |
| `global` | One for the app, readable by every service | `encore.app.json` |

## Reading values

Read the config at the start of each operation. Reading returns a snapshot that stays consistent for that request, and the next read sees updates. Don't cache it at module load. Every SDK can register a listener that runs on change.

Types: strings, numbers, booleans, literal unions, optional and nullable fields, lists, maps, nested objects, tagged unions, durations (`"30s"`, `"1h30m"`) and secret fields. Constraints (integer, min/max, length, pattern, item counts) are checked against every file.

## CLI

Name a service config `<service>.<name>`, and a shared or global config `<name>`:

```bash
encore config list                                         # every config and whether it's valid
encore config show orders.checkout                         # merged value and which file each part came from
encore config show orders.checkout --env-type production
encore config validate                                     # every file, for every environment type
encore config schema orders.checkout                       # the JSON Schema Encore derived from the type
encore config set orders.checkout max_items 20             # writes the user override by default
encore config set orders.checkout max_items 500 --env-type production
encore config unset orders.checkout max_items
encore config link                                         # schema hints for editor completion
```

Keys are spelled as the config file spells the field: `max_items` for a Python field, `maxItems` for a TypeScript field `maxItems`. `set` and `unset` take `--base`, `--env-type <type>` or `--env <name>` to write another layer, and keep the rest of the file's formatting.

## Environment variables (`.env`)

`.env` and `.env.local` files at the app root (for every service) or beside a service's `encore.service.json` (for that service) set environment variables for `encore run` **and for deployments**. They're a good home for a library's plain settings. A syntax error stops the build (ENC0048).

Secret values never go in these files. Reference a declared secret instead, and Encore substitutes its value when the process starts:

```bash
STRIPE_API_KEY=${secret:StripeKey}
```

The service that receives the variable must have access to the secret: its own, or a shared or global one (ENC0063). Typed config is still the better choice for settings the code reads itself.

## Tests

`encore test` uses the `test` overlay over the base, never the user file. The SDK's testing helper sets a value for a single test (`encore-testing`).

## App metadata

The SDK's metadata API returns the app id and slug (empty when the app isn't linked), the environment's name (`local` locally), type (`production`, `development`, `ephemeral` or `test`; `development` under `encore run`) and cloud (`aws`, `gcp`, `encore`, `local`), the build revision, deploy details, and the URLs of gateways and frontends the service looks up. Branch on the environment **type**, never on its name, and prefer a config overlay over code that branches on the environment.

## Verify

1. `encore config validate` passes.
2. `encore config show <config> --env-type production` shows the value you expect for production.
3. Edit a value under `encore run`, and confirm the next request sees it without a restart.
