# Authentication in TypeScript

```ts
import * as gateway from "@encore.dev/sdk/gateway";
import { ErrCode, match } from "@encore.dev/sdk/gateway";
import { Field } from "@encore.dev/sdk/reqctx";
import { secret } from "@encore.dev/sdk/config";
```

Middleware shape, matchers and the `Request` API are in `encore-gateway`.

## Gateway service

```ts
// edge/main.ts
import * as gateway from "@encore.dev/sdk/gateway";
import { ErrCode, match } from "@encore.dev/sdk/gateway";
import { Field } from "@encore.dev/sdk/reqctx";
import { verifyToken } from "./auth";

export interface User {
  id: string;
  email: string;
}

export const currentUser = new Field<User>("user", { pubsub: true, trace: true });

class Auth implements gateway.Middleware {
  match = match.pathPrefix("/orders").or(match.pathPrefix("/admin"));

  async onRequest(req: gateway.Request) {
    const header = req.header("authorization") ?? "";
    const token = header.startsWith("Bearer ") ? header.slice(7).trim() : "";
    const user = token ? await verifyToken(token) : undefined;
    if (!user) return gateway.reject(ErrCode.Unauthenticated, "invalid token");
    req.set(currentUser, user);
    req.delHeader("authorization"); // services see the user, not the token
  }
}

class AdminOnly implements gateway.Middleware {
  match = match.pathPrefix("/admin");

  async onRequest(req: gateway.Request) {
    const user = req.get(currentUser);
    if (!user || !(await isAdmin(user.id))) { // a lookup in the gateway's own store
      return gateway.reject(ErrCode.PermissionDenied, "admins only");
    }
  }
}

await gateway.serve(new Auth(), new AdminOnly()); // onRequest runs in this order
```

`req.get(field)` reads a field an earlier middleware set. `req.set` and `req.delHeader` work only in `onRequest`, and are dropped if the hook rejects, throws or times out. `req.set` throws `RangeError` past the size limits.

## Providers

`verifyToken` returns the user or `undefined`. Each version catches the library's error, so a bad token is a 401, not a 500.

