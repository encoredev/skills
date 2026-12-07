---
name: encore-observability
description: Logging, metrics and tracing in Encore Cloud SDK apps - structured logs, levels, counters, gauges, histograms, custom spans, what Encore traces on its own, OpenTelemetry interop, and reading telemetry locally and in deployed environments, in TypeScript, Go, Python or Rust. Use to add logs or metrics, fix noisy logs, trace a slow request, or export telemetry.
---

# Logs, metrics and traces

Encore traces every request across services automatically, once each HTTP server is wrapped with the SDK's tracing instrumentation (`encore-service`). The application adds what Encore can't infer: business events in logs, numbers in metrics, and spans around its own expensive code.

Read `references/<lang>.md` for the app's language (`typescript`, `go`, `python`, `rust`). It covers the logger, metric types and the span API.

## What Encore records on its own

Postgres and ClickHouse queries and transactions, Redis commands, object storage operations, calls between services through the SDK, Pub/Sub publishes, and deliveries linked to their publish. Each is a child of the span active when the call was made. Logs written during a request are attached to its trace.

Don't log what the trace already shows: queries, calls, function entry and exit, or every successful step.

## Logs

- Use the SDK's logger (or the language's standard structured logger, where the reference says the SDK integrates with it), not `console.log` or `print`. Encore adds the service, trace id and span id to every line.
- Keep the message constant and put the variables in fields: `log.info("order shipped", { orderId, carrier })`, not an interpolated string.
- Pass the error object itself to `error`/`warn`, so its type and stack survive.
- For event families that will be counted or alerted on, add an `event` field named `<domain>.<past-tense>` (`order.created`, `payment.failed`).
- Use one name and one type per field concept across the app. Prefer enum-like values (`reason: "insufficient_inventory"`).
- Log an error once, at the boundary that decides what to do about it.
- **Levels:** `error` for failures nobody expected (not a rejected login or a 404), `warn` for recovered or degraded states, `info` for low-volume business events, `debug` and `trace` for investigation. `ENCORE_LOG` sets the minimum level (`trace` to `off`). Without it, every level is emitted, including `trace`.
- **Never log** passwords, tokens, API keys, session ids, cookies, authorization headers, secret config values or card details, and avoid logging whole request or response objects. Log ids, not personal data. Encore doesn't redact log fields.

## Metrics

- Types: counter (only increases), up-down counter, gauge (current value) and histogram (distribution), each with a labeled group variant. Declare them at module scope with literal names.
- Options: scope (`service` by default, exported as `<service>.<name>`; `shared` and `global` are exported as `<name>`), a UCUM `unit`, a `description`, histogram `buckets` and `tags`.
- Labels: keep their cardinality low (status, region, plan), never ids or emails.
- Use a counter instead of one log line per event when only the count matters, such as cache hits.
- Other services reference shared or global metrics by name.

## Spans

Wrap a significant section of the app's own code (a CPU-heavy step, a call to an external API through a non-SDK client) in a custom span with the SDK's span API, and add attributes that help a later investigation.

The SDK registers no OpenTelemetry globals. To get spans and metrics from the framework's or a library's OpenTelemetry instrumentation into Encore's traces, pass it Encore's tracer and meter providers.

## Read them

| Where | How |
| --- | --- |
| Locally | `encore logs` (`--errors`, `--svc <name>`, `--since 5m`), `encore trace list`, `encore trace get <id>`, `encore metrics list`, `encore metrics get <service>.<metric> --since 5m`, or `encore dashboard` |
| Deployed | `encore logs --env <env>` streams logs. Traces and metrics are in the Platform Dashboard and the Cloud MCP server (`encore-mcp`). Metrics can be exported to Grafana, Datadog and others from the dashboard. |

## Verify

Run the code path with `encore check`. Then `encore logs --since 1m` shows the new log lines with their fields, `encore metrics get <service>.<metric> --since 5m` shows the metric moving, and the trace in `encore dashboard` shows any custom span in the right place.
