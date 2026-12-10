# APIs in Python

The service's web framework (FastAPI, Django, Flask, Starlette) owns routes, validation and error responses. `encore.service.json` only describes what the service serves (`api.specs`) and which gateway routes reach it (`api.expose`). Serve the app with `encore.run(app)`; see `encore-service`.

```python
import encore
from encore.errs import APIError, ErrCode      # error codes, for Encore-style error bodies
from encore.clients import CallError           # what generated clients raise
```

## HTTP passthrough

An `http` spec forwards everything at or below its prefix. The service receives the full path, prefix included, so mount the routes under it:

```python
# web/main.py, with {"type": "http", "prefix": "/web"}
import encore
from fastapi import APIRouter, FastAPI

router = APIRouter(prefix="/web")


@router.get("/hello/{name}")
async def hello(name: str) -> dict:
    return {"message": f"Hello {name}"}


app = FastAPI(docs_url="/web/docs", openapi_url="/web/openapi.json")
app.include_router(router)

if __name__ == "__main__":
    encore.run(app)
```

Keep FastAPI's docs URLs under the prefix too, or the gateway won't route them.

## OpenAPI from FastAPI

An `openapi` spec needs a file in the service directory, and every operation needs an `operationId` that is a valid identifier. FastAPI's generated IDs (`get_product_products__id__get`) are valid but become ugly client function names. Set them yourself:

```python
@app.get("/products/{id}", operation_id="get_product")
async def get_product(id: str) -> dict: ...
```

Write the document to the file the manifest names, and commit it. Run the export through Encore, since importing `main` imports `encore`:

```python
# export_openapi.py
import json

from main import app

with open("openapi.json", "w") as f:
    json.dump(app.openapi(), f, indent=2)
```

```shell
encore exec -- uv run python export_openapi.py
```

Keep path parameters whole segments (`/files/{name}`, not `/files/{name}.json`), or Encore rejects the document.

## gRPC and GraphQL

- **gRPC:** `encore.run` serves HTTP/2 without TLS (h2c), so an ASGI gRPC application, such as one built on `connectrpc`'s ASGI server, runs under it. Generated gRPC clients use `connectrpc` and `protobuf-py` and need Python 3.11+ (`encore-dev[grpc]`).
- **GraphQL:** mount your GraphQL library's ASGI app (Strawberry, Ariadne) at the spec's `path` (default `/graphql`). Keep the SDL file the manifest names in sync with the schema the library serves.

## Validation and errors

Validate request bodies with the framework. In FastAPI, a Pydantic model parameter answers 422 on bad input:

```python
from pydantic import BaseModel, Field


class NoteIn(BaseModel):
    title: str = Field(min_length=1, max_length=200)
```

Translate SDK errors into HTTP responses in the handler, such as `postgres.NoRowsError` to 404 and `objects.ObjectNotFound` to 404. To answer with Encore's error body (`{"code", "message", "details"}`), which generated clients decode into `CallError.code`, register a handler for `APIError`:

```python
from fastapi import Request
from fastapi.responses import JSONResponse


@app.exception_handler(APIError)
async def encore_error(request: Request, err: APIError) -> JSONResponse:
    return JSONResponse(
        {"code": err.code.value, "message": err.message, "details": None},
        status_code=err.code.http_status,
    )


@app.get("/notes/{note_id}")
async def get_note(note_id: int) -> dict:
    row = await db.query("SELECT * FROM note WHERE id = $1", note_id).first()
    if row is None:
        raise APIError(ErrCode.NOT_FOUND, "note not found")
    return row
```

`encore.run` does not turn `APIError` into a response by itself; only gateway middleware does. Without a handler, callers' `CallError.code` comes from the HTTP status (404 is `NOT_FOUND`).

## Receiving webhooks

Verify the signature over the raw bytes before parsing JSON:

```python
import hashlib
import hmac
import json

from encore.secrets import Secret
from fastapi import HTTPException, Request

# Signing secret from the Acme dashboard, Settings > Webhooks. Rotate there.
webhook_secret = Secret[str]("AcmeWebhookSecret")


@app.post("/webhooks/acme")
async def acme_webhook(request: Request) -> dict:
    body = await request.body()
    expected = hmac.new(webhook_secret.value.encode(), body, hashlib.sha256).hexdigest()
    if not hmac.compare_digest(expected, request.headers.get("x-acme-signature", "")):
        raise HTTPException(status_code=401, detail="bad signature")
    event = json.loads(body)
    return {"received": event.get("id")}
```

- Use the provider's SDK verifier where one exists, such as Stripe's `stripe.Webhook.construct_event(body, sig, secret)` with the `Stripe-Signature` header. Pass it `await request.body()`, not a re-serialized dict.
- Expose the webhook path on the gateway.
- `encore.run` waits up to `read_timeout` (30 s) for each body chunk.

## Gotchas

- Sync Django or Flask views can't `await` the SDK. Use `async def` views, or wrap the SDK call in an `async def` helper and run it with `asgiref.sync.async_to_sync(helper)(...)`. Passing the method itself (`async_to_sync(db.exec)`) is a method value, which Encore rejects (ENC0034).
- Keep blocking work out of `async def` handlers. Use `asyncio.to_thread`, which keeps trace and Request Context.
- Mark fields sensitive in the spec (`x-encore: {sensitive: true}` in OpenAPI), not in Python. `encore.Sensitive` applies only to Pub/Sub payload types.
