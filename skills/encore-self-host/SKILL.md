---
name: encore-self-host
description: Self-host an Encore Cloud SDK app without the Encore Platform - build Docker or OCI images with `encore build`, generate and fill the infra config (databases, ClickHouse, Pub/Sub, Redis, buckets, secrets, env vars, OTLP), run the containers, apply migrations and trigger cron jobs. Use for Kubernetes, Compose, ECS or any self-hosted deploy and its CI.
---

# Self-host

Self-hosting runs the app on infrastructure the person operates, with no Encore Platform involved. Encore builds the images and a starter config; everything else is theirs: the databases and brokers, the config values, migrations, cron scheduling, secrets and telemetry.

To have Encore deploy into the person's own AWS or GCP account instead, use `encore-deploy`.

## 1. Build

```bash
encore test
encore build docker --tag my-app-{name}:latest --metadata-out ./build-meta
```

- One image per service by default, named after the service. `{name}` in `--tag` keeps tags unique. `encore.build.toml` or `--group-by-base-image` puts several services in one image, named after the group.
- `--push` pushes to the registry in the tag. `--native` assembles images without `docker buildx` (no Docker needed). `--platform linux/amd64` sets the target. `--services 'users | billing'` builds a subset.
- `encore build oci --output dist/images` writes OCI layouts instead. `encore build dist --output dist` writes release folders and static frontends without images.
- `--metadata-out` is what the next step and the migrations read. Keep it with the release.
- Images contain no environment configuration, so one image serves every environment.

Base images, dependency installs, build-time variables (`--build-env`), start commands and static frontends with gateway URLs: read `references/build.md`.

## 2. Generate the infra config

```bash
encore build infracfg ./build-meta --output 'infra.{image}.json' --env-type production
```

It writes one config per image, with the hosted services and gateways, each gateway's routes, service discovery, inter-container auth, config values resolved for `--env-type`/`--env`, and each service's variables from the `.env` files.

- `--service-url` (default `http://{image}:8080`) is how containers reach each other. The default fits Compose and Kubernetes services named after the images.
- Calls between containers are signed with the key in `ENCORE_SERVICE_AUTH_KEY` (`--auth-key-env` renames it). Give every container the same value, such as `openssl rand -base64 32`. `--unsigned` uses `noop` auth for a private network.
- A gateway without code of its own is hosted in every image, so every container can take public traffic. A gateway with code runs in its service's image.
- Pass several metadata directories to configure images from separate builds together.

## 3. Fill it in

The generated config has no databases, Redis, Pub/Sub, buckets or secrets. Add an entry for every resource the app declares; `encore debug meta --format json` lists them. Read `references/infra-config.md` for each section's fields and examples.

| Resource | Section |
| --- | --- |
| PostgreSQL | `sql_servers` |
| ClickHouse | `clickhouse_servers` |
| Pub/Sub | `pubsub`: `gcp_pubsub`, `aws_sns_sqs` or `nsq` |
| Redis | `redis` |
| Buckets | `object_storage`: `s3` (and S3-compatible) or `gcs` |
| Secrets | `secrets` |
| Runtime env vars | `services.<name>.env` |
| Traces, logs, metrics | `tracing`, `logs`, `metrics` destinations (OTLP) |
| Public URLs | `gateways.<name>.origins`, `frontends.<name>.origins` |

- Write credentials as `{"$env": "NAME"}` and inject them from the platform's secret store. Commit only the config without secret values.
- Replace the placeholder origins (`https://<gateway>.example.com`) with the real URLs. Requests are routed to a gateway by their host; a host no origin matches gets `421` unless a gateway lists `"*"` after its URL.
- Nothing is exported until `tracing`, `logs` and `metrics` have `destinations`. Logs always go to the container's output.

## 4. Run the containers

```bash
docker run -e ENCORE_INFRA_CONFIG_PATH=/etc/encore/infra.config.json \
  -v ./infra.api.json:/etc/encore/infra.config.json:ro \
  -e ENCORE_SERVICE_AUTH_KEY="$KEY" -e DB_PASSWORD="$DB_PASSWORD" \
  -e PORT=8080 -p 8080:8080 my-app-api:latest
```

- Each container reads its image's config from `ENCORE_INFRA_CONFIG_PATH`, plus every variable its `$env` references name.
- It listens on `ENCORE_LISTEN_ADDR`, else `PORT`, else 8080.
- `GET /__encore/healthz` answers `200` once every service in the container is up and `503` otherwise, including while draining. Use it as the readiness probe.

Compose and Kubernetes manifests, with a migration job and cron triggers: read `references/run.md`.

## 5. Apply migrations

The images don't run migrations. Apply them before starting a new image. `--metadata-out` copies each PostgreSQL database's migrations to `build-meta/migrations/<database>/` and each ClickHouse database's to `build-meta/clickhouse_migrations/<database>/`, with Encore's file names, which golang-migrate reads. Both record versions in `schema_migrations`.

```bash
migrate -path build-meta/migrations/orders \
  -database "postgres://orders:$DB_PASSWORD@db.internal:5432/orders?sslmode=require" up
```

Done when `migrate ... version` prints the highest migration number, not `dirty`.

## 6. Trigger cron jobs

Nothing schedules cron jobs when self-hosted. Send a `POST` to each job's path on the job's schedule from your own scheduler (Kubernetes CronJob, system cron). `encore debug meta --format json` lists each job's path and schedule.

- **Path exposed on a gateway:** `POST https://<gateway URL><path>`. Encore doesn't authenticate it, so check a shared secret in the handler. This works with the default config.
- **Path not exposed** (the usual case): a container takes it only as a call from another container, with `x-encore-service: <service>`. Under the default signed config an unsigned call is refused (`401`), and under `--unsigned` a container that hosts a gateway treats it as public (`404`). To trigger it from a private network, run a container for the service whose config has `--unsigned` auth and no `hosted_gateways`, and send `POST http://<its host>:8080<path>` with that header. Anything that reaches that container can then call every endpoint of its services.
- Only the Encore Platform sends the cron execution headers, so deduplicate on something else, such as the scheduled time.

## CI

Install the Encore CLI (`encore-install`), then run `encore test`, `encore build docker --push --metadata-out ./build-meta` and `encore build infracfg`. Store the image tags, the metadata and the configs with the release, then migrate and roll out. Read `references/ci.md` for a GitHub Actions workflow.

## Verify

```bash
curl -fsS http://localhost:8080/__encore/healthz        # 200, every service "true"
curl -i http://localhost:8080/<an exposed route>         # as under encore run; add -H 'Host: <origin host>' with several gateways
docker logs <container> 2>&1 | grep -E '"level":"(error|warn)"'   # no config errors
```

Done when each container's healthz is `200`, an exposed route answers as it does under `encore run`, a call that crosses containers succeeds, and each cron path answers when the scheduler's request is sent by hand.
