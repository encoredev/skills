# Self-host without Encore Cloud

Build images and an infrastructure config, then run them on any container platform.

## Build

```bash
encore build docker --tag my-app-{name}:latest --metadata-out ./build-meta
encore build infracfg ./build-meta --output 'infra.{image}.json' --env-type production
```

- One image per service by default. `{name}` in `--tag` keeps the tags unique. `--push` pushes to the registry in the tag. `--native` builds without Docker. `--platform linux/arm64` sets the architecture. `--services 'users | billing'` builds a subset.
- Default base images: distroless for Go and Rust, `node:<major>-trixie-slim` for TypeScript (from `engines` or `.nvmrc`), and `python:<minor>-slim` for Python (from `.python-version` or `pyproject.toml`). To override one, set `build.docker.base_image` in `encore.service.json`.
- To group services into one image, add `encore.build.toml` at the app root (`[image.api]` with `services = ["users", "billing"]`), or pass `--group-by-base-image`. Services in a group need the same base image.
- A service whose build is a custom command has no default start command. Set the top-level `start` in `encore.service.json`, for example `"start": ["node", "dist/server.js"]`.
- `encore build oci --output dist/images` writes OCI layouts, and `encore build dist --output dist` writes release folders without images.

Images contain no environment configuration. Each container reads the infra config (databases, Redis, Pub/Sub, buckets, secrets, service URLs and OTLP destinations) that `infracfg` generates as a skeleton. Fill in the resource connection details by hand. `encore build infracfg --help` lists the service URL template and the signing key for calls between containers.

## What the images don't do

- **Migrations:** apply them before starting a new image. `--metadata-out` copies each database's migrations to `migrations/<database>/`, named the way golang-migrate expects.
- **Cron jobs:** send a `POST` to each job's path, on the service that declares it, from your own scheduler (Kubernetes CronJob, system cron). Self-hosted, Encore doesn't authenticate these requests, so protect the path if it can be reached from outside.

## CI

Run `encore test`, then the two build commands. Store the image tags and the generated infra config with the release.
