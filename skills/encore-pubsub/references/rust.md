# Pub/Sub in Rust

```rust
use encore::pubsub::{Message, OrderedTopic, PublishOptions, Subscription, Topic};
```

## Topics

```rust
use serde::{Deserialize, Serialize};

#[derive(Clone, Serialize, Deserialize)]
pub struct SignupEvent {
    pub user_id: String,
}

pub static SIGNUPS: Topic<SignupEvent> = Topic::new("signups");
static PAYMENTS: Topic<PaymentEvent> = Topic::new("payments").exactly_once();
pub static CART_EVENTS: OrderedTopic<CartEvent> = OrderedTopic::new("cart-events");
static BLOBS: Topic<Vec<u8>, encore::pubsub::Raw> = Topic::new("blobs");
```

- Module-level `static`, string-literal name. Options (`.exactly_once()`, `.tag(k, v)`) chain onto `new`.
- The second type argument is the encoding: `Json` (default, any `Serialize + Deserialize` type), `Raw` (`Vec<u8>`), or `Protobuf` (a `prost` message, with the `protobuf` feature on `encore-dev`).
- A topic declared elsewhere, in any language: `Topic::named("signups")` (or `OrderedTopic::named`). Its type and encoding are your claim; make them match the publisher's.

## Publish

```rust
async fn signed_up(user_id: String) -> Result<(), encore::Error> {
    let message_id = SIGNUPS.publish(&SignupEvent { user_id }).await?;
    Ok(())
}

// Attributes, for subscription filters:
SIGNUPS
    .publish_with(&event, PublishOptions::new().attribute("source", "import"))
    .await?;

// Ordered topic: the ordering key comes after the message, and must not be empty.
CART_EVENTS.publish(&event, &cart_id.to_string()).await?;
```

`publish_batch(&[BatchMessage::new(&e).attribute("k", "v"), ...])` sends up to `MAX_BATCH_SIZE` messages and returns ids in order. It isn't atomic: `BatchError` lists what failed (`failed()`, `published()`) and converts into `encore::Error`. Ordered topics take `OrderedBatchMessage::new(&e, key)`.

## Subscribe

```rust
use std::time::Duration;

#[encore::pubsub::register]
static WELCOME: Subscription<SignupEvent> =
    Subscription::new(&SIGNUPS, "send-welcome", send_welcome)
        .ack_deadline(Duration::from_secs(60))
        .max_attempts(5)
        .min_backoff(Duration::from_secs(5))
        .max_backoff(Duration::from_secs(300))
        .max_concurrency(8)
        .filter(r#"attrs.source != "import""#);

async fn send_welcome(msg: Message<SignupEvent>) -> Result<(), encore::Error> {
    // Idempotent: the same message can arrive more than once.
    send_email_once(&msg.id, &msg.data.user_id).await
}
```

- `#[encore::pubsub::register]` makes `encore::initialize()` (or `encore::run_blocking()`) start the subscription, and lets you pass the `async fn` by name. Without it, pass `|msg| Box::pin(handler(msg))` and call `WELCOME.start()` yourself. A declared subscription that never starts only logs a warning.
- The handler is `async fn(Message<T>) -> Result<(), encore::Error>`, and its future must be `Send`. Returning `Err`, or a message that fails to decode, triggers a retry with backoff.
- `Message<T>`: `id`, `data`, `raw_data`, `attributes`, `publish_time`, `delivery_attempt` (from 1), `ordering_key`.
- Options take literals: `Duration::from_secs(..)`/`from_millis(..)`, integer and string literals. Each option is set once, except `.tag`.
- `.max_attempts(n)`: total deliveries before dead-lettering, 1 to 100, default 100. `.max_concurrency(n)`: per instance, default 100. `.worker("name")`: run it in that worker process (`encore-worker`).
- The subscription runs in the service that declares it.

Older SDK releases (`encore-dev` 2.0.0-beta.17 and earlier) have `.max_retries(n)` (retries after the first attempt; `0` dead-letters on the first failure) and `.retry_forever()` instead of `.max_attempts`. Check the installed crate's `Subscription` methods.

## Pass a topic to other code

A `Topic` can't be passed by value. Create a reference with an explicit permission and accept the trait:

```rust
use encore::pubsub::{perms, Publisher, TopicRef};

static NOTIFY: TopicRef<perms::Publisher, SignupEvent> = SIGNUPS.reference::<perms::Publisher>();

async fn notify(topic: &impl Publisher<SignupEvent>, event: &SignupEvent) -> Result<(), encore::Error> {
    topic.publish(event).await?;
    Ok(())
}
```

Ordered topics use `OrderedPublisher`. The `::<perms::Publisher>` turbofish is required.

## Sensitive fields

Derive `encore::Schema` on the message type and mark fields to redact them in traces. It doesn't change serde output:

```rust
#[derive(Serialize, Deserialize, encore::Schema)]
pub struct SignupEvent {
    pub user_id: String,
    #[encore(sensitive)]
    pub email: String,
}
```

## Request Context

Fields declared with `.pubsub()` (`encore-gateway`) travel on messages published while set; handlers read them with `FIELD.get()`. `encore-dev` strips the internal `encore_ctx_*` attributes from `msg.attributes` on delivery.

## Gotchas

- Rust statics are lazy. A subscription in a library crate only registers if that crate is linked: reference the module from the binary (`#[allow(unused_imports)] use orders::subscriptions as _;`).
- `run_blocking()` is for a synchronous `main` only (`encore-service`).
- Under `encore test`, subscriptions don't run; use `encore::testing::published` and `deliver` (`encore-testing`).
- Database writes and publishes aren't transactional. If both must happen, write an outbox row in the transaction and publish from it.
