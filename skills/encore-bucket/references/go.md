# Object storage in Go

```go
import "sdk.encore.dev/v2/storage/objects"
```

## Declare

```go
var Uploads = objects.NewBucket("uploads", objects.BucketConfig{
	Versioned: true,
})

var Avatars = objects.NewBucket("avatars", objects.BucketConfig{Public: true})
```

`BucketConfig` also takes `StorageClass`, `Lifecycle`, `Retention`, `ObjectRetention` and `Tags`, all as constants. Reference a bucket declared elsewhere with `objects.Named("uploads")`.

## Upload (streaming)

`Upload` returns a `*objects.Writer`. Write, then check `Close()`; the upload completes only when `Close` returns `nil`. Call `Abort(err)` on failure:

```go
func save(ctx context.Context, key string, r io.Reader) (*objects.ObjectAttrs, error) {
	w := Uploads.Upload(ctx, key, objects.WithUploadAttrs(objects.UploadAttrs{
		ContentType: "application/pdf",
	}))
	if _, err := io.Copy(w, r); err != nil {
		w.Abort(err)
		return nil, err
	}
	if err := w.Close(); err != nil {
		return nil, err
	}
	return w.Attrs(), nil
}
```

`UploadAttrs` takes `ContentType`, `CacheControl`, `ContentDisposition`, `Metadata`, `StorageClass` and `RetainUntil`.

## Download (streaming)

`Download` returns at once. `Err()` waits for the provider and reports a missing object:

```go
func serve(w http.ResponseWriter, r *http.Request) {
	rd := Uploads.Download(r.Context(), r.PathValue("key"))
	defer rd.Close()
	if err := rd.Err(); errors.Is(err, objects.ErrObjectNotFound) {
		http.NotFound(w, r)
		return
	} else if err != nil {
		http.Error(w, "download failed", http.StatusInternalServerError)
		return
	}
	w.Header().Set("Content-Type", rd.ContentType())
	_, _ = io.Copy(w, rd)
}
```

The `*objects.Reader` also has `Size()`, `LastModified()` and `Revision()`. Read a byte range with `objects.WithRange(offset, length)`, `WithRangeFrom(offset)` or `WithRangeLast(n)`.

## List, attributes, delete

```go
for entry, err := range Uploads.List(ctx, &objects.Query{Prefix: "invoices/", Limit: 100}) {
	if err != nil {
		return nil, err
	}
	names = append(names, entry.Name)
}

attrs, err := Uploads.Attrs(ctx, key) // ErrObjectNotFound if missing
ok, err := Uploads.Exists(ctx, key)
err = Uploads.Remove(ctx, key)
```

`Query.Delimiter: "/"` lists one folder level; entries with `IsPrefix` are folders. `ListVersions` lists versions. `UpdateAttrs` changes content type, cache control, disposition or metadata. `objects.WithVersion(v)` targets a version.

## Conditional writes

```go
// Create only if absent.
w := Uploads.Upload(ctx, key, objects.WithPreconditions(objects.Preconditions{NotExists: true}))
// ... write ...
err := w.Close() // objects.ErrPreconditionFailed if it exists

// Replace only if unchanged since it was read.
rd := Uploads.Download(ctx, key)
old, err := io.ReadAll(rd)
rd.Close()
w = Uploads.UploadIfMatch(ctx, key, rd.Revision())
// ... write ...
err = w.Close() // objects.ErrPreconditionFailed if someone else wrote first
```

`RemoveIfMatch(ctx, key, rev)` and `UpdateAttrs(..., objects.WithIfMatch(rev))` work the same way. Get a revision from `Reader.Revision()` or `ObjectAttrs.Revision()`.

## Signed and public URLs

```go
up, err := Uploads.SignedUploadURL(ctx, key, objects.WithTTL(15*time.Minute))
down, err := Uploads.SignedDownloadURL(ctx, key, objects.WithTTL(time.Hour))
// up.URL, down.URL; the TTL is at most 7 days

url := Avatars.PublicURL("users/" + userID + ".png").String()
```

`PublicURL` works only on a bucket declared with `Public: true`. Encore rejects the call on other buckets.

## Pass a bucket to helpers

```go
func store(ctx context.Context, b objects.Uploader, key string, data []byte) error {
	w := b.Upload(ctx, key)
	if _, err := w.Write(data); err != nil {
		w.Abort(err)
		return err
	}
	return w.Close()
}

func saveReport(ctx context.Context, key string, data []byte) error {
	return store(ctx, objects.BucketRef[objects.Uploader](Uploads), key, data)
}
```

Permission interfaces: `Uploader`, `Downloader`, `Lister`, `Remover`, `Attrser`, `AttrsUpdater`, `SignedUploader`, `SignedDownloader`, `PublicURLer`, `IfMatchUploader`, `IfMatchRemover`, and `ReadWriter` for all. Combine them in an interface: `objects.BucketRef[interface{ objects.Downloader; objects.Lister }](Uploads)`.

## Gotchas

- Declare buckets in a package-level `var` with a literal name and constant config.
- Don't pass `*objects.Bucket` around (ENC0034). Pass a `BucketRef`.
- Ignoring `Close()` loses uploads silently. Always check its error.
- Always `Close()` the reader, even after an error.
- Errors: `ErrObjectNotFound`, `ErrPreconditionFailed`, `ErrInvalidArgument`, `ErrObjectRetained`. Match them with `errors.Is`.
