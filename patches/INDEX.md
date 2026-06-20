# Patch series — INDEX

Each patch is a single named git commit on `main`, applied in order on top of the upstream baseline pinned in [`upstream-baseline.txt`](../upstream-baseline.txt). To audit a rebase, only the upstream files listed below need to be re-checked.

## Order of application

| # | Patch dir | Touches | Purpose |
|---|---|---|---|
| 01 | `01-product-json/` | `product.json`, `resources/web/manifest.json` | Rebrand to "Heisenberg IDE", strip telemetry/gallery/update URLs |
| 02 | `02-strip-trademarks/` | `src/vs/workbench/browser/parts/titlebar/*`, `resources/server/*`, every Microsoft logo asset | Replace MS logos with Heisenberg assets, swap user-facing strings |
| 03 | `03-disable-marketplace/` | `src/vs/workbench/contrib/extensions/*`, `src/vs/platform/extensionManagement/common/extensionGalleryService.ts` | No-op gallery service; hide the Extensions activity-bar item |
| 04 | `04-trim-viewlets/` | `src/vs/workbench/contrib/{scm,debug,terminal}/browser/*.contribution.ts` | Hide SCM, Run-Debug, Terminal viewlets and unbind every Terminal command |
| 05 | `05-workspace-trust-off/` | `src/vs/workbench/services/workspaces/common/workspaceTrust.ts` (or equivalent) | Force `security.workspace.trust.enabled=false` (mitigates June 2026 zero-day) |
| 06 | `06-strip-credential-storage/` | `src/vs/platform/credentials/**` and consumers | Remove keytar binding, credential-store paths |
| 07 | `07-remove-installExtension/` | `src/vs/workbench/services/extensionManagement/**` | Strip the `installExtension` command from the registry |
| 08 | `08-webview-no-command-uris/` | `src/vs/workbench/contrib/webview/**` | Force `enableCommandUris=false` on every `IWebviewService.createWebviewElement` |
| 09 | `09-quantum-viewlets/` | NEW: `src/vs/workbench/contrib/heisenberg/**` + activity-bar registration | Native Circuits / QPU Jobs / Targets / Settings viewlets, editor Run/Save/SDK-switcher, status-bar items |
| 10 | `10-bundled-languages-extension/` | NEW: `extensions/heisenberg-languages/**` | Spinor / Phonon / Photon TextMate grammars + LSP client (`vscode-languageclient/browser`) |

## Rebase recipe

```bash
git fetch upstream --tags
git checkout -b rebase-1.125 main
git rebase 1.125.2     # or whatever the next upstream tag is
# Conflicts will be in the files listed above. Resolve, then:
bash build/heisenberg/build.sh   # smoke-test the bundle
# Update upstream-baseline.txt with the new tag + sha
git push -u origin HEAD
```
