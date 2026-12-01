---
name: encore-bucket
description: Encore Cloud SDK object storage - declare buckets in code, upload, download, stream, list and delete objects, public buckets with CDN URLs, signed upload and download URLs, versioning, lifecycle rules and conditional writes, in TypeScript, Go, Python or Rust. Use for file uploads, images, avatars, documents, exports and any blob storage (S3, GCS, R2).
---

# Object storage

A bucket is declared at module or package scope with a literal name and literal options. Locally it is an emulator on disk. In the cloud it becomes S3 on AWS or Cloud Storage on GCP, and an environment can point it at Cloudflare R2 or another S3-compatible store. `encore test` gives each test run isolated buckets.

Read `references/<lang>.md` for the app's language (`typescript`, `go`, `python`, `rust`).

## Bucket options

All options are literals:

| Option | Meaning |
| --- | --- |
| `public` | Serve objects publicly through a CDN. The SDK's public-URL method returns an object's URL. Default `false`. |
| `versioned` | Keep earlier versions on overwrite. Default `false`. |
| Storage class | `standard`, `infrequent`, `cold` or `auto`. |
| Lifecycle | Rules per prefix: move to colder classes or delete after N days, and handle noncurrent versions. A rule can't delete objects sooner than the bucket's retention (ENC0056). |
| Retention | A minimum retention for the whole bucket, or per-object `retainUntil` when object retention is enabled. |
| `tags` | For policies. |

## Operations

Every SDK has the same set of operations, under language-appropriate names:

- **Upload:** with content type, cache control, metadata and storage class options, and a "must not exist" precondition. There is a streaming upload for large files.
- **Download:** the whole object, a byte range or a specific version, or as a stream.
- **List:** by prefix, with a limit and a delimiter for "directories". Versions can be listed in a versioned bucket.
- **Delete:** an object, or one version of it.
- **Attributes:** size, content type, ETag, version and metadata. There is also an existence check and an attribute update.
- **Conditional writes and deletes:** against a revision, for read-modify-write without lost updates. A conflicting change fails with a precondition error.
- **Signed URLs:** time-limited upload or download URLs, so a browser can transfer large files directly instead of through the service.
- **Missing objects:** a typed not-found error. Map it to a 404.

## Patterns

- **Browser uploads:** the service authenticates the user and returns a signed upload URL for a key it chooses, such as `users/<id>/<uuid>.jpg`. The browser PUTs the file there, then tells the service, which records the key in the database.
- **Keys, not URLs, in the database:** store the object key. Compute public or signed URLs when serving.
- **Permissions follow use:** Encore grants each service only the bucket operations its code performs. To pass a bucket to a helper, use the SDK's bucket references with the narrowest permission the helper needs.
- **Other services** reference a bucket by name with the SDK's `named` constructor.

## Local tools

```bash
encore objects list-buckets
encore objects list --bucket <bucket>
encore objects cat --bucket <bucket> <key>
encore objects upload --bucket <bucket> <file> [key]
encore objects rm --bucket <bucket> <key>
```

Run `encore objects <command> --help` for each command's arguments.

## Verify

1. `encore debug meta --format json` lists the bucket.
2. Upload through the route with `encore check`, then check that `encore objects list --bucket <bucket>` shows the key.
3. Read a missing key and confirm the route returns 404, not 500.
4. For public buckets, fetch the public URL. For signed URLs, PUT a file to the URL with `curl`, then read it back.
