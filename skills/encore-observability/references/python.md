# Observability in Python

```python
from encore import logs, metrics, tracing
```

## Logs

Write structured logs with a message and keyword fields:

```python
from encore import logs


def order_created(order_id: int, total: int) -> None:
    logs.info("order created", order_id=order_id, total=total, currency="SEK")


def charge_failed(customer_id: str) -> None:
    try:
        raise RuntimeError("card declined")
    except RuntimeError:
        logs.exception("payment failed", customer_id=customer_id)   # error level, with traceback
```

- `logs.debug`, `info`, `warning`, `error`, `critical`, `exception`. Every keyword is a field, not a `logging` option.
- Reserved names (`message`, `level`, `time`, `trace_id`, `span_id`, `LogRecord` attributes, ...) are kept under a `raw.` prefix.
- With no handler configured, the helpers write Encore's format to stderr at INFO. Set `logging.getLogger("encore.logs").setLevel(logging.DEBUG)` for debug output.

Route the standard `logging` module (and third-party loggers) through Encore's format once at startup:

```python
import logging

from encore.logs import StructuredLogHandler

logging.basicConfig(level=logging.INFO, handlers=[StructuredLogHandler()])
log = logging.getLogger(__name__)


def created(order_id: int) -> None:
    log.info("order created", extra={"order_id": order_id})
```

`StructuredLogHandler(stream=None, level=logging.NOTSET)` writes one JSON line per record with the current trace and span IDs, and ignores formatters. Encore's runtime logs under `encore.runtime` and follows your configuration.

## Metrics

Declare at module scope, then record synchronously:

```python
from dataclasses import dataclass

from encore import metrics

orders_placed = metrics.Counter("orders_placed", description="Orders placed.")
queue_depth = metrics.Gauge("queue_depth", unit="{job}")
in_flight = metrics.UpDownCounter("requests_in_flight")


@dataclass(frozen=True)
class Route:
    route: str
    status: int


latency = metrics.HistogramGroup[Route](
    "request_duration", unit="s", buckets=[0.01, 0.05, 0.1, 0.5, 1, 5]
)


def record(route: str, status: int, seconds: float) -> None:
    orders_placed.increment()
    in_flight.decrement()
    queue_depth.set(12)
    latency.with_labels(Route(route, status)).record(seconds)
```

- `Counter` (`increment`, `add`), `UpDownCounter` (`increment`, `decrement`, `add`), `Gauge` (`set`), `Histogram` (`record`), and the group forms `CounterGroup`, `UpDownCounterGroup`, `GaugeGroup`, `HistogramGroup`.
- Labels are a frozen dataclass or `TypedDict`, named directly in the subscript. Keys are `snake_case`; values are `str`, `int` or `bool`.
- Name, `unit`, `description`, `buckets`, `scope` and `tags` are literals. Names start with a letter: letters, digits, `_ . - /`.
- A service metric is exported as `<service>.<name>`. `scope="shared"` or `"global"` keeps the plain name; bind one declared elsewhere with `metrics.Counter.named("cache.hits")` or `metrics.CounterGroup[Labels].named(...)`.
- Hand a metric to other code with `orders_placed.ref()`.

For instruments Encore's declarations don't cover (observable gauges, other attribute types), use OpenTelemetry through Encore's provider. These are exported under the exact name and the parser doesn't see them:

```python
from encore.metrics import meter_provider

meter = meter_provider().get_meter("orders")
placed = meter.create_counter("orders_placed_otel", unit="{order}")


def placed_one() -> None:
    placed.add(1, attributes={"outcome": "success"})
```

## Traces

`encore.run` (or `encore.server.asgi.Middleware`) records a server span per request. Add spans around your own work:

```python
from encore import tracing


async def place_order(order_id: int) -> None:
    with tracing.span("place_order", attributes={"order.id": order_id}) as span:
        span.set_attribute("order.items", 3)
        with tracing.span("validate_order"):
            ...
```

Use a plain `with` in async code too. An uncaught exception marks the span failed and propagates. `trace.get_current_span()` returns the request span inside handlers.

OpenTelemetry instrumentation takes Encore's provider; global providers stay untouched unless you opt in:

```python
from encore.tracing import tracer_provider

tracer = tracer_provider().get_tracer(__name__)
```

- Pass the provider to instrumentation: `HTTPXClientInstrumentor().instrument(tracer_provider=tracer_provider())`.
- Opt in globally once, if the app owns OpenTelemetry setup: `opentelemetry.trace.set_tracer_provider(tracer_provider())` and `opentelemetry.metrics.set_meter_provider(meter_provider())`.
- To have FastAPI record its own spans, run `encore.run(app, server_spans=False)` and create the app with `FastAPI(telemetry={"tracer_provider": tracer_provider()})`. Otherwise keep the default: one Encore server span per request.

## Gotchas

- Encore redacts the path and user agent in its own server spans. Third-party request instrumentation records raw URLs, queries and headers; keep the default server spans when relying on redaction.
- Context flows through `asyncio` tasks and `asyncio.to_thread`. For a `threading.Thread` or an executor, run the target with `contextvars.copy_context().run(fn)`, or its logs and spans lose the trace.
- `logs.info(f"order {id}")` buries the ID in the message. Pass it as a field.
- `Gauge.set` and the other recording methods are synchronous: don't `await` them.
