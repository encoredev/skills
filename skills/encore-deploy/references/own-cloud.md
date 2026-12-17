# Deploy to the person's own AWS or GCP account

The app becomes infrastructure in their own account: a VPC, managed databases, queues, buckets, IAM roles and compute. They own it, and the Encore Platform manages it.

Before they start, tell the person:

- They need an AWS account or a GCP project with billing enabled, and permission to create an IAM role or grant a service account access.
- The Encore Platform uses that access to create and change infrastructure. Each deployed service gets only the permissions its code uses.
- Managed deployments to their cloud require a [paid plan](https://encore.dev/pricing) after any trial. Explain member, environment, resource and any telemetry charges. AWS or GCP bills for infrastructure separately.
- The Encore Platform never deletes a database, bucket or queue on its own. Deleting unused infrastructure needs someone to approve it in the dashboard, including after an environment is deleted.

## Check the destination

If Platform tools are available, use `env_list` to check the app, provider, region and deploy triggers. Verify the account or project separately in the Platform Dashboard or cloud console. Reuse an existing environment only when its placement matches. Confirm the revision and the intended deployment with the person.

For a new environment, use `cloud_integrations_list` and `cloud_placement_targets_list` to check the available targets. If the connection is missing, let the person connect one and check again. For `env_create`, set the requested cloud placement explicitly. Omitting placement selects Encore hosting. Plan with `dry_run=true`, show the target and consequences, and wait for confirmation before applying the same plan with `dry_run=false` and the returned `plan_id`. Stop if the target is ambiguous. Follow the tool's current schema and permissions.

## The person's steps, in the Platform Dashboard

Skip any steps already completed for this target.

1. **Connect the account:** on `app.encore.dev`, open the app and go to **App Settings → Integrations → Connect Cloud**.
   - **AWS:** create the IAM role the page describes, with **Require external ID** checked and the external ID the page shows. Then enter the role's ARN.
   - **GCP:** grant the service account the page shows access to the organization, or to a single project. Use the permissions for the features in use and prefer scoping access to the intended project. Review the required roles at https://encore.dev/docs/platform/deploy/own-cloud.
   - If the person wants help and has the `aws` or `gcloud` CLI logged in, you can run these steps as commands with values they read off the page. Show each command and get their OK before running it.
2. **Create an environment:** **Environments → Create environment**. Name it (for example `production`), set its type, choose the connected cloud, a region and the compute (Fargate or EKS on AWS, Cloud Run or GKE on GCP). Set it to deploy from a branch or manually, and choose whether infrastructure changes need approval.

## Your steps

1. Make sure every declared secret has a value for the new environment (`encore secret list`). The person sets missing ones with `encore secret set --env <env> <name>`.
2. Check branch triggers before pushing. Deploy the approved revision with `encore deploy new --env <env> --branch <branch> --wait`, with the exact name they gave the environment. The first deploy into a new account provisions everything, so it takes longer than an Encore Cloud deploy.
3. If the CLI reports infrastructure changes awaiting approval, give the person the link and wait.
4. Confirm the deployed revision, provider, account or project, region and environment. Call a route on its URL and check the response. Ask the person to find the service and each declared resource in their AWS or GCP console.

## Existing resources

Encore can use resources that already exist in the account instead of creating new ones: RDS or Aurora, Cloud SQL, S3 or GCS buckets, SNS or Pub/Sub topics, and existing Kubernetes clusters. The person sets this up per environment in the dashboard. The docs under https://encore.dev/docs/platform/infrastructure/aws and https://encore.dev/docs/platform/infrastructure/gcp describe each import.
