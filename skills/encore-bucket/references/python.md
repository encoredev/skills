# Object storage in Python

```python
from encore.storage import objects
```

## Declare

```python
# media/storage.py
from encore.storage import objects

uploads = objects.Bucket("uploads")
avatars = objects.Bucket("avatars", public=True)
documents = objects.Bucket(
    "documents",
    versioned=True,
    lifecycle=[objects.LifecycleRule(prefix="tmp/", delete_after_days=1)],
)
```

`Bucket(name, *, versioned=False, public=False, storage_class=None, lifecycle=(), retention=None, object_retention=False, tags=None)`. Every argument must be a literal. Reference another service's bucket with `objects.Bucket.named("uploads")` at module scope.

## Upload, download, inspect, remove

Every method is async except `public_url`.

```python
async def save(key: str, data: bytes) -> objects.ObjectAttrs:
    return await uploads.upload(key, data, content_type="image/png")


async def create_once(key: str, data: bytes) -> bool:
    try:
        await uploads.upload(key, data, if_not_exists=True)
    except objects.PreconditionFailed:
        return False
    return True


async def load(key: str):
    try:
        download = await uploads.download(key)
    except objects.ObjectNotFound:
        return None
    return await download.read()


async def describe(key: str) -> dict:
    attrs = await uploads.attrs(key)
    return {"size": attrs.size, "type": attrs.content_type, "modified": attrs.last_modified}


async def delete(key: str) -> None:
    await uploads.remove(key)
```

- `upload(name, data, *, content_type, cache_control, content_disposition, metadata, storage_class, retain_until, if_not_exists)` returns `ObjectAttrs`.
- `download(name, *, version, offset, length, last)` returns a `Download` once the provider answers, before the body. A missing object or bad range raises here. Read with `await d.read()` or `async for chunk in d`; `d.size`, `d.content_type`, `d.revision` are available at once.
- `exists(name)` returns `False` for a missing object; `attrs(name)` raises `ObjectNotFound`.
- `attrs`, `exists`, `download` and `remove` take a keyword-only `version`.
- `update_attrs(name, ...)` changes headers and metadata without re-uploading.

## List

`list` is an async generator; don't `await` it:

```python
async def keys(prefix: str) -> list[str]:
    return [entry.name async for entry in uploads.list(prefix=prefix, limit=100)]
```

`delimiter="/"` groups names like directories (`entry.is_prefix`). `list_versions(prefix=...)` yields `ObjectVersion`s. When you may stop early, wrap the iterator in `contextlib.aclosing(...)`.

## Streaming

```python
from contextlib import aclosing


async def copy(src: str, dst: str) -> None:
    async with aclosing(await uploads.download(src)) as chunks:
        await uploads.upload_stream(dst, chunks, content_type="application/octet-stream")
```

`upload_stream(name, chunks)` takes an async iterable of `bytes` with backpressure. Close a download you stop reading early, or it holds its connection.

## Conditional writes

```python
async def bump(key: str) -> None:
    download = await uploads.download(key)
    count = int(await download.read())
    try:
        await uploads.upload_if_match(key, str(count + 1).encode(), download.revision)
    except objects.PreconditionFailed:
        ...  # someone else wrote it first: read again
```

`remove_if_match(name, revision)` and `update_attrs(..., if_match=revision)` work the same way. An `ObjectAttrs` is accepted wherever a `Revision` is.

## URLs

```python
async def upload_link(key: str) -> str:
    return await uploads.signed_upload_url(key, ttl=600)      # client PUTs the bytes


async def download_link(key: str) -> str:
    return await uploads.signed_download_url(key, ttl=3600)


def avatar_url(user_id: str) -> str:
    return avatars.public_url(f"{user_id}.png")                # sync, public buckets only
```

TTL is in seconds, 1 to 604800, default 3600. `public_url` on a private bucket is a parse error.

## Pass a bucket to helpers

Pass a permission-scoped reference; passing the bucket itself is an error (ENC0034):

```python
from typing import Protocol


async def store(bucket: objects.Uploader, key: str, data: bytes) -> None:
    await bucket.upload(key, data)


class Archiver(objects.Lister, objects.Remover, Protocol): ...


async def handle(key: str, data: bytes) -> None:
    await store(uploads.ref(objects.Uploader), key, data)
    archive = uploads.ref(Archiver)
```

Permissions: `Uploader`, `SignedUploader`, `Downloader`, `SignedDownloader`, `Attrser`, `Lister`, `Remover`, `PublicUrler`, `AttrsUpdater`, `IfMatchUploader`, `IfMatchRemover`, and `ReadWriter` (all but `PublicUrler`). A method the reference wasn't granted raises `AttributeError`.

## Errors

All raise `objects.ObjectsError` subclasses: `ObjectNotFound`, `PreconditionFailed`, `InvalidArgument`, `ObjectRetained` (retention blocks the write or delete). Map them to HTTP responses in the handler, such as `ObjectNotFound` to 404.

## Gotchas

- Sync views must not call these coroutines directly. Use `async def` views, or wrap the call in an `async def` helper for `asgiref.sync.async_to_sync`. `async_to_sync(uploads.download)` passes a method value, which Encore rejects.
- `upload` takes `bytes`, not a file object. For large files, stream with `upload_stream`.
- Under `encore test`, each test gets its own key prefix; objects from `encore run` are not visible.
