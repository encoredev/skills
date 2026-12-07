---
name: encore-code-review
description: Review a change to an Encore Cloud SDK app in TypeScript, Go, Python or Rust - manifests, exposure and auth, resource declarations, SQL, Pub/Sub idempotency, secrets, tracing and shutdown, tests, and leftover Encore v1 patterns. Use before merging, when asked to review or audit Encore code, or after an agent's Encore change.
---

# Review an Encore change

Review the diff against the rules below, then read `references/<lang>.md` for each language the diff touches (`typescript`, `go`, `python`, `rust`) for language-specific checks. Report each finding with its file and line, what goes wrong, and the fix. Rank them by severity.

## Run the tools first

```bash
encore debug meta --format json   # parses? The services, routes and resources you expect?
encore test -s '::<changed service>'   # the changed service and everything that calls it
encore check 'curl /<changed route> -i'
encore policy check               # if the app has policies
encore config validate            # if the diff touches config
```

A parse error or a failing test is the first finding.

## Checklist

**Version**
- No Encore v1 code in a Cloud SDK app: `encore.dev/api`, `api(...)`, `~encore/clients`, `encore.service.ts`, `//encore:api`, `encore.app` without `.json`, `SQLDatabase` from `encore.dev/storage/sqldb`, `CacheCluster`. Each needs its Cloud SDK equivalent (`encore-migrate`).

**Manifests**
- `encore.service.json` is strict JSON, with the right `lang` and a start command that runs the real server. Service, gateway and frontend names are DNS labels (no `_`, no `--`, at most 63 characters) and aren't `all` or `shared`.
- No leftover `features` in `encore.app.json`: it has no effect and warns (ENC0047).
- Gateway files sit outside every other service's directory tree (ENC0020).
- Every route that should be public has an `expose` rule naming a declared gateway. Nothing internal (`/internal/*`, cron paths, admin routes) is exposed by a broad `/{*rest}` rule.
- `clients` lists the services the code calls through generated clients.

**Security**
- Exposure is not authorization. A handler that changes or reveals user data checks the Request Context user, or is behind gateway auth middleware that fails closed.
- Authorization happens in the service that owns the data, not only at the gateway.
- SQL is parameterized everywhere. No string building from input.
- No secret values in code, logs, config files, `secrets.test.toml` or commits. A committed `.env` reaches deployed environments: credentials in it are written as `${secret:Name}`. `secrets.user.toml`, `.env.local` and `*.user.config.*` stay gitignored.
- Webhooks verify signatures on the raw body.
- Credentialed CORS origins are explicit. No bare `*`.
- Request Context fields marked for tracing hold no secrets.
- Public buckets hold only public data.

**Resources**
- Declared at module or package scope with literal names and options, never inside a function, conditional or loop.
- Resources passed to helpers go as handles or references with the narrowest access needed.
- A new database or migration directory comes with migrations named `<n>_<name>.up.sql`. Migrations that have already run are never edited.
- Each Redis database is declared once, and other services reference it by name. Same for topics, buckets and shared secrets.
- Cache entries have TTLs. Redis isn't used where Pub/Sub's retries are needed.

**Async work**
- Subscription and cron handlers are idempotent (a dedupe key, an upsert, or the cron execution id).
- Payloads are validated with the SDK's decode hook or an explicit decoder, not trusted from type annotations.
- Publishes are awaited and their errors handled. Database writes that must pair with an event use an outbox.
- Ordered topics have a meaningful ordering key.

**Runtime**
- The server listens on `ENCORE_LISTEN_ADDR` and is wrapped with the SDK's tracing instrumentation.
- Calls to other services go through the SDK (generated clients or the service client), not plain `fetch` or `http.Get` to a hardcoded host.
- Shutdown drains the server, and background work holds shutdown while it runs.
- Errors map to proper status codes: not-found to 404, unique violations to 409, validation to 400. 500 is for real failures.

**Observability**
- Structured logs with constant messages and fields. No logging of secrets or whole request bodies. Errors logged once. No `error` level for expected outcomes.
- Metric labels have low cardinality.

**Tests**
- New routes, handlers and queries have tests that run under `encore test`, using the isolated resources rather than mocks of Encore.
- Pub/Sub handlers are tested for duplicate delivery.

## Output

Lead with a verdict line: ready to merge, or the number of blocking findings. Then list the findings, each with its file and line. Say what you couldn't verify, such as a route you didn't exercise.
