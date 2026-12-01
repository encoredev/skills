# Services in TypeScript

## Install

```shell
npm install @encore.dev/sdk@beta
```

During the beta, the `latest` npm tag of `@encore.dev/sdk` is an empty placeholder, so install the `beta` tag (or pin the version the app already uses). Keep the project's package manager, lockfile and scripts. The SDK runs on Node.js 18+ or Bun.

## Manifest fields TypeScript adds

| Field | What it does |
|---|---|
| `entry` | File that starts the server, relative to the service directory. `encore run` runs `node <entry>` (or `bun <entry>`); `encore build` bundles it. |
| `runtime` | `"node"` (default) or `"bun"`. Runs `entry` locally and in the release image. |
| `dev.script` | Runs a `package.json` script with the detected package manager instead of `entry`. |
| `dev.cmd` | Runs a command as given, not through a shell: `["bun", "run", "start"]`. |
| `build.script` / `build.cmd` | Replaces bundling. Set top-level `start` (`["node", "dist/server.js"]`) since Encore can't start your output. |
| `build.bundle` | `{ "external": [...], "inline": [...] }` to keep packages out of or force them into the bundle. |
| `build.hoist`, `build.install` | Extra top-level packages; `false` or a custom install command. |
| `type: "encore-api"` | The service uses `@encore.dev/framework` and needs no `entry` (see `encore-api`). |

Without `entry` or `dev`, `encore run` starts a stand-in that answers `200 OK` to everything. Set one of them.

With `runtime: "node"`, a `.ts` entry runs on Node's built-in type stripping, so it needs a Node version that strips types by default (22.18+) and erasable TypeScript only (no `enum`, `namespace`, or constructor parameter properties). Otherwise compile first with `dev.before` and run the output, or use Bun.

## Bind the server and instrument it

Read `ENCORE_LISTEN_ADDR` (`host:port`), wrap the handler with `instrumentHTTP`, and drain on shutdown.

Express, Koa, NestJS or `node:http` (wrap the Node listener):

```ts
import { createServer } from "node:http";
import express from "express";
import { instrumentHTTP } from "@encore.dev/sdk/tracing/node";
import { onShutdown } from "@encore.dev/sdk/shutdown";

const app = express();
app.use(express.json());
app.get("/orders/:id", (req, res) => res.json({ id: req.params.id }));

const addr = process.env.ENCORE_LISTEN_ADDR ?? "127.0.0.1:3000";
const sep = addr.lastIndexOf(":");
const server = createServer(instrumentHTTP(app)).listen(
  Number(addr.slice(sep + 1)),
  addr.slice(0, sep),
);

onShutdown(() => new Promise<void>((resolve) => server.close(() => resolve())));
```

Fastify (it creates its own server, so wrap it in `serverFactory`):

```ts
import { createServer } from "node:http";
import Fastify from "fastify";
import { instrumentHTTP } from "@encore.dev/sdk/tracing/node";
import { onShutdown } from "@encore.dev/sdk/shutdown";

const app = Fastify({
  serverFactory: (handler) => createServer(instrumentHTTP(handler)),
});
// ...routes...
const addr = process.env.ENCORE_LISTEN_ADDR ?? "127.0.0.1:3000";
const sep = addr.lastIndexOf(":");
await app.listen({ host: addr.slice(0, sep), port: Number(addr.slice(sep + 1)) });
onShutdown(() => app.close());
```

Hono on Bun, or any fetch handler (`(req: Request) => Response`), uses `instrumentHTTP` from `@encore.dev/sdk/tracing`:

```ts
import { Hono } from "hono";
import { instrumentHTTP } from "@encore.dev/sdk/tracing";
import { onShutdown } from "@encore.dev/sdk/shutdown";

const app = new Hono();
app.get("/orders/:id", (c) => c.json({ id: c.req.param("id") }));

const addr = process.env.ENCORE_LISTEN_ADDR ?? "127.0.0.1:3000";
const sep = addr.lastIndexOf(":");
const server = Bun.serve({
  hostname: addr.slice(0, sep),
  port: Number(addr.slice(sep + 1)),
  fetch: instrumentHTTP(app.fetch),
});
onShutdown(() => server.stop());
```

For NestJS, call `app.close()` in `onShutdown` instead of `enableShutdownHooks()`.

## Graceful shutdown

From `@encore.dev/sdk/shutdown`:

- `onShutdown(cb)`: Encore waits for `cb` (it gets `{ signal, deadline }`) before closing databases and other resources. Returns a `Disposable`.
- `waitUntil(promise)`: holds shutdown until a detached promise settles; logs a rejection.
- `hold()`: returns a `ShutdownHold`; `using _ = hold();` releases it when the scope exits.
- `signal`: an `AbortSignal` that aborts when shutdown starts. Stop background loops on it.

Close your own pools (for example a `pg` pool built from `db.connectionString`) in `onShutdown`.

## Call other services

Use `@encore.dev/sdk/services`, not the global `fetch`, so trace context and Request Context travel with the call:

```ts
import { client } from "@encore.dev/sdk/services";

const billing = client("billing");

export async function listInvoices(): Promise<unknown[]> {
  const res = await billing.fetch("/invoices?limit=10");
  if (!res.ok) throw new Error(`billing answered ${res.status}`);
  return (await res.json()) as unknown[];
}
```

`baseUrl("billing")` returns the URL without a trailing slash; pair it with `fetch` from the same module when a library wants a fetch function, or wrap the library's own fetch with `wrapFetch(theirFetch)`. `url("api")` from `@encore.dev/sdk/gateways` (or `@encore.dev/sdk/frontends`) builds public links such as webhook callbacks.

Encore reads these lookups statically (ENC0038): pass a string literal, call `client`/`baseUrl`/`url` directly rather than through a variable, and call them from a file inside a service directory.

## Generated typed clients

List callees in `"clients": ["catalog"]`. Encore writes clients from the callee's OpenAPI, GraphQL or gRPC specs into the caller's `encore_gen/clients/`, one module per spec entry:

```ts
import { catalog } from "./encore_gen/clients/index.js";
import { CallError, unlessNotFound } from "@encore.dev/sdk/services";

const product = await unlessNotFound(catalog.openapi.getProduct("xyz")); // undefined on not_found

try {
  await catalog.openapi.deleteProduct("xyz");
} catch (err) {
  if (err instanceof CallError && err.code === "not_found") {
    // handle it
  } else {
    throw err;
  }
}
```

- Every generated call takes `CallOptions` last: `timeout` (ms), `headers`, `signal`.
- Each module exports a `Client` class taking `ClientOptions` (`baseUrl`, `timeout`, `headers`, `fetch`) for defaults or a mock server.
- `CallError` has `code`, `status`, `graphqlErrors` and `grpcDetails`.
- gRPC clients need `@bufbuild/protobuf`, `@connectrpc/connect` and `@connectrpc/connect-node` in the caller's dependencies. Messages are generated under `encore_gen/protos/`.
- Import `encore_gen` modules with the `.js` extension, as above.

## Gotchas

- Resources declared in a file belong to the service whose directory holds the file. Shared code outside every service may declare resources but not use them; pass a handle (`db.read()`, `bucket.ref<Uploader>()`) from the calling service.
- Load the SDK with `import`, never `require()` (ENC0046). Encore follows ES module imports only; a CommonJS file needs `"type": "module"` or an `.mjs` extension.
- Import every module that declares resources (subscriptions in particular) from the entry, or they never start.
- Under `encore test`, calls to other services answer `501`. Mock them, or use a system test (see `encore-testing`).
