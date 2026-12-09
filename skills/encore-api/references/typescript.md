# APIs in TypeScript

A TypeScript service serves its API with its own framework (Express, Fastify, Hono, NestJS, `node:http`), usually through `await run(app)` from `@encore.dev/sdk` (see `encore-service`). The `api.specs` entry describes what that server answers; nothing in the TypeScript code declares routes to Encore. The exception is a service with `"type": "encore-api"`, which declares endpoints with `@encore.dev/framework` (last section).

## HTTP passthrough

Serve everything under the spec's `prefix` from your router. Keep the prefix in the routes themselves: the gateway forwards the path unchanged (unless an `src`/`dst` rewrite changes it).

```ts
// "specs": [{ "type": "http", "prefix": "/orders" }]
app.get("/orders/:id", handler);
app.post("/orders", handler);
```

## OpenAPI

Serve every operation in the document at its path and method. Each `operationId` becomes a method name on generated clients (`catalog.openapi.getProduct(...)`), so pick stable camelCase identifiers. The document describes requests; validate them in your handlers as well.

## gRPC

Serve gRPC without TLS (h2c): `await run(connectNodeAdapter({ routes }))` with Connect (`run` serves HTTP/1.1 and h2c on one port), or `@grpc/grpc-js` with `ServerCredentials.createInsecure()` on `listenAddr()`, after `await start()` and with `server.tryShutdown` in `onShutdown` (`encore-service`, "Your own server"); grpc-js requests get no server span or Request Context, so prefer Connect through `run`. Callers use generated clients, which need `@bufbuild/protobuf`, `@connectrpc/connect` and `@connectrpc/connect-node`. Generated message schemas live in the caller's `encore_gen/protos/<proto path>_pb.ts`; build messages with protobuf-es's `create`, `anyPack`, `anyUnpack` and `isMessage`. gRPC status details arrive on `CallError.grpcDetails`.

## GraphQL

Serve the schema at the spec's `path` (default `/graphql`) with any GraphQL server (`graphql`, GraphQL Yoga, Apollo). Callers get a `graphql` client module; GraphQL errors arrive on `CallError.graphqlErrors`.

## Validation and errors

Type annotations do not validate input. Parse request bodies with the framework's validator or a schema library, and map SDK errors to status codes:

```ts
import express from "express";
import { z } from "zod";
import { Database, DatabaseError, ErrorCode } from "@encore.dev/sdk/storage/postgres";

const db = new Database("users", { migrations: "./migrations" });
const CreateUser = z.object({ email: z.string().email(), name: z.string().min(1) });

const app = express();
app.use(express.json());

app.post("/users", async (req, res) => {
  const parsed = CreateUser.safeParse(req.body);
  if (!parsed.success) return res.status(400).json({ error: parsed.error.issues });
  try {
    const row = await db.queryRow<{ id: number }>`
      INSERT INTO users (email, name) VALUES (${parsed.data.email}, ${parsed.data.name})
      RETURNING id`;
    res.status(201).json(row);
  } catch (err) {
    if (err instanceof DatabaseError && err.code === ErrorCode.UniqueViolation) {
      return res.status(409).json({ error: "email taken" });
    }
    throw err;
  }
});
```

Handle `ObjectNotFound` (buckets) and `CallError` (generated clients, `err.code === "not_found"`) the same way.

## Sensitive endpoints and values

Mark sensitivity in the spec (`"sensitive": true`, OpenAPI `x-encore`, the `encore.sensitive` proto option); TypeScript code adds nothing, except in the API framework (last section). Keep secrets and tokens out of log fields too: `@encore.dev/sdk/log` writes fields without redaction.

## Receiving webhooks

Verify signatures over the raw bytes, before any JSON parser touches the body. In Express, give the webhook route its own `express.raw` and register it before a global `express.json()`:

