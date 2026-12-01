# Pub/Sub in TypeScript

```ts
import { Topic, OrderedTopic, Subscription } from "@encore.dev/sdk/pubsub";
```

## Declare a topic

```ts
export interface SignupEvent {
  userId: string;
  email: string;
}

export const signups = new Topic<SignupEvent>("signups", {
  deliveryGuarantee: "at-least-once", // or "exactly-once"
});
```

Declare at module scope with a literal name. Bind a topic declared elsewhere (any service, any language) with `Topic.named<SignupEvent>("signups")` or `OrderedTopic.named<T>(...)`.

## Publish

```ts
const messageId = await signups.publish({ userId, email });
await signups.publish({ userId, email }, { region: "eu-west-1" }); // string attributes
```

JSON values are serialized for you; a `Buffer` or `Uint8Array` is sent as raw bytes. Await every publish: an unawaited one can be lost when the request ends, and its error goes nowhere.

Batch up to `MaxBatchSize` (1000) messages. It isn't atomic: on partial failure it rejects with `PublishBatchError`, whose `results` holds `{ id }` or `{ error }` per message, in order.

```ts
import { PublishBatchError } from "@encore.dev/sdk/pubsub";

try {
  await signups.publishBatch([
    { data: { userId: "u1", email: "a@x.io" } },
    { data: { userId: "u2", email: "b@x.io" }, attributes: { source: "import" } },
  ]);
} catch (err) {
  if (err instanceof PublishBatchError) {
    const failed = err.results.filter((r) => "error" in r);
  }
  throw err;
}
```

## Subscribe

```ts
export const welcome = new Subscription(signups, "send-welcome-email", {
  handler: async (msg) => {
    await sendWelcome(msg.data.email); // throw to nack and retry
  },
});
```

Subscriptions start when their module loads, so import the module from the service's entry (or the worker's, with `worker` set). The handler gets a `Message<T>`: `data`, `rawData` (`Buffer`), `id`, `attributes`, `deliveryAttempt` (1-based), `publishTime` (`Date`), `orderingKey` (`string | null`).

Validate untrusted payloads with `decode`; it runs on the parsed JSON before the handler, and a throw counts as a failed delivery:

```ts
import { z } from "zod";

const SignupSchema = z.object({ userId: z.string(), email: z.string().email() });

export const validated = new Subscription(signups, "index-signup", {
  decode: (raw) => SignupSchema.parse(raw),
  handler: async (msg) => { /* msg.data is validated */ },
});
```

For binary payloads, use `encoding: "raw"`. With `Topic<Uint8Array>` the handler gets the bytes; for another type, add `decode` to parse them.

## Options

All values must be literals.

| Option | Notes |
|---|---|
| `maxConcurrency` | Messages in flight per instance. At least 1; defaults to 100. |
| `ackDeadline` | `DurationString`, default `"30s"`, minimum `"1s"`. |
| `messageRetention` | `DurationString`, default 7 days. Units go up to `h` only: write `"168h"`, not `"7d"`. |
| `retryPolicy` | `{ minBackoff: "10s", maxBackoff: "10m", maxAttempts: 100 }`. `maxAttempts` counts deliveries, 1 (no retries) to 100. |
| `filter` | Attribute filter string literal (expr subset), e.g. `` `attrs.region in ["eu-west-1"] and not (attrs.kind startsWith "test-")` `` |
| `worker` | Name of a worker in this service that consumes the subscription (see `encore-worker`). |
| `tags` | Policy tags. |

SDK releases up to `2.0.0-beta.17` call the retry limit `maxRetries` (with `NoRetries`/`InfiniteRetries` constants) instead of `maxAttempts`. Check the installed `@encore.dev/sdk/pubsub` declarations and use the name they export.

## Ordered topics

```ts
export const cartEvents = new OrderedTopic<{ event: string }>("cart-events");

await cartEvents.publish({ event: "item_added" }, "cart-1");           // key is required, non-empty
await cartEvents.publish({ event: "checkout" }, "cart-1", { src: "web" }); // attributes come third
```

Messages with the same key are handled one at a time, in order. A failing message blocks its key until it is retried successfully or dead-lettered.

## References for helpers

Topics can't be passed around as values. Create a permission-typed reference in the calling service:

```ts
import { type Publisher, type OrderedPublisher } from "@encore.dev/sdk/pubsub";

const publisher = signups.ref<Publisher<SignupEvent>>();
await notifyAll(publisher); // the helper calls publisher.publish(...) / publishBatch(...)

const ordered = cartEvents.ref<OrderedPublisher<{ event: string }>>();
```

## Gotchas

- Write options as `key: value`. The parser rejects shorthand (`{ handler }`) and method syntax (`decode(raw) { ... }`, `async handler(msg) { ... }`).
- `msg.data` is the payload; the message itself is a wrapper. Code ported from v1 that reads fields off the handler argument directly breaks.
- The type parameter doesn't validate anything at runtime. Use `decode`.
- Make handlers idempotent; delivery is at least once. Use `msg.id` or a business key to deduplicate.
- Request Context fields declared with `pubsub: true` are restored in the handler's context (`field.get()`).
- Under `encore test`, publishes are recorded, not delivered; use `published()` and `deliver()` from `@encore.dev/sdk/testing` (see `encore-testing`).
