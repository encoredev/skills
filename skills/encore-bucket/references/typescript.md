# Object storage in TypeScript

```ts
import { Bucket, ObjectNotFound } from "@encore.dev/sdk/storage/objects";
```

## Declare a bucket

```ts
export const avatars = new Bucket("avatars", { versioned: false });
export const assets = new Bucket("public-assets", { public: true });
```

Declare at module scope with a literal name. Options (all literals): `public`, `versioned`, `storageClass` (`"standard"`, `"infrequent"`, `"cold"`, `"auto"`), `lifecycle` (rules with `prefix`, `moveToInfrequentAfterDays`, `moveToColdAfterDays`, `deleteAfterDays`, `deleteNoncurrentAfterDays`, `keepNoncurrentVersions`), `retention: { days }`, `objectRetention`, `tags`.

Bind a bucket declared elsewhere (any language) with `const docs = Bucket.named("shared-docs")`.

## Upload

```ts
const attrs = await avatars.upload("u1.png", data, {   // data: Buffer or Uint8Array
  contentType: "image/png",
  metadata: { owner: "u1" },
});
await avatars.upload("u1.png", data, { preconditions: { notExists: true } }); // PreconditionFailed if it exists
```

Other `UploadOptions`: `cacheControl`, `contentDisposition`, `storageClass`, `retainUntil`. `upload` resolves to `ObjectAttrs` (`name`, `size`, `etag`, `version`, `contentType`, `metadata`, ...).

Stream large bodies with `uploadStream(key, stream, options)`. It takes a Web `ReadableStream<Uint8Array>` or any async iterable of `Uint8Array`, which includes a Node `IncomingMessage`:

```ts
app.put("/files/:key", async (req, res) => {
  const attrs = await avatars.uploadStream(req.params.key, req, {
    contentType: req.get("content-type"),
  });
  res.json({ etag: attrs.etag });
});
```

If the stream errors, nothing is stored.

## Download

`download` resolves once the object is found, with `revision`, `size`, `contentType` and `lastModified`. Read the body once, with `bytes()` or `stream()`:

```ts
const buf = await (await avatars.download("u1.png")).bytes(); // Buffer

const part = await avatars.download("u1.png", { range: { offset: 0, length: 1024 } });
const tail = await avatars.download("u1.png", { range: { last: 100 } });
const old = await avatars.download("u1.png", { version: "..." }); // versioned buckets
```

Stream to an HTTP response without buffering:

```ts
import { Readable } from "node:stream";
import type { ReadableStream as WebReadableStream } from "node:stream/web";

app.get("/files/:key", async (req, res) => {
  try {
    const d = await avatars.download(req.params.key);
    res.setHeader("content-type", d.contentType ?? "application/octet-stream");
    res.setHeader("content-length", String(d.size));
    Readable.fromWeb(d.stream() as WebReadableStream).pipe(res);
  } catch (err) {
    if (err instanceof ObjectNotFound) return res.status(404).end();
    throw err;
  }
});
```

In a fetch handler, return `new Response(d.stream())`. An unread download holds its connection until garbage collected; call `await d.stream().cancel()` if you decide not to read it.

## List, inspect, delete

```ts
for await (const entry of avatars.list({ prefix: "users/", delimiter: "/", limit: 100 })) {
  if (entry.isPrefix) continue; // a "directory" when delimiter is set
  console.log(entry.name, entry.size);
}

const attrs = await avatars.attrs("u1.png");     // throws ObjectNotFound
const exists = await avatars.exists("u1.png");   // boolean
await avatars.updateAttrs("u1.png", { cacheControl: "max-age=60" }); // no re-upload
await avatars.remove("u1.png");                  // { version } for one version
```

`listVersions({ prefix, limit })` yields every version on a versioned bucket. `extendRetention(key, until)` works on buckets with `objectRetention: true`.

## Conditional writes

Pass a download's `revision`, or any `ObjectAttrs` (from `attrs`, `upload` or `updateAttrs`), as the revision:

```ts
const current = await avatars.download("config.json");
const next = update(await current.bytes());
await avatars.uploadIfMatch("config.json", next, current.revision); // PreconditionFailed if it changed
await avatars.removeIfMatch("config.json", await avatars.attrs("config.json"));
```

## Public and signed URLs

```ts
const url = assets.publicUrl("logo.svg");                                // public buckets only
const { url: putUrl } = await avatars.signedUploadUrl("u2.png", { ttl: 3600 }); // client PUTs the bytes
const { url: getUrl } = await avatars.signedDownloadUrl("u2.png", { ttl: 600 });
```

`ttl` is in seconds (default one hour, max seven days).

## Errors

All extend `ObjectsError`: `ObjectNotFound`, `PreconditionFailed`, `InvalidArgument` (bad range, TTL or revision), `ObjectRetained` (retention blocks the write or delete). Catch them with `instanceof`.

## References for helpers

A `Bucket` can't be passed around as a value. Create a permission-typed reference in the calling service:

```ts
import { type Uploader, type Downloader } from "@encore.dev/sdk/storage/objects";

async function storeAvatar(store: Uploader, key: string, data: Buffer) {
  await store.upload(key, data);
}
await storeAvatar(avatars.ref<Uploader>(), "u1.png", data);
const rw = avatars.ref<Uploader & Downloader>();
```

Permission types: `Uploader`, `Downloader`, `Lister`, `Attrser`, `Remover`, `SignedUploader`, `SignedDownloader`, `PublicUrler`, `AttrsUpdater`, `IfMatchUploader`, `IfMatchRemover`, and `ReadWriter` (all but `PublicUrler`).

## Gotchas

- `download()` doesn't return bytes. Call `.bytes()` or `.stream()` on its result.
- There is no `downloadStream` method; `download(key).stream()` replaces it.
- `upload` takes a `Uint8Array` only. Send a string as `Buffer.from(text)`.
- Under `encore test`, each test gets its own empty bucket. Seed it in the test or a fixture.
