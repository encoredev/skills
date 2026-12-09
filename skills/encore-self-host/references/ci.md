# CI

Every pipeline does the same steps:

1. Install the Encore CLI and the app's language toolchain (`encore-install`).
2. `encore test`.
3. `encore build docker --push --tag <registry>/<app>-{name}:<version> --metadata-out ./build-meta` (or `encore build oci` to push with another tool). Add `--native` on runners without `docker buildx`, and `--platform` when the runner's architecture differs from the cluster's.
4. `encore build infracfg ./build-meta --output 'infra/{image}.json' --env-type production --env <env>` per environment, then apply the environment's own values (origins, resource hosts, `$env` names). Keep those edits in a committed overlay or template, not by hand.
5. Apply migrations from `build-meta/migrations/`, then roll out the new images with their configs.

Store `build-meta/` and the generated configs as build artifacts, so a rollback uses the matching migrations and config.

If the app is linked to the Encore Platform, the CLI also needs an auth key: set `ENCORE_AUTH_KEY` from a CI secret.

## GitHub Actions

```yaml
name: Build and deploy
on:
  push:
    branches: [main]

permissions:
  contents: read
  packages: write

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install the Encore CLI
        run: |
          curl -L https://encore.dev/install.sh | bash
          echo "$HOME/.encore/bin" >> "$GITHUB_PATH"

      - run: encore test

      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and push images
        run: >
          encore build docker --push
          --tag ghcr.io/${{ github.repository }}-{name}:${{ github.sha }}
          --metadata-out ./build-meta
          --ui plain

      - name: Generate infra configs
        run: encore build infracfg ./build-meta --output 'infra/{image}.json' --env-type production --env prod

      - uses: actions/upload-artifact@v4
        with:
          name: release-${{ github.sha }}
          path: |
            build-meta/
            infra/
```

A deploy job then downloads the artifact, applies the environment's overlay to the configs, runs the migrations and updates the deployments to the new tag.

Install the language toolchain the app needs before `encore test` (`actions/setup-node`, `actions/setup-go`, `astral-sh/setup-uv`, a Rust toolchain).