```ts
import express from "express";
import { createHmac, timingSafeEqual } from "node:crypto";
import { secret } from "@encore.dev/sdk/config";

/** Signing secret from the Acme dashboard, Settings > Webhooks. Rotate there. */
const signingSecret = secret("AcmeWebhookSecret");

const app = express();

app.post("/webhooks/acme", express.raw({ type: "*/*" }), (req, res) => {
  const body = req.body as Buffer;
  const expected = createHmac("sha256", signingSecret()).update(body).digest("hex");
  const given = req.get("x-acme-signature") ?? "";
  if (given.length !== expected.length ||
      !timingSafeEqual(Buffer.from(given), Buffer.from(expected))) {
    return res.status(401).json({ error: "bad signature" });
  }
  const event = JSON.parse(body.toString("utf8"));
  res.json({ received: event.id });
});

app.use(express.json()); // after the webhook route
```

With a fetch handler (Hono, Bun), read `new Uint8Array(await c.req.arrayBuffer())` and pass that to the provider SDK (for example Stripe's `constructEventAsync`). Expose the webhook path on a gateway, and use `url("api")` from `@encore.dev/sdk/gateways` to build the callback URL you register with the provider.

## The API framework (`"type": "encore-api"`)

A service whose manifest sets `"type": "encore-api"` declares endpoints with `api()` from `@encore.dev/framework` (install `@encore.dev/framework` next to the SDK). Encore generates the service's entry and runs it with Bun, so it needs no `entry` and Bun must be installed.

```ts
import { api, APIError, type Header, type Query, type Min, type MinLen, type IsEmail } from "@encore.dev/framework";

interface GetParams {
  id: number;                          // path parameter :id
  locale?: Header<"Accept-Language">;
  limit?: Query<number> & Min<1>;
}

export const get = api(
  { method: "GET", path: "/users/:id" },
  async (p: GetParams): Promise<User> => {
    const user = await find(p.id);
    if (!user) throw APIError.notFound("no such user");
    return user;
  },
);

interface CreateParams { name: string & MinLen<1>; email: string & IsEmail }

export const create = api(
  { method: "POST", path: "/users", bodyLimit: 1024 },
  async (p: CreateParams): Promise<User> => insertUser(p),
);

export const hook = api.raw(
  { method: "POST", path: "/webhooks/stripe" },
  async (req, resp) => { /* Node IncomingMessage / ServerResponse */ resp.end("ok"); },
);
```

- The framework decodes and validates requests against the parameter type (markers `Header`, `Query`, `Cookie`, `Min`, `Max`, `MinLen`, `MaxLen`, `IsEmail`, `IsURL`, `StartsWith`, `EndsWith`, `MatchesRegexp`) and answers `400` on invalid input.
- Throw `APIError` (`APIError.notFound(...)`, `new APIError(ErrCode.Internal, msg)`); any other error becomes `500 internal`.
- `api()` options: `method`, `path` (default `/<service>.<endpoint>`), `tags` (key-value, `{ access: "admin" }`, read by policies and middleware), `sensitive` (keeps the whole request and response out of traces), `bodyLimit` (default 2 MiB, `null` for none). `expose: true` is refused (ENC0028); expose with `api.expose` rules in the manifest.
- Mark a single field sensitive with a `/** @sensitive */` JSDoc tag on the property; traces redact it in bodies, headers, query and path parameters.
- `api.streamIn`, `api.streamOut` and `api.streamInOut` declare WebSocket endpoints that exchange JSON messages (`for await (const msg of stream)`, `stream.send(...)`); options as `api()` minus `method` and `bodyLimit`.
- Middleware: default-export `new Service({ middlewares: [middleware({ target: { tags: { access: "admin" } } }, async (req, next) => next(req))] })` from the service's `index.ts`. A target tag value of `true` matches any endpoint that sets the key.
- Auth handlers don't exist here; authenticate in gateway middleware (`encore-gateway`) and read the Request Context field in the endpoint.
