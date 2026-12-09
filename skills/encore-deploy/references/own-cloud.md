# Deploy to the person's own AWS or GCP account

The app becomes infrastructure in their own account: a VPC, managed databases, queues, buckets, IAM roles and compute. They own it, and the Encore Platform manages it.

Before they start, tell the person:

- They need an AWS account or a GCP project with billing enabled, and permission to create an IAM role or grant a service account access.
- The Encore Platform uses that access to create and change infrastructure. Each deployed service gets only the permissions its code uses.
- AWS or GCP bills them for the resources.
- The Encore Platform never deletes a database, bucket or queue on its own. Deleting unused infrastructure needs someone to approve it in the dashboard, including after an environment is deleted.

## The person's steps, in the Platform Dashboard

1. **Connect the account:** on `app.encore.dev`, open the app and go to **App Settings → Integrations → Connect Cloud**.
   - **AWS:** create the IAM role the page describes, with **Require external ID** checked and the external ID the page shows. Then enter the role's ARN.
   - **GCP:** grant the service account the page shows access to the organization, or to a single project. The simplest project-level grant is `roles/owner`. Narrower roles, grouped by feature, are listed at https://encore.dev/docs/platform/deploy/own-cloud.
   - If the person wants help and has the `aws` or `gcloud` CLI logged in, you can run these steps as commands with values they read off the page. Show each command and get their OK before running it.
2. **Create an environment:** **Environments → Create environment**. Name it (for example `production`), set its type, choose the connected cloud, a region and the compute (Fargate or EKS on AWS, Cloud Run or GKE on GCP). Set it to deploy from a branch or manually, and choose whether infrastructure changes need approval.

## Your steps

1. Make sure every declared secret has a value for the new environment (`encore secret list`). The person sets missing ones with `encore secret set --env <env> <name>`.
2. Deploy: `encore deploy new --env <env> --branch <branch> --wait`, with the exact name they gave the environment. The first deploy into a new account provisions everything, so it takes longer than an Encore Cloud deploy.
3. If the CLI reports infrastructure changes awaiting approval, give the person the link and wait.
4. Verify: call a route on the environment's URL. Ask the person to find the service and each declared resource in their AWS or GCP console.

## Existing resources

Encore can use resources that already exist in the account instead of creating new ones: RDS or Aurora, Cloud SQL, S3 or GCS buckets, SNS or Pub/Sub topics, and existing Kubernetes clusters. The person sets this up per environment in the dashboard. The docs under https://encore.dev/docs/platform/infrastructure/aws and https://encore.dev/docs/platform/infrastructure/gcp describe each import.
