# Proposal

## Why

Each abinest plugin lives in its own repository and ships as a deterministic `.tgz` produced by `abinest pack`. Plugins differ in how they build: some need `prisma generate`, some have a UI bundle, some run extra checks. A shared workflow that also installs, tests and packs would force one pipeline on all of them, and every difference would become another input. The part that must be identical across plugins is the publishing: verify the archive, check it against the tag, and create the GitHub Release. This change adds a reusable workflow that does only that. Each plugin repo builds and packs in its own job and hands the archive over as a workflow artifact. `hello` is moving to its own repo and is the first consumer.

## What Changes

- Add a reusable GitHub Actions workflow (`workflow_call`) at `.github/workflows/plugin-release.yml` in `abinest/gh-actions`.
- The workflow downloads a workflow artifact produced by the caller's own build job, verifies the checksum, verifies the pushed tag equals the `version` in the `plugin.json` inside the archive, optionally attests the archive, and creates a GitHub Release that carries `<id>-<version>.tgz` and `<id>-<version>.tgz.sha256`.
- The workflow does not check out the plugin repo, set up Node or pnpm, install dependencies, run tests, or run `abinest pack`. The plugin repo owns all of that in a `build` job of its caller workflow.
- Pre-release tags (for example `1.2.0-rc.1`) create a GitHub pre-release.
- Optional build provenance attestation for the archive, off by default.
- Add a lint workflow in this repo that runs `actionlint` on every workflow file, so syntax and expression mistakes are caught before a `v1` tag is moved.
- Document consumer setup: the two-job caller workflow, the artifact contract, required permissions, and the one-time "Actions access" setting on this repo and on the `@abinest/*` packages (the latter is needed by the plugin's own build job, not by the shared workflow).
- Version the workflow with a moving major tag (`v1`).

## Capabilities

### New Capabilities
- `plugin-release-workflow`: the reusable workflow's inputs, artifact contract, tag/version validation, checksum verification, and GitHub Release contents.

### Modified Capabilities

None. The archive format stays defined by `plugin-archive` in the application repo; this change only consumes it.

## Impact

- New files in `abinest/gh-actions`: the reusable workflow, an `actionlint` workflow, and a README.
- The shared workflow no longer depends on `@abinest/cli`, GitHub Packages, Node or pnpm. Those requirements move to the plugin's own build job. `hello` still needs `@abinest/cli` (with `abinest pack`), `@abinest/plugin-sdk-server` and `@abinest/plugin-sdk-panel` published to GitHub Packages, which requires a new release of the main monorepo.
- Callers need `contents: write` on the release job, and `packages: read` only on their own build job. `id-token: write` and `attestations: write` go on the release job when `attest` is true.
- Repo/org settings: this repo must allow access from other repos in the org, and the `@abinest/*` packages must grant Actions access to plugin repos.
- The `plugin-release.yml` already drafted in this repo is rewritten to this shape. It has no consumers yet and `v1` is not tagged, so there is no migration.
- No change to the API, panel, or archive format.
