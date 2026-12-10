# Config and app metadata in Python

```python
from encore.config import Config, Max, MaxItems, MaxLen, Min, MinItems, MinLen, Pattern
from encore.env import app_meta
```

## Declare

Describe the value with a dataclass (or `TypedDict`, or `Enum`), and declare the config at module scope with its type argument:

```python
# orders/settings.py
from dataclasses import dataclass, field
from datetime import timedelta
from typing import Annotated, Literal, Optional

from encore.config import Config, Max, Min, Pattern


@dataclass
class Checkout:
    max_items: Annotated[int, Min(1), Max(500)]
    currency: Annotated[str, Pattern("^[A-Z]{3}$")] = "USD"
    payment_timeout: timedelta = timedelta(seconds=90)
    mode: Literal["live", "test"] = "test"
    coupon_banner: Optional[str] = None
    regions: list[str] = field(default_factory=list)


checkout = Config[Checkout]("checkout")
```

`Config[T](name, *, scope="service", tags=None)`:

- `name` is a string literal and an identifier. The type argument is required; without it, `.value` raises `TypeError`.
- `scope="shared"` or `"global"` puts the files beside `encore.app.json`. A service-scoped config must be declared inside a service.
- Field types: `str`, `int`, `float`, `bool`, `Literal`, `Optional`, `Enum`, `list[...]`, `dict[str, ...]`, nested dataclasses and `TypedDict`s, `typing.Any`, `timedelta` (written `"30s"`, `"1h30m"`), and `Secret[str]`.
- Constraints are `Annotated` markers: `Min`/`Max` (numbers), `MinLen`/`MaxLen`/`Pattern` (strings), `MinItems`/`MaxItems` (lists). They only inform Encore's checks; at run time they do nothing.
- A field with a default, or an `Optional` field, may be left out of the files.

```toml
# orders/checkout.config.toml
max_items = 100
regions = ["eu", "us"]
```

```toml
# orders/checkout.production.config.toml
max_items = 500
payment_timeout = "30s"
mode = "live"
```

## Read

```python
def check_cart(items: list) -> None:
    settings = checkout.value          # one snapshot for this whole operation
    if len(items) > settings.max_items:
        raise ValueError(f"at most {settings.max_items} items")
```

- `.value` returns an instance of your type and never fails at run time: Encore validates every value before the service starts.
- Each read returns the newest snapshot. Bind it to a local variable for a consistent view.
- Read `.value` or call `.on_change()` on the declaration. Passing the `Config` object around is an error.

## React to changes

Under `encore run`, values change without a restart when a file is edited. A deployed environment gets new values with its next deploy. Register a listener to react:

```python
import logging

log = logging.getLogger(__name__)


def log_change(value: Checkout) -> None:
    log.info("checkout config changed", extra={"max_items": value.max_items})


stop_listening = checkout.on_change(log_change)
```

The callback runs on a background thread with the latest value. Keep it quick and thread-safe; exceptions are logged. Call the returned function to stop.

## Test

Tests use each config's `test` overlay (`checkout.test.config.toml`). Override one test's value with `encore.testing.set_config(checkout, Checkout(max_items=2))`, or with its JSON form as a dict. The value is validated against the schema. System tests can't override; they read the overlay.

## App metadata

```python
from encore.env import app_meta


def is_production() -> bool:
    return app_meta().environment.type == "production"
```

`app_meta()` is cached and returns:

- `environment.name` (`"local"` under `encore run`), `environment.type` (`"production"`, `"development"`, `"ephemeral"` or `"test"`; `"development"` under `encore run`, `"test"` under `encore test`), `environment.cloud` (`"aws"`, `"gcp"`, `"azure"`, `"encore"` or `"local"`).
- `app_id`, `app_slug`, `build.revision`, `deploy.id`, `deploy.time`, `deploy.hosted_services`, `deploy.worker` (the worker's name, `None` in the main process).

`encore.env.gateway("api").url` and `encore.env.frontend("web").url` give a gateway's or frontend's URL, with `origins` beside it. Pass the name as a string literal, in a direct call inside a service.

Branch on `environment.type`, not `environment.name`, so new environments behave like others of their type.

## Gotchas

- `app_meta().environment.type` uses `"ephemeral"` for preview environments, while config overlays use the file name `<name>.preview.config.toml`.
- A secret field's default names the secret: `api_key: Secret[str] = Secret[str]("StripeKey")`. Declare that secret too, with the config's scope. Secret fields can't sit inside lists, dicts or non-optional unions.
- `dict` field keys must be `str`.
