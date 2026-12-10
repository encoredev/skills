---
name: encore-testing
description: Test Encore Cloud SDK apps - `encore test` with Vitest, Jest, Bun, node:test, go test, pytest or cargo test, isolated per-test databases, buckets, Redis and Pub/Sub, overriding secrets and config, fixtures, system tests across services, browser tests, and CI reports and coverage. Use when writing or running tests, debugging a failing test, or setting up CI.
---

# Testing

Encore gives every test its own infrastructure: a database cloned from a migrated template, an isolated bucket, a Redis namespace and recorded Pub/Sub. The test runner stays the language's own. Tests run against real Postgres and Redis, so they check queries, migrations and serialization too. Prefer them to mocks of Encore resources.

Read `references/<lang>.md` for the app's language (`typescript`, `go`, `python`, `rust`). It covers the runner setup, the testing helpers and fixtures.

## Run

```bash
encore test                                          # every service, frontend and system test suite
encore test --services orders                        # a subset (service-set expression)
encore test --services 'kind(suite)'                 # system tests only
encore test npx vitest run src/orders.test.ts        # a command of your own, with Encore's test environment
encore test --report-dir ./test-results --coverage   # JUnit XML, manifest.json and merged LCOV for CI
```

Without a command, each target runs its `test` strategy from `encore.service.json`, `encore.frontend.json` or `encore.systest.json`. The default is the language's runner: the `package.json` `test` script, `go test ./...`, `pytest` or `cargo test`. `encore test` sets `ENCORE_TEST`. In TypeScript, runners started directly (an editor's test button) also work once the runner adapter is configured.

With `--report-dir`, Encore makes `go test` and pytest write JUnit and coverage (pytest coverage needs `coverage` in the service's dev dependencies). A `package.json` script's runner writes its own: configure it to write JUnit (and `lcov.info` when `ENCORE_TEST_COVERAGE` is `1`) into `$ENCORE_TEST_REPORT_DIR` (`references/typescript.md`).

## Service tests

A test inside a service runs that service alone:

- **Resources** are created on first use in a test, and released when it ends. Using a resource outside a test (at module load or in a before-all hook) fails. Put setup in a per-test hook, or in a fixture.
- **Calls to other services** answer `501 Not Implemented`. Mock them, or write a system test.
- **Pub/Sub** publishes are recorded, not delivered. The SDK's helpers list what a test published and deliver it to a subscription's handler on demand, applying filters and Request Context.
- **Secrets and config:** shared placeholders go in `secrets.test.toml` and `<name>.test.config.toml`. In `secrets.test.toml`, put a service's secrets under `[<service>]` and app-wide ones under `[shared]`; a key outside a table is refused. The SDK's helpers override a value for one test.
- **Fixtures** run a setup once per test run and give each test its own copy of the resulting database, bucket and Redis state.
- **Concurrent tests** in one file need the SDK's scoping helper, so each gets its own resources.
- The environment type reads `test` in the metadata API.

## System tests

A system test runs against the whole app. It lives in a directory with `encore.systest.json` (every key optional), using the same runner adapter.

- Services start on demand with test secrets and configs. Subscriptions deliver for real.
- Each test still gets isolated data: a test id travels with calls and messages. Background loops outside requests see shared data unless the suite sets `"data": "shared"`.
- The SDK's system helpers wait for in-flight requests and deliveries to settle, give gateway and frontend URLs and the headers for your own HTTP client, and return the test's recorded spans and logs for assertions.
- Browser tests use a headless Chromium that Encore manages, with Playwright or Puppeteer adapters. A failing test saves an HTML replay.
- To debug a failing system test from the terminal, `encore trace list --test` and `encore trace get --test <trace-id>` read the system test session's traces.

## What to test

- Each route's success path, validation errors, auth failures and not-found, through the framework, as callers see them.
- Subscription handlers: deliver the same message twice, and check that the second delivery does nothing.
- Cron handlers: call them with the same execution id twice.
- Migrations: a fresh test database exercises every migration on each run.

## CI and deploys

The Encore Platform runs the tests on every deploy, and failing tests block it. For TypeScript, the build runs tests only if `package.json` has a `test` script. Locally, `encore test` fails when no selected target has a test command; `--pass-with-no-tests` makes that a pass. In other CI, run `encore test` (with `ENCORE_AUTH_KEY` when the app needs cloud access) and keep `--report-dir` output as artifacts. Once a resource is Encore's, the project's bare `npm test` or `pytest` may no longer work outside Encore: switch CI to `encore test`.

## Verify

`encore test` exits 0. For a new test, break the code it covers once and watch the test fail.
