# Policy tags in Go

Policies, domains and service tags live in JSON (see SKILL.md). The only Go part is tagging resources: every resource's config struct has a `Tags map[string]string` field, written as a composite literal of string literals in the declaration itself.

```go
import (
	"sdk.encore.dev/v2/cron"
	"sdk.encore.dev/v2/pubsub"
	"sdk.encore.dev/v2/storage/postgres"
)

var ledger = postgres.NewDatabase("ledger", postgres.DatabaseConfig{
	Migrations: "./migrations",
	Tags:       map[string]string{"data": "pci", "tier": "core"},
})

var payments = pubsub.NewTopic[Payment]("payments", pubsub.TopicConfig{
	Tags: map[string]string{"data": "pci"},
})

var settle = cron.NewJob("settle", cron.JobConfig{
	Path:  "/internal/settle",
	Every: cron.Hour,
	Tags:  map[string]string{"team": "payments"},
})
```

Endpoints written with Encore's API framework take `Tags: api.Tags{...}` on the `api.Service`, an `api.Group` and an `api.Route`, merged into the endpoint's `effective_tags` (route over group over service):

```go
var API = api.Service[*Service]{
	Tags: api.Tags{"team": "payments"},
	Routes: api.Routes[*Service]{
		"POST /refunds": {Tags: api.Tags{"access": "admin"}, Handle: api.Handler((*Service).Refund)},
	},
}
```

## Rules

- Write the map inline. A variable or a map built at runtime can't be read statically. Tags aren't visible at runtime.
- Tag the declaration, not a `Named(...)` reference.

Check the result with `encore policy check`. A violation points at the Go line that uses the resource.
