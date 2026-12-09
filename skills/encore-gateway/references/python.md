# Gateways in Python

A service-hosted gateway is a Python service whose `encore.service.json` has a `gateway` section and no `api`. Its program serves middleware and nothing else.

```python
from encore import gateway, reqctx
from encore.errs import ErrCode
from encore.gateway import match
```

## Serve the middleware

The entry point awaits `encore.start()`, then `gateway.serve(...)` with the middleware in order. This replaces `encore.run(app)`: the service has no ASGI app.

```python
# edge/main.py
import asyncio
from dataclasses import dataclass

import encore
from encore import gateway, reqctx
from encore.errs import ErrCode
from encore.gateway import match


@dataclass
class User:
    id: str
    email: str


current_user = reqctx.Field[User]("user")


class Auth(gateway.Middleware):
    match = match.path_prefix("/api")

    async def on_request(self, req: gateway.Request) -> None:
        user = await verify_token(req.header("authorization"))
        if user is None:
            raise gateway.reject(ErrCode.UNAUTHENTICATED, "invalid token")
        req.set(current_user, user)


async def main() -> None:
    await encore.start()
    await gateway.serve(Auth())


if __name__ == "__main__":
    asyncio.run(main())
```

`gateway.serve` handles `SIGTERM` itself, lets running hooks finish while the gateway drains, and returns once shutdown completes. Call it once per process. It raises `GatewayError` if the process is not a gateway or the middleware is invalid (duplicate names, a bad regex).

## Hooks

Subclass `gateway.Middleware` and define only the hooks you need, as `async` methods. A misspelled `on_*` method raises `TypeError` when the class is defined.

| Hook | Signature | Use |
|---|---|---|
| `on_request` | `(self, req: Request) -> None` | Read and edit headers, set Request Context, reject or answer |
| `on_request_body` | `(self, req, chunk: bytes, end: bool)` | Observe request body chunks |
| `on_response` | `(self, req, resp: Response)` | Edit response headers; runs in reverse order |
| `on_response_body` | `(self, req, chunk: bytes, end: bool)` | Observe response body chunks |
| `on_complete` | `(self, done: Completed)` | Log, meter or bill, off the request path |

`Request` reads lazily: `method`, `host`, `path`, `route`, `service`, `path_param(name)`, `client_ip`, `header(name)`, `header_values(name)`, `query(name)`, `cookie(name)`. It edits with `set_header`, `add_header`, `del_header`, `set_attributes({...})` (span attributes), `skip(gateway.Hook.RESPONSE | gateway.Hook.COMPLETE)`, and `req.state` (per-request data shared between this middleware's hooks). `Completed` has `request`, `status`, `rejected_by`, `error`, `received`, `duration`, `upstream_duration` and the body sizes.

## Answer early

Raise from `on_request`:

```python
raise gateway.reject(ErrCode.PERMISSION_DENIED, "admins only")   # Encore error body
raise gateway.respond(302, {"location": "/login"})               # custom response
raise gateway.reject(ErrCode.RESOURCE_EXHAUSTED, "slow down").with_header("retry-after", "10")
```

Raising `encore.errs.APIError(code, message)` behaves like `gateway.reject`.

## Settings

Set as class attributes, or per instance in `__init__`:

```python
from datetime import timedelta


class RateLimit(gateway.Middleware):
    timeout = timedelta(milliseconds=200)
    on_error = gateway.ErrorPolicy.FAIL_OPEN

    def __init__(self, name: str, prefix: str) -> None:
        self.name = name
        self.match = match.path_prefix(prefix)

    async def on_request(self, req: gateway.Request) -> None: ...
```

- `name`: kebab-case, unique in the gateway. Defaults to the class name in kebab-case (`RateLimit` is `rate-limit`).
- `match`: which requests reach Python. `None` matches all.
- `timeout`: for `on_request` and `on_response`. Default 5 seconds.
- `on_error`: `ErrorPolicy.FAIL_CLOSED` (default; 503 on timeout or overload, 500 on an exception) or `ErrorPolicy.FAIL_OPEN`. Keep authentication fail-closed.

## Matchers

From `encore.gateway.match`; Encore evaluates them before calling Python:

```python
admin = match.path_prefix("/admin") & ~match.header("x-internal", match.present())
api_writes = match.all_of(match.path_glob("/api/**"), match.method("POST", "PUT", "DELETE"))
one_route = match.route("GET", "/users/{id}")
```

Paths: `path`, `path_prefix`, `path_glob` (`*` one segment, `**` any), `route(method, template)`, `method`, `service`. Fields: `header`, `query`, `cookie`, with `present()`, `absent()`, `equals(v)`, `prefix(v)`, `one_of(...)`, `regex(re2)`. Combine with `all_of`, `any_of`, `not_`, or `&`, `|`, `~`.

## Request Context in services

Read a field the gateway set from any service. Reference it by name, with the same value type:

```python
from dataclasses import dataclass

from encore import reqctx
from fastapi import FastAPI, HTTPException

app = FastAPI()


@dataclass
class User:
    id: str
    email: str


current_user = reqctx.Field[User].named("user")


@app.get("/api/orders")
async def list_orders() -> dict:
    user = current_user.get()        # None when unset
    if user is None:
        raise HTTPException(status_code=401, detail="unauthenticated")
    return {"user_id": user.id}
```

- Declare a field once: `reqctx.Field[T]("name", pubsub=False, trace=False)`. `pubsub=True` carries it on messages published while set; `trace=True` records `encore.ctx.<name>` on spans.
- The name is kebab-case and unique in the app. `T` follows the config type rules: a dataclass, `TypedDict`, `Enum`, `str`, `int`, `float`, `bool`, lists and `dict[str, ...]`. A value that fails to decode reads as `None`, with a warning.
- Set or clear a field for outbound calls with `with current_user.set(user):` and `with current_user.unset():`.
- Services receive fields when served with `encore.run`, or wrapped in `encore.server.asgi.Middleware` / `encore.server.wsgi.Middleware`. Fields go out only through `encore.services` clients and generated clients.
- One field encodes to at most 4 KiB (1 KiB with `pubsub=True`), all fields to 8 KiB. Larger values raise `ValueError`.

## Gotchas

- Hooks run on the loop that awaits `gateway.serve`. Move blocking work to `asyncio.to_thread`.
- `req.set`, `req.unset` and `req.skip` work only in `on_request`. Edits are dropped if the hook fails or answers the request.
- Middleware sees only public requests the gateway routes. Service-to-service calls, Pub/Sub pushes, unexposed paths and CORS preflights skip it.
- `x-encore-*` headers are hidden, and edits to trace, CORS and framing headers are refused.
- Look up a gateway's public URL with `encore.gateways.url("api")` (a string literal).
