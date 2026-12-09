# Building images and release files

`encore build docker --help`, `encore build oci --help` and `encore build dist --help` list every flag.

## Base images

A service without `build.docker.base_image` in `encore.service.json` runs on Encore's shared runtime image, `encoredotdev/runtime:node<N>-python<M>`: Debian 13 with Node.js, Python and Bun, whatever the service's language. Services in different languages can share one image when their versions agree.

- Node.js (22, 24 or 26) comes from `.nvmrc`, else `engines.node` in `package.json`, else 24. Bun services run on any runtime image.
- Python (3.13, 3.14 or 3.15, and the free-threaded `3.14t`, `3.15t`) comes from `.python-version`, else `requires-python` in `pyproject.toml`, else 3.14.
- A version outside that matrix falls back to `node:<major>-trixie-slim` or `python:<minor>-slim`.
- The images run as `nonroot` (uid and gid 65532, home `/home/nonroot`). A service that needs root sets the `-root` variant, such as `encoredotdev/runtime:node24-python3.14-root`.
- A custom base image must include the runtime the service needs:

```json
{
  "name": "users",
  "lang": "typescript",
  "build": { "docker": { "base_image": "node:22-bookworm-slim" } }
}
```

## Grouping services into images

`encore.build.toml` at the app root (or the file `--build-config` names):

```toml
[image.api]
services = ["users", "billing"]
```

Services in one group need the same base image. `--group-by-base-image` ignores the file and groups the selected services by base image instead. The image name (`api` here, otherwise the service name) is what `{name}` in `--tag`, `{image}` in `infracfg` and the default service URL use.

## Dependencies

Every build installs dependencies itself, so a fresh checkout builds without a separate install step. Go and Rust compile to binaries; Python installs into the build with its package manager.

TypeScript installs in the directory of the nearest `package.json`, with the package manager in `packageManager`, else the one whose lockfile is there, else npm. With a lockfile it installs exactly what the lockfile records (`npm ci`, `pnpm install --frozen-lockfile`, `yarn install --immutable`, `bun install --frozen-lockfile`) and fails if the lockfile is out of date. In a workspace it installs from the workspace root, only the members being built.

To install another way, set `build.install` (TypeScript only). It runs in the service's directory; `false` installs nothing, for pipelines that already installed packages:

```json
"build": { "install": ["pnpm", "install", "--frozen-lockfile", "--filter", "web..."] }
```

`build.install` applies to Encore's own bundle and to a `build.script`. A `build.cmd` installs what it needs itself.

## Start command

A service whose build is a `build.cmd`, or for TypeScript a `build.script`, has no default start command. Set the top-level `start`, for example `"start": ["node", "dist/server.js"]`.

## Build-time variables

Build commands get what the app's `.env` files set for the service (the app root's, then the service's own), under the environment of the shell running `encore build`, which wins. To add more, pass `--build-env <file>` to `docker`, `oci` or `dist`:

```toml
[all]                 # every service and static frontend
API_URL = "https://api.example.com"

[billing]             # one service's or static frontend's own, over [all]
LOG_LEVEL = "debug"

[web]
"spring.profiles.active" = "prod"
```

- String values only. Quote a name with a dot.
- A static frontend's build gets only the file's values, not the `.env` files.
- Values are plain text: resolve secrets before writing them. A `.env` value that reads a secret (`${secret:Name}`) is left out of builds.
- Names starting with `ENCORE_`, and `PORT`, are dropped with a warning.
- The values stay out of image layers, build caches and the build metadata.

These are for the build only. Runtime variables go in the infra config (`references/infra-config.md`).

## Static frontends

A static frontend (`encore.frontend.json`) is built by `encore build dist` into `dist/frontends/<name>/`, or by `encore build oci --frontends-out <dir>`. `encore build docker` doesn't build them. Host the files on any CDN or static host.

A frontend that calls a gateway needs the gateway's deployed URL at build time, as `ENCORE_GATEWAY_URL_<NAME>` and its bundler-prefixed forms (`encore-frontend`):

```bash
encore build dist --gateway-url-template 'https://{gateway}.example.com' \
  --gateway-url admin=https://admin.example.com
```

`--gateway-url` overrides the template for one gateway and can repeat. CI can set `ENCORE_BUILD_GATEWAY_URL_TEMPLATE` and `ENCORE_BUILD_GATEWAY_URLS` instead. Without either, the variables are unset during the build. `--frontends web,admin` builds a subset; `--no-frontends` (dist only) skips them.

Add each frontend's URL to its `frontends.<name>.origins` in the infra config.

## Rust: optional integrations

`--include` (default: the app's `build.include`, else `all`) chooses which runtime integrations are compiled in: `all`, `none`, or `cloud:aws`, `cloud:gcp`. It only changes Rust builds. A Rust service built without the integration its config uses logs an error and treats those resources as unconfigured.
