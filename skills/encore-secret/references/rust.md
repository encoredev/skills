# Secrets in Rust

```rust
use encore::secrets::Secret;
```

## Declare

```rust
/// Stripe secret key for the payments account. Issued in the Stripe dashboard
/// under Developers > API keys. Rotate it there, then run `encore secret set`.
static STRIPE_KEY: Secret = Secret::new("StripeKey");

static SENDGRID_KEY: Secret = Secret::new("SendgridKey")
    .shared()
    .description("SendGrid API key with Mail Send access. Rotate in SendGrid settings.");

static LICENSE: Secret = Secret::new("License").global();
```

- A module-level `static` with a string-literal name: an identifier (letter or underscore, then letters, digits, underscores).
- Scope: `Secret::new` belongs to the declaring service and must be declared inside it. `.shared()` is one app-wide value granted to each service that reads it. `.global()` is one app-wide value available everywhere.
- The doc comment on the `static` is the description shown where values are managed. `.description("...")` does the same; if both are present, the doc comment wins. Say what the secret is, who issues it, and how to rotate it.
- `.tag("key", "value")` adds a policy tag.

TOML entries: a service secret goes under `[<service>]`, a shared or global one under `[shared]`. `encore secret set billing.StripeKey` for the service's own, `encore secret set SendgridKey` for an app-wide one.

## Read

```rust
fn authorization() -> String {
    format!("Bearer {}", *STRIPE_KEY.value())
}

fn email_enabled() -> bool {
    !SENDGRID_KEY.value().is_empty()
}
```

`value()` returns a `Value<String>`: a cheap, cloneable handle that derefs to `String`, so `String` and `&str` methods work on it (`.as_bytes()`, `.is_empty()`, `&*key`). Its `Debug` prints `Value(<secret>)`, so it doesn't leak into logs.

- A secret is read once per process. A new value takes effect on restart.
- Locally (`encore run`, `encore test`), an unset secret reads as `""`. Check `is_empty()` to skip optional integrations.
- In deployed environments, reading an unset secret panics with `secret "StripeKey" is not set`. Only the request or task that reads it fails. `encore secret list --missing` finds them before deploy.
- `String` is the only value type.

## In a config

A config field can read a secret (`encore-config`). The secret must also be declared in code with the config's scope:

```rust
#[derive(serde::Deserialize, encore::config::ConfigType)]
struct Stripe {
    endpoint: String,
    #[config(secret = "StripeKey")]
    api_key: Secret,
}
```

## Tests

`secrets.test.toml` (committed, placeholders only) supplies values under `encore test`. One test can override a value for itself:

```rust
#[encore::test]
async fn uses_the_test_key() -> Result<(), encore::Error> {
    encore::testing::set_secret(&STRIPE_KEY, "sk_test_fake")?;
    assert_eq!(*STRIPE_KEY.value(), "sk_test_fake");
    Ok(())
}
```

## Gotchas

- Read the value where you use it. Don't copy it into a `static` `String` or a `LazyLock` at start-up: that defeats `set_secret` in tests and puts the plain value in long-lived memory.
- Never log `*KEY.value()` or put it in an error message or span attribute.
- A service-scoped secret declared outside every service directory is a parse error. Declare it in the service, or make it `.shared()`.
