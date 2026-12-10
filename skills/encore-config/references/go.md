# Config and metadata in Go

```go
import (
	"sdk.encore.dev/v2/config"
	"sdk.encore.dev/v2/env"
)
```

## Declare typed config

The Go struct is the schema. Encore derives it from the type and validates every file and update against it before the service starts.

```go
type Checkout struct {
	// Most items one order may hold.
	MaxItems   int                     `json:"max_items" config:"min=1,max=500"`
	Currencies []string                `json:"currencies" config:"min_items=1"`
	Timeout    config.Duration         `json:"timeout"`
	PromoCode  *string                 `json:"promo_code"`
	Banner     string                  `json:"banner,omitempty"`
	Region     string                  `json:"region" config:"pattern=^[a-z]{2}-[a-z]+-[0-9]$"`
	Stripe     *secrets.Secret[string] `json:"stripe_key" config:"secret=StripeKey"`
}

var checkout = config.New[Checkout]("checkout")
```

```toml
# orders/checkout.config.toml
max_items = 50
currencies = ["SEK", "EUR"]
timeout = "30s"
region = "eu-west-1"
```

- Keys match the `json` tag exactly (case-sensitive, `encoding/json/v2` rules), or the field name when untagged.
- A field is required unless it is a pointer, has `omitempty`, or is tagged `config:"optional"`.
- Constraints in the `config` tag: `min=`, `max=`, `min_len=`, `max_len=`, `min_items=`, `max_items=`, `pattern=` (last in the tag).
- `config.Duration` reads strings such as `"30s"` or `"1h30m"`; use `.Duration` for the `time.Duration`.
- A `*secrets.Secret[string]` field tagged `config:"secret=<Name>"` reads a secret declared with `secrets.New` in the same scope. Config files can't set it.

## Scopes

```go
var flags = config.New[Flags]("flags", config.Options{Scope: config.Shared})
```

`config.Service` (default; declared in a service; files beside its `encore.service.json`), `config.Shared` or `config.Global` (files beside `encore.app.json`). Write the scope as a literal. A name has one scope across the app.

## Read and react to changes

```go
func limits() (int, time.Duration) {
	c := checkout.Get()
	return c.MaxItems, c.Timeout.Duration
}

func init() {
	checkout.OnChange(func(c Checkout) {
		slog.Info("checkout config changed", "max_items", c.MaxItems)
	})
}
```

`Get()` returns the current value and never fails at runtime. Values change while the process runs (an edited file under `encore run`), so call `Get()` where you need the value. `OnChange` callbacks run one at a time on their own goroutine, with rapid updates coalesced.

## App metadata

`env.AppMeta()` returns `*env.AppMetadata` and never `nil`:

```go
func local() bool {
	e := env.AppMeta().Environment
	return e.Type == env.EnvDevelopment && e.Cloud == env.CloudLocal
}

func prod() bool { return env.AppMeta().Environment.Type == env.EnvProduction }
```

- `Environment`: `Name` (`"local"` locally), `Type` (`env.EnvProduction`, `EnvDevelopment`, `EnvEphemeral`, `EnvTest`), `Cloud` (`env.CloudAWS`, `CloudGCP`, `CloudAzure`, `EncoreCloud`, `CloudLocal`).
- `AppID` (empty when not linked), `Build.Revision`, `Deploy.ID`, `Deploy.Time`, `Deploy.HostedServices`, `Deploy.Worker` (empty in the main process).
- `env.Gateway("api")` and `env.Frontend("web")` return a gateway's or frontend's `URL` (a `*url.URL`) and `Origins`. Pass the name as a string literal, in a direct call inside a service.

Locally, `Type` is `EnvDevelopment` with `Cloud` `CloudLocal`. `env.EnvLocal` is deprecated and never returned. Under `encore test`, `Type` is `EnvTest`.

## Gotchas

- Declare configs in a package-level `var` with a literal name; `config.Options` must be a literal (ENC0039 for a service config outside a service, ENC0040 for an unsupported field type).
- Treat `Get()`'s result as read-only: snapshots share slices and maps.
- Don't copy `Get()` into a package-level `var`. It misses live updates and `encoretest.SetConfig` overrides.
- Prefer config overlays over branching on `env.AppMeta()` for values. Use `env.AppMeta()` for behavior that truly differs per cloud or environment type.
- `time.Duration` has no JSON form in `encoding/json/v2`. Use `config.Duration`.
