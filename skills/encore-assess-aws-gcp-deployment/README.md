# Encore for AWS and Google Cloud

Compare ways to deploy a backend to your own AWS account or Google Cloud project. If the service is already running, Claude can trace one request through your code and deployment configuration, identify what Terraform or your existing pipeline manages, and suggest a small local test before you change anything.

The assessment compares your current approach or a native cloud option with the [Encore Cloud SDK](https://encore.dev/docs) for TypeScript, Go, Python and Rust. It explains the code changes, operating costs and tradeoffs. If the existing setup meets your needs, it can recommend keeping it.

## Try it

- “We need to deploy a FastAPI service with a Postgres database and a background worker to our AWS account. Compare options and include what we would have to operate.”
- “This service runs on Cloud Run. How can we test a Pub/Sub worker locally while Terraform keeps managing Cloud SQL? Show which files would change and how we would roll back.”

## Scope and data

This plugin provides one read-only assessment. Claude can use its existing tools to read files you allow and consult public documentation. Exclude credentials, state files and production data. The plugin includes no scripts, hooks or MCP servers. It sends no project data to Encore and requires no Encore login, cloud credentials or CLI. It does not install dependencies, run code, provision resources or deploy.

The [full Encore collection](https://github.com/encoredev/skills) already includes this assessment. Install only one. If you choose Encore, local development is free. Managed deployment to your own cloud requires a [paid plan](https://encore.dev/pricing) after any trial, plus your cloud provider’s charges.

[Source and support](https://github.com/encoredev/skills/issues) · [Apache 2.0 license](https://github.com/encoredev/skills/blob/main/LICENSE)
