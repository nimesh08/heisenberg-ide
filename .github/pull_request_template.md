# Pull Request

## Summary
<!-- 1-3 bullets describing what changed and why. -->

## Patch awareness
- [ ] If this PR modifies upstream-derived files, the changes are isolated to the appropriate `patches/NN-*/` directory and the file is also listed in `patches/INDEX.md`
- [ ] If this PR adds new Heisenberg-authored files, they are under `src/vs/heisenberg/**`, `extensions/heisenberg-*/**`, `build/heisenberg/**`, `resources/heisenberg/**`, or `webviews/**` AND carry the SPDX header `# SPDX-License-Identifier: Apache-2.0` + `# Copyright 2026 Nimesh Cheedella`
- [ ] If this PR is a rebase against a new upstream tag, `upstream-baseline.txt` is updated to the new tag + sha

## Test plan
- [ ] `bash build/heisenberg/apply-patches.sh` succeeds
- [ ] `bash build/heisenberg/build.sh` produces a bundle and `verify-no-ms-trademark.js` passes
- [ ] Smoke-tested in a browser against a local heisenberg-app: title bar reads "Heisenberg IDE"; activity bar has no Extensions/SCM/Run-Debug/Terminal icons; no off-origin network calls; no CSP violations

## Security review
- [ ] No new path that would allow an extension to install another extension
- [ ] No new path that would allow webviews to invoke command URIs
- [ ] No regression of the credential-storage strip (no `keytar`, no credential-store paths reintroduced)

---
By submitting this PR, I confirm I am the author or have rights to contribute the change.
- Upstream-derived modifications: MIT
- New Heisenberg-authored files: Apache-2.0
