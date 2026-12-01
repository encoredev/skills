---
name: encore-install
description: Install, upgrade or locate the Encore CLI for the Encore Cloud SDK, including the beta's `encore-beta` binary next to a v1 `encore`, and the language toolchains and optional components it uses. Use when `encore` is missing or reports 1.x, or the person wants the newest release.
---

# Install the Encore CLI

## Check what's installed

```bash
encore version        # 2.x: the Encore CLI for the Cloud SDK. 1.x: Encore v1.
encore-beta version   # the Encore CLI beta, if installed alongside v1
```

- `2.x` from either command: use that binary. If it's `encore-beta`, run every `encore` command in these skills as `encore-beta`.
- Only `1.x`: install the current Encore CLI as below. It also runs v1 apps, by handing their commands to a pinned v1 component.
- Neither: install it.

To upgrade, run `encore version upgrade` (it upgrades on the installation's channel and restarts Encore's background daemon). Ask the person first.

## Install

Pick the line for the person's system:

| System | Command |
| --- | --- |
| macOS or Linux with Homebrew | `brew install encoredev/tap/encore` |
| Linux | `curl -L https://encore.dev/install.sh \| bash` |
| Windows (PowerShell) | `iwr https://encore.dev/install.ps1 \| iex` |

Ask the person before installing: these install outside the project.

**During the beta**, the Encore CLI is published as `encore-beta` so that it doesn't shadow a v1 `encore`:

- Homebrew: `brew install encoredev/tap/encore-beta`
- Otherwise: `curl -sS "https://encore.dev/api/releases/beta?os=<os>&arch=<arch>"`, with `<os>` one of `darwin`, `linux`, `windows` and `<arch>` one of `amd64`, `arm64`. The JSON response has a `url` to a `.tar.gz` and a `sha256_url` to its checksum. Verify the checksum, unpack the archive into a directory the person picks, and put its `bin/encore` on the `PATH` as `encore-beta`.

Done when `encore version` (or `encore-beta version`) prints `2.x`.

During the beta, the SDK packages are prereleases too: install `@encore.dev/sdk@beta` with npm (the `latest` tag is a placeholder), and allow prereleases for `encore-dev` with uv or pip if a resolver refuses them. `encore run`, `encore test` and `encore build` pin the SDK to the CLI's version anyway.

## What else the app needs

Encore downloads local Postgres, Redis, emulators and language runtimes on first use. No Docker is needed for `encore run`, or for `encore build docker --native`.

The language's own toolchain is still the person's to install: Node.js or Bun for TypeScript, Go, Python with `uv`, or Rust with `cargo`. Check for the one the app uses (`node --version`, `go version`, `uv --version`, `cargo --version`), and ask before installing one.

`encore component list` shows what Encore has downloaded. `encore component add` and `encore component prune` install and clean up components.

## Troubleshooting

- **`encore: command not found` right after installing:** the install directory isn't on `PATH` yet. Open a new shell, or add the directory the installer printed.
- **The CLI can't reach its daemon** (`connection error` from `encore status`): run `encore daemon --foreground` in the background and read its output to see why it fails to start.
- **Offline or behind a proxy:** components download on first use, so the first `encore run` with a database needs network access.
