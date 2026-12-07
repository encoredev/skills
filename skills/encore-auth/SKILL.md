---
name: encore-auth
description: Encore Cloud SDK authentication - verify tokens, session cookies or API keys in gateway middleware, pass the user to every service as Request Context, plug in Auth0, Okta, Cognito, Clerk or Firebase, and handle CORS, CSRF, the frontend's Gateway Client and tests, in TypeScript, Go, Python or Rust. Use for login, JWT, sessions, 401/403 errors or per-user access rules.
---

# Authentication

Authenticate once, at the edge. A service-hosted gateway runs your middleware on every public request it routes, rejects what it can't verify, and sets a typed Request Context field to the verified user. Every service the request reaches, in any language, reads that field instead of parsing tokens.

The Encore Cloud SDK has no auth handler and no `auth` access level on endpoints. Those were Encore v1 (`//encore:authhandler`, `authHandler`); port them to this flow (`encore-migrate`).

This skill builds on `encore-gateway`, which covers how to write, match and register middleware and how Request Context works. Read `references/<lang>.md` for the language of the service you are writing (`typescript`, `go`, `python`, `rust`): the gateway service and the services behind it can use different languages.

## The flow

1. **Host the gateway in a service.** A gateway from `encore.gateway.json` runs no code. Add a `gateway` section to a service's `encore.service.json`; the gateway takes the service's name. That service serves the gateway and nothing else, so it declares no `api`. Route the other services' paths through it, with its own `expose` or theirs (`encore-api`):

   ```json
   {
     "name": "edge",
     "lang": "typescript",
     "entry": "main.ts",
     "gateway": {
       "expose": [
         { "service": "orders", "path": "/orders" },
         { "service": "orders", "path": "/orders/{*rest}" }
       ]
     }
   }
   ```

2. **Declare the identity field once**, in the gateway service, at module scope, with the literal name `"user"`. Hold an id, an email, a tenant and a role or two. Never the raw token: services that need more look the user up by id.

3. **Verify in on-request.** Match the routes that need a user. Read the credential (the `Authorization` header or a cookie), verify it with the provider's library, then set the field or reject with `Unauthenticated` (401).

4. **Read the field in each service** with the SDK's `named` constructor and the same JSON shape. Services don't import code from the gateway service. An unset field means unauthenticated.

## Rules

- **Fail closed.** Auth middleware keeps the default error policy: a thrown error, a timeout (5 seconds by default) or overload refuses the request with 500 or 503. Never set it to fail open.
- **Match narrowly.** Leave health checks, webhooks, sign-in and other public routes unmatched. A matcher runs before your code, so unmatched requests cost nothing.
- **Answer with `reject` or `respond`.** `reject` sends an Encore error (`Unauthenticated` 401, `PermissionDenied` 403). `respond` sends anything else, such as a `302` to the sign-in page for browser routes.
- **Keep keys in secrets** declared by the gateway service: signing keys, provider secret keys, service-account JSON (`encore-secret`). The gateway service can also own a database or Redis for sessions and call other services.
- **Treat an unset field as unauthenticated.** Middleware runs only on public requests the gateway routes. Calls between services, cron calls, Pub/Sub deliveries and unexposed routes skip it, and any service can call an unexposed route. A handler that must be protected checks the field itself.
- **The original header still reaches the service.** Delete `Authorization` in the middleware if services shouldn't see the token.
- **Trace ids, not secrets.** `trace` records the field on spans as `encore.ctx.user`. `pubsub` carries it to subscribers and caps it at 1 KiB; otherwise a field may be 4 KiB, 8 KiB for all fields together.
- **Clients can't forge the field.** Encore strips client-supplied Request Context where requests enter the app, before middleware runs, and signs it between containers. The SDK clients never send it to third-party hosts.

## Authorization

- **In the middleware:** coarse rules that depend only on route and user, such as admins only under `/admin`. Match the route, check the user, `reject` with `PermissionDenied`.
- **In the service that owns the data:** rules that depend on the record, such as users reading only their own orders. The service reads the field and compares it with what it loaded.

