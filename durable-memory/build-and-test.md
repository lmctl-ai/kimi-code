# Build and test

Use pnpm (see `pnpm-workspace.yaml`). Install with `pnpm install`; build, lint and test through the root `package.json` scripts and the per-package scripts. CI is `.github/workflows/ci.yml`; releases run `release.yml`, which calls the reusable `_native-build.yml` to build multi-OS Bun executables.

`_native-build.yml` also accepts `workflow_dispatch` (same inputs, no signing secrets) so it can be run by hand: `gh workflow run _native-build.yml`.
