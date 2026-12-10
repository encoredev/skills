# Config in Rust

```rust
use encore::config::{Config, ConfigType, Duration};
use serde::Deserialize;
```

## Declare

```rust
#[derive(Deserialize, ConfigType)]
pub struct Checkout {
    /// Most items one order may hold. (Doc comments become schema descriptions.)
    #[config(min = 1, max = 500)]
    pub max_items: u32,
    #[serde(default)]
    pub promo: Option<Promo>,
    pub payment_timeout: Duration,
    #[config(pattern = "^[A-Z]{2}$")]
    #[serde(default = "default_country")]
    pub country: String,
}

#[derive(Deserialize, ConfigType)]
pub struct Promo {
    #[config(min_len = 3, max_len = 20)]
    pub code: String,
    pub discount: u8,
}

fn default_country() -> String {
    "SE".into()
}

pub static CHECKOUT: Config<Checkout> = Config::new("checkout");
```

```toml
# checkout.config.toml, beside the service's encore.service.json
max_items = 50
payment_timeout = "1m30s"

[promo]
code = "FALL26"
discount = 10
```

- A module-level `static` whose type names the value type: `static CHECKOUT: Config<Checkout>`. The name is a string-literal identifier.
- The type derives `Deserialize` and `ConfigType`. Nested types need `Deserialize`, and `ConfigType` too if their fields use `#[config(...)]`.
- `#[config(...)]` keys: `min`, `max` (numbers), `min_len`, `max_len`, `pattern` (strings), `min_items`, `max_items` (lists), `secret = "Name"`.
- Serde attributes shape the schema: `rename`, `rename_all`, `default`, `flatten`, enum tagging. Encore refuses what it can't describe: `#[serde(untagged)]`, `deserialize_with`, tuples, `&str`, `std::time::Duration`. Use `encore::config::Duration` (`"30s"`, `"250ms"`, `"1h30m"`), which derefs to `std::time::Duration` and converts with `.into()`.
- Supported: `bool`, integers up to 64 bits, floats, `char`, `String`, `Option`, `Vec`, `VecDeque`, sets, string-keyed `HashMap`/`BTreeMap`, `Box`/`Arc`/`Rc`, `PathBuf`, `serde_json::Value`/`Map`, your own structs and enums.
- A field no file sets takes its code default (`#[serde(default)]`, or `None` for `Option`).

## Scope

`Config::new("name")` belongs to the declaring service; files sit beside its `encore.service.json`. `.shared()` and `.global()` are app-wide; files sit beside `encore.app.json`. A name has one scope across the app. `.tag(k, v)` adds a policy tag.

## Read

```rust
pub fn too_many(items: usize) -> bool {
    items > CHECKOUT.get().max_items as usize
}

fn timeout() -> std::time::Duration {
    CHECKOUT.get().payment_timeout.into()
}
```

`get()` returns a `Value<T>` snapshot that derefs to `T` and can't fail: Encore validates every value before the service sees it, and the service refuses to start with an invalid one. Values change live under `encore run`. Hold one snapshot for a request to see one consistent value, and call `get()` again for the next.

Rebuild derived clients when the value changes:

```rust
CHECKOUT.on_change(|checkout| {
    tracing::info!(max_items = checkout.max_items, "checkout config changed");
});
```

The callback runs on the runtime's threads. Keep it fast; spawn anything that waits.

## Secret fields

```rust
use encore::secrets::Secret;

#[derive(Deserialize, ConfigType)]
struct Payments {
    endpoint: String,
    #[config(secret = "StripeApiKey")]
    api_key: Secret,
}

static PAYMENTS: Config<Payments> = Config::new("payments");
static STRIPE_API_KEY: Secret = Secret::new("StripeApiKey"); // same scope as the config

fn key() -> String {
    PAYMENTS.get().api_key.value().to_string()
}
```

No config file sets a secret field. A secret field can't sit inside a list, map or enum.

## App metadata

```rust
use encore::env::{CloudProvider, EnvironmentType};

let md = encore::env::app_meta(); // &'static AppMeta, computed once
let prod = matches!(md.environment.r#type, EnvironmentType::Production);
let local = matches!(md.environment.cloud, CloudProvider::Local);
let worker: Option<&String> = md.deploy.worker.as_ref();
println!("{} {} {}", md.app_id, md.environment.name, md.build.revision);
```

- `EnvironmentType`: `Production`, `Development` (also `encore run`), `Ephemeral` (previews), `Test`. `CloudProvider`: `AWS`, `GCP`, `Azure`, `Encore`, `Local`.
- These enums don't implement `PartialEq`: compare with `matches!`, not `==`.
- `encore::env::gateway("api")` and `encore::env::frontend("web")` return metadata with `url` and `origins`. Pass the name as a string literal, in a direct call inside a service.

## Tests

Override one test's value with `encore::testing::set_config`, passing the config's type (if it derives `Serialize`) or JSON:

```rust
#[encore::test]
async fn rejects_large_orders() -> Result<(), encore::Error> {
    encore::testing::set_config(&CHECKOUT, serde_json::json!({ "max_items": 2, "payment_timeout": "30s" }))?;
    assert!(too_many(3));
    Ok(())
}
```

The value is checked against the schema; a value that doesn't fit is an `InvalidArgument` error.
