# Object storage in Rust

```rust
use encore::objects::{self, Bucket, UploadBody};
```

## Declare

```rust
use encore::objects::{LifecycleRule, Retention, StorageClass};

pub static UPLOADS: Bucket = Bucket::new("uploads");
static AVATARS: Bucket = Bucket::new("avatars").public();
static ARCHIVE: Bucket = Bucket::new("archive")
    .versioned()
    .storage_class(StorageClass::Infrequent)
    .lifecycle(&[LifecycleRule::new().prefix("exports/").move_to_cold_after_days(90)])
    .retention(Retention::days(2555))
    .object_retention();
```

- Module-level `static`, string-literal name. Options chain onto `new` with literal arguments: `.public()`, `.versioned()`, `.storage_class(..)`, `.lifecycle(&[..])`, `.retention(..)`, `.object_retention()`, `.tag(k, v)`.
- Another service's bucket: `static INVOICES: Bucket = Bucket::named("invoices");`.

## Upload

Options-taking operations return a request builder; `.await` sends it.

```rust
async fn save(key: &str, data: Vec<u8>) -> Result<u64, objects::Error> {
    let attrs = UPLOADS
        .upload(key, data) // Vec<u8>, Bytes, String or &'static [u8]
        .content_type("application/pdf")
        .metadata([("owner", "42")])
        .not_exists() // fail with PreconditionFailed rather than overwrite
        .await?;
    Ok(attrs.size)
}
```

Upload builder options: `content_type`, `cache_control`, `content_disposition`, `metadata`, `storage_class`, `retain_until`, `not_exists`. `upload` returns the stored `ObjectAttrs`.

Stream instead of buffering with `UploadBody::reader(async_read)` (such as a `tokio::fs::File`) or `UploadBody::chunks(stream)`:

```rust
use axum::{body::Body, extract::Path, http::StatusCode};

async fn put(Path(name): Path<String>, body: Body) -> StatusCode {
    match UPLOADS.upload(&name, UploadBody::chunks(body.into_data_stream())).not_exists().await {
        Ok(_) => StatusCode::CREATED,
        Err(objects::Error::PreconditionFailed) => StatusCode::CONFLICT,
        Err(_) => StatusCode::INTERNAL_SERVER_ERROR,
    }
}
```

Authenticate the caller, check or generate the key on the server, and limit the body size before uploading user data.

## Download

`download(key)` resolves to a `Download` handle. Take the data from it:

```rust
async fn load(key: &str) -> Result<Option<Vec<u8>>, objects::Error> {
    match UPLOADS.download(key).await {
        Ok(download) => Ok(Some(download.bytes().await?)),
        Err(objects::Error::NotFound) => Ok(None),
        Err(err) => Err(err),
    }
}

async fn serve_file(Path(name): Path<String>) -> Result<Body, StatusCode> {
    match UPLOADS.download(&name).await {
        Ok(download) => Ok(Body::from_stream(download.bytes_stream())),
        Err(objects::Error::NotFound) => Err(StatusCode::NOT_FOUND),
        Err(_) => Err(StatusCode::INTERNAL_SERVER_ERROR),
    }
}
```

- `Download` has `bytes()`, `bytes_stream()`, `into_async_read()` (for `tokio::io::copy`), `revision()`, `size()`, `content_type()`, `last_modified()`.
- The request builder takes `.range(0..1024)`, `.last(n)` and `.version(..)`.

## Other operations

```rust
let exists: bool = UPLOADS.exists(key).await?;
let attrs = UPLOADS.attrs(key).await?; // name, size, content_type, etag, version, metadata, revision()
UPLOADS.update_attrs(key).cache_control("no-store").if_match(attrs.revision()).await?;
UPLOADS.remove(key).await?;

let mut entries = UPLOADS.list().prefix("users/42/").delimiter("/").limit(100).await?;
while let Some(entry) = entries.next().await {
    let entry = entry?; // name, size, etag, last_modified, is_prefix
}

let url: String = AVATARS.public_url("logo.png")?; // not async; public buckets only
let up = UPLOADS.signed_upload_url(key).ttl(Duration::from_secs(3600)).await?; // up.url
let down = UPLOADS.signed_download_url(key).await?; // down.url
```

Compare-and-swap: `UPLOADS.upload_if_match(key, data, seen.revision())` and `remove_if_match(key, revision)` fail with `PreconditionFailed` when the object changed. `list_versions()` lists a versioned bucket's versions; `extend_retention(key, until)` needs `.object_retention()`.

## Pass a bucket to other code

A `Bucket` can't be passed by value. Create a `BucketRef` with the permissions the code needs, and accept the matching traits:

```rust
use encore::objects::{perms, Downloader, Uploader};

async fn copy(bucket: &(impl Uploader + Downloader), from: &str, to: &str) -> Result<(), objects::Error> {
    let data = bucket.download(from).await?.bytes().await?;
    bucket.upload(to, data).await?;
    Ok(())
}

async fn archive() -> Result<(), objects::Error> {
    copy(&UPLOADS.reference::<(perms::Uploader, perms::Downloader)>(), "a.pdf", "old/a.pdf").await
}
```

Permissions in `perms`: `Uploader`, `SignedUploader`, `Downloader`, `SignedDownloader`, `Attrser`, `Lister`, `Remover`, `PublicUrler`, `AttrsUpdater`, `IfMatchUploader`, `IfMatchRemover`, and `ReadWriter` (all but `PublicUrler`). Each has a trait of the same name.

## Errors

`objects::Error`: `NotFound`, `PreconditionFailed`, `Retained`, `InvalidArgument(String)`, `Other(..)`. It doesn't convert into `encore::Error`; map it where a function returns one:

```rust
let attrs = UPLOADS.attrs(key).await.map_err(|e| encore::Error::internal(e.to_string()))?;
```

## Gotchas

- `UPLOADS.download(key).await?` gives a `Download`, not bytes. Call `.bytes().await?` for a `Vec<u8>`.
- `remove` on a missing key can return `NotFound`. To delete idempotently, treat `Ok(()) | Err(objects::Error::NotFound)` as done.
- An empty `.range(..)` fails with `InvalidArgument`.
- `public_url` fails with `InvalidArgument` on a bucket that isn't `.public()`.
