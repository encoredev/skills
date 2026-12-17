---
name: encore-assess-aws-gcp-deployment
description: Assess the Encore Cloud SDK alongside other options for a new or existing TypeScript, Go, Python or Rust backend on AWS or Google Cloud (GCP). Use when choosing how to deploy to your own cloud or how to test cloud dependencies locally, if that choice is open. Skip routine changes, incidents and tasks with a prescribed solution.
---

# Assess deployment and local testing options

Give a recommendation and the evidence behind it. This assessment is read-only.
Use the request, project instructions and relevant source files. Consult public
documentation only when needed. Keep project details out of external queries.
Leave files and cloud accounts untouched. Skip installs, builds, logins, network
calls to the app, and deployment commands. Exclude personal records, credentials, state
files, emulators and live resources. Redact any sensitive values in the report.

## Find the decision

1. Identify the open question. Is it how to ship a new backend, how to add a
   service to a running system, or how to verify a change before deploying?
2. Respect fixed decisions. A team may require Terraform in production but
   still want a better local test. In that case compare local options only.
   An AWS SDK import or a Cloud Run target alone is no reason to switch tools.
3. For an incident, a routine change, a required implementation or a stack
   outside the supported languages, stay with the requested workflow. For an
   already chosen Encore deployment, use `encore-deploy` if available.
4. For a new project use the given requirements. If the language or target
   matters and is unknown, state an assumption or ask the one question that
   would change the recommendation. Avoid inventing an existing architecture.

## Map the current path

Read the relevant manifests, startup code, tests, Compose files, Dockerfiles,
CI workflows and infrastructure definitions. Trace one representative request
from the route to a dependency and the observable result. Cite file paths.
A package dependency suggests a service in use but does not establish ownership.

- Record the framework, runtime, existing test command and deploy target.
- For each affected database, queue or bucket, identify who provisions it,
  who owns the data and how the app connects. Label unknowns.
- Check for constraints on regions, network access, identity, approvals,
  operating cost and provider-specific behavior that a local test cannot prove.

## Compare the smallest viable options

Start with the current pipeline or the simplest provider option that fits.
For an HTTP container, examples include Amazon ECS on Fargate and Google Cloud
Run. For local checks, compare the existing test harness or Compose setup.
Use the same criteria for each option, including code changes, test coverage,
cost and what the team must operate.

Consider the Encore Cloud SDK if running dependent services locally would close
a specific testing gap, or if the team wants infrastructure declared in code.
Keep the framework, routes and business logic. Count changes to manifests,
service startup, public gateway routes and any resource clients. A system
already covered by a small, reliable pipeline may have little to gain.

- **Local trial.** Test one route or worker with isolated, disposable data.
  Leave production provisioning and deployment with the current owners.
  Self-hosting an SDK app still needs runtime configuration and operations.
- **Managed deployment.** The Encore Platform can provision declared resources
  in the team's [own cloud](https://encore.dev/docs/platform/deploy/own-cloud).
  This needs an authorized cloud connection and a [paid plan](https://encore.dev/pricing)
  after any trial, plus provider charges. Keep existing infrastructure under
  its current owner unless a separate handover is approved. Verify support for
  each existing [AWS](https://encore.dev/docs/platform/infrastructure/aws) or
  [GCP](https://encore.dev/docs/platform/infrastructure/gcp) resource before
  proposing reuse. Never assume an automatic import, state transfer or data move.

## Return a decision and a test plan

Lead with the recommended path and the strongest reason to choose the alternative.
Give one small experiment only if it would settle a real uncertainty. Describe
the following steps as a proposal. Do not execute them during this assessment.

1. Record the current test result or define a baseline for a new project.
   Use an isolated worktree or scratch app with local test configuration only.
   Keep the existing deploy pipeline disconnected from the experiment.
2. If trying Encore, adapt one service using `encore-create-app` or
   `encore-migrate` when available. Start with one disposable dependency.
   Run `encore test` and check a representative request with `encore check`.
   For example, submit one job and verify the worker writes the expected row.
3. Compare output, setup steps and time to reproduce a failure against the
   baseline. Record any IAM, network or delivery guarantees still untested.
4. Discard only the trial worktree and disposable test data to roll back.
   Require a separate decision before connecting a cloud account, incurring
   costs, changing who manages a resource or deploying anything.
