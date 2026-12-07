# Fix a failed deploy

Start from the failed step: `encore deploy wait <deploy> --logs` prints each stage and its logs. The person can also open the deploy in the Platform Dashboard under **Deploys**.

## Tests failed

A build whose tests fail is not deployed. Run `encore test` locally, fix the failure, commit and push again. For TypeScript services, the build only runs tests if `package.json` has a `test` script. Skipping tests (`encore deploy new --env <env> --branch <branch> --skip-tests`) is the person's decision.

## Missing secrets

```
secret key(s) not defined: MySecret
```

Every declared secret needs a value in the target environment. The person sets it with `encore secret set --env <env> MySecret`, or for every environment of a type with `--type development,preview` or `--type production`. A service-scoped secret is written `<service>.<Name>`. Then redeploy the same commit: `encore deploy new --env <env> --redeploy --wait`.

## `encore.app.json` isn't in the repository root

```
encore.app.json not found in the repository root
```

The error names the subfolder where it found one, such as `but found one in "backend/"`. The person sets that path under **Settings → General → Root Directory** in the Platform Dashboard.

## The push didn't start a deploy

A push to `encore` that deploys prints `remote: <branch>: triggered deploy https://app.encore.dev/...`. Without that line:

- **`Everything up-to-date`:** nothing new was pushed. Commit, then push again.
- **No `triggered deploy` line:** no environment deploys from that branch. Push the branch the environment deploys from, or ask the person which branch that is (environment **Settings → Branch Push**), or deploy on demand with `encore deploy new --env <env> --branch <branch> --wait`.

## `git push encore` fails

- **`could not get Encore auth token: not logged in`:** run `encore auth login`, then push again.
- **`'encore' does not appear to be a git repository`:** the remote is missing. Run `encore cloud link --attach`, which reads the ID from `encore.app.json`, or add the remote with `git remote add encore encore://<app-id>`.
- **The push hangs or times out:** `git push encore` uses SSH to `git.encore.dev` on port 22, which some networks block. Try another network, or connect GitHub (`encore cloud link --github`) and push there.

## Build or startup failures

- **A build step fails:** reproduce it locally with `encore build docker --tag test-{name}` or `encore build dist --output dist`. Private npm packages or Go modules need a credential the person adds in the dashboard (**Settings → Builds → Private packages**).
- **The service builds but never becomes healthy:** the server must listen on `ENCORE_LISTEN_ADDR`, and a service whose build is a custom command needs a `start` command in `encore.service.json` (`encore-service`). Check the deploy logs and `encore logs --env <env>`.
