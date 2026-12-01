# Policies in Rust

Policies read the same model in every language. Two things are Rust-specific: how a declaration carries tags, and which calls Encore reads as access.

## Tags

Every resource declaration takes `.tag(key, value)`, once per key, with string literals:

```rust
use encore::storage::postgres::Database;
use encore::objects::Bucket;
use encore::pubsub::{Subscription, Topic};
use encore::secrets::Secret;

pub static LEDGER: Database = Database::new("ledger")
    .migrations("./migrations")
    .tag("data", "pci")
    .tag("tier", "core");
static RECEIPTS: Bucket = Bucket::new("receipts").tag("data", "pci");
static PAYMENTS: Topic<Payment> = Topic::new("payments").tag("data", "pci");
static STRIPE_KEY: Secret = Secret::new("StripeKey").tag("data", "pci");
```

The same `.tag` exists on ClickHouse and Redis databases, subscriptions, cron jobs, configs, metrics and Request Context fields. Tags on a `named(...)` binding aren't allowed: tag the declaration. Keys are lowercase letters, digits, `_` and `-`, start with a letter, don't start with `encore`, and are at most 63 characters; at most 32 tags per resource. Services, gateways and frontends take `"tags"` in their JSON files.

## What counts as access

Encore derives each service's access from calls in its source files, so a policy sees exactly what the code does:

| Code in a service | Access recorded |
| --- | --- |
| A query method on `DB`, `DB.write()` | Postgres write (includes read) |
| `DB.read()`, `DB.read_primary()` | Postgres read |
| `DB.admin()` | Postgres admin |
| `BUCKET.upload(..)`, `.download(..)`, `.list()`, ... | that bucket operation |
| `BUCKET.reference::<(perms::Uploader, perms::Lister)>()` | the permissions named in the type |
| `TOPIC.publish(..)`, `TOPIC.reference::<perms::Publisher>()` | publish |
| A `Subscription::new(&TOPIC, ..)` declaration | receive, by the declaring service |
| `CACHE.string().get(..)` (read command) / `.set(..)` (write command) | Redis read / write |
| `SECRET.value()`, `CONFIG.get()`, `METRIC.increment()` | read / read / record |

To grant less, call through a narrower handle: a helper that only reads should receive `DB.read()`, not run queries on `DB`. A policy violation report points at the call that recorded the access, such as `reports/src/main.rs:6:5`.

Code outside every service directory (a shared library crate) records nothing and can't use a resource directly, except `.global()` metrics; it takes a handle (`DatabaseRef`, `BucketRef`, `TopicRef`) from service code.
