# Authentication in Rust

```rust
use encore::gateway::{self, async_trait, matcher, ContinueExt, Decision, HookError, Hooks, RequestExt, RequestView};
use encore::reqctx::Field;
use encore::ErrCode;
```

The gateway service enables the `gateway` feature on `encore-dev`. Registration, matchers, hooks and `RequestView` are in `encore-gateway`.

## Gateway service

```rust
// edge/src/main.rs
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize, Clone)]
pub struct User {
    pub id: String,
    pub email: String,
}

pub static CURRENT_USER: Field<User> = Field::new("user").pubsub().trace();

struct Auth;

#[async_trait]
impl gateway::Middleware for Auth {
    async fn on_request(&self, req: &RequestView) -> Result<Decision, HookError> {
        let token = req
            .header("authorization")
            .and_then(|h| h.strip_prefix("Bearer "))
            .map(str::trim);
        let user = match token {
            Some(token) => verify_token(token).await.map_err(|e| HookError::failed(e.to_string()))?,
            None => None,
        };
        let Some(user) = user else {
            return Ok(gateway::reject(ErrCode::Unauthenticated, "invalid token"));
        };
        Ok(gateway::proceed()
            .set_field(&CURRENT_USER, &user)?
            .del_header("authorization") // services see the user, not the token
            .into())
    }
}

struct AdminOnly;

#[async_trait]
impl gateway::Middleware for AdminOnly {
    async fn on_request(&self, _req: &RequestView) -> Result<Decision, HookError> {
        // Hooks run in the request's context, so get() sees what Auth set.
        let admin = match CURRENT_USER.get() {
            Some(user) => is_admin(&user.id).await, // a lookup in the gateway's own store
            None => false,
        };
        if !admin {
            return Ok(gateway::reject(ErrCode::PermissionDenied, "admins only"));
        }
        Ok(gateway::proceed().into())
    }
}

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    encore::start()?; // logging, tracing, subscriptions
    gateway::serve([
        gateway::register("auth", Hooks::REQUEST, Auth).matching(matcher::any_of([
            matcher::path_prefix("/orders"),
            matcher::path_prefix("/admin"),
        ])),
        gateway::register("admin-only", Hooks::REQUEST, AdminOnly)
            .matching(matcher::path_prefix("/admin")),
    ])
    .await?;
    Ok(())
}
```

`verify_token` returns `Ok(None)` for a token it can't verify, and `Err` when it can't check at all (the key set is unreachable): the `Err` becomes a `HookError`, and the default `OnError::FailClosed` answers 500. `set_field` fails the hook past the size limits.

## Providers

**Any JWT issuer (Auth0, Okta, Cognito, WorkOS)** with the `jsonwebtoken` crate and the issuer's JWKS. Check the API of the crate version you add (`cargo add jsonwebtoken`):

```rust
use jsonwebtoken::{decode, decode_header, jwk::JwkSet, Algorithm, DecodingKey, Validation};
use tokio::sync::OnceCell;

const ISSUER: &str = "https://example.us.auth0.com/";
const AUDIENCE: &str = "https://api.example.com";
static JWKS: OnceCell<JwkSet> = OnceCell::const_new(); // fetched once per process

#[derive(Deserialize)]
struct Claims {
    sub: String,
    #[serde(default)]
    email: String,
}

async fn verify_token(token: &str) -> anyhow::Result<Option<User>> {
    let jwks = JWKS
        .get_or_try_init(|| async {
            reqwest::get(format!("{ISSUER}.well-known/jwks.json")).await?.error_for_status()?.json::<JwkSet>().await
        })
        .await?;
    let Ok(header) = decode_header(token) else { return Ok(None) };
    let Some(jwk) = header.kid.as_deref().and_then(|kid| jwks.find(kid)) else { return Ok(None) };
    let key = DecodingKey::from_jwk(jwk)?;
    let mut validation = Validation::new(Algorithm::RS256); // never the token's own `alg`
    validation.set_issuer(&[ISSUER]);
    validation.set_audience(&[AUDIENCE]);
    Ok(decode::<Claims>(token, &key, &validation)
        .ok()
        .map(|data| User { id: data.claims.sub, email: data.claims.email }))
}
```

The `OnceCell` keeps the first key set for the life of the process, so after the provider rotates its keys, new tokens fail until the gateway restarts. For production, refetch the set when a `kid` is missing, at most once a minute.

**Clerk and Firebase** tokens are JWTs too. Verify them with the same recipe, using the issuer, audience and key URL from the provider's documentation. For Clerk, also check the `azp` claim against your frontend origins.

**Session cookies.** `lookup_session` reads a database or Redis the gateway can reach (`encore-database`, `encore-redis`), or calls the service that owns the sessions:

```rust
struct Session;

#[async_trait]
impl gateway::Middleware for Session {
    async fn on_request(&self, req: &RequestView) -> Result<Decision, HookError> {
        let user = match req.cookie("session") {
            Some(id) => lookup_session(id).await.map_err(|e| HookError::failed(e.to_string()))?,
            None => None,
        };
        let Some(user) = user else {
            return Ok(gateway::respond(302, [("location", "/signin")], ""));
        };
        Ok(gateway::proceed().set_field(&CURRENT_USER, &user)?.into())
    }
}
```

## Read the user in a service

```rust
use encore::reqctx::Field;

static CURRENT_USER: Field<User> = Field::named("user"); // same JSON shape as the declaration

async fn invoices() -> Result<Json<serde_json::Value>, StatusCode> {
    let Some(user) = CURRENT_USER.get() else {
        return Err(StatusCode::UNAUTHORIZED);
    };
    Ok(Json(serde_json::json!({ "owner": user.id })))
}
```

`get()` reads the current OpenTelemetry context. `encore::run` runs each handler in its request's context; a service with its own server adds `encore::telemetry::http::layer()` (`encore-service`), or `get()` returns `None` for every request.

Act as a user for the calls a future makes: `CURRENT_USER.scope(&user, fut)?.await`. Clear it: `fut.with_context(CURRENT_USER.without())`, with `encore::opentelemetry::trace::FutureExt` in scope. `scope` fails with `encore::reqctx::Error` past the size limits.

## Tests

In a system test crate (with `encore.systest.json`), call the gateway with the test's headers:

```rust
use encore::testing::system;

#[tokio::test]
async fn rejects_requests_without_a_token() -> anyhow::Result<()> {
    let mut req = reqwest::Client::new().get(format!("{}/orders", system::url("edge")?));
    for (name, value) in system::headers()? {
        req = req.header(name, value);
    }
    // For the signed-in case: req = req.bearer_auth(test_token);
    assert_eq!(req.send().await?.status(), 401);
    Ok(())
}
```

In a service's own tests, run the code under test inside `CURRENT_USER.scope(&user, ...)`:

```rust
#[encore::test]
async fn lists_the_callers_invoices() -> anyhow::Result<()> {
    let grace = User { id: "grace".into(), email: "grace@example.com".into() };
    let Json(body) = CURRENT_USER.scope(&grace, invoices())?.await.unwrap();
    assert_eq!(body["owner"], "grace");
    Ok(())
}
```

## Gotchas

- `serve` errors unless the process was started as a gateway. The gateway service declares no `api`.
- Never call `.trace()` on a field that holds a token.
- `encore::reqctx::Error` doesn't convert into `encore::Error`: map it.
