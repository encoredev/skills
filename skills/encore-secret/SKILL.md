---
name: encore-secret
description: Encore Cloud SDK secrets - declare API keys and credentials in code with a scope and description, set values locally (`secrets.user.toml`), per environment type or per environment with `encore secret set`, and use test placeholders (`secrets.test.toml`), in TypeScript, Go, Python or Rust. Use for API keys, tokens, signing secrets, passwords, or a "secret key(s) not defined" deploy error.
---

# Secrets

A secret is declared in code at module or package scope, with a literal name. Its value lives outside the code: on the developer's machine, in the Encore Platform's secrets manager (encrypted), or replicated into the person's own cloud (AWS Secrets Manager, GCP Secret Manager).

Read `references/<lang>.md` for the app's language (`typescript`, `go`, `python`, `rust`).

## Declare

- **Document it** with the SDK's `description` option (a doc comment also works in Go, TypeScript and Rust): what it is, who issues it, how to rotate it. Encore shows this wherever values are managed.
- **Scope:**

  | Scope | Belongs to | Values |
  | --- | --- | --- |
  | `service` (default) | The declaring service. Two services can have different secrets with the same name. | Named `<service>.<Name>` in the CLI |
  | `shared` | The app. Only services whose code reads it get access. | A bare name |
  | `global` | The app. Every service gets access. | A bare name |

- `tags` for policies.
- The value is read once per process and cached, so a new value takes effect on restart.
- An unset secret reads as `""` under `encore run` and `encore test`, which makes optional integrations easy to skip. In a deployed environment, reading it fails with an error naming it, and the deploy itself fails first if any declared secret has no value.
- A typed config can embed secrets as fields, and a `.env` file can pass one to a library as `NAME=${secret:Name}` (`encore-config`).

## Set values

The person sets values. Never ask them to paste a value into the chat, and never put a real value in code, a commit or a command line you write. `encore secret set` reads the value from stdin, or prompts without echo.

```bash
encore secret set billing.StripeKey                        # this machine only -> secrets.user.toml
encore secret set                                          # prompt for every missing local value
encore secret set --type dev,preview,local SigningKey      # Encore Platform, by environment type
encore secret set --type prod billing.StripeKey
encore secret set --env staging SigningKey                 # one environment; overrides its type's value
encore secret list                                         # where values exist (never prints values)
encore secret list --missing
encore secret unset --type local SigningKey
```

- Environment types are `production` (`prod`), `development` (`dev`), `preview` (`pr`) and `local`. The default `staging` environment is a development environment.
- `--type local` values are synced to every developer's machine on `encore run`. `secrets.user.toml` overrides them on one machine.
- Each type holds one value per secret. To give `local` its own value when a value already covers several types, the person edits that value in the Platform Dashboard (**Config**, **Secrets** tab).
- A new value reaches a cloud environment on its next deploy. When the app stages secret changes, a value set in the Platform Dashboard or with `encore secret set --type`/`--env` goes to the person's pending changes and applies only once they commit it in the Platform Dashboard (**Config > Pending changes**). No CLI command commits it.

## Files

`secrets.user.toml` at the app root holds local values. It is gitignored, and it is never committed:

```toml
[shared]
SigningKey = "local-signing-key"

[billing]
StripeKey = "sk_test_123"
```

`secrets.test.toml` at the app root holds committed **placeholder** values for `encore test`, in the same format. Tests read it before any other source. The SDK's testing helpers override a value inside one test (`encore-testing`).

## Deploys

Every declared secret needs a value in the target environment, or the deploy fails with `secret key(s) not defined: <Name>`. After setting it (and committing it, if secret changes are staged), redeploy the same commit: `encore deploy new --env <env> --redeploy --wait` (`encore-deploy`).

A secret can instead point at an external vault the person connected in the Platform Dashboard. Each container fetches its vault secrets once at start-up, and fails to start, logging the secret's name and the reason, if one can't be fetched. A secret that follows the vault's latest version picks up a new value when containers next start.

## Verify

1. `encore secret list` shows each declared secret and where it has values. `--missing` lists the gaps.
2. `encore check` exercises a route that uses the secret. An empty value locally means it isn't set: run `encore secret set`.
3. `encore test` passes with only `secrets.test.toml` placeholders.
