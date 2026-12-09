# Cron jobs in Go

```go
import "sdk.encore.dev/v2/cron"
```

## Declare a job and register its route

A cron job is a package-level `var` in the service that serves its path. Encore sends `POST <Path>` to that service when the job is due. Register the route on the service's router:

```go
// Delete sessions that expired more than a day ago.
var cleanup = cron.NewJob("cleanup-sessions", cron.JobConfig{
	Title: "Clean up expired sessions",
	Path:  "/internal/cleanup-sessions",
	Every: 6 * cron.Hour,
})

var nightly = cron.NewJob("nightly-report", cron.JobConfig{
	Title:    "Nightly report",
	Path:     "/internal/nightly-report",
	Schedule: "0 3 * * *",
	RunIn:    cron.RunIn{Local: true},
})

func main() {
	mux := http.NewServeMux()
	mux.HandleFunc("POST "+cleanup.Path, cleanupSessions)
	mux.HandleFunc("POST "+nightly.Path, nightlyReport)
	if err := encore.Run(mux); err != nil {
		log.Fatal(err)
	}
}
```

Building the route from `job.Path` keeps the route and the job in sync. Writing the literal path (`"POST /internal/cleanup-sessions"`) works too.

`JobConfig` fields:

- `Title`: short description.
- `Path`: the POST path on the declaring service. Starts with `/`.
- `Every`: an interval from `cron.Minute` and `cron.Hour`, such as `30 * cron.Minute`. Must divide 24 hours evenly.
- `Schedule`: a cron expression. Set `Every` or `Schedule`, not both.
- `RunIn: cron.RunIn{Local: true}`: also run on schedule while a local `encore run` session is open. Deployed environments always schedule.
- `Tags`: policy tags.

## Write the handler

```go
func cleanupSessions(w http.ResponseWriter, r *http.Request) {
	run := r.Header.Get(cron.IdempotencyKeyHeader) // same across retries of one run
	trigger := r.Header.Get(cron.TriggerHeader)    // "scheduled" or "manual"
	res, err := db.Exec(r.Context(),
		"INSERT INTO cron_runs (run_id, trigger) VALUES ($1, $2) ON CONFLICT DO NOTHING", run, trigger)
	if err != nil {
		http.Error(w, err.Error(), http.StatusInternalServerError)
		return
	}
	if res.RowsAffected() == 0 { // this run was already handled
		w.WriteHeader(http.StatusNoContent)
		return
	}
	if _, err := db.Exec(r.Context(), "DELETE FROM sessions WHERE expires_at < now() - interval '1 day'"); err != nil {
		http.Error(w, err.Error(), http.StatusInternalServerError)
		return
	}
	w.WriteHeader(http.StatusNoContent)
}
```

Any 2xx response is success. Return 5xx when the run failed. Gateways strip both cron headers from external requests, so only Encore sets them.

## Gotchas

- Use the `cron.NewJob` ID as a kebab-case literal, at most 63 characters. Keep it when you move the declaration; Encore tracks the job by it.
- Write every `JobConfig` value inline: `Every: 6 * cron.Hour`. A named constant or variable (`Every: interval`) fails to parse (ENC0007).
- The handler runs on the service's main process, not a worker. To do the work in a worker, publish a Pub/Sub message from the handler.
- A service-hosted gateway or a service with `"api": false` cannot declare cron jobs.
- Keep cron routes out of `api.expose`. The job reaches the service directly.
- Make the handler idempotent. A run can be delivered more than once; deduplicate on `cron.IdempotencyKeyHeader`.
- With chi, gin or echo, register the same POST path on that router.
