# Authentication in Python

```python
from encore import gateway, reqctx
from encore.errs import ErrCode
from encore.gateway import match
from encore.secrets import Secret
```

Hooks, settings, matchers and the `Request` API are in `encore-gateway`.

## Gateway service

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


current_user = reqctx.Field[User]("user", pubsub=True, trace=True)


class Auth(gateway.Middleware):
    match = match.path_prefix("/orders") | match.path_prefix("/admin")

    async def on_request(self, req: gateway.Request) -> None:
        header = req.header("authorization") or ""
        token = header[len("Bearer "):].strip() if header.startswith("Bearer ") else ""
        user = await verify_token(token) if token else None
        if user is None:
            raise gateway.reject(ErrCode.UNAUTHENTICATED, "invalid token")
        req.set(current_user, user)
        req.del_header("authorization")  # services see the user, not the token


class AdminOnly(gateway.Middleware):
    match = match.path_prefix("/admin")

    async def on_request(self, req: gateway.Request) -> None:
        user = req.get(current_user)
        if user is None or not await is_admin(user.id):  # a lookup in the gateway's own store
            raise gateway.reject(ErrCode.PERMISSION_DENIED, "admins only")


async def main() -> None:
    await encore.start()
    await gateway.serve(Auth(), AdminOnly())  # on_request runs in this order


if __name__ == "__main__":
    asyncio.run(main())
```

Keep `on_error` at the default, `ErrorPolicy.FAIL_CLOSED`. `req.set` raises `ValueError` past the size limits, which fails the request closed.

## Providers

Hooks run on the event loop that awaits `gateway.serve`. The libraries below block on network calls, so run them in `asyncio.to_thread`.

Each recipe defines the `verify_token` the gateway calls, in the gateway service. It returns a `User`, or `None` for a token it can't verify.

**Any JWT issuer (Auth0, Okta, Cognito, WorkOS)** with PyJWT's `PyJWKClient` (`pip install "pyjwt[crypto]"`):

```python
import asyncio

import jwt

ISSUER = "https://example.us.auth0.com/"
AUDIENCE = "https://api.example.com"
jwks = jwt.PyJWKClient(ISSUER + ".well-known/jwks.json")  # caches the key set


def _verify(token: str) -> User | None:
    try:
        key = jwks.get_signing_key_from_jwt(token)
        claims = jwt.decode(token, key.key, algorithms=["RS256"], audience=AUDIENCE, issuer=ISSUER)
    except jwt.PyJWTError:
        return None
    return User(id=claims["sub"], email=claims.get("email", ""))


async def verify_token(token: str) -> User | None:
    return await asyncio.to_thread(_verify, token)
```

**Firebase Authentication** with `firebase_admin`:

```python
import functools
import json

import firebase_admin
from firebase_admin import auth, credentials
from encore.secrets import Secret

service_account = Secret[str]("FirebaseServiceAccount")


@functools.cache
def _app() -> firebase_admin.App:  # initialized on first use, after encore.start()
    return firebase_admin.initialize_app(credentials.Certificate(json.loads(service_account.value)))


def _verify(token: str) -> User | None:
    app = _app()  # outside the try: a missing or bad secret raises, not a silent 401
    try:
        decoded = auth.verify_id_token(token, app=app)
    except (ValueError, auth.InvalidIdTokenError, auth.ExpiredIdTokenError):
        return None
    return User(id=decoded["uid"], email=decoded.get("email", ""))


async def verify_token(token: str) -> User | None:
    return await asyncio.to_thread(_verify, token)
```

A failure to fetch Google's certificates raises another error, which fails the request closed.

**Clerk:** its session tokens are JWTs signed with keys from your Clerk instance's JWKS. Use Clerk's Python SDK, or the JWKS recipe with the Clerk issuer, and check the `azp` claim against your frontend origins.

**Session cookies.** `lookup_session` reads a database or Redis the gateway can reach (`encore-database`, `encore-redis`), or calls the service that owns the sessions:

```python
class Session(gateway.Middleware):
    match = match.path_prefix("/app")

    async def on_request(self, req: gateway.Request) -> None:
        session_id = req.cookie("session")
        user = await lookup_session(session_id) if session_id else None
        if user is None:
            raise gateway.respond(302, {"location": "/signin"})
        req.set(current_user, user)
```

## Read the user in a service

```python
# billing/main.py
from dataclasses import dataclass

import encore
from encore import reqctx
from fastapi import FastAPI, HTTPException


@dataclass
class User:
    id: str
    email: str


current_user = reqctx.Field[User].named("user")  # same JSON shape as the declaration
app = FastAPI()


@app.get("/invoices")
async def invoices() -> dict:
    user = current_user.get()
    if user is None:
        raise HTTPException(status_code=401, detail="unauthenticated")
    return {"owner": user.id}


if __name__ == "__main__":
    encore.run(app)
```

Fields are available under `encore.run(app)`, or with `encore.server.asgi.Middleware` / `encore.server.wsgi.Middleware` (`encore-service`). A value that fails to decode reads as `None`, with a warning.

Act as a user, or clear it, for the calls a block makes: `with current_user.set(User(id="system", email="")):` and `with current_user.unset():`.

## Tests

In a system test suite (a directory with `encore.systest.json`):

```python
import httpx
from encore import reqctx
from encore.clients import httpx as clients
from encore.testing import system

current_user = reqctx.Field[User].named("user")
billing = clients.service_client("billing")


async def test_rejects_requests_without_a_token() -> None:
    async with httpx.AsyncClient(timeout=None) as http:
        res = await http.get(f"{system.url('edge')}/orders", headers=system.headers())
    assert res.status_code == 401


async def test_accepts_a_valid_token() -> None:
    headers = {**system.headers(), "authorization": f"Bearer {TEST_TOKEN}"}
    async with httpx.AsyncClient(timeout=None) as http:
        res = await http.get(f"{system.url('edge')}/orders", headers=headers)
    assert res.status_code == 200


async def test_billing_lists_the_callers_invoices() -> None:
    with current_user.set(User(id="grace", email="grace@example.com")):
        res = await billing.get("/invoices")
    assert res.json()["owner"] == "grace"
```

In a service's own tests, wrap the code under test in `with current_user.set(user):`.

## Gotchas

- `gateway.serve` replaces `encore.run(app)` in the gateway service: await `encore.start()` first, and serve no ASGI app there.
- `reject` and `respond` are raised, not returned.
- `req.set`, `req.unset` and `req.del_header` work only in `on_request`.
- Never set `trace=True` on a field that holds a token.
- Give a plain `httpx.AsyncClient` in a system test `timeout=None`. It keeps httpx's 5 s default, which a service's cold start can exceed; the SDK's `service_client` has no timeout there.
