# Gateways and Request Context in TypeScript

```ts
import * as gateway from "@encore.dev/sdk/gateway";
import { ErrCode, Hook, match } from "@encore.dev/sdk/gateway";
import { Field } from "@encore.dev/sdk/reqctx";
```

## Service-hosted gateway

The hosting service (its manifest has a `gateway` section and an `entry` or `dev` command) does nothing in its entry except build middleware and call `gateway.serve` once, at the end:

```ts
// edge/main.ts
import * as gateway from "@encore.dev/sdk/gateway";
import { ErrCode, match } from "@encore.dev/sdk/gateway";
import { secret } from "@encore.dev/sdk/config";
import log from "@encore.dev/sdk/log";
import { currentUser, type User } from "./context.ts"; // Node's type stripping needs the extension

/** HMAC key for session tokens. Issued by us; rotate by deploying a new value. */
const jwtKey = secret("JwtSigningKey");

class Auth implements gateway.Middleware {
  match = match.pathPrefix("/api").and(match.not(match.path("/api/health")));

  async onRequest(req: gateway.Request) {
    const token = (req.header("authorization") ?? "").replace(/^Bearer /, "");
    const user = token ? await verifyToken(token, jwtKey(), req.signal) : undefined;
    if (!user) return gateway.reject(ErrCode.Unauthenticated, "invalid token");
    req.set(currentUser, user);              // Request Context for every downstream service
    req.setAttributes({ "user.id": user.id }); // span attributes
    req.state = user;                         // private to this middleware, per request
  }

  onComplete(done: gateway.Completed) {
    const user = done.request.state as User | undefined;
    log.info("request done", { userId: user?.id, status: done.status, durationMs: done.durationMs });
  }
}

await gateway.serve(new Auth());
```

`serve` starts subscriptions and handles `SIGTERM`, but registers no OpenTelemetry globals: call `await start()` first if middleware uses OpenTelemetry libraries. It rejects with `GatewayError` if the process isn't started as a gateway (no `gateway` section), if a middleware is invalid, or if it is called twice.

## Middleware shape

A middleware is a class instance or a plain object with only the hooks it needs:

| Member | Purpose |
|---|---|
| `name` | Kebab-case, unique. Defaults to the class name (`RateLimit` → `rate-limit`); required on plain objects. |
| `match` | A `Matcher`; unset matches every routed request. Evaluated before JavaScript runs. |
| `timeoutMs` | Limit for `onRequest` and `onResponse` (default 5000). `req.signal` aborts on expiry. |
| `onError` | `"failClosed"` (default: 503 on timeout or overload, 500 on a thrown error) or `"failOpen"`. |
| `onRequest(req)` | Return nothing to forward; return or throw `gateway.reject(code, msg)` or `gateway.respond(status, headers?, body?)` to answer. |
| `onRequestBody(req, chunk, end)`, `onResponseBody(...)` | Observe body chunks; can't change them. |
| `onResponse(req, resp)` | Edit response headers (`resp.setHeader`, `addHeader`, `delHeader`). Runs in reverse order. |
| `onComplete(done)` | Off the request path, for every matched request, rejected ones included. |

A property named `on<Something>` that isn't a hook fails `serve`, which catches misspelled hooks.

```ts
import { Database } from "@encore.dev/sdk/storage/redis";

const limits = new Database("rate-limits");

const rateLimit: gateway.Middleware = {
  name: "rate-limit",
  match: match.header("x-api-key", match.present()),
  onError: "failOpen",   // let traffic through if Redis is down
  timeoutMs: 500,
  async onRequest(req) {
    const key = `rl:${req.header("x-api-key")}`;
    const n = await limits.string.incr(key, 1);
    if (n === 1) await limits.generic.expire(key, 60);
    if (n > 100) {
      return gateway.reject(ErrCode.ResourceExhausted, "slow down").withHeader("retry-after", "60");
    }
  },
};

const moved: gateway.Middleware = {
  name: "moved",
  match: match.route("GET", "/users/old"),
  onRequest: () => gateway.respond(308, { location: "/users/me" }),
};

await gateway.serve(new Auth(), rateLimit, moved); // onRequest order
```

`Request` reads: `method`, `path`, `host`, `service`, `route`, `clientIp`, `header()`, `headerValues()`, `query()`, `queryValues()`, `cookie()`, `pathParam()`. Writes (only in `onRequest`): `setHeader`, `addHeader`, `delHeader`, `set(field, value)`, `unset(field)`, `setAttributes`, `skip(Hook.Response | Hook.Complete)`.

## Matchers

From the `match` namespace: `path`, `pathPrefix` (whole segments), `pathGlob` (`*` one segment, `**` any), `route(method | undefined, "/users/{id}")`, `method`, `service`, `header`/`query`/`cookie(name, cond?)` with `present()`, `absent()`, `equals()`, `prefix()`, `oneOf()`, `regex()` (RE2). Combine with `allOf`, `anyOf`, `not`, or `.and()`, `.or()`, `.not()`. Matchers see the request as the client sent it, not after earlier middleware edited headers.

## Request Context

Declare a field once, at module scope, with a kebab-case literal name. Share the module, or bind it by name from any other service (any language):

```ts
// context.ts, in the gateway service
export interface User { id: string; email: string }
export const currentUser = new Field<User>("user", {
  pubsub: true, // carry on Pub/Sub messages published while set (1 KiB limit)
  trace: true,  // record encore.ctx.user on spans; never for secrets
});
```

Read it in a downstream service served with `run(app)` (or, on its own server, wrapped with `instrumentHTTP`); otherwise `get()` returns `undefined`:

```ts
import { Field } from "@encore.dev/sdk/reqctx";

const currentUser = Field.named<User>("user");

app.get("/api/orders", (req, res) => {
  const user = currentUser.get();
  if (!user) return res.status(401).json({ error: "unauthenticated" });
  res.json({ userId: user.id });
});
```

Set or clear it for calls a service makes:

```ts
await currentUser.with({ id: "system", email: "" }, async () => {
  await billing.fetch("/invoices"); // carries user=system
});
await currentUser.without(async () => { await runAsAnonymous(); });
```

## Gotchas

- Middleware runs only on public requests the gateway routes. Service-to-service calls, Pub/Sub deliveries, cron calls and unexposed routes skip it, so services that need auth must also check the field (or reject when it is missing).
- `x-encore-*` headers are hidden, and edits to trace, CORS and framing headers are refused.
- If `onRequest` fails or times out, its header edits, field sets and `state` change are discarded. Assign a new object to `req.state` rather than mutating it.
- Field values travel as JSON: a `Date` arrives as a string. Each field may encode to 4 KiB (1 KiB with `pubsub: true`), 8 KiB in total; going over throws `RangeError`.
- `Field.named<T>` must match the declared type's JSON shape (ENC0036).
- A gateway-hosted service has no `api` of its own; route its paths to other services.
- For custom transports, `extract`, `inject` and `Propagator` in `@encore.dev/sdk/reqctx` move fields in and out of headers. Inject only toward your own services.
