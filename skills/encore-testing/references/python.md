# Testing in Python

`encore test` runs `pytest` in each Python service's directory through its package manager (`uv run pytest` with a `uv.lock`, `python3 -m pytest` without a lockfile). A service with test files or pytest configuration needs `pytest` in its dev dependencies, unless its manifest sets its own `test.cmd`; one with neither passes without it. `--coverage` also needs `coverage` in the service's dev dependencies: without it the service gets no coverage, and the tests' result stands. Encore's pytest plugin ships with `encore-dev` and loads itself, so `pytest` run directly from an editor also works: it finds the app and starts the daemon with `encore` on `PATH`.

```python
from encore import testing
from encore.testing import system   # system test suites only
```

## Set up pytest

```toml
# pyproject.toml
[dependency-groups]
dev = ["pytest>=8", "pytest-asyncio>=0.24"]

[tool.pytest.ini_options]
asyncio_mode = "auto"      # every async def test and fixture runs on asyncio
testpaths = ["tests"]
pythonpath = ["."]         # tests import service modules as main.py does
```

```shell
uv add --dev pytest pytest-asyncio httpx2  # httpx2: the client Starlette's TestClient uses (older Starlette uses httpx)
encore test                                   # every service and suite
encore test --services orders uv run pytest -k create -x
```

## Isolated resources

Each test gets its own database clone (migrations applied), bucket prefix, Redis namespace and Pub/Sub recording, created on first use and dropped afterwards. Use the module-level declarations as the service does:

```python
# tests/test_orders.py
from db import db
from orders import create_order


async def test_create_order() -> None:
    order_id = await create_order("ada", 1200)
    row = await db.query("SELECT customer FROM orders WHERE id = $1", order_id).one()
    assert row["customer"] == "ada"
```

A resource used outside a test (at import, or in a `session`- or `module`-scoped fixture) raises. Function-scoped fixtures, tasks and threads started by the test belong to it. For a thread started elsewhere, enter `with testing.current():`.

## Shared starting state

```python
import pytest
from encore import testing

from db import db


async def seed() -> None:
    await db.exec("INSERT INTO users (name) VALUES ('ada'), ('grace')")


SEEDED = testing.Fixture("users.seeded", setup=seed)


@pytest.mark.encore(fixture=SEEDED)
async def test_lists_users() -> None:
    rows = await db.query("SELECT name FROM users ORDER BY name").all()
    assert [r["name"] for r in rows] == ["ada", "grace"]
```

Setup runs once per run and is snapshotted for each test that loads it. Apply the marker to a test, class or module (`pytestmark = ...`); `fixture=None` opts out; `parent=` layers fixtures; `await SEEDED.load()` works before a test's first resource use.

## Pub/Sub

Unit tests record published messages instead of delivering them:

```python
from encore import testing

from events import OrderPlaced, orders
from subscriptions import send_receipts


async def test_receipt_sent() -> None:
    await orders.publish(OrderPlaced(order_id=1, total=100), attributes={"region": "eu"})  # send_receipts filters on region

    [message] = testing.published(orders)
    assert message.data.order_id == 1

    handled = await testing.deliver(send_receipts)
    assert handled == 1
```

`deliver` runs the handler on undelivered messages in order, applying the subscription's filter. It re-raises the first handler exception, and a later `deliver` retries with `delivery_attempt` incremented. Retry policies and dead letters don't apply.

## Secrets, config and environment

- Secrets come from the committed `secrets.test.toml` (placeholders only); a gitignored `secrets.test.user.toml` overrides it. Override one test with `testing.set_secret(stripe_key, "sk_test_x")`.
- Configs use their `test` overlay (`<name>.test.config.toml`). Override with `testing.set_config(checkout, Checkout(max_items=2))`.
- `encore.env.app_meta().environment.type` is `"test"`.

## Framework apps

Test HTTP handlers with the framework's client. Under test, `encore.start()` starts no subscriptions and registers no tracer provider, so the lifespan runs safely:

```python
from fastapi.testclient import TestClient

from main import app


def test_get_missing_note() -> None:
    with TestClient(app) as client:
        assert client.get("/notes/999").status_code == 404
```

Other services are not running: calls through `encore.clients` clients return 501. Mock them, for example with `respx` for httpx or `unittest.mock.patch` on a generated client function.

## System tests

A directory with an `encore.systest.json` (`{}` is enough) and a `pyproject.toml` is a suite. Its tests call the whole app; services start on demand and subscriptions run:

```python
# systests/test_checkout.py
from encore.clients import httpx as clients
from encore.storage import postgres
from encore.testing import system

orders = clients.service_client("orders")
billing = postgres.Database.named("billing")


async def test_order_charges_card() -> None:
    response = await orders.post("/orders", json={"sku": "tee", "qty": 2})
    assert response.status_code == 200
    await system.settled()            # wait for Pub/Sub work this test triggered
    row = await billing.query(
        "SELECT amount FROM charges WHERE order_id = $1", response.json()["id"]
    ).one()
    assert row["amount"] == 4000
```

- `system.settled(timeout=None)`, `system.telemetry()`, `system.url("api")` with `system.headers()` for custom clients, `system.browser()`; `sync_*` variants for tools with their own loop.
- `testing.published`, `testing.deliver`, `set_secret` and `set_config` raise in system tests.
- `"data": "shared"` in `encore.systest.json` shares data with background workers.

## Gotchas

- Run tests through `encore test` or plain `pytest` with the plugin, not `python -m unittest`: importing app modules needs the runtime. `ENCORE_TEST=0` disables the plugin; `ENCORE_TEST=1` enables it for another runner.
- Turn on `asyncio_mode = "auto"` or mark async tests with `@pytest.mark.asyncio`. Without either, pytest won't run them.
- Data from `encore run` and from seed scripts is not in test databases. Seed with a migration or a `testing.Fixture`.
