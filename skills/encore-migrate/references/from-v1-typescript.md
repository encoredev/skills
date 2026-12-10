# Migrating an Encore.ts v1 app to the Cloud SDK

v1 code imports `encore.dev/...` and `~encore/...`, and its services are declared by `encore.service.ts`. The Cloud SDK replaces those with `@encore.dev/sdk/...` and JSON manifests. Move one service at a time and run `encore test` after each.

## Pick the API path first

Keeping `api()` is only for an existing v1 app, to keep its endpoints with the smallest diff. New services, including ones added to this app later, serve routes with a web framework (`encore-service`).

| Option | When | What changes |
|---|---|---|
| Keep `api()` with `@encore.dev/framework` | Many typed endpoints; you want the smallest diff | Imports, exposure, auth, clients. Endpoint bodies stay. Needs Bun. |
| Move routes to Express, Fastify or Hono | You want a standard framework, or endpoints use `api.static` | Every endpoint is rewritten as a route; add validation. |

### Keeping `api()`: `@encore.dev/framework`

`npm install @encore.dev/framework @encore.dev/sdk`, then:

```json
// users/encore.service.json (replaces encore.service.ts)
{
  "name": "users",
  "lang": "typescript",
  "type": "encore-api",
  "api": {
    "expose": [
      { "gateway": "api", "path": "/users" },
      { "gateway": "api", "path": "/users/{id}" }
    ]
  }
}
```

```ts
// before
import { api, APIError, Header } from "encore.dev/api";
export const get = api({ expose: true, auth: true, method: "GET", path: "/users/:id" }, handler);

// after
import { api, APIError, type Header } from "@encore.dev/framework";
export const get = api<GetParams, User>({ method: "GET", path: "/users/:id" }, handler);
```

- Encore reads an endpoint's request and response types from an inline handler. A handler passed by name, as here, needs them as type arguments, `api<Req, Resp>(...)`; without them a path parameter fails with ENC0045.

- `expose: true` is refused (ENC0028). Add an `api.expose` rule per public path instead, naming the gateway.
- `auth: true` doesn't exist. Authenticate in gateway middleware and read a Request Context field (below).
- Kept as they were: `api.raw`, `api.streamIn`/`streamOut`/`streamInOut`, `APIError`/`ErrCode`, `Header`, `Query`, `Cookie`, validation markers (`Min`, `MaxLen`, `IsEmail`, ...), `HttpStatus`, `middleware`, `currentRequest`.
- Not available: `api.static`. Serve static files from a framework service or a frontend.
- `tags` are key-value now (`{ access: "admin" }`), and so are middleware `target.tags`.
- `export default new Service(...)` moves from `encore.service.ts` into the service's `index.ts`; the v1 signature `new Service("users", { middlewares })` is still accepted there.
- Encore generates the entry and runs it with Bun, so the service sets no `entry`.

### Moving to a framework

Each endpoint becomes a route on a framework app that the entry serves with `await run(app)` from `@encore.dev/sdk` (see `encore-service`). The manifest gets `entry` (or `dev`) and an `http` or `openapi` spec:

```ts
// before
export const get = api({ expose: true, method: "GET", path: "/users/:id" },
  async ({ id }: { id: number }): Promise<User> => {
    const user = await findUser(id);
    if (!user) throw APIError.notFound("no such user");
    return user;
  });

// after (Express)
app.get("/users/:id", async (req, res) => {
  const id = Number(req.params.id);
  if (!Number.isInteger(id)) return res.status(400).json({ code: "invalid_argument" });
  const user = await findUser(id);
  if (!user) return res.status(404).json({ code: "not_found", message: "no such user" });
  res.json(user);
});
```

v1 validated parameters from their types; the framework doesn't. Add explicit validation (Zod or the framework's own). Keep v1's error body shape (`{ code, message }`) if clients depend on it.

## Construct by construct

