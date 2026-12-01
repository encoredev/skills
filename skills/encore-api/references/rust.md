# APIs in Rust

```rust
use encore::{ErrCode, Error};
```

The Rust SDK has no API framework. Serve routes with axum (or the app's framework) on `ENCORE_LISTEN_ADDR`, as `encore-service` shows. The specs in `encore.service.json` describe what that router serves; nothing in Rust code declares a route to Encore.

## HTTP passthrough

The service receives the request path unchanged, prefix included. Route the full path:

```rust
// encore.service.json: "specs": [{ "type": "http", "prefix": "/web" }]
let web = Router::new()
    .route("/", get(index))
    .route("/items/{id}", get(item));
let app = Router::new().nest("/web", web);
```

## OpenAPI

Implement each operation at the spec's path. The `operationId` names the endpoint in traces and generated clients. Routes missing from `api.expose` stay internal but other services can still call them, so check auth in the handler when it matters.

## Errors

`encore::Error` is `{ code: ErrCode, message: String }`. Constructors: `Error::new(code, msg)`, `internal`, `invalid_argument`, `not_found`, `unavailable`, `unauthenticated`. Use `Error::new(ErrCode::AlreadyExists, ...)` and so on for the other codes. It does not implement axum's `IntoResponse`; wrap it:

```rust
use axum::http::StatusCode;
use axum::response::{IntoResponse, Response};
use axum::Json;
use encore::storage::postgres::{self, DatabaseError, ErrorCode};

pub struct ApiError(Error);

impl From<Error> for ApiError {
    fn from(err: Error) -> Self {
        Self(err)
    }
}

// SDK resource errors don't convert into encore::Error. Map them once, here.
impl From<postgres::Error> for ApiError {
    fn from(err: postgres::Error) -> Self {
        match err {
            postgres::Error::NoRows => Self(Error::not_found("no such row")),
            postgres::Error::Database(DatabaseError { code: ErrorCode::UniqueViolation, .. }) => {
                Self(Error::new(ErrCode::AlreadyExists, "already exists"))
            }
            err => Self(Error::internal(err.to_string())),
        }
    }
}

impl IntoResponse for ApiError {
    fn into_response(self) -> Response {
        let status = match self.0.code {
            ErrCode::InvalidArgument | ErrCode::FailedPrecondition | ErrCode::OutOfRange => StatusCode::BAD_REQUEST,
            ErrCode::Unauthenticated => StatusCode::UNAUTHORIZED,
            ErrCode::PermissionDenied => StatusCode::FORBIDDEN,
            ErrCode::NotFound => StatusCode::NOT_FOUND,
            ErrCode::AlreadyExists | ErrCode::Aborted => StatusCode::CONFLICT,
            ErrCode::ResourceExhausted => StatusCode::TOO_MANY_REQUESTS,
            ErrCode::Unimplemented => StatusCode::NOT_IMPLEMENTED,
            ErrCode::Unavailable => StatusCode::SERVICE_UNAVAILABLE,
            ErrCode::DeadlineExceeded => StatusCode::GATEWAY_TIMEOUT,
            _ => StatusCode::INTERNAL_SERVER_ERROR,
        };
        let message = if status.is_server_error() {
            tracing::error!(err = %self.0, "request failed");
            "internal error".to_string() // keep internals out of responses
        } else {
            self.0.message
        };
        (status, Json(serde_json::json!({ "code": format!("{:?}", self.0.code), "message": message }))).into_response()
    }
}
```

Handlers then return `Result<_, ApiError>` and use `?` on SDK calls.

## Validation

Serde checks shape, not meaning. Validate after deserializing, and return `invalid_argument`:

```rust
#[derive(Deserialize)]
struct CreateUser {
    email: String,
}

async fn create_user(Json(req): Json<CreateUser>) -> Result<(StatusCode, Json<User>), ApiError> {
    let email = req.email.trim().to_lowercase();
    if !email.contains('@') {
        return Err(Error::invalid_argument("email is not valid").into());
    }
    let row = DB
        .query_one("INSERT INTO users (email) VALUES ($1) RETURNING id", &[&email])
        .await?;
    Ok((StatusCode::CREATED, Json(User { id: row.get("id"), email })))
}
```

Add `#[serde(deny_unknown_fields)]` to reject unexpected fields. Axum's `Json` extractor rejects a body without `content-type: application/json`.

## Receiving webhooks

Take the raw body as `Bytes`, verify the signature over those bytes, then parse. Keep the signing key in a secret (`encore-secret`):

```rust
use axum::body::Bytes;
use axum::http::{HeaderMap, StatusCode};
use encore::secrets::Secret;
use hmac::{Hmac, KeyInit, Mac};
use sha2::Sha256;

/// Signs GitHub webhook payloads. Set in the repository's webhook settings; rotate there.
static GITHUB_WEBHOOK_SECRET: Secret = Secret::new("GitHubWebhookSecret");

async fn github_webhook(headers: HeaderMap, body: Bytes) -> StatusCode {
    let Some(signature) = headers
        .get("x-hub-signature-256")
        .and_then(|v| v.to_str().ok())
        .and_then(|v| v.strip_prefix("sha256="))
        .and_then(|v| hex::decode(v).ok())
    else {
        return StatusCode::UNAUTHORIZED;
    };
    let mut mac = Hmac::<Sha256>::new_from_slice(GITHUB_WEBHOOK_SECRET.value().as_bytes())
        .expect("HMAC takes any key length");
    mac.update(&body);
    if mac.verify_slice(&signature).is_err() {
        return StatusCode::UNAUTHORIZED; // constant-time comparison
    }
    let Ok(event) = serde_json::from_slice::<PushEvent>(&body) else {
        return StatusCode::BAD_REQUEST;
    };
    // Handle `event` idempotently: providers redeliver.
    StatusCode::NO_CONTENT
}
```

Expose the webhook path on a gateway. To give the provider its URL, build it with `format!("{}/webhooks/github", encore::gateways::url("api"))`.

## gRPC

Serve the `grpc` spec's services with tonic on the same address, and drain on shutdown:

```rust
let addr: std::net::SocketAddr = std::env::var("ENCORE_LISTEN_ADDR")?.parse()?;
tonic::transport::Server::builder()
    .add_service(UserServiceServer::new(Users))
    .serve_with_shutdown(addr, encore::shutdown::signal())
    .await?;
std::process::exit(encore::shutdown::drained().await.code());
```

## Sensitive fields

The spec marks sensitive endpoints and fields for HTTP, OpenAPI, gRPC and GraphQL. For Pub/Sub message types, derive `encore::Schema` and mark fields `#[encore(sensitive)]` (`encore-pubsub`).

## Gotchas

- `postgres::Error`, `objects::Error`, `clickhouse::Error` and `reqctx::Error` don't convert into `encore::Error`, so a bare `?` doesn't compile in a function returning `encore::Error`. Map with `.map_err(|e| encore::Error::internal(e.to_string()))` or a `From` impl on your own error type.
- Redis, Pub/Sub, config and generated-client calls already return `encore::Error` (or convert into it).
- `ErrCode` has no HTTP status method in the public API. Map it yourself, as above.
