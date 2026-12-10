# The infra config

A JSON file following `https://encore.dev/schemas/v2/infra.schema.json`, which `encore build infracfg` names in `$schema`, so an editor validates it. Each resource is keyed by the name it has in code. Configure every resource the app declares.

## Values: text, `$env` and secrets

Any credential field takes a string or `{"$env": "NAME"}`, read from the container's environment at startup. Prefer `$env` for every secret and keep the file free of secret values.

## What `infracfg` writes

- `metadata`: `env_name` (from `--env`), `env_type` (`production`, `development`, or `ephemeral` for `--env-type preview`) and an empty `app_id`, which the SDK's metadata API returns. `cloud` is optional (`aws`, `gcp`, `azure`).
- `hosted_services`, `hosted_workers` (`<service>.<worker>`), `hosted_gateways`, `gateways` with their `routes`, `services.<name>.routes`: leave these as generated.
- `service_discovery`: each service's `base_url` and `auth`.
- `auth`: how this container verifies calls from other containers: `[{"type": "key", "id": 1, "key": {"$env": "ENCORE_SERVICE_AUTH_KEY"}}]`, or `[{"type": "noop"}]` with `--unsigned`.
- `app_configs`: typed config values for the environment (`encore-config`). Fields that read secrets are left out; services load those at runtime.
- `graceful_shutdown.total` when a worker's shutdown timeout needs longer than the default.

## Gateways, frontends and CORS

```json
"gateways": { "api": { "origins": ["https://api.example.com", "*"], "routes": [...] } },
"frontends": { "web": { "origins": ["https://example.com"] } },
"cors": { "allow_origins_with_credentials": ["https://example.com"] }
```

- The first origin is the gateway's URL (what the metadata APIs return). More origins may be patterns (`https://*.example.com`).
- A request's host (`x-forwarded-host`, else `Host`) picks the gateway. `"*"` after the first origin makes that gateway the catch-all; `infracfg` adds it only when the app has one gateway.
- Top-level `cors` applies to gateways without their own `cors`. `allow_origins_with_credentials` refuses `"*"`.
- `gateways.<name>.csrf` and `gateways.<name>.paths` override what the app declares for that gateway (`encore-gateway`), for example `"csrf": { "trusted_origins": ["https://example.com"] }`.

## PostgreSQL

```json
"sql_servers": [{
  "host": "db.internal:5432",
  "tls_config": { "ca": "-----BEGIN CERTIFICATE-----\n..." },
  "databases": {
    "orders": {
      "name": "orders_prod",
      "username": "orders",
      "password": { "$env": "ORDERS_DB_PASSWORD" },
      "max_connections": 20,
      "min_connections": 2
    }
  }
}]
```

- Exactly one entry per database the app declares, on any number of servers. `name` defaults to the name in code.
- `host` is `host[:port]`, without a scheme.
- Without `tls_config`, TLS is tried first and falls back to plain. Setting `ca` requires TLS. `client_cert` (`cert`, `key`), `disabled`, `disable_tls_hostname_verification` and `disable_ca_validation` are also accepted, on the server or per database (`client_cert`).
- On Cloud SQL, `"auth_method": "gcp_iam"` logs in with the Google Cloud identity the container runs as, instead of a password. `username` is that identity's IAM database user (a service account's email without `.gserviceaccount.com`), `password` is left out, and the server must use TLS.

## ClickHouse

```json
"clickhouse_servers": [{
  "url": "https://clickhouse.internal:8443",
  "databases": {
    "events": {
      "name": "events",
      "admin_user": { "username": "admin", "password": { "$env": "CH_ADMIN_PASSWORD" } },
      "write_user": { "username": "writer", "password": { "$env": "CH_WRITE_PASSWORD" } },
      "read_user":  { "username": "reader", "password": { "$env": "CH_READ_PASSWORD" } }
    }
  }
}]
```

The server is reached over its HTTP interface (`http://` or `https://`). The write user defaults to the admin user, the read user to the write user. `service_roles` maps a service to the ClickHouse role its requests act as; grant the users those roles.

## Redis

```json
"redis": {
  "cache": {
    "host": "redis.internal:6379",
    "database_index": 0,
    "auth": { "type": "acl", "username": "app", "password": { "$env": "REDIS_PASSWORD" } },
    "key_prefix": "prod:",
    "tls_config": { "disabled": true }
  }
}
```

- `auth` is `acl` (`username`, `password`) or `auth_string` (`auth_string`).
- Without `tls_config`, TLS is required. Set `"disabled": true` for a server without TLS.
- `in_memory: true` runs an in-memory Redis instead of connecting to a server.

## Pub/Sub

Keys under `topics` and `subscriptions` are the names in code.

```json
"pubsub": [{
  "type": "aws_sns_sqs",
  "topics": {
    "order-created": {
      "arn": "arn:aws:sns:us-east-1:123456789012:order-created",
      "subscriptions": {
        "send-receipt": { "url": "https://sqs.us-east-1.amazonaws.com/123456789012/send-receipt" }
      }
    }
  }
}]
```

