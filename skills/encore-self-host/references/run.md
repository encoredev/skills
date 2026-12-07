# Running on Compose or Kubernetes

Name each Compose service or Kubernetes Service after its image, so the default service URL (`http://{image}:8080`) resolves. With a different naming scheme, regenerate the configs with `--service-url`, such as `http://my-app-{image}.prod.svc.cluster.local:8080`.

Every container needs:

- `ENCORE_INFRA_CONFIG_PATH` pointing at its image's config, mounted read-only.
- `ENCORE_SERVICE_AUTH_KEY`, the same in every container, unless the configs use `--unsigned`.
- Every variable the config's `$env` references name.
- Its port published, and `GET /__encore/healthz` as its readiness check.

## Docker Compose

```yaml
services:
  db:
    image: postgres:17
    environment:
      POSTGRES_USER: orders
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: orders
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "orders"]
      interval: 2s

  migrate:
    image: migrate/migrate
    volumes: ["./build-meta/migrations/orders:/migrations:ro"]
    command: ["-path", "/migrations", "-database",
              "postgres://orders:${DB_PASSWORD}@db:5432/orders?sslmode=disable", "up"]
    depends_on: { db: { condition: service_healthy } }

  orders:                       # the image name, so http://orders:8080 resolves
    image: my-app-orders:latest
    environment:
      ENCORE_INFRA_CONFIG_PATH: /etc/encore/infra.config.json
      ENCORE_SERVICE_AUTH_KEY: ${SERVICE_AUTH_KEY}
      DB_PASSWORD: ${DB_PASSWORD}
    volumes: ["./infra.orders.json:/etc/encore/infra.config.json:ro"]
    ports: ["8080:8080"]
    depends_on: { migrate: { condition: service_completed_successfully } }
```

With `"host": "db:5432"` and `"tls_config": {"disabled": true}` in `sql_servers` for the local Postgres.

## Kubernetes

Keep each config in a ConfigMap (or a Secret, if it holds secret values) and the `$env` values in a Secret:

```bash
kubectl create configmap orders-infra --from-file=infra.config.json=infra.orders.json
kubectl create secret generic orders-env --from-literal=ENCORE_SERVICE_AUTH_KEY="$KEY" \
  --from-literal=DB_PASSWORD="$DB_PASSWORD"
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: orders }
spec:
  selector: { matchLabels: { app: orders } }
  template:
    metadata: { labels: { app: orders } }
    spec:
      containers:
        - name: orders
          image: registry.example.com/my-app-orders:1.4.0
          ports: [{ containerPort: 8080 }]
          env: [{ name: ENCORE_INFRA_CONFIG_PATH, value: /etc/encore/infra.config.json }]
          envFrom: [{ secretRef: { name: orders-env } }]
          readinessProbe: { httpGet: { path: /__encore/healthz, port: 8080 } }
          volumeMounts: [{ name: infra, mountPath: /etc/encore, readOnly: true }]
      volumes: [{ name: infra, configMap: { name: orders-infra } }]
---
apiVersion: v1
kind: Service
metadata: { name: orders }        # the image name
spec:
  selector: { app: orders }
  ports: [{ port: 8080, targetPort: 8080 }]
```

Route public traffic (Ingress, load balancer) to the containers that host the gateway, with the hosts listed in its `origins`.

## Migrations as a Job

Run a Job before each rollout, with the release's `build-meta/migrations/<database>/` baked into a small image or mounted from a ConfigMap:

```yaml
apiVersion: batch/v1
kind: Job
metadata: { name: orders-migrate-1-4-0 }
spec:
  backoffLimit: 0
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: migrate
          image: migrate/migrate
          args: ["-path", "/migrations", "-database", "$(DATABASE_URL)", "up"]
          env: [{ name: DATABASE_URL, valueFrom: { secretKeyRef: { name: orders-db, key: url } } }]
          volumeMounts: [{ name: migrations, mountPath: /migrations }]
      volumes: [{ name: migrations, configMap: { name: orders-migrations-1-4-0 } }]
```

- Roll out only after the Job succeeds. A failed migration leaves the version `dirty`: fix the cause, then `migrate ... force <version>` and run it again.
- ClickHouse migrations are in `build-meta/clickhouse_migrations/<database>/`. Apply them with golang-migrate's ClickHouse driver and `x-multi-statement=true`, since a file may hold several statements. They can't roll back, so write `IF NOT EXISTS`.
- Migrations written for an ORM's own tool (Prisma, Django) are applied with that tool, not golang-migrate.

## Cron jobs as CronJobs

`encore debug meta --format json` lists each job's path and schedule. A job's `every` runs from midnight UTC, so `every: 6h` is `0 */6 * * *`.

For a path exposed on a gateway, protected by a shared secret the handler checks:

```yaml
apiVersion: batch/v1
kind: CronJob
metadata: { name: cleanup-sessions }
spec:
  schedule: "0 */6 * * *"
  timeZone: Etc/UTC
  concurrencyPolicy: Forbid
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: trigger
              image: curlimages/curl
              args: ["-fsS", "-X", "POST", "-H", "x-cron-token: $(CRON_TOKEN)",
                     "https://api.example.com/internal/cleanup-sessions"]
              env: [{ name: CRON_TOKEN, valueFrom: { secretKeyRef: { name: cron, key: token } } }]
```

For an unexposed path, send it inside the cluster to a Deployment of the service whose config has `"auth": [{"type": "noop"}]` (`--unsigned`) and no `hosted_gateways`, with `-H "x-encore-service: <service>"` and `http://<that Service>:8080<path>`. Restrict who can reach that Deployment with a NetworkPolicy.

`-f` makes the Job fail on a non-`2xx` answer, so Kubernetes retries it.
