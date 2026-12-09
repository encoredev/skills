# Gateways and middleware in Rust

```shell
cargo add encore-dev@=<version> --features gateway   # in the service that hosts the gateway; the version `encore version` prints
cargo add tokio --features rt-multi-thread,macros
```

```rust
use encore::gateway::{self, async_trait, matcher, ContinueExt, Decision, HookError, Hooks, OnError, RequestExt, RequestView};
```

A service with a `"gateway"` section in `encore.service.json` runs only the gateway: its `main` calls `gateway::serve` instead of starting an HTTP server. It can still declare and use secrets, databases, Redis, topics and configs, and call other services. Enable the `gateway` feature on `encore-dev` in that service only.

## Authentication middleware

```rust
use std::time::Duration;

use encore::reqctx::Field;
use encore::secrets::Secret;
use encore::ErrCode;
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize, Clone)]
pub struct User {
    pub id: String,
    pub email: String,
}

/// The authenticated user, set by the edge gateway.
pub static CURRENT_USER: Field<User> = Field::new("user");

/// Signs session tokens. Rotate by setting a new value and letting old sessions expire.
static SESSION_KEY: Secret = Secret::new("SessionKey");

struct Auth;

#[async_trait]
impl gateway::Middleware for Auth {
    async fn on_request(&self, req: &RequestView) -> Result<Decision, HookError> {
        let Some(user) = verify(req.header("authorization"), &SESSION_KEY.value()).await else {
            return Ok(gateway::reject(ErrCode::Unauthenticated, "invalid token"));
        };
        Ok(gateway::proceed()
            .set_field(&CURRENT_USER, &user)?
            .attribute("user.id", user.id.clone())
            .into())
    }
}

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    encore::start()?; // logging, tracing, subscriptions
    gateway::serve([
        gateway::register("auth", Hooks::REQUEST, Auth)
            .matching(matcher::path_prefix("/api"))
            .timeout(Duration::from_secs(2))
            .on_error(OnError::FailClosed),
    ])
    .await?;
    Ok(())
}
```

- `register(name, hooks, middleware)`: `name` is kebab-case and unique. Only the listed hooks run: `Hooks::REQUEST`, `REQUEST_BODY`, `RESPONSE`, `RESPONSE_BODY`, `COMPLETE`, or `ALL`, combined with `|`.
- `on_request` returns `Ok(Decision)`: `gateway::proceed()` (with edits chained on, then `.into()`), `gateway::reject(code, msg)` (status from the code: 401, 403, 429, ...) or `gateway::respond(status, headers, body)`, for a redirect for example. `Err`, a panic or a timeout apply the `OnError` policy: `FailClosed` (default, 500/503) or `FailOpen`.
- `ContinueExt` (bring it into scope) edits the forwarded request: `set_header`, `add_header`, `del_header`, `attribute` (span attribute; never a secret), `skip(hooks)`, `set_field`, `unset_field`. Edits to `x-encore-*`, trace, CORS and framing headers fail the hook.
- `RequestExt` reads the request: `header`, `header_values`, `query`, `query_values`, `cookie`, `path_param`. `RequestView` also has `method`, `path`, `route`, `service`, `client_ip`.
- `.timeout(...)` covers `on_request` and `on_response` (default 5 s).
- Matchers in `gateway::matcher`: `path`, `path_prefix`, `path_glob`, `route`, `method`, `service`, `header`/`query`/`cookie` with `present()`, `absent()`, `equals`, `prefix`, `one_of`, `regex`, and `all_of`, `any_of`, `not`. They see the request as the client sent it.

## Other hooks

```rust
use encore::gateway::Completed;

struct AccessLog;

#[async_trait]
impl gateway::Middleware for AccessLog {
    fn on_complete(&self, done: &Completed) {
        tracing::info!(status = done.status, path = %done.request.path, "request done");
    }
}
// gateway::register("access-log", Hooks::COMPLETE, AccessLog)
```

`on_request_body`, `on_response_body` and `on_complete` are synchronous and run inline: never block in them; send work to a channel or `tokio::spawn`. `on_complete` runs one call at a time. `on_finish(req_id)` runs last for each request: drop per-request data kept in a `gateway::State<T>` there.

## Reading Request Context in a service

```rust
use encore::reqctx::Field;

static CURRENT_USER: Field<User> = Field::named("user"); // declared by the gateway service

async fn orders() -> Result<Json<Vec<Order>>, ApiError> {
    let Some(user) = CURRENT_USER.get() else {
        return Err(encore::Error::unauthenticated("not signed in").into());
    };
    // ...
}
```

`get()` reads the current OpenTelemetry context. `encore::run` runs each handler in its request's context; a service with its own server adds `encore::telemetry::http::layer()` (`encore-service`), or `CURRENT_USER.get()` returns `None` for every request.

## Request Context fields

- Declare a field once with `Field::new("kebab-name")`; bind it elsewhere, in any language, with `Field::named("name")` (or `Field::<User>::named("name")`). `T` must be `Serialize + DeserializeOwned`.
- `.pubsub()` carries the field on messages published while it is set (1 KiB limit). `.trace()` records it on spans as `encore.ctx.<name>`; never on secrets.
- Limits: 4 KiB per field, 8 KiB in total. Setting a field fails with `encore::reqctx::Error`, which doesn't convert into `encore::Error`.
- To set a field for outbound calls from a service: `CURRENT_USER.scope(&user, future)?.await`. To clear it: `future.with_context(CURRENT_USER.without())`.
- `encore::reqctx::extract(&cx, &headers)` and `inject(&cx, &mut headers)` move fields to and from headers for custom clients. Only inject into requests to the app's own services.

## Gotchas

- `serve` errors if the process wasn't started by Encore as a gateway, a name is invalid or duplicated, a middleware enables no hooks, or `serve` already ran.
- A gateway-hosting service can't declare `api` specs. Put endpoints in another service and route them with `expose` rules.
- Middleware only sees public requests the gateway routes. Service-to-service calls and Pub/Sub skip it, so services that need the user must still check `CURRENT_USER.get()`.
