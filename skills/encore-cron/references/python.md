# Cron jobs in Python

```python
from encore import cron
```

A `cron.Job` has no runtime client. When it is due, Encore sends `POST <path>` to the declaring service, and your web framework serves that route.

## Declare and serve

```python
# users/main.py
import encore
from encore import cron
from fastapi import FastAPI, Request

app = FastAPI()

welcome_email = cron.Job(
    "welcome-email",
    path="/internal/welcome-emails",
    title="Send welcome emails",
    every="2h",
)


@app.post(welcome_email.path)
async def send_welcome_emails(request: Request) -> dict:
    execution = request.headers.get(cron.IDEMPOTENCY_KEY_HEADER)
    trigger = request.headers.get(cron.TRIGGER_HEADER)     # "scheduled" or "manual"
    sent = await send_pending_emails(execution_id=execution)
    return {"sent": sent, "trigger": trigger}


if __name__ == "__main__":
    encore.run(app)
```

`Job(name, *, path, title=None, every=None, schedule=None, tags=None, run_in=None)`:

- `name`: a kebab-case string literal, unique in the app.
- `path`: starts with `/`. Register the route from `job.path` so the two stay in sync.
- Exactly one of `every` (`"10m"`, `"6h"`; must divide 24 hours) or `schedule` (a five-field cron expression in UTC, `"0 4 15 * *"`). Both or neither raises `ValueError` at import.
- `run_in={"local": True}` runs the job on schedule during `encore run`. By default it runs only when triggered locally.
- All arguments must be literals. The job's properties (`name`, `path`, `title`, `every`, `schedule`, `run_in`) are read-only.

Flask and Django serve the path the same way, as a view that accepts `POST`:

```python
from encore import cron
from flask import Flask

app = Flask(__name__)
cleanup = cron.Job("session-cleanup", path="/internal/cleanup", every="1h")


@app.post(cleanup.path)
async def run_cleanup():
    await delete_expired_sessions()
    return "", 204
```

## Trigger locally

```shell
encore cron trigger welcome-email
curl -X POST http://localhost:4000/users/internal/welcome-emails
```

`encore cron trigger` sets both headers. A plain `curl` sets neither, so handle a missing `IDEMPOTENCY_KEY_HEADER`.

## Test

Call the function behind the route, or request the path with the framework's test client:

```python
from fastapi.testclient import TestClient

from main import app


def test_welcome_emails() -> None:
    with TestClient(app) as client:
        response = client.post("/internal/welcome-emails")
    assert response.status_code == 200
```

## Gotchas

- Declare the job in a module the entry point imports, inside the service directory. A job in a worker-only service (`"api": false`) is an error: only the main process serves HTTP.
- Make the handler idempotent. Deduplicate on `cron.IDEMPOTENCY_KEY_HEADER`, which stays the same across retries of one run.
- The path is an ordinary route. Leave it out of `api.expose` unless the public should be able to trigger it.
- A long job holds a request open. Return quickly and hand slow work to a Pub/Sub topic or a worker.
- Self-hosted deployments have no scheduler: send the `POST` from your own (a Kubernetes CronJob, for example).
