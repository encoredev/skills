# Testing in Rust

Tests are ordinary Rust tests: `#[test]`, `#[tokio::test]` or `#[encore::test]`. `encore test` runs `cargo test` in each Rust service with the SDK's `local` feature. Plain `cargo test`, `cargo-nextest` and IDE test buttons work too: the SDK finds the app and starts the daemon (with `encore` on `PATH`). `ENCORE_TEST=0` turns that off; `ENCORE_TEST=1` turns it on for a runner the SDK doesn't recognize.

```shell
encore test                                  # every service
encore test --services users cargo test -- --nocapture
encore test cargo test adds_a_user           # a custom command, in the current directory
```

A custom `test.cmd` that disables default features must pass `--features encore-dev/local`.

## Isolation

Each test gets its own migrated database, empty bucket, empty Redis database and topics, provisioned on first use and released when the test ends. Tests run in parallel without cleanup.

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[tokio::test]
    async fn adds_a_user() -> Result<(), Box<dyn std::error::Error>> {
        add_user("ada").await?;
        let row = DB.query_one("SELECT count(*) FROM users", &[]).await?;
        assert_eq!(row.get::<_, i64>(0), 1);
        Ok(())
    }
}
```

`#[encore::test]` is `#[tokio::test]` (same `flavor` and `worker_threads`) that registers the test before it runs, releases its infrastructure as soon as it returns, and loads its module's fixture. It also works on non-`async` tests.

```rust
#[encore::test(flavor = "multi_thread", worker_threads = 2)]
async fn handles_concurrent_writes() -> Result<(), encore::Error> { Ok(()) }
```

A call belongs to a test when it runs on the test's thread or on the test's Tokio runtime (`tokio::spawn`, `spawn_blocking`). A thread you start with `std::thread::spawn` must join the test explicitly:

```rust
let scope = encore::testing::current()?;
std::thread::spawn(move || {
    let _guard = scope.enter();
    // resource calls here belong to the test
});
```

`TestScope::scope(future)` does the same for a future polled on a shared runtime.

## Pub/Sub

Subscriptions don't run in tests. Read what was published, then run a subscription's handler on demand:

```rust
#[encore::test]
async fn signing_up_sends_a_welcome() -> Result<(), encore::Error> {
    signed_up("ada".to_string()).await?;
    let published = encore::testing::published(&SIGNUPS)?;
    assert_eq!(published.len(), 1);
    assert_eq!(published[0].data.user_id, "ada");
    assert_eq!(encore::testing::deliver(&WELCOME).await?, 1); // applies the filter; returns handled count
    Ok(())
}
```

`deliver` stops at the first handler error and returns it; the message is redelivered on the next call with `delivery_attempt` incremented. Retry policy and dead-lettering don't apply. You can also call the handler directly: `send_welcome(published[0].clone()).await?`.

## Secrets and config

```rust
#[encore::test]
async fn uses_overrides() -> Result<(), encore::Error> {
    encore::testing::set_secret(&API_KEY, "test-key")?;
    encore::testing::set_config(&CHECKOUT, serde_json::json!({ "max_items": 2, "payment_timeout": "30s" }))?;
    assert_eq!(*API_KEY.value(), "test-key");
    assert!(too_many(3));
    Ok(())
}
```

Overrides last for the one test. Shared test values go in `secrets.test.toml` and `<name>.test.config.toml`.

## Other services, HTTP handlers, cron

- No other service runs. Calls through `encore::services` or generated clients return `501 Not Implemented`. Put the call behind a trait you can fake, or write a system test.
- Test HTTP handlers in-process: call the handler function, or send a request to the router with `tower::ServiceExt::oneshot`.
- Cron jobs never run; call the handler. Metrics recording is a no-op. Awaiting `encore::shutdown::signal()` hangs.

## Fixtures

A fixture's setup runs once per test run; each test that loads it gets its own copy of the databases, buckets and Redis databases it left.

```rust
encore::fixture! {
    /// Two users.
    static TEAM = async {
        add_user("ada").await?;
        add_user("grace").await?;
        Ok(())
    };
    static BIGGER_TEAM: TEAM = async { add_user("linus").await?; Ok(()) };
}

#[tokio::test]
async fn lists_the_team() -> Result<(), Box<dyn std::error::Error>> {
    TEAM.load().await?; // before the test touches any resource
    assert_eq!(list_users().await?.len(), 2);
    Ok(())
}
```

- `static NAME for mod: PARENT = ...` makes it the fixture every `#[encore::test]` in the module (and below) loads. Choose another with `#[encore::test(fixture = TEAM)]`, or none with `fixture = none`. A plain `#[tokio::test]` there must call `NAME.load()` or `encore::testing::without_fixture()?` first.
- The setup returns `Result<(), encore::Error>`; map other SDK errors inside it.
- Topics, secrets and config are not saved in a fixture.

## System tests

A crate outside every service, with `encore.systest.json`, runs its tests against the whole app: services start on demand, subscriptions run in their services, and each test still has isolated data. Wait for async work with `encore::testing::system::settled().await?` (or `settled_with(SettleOptions::new().timeout(..))`), and inspect `system::telemetry().await?`. A custom HTTP client gets the base URL from `system::url("api")?` and must send `system::headers()?`. `published`, `deliver`, `set_secret` and `set_config` don't work in system tests. The `chromiumoxide` feature adds `system::browser()` for frontend tests.
