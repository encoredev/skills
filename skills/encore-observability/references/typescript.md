# Logs, metrics and traces in TypeScript

## Logging

```ts
import log from "@encore.dev/sdk/log";

log.info("order created", { orderId, customerId, totalMinorUnits: 14900 });
log.warn("serving cached exchange rate", { currencyPair: "EUR_SEK", cacheAgeSeconds });

try {
  await chargeCustomer(customerId, amount);
} catch (err) {
  log.error(err, "payment authorization failed", { customerId, amount }); // error first
  throw err;
}
```

- Levels: `trace`, `debug`, `info`, `warn`, `error`, `fatal`. `warn`, `error` and `fatal` take an error as the first argument; pass the error object, not `String(err)`, to keep its type and stack.
- Message first, then one object of fields. Keep the message constant and put variable data in fields.
- Field values: `string | number | boolean | null | undefined`, nested objects and arrays.
- The default export and the named functions (`import { info } from "@encore.dev/sdk/log"`) log the same way.

Contextual loggers:

```ts
import log, { LogLevel } from "@encore.dev/sdk/log";

const importLog = log.with({ importId });         // fields on every line
const billingLog = log.withName("billing");       // adds logger: "billing"
const quiet = log.withLevel(LogLevel.Warn);       // per-logger minimum level
```

`ENCORE_LOG` (`trace` … `fatal`, or `off`) sets the minimum level; without it every level is emitted. Encore adds the service, trace ID and span ID itself.

Use the SDK logger instead of `console.log`. Console output arrives as unparsed text without trace IDs.

## Metrics

```ts
import { Counter, CounterGroup, Gauge, Histogram, UpDownCounter } from "@encore.dev/sdk/metrics";

/** Bytes read from uploads. */
export const bytesProcessed = new Counter("bytes_processed", { unit: "By" });
export const activeConnections = new UpDownCounter("active_connections");
export const queueDepth = new Gauge("queue_depth");
export const checkoutLatency = new Histogram("checkout_latency", {
  unit: "ms",
  buckets: [10, 50, 100, 500, 1000], // omit for OpenTelemetry defaults
});

bytesProcessed.add(data.length); // increment() adds 1; negative values are ignored
activeConnections.increment();   // decrement(), add(n) with either sign
queueDepth.set(jobs.length);
checkoutLatency.record(elapsedMs);
```

Labels use the `…Group` classes with a labels interface whose fields are `string`, `number` (floored) or `boolean`:

```ts
interface Outcome { success: boolean; jobType: string }

export const jobsProcessed = new CounterGroup<Outcome>("jobs_processed");
jobsProcessed.with({ success: true, jobType: "email" }).increment();
```

`UpDownCounterGroup`, `GaugeGroup` and `HistogramGroup` work the same way. camelCase label names export as snake_case.

Options: `scope` (`"service"` default, exported as `<service>.<name>`; `"shared"` or `"global"`, exported as `<name>`), `unit` (UCUM), `description` (or a JSDoc comment), `tags`, and `buckets` for histograms. Record to a shared or global metric declared elsewhere with `Counter.named("greetings_served")` (or `CounterGroup.named<L>(...)` with the same labels).

To pass a metric to a helper, pass `metric.ref()`.

Recording is synchronous; there is nothing to await. Keep label cardinality to tens or hundreds of combinations: never put user IDs, order IDs or free text in labels.

## Tracing

Database, Redis, bucket, Pub/Sub and `@encore.dev/sdk/services` calls are traced automatically. Incoming requests join the trace when the app is served with `run(app)`, or through `instrumentHTTP` on your own server (see `encore-service`).

Custom spans:

```ts
import { span } from "@encore.dev/sdk/tracing";

export async function loadOrder(orderId: string) {
  return span("load order", { attributes: { "order.id": orderId } }, async (current) => {
    const row = await db.queryRow<{ status: string }>`SELECT status FROM orders WHERE id = ${orderId}`;
    if (row) current.setAttribute("order.status", row.status);
    return row;
  });
}
```

`span()` ends the span when the callback returns or its promise settles; don't call `current.end()`. A throw or rejection records the exception and sets status `ERROR`, then rethrows. Keep span names bounded; put IDs in attributes.

## OpenTelemetry libraries

`run()` and `start()` register Encore's tracer provider, propagator and context manager as the OpenTelemetry globals, so instrumentation libraries record into Encore's traces with no setup. Each is registered only where the app registered none: to keep your own OpenTelemetry setup, register it before `run`/`start`, or pass `{ tracing: false }`.

The meter provider is never registered globally. Hand it to metrics libraries, or register it yourself:

```ts
import { metrics } from "@opentelemetry/api";
import { meterProvider } from "@encore.dev/sdk";

metrics.setGlobalMeterProvider(meterProvider());

const gauge = meterProvider().getMeter("billing").createObservableGauge("billing.queue_depth");
gauge.addCallback((result) => result.observe(currentDepth()));
```

`tracerProvider` is also exported from `@encore.dev/sdk/tracing`, and `meterProvider` from `@encore.dev/sdk/metrics`. `@opentelemetry/api` is a peer dependency: install it when you import it.

## Gotchas

- Context follows `await`, timers and callbacks once the request entered through `run(app)` or `instrumentHTTP`. Work started outside a request (module load, a worker loop) has no parent span; wrap it in `span()`.
- Log fields are written unredacted. Never log tokens, passwords, secrets, or whole request objects.
- Log an error once, at the layer that decides what to do about it.