A background job or a cron handler that calls other services as a system user sets the field for those calls (`with`, `With`, `set`, `scope`), and clears it with `without` or `unset`.

## Identity providers

Every provider has the same shape: verify in on-request, keep its keys in secrets, set the field from the verified claims.

| Provider | Verify with | Notes |
| --- | --- | --- |
| Auth0, Okta, Cognito, WorkOS or any JWT issuer | The issuer's JWKS (`<issuer>/.well-known/jwks.json`) | Check signature, issuer, audience and expiry. Cache the key set in the gateway process. |
| Clerk | `@clerk/backend`'s `verifyToken` (TypeScript) | Pass the JWT public key (local verification) or the secret key, and `authorizedParties` with your frontend origins. The email isn't in the token unless you add it in Clerk's session token settings. |
| Firebase Authentication | The Admin SDK's `verifyIdToken` | Keep the service-account JSON in a secret. |
| Your own sessions | A lookup by session id | Sign-in lives in a normal service exposed on the gateway and left unmatched. It creates the session and sets the cookie. |
| API keys | A lookup by key hash | Read the key header, compare against stored hashes, set the field to the key's owner. |

`references/<lang>.md` has the code for each provider the language's libraries support.

## Cookies and CSRF

- Set the session cookie with `HttpOnly`, `Secure` and `SameSite=Lax` (or `Strict`), from the sign-in endpoint.
- Browsers send cookies on their own, so protect state-changing routes against cross-site request forgery: require a custom header (`X-Requested-With`) that a cross-site form can't send, or a CSRF token.
- Read the cookie in the middleware with the request's cookie accessor, and match browser routes on the cookie being absent to redirect them to sign-in.

## Browsers and the Gateway Client

A request with `Authorization` or cookies is credentialed. The gateway allows it only from trusted origins:

- An app frontend that lists the gateway in `gateways` (`encore.frontend.json`, or a service's `frontend` section) is allowed with credentials in every environment (`encore-frontend`).
- Any other origin goes in the gateway's `cors.allow_origins_with_credentials` (`encore-gateway`). A bare `"*"` is refused.

Pass the token to a generated Gateway Client with its `auth` option. It runs before every request, so a refreshed token applies without a new client, and it also covers streams: the client packs the headers into the WebSocket handshake and the gateway unpacks them before middleware runs.

```ts
import { Client } from "../encore_gen/gateway/edge";

export const client = new Client({
  baseURL: import.meta.env.VITE_ENCORE_GATEWAY_URL_EDGE,
  auth: async () => ({ Authorization: `Bearer ${await getToken()}` }),
});
```

With cookies across origins, the browser sends them only with `credentials: "include"`: give the client a `fetcher` that sets it.

## Testing

- **Through the gateway:** a system test (`encore-testing`) calls `system.url("edge")` (`system.URL`, `system::url`) with the test's `system.headers()` plus a token, and checks 401 without one.
- **As a user, without a token:** set the field around the code under test, or around calls made with the SDK's service clients in a system test. Handlers see a signed-in user.
- **Test tokens:** get them from your provider in a fixture, or use its testing tokens, such as Clerk's. For tokens you sign yourself, keep a test key in `secrets.test.toml` (`encore-secret`).

## Verify

1. `encore check` builds the app, and Encore checks every `named` field against its declaration.
2. Requests through the gateway run the middleware:

   ```bash
   encore check <<'EOF'
   curl /orders --no-fail -w '%{http_code}\n'
   curl /orders -H 'Authorization: Bearer <test token>' -i
   EOF
   ```

   The first prints `401`. The second reaches the service. With several gateways, `encore check` picks one: under `encore run`, use `curl -i http://edge.localhost:4000/orders`. The service proxy (`http://localhost:4000/<service>/<path>`) skips gateway middleware, so it can't test auth.
3. `encore test` runs the tests above.
4. In the local development dashboard (`encore dashboard`), the request's trace shows the middleware span and, with `trace` on, `encore.ctx.user` on the downstream spans.
