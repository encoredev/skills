---
name: encore-install
description: Install, upgrade or locate the Encore CLI for the Encore Cloud SDK, and the language toolchains and optional components it uses. Use when `encore` is missing or reports v1.x, or the person wants the newest release.
---

# Install the Encore CLI

## Check what's installed

```bash
encore version   # v2.x: the Encore CLI for the Cloud SDK. "encore version v1.x": Encore v1.
```

- `v2.x`: it's installed.
- `v1.x`: install the current Encore CLI as below. It also runs v1 apps, by handing their commands to a pinned v1 component. For v1 commands outside a v1 app, such as `encore v1 app clone`, prefix them with `encore v1`.
- Not found: install it.

To upgrade, run `encore version upgrade` (it upgrades on the installation's channel and restarts Encore's background daemon). Ask the person first.

## Install

Pick the line for the person's system:

| System | Command |
| --- | --- |
| macOS or Linux with Homebrew | `brew install encoredev/tap/encore` |
| Linux | `curl -L https://encore.dev/install.sh \| bash` |
| Windows (PowerShell) | `iwr https://encore.dev/install.ps1 \| iex` |

Ask the person before installing: these install outside the project.

Done when `encore version` prints `v2.x`.

For tab completion, `encore completion <bash|zsh|fish|powershell>` prints a script for the shell's startup file. Add it only if the person asks.

## What else the app needs

Encore downloads local Postgres, Redis, emulators and language runtimes on first use. No Docker is needed for `encore run`, or for `encore build docker --native`.

The language's own toolchain is still the person's to install: Node.js or Bun for TypeScript, Go, Python with `uv`, or Rust with `cargo`. Check for the one the app uses (`node --version`, `go version`, `uv --version`, `cargo --version`), and ask before installing one.

`encore component list` shows what Encore has downloaded. `encore component add` installs a component, `encore component remove` removes one, and `encore component prune` removes the ones nothing uses.

## Troubleshooting

- **`encore: command not found` right after installing:** the install directory isn't on `PATH` yet. Open a new shell, or add the directory the installer printed.
- **The CLI can't reach its daemon** (`connection error` from `encore status`): run `encore daemon --foreground` in the background and read its output to see why it fails to start.
- **Offline or behind a proxy:** components download on first use, so the first `encore run` with a database needs network access.
