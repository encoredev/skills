---
name: encore-pubsub
description: Encore Cloud SDK Pub/Sub - declare topics and subscriptions in code, publish events, ordered topics, attribute filters, retries and dead letters, exactly-once delivery, and topic references across services and languages, in TypeScript, Go, Python or Rust. Use for events, queues, fan-out, background jobs triggered by a request, or decoupling services.
---

# Pub/Sub

A topic is a named channel declared at module or package scope. Any service can publish to it, and any service can subscribe. Locally it runs on Encore's broker. In the cloud it becomes SNS + SQS on AWS or Pub/Sub on GCP.

Read `references/<lang>.md` for the app's language (`typescript`, `go`, `python`, `rust`). It covers the declarations, the message wrapper, decoding and the options' exact spelling.

## Rules

- **Declare topics and subscriptions at module scope** with literal names and literal options. Encore's parser reads them without running the code, and the parser rejects options it can't read (in TypeScript, shorthand `{ handler }` and method syntax).
- **Subscriptions start when the SDK starts, not when they're declared.** The module that declares them must be imported at startup. TypeScript starts them on load. Go starts them in `encore.Run`, `encore.Serve`, `gateway.Serve` or `encore.Start()`. Python starts them in `encore.run` or `await encore.start()`. Rust needs `#[encore::pubsub::register]` on the static, plus `encore::initialize()`.
- **Handlers must be idempotent.** Delivery is at least once by default, and a message can arrive more than once even on an exactly-once topic. Record what you've processed, for example by a unique key in the database, so a repeat does nothing.
- **Validate the payload.** The handler gets a message wrapper (data, raw bytes, id, attributes, delivery attempt, publish time, ordering key), not the raw payload. Type annotations don't validate JSON: use the SDK's decode hook or an explicit decoder.
- **Await the publish**, and treat a failed publish as a failed request.
- **A publish is not part of a database transaction.** When the event must exist exactly when the row does, use an outbox (`encore-architecture`).

## Options

| Option | Default | Meaning |
| --- | --- | --- |
| Delivery guarantee (topic) | at-least-once | `exactly-once` reduces redelivery. AWS caps such a topic at 300 msg/s. It doesn't dedupe publishes: publishing twice delivers twice. |
| Ordered topic | off | A separate constructor. Messages with the same non-empty ordering key arrive in order. A failing head blocks its key until it is retried or dead-lettered. AWS caps it at 300 msg/s per topic, and GCP at 1 MBps per key. |
| Max concurrency | 100 | Messages processed at once per instance. |
| Ack deadline | 30s | Time before an unacknowledged message is redelivered. |
| Message retention | 7d | Time before undelivered messages are purged. |
| Retry policy | 10s to 10m backoff, 100 attempts | Max attempts (1 to 100) counts the first delivery, so 1 means no retries. GCP treats anything below 5 as 5. After the last attempt, the message goes to the subscription's dead-letter queue. |
| Filter | none | A CEL expression over attributes: `attrs.region in ["eu-west-1"] && !attrs.kind.startsWith("test-")`. Supports `==`, `!=`, `in [...]`, `.startsWith(...)`, `has(attrs.key)` or `"key" in attrs`, `&&`, `||`, `!`. Negate a list as `!(attrs.k in [...])`. The older `and`/`or`/`not` syntax is rejected with the CEL to write instead. A missing attribute fails a value check and passes its negation; `has(attrs.kind)` requires it. Validated against AWS and GCP limits. |
| Worker | none | Consume the subscription in a named worker process instead of the main process (`encore-worker`). |
| Tags | none | For policies. |

Attributes are string key/value pairs passed at publish. Request Context fields declared with Pub/Sub propagation travel with the message, and the handler sees them (`encore-gateway`). Batch publishing (up to 1000 messages) is not atomic: check each result.

## Across services and languages

Declare a topic once, in the service that owns the events. Elsewhere, reference it by name with the SDK's `named` constructor, which works across languages. The payload is JSON by default, so keep field names stable between publisher and subscriber, and version the schema when it changes.

## Local tools

| Need | Command |
| --- | --- |
| Topics and subscriptions | `encore pubsub list` |
| Published messages | `encore pubsub history`, `encore pubsub show <id>` |
| Pending and dead messages for a subscription | `encore pubsub queue` |
| Publish a test message | `encore pubsub publish` |
| Redeliver dead or retrying messages | `encore pubsub release` |
| Pause, resume or discard delivery | `encore pubsub pause`, `resume`, `discard` |

Run `encore pubsub <command> --help` for each command's arguments.

## Verify

1. `encore debug meta --format json` lists the topic and its subscriptions.
2. Trigger the publish with `encore check` or a request. The trace links the publish to each subscriber's handling.
3. Poll for the handler's side effect with a bounded retry. Deliveries are asynchronous.
4. Test a failing handler: the message retries, then appears as dead in `encore pubsub queue`.
