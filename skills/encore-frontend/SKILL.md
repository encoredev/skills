---
name: encore-frontend
description: Connect a web frontend to an Encore Cloud SDK backend - declare a static frontend (`encore.frontend.json`) or a service-hosted one (Next.js), call gateways through generated typed clients with `@encore.dev/frontend`, and gateway URLs for Vite, Next.js, Astro, SvelteKit or Nuxt. Use for React or other browser apps calling the backend.
---

# Frontends

A frontend is a component of the app, beside services and gateways. It comes in two kinds:

- **Static frontend:** code that runs only in the browser (a Vite SPA, Astro static output, ...). It is a directory with `encore.frontend.json`.
- **Service-hosted frontend:** a frontend with server-side code, such as Next.js rendering on the server. It is a service whose `encore.service.json` has a `frontend` section listing the gateways it calls (`"frontend": {"gateways": ["api"]}`), and it builds, runs and deploys as a service (`encore-service`). Its server-side code looks up gateway URLs with the SDK (`gateway("api").url` from `@encore.dev/sdk/env` in TypeScript). The `typescript-nextjs` template shows one: `encore service new web --template typescript-nextjs --ui plain`.

Frontends, services and gateways share one namespace of names: lowercase letters, digits and hyphens.

## Static frontend

`web/encore.frontend.json`:

```json
{
  "name": "web",
  "lang": "typescript",
  "gateways": ["api"]
}
```

| Key | Meaning |
| --- | --- |
| `gateways` | The gateways it calls. Each gets a generated client in the frontend, its URL in the frontend's environment, and the frontend's origins allowed with credentials in the gateway's CORS. |
| `dev` | How `encore run` starts its dev server: the `dev` package script by default, `{"script": "..."}`, or `{"cmd": [...]}`. `before` and `after` take shell hooks. |
| `build` | How `encore build` builds it: the `build` script by default, or `cmd`. Packages are installed first unless `"install": false` or a custom `install` command. `output` is the build's output directory (default `dist`). `exclude` takes `/`-rooted globs of files not to deliver (`!` re-includes; dotfiles other than `/.well-known/**` are left out by default). Go, Python and Rust frontends set `cmd`. |
| `test` | How `encore test` tests it: the `test` script if there is one, or `cmd`. `encore test -s 'kind(frontend)'` tests only frontends. |
| `tags` | Key/value labels that policies can inspect (`encore-policy`). |
| `not_found`, `trailing_slash`, `redirects`, `rewrites`, `headers`, `content_security_policy`, `files` | Serving rules for the built files, applied in order: redirects, files, rewrites, then `not_found` (SPA fallback to `index.html` by default). A rewrite can proxy to a listed gateway (`"dst": {"gateway": "api", "path": "/users/{id}"}`), and the CSP takes `encore://gateways/<name>` placeholders. Under `encore run` the dev server serves the frontend, so these rules don't apply. |

Unknown keys are refused with a suggestion. Older keys (`run`, `build.type`, `cors.allow_frontends` on the gateway) are refused with a message naming their replacement.

Under `encore run`, the frontend's dev server starts on demand when its URL is first opened: `http://localhost:4000/web/` or `http://web.localhost:4000/`.

A deploy to Encore Cloud builds and serves the static frontends with the rest of the app. `encore env list` prints each environment's frontend URLs.

To host them yourself (a CDN, a bucket, Vercel, Netlify), build them with `encore build dist` (files land in `dist/frontends/<name>/`; `--output` moves `dist`) or `encore build oci --frontends-out <dir>`. Pass `--gateway-url-template 'https://{gateway}.example.com'`, and `--gateway-url api=https://api.example.com` for a gateway with its own domain, so the build bakes in the deployed gateway URLs.

The app root's `.env` and `.env.local` reach a static frontend's dev server, except variables that reference a secret: a frontend gets no secrets.

## Calling the backend

A frontend that lists a gateway gets a generated client in `encore_gen/gateway/<gateway>.ts`, covering the endpoints that gateway routes to, at their public paths. `encore run`, `encore build` and `encore test` keep it current; `encore gen clients` regenerates it on demand. Its runtime is `@encore.dev/frontend`: install the version that matches `encore version`.

```bash
npm install @encore.dev/frontend@<encore version>
```

```ts
import { Client } from "./encore_gen/gateway/api";

export const client = new Client({ baseURL: import.meta.env.VITE_ENCORE_GATEWAY_URL_API });
```

Encore sets each listed gateway's URL as `ENCORE_GATEWAY_URL_<NAME>` (the name uppercased, `-` as `_`) and under each common bundler prefix: `VITE_`, `NEXT_PUBLIC_`, `PUBLIC_` (Astro, SvelteKit, Rsbuild), `NUXT_PUBLIC_` and `VUE_APP_`. Under `encore run` the value is the local gateway URL, such as `http://api.localhost:4000`. `baseURL` is required: check a variable typed `string | undefined` (Next.js's `process.env`) before passing it.

The client throws `APIError` for error responses (`GraphQLRequestError` and `GraphQLSubscriptionError` for GraphQL), and supports Server-Sent Events, GraphQL subscriptions and the WebSocket streams of Encore's API framework (`StreamError` on failure). An empty `baseURL` throws when the client is built.

- Every call but a WebSocket stream takes an `AbortSignal`: `client.users.getUser(id, { signal })`, or `signal` among the params object's keys when the endpoint has query or header parameters. Abort calls a page no longer needs.
- gRPC APIs are called with gRPC-Web, which the gateway bridges (`encore-gateway`). The client then also needs `@bufbuild/protobuf`, `@connectrpc/connect` and `@connectrpc/connect-web`, all `^2`.
- For typed GraphQL operations, list the frontend's `.graphql` files with the gateway: `"gateways": [{"gateway": "api", "graphql": "src/**/*.graphql"}]`. Each named operation becomes a typed function, beside raw `execute` and `subscribe`. Endpoints only appear in the client when the gateway exposes them (`encore-api`). A rewrite rule Encore can't run backwards leaves its endpoint out, with a warning.

Service code builds links to a frontend with the SDK's frontend lookup (`frontend("web").url` from `@encore.dev/sdk/env` in TypeScript): see `encore-service`.

## CORS

A frontend that lists a gateway in `gateways` is allowed there with credentials, locally and deployed. Any other origin, and CORS diagnosis, is in `encore-gateway`.

## Done when

- `encore run` serves the frontend, and a request from it reaches the backend: check the trace in `encore dashboard`.
- `encore test` runs the frontend's tests, if it has a `test` script.
