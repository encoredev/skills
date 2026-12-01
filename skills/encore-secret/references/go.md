# Secrets in Go

```go
import "sdk.encore.dev/v2/secrets"
```

## Declare

Declare each secret in a package-level `var` with a literal name. The doc comment is the secret's description: say what it is, who issues it, and how to rotate it.

```go
// Stripe secret API key (sk_live_...). Issued in the Stripe dashboard under
// Developers → API keys. Rotate by rolling the key there and running
// `encore secret set payments.StripeKey`.
var stripeKey = secrets.New[string]("StripeKey")
```

`secrets.Config` sets the scope and, when a doc comment isn't practical, the description. The doc comment wins when both exist.

```go
// HMAC key shared by every service that verifies session tokens.
var sessionKey = secrets.New[string]("SessionKey", secrets.Config{Scope: secrets.Shared})

var sentryDSN = secrets.New[string]("SentryDSN", secrets.Config{
	Scope:       secrets.Global,
	Description: "Sentry DSN from the project's Client Keys page.",
})
```

Scopes: `secrets.Service` (default; must be declared inside a service directory), `secrets.Shared`, `secrets.Global`. Write the scope as a literal constant.

## Read

```go
req.Header.Set("Authorization", "Bearer "+stripeKey.Value())
```

- `Value()` loads the value on first call and keeps it for the life of the process. A new value takes effect after a restart.
- Locally (`encore run`, `encore test`), an unset secret returns `""`. Use that to skip optional integrations: `if sentryDSN.Value() == "" { ... }`.
- In deployed environments, `Value()` panics when the secret is unset or unreadable, failing only the requests that read it.
- `String()` and `%v` print a redacted form, so logging the handle doesn't leak the value.

## Secrets in config

A config field can point at a secret instead of holding a value. The secret must be declared with `secrets.New` in the same scope as the config:

```go
type Stripe struct {
	Endpoint string                  `json:"endpoint"`
	APIKey   *secrets.Secret[string] `json:"api_key" config:"secret=StripeKey"`
}
```

## Tests

Unit tests read `secrets.test.toml` first. Override a value for one test with `encoretest.SetSecret(t, stripeKey, "sk_test_123")` (see `encore-testing`).

## Gotchas

- A service-scoped secret declared outside a service directory is an error (ENC0031). Move it into the service, or make it `Shared`.
- Two services may each declare a service-scoped secret with the same name. They are separate secrets, set as `<service>.<Name>`.
- Call `Value()` on the package-level variable. Passing the `*secrets.Secret` to a function or assigning it to another variable fails to parse (ENC0034); pass the string instead.
- Read the secret where you use it. Copying `Value()` into a package-level `var` runs before a test's `SetSecret` and hides later overrides.
- Only `string` secrets exist today (`secrets.New[string]`).
