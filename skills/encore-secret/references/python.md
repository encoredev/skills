# Secrets in Python

```python
from encore.secrets import Secret
```

## Declare

Assign at module scope with the `[str]` type argument:

```python
# billing/keys.py  (not secrets.py: that name hides Python's own secrets module)
from encore.secrets import Secret

stripe_key = Secret[str](
    "StripeKey",
    description="Stripe restricted key. Issued in the Stripe dashboard; rotate under Developers > API keys.",
)
signing_key = Secret[str]("SigningKey", scope="shared")
sentry_dsn = Secret[str]("SentryDSN", scope="global")
```

`Secret[str](name, *, scope="service", description=None, tags=None)`:

- `name` is a string literal and an identifier (`StripeKey`, `SENTRY_DSN`).
- `[str]` is required. `Secret("Key")` without it raises `TypeError` on `.value`; `Secret[int]` raises at once.
- `scope` is `"service"` (default), `"shared"` or `"global"`, as a literal.
- `description` is a string literal: what the secret is, who issues it, how to rotate it.

Bind a shared or global secret declared elsewhere, in any language, by name:

```python
from encore.secrets import Secret

signing_key = Secret[str].named("SigningKey")
```

## Read

```python
import httpx


async def charge(customer_id: str, amount: int) -> None:
    async with httpx.AsyncClient() as client:
        await client.post(
            "https://api.stripe.com/v1/charges",
            headers={"Authorization": f"Bearer {stripe_key.value}"},
            data={"customer": customer_id, "amount": amount, "currency": "usd"},
        )
```

- `.value` is a `str`, resolved once per process. A new value takes effect when the service restarts.
- Unset locally (`encore run`, `encore test`), `.value` is `""`. Deployed, an unset secret raises `KeyError`. Check for an empty value where a missing key would misbehave quietly.
- Read `.value` (or `.name`) on the declaration. Encore records reads from those accesses, so passing the `Secret` object to a function is an error; pass the value.

## TOML entries

A service secret goes in its service's table, shared and global ones in `[shared]`:

```toml
# secrets.user.toml (gitignored)
[billing]
StripeKey = "sk_test_123"

[shared]
SigningKey = "local-signing-key"
```

Tests read `secrets.test.toml` (committed, placeholders only) first. Override one value in a test with `encore.testing.set_secret(stripe_key, "sk_test_override")`.

## In config

A config field of type `Secret[str]` reads a secret. Its default names it, and the secret must also be declared with the config's scope:

```python
from dataclasses import dataclass

from encore.config import Config
from encore.secrets import Secret

stripe_key = Secret[str]("StripeKey")


@dataclass
class Payments:
    currency: str = "usd"
    api_key: Secret[str] = Secret[str]("StripeKey")


payments = Config[Payments]("payments")


def auth_header() -> str:
    return f"Bearer {payments.value.api_key.value}"
```

## Gotchas

- An annotation alone does not set the type: `key: Secret[str] = Secret("Key")` still lacks it. Write `Secret[str]("Key")`.
- Read `.value` inside functions, not at import. Settings modules (Django) that read at import must handle the local `""` and the deployed `KeyError`.
- One name has one scope across the app: a name can't be a service secret in one place and shared in another.
