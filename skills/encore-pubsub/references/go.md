# Pub/Sub in Go

```go
import "sdk.encore.dev/v2/pubsub"
```

## Declare a topic and publish

```go
type OrderPlaced struct {
	OrderID string `json:"order_id"`
	Region  string `json:"region"`
}

var OrdersPlaced = pubsub.NewTopic[*OrderPlaced]("orders-placed", pubsub.TopicConfig{})

func place(ctx context.Context, id string) error {
	_, err := OrdersPlaced.Publish(ctx, &OrderPlaced{OrderID: id, Region: "eu-west-1"},
		pubsub.Attributes{"region": "eu-west-1"})
	return err
}
```

`Publish` returns the message ID once the broker accepts it. The type parameter sets the encoding: `[]byte` is sent raw, a `proto.Message` as protobuf, anything else as JSON. `TopicConfig` takes `ExactlyOnce` and `Tags`.

## Subscribe

```go
var _ = pubsub.NewSubscription(OrdersPlaced, "send-receipt", pubsub.SubscriptionConfig[*OrderPlaced]{
	Handler:     sendReceipt,
	MaxAttempts: 10,
	MinBackoff:  5 * time.Second,
	MaxBackoff:  5 * time.Minute,
	AckDeadline: time.Minute,
})

func sendReceipt(ctx context.Context, msg pubsub.Message[*OrderPlaced]) error {
	return deliverOnce(ctx, msg.ID, msg.Data.OrderID)
}
```

Return `nil` to acknowledge. Return an error (or panic) to retry with backoff. After `MaxAttempts` deliveries (default 100, 1 means no retries) the message moves to the dead-letter queue.

`pubsub.Message[T]` has `ID`, `Data`, `RawData`, `Attributes`, `PublishTime`, `DeliveryAttempt` (1-based) and `OrderingKey`. The payload is `msg.Data`.

`SubscriptionConfig` fields and defaults: `AckDeadline` 30s, `MessageRetention` 7 days, `MinBackoff` 10s, `MaxBackoff` 10m, `MaxAttempts` 100, `MaxConcurrency` 100 per instance, `Filter`, `Worker`, `Tags`.

SDK releases up to `2.0.0-beta.17` have `MaxRetries` (retries after the first delivery, with `pubsub.NoRetries` and `pubsub.InfiniteRetries`) instead of `MaxAttempts`. Check the installed module (`go doc sdk.encore.dev/v2/pubsub SubscriptionConfig`) and use the field it has.

## Filters

```go
var EUOrders = pubsub.NewSubscription(OrdersPlaced, "eu-fulfillment", pubsub.SubscriptionConfig[*OrderPlaced]{
	Handler: fulfill,
	Filter:  `attrs.region in ["eu-west-1", "eu-north-1"]`,
})
```

A filter reads attributes only, never `Data`. Publish the fields you filter on as `pubsub.Attributes`.

## Ordered topics

```go
var Stock = pubsub.NewOrderedTopic[*StockChanged]("stock-changed", pubsub.TopicConfig{})

func changeStock(ctx context.Context, sku string, delta int) error {
	_, err := Stock.Publish(ctx, &StockChanged{SKU: sku, Delta: delta}, sku) // ordering key
	return err
}
```

Messages that share an ordering key arrive in publish order, one at a time. A failing message holds back the rest of its key until it succeeds or is dead-lettered.

## Batches

```go
msgs := make([]pubsub.BatchMessage[*OrderPlaced], len(ids))
for i, id := range ids {
	msgs[i] = pubsub.BatchMessage[*OrderPlaced]{Data: &OrderPlaced{OrderID: id}}
}
_, err := OrdersPlaced.PublishBatch(ctx, msgs)
var batchErr *pubsub.BatchError
if errors.As(err, &batchErr) {
	for i, err := range batchErr.Errs {
		if err != nil {
			// msgs[i] was not published
		}
	}
}
```

Up to `pubsub.MaxBatchSize` (1000) messages. Not atomic. Ordered topics take `[]pubsub.OrderedBatchMessage[T]` with an `OrderingKey` each.

## References

Pass a topic to helpers as a reference that states what they may do:

```go
var publisher = pubsub.TopicRef[pubsub.Publisher[*OrderPlaced]](OrdersPlaced)

func notify(ctx context.Context, p pubsub.Publisher[*OrderPlaced], id string) error {
	_, err := p.Publish(ctx, &OrderPlaced{OrderID: id})
	return err
}
```

Use `pubsub.OrderedTopicRef[pubsub.OrderedPublisher[T]](topic)` for ordered topics. In another service, reference a topic by name and give the type explicitly: `pubsub.Named[*OrderPlaced]("orders-placed")` or `pubsub.NamedOrdered[T]`. Encore can't check across languages that `T` matches the publisher's type.

## Workers

Set `Worker: "charger"` to have only that worker process (declared under `workers` in `encore.service.json`) consume the subscription. See `encore-worker`.

## Gotchas

- Subscriptions start only after `encore.Start()`. `encore.Run`, `encore.Serve` and `gateway.Serve` call it for you. `main` must import every package that declares a subscription.
- Declare topics and subscriptions in package-level `var`s with literal names. Config fields other than `Handler` must be constants.
- Make handlers idempotent: delivery is at-least-once. Deduplicate on `msg.ID` or a business key.
- Publish with the request's `ctx`. Request Context fields declared with `PubSub: true` then reach the handler's `ctx`.
- Don't return until the work is done. Work started in a goroutine and acknowledged early is lost on failure.
- `T` is usually a pointer to a struct with `json` tags. Publishers and subscribers in other languages must agree on the JSON shape.
- In unit tests, nothing is delivered automatically. Use `encoretest.Published` and `encoretest.Deliver` (see `encore-testing`).