```json
"pubsub": [{
  "type": "gcp_pubsub",
  "project_id": "my-project",
  "topics": {
    "order-created": {
      "name": "order-created",
      "subscriptions": { "send-receipt": { "name": "send-receipt" } }
    }
  }
}]
```

```json
"pubsub": [{
  "type": "nsq",
  "hosts": ["nsqd-1.internal:4150", "nsqd-2.internal:4150"],
  "topics": {
    "order-created": { "name": "order-created", "subscriptions": { "send-receipt": { "name": "send-receipt" } } }
  }
}]
```

- NSQ `hosts` is one address or a list. An address is an nsqd's `host:port`, or an nsqlookupd's `http://host:port`, which stands for every nsqd it knows. A topic publishes to any connected nsqd, and a subscription receives from all of them.
- Create the topics, subscriptions and queues yourself, with the delivery settings the code declares (`encore-pubsub`). AWS needs each SQS queue subscribed to its SNS topic.
- GCP push subscriptions take `push_config` with `id`, `service_account` and `jwt_audience`, all required. The push path is `/__encore/pubsub/push/<id>`.
- The AWS and GCP providers take no credentials in the config: they use the workload's default credential chain (instance role, workload identity, environment variables).

## Buckets

```json
"object_storage": [{
  "type": "s3",
  "region": "auto",
  "endpoint": "https://<account>.r2.cloudflarestorage.com",
  "access_key_id": "AKIAEXAMPLE",
  "secret_access_key": { "$env": "BUCKET_SECRET_ACCESS_KEY" },
  "buckets": {
    "avatars": { "name": "prod-avatars", "key_prefix": "app/", "public_base_url": "https://cdn.example.com" }
  }
}]
```

- `s3` requires `region`. Leave out `endpoint` and the keys for AWS S3 with the default credential chain; set them for an S3-compatible store (R2, MinIO). `access_key_id` is plain text only; `secret_access_key` takes `$env`.
- `"force_path_style": true` addresses buckets by path (`http://minio:9000/<bucket>`) instead of by host name. Set it for MinIO and other S3-compatible servers whose endpoint is a host name, such as a Compose service's.
- `gcs` takes `buckets` and an optional `endpoint`.
- `public_base_url` is required for a public bucket. Public URLs are that URL plus the object key, without `key_prefix`.

## Secrets

```json
"secrets": { "StripeKey": { "$env": "STRIPE_KEY" }, "SlackToken": "literal-value" }
```

Or all at once from one variable holding a JSON object of name to value:

```json
"secrets": { "$env": "APP_SECRETS_JSON" }
```

Every secret the app declares needs a value (`encore-secret`). Secrets from the config are given to every service. A `${secret:Name}` in a service's `env` needs the map form: with the single `$env` form the container refuses to start.

## Runtime environment variables

```json
"services": {
  "billing": {
    "env": {
      "LOG_LEVEL": "info",
      "DATABASE_URL": "postgres://app:${secret:DbPassword}@db.internal/app",
      "STRIPE_ACCOUNT": { "$env": "STRIPE_ACCOUNT" }
    }
  }
}
```

- `infracfg` fills `env` from the `.env` files: the app root's, then the service's own. Edit it per environment.
- A value is text, `{"$env": "NAME"}`, or text with `${secret:Name}`, replaced by that entry of `secrets`. Write `\${secret:` for the literal text.
- Variables reach only that service's processes (main process, gateway program, workers), over the container's own environment.
- Names starting with `ENCORE_`, and `PORT`, are refused.

## Telemetry (OTLP)

```json
"tracing": {
  "destinations": [{ "type": "otlp_grpc", "endpoint": "https://otel.example.com:4317",
                     "headers": { "authorization": { "$env": "OTLP_TOKEN" } } }],
  "sampling": { "ratio": 0.1, "rules": [{ "service": "payments", "ratio": 1.0 }] }
},
"logs":    { "destinations": [{ "type": "otlp_http", "endpoint": "https://otel.example.com" }] },
"metrics": { "destinations": [{ "type": "otlp_http", "endpoint": "https://otel.example.com",
                                "temporality": "cumulative", "export_interval": 60 }] }
```

- `type` is `otlp_http` (protobuf; `/v1/traces`, `/v1/logs` or `/v1/metrics` is appended when the endpoint has no path) or `otlp_grpc`.
- Credentials: `headers` (text or `$env`), `public_headers` (literal, non-secret), or `auth`: `{"type": "header", "name": ..., "value": ...}`, `{"type": "aws_sigv4", "region": ..., "service": "xray" | "logs" | "monitoring" | "aps"}` (HTTP only) or `{"type": "google_access_token"}`. `auth` requires an `https://` endpoint.
- Without destinations nothing is exported; trace context still propagates, and logs still go to the container's output.
- `tracing.sampling.ratio` defaults to 1. Rules match a `service`, `service` + `endpoint`, `topic`, or `topic` + `subscription`; the most specific wins.
- `tracing.redacted_headers` adds headers to redact; `tracing.capture_cache_keys` (default false) records Redis keys on spans.

## Other fields

- `graceful_shutdown`: `total`, `shutdown_hooks` and `handlers`, in seconds.
- `log_config`: the log level, `trace` when empty.
