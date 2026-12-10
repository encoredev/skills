---
name: encore-observability
description: Logging, metrics and tracing in Encore Cloud SDK apps - structured logs, levels, counters, gauges, histograms, custom spans, what Encore traces on its own, OpenTelemetry interop, reading telemetry locally and deployed, and exporting it to Datadog, Grafana or any OTLP tool, in TypeScript, Go, Python or Rust. Use to add logs or metrics, fix noisy logs, trace a slow request, or export telemetry.
---

# Logs, metrics and traces

Encore traces every request across services automatically, once each HTTP server is wrapped with the SDK's tracing instrumentation (`encore-service`). The application adds what Encore can't infer: business events in logs, numbers in metrics, and spans around its own expensive code.

Read `references/<lang>.md` for the app's language (`typescript`, `go`, `python`, `rust`). It covers the logger, metric types and the span API.

## What Encore records on its own

Requests through the gateway, Postgres and ClickHouse queries and transactions, Redis commands, object storage operations, calls between services through the SDK, Pub/Sub publishes, and deliveries linked to their publish. Each is a child of the span active when the call was made. Logs written during a request are attached to its trace. Traces use OpenTelemetry and W3C Trace Context, so they join traces from other OpenTelemetry-instrumented systems.

Deployed traces record request and response payloads. Mark sensitive endpoints and fields in the API spec, or on an API Framework endpoint's types, so the gateway redacts them (`encore-api`); `encore run --redact` and `encore test --redact` apply the same redaction locally.

Don't log what the trace already shows: queries, calls, function entry and exit, or every successful step.

## Logs

- Use the SDK's logger (or the language's standard structured logger, where the reference says the SDK integrates with it), not `console.log` or `print`. Encore adds the service, trace id and span id to every line.
- Keep the message constant and put the variables in fields: `log.info("order shipped", { orderId, carrier })`, not an interpolated string.
- For event families that will be counted or alerted on, add an `event` field named `<domain>.<past-tense>` (`order.created`, `payment.failed`).
- `ENCORE_LOG` sets the minimum level (`trace` to `off`). Without it, every level is emitted, including `trace`.
- Encore doesn't redact log fields: never log tokens, keys, cookies, authorization headers, secret config values or personal data.

## Metrics

- Types: counter (only increases), up-down counter, gauge (current value) and histogram (distribution), each with a labeled group variant. Declare them at module scope with literal names.
- Options: scope (`service` by default, exported as `<service>.<name>`; `shared` and `global` are exported as `<name>`), a UCUM `unit`, a `description`, histogram `buckets` and `tags`.
- Labels: keep their cardinality low (status, region, plan), never ids or emails.
- Use a counter instead of one log line per event when only the count matters, such as cache hits.
- Other services reference shared or global metrics by name.

## Spans

Wrap a significant section of the app's own code (a CPU-heavy step, a call to an external API through a non-SDK client) in a custom span with the SDK's span API, and add attributes that help a later investigation.

The SDK's `run` and `start` register Encore's tracer provider and propagator as the OpenTelemetry globals (TypeScript also its context manager). An app's own, registered first, is kept, except in Rust, which replaces it: register yours after `start`. Then the OpenTelemetry API and instrumentation libraries record into Encore's traces with no setup. The meter provider is never global: pass Encore's to metrics instrumentation.

## Read them

| Where | How |
| --- | --- |
| Locally | `encore logs`, `encore trace`, `encore metrics`, or `encore dashboard` (`encore-run`, "Inspect") |
| Deployed | `encore logs --env <env>` streams logs. Traces and metrics are in the Platform Dashboard and the Encore MCP server's Platform tools (`encore-mcp`). |
| Self-hosted | Wherever the infra config's OTLP destinations point (`encore-self-host`) |

## Export and sampling on the Encore Platform

These are the person's settings in the Platform Dashboard. The app needs no exporter code.

- **Export:** add a destination once per app under **Settings → Integrations → OpenTelemetry**: Datadog, Grafana, ClickHouse Observability, Dash0, Axiom, or **Custom OTLP** (HTTP or gRPC, for Honeycomb, New Relic or a collector), or the cloud's own (CloudWatch and X-Ray, or Cloud Monitoring, Logging and Trace). Then, per environment, **Configuration → Observability** picks which signals (traces, logs, metrics) go to each destination. It applies on the next deploy. Datadog needs **Delta** metrics temporality. Per-provider steps: https://encore.dev/docs/platform/integrations/opentelemetry
- **Sampling and budgets** (**Settings → Telemetry**): head sampling decides which traces are recorded, per environment and endpoint, and applies to exports too. Tail sampling decides which recorded traces Encore stores (a random share, every error, everything slower than a threshold). Daily and monthly ingestion budgets stop ingestion when reached. Tail sampling and budgets don't affect exports. Details: https://encore.dev/docs/platform/observability/tracing

## Verify

Run the code path with `encore check`. Then `encore logs --since 1m` shows the new log lines with their fields, `encore metrics get <service>.<metric> --since 5m` shows the metric moving, and the trace in `encore dashboard` shows any custom span in the right place.
