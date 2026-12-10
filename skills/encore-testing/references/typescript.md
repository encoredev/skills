# Testing in TypeScript

## Set up the runner

Add Encore's adapter to the runner the project already uses:

| Runner | Setup |
|---|---|
| Vitest | `test.setupFiles: ["@encore.dev/sdk/testing/vitest"]` in `vitest.config.ts` |
| Jest | `setupFilesAfterEnv: ["@encore.dev/sdk/testing/jest"]` |
| Bun | `bunfig.toml`: `[test] preload = ["@encore.dev/sdk/testing/bun"]` |
| `node:test` | `import "@encore.dev/sdk/testing/node";` at the top of each test file |

```ts
// vitest.config.ts
import { defineConfig } from "vitest/config";

export default defineConfig({
  test: { setupFiles: ["@encore.dev/sdk/testing/vitest"] },
});
```

```json
// package.json
{ "scripts": { "test": "vitest run" } }
```

`encore test` runs each service's `test` script (or the manifest's `test.script`/`test.cmd`). The script runs the runner itself (`vitest run`, `jest`): a script that runs a bare `encore test` would run itself, so Encore fails that service. When the service has no `node_modules`, as in a fresh checkout, `encore test` installs its packages first. Running the runner directly (`npx vitest`, an editor's test button) also works: the adapter finds the app and the daemon. `ENCORE_TEST=0` turns test mode off.

Jest loads the SDK, an ES module, only with Node's VM modules. `encore test` adds `--experimental-vm-modules` to `NODE_OPTIONS` when the test script runs `jest`; set `NODE_OPTIONS=--experimental-vm-modules` yourself to run Jest directly.

### Reports for CI

`encore test --report-dir <dir>` gives each service a directory in `ENCORE_TEST_REPORT_DIR` and sets `ENCORE_TEST_COVERAGE=1` with `--coverage`. The `test` script's runner writes the files, so configure Vitest to write them there:

```ts
// vitest.config.ts
import { defineConfig } from "vitest/config";

const reports = process.env.ENCORE_TEST_REPORT_DIR;

export default defineConfig({
  test: {
    setupFiles: ["@encore.dev/sdk/testing/vitest"],
    ...(reports && {
      reporters: ["default", "junit"],
      outputFile: { junit: `${reports}/junit.xml` },
      coverage: {
        enabled: process.env.ENCORE_TEST_COVERAGE === "1", // needs @vitest/coverage-v8
        reporter: ["lcovonly"], // lcov.info
        reportsDirectory: reports,
      },
    }),
  },
});
```

## Isolation

Each test gets its own database (cloned from a migrated template), bucket, Redis namespace and recorded Pub/Sub topics, created on first use and dropped afterwards. So:

- Seed data in the test, in `beforeEach`, or with a fixture. Resources used at module load or in `beforeAll` throw, because no test would see the writes.
- Keep resource declarations and the app (`app.ts` exporting the Express or Hono app) in their own modules, so tests import them without the entry: its `await run(app)` starts a server and returns only at shutdown.
- `appMeta().environment.type` (from `@encore.dev/sdk/env`) is `"test"`.

Concurrent tests (or a runner without hooks) need their own scope:

```ts
import { scoped } from "@encore.dev/sdk/testing";

test.concurrent("creates a user", scoped(async () => {
  await db.exec`INSERT INTO users (name) VALUES ('ada')`;
}));
```

## Pub/Sub

Published messages are recorded, not delivered. Inspect them, then run a subscription's handler over them:

```ts
import { deliver, published } from "@encore.dev/sdk/testing";
import { expect, test } from "vitest";
import { signup, signups, welcome } from "./users";

test("signup sends a welcome email", async () => {
  await signup("u1", "ada@example.com");

  const msgs = published(signups);
  expect(msgs).toHaveLength(1);
  expect(msgs[0]!.data.userId).toBe("u1");

  expect(await deliver(welcome)).toBe(1); // handled count; applies the filter
});
```

`deliver` stops at the first handler error and leaves that message for the next `deliver` call, with `deliveryAttempt` incremented.

## Secrets and config

`secrets.test.toml` and `<name>.test.config.toml` hold shared test values. Override for one test:

```ts
import { setConfig, setSecret } from "@encore.dev/sdk/testing";
import { Duration } from "@encore.dev/sdk/config";

setSecret(stripeKey, "sk_test_123");
setConfig(checkout, { maxItems: 5, paymentTimeout: Duration.parse("10s") }); // validated
```

Both reset when the test ends. Read secrets and configs inside functions, not at module load, or the override comes too late.

## Fixtures

A fixture's setup runs once per test run (across files and workers); each test that uses it gets its own copy of the resulting state:

```ts
import { fixture, useFixture } from "@encore.dev/sdk/testing";

const seeded = fixture("users.seeded", async () => {
  await db.exec`INSERT INTO users (name) VALUES ('ada'), ('grace')`;
});
const withAdmin = fixture("users.admin", async () => {
  await db.exec`INSERT INTO users (name, role) VALUES ('linus', 'admin')`;
}, { extends: seeded });

describe("admin views", () => {
  useFixture(withAdmin); // every test in this scope starts from it; useFixture(null) resets
  test("lists users", async () => { /* 3 rows */ });
});
```

`await seeded.load()` inside a test loads one on demand, before the first resource access. Fixture names are global: the same name in two files is the same fixture.

## Calls to other services

In a service test, other services aren't running and answer `501`. Mock the call: `vi.mock("./encore_gen/clients/index.js", ...)` for generated clients, or a generated module's `Client` with `baseUrl` pointing at a mock server. Throw `new CallError("not_found", "no such product")` from a mock to test error paths.

## System tests

A directory with `encore.systest.json` (`{}` is enough) and the same runner adapter runs tests against the whole app. Services start on first call, subscriptions deliver, and each test still has isolated data:

```ts
import { serviceClient } from "@encore.dev/sdk/clients";
import { Database } from "@encore.dev/sdk/storage/postgres";
import { system } from "@encore.dev/sdk/testing";
import { expect, test } from "vitest";

const orders = serviceClient("orders");
const billing = Database.named("billing");

test("placing an order charges the card", async () => {
  const res = await orders.fetch("/orders", {
    method: "POST",
    headers: { "content-type": "application/json" },
    body: JSON.stringify({ sku: "tee", qty: 2 }),
  });
  const order = (await res.json()) as { id: string };

  await system.settled(); // waits for requests and deliveries this test caused (default 30 s)

  const row = await billing.queryRow<{ amount: number }>`
    SELECT amount FROM charges WHERE order_id = ${order.id}`;
  expect(row?.amount).toBe(4000);

  const recorded = await system.telemetry();
  expect(recorded.errors()).toEqual([]);
});
```

`system.url(name)` gives a gateway or frontend URL; `system.headers()` gives the headers to send from your own HTTP client so calls join the test. `system.browser()` and the `@encore.dev/sdk/testing/playwright` or `/puppeteer` adapters (`connect`, `url`, `extend`) drive a browser against the test session.

## Gotchas

- Await every resource call in a test; a call that finishes after the test ends hits a dropped resource.
- Don't hand-roll database cleanup between tests; isolation already gives each test an empty, migrated database.
- `encore test <cmd>` runs a custom command (`encore test npx vitest run src/orders.test.ts`) with test infrastructure.