| v1 | Cloud SDK |
|---|---|
| `encore.app` (with `global_cors`) | `encore.app.json`; CORS moves to the gateway's `cors` in `encore.gateway.json`. Declare a gateway named `api`: there is no implicit one. |
| `encore.service.ts` | `encore.service.json` (`name`, `lang: "typescript"`, `entry`/`dev` or `type: "encore-api"`, `api`) |
| `import { x } from "~encore/clients"; await x.get({ id })` | `serviceClient("x").fetch("/users/1")` from `@encore.dev/sdk/clients`, or `"clients": ["x"]` for generated clients from the callee's OpenAPI/gRPC/GraphQL spec. An `encore-api` endpoint without a `path` lives at `/<service>.<endpoint>`. |
| `authHandler` + `new Gateway({ authHandler })` | Service-hosted gateway: `"gateway": {}` in a service manifest and `gateway.serve(new Auth())` from `@encore.dev/sdk/gateway` |
| `getAuthData()` from `~encore/auth` | `new Field<AuthData>("user")` set by the gateway with `req.set(field, data)`; read with `field.get()` (or `Field.named<AuthData>("user")` in other services) |
| `middleware` from `encore.dev/api` | Framework middleware; `middleware` from `@encore.dev/framework` for `encore-api` services; edge concerns move to gateway middleware |
| `SQLDatabase` from `encore.dev/storage/sqldb` | `Database` from `@encore.dev/sdk/storage/postgres` (same `migrations`); `SQLDatabase.named` → `Database.named` |
| `const tx = await db.begin()` | `await using tx = await db.begin(); ...; await tx.commit();` |
| `Topic`, `Subscription` from `encore.dev/pubsub` | Same names from `@encore.dev/sdk/pubsub`. The handler gets a `Message<T>`: read `msg.data`, not the event itself. Subscriptions take messages once the entry calls `run`/`start` (an `encore-api` service does this for you) |
| `orderingAttribute` on a topic | `OrderedTopic`, with the key as `publish(msg, key)`'s second argument |
| `retryPolicy.maxRetries` | `maxAttempts`, which counts the first delivery: `maxRetries: 4` is `maxAttempts: 5` |
| `new CronJob(id, { every, endpoint: fn })` | `new CronJob(id, { every, path: "/internal/x" })` from `@encore.dev/sdk/cron` plus a `POST /internal/x` route (or an `encore-api` endpoint at that path) |
| `Bucket` from `encore.dev/storage/objects` | `Bucket` from `@encore.dev/sdk/storage/objects`. `download()` returns a `Download`: call `.bytes()` or `.stream()` |
| `secret("Key")` from `encore.dev/config` | `secret("Key")` from `@encore.dev/sdk/config`, now service-scoped by default. A secret several services read needs `{ scope: "shared" }` (or `"global"`); values move to `[shared]` in `secrets.user.toml` |
| `CacheCluster` + `StringKeyspace`/`IntKeyspace`/... from `encore.dev/storage/cache` | Redis `Database` from `@encore.dev/sdk/storage/redis`; build keys yourself and use command groups (below) |
| `.secrets.local.cue` (local secret overrides) | `secrets.user.toml` at the app root, `[<service>]` and `[shared]` tables |
| Settings read from `process.env` or hardcoded per environment | Optional upgrade: typed `config<T>("name")` from `@encore.dev/sdk/config` with `<name>.config.toml` (see `encore-config`) |
| `log` from `encore.dev/log` | `log` from `@encore.dev/sdk/log` (same call shapes) |
| `Counter`, `Gauge`, `CounterGroup` from `encore.dev/metrics` | Same names from `@encore.dev/sdk/metrics` |
| `appMeta()` from `encore.dev` | `appMeta()` from `@encore.dev/sdk/env` |
| `currentRequest()` from `encore.dev` | `currentRequest()` from `@encore.dev/framework` (`encore-api` services); otherwise the framework's request object |
| v1 test setup | Add `@encore.dev/sdk/testing/vitest` (or `/jest`, `/bun`, `/node`) to the runner config |

## Auth handler to gateway middleware

```ts
// before (v1)
export const auth = authHandler<AuthParams, AuthData>(async ({ authorization }) => {
  const user = await verify(authorization);
  if (!user) throw APIError.unauthenticated("bad token");
  return { userID: user.id };
});
export const gw = new Gateway({ authHandler: auth });

// after: edge/main.ts in a service whose manifest has "gateway": {}
import * as gateway from "@encore.dev/sdk/gateway";
import { ErrCode } from "@encore.dev/sdk/gateway";
import { Field } from "@encore.dev/sdk/reqctx";

export interface AuthData { userID: string }
export const authData = new Field<AuthData>("auth-data");

class Auth implements gateway.Middleware {
  async onRequest(req: gateway.Request) {
    const user = await verify(req.header("authorization"));
    if (!user) return gateway.reject(ErrCode.Unauthenticated, "bad token");
    req.set(authData, { userID: user.id });
  }
}
await gateway.serve(new Auth());
```

Expose rules then name this gateway (`"gateway": "edge"`). In services, replace `getAuthData()` with `Field.named<AuthData>("auth-data").get()`, and reject requests where it is `undefined` if they require a user. Internal calls skip gateway middleware, so v1 endpoints that relied on `auth: true` for internal callers need their own check.

## Cache keyspaces to Redis

```ts
// before
const cluster = new CacheCluster("cluster", { evictionPolicy: "allkeys-lru" });
const counts = new IntKeyspace<{ userId: string }>(cluster, {
  keyPattern: "requests/:userId",
  defaultExpiry: expireIn(10_000),
});
const n = await counts.increment({ userId }, 1);

// after
import { Database } from "@encore.dev/sdk/storage/redis";
const cache = new Database("cluster"); // add { persistent: true } for noeviction clusters
const key = `requests/${userId}`;
const n = await cache.string.incr(key, 1);
if (n === 1) await cache.generic.pexpire(key, 10_000);
```

Keyspace `get` returned `undefined` on a miss; Redis converters return `null`. Struct keyspaces become `JSON.stringify` on write and `.json<T>()` on read.

## Order of work

1. Rename `encore.app` → `encore.app.json`; add a gateway (`encore.gateway.json` with `"name": "api"`, or a service-hosted one for auth).
2. Per service: write `encore.service.json`, swap imports, move exposure into `api.expose`, and choose the API path.
3. Replace `~encore/clients` calls, then auth, then caches.
4. Set shared secrets' scope, and re-set local values with `encore secret set`.
5. Run `encore test` and `encore run`, then call each exposed route through the gateway.

`encore migrate` runs this with a coding agent and records progress in `.encore/migration/`.
