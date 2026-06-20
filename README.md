# Heisenberg IDE

[![License: MIT AND Apache-2.0](https://img.shields.io/badge/License-MIT%20AND%20Apache--2.0-blue.svg)](LICENSE)

The **Heisenberg IDE** is a fork of [`microsoft/vscode`](https://github.com/microsoft/vscode) at immutable annotated tag `1.124.2`, rebranded as "Heisenberg IDE" and patched for the Heisenberg quantum-computing platform.

This repository is **not** the Heisenberg backend or frontend. It is the editor that loads inside Heisenberg's `<iframe>` shell. The platform repo is [nimesh08/heisenberg-app](https://github.com/nimesh08/heisenberg-app).

## What we change

Ten named-commit patches on top of upstream, applied in order:

1. **product.json rebrand** — name, dataFolderName, no telemetry/gallery/update.
2. **Strip Microsoft trademarks** — logos, "Visual Studio Code" strings.
3. **Disable Marketplace UI** + register no-op gallery service.
4. **Hide SCM, Run-Debug, Terminal viewlets** + unbind every Terminal command.
5. **Force `security.workspace.trust.enabled=false`** (mitigates the June 2026 zero-day).
6. **Strip credential-storage subsystem** entirely (no keytar, no credential-store paths).
7. **Remove `installExtension` command** from the registry.
8. **Force `enableCommandUris=false`** on every webview.
9. **Native quantum viewlets** — Circuits / QPU Jobs / Targets / Settings under `src/vs/workbench/contrib/heisenberg/`.
10. **Bundled `heisenberg-languages` extension** — Spinor / Phonon / Photon TextMate grammars + LSP client.

Each patch is one git commit so rebases against new upstream tags are tractable. See [`patches/INDEX.md`](patches/INDEX.md) for what file each patch touches and why.

## Build

```bash
bash build/heisenberg/apply-patches.sh
bash build/heisenberg/build.sh    # produces dist/heisenberg-ide-X.Y.Z.tar.gz
```

The tarball is consumed by `heisenberg-app` via the `heisenberg update-ide` CLI subcommand.

## Upstream rebase recipe

```bash
git fetch upstream --tags
git checkout -b rebase-1.125 main
git rebase 1.125.2
# Resolve conflicts in files listed in patches/INDEX.md
bash build/heisenberg/build.sh
# Update upstream-baseline.txt with the new tag + sha
```

## License

- **Upstream-derived files** (everything inherited from `microsoft/vscode`) — **MIT** ([LICENSE-MIT](LICENSE-MIT)).
- **Our patches and new files** under `src/vs/heisenberg/**`, `extensions/heisenberg-*/**`, `build/heisenberg/**`, `patches/**` — **Apache-2.0** ([LICENSE-APACHE](LICENSE-APACHE)).
- Combined effective license: see [`LICENSE`](LICENSE).
- [`NOTICE`](NOTICE) attributes upstream and pins the baseline tag.

Authored by **Nimesh Cheedella** `<chnimesh0808@gmail.com>`.
