# Pub/Sub in Python

```python
from encore import pubsub
from pydantic import BaseModel   # optional: for validated payloads
```

## Declare a topic

```python
# orders/events.py
from encore import pubsub
from pydantic import BaseModel


class OrderPlaced(BaseModel):
    order_id: int
    total: int


orders = pubsub.Topic[OrderPlaced]("order-placed")
cart_events = pubsub.OrderedTopic[pubsub.JSON]("cart-events")
```

- `Topic(name, *, exactly_once=False, tags=None)`. The name is a string literal.
- `OrderedTopic` delivers messages with the same ordering key in publish order.
- Reference a topic declared by another service, in any language: `orders = pubsub.Topic.named("order-placed")` (or `OrderedTopic.named`), at module scope.

## Publish

```python
async def place(order_id: int, total: int) -> str:
    return await orders.publish(OrderPlaced(order_id=order_id, total=total))


async def place_with_attrs(order: OrderPlaced) -> str:
    return await orders.publish(order, attributes={"region": "eu"})


async def checkout(cart_id: int) -> None:
    await cart_events.publish({"event": "checkout"}, ordering_key=str(cart_id))
```

- A payload is a top-level Pydantic v2 model, a JSON value or `bytes`. Dataclasses and models nested in dicts raise `TypeError`.
- `publish` returns the message ID. On an `OrderedTopic`, `ordering_key` is required.
- `publish_batch([pubsub.BatchMessage(data, attributes=...), ...])` sends up to `pubsub.MAX_BATCH_SIZE` (1000) and returns IDs in order. Partial failure raises `pubsub.PublishBatchError` with `.results`. Ordered topics take `pubsub.OrderedBatchMessage(data, ordering_key)`.

To let a helper publish, pass a reference, not the topic:

```python
async def notify(publisher: pubsub.Publisher[OrderPlaced], order: OrderPlaced) -> None:
    await publisher.publish(order)


async def handle(order: OrderPlaced) -> None:
    await notify(orders.ref(pubsub.Publisher), order)
```

Use `pubsub.OrderedPublisher` for an ordered topic.

## Subscribe

```python
# orders/subscriptions.py
from encore import pubsub

from events import OrderPlaced, orders


async def send_receipt(message: pubsub.Message[OrderPlaced]) -> None:
    order = message.data                 # a validated OrderPlaced
    if message.delivery_attempt > 1:
        ...                              # retried: keep the handler idempotent


send_receipts = pubsub.Subscription[OrderPlaced](
    orders,
    "send-receipt",
    handler=send_receipt,
    ack_deadline="60s",
    max_attempts=10,
    max_concurrency=20,
    filter='attrs.region == "eu"',
)
```

- Assign the subscription to a module-level variable, and import its module from the entry point. `encore.run` (or `await encore.start()`) starts every subscription imported by then. Encore logs a warning for a declared subscription with no running handler.
- `handler=` takes the async function itself, not a call.
- The type argument picks the decoder: a Pydantic model is validated with `model_validate_json`; `Subscription[pubsub.JSON]` or a bare `Subscription` gives plain `json.loads` values; `Subscription[bytes]` gives raw bytes. The handler's annotation does not select the decoder.
- A decode failure or a raised exception counts as a failed delivery and is retried.
- `Message` has `data`, `raw_data`, `attributes`, `id`, `delivery_attempt`, `publish_time` and `ordering_key`.

Options, all keyword-only and literal: `ack_deadline`, `message_retention`, `min_backoff`, `max_backoff` (duration strings such as `"30s"`, `"5m"`), `max_attempts` (1-100, counting the first delivery), `max_concurrency`, `filter`, `worker`, `tags`.

Filters are CEL over `attrs.<name>`, with `==`, `!=`, `in [...]`, `.startsWith(...)`, `has(attrs.name)` or `"name" in attrs`, `&&`, `||`, `!`:

```python
filter='attrs.region in ["eu-west-1", "eu-north-1"] && !attrs.kind.startsWith("test-")'
```

## Sensitive payload fields

Mark fields Encore should redact in traces with `encore.Sensitive` on the topic's payload type:

```python
from typing import Annotated

from encore import Sensitive, pubsub
from pydantic import BaseModel


class Signup(BaseModel):
    email: Annotated[str, Sensitive()]
    plan: str


signups = pubsub.Topic[Signup]("signups")
```

## Request Context on messages

A `reqctx.Field` declared with `pubsub=True` travels on messages published while it is set, and `field.get()` returns it inside the handler.

## Gotchas

- Declare topics with their type argument (`Topic[OrderPlaced]`) so `encore.testing.published()` decodes the same way the subscription does.
- Unions of models, models nested in plain JSON containers, string forward references and dataclasses are not supported payload types. Wrap them in one top-level model, or use `Subscription[bytes]` and decode yourself.
- `max_attempts` replaces `max_retries` and `pubsub.NO_RETRIES` / `INFINITE_RETRIES`: `max_retries=4` is `max_attempts=5`. SDK releases up to `2.0.0-beta.17` only have `max_retries`; check the installed `Subscription` signature and use the keyword it takes.
- Handlers run on the service's event loop. Keep them `async` and move blocking work to `asyncio.to_thread`.
- A subscription runs on one event loop. `SubscriptionLoopError` means it is already running on another open loop.
- Under `encore test`, messages are recorded, not delivered: see `encore-testing`.
