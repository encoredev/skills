# Services in Python

The SDK is the `encore-dev` package, imported as `encore`. It needs Python 3.9 or later. Keep FastAPI, Django, Flask or whatever the service already uses.

Pin the SDK to the runtime version reported by `encore version`. A newer SDK can prevent `encore run` from starting.

```shell
uv add "encore-dev==$(encore version)"
```

For service calls with HTTPX, use `uv add "encore-dev[httpx]==$(encore version)"` instead.

## How Encore starts the service

Encore runs the service from its directory, through the package manager it finds there:

| Lockfile in the service directory | Command |
|---|---|
| `uv.lock` | `uv sync`, then `uv run --no-sync main.py` |
| `poetry.lock` | `poetry run python main.py` |
| `Pipfile.lock` or `Pipfile` | `pipenv run python main.py` |
| `pdm.lock` | `pdm run python main.py` |
| none | `python3 main.py` |

The entry point is `main.py`, or `app.py` when there is no `main.py`. Python-specific manifest fields:

- `"module": "app.server"` runs `python -m app.server` instead. It is a dotted module name, not a path.
- `"args": [...]` appends arguments to the derived command.
- `"dev": {"cmd": ["uv", "run", "python", "main.py"]}` replaces the command for `encore run`. Use it when the lockfile lives in a parent directory. `cmd` is an argument list, run without a shell.
- `"test": {"cmd": ["uv", "run", "pytest", "-x"]}` replaces `pytest` for `encore test`.
- `"build": {"docker": {"base_image": "python:3.12-slim"}}` picks the image's base. A `build` with a `cmd` also needs `start`.

Commit the lockfile: `encore build` installs the dependencies from it into the built service, with the same package manager.

## Serve the app with `encore.run`

`encore.run(app)` binds `encore.listen_addr()`, runs the ASGI lifespan, serves HTTP/1.1 and h2c, starts Pub/Sub subscriptions, traces each request with its Request Context, and drains on `SIGTERM`/`SIGINT`. It also attaches Encore's log handler to an unconfigured root logger, registers Encore's OpenTelemetry tracer provider unless the app registered one first, and adds Request Context extraction to the global propagator (`encore-observability`).

```python
# main.py
import encore
from fastapi import FastAPI

import resources  # noqa: F401  import every module that declares resources

app = FastAPI()


@app.get("/orders/health")
async def health() -> dict:
    return {"ok": True}


if __name__ == "__main__":
    encore.run(app)
```

- Flask (WSGI): `encore.run(a2wsgi.WSGIMiddleware(app))`. Install `a2wsgi`, and `flask[async]` for `async def` views.
- Django: pass the ASGI application from `config.asgi` to `encore.run(...)`. Set `DJANGO_SETTINGS_MODULE` before importing it.
- No HTTP (a Pub/Sub consumer): `encore.run()` with no app, in a worker's module (`encore-worker`). A service's main process must serve HTTP; a service without one sets `"api": false` and needs a worker.
- Options: `max_concurrency=`, `read_timeout=` (seconds, default 30), `threads=N` (free-threaded Python only), and `logging=`, `tracing=`, `server_spans=`, `signals=`, `subscriptions=` (all default `True`). With `signals=False`, call `encore.shutdown.begin()` to stop.
- The service receives the full request path, prefix included. Mount routes under the `http` spec's prefix.
- WebSockets are not supported by `encore.run` yet.

## Keep your own server

With Uvicorn or Gunicorn, bind `encore.listen_addr()` (`host:port`), start Encore in the lifespan, and wrap the app for tracing and Request Context:

```python
from contextlib import asynccontextmanager

import encore
import uvicorn
from encore import shutdown
from encore.server import asgi
from fastapi import FastAPI

import resources  # noqa: F401


@asynccontextmanager
async def lifespan(app: FastAPI):
    await encore.start()          # logging, OpenTelemetry globals, subscriptions on this loop
    try:
        yield
    finally:
        await shutdown.finish()   # after the server drained: close Encore's resources


app = FastAPI(lifespan=lifespan)
app.add_middleware(asgi.Middleware)

if __name__ == "__main__":
    host, _, port = encore.listen_addr().rpartition(":")
    uvicorn.run(app, host=host.strip("[]"), port=int(port))
```

- Uvicorn handles `SIGTERM`: it drains requests, then runs the lifespan shutdown. Importing `encore` installs no signal handler; it only shuts Encore down at interpreter exit.
- A server or loop that doesn't handle `SIGTERM` calls `encore.shutdown.watch_signals()` at startup.
- For WSGI, wrap with `encore.server.wsgi.Middleware(app)`.

## Calling other services

Use an `encore.clients` adapter. It resolves the base URL and propagates trace and Request Context:

```python
from encore.clients import httpx as clients

billing = clients.service_client("billing")   # module scope, string literal


async def invoices() -> list:
    response = await billing.get("/invoices")
    response.raise_for_status()
    return response.json()
```

| Adapter | Extra | `service_client()` | `sync_service_client()` |
|---|---|---|---|
| `encore.clients.httpx` | `encore-dev[httpx]` | `httpx.AsyncClient` | `httpx.Client` |
| `encore.clients.requests` | `encore-dev[requests]` | `requests.Session` | |
| `encore.clients.aiohttp` | `encore-dev[aiohttp]` | `aiohttp.ClientSession` | |
| `encore.clients.niquests` | `encore-dev[niquests]` | `niquests.AsyncSession` | `niquests.Session` |

- `service_client()` forwards keyword arguments to the client's constructor.
- `aiohttp` needs a running loop: create its client inside a coroutine, and drop the leading slash (`get("invoices")`).
- With any other client, build URLs from `encore.env.service("billing").url` (no trailing slash). Gateway and frontend URLs come from `encore.env.gateway("api").url` and `encore.env.frontend("web").url`.
- Pass the service name as a string literal and call the helper directly (ENC0038).

### Generated clients

List the target in `"clients": ["catalog"]`, run `encore gen clients`, and import from `encore_gen`:

```python
from encore.clients import CallError, unless_not_found
from encore_gen.clients import catalog


async def product(sku: str):
    return await unless_not_found(catalog.openapi.get_product(sku, timeout=2.0))
```

- One module per entry in the target's `api.specs`, named after the entry's `name` (default `openapi`, `graphql` or `grpc`). Each operation is an async function.
- Every call takes `timeout` (seconds, none by default) and `headers`. For shared settings, create `catalog.openapi.AsyncClient(timeout=10.0)` at module scope.
- OpenAPI and GraphQL clients need `encore-dev[httpx]`. gRPC clients need `encore-dev[grpc]` and Python 3.11+.
- Failures raise `CallError` with `.code` (`encore.errs.ErrCode`), `.message`, `.status` and `.details`.

## Gotchas

- Importing `encore` initializes the native runtime from Encore's configuration. Start code with `encore run`, `encore test` or `encore exec -- uv run python script.py`, not bare `python main.py`.
- Each process initializes its own runtime: never fork after `import encore` (Gunicorn `--preload`, `multiprocessing` with fork). `encore.run` serves from one process; scale with more instances.
- Turn off the framework's reloader (`uvicorn --reload`, Django `runserver`). `encore run` restarts the service on change.
- Import every module that declares a subscription before `encore.run` or `encore.start()` runs. A subscription in a module nobody imports never consumes.
- `asyncio` tasks and `asyncio.to_thread` keep trace and Request Context. For a `threading.Thread` or an executor, run the target through `contextvars.copy_context().run(fn)`.
