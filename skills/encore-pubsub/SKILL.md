---
name: encore-pubsub
description: Encore Cloud SDK Pub/Sub - declare topics and subscriptions in code, publish events, ordered topics, attribute filters, retries and dead letters, exactly-once delivery, and topic references across services and languages, in TypeScript, Go, Python or Rust. Use for events, queues, fan-out, async work after a request, or decoupling services.
---

# Pub/Sub

A topic is a named channel declared at module or package scope. Any service can publish to it, and any service can subscribe. Locally it runs on Encore's broker. In the cloud it becomes SNS + SQS on AWS or Pub/Sub on GCP.

Read `references/<lang>.md` for the app's language (`typescript`, `go`, `python`, `rust`). It covers the declarations, the message wrapper, decoding and the options' exact spelling.

## Rules

- **Declare topics and subscriptions at module scope** with literal names and literal options. Encore's parser reads them without running the code, and the parser rejects options it can't read (in TypeScript, shorthand `{ handler }` and method syntax).
- **Subscriptions start when the SDK starts, not when they're declared.** The module that declares them must be imported at startup, and the process must call the SDK's `run` or `start` (or a gateway's `serve`): `run(app)`, `run()` (no server) or `start()` in TypeScript, `encore.Run` or `encore.Start()` in Go, `encore.run` or `await encore.start()` in Python, and in Rust `encore::run`, `encore::run_worker` or `encore::start` plus `#[encore::pubsub::register]` on the static. TypeScript logs a warning when subscriptions are declared but neither was called.
- **Handlers must be idempotent.** Delivery is at least once by default, and a message can arrive more than once even on an exactly-once topic. Record what you've processed, for example by a unique key in the database, so a repeat does nothing.
- **Validate the payload.** The handler gets a message wrapper (data, raw bytes, id, attributes, delivery attempt, publish time, ordering key), not the raw payload. Type annotations don't validate JSON: use the SDK's decode hook or an explicit decoder.
- **Await the publish**, and treat a failed publish as a failed request.
- **A publish is not part of a database transaction.** When the event must exist exactly when the row does, use an outbox (`encore-architecture`).

## Options

| Option | Default | Meaning |
| --- | --- | --- |
| Delivery guarantee (topic) | at-least-once | `exactly-once` reduces redelivery. AWS caps such a topic at 300 msg/s. It doesn't dedupe publishes: publishing twice delivers twice. |
| Ordered topic | off | A separate constructor. Messages with the same non-empty ordering key arrive in order. A failing head blocks its key until it is retried or dead-lettered. AWS caps it at 300 msg/s per topic, and GCP at 1 MBps per key. |
| Max concurrency | 100 | Messages processed at once per instance. When set, at least 1. |
| Ack deadline | 30s | Time before an unacknowledged message is redelivered. |
| Message retention | 7d | Time before undelivered messages are purged. |
| Retry policy | 10s to 10m backoff, 100 attempts | Max attempts (1 to 100) counts the first delivery, so 1 means no retries. GCP treats anything below 5 as 5. After the last attempt, the message goes to the subscription's dead-letter queue. |
| Filter | none | A CEL expression over attributes: `attrs.region in ["eu-west-1"] && !attrs.kind.startsWith("test-")`. Supports `==`, `!=`, `in [...]`, `.startsWith(...)`, `has(attrs.key)` or `"key" in attrs`, `&&`, `||`, `!`. Negate a list as `!(attrs.k in [...])`. The older `and`/`or`/`not` syntax is rejected with the CEL to write instead. A missing attribute fails a value check and passes its negation; `has(attrs.kind)` requires it. Validated against AWS and GCP limits. |
| Worker | none | Consume the subscription in a named worker process instead of the main process (`encore-worker`). |
| Tags | none | For policies. |

Attributes are string key/value pairs passed at publish. Each message also carries `encore_content_type`, the payload's media type (`application/json`, `application/protobuf` or `application/octet-stream`), unless the publisher sets its own. A subscriber that reads the raw bytes, in another language for example, decodes by it. Request Context fields declared with Pub/Sub propagation travel as reserved `encore_ctx_<field>` attributes, and the handler sees them in its context (`encore-gateway`). Batch publishing (up to 1000 messages) is not atomic: check each result.

## Across services and languages

Declare a topic once, in the service that owns the events. Elsewhere, reference it by name with the SDK's `named` constructor, which works across languages. The payload is JSON by default, so keep field names stable between publisher and subscriber, and version the schema when it changes.

## Local tools

`encore pubsub` lists topics (`list`), published messages (`history`, `show`), pending and dead messages (`queue`), publishes test messages (`publish`), redelivers (`release`), pauses, resumes or discards delivery, and removes finished history (`purge`). Run `encore pubsub <command> --help` for arguments.

## Verify

1. `encore debug meta --format json` lists the topic and its subscriptions.
2. Trigger the publish with `encore check` or a request. The trace links the publish to each subscriber's handling.
3. Poll for the handler's side effect with a bounded retry. Deliveries are asynchronous.
4. Test a failing handler: the message retries, then appears as dead in `encore pubsub queue`.
