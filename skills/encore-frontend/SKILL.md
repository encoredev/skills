---
name: encore-frontend
description: Connect a web frontend to an Encore Cloud SDK backend - declare a static frontend (`encore.frontend.json`) or a service-hosted one (Next.js), call gateways through generated typed clients with `@encore.dev/frontend`, gateway URLs for Vite, Next.js, Astro, SvelteKit or Nuxt, and CORS. Use for React or other browser apps calling the backend, or CORS errors.
---

# Frontends

A frontend is a component of the app, beside services and gateways. It comes in two kinds:

- **Static frontend:** code that runs only in the browser (a Vite SPA, Astro static output, ...). It is a directory with `encore.frontend.json`.
- **Service-hosted frontend:** a frontend with server-side code, such as Next.js rendering on the server. It is a service whose `encore.service.json` has a `frontend` section, and it builds, runs and deploys as a service (`encore-service`). The `typescript-nextjs` template shows one: `encore service new web --template typescript-nextjs --ui plain`.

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
| `build` | How `encore build` builds it: the `build` script by default, or `cmd`. `output` is the build's output directory (default `dist`), and `exclude` takes globs of files not to deliver. |
| `test` | How `encore test` tests it: the `test` script if there is one, or `cmd`. |
| `not_found`, `trailing_slash`, `redirects`, `rewrites`, `headers`, `content_security_policy`, `files` | Serving rules, recorded with the build output for whatever serves the files. |

Unknown keys are refused with a suggestion. Older keys (`run`, `build.type`, `cors.allow_frontends` on the gateway) are refused with a message naming their replacement.

Under `encore run`, the frontend's dev server starts on demand when its URL is first opened: `http://localhost:4000/web/` or `http://web.localhost:4000/`.

Encore Cloud doesn't serve static frontends yet. Build them with `encore build dist --output out` (files land in `out/frontends/<name>/`), and host them on a CDN, a bucket, Vercel, Netlify or similar. Pass `--gateway-url-template 'https://{gateway}.example.com'` or `--gateway-url api=https://api.example.com` so the build bakes in the deployed gateway URLs.

## Calling the backend

A frontend that lists a gateway gets a generated client in `encore_gen/gateway/<gateway>.ts`, covering the endpoints that gateway routes to, at their public paths. Its runtime is `@encore.dev/frontend`: install the version that matches `encore version`.

```bash
npm install @encore.dev/frontend@<encore version>
```

```ts
import { Client } from "./encore_gen/gateway/api";

export const client = new Client({ baseURL: import.meta.env.VITE_ENCORE_GATEWAY_URL_API });
```

Encore sets each listed gateway's URL as `ENCORE_GATEWAY_URL_<NAME>` (the name uppercased, `-` as `_`) and under each common bundler prefix: `VITE_`, `NEXT_PUBLIC_`, `PUBLIC_` (Astro, SvelteKit, Rsbuild), `NUXT_PUBLIC_` and `VUE_APP_`. Under `encore run` the value is the local gateway URL, such as `http://api.localhost:4000`. `baseURL` is required: check a variable typed `string | undefined` (Next.js's `process.env`) before passing it.

The client throws `APIError` for error responses, and supports Server-Sent Events and GraphQL subscriptions. Endpoints only appear in the client when the gateway exposes them (`encore-api`). A rewrite rule Encore can't run backwards leaves its endpoint out, with a warning.

Service code builds links to a frontend with the SDK's frontend URL lookup (`url("web")` from `@encore.dev/sdk/frontends` in TypeScript): see `encore-service`.

## CORS

CORS is configured per gateway, in `encore.gateway.json` (`encore-gateway`). Defaults:

- Requests without credentials are allowed from any origin.
- Requests with credentials (cookies, `Authorization`) are allowed only from origins in `cors.allow_origins_with_credentials`, and from frontends that list the gateway.
- Locally, loopback origins and the app's frontends are allowed automatically.

A CORS error from a deployed frontend usually means the frontend's origin isn't listed. Add it to `allow_origins_with_credentials` (one `*` wildcard per entry is allowed, such as `https://*.example.com`), or declare the frontend in the app with the gateway in its `gateways`.

## Done when

- `encore run` serves the frontend, and a request from it reaches the backend: check the trace in `encore dashboard`.
- `encore test` runs the frontend's tests, if it has a `test` script.
