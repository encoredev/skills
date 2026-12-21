# Services in TypeScript

## Install

```shell
npm install @encore.dev/sdk
```

Keep the project's package manager, lockfile and scripts. The SDK runs on Node.js 18+ or Bun.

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

Without `entry` or `dev`, `encore run` starts a stand-in that answers `200 OK` to everything. Set one of them.

With `runtime: "node"`, a `.ts` entry runs on Node's built-in type stripping, so it needs a Node version that strips types by default (22.18+) and erasable TypeScript only (no `enum`, `namespace`, or constructor parameter properties). Relative imports name the `.ts` file (`./auth.ts`). Otherwise compile first with `dev.before` and run the output, or use Bun.

## Serve the app

End the entry with `await run(app)` from `@encore.dev/sdk`, after importing every module that declares a Pub/Sub subscription. It listens on `listenAddr()` (`ENCORE_LISTEN_ADDR`) over HTTP/1.1 and h2c, traces each request and extracts Request Context, registers Encore's OpenTelemetry globals, starts subscriptions, handles `SIGTERM`/`SIGINT`, and drains in-flight requests before Encore closes resources.

```ts
import express from "express";
import { run } from "@encore.dev/sdk";

const app = express();
app.use(express.json());
app.get("/orders/:id", (req, res) => res.json({ id: req.params.id }));

await run(app);
```

- `run` takes a Node listener (Express, a `node:http` handler, Koa's `app.callback()`, Connect's `connectNodeAdapter(...)`), an object with a `fetch` method (Hono, Elysia: `run(app)`), or `{ fetch: handler }` for a bare fetch function. A bare function is always served as a Node listener.
- Options: `{ tracing: false }` (no request spans, no OTel globals), `{ signals: false }` (stop it with `begin()` from `@encore.dev/sdk/shutdown`), `{ subscriptions: false }`.
- `await run()` without an app serves no HTTP, for a Pub/Sub-only worker's entry (`encore-worker`). A service's main entry must serve HTTP; a service without one sets `"api": false` and needs a worker.

## Your own server

When the framework must own its server (Fastify, NestJS, `Bun.serve`): call `await start()` from `@encore.dev/sdk` (registers the OTel globals, starts subscriptions), bind `listenAddr()`, wrap the handler with `instrumentHTTP`, and drain in `onShutdown`. Without `instrumentHTTP`, incoming requests start new traces and Request Context fields read `undefined`.

```ts
import { createServer } from "node:http";
import Fastify from "fastify";
import { listenAddr, start } from "@encore.dev/sdk";
import { instrumentHTTP } from "@encore.dev/sdk/tracing/node";
import { onShutdown } from "@encore.dev/sdk/shutdown";

const app = Fastify({
  serverFactory: (handler) => createServer(instrumentHTTP(handler)),
});
// ...routes...
await start();
const addr = listenAddr();
const sep = addr.lastIndexOf(":");
await app.listen({ host: addr.slice(0, sep).replace(/^\[|\]$/g, ""), port: Number(addr.slice(sep + 1)) });
onShutdown(() => app.close());
```

- Node listeners use `instrumentHTTP` from `@encore.dev/sdk/tracing/node`; fetch handlers use the one from `@encore.dev/sdk/tracing`. For `Bun.serve`, wrap the whole options object with `instrument` from `@encore.dev/sdk/tracing/bun`, which traces `fetch` and every callable route: `const server = Bun.serve(instrument({ hostname, port, routes, fetch }))`, then `onShutdown(() => server.stop())`.
- NestJS: call `app.close()` in `onShutdown` instead of `enableShutdownHooks()`.

## Graceful shutdown

From `@encore.dev/sdk/shutdown`:

- `onShutdown(cb)`: Encore waits for `cb` (it gets `{ signal, deadline }`) before closing databases and other resources. Returns a `Disposable`.
- `waitUntil(promise)`: holds shutdown until a detached promise settles; logs a rejection.
- `hold()`: returns a `ShutdownHold`; `using _ = hold();` releases it when the scope exits.
- `signal`: an `AbortSignal` that aborts when shutdown starts. Stop background loops on it.
- `watchSignals()`: installs the `SIGTERM`/`SIGINT` handlers. `run`, `onShutdown`, `hold` and `waitUntil` install them; call it only when the process uses none of them.

Close your own pools (for example a `pg` pool built from `db.connectionString`) in `onShutdown`.

## Call other services

Use `@encore.dev/sdk/clients`, not the global `fetch`, so trace context and Request Context travel with the call:

```ts
import { serviceClient } from "@encore.dev/sdk/clients";

const billing = serviceClient("billing");

export async function listInvoices(): Promise<unknown[]> {
  const res = await billing.fetch("/invoices?limit=10");
  if (!res.ok) throw new Error(`billing answered ${res.status}`);
  return (await res.json()) as unknown[];
}
```

For a proxy or custom client, append the path to `billing.baseUrl` (equivalently, `service("billing").url` from `@encore.dev/sdk/env`). The base can include a service path and has no trailing slash. Use `new URL(billing.baseUrl + "/invoices")`. Resolving `new URL("/invoices", billing.baseUrl)` drops the service path and can route the request to another service.

When a library wants a fetch function, pass `fetch` from `@encore.dev/sdk/clients` or wrap the library's own fetch with `wrapFetch(theirFetch)`. `gateway("api").url` and `frontend("web").url` from `@encore.dev/sdk/env` build public links such as webhook callbacks.

Encore reads these lookups statically (ENC0038): pass a string literal, call `serviceClient`/`service`/`gateway`/`frontend` directly rather than through a variable, and call them from a file inside a service directory.

## Generated typed clients

List callees in `"clients": ["catalog"]`. Encore writes clients from the callee's OpenAPI, GraphQL or gRPC specs into the caller's `encore_gen/clients/`, one module per spec entry:

```ts
import { catalog } from "./encore_gen/clients/index.js";
import { CallError, unlessNotFound } from "@encore.dev/sdk/clients";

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
- Import `encore_gen` modules with the `.js` extension, as above. The generated files import each other the same way, which a `.ts` entry run on Node's type stripping can't resolve (`ERR_MODULE_NOT_FOUND` for `encore_gen/clients/index.js`). A service that uses generated clients runs on Bun (`"runtime": "bun"`) or compiles first.

## Gotchas

- Resources declared in a file belong to the service whose directory holds the file. Shared code outside every service may declare resources but not use them; pass a handle (`db.read()`, `bucket.ref<Uploader>()`) from the calling service.
- Load the SDK with `import`, never `require()` (ENC0046). Encore follows ES module imports only; a CommonJS file needs `"type": "module"` or an `.mjs` extension.
- Import every module that declares resources (subscriptions in particular) from the entry, or they never start.