**Any JWT issuer (Auth0, Okta, Cognito, WorkOS)** with [`jose`](https://github.com/panva/jose). For Auth0 the issuer is `https://<tenant>.auth0.com/` and the audience is your API's identifier:

```ts
// edge/auth.ts
import { createRemoteJWKSet, jwtVerify } from "jose";

const issuer = "https://example.us.auth0.com/";
const jwks = createRemoteJWKSet(new URL(".well-known/jwks.json", issuer)); // cached in the process

export async function verifyToken(token: string) {
  try {
    const { payload } = await jwtVerify(token, jwks, { issuer, audience: "https://api.example.com" });
    return { id: payload.sub!, email: String(payload.email ?? "") };
  } catch {
    return undefined;
  }
}
```

**Clerk** with `@clerk/backend`. With the JWT public key (Clerk Dashboard, **API keys**, **Show JWT public key**) verification is local. Pass `secretKey` instead to fetch and cache Clerk's keys:

```ts
import { verifyToken as verifyClerkToken } from "@clerk/backend";
import { secret } from "@encore.dev/sdk/config";

const clerkJwtKey = secret("ClerkJwtKey");

export async function verifyToken(token: string) {
  try {
    const claims = await verifyClerkToken(token, {
      jwtKey: clerkJwtKey(),
      authorizedParties: ["https://app.example.com", "http://localhost:5173"],
    });
    return { id: claims.sub, email: "" }; // add email in Clerk's session token settings
  } catch {
    return undefined;
  }
}
```

**Firebase Authentication** with `firebase-admin`:

```ts
import { cert, initializeApp } from "firebase-admin/app";
import { getAuth } from "firebase-admin/auth";
import { secret } from "@encore.dev/sdk/config";

const serviceAccount = secret("FirebaseServiceAccount");
const auth = getAuth(initializeApp({ credential: cert(JSON.parse(serviceAccount())) }));

export async function verifyToken(token: string) {
  try {
    const decoded = await auth.verifyIdToken(token);
    return { id: decoded.uid, email: decoded.email ?? "" };
  } catch {
    return undefined;
  }
}
```

**Session cookies.** `sessions.lookup` reads a database or Redis the gateway can reach (`encore-database`, `encore-redis`), or calls the service that owns the sessions:

```ts
class Session implements gateway.Middleware {
  match = match.pathPrefix("/app");

  async onRequest(req: gateway.Request) {
    const sessionId = req.cookie("session");
    const user = sessionId ? await sessions.lookup(sessionId) : undefined;
    if (!user) return gateway.respond(302, { location: "/signin" });
    if (req.method !== "GET" && req.header("x-requested-with") !== "fetch") {
      return gateway.reject(ErrCode.PermissionDenied, "missing CSRF header");
    }
    req.set(currentUser, user);
  }
}
```

## Read the user in a service

```ts
import { Field } from "@encore.dev/sdk/reqctx";

interface User { id: string; email: string }

const currentUser = Field.named<User>("user"); // ENC0036 if the shape differs from the declaration

app.get("/orders", (req, res) => {
  const user = currentUser.get();
  if (!user) return res.status(401).json({ code: "unauthenticated" });
  res.json({ owner: user.id });
});
```

`get()` returns `undefined` unless the server is wrapped with `instrumentHTTP` (`@encore.dev/sdk/tracing/node` for `node:http` servers, `@encore.dev/sdk/tracing` for Fetch handlers; see `encore-service`). Values travel as JSON, so a `Date` arrives as a string.

Act as a user or clear it for the calls a function makes:

```ts
await currentUser.with({ id: "system", email: "" }, () => billing.fetch("/invoices"));
await currentUser.without(() => runAsAnonymous());
```

## Frontend

```ts
// web/src/api.ts
import { Client } from "../encore_gen/gateway/edge";

export const client = new Client({
  baseURL: import.meta.env.VITE_ENCORE_GATEWAY_URL_EDGE,
  auth: async () => ({ Authorization: `Bearer ${await getToken()}` }),
});

// Cookie sessions on another origin:
export const cookieClient = new Client({
  baseURL: import.meta.env.VITE_ENCORE_GATEWAY_URL_EDGE,
  headers: { "x-requested-with": "fetch" },
  fetcher: (input, init) => fetch(input, { ...init, credentials: "include" }),
});
```

Install `@encore.dev/frontend` at the version `encore version` prints. Failed calls throw `APIError`; a 401 means the token is missing or expired.

## Tests

In a system test suite (a directory with `encore.systest.json`):

```ts
import { Field } from "@encore.dev/sdk/reqctx";
import { client } from "@encore.dev/sdk/services";
import { system } from "@encore.dev/sdk/testing";
import { expect, test } from "vitest";

const currentUser = Field.named<{ id: string; email: string }>("user");

test("rejects requests without a token", async () => {
  const res = await fetch(`${system.url("edge")}/orders`, { headers: system.headers() });
  expect(res.status).toBe(401);
});

test("accepts a valid token", async () => {
  const res = await fetch(`${system.url("edge")}/orders`, {
    headers: { ...system.headers(), authorization: `Bearer ${testToken}` },
  });
  expect(res.status).toBe(200);
});

test("billing lists the caller's invoices", async () => {
  const res = await currentUser.with({ id: "grace", email: "grace@example.com" }, () =>
    client("billing").fetch("/invoices"),
  );
  expect((await res.json()).owner).toBe("grace");
});
```

In a service's own tests, wrap the code under test in `currentUser.with(user, ...)`; calls to other services answer 501 there.

## Gotchas

- Encore checks `Field.named<T>` against the declaration when it parses the app (ENC0036), not at runtime. A value that isn't valid JSON reads as `undefined`.
- `createRemoteJWKSet`, the Clerk client and the Firebase app belong at module scope, so their key caches live as long as the gateway process.
- Pass `req.signal` to network calls in `onRequest`, so a timed-out hook stops its work.
- Never set `trace: true` on a field that holds a token.
