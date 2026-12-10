# Service-set expressions

`--services` (`-s`) on `encore run`, `encore run new`, `encore run attach`, `encore test`, `encore build dist|oci|docker`, `encore gen clients` and `encore gen openapi` takes a service-set expression. So do the `run.default-services` setting and the MCP tools that act on several services (`services` argument). Leaving out `--services` selects every service; `encore run` uses `run.default-services` (`all()` unless set, `""` starts nothing up front).

Wrap the expression in single quotes: `|`, `&`, `~`, `(`, `)` and `"` mean something to the shell.

## Selectors

| Selector | Selects |
| --- | --- |
| `orders` | The service named `orders`. A trailing `-` is an operator, so `orders-` means its callers. |
| `all()`, `none()` | Every service, no service. Bare `all` is a service named `all`. |
| `lang(ts)` | By language: `ts`/`typescript`, `go`, `py`/`python`, `rs`/`rust`. |
| `has(db)` | By resource: `db`, `clickhouse`, `pubsub`, `cache`/`redis`, `bucket`, `secrets`, `cron` (the target of a cron job). |
| `kind(suite)` | `service`, `suite` (system test suites) or `frontend`. Matters to `encore test`. |
| `glob:"*-worker"` | Names matching a wildcard (`*`, `?`). The pattern must be quoted. |

Functions take exactly one argument (`all()` and `none()` none): write `lang(go) | lang(ts)`, not `lang(go, ts)`.

## Operators

From loosest to tightest binding; same level applies left to right:

| Operator | Selects |
| --- | --- |
| `x \| y`, `x , y` | Union. The comma only at the top level, never inside parentheses. |
| `x & y`, `x ~ y` | Intersection, difference. |
| `~x` | Everything not in `x`. |
| `x::` | `x` and everything it calls, transitively. |
| `::x` | `x` and everything that calls it, transitively. |
| `x+`, `x-` | What `x` calls directly, what calls `x` directly, without `x`. Chainable: `x++`. |
| `x :: y` | Services on a call path from `x` to `y`. |

`::` in front applies to one operand: `::users | billing` is `(::users) | billing`. `::users+` is an error; write `(::users)+` or `::(users+)`.

## Examples

```bash
encore run -s 'web::'                    # web and everything it needs
encore test -s '::billing'               # billing and every service a change to it can break
encore test -s 'lang(go) & has(db)'
encore test -s 'kind(frontend)'
encore build docker -s 'all() ~ lang(python)' --tag 'my-app-{name}:latest'
```

## Aliases

Name common expressions in `[svcset-aliases]` in the settings (`encore settings edit --app` for this checkout, `--user` for every app), and use them like service names:

```toml
[svcset-aliases]
core = "users | billing"
workers = 'glob:"*-worker"'
```

Aliases can use other aliases, but not in a cycle, and can't be named after a built-in.

## Errors

An unknown name fails with a suggestion (``unknown service `billng`; did you mean `billing`?``). `encore run` reports it and carries on; `encore test`, `encore build` and `encore gen clients` refuse the expression. An expression that selects nothing fails `encore test`, and makes `encore run` start nothing up front.
