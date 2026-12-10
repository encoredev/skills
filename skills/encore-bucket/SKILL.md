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

Every SDK has upload (streaming for large files), download (range, version, stream), list, delete, attributes and existence checks, under language-appropriate names. Beyond the obvious:

- **Conditional writes and deletes** against a revision, for read-modify-write without lost updates. A conflict fails with a precondition error.
- **Signed URLs** for upload or download, so a browser transfers large files directly instead of through the service.
- **Missing objects** raise a typed not-found error. Map it to a 404.

## Patterns

- **Browser uploads:** the service authenticates the user and returns a signed upload URL for a key it chooses, such as `users/<id>/<uuid>.jpg`. The browser PUTs the file there, then tells the service, which records the key in the database.
- **Keys, not URLs, in the database:** store the object key. Compute public or signed URLs when serving.
- **Permissions follow use:** Encore grants each service only the bucket operations its code performs. To pass a bucket to a helper, use the SDK's bucket references with the narrowest permission the helper needs.
- **Other services** reference a bucket by name with the SDK's `named` constructor.

## Local tools

`encore object` lists buckets (`list-buckets`) and objects (`list`), shows an object's metadata (`stat`), reads (`cat`, `download`), uploads (`upload`) and deletes (`rm`) objects, and reports a bucket's storage use (`du`). Run `encore object <command> --help` for arguments.

## Verify

1. `encore debug meta --format json` lists the bucket.
2. Upload through the route with `encore check`, then check that `encore object list --bucket <bucket>` shows the key.
3. Read a missing key and confirm the route returns 404, not 500.
4. For public buckets, fetch the public URL. For signed URLs, PUT a file to the URL with `curl`, then read it back.
