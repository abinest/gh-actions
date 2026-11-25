# Design

## Context

See proposal.md (Why). Facts that shape the approach:

- `abinest pack` (in the application monorepo, spec `plugin-archive`) builds the plugin, validates `plugin.json`, writes a deterministic `<id>-<version>.tgz` and a `sha256sum`-compatible `.tgz.sha256`, and accepts `--out <dir>`. It no longer runs `prisma generate` (change `cli-build-prisma-independent`), so a plugin already has to own part of its build pipeline. The archive holds `plugin.json` at its root.
- Plugins differ in what building takes (Prisma client generation, UI bundle, tests). Encoding that in a shared workflow means one input per difference.
- The application monorepo's `release.yml` is the house style: bare `X.Y.Z` tags, pinned major versions of official actions, `softprops/action-gh-release`, `GITHUB_TOKEN` for GitHub Packages.
- `@abinest/*` packages are on `https://npm.pkg.github.com`. A plugin build job needs a registry-scoped `.npmrc` entry and a token with `packages: read` to install them. Within one organization, `GITHUB_TOKEN` is enough once the package grants Actions access to the repo.
- Each plugin is its own repo and the plugin root is the repo root. `plugin.json` is the only version that counts.

## Goals / Non-Goals

**Goals:**
- A plugin repo owns how it builds, tests and packs; the shared workflow owns only how an archive becomes a release.
- A bad tag, a corrupt archive, or a missing artifact stops before any release exists.
- The released checksum is the one `abinest pack` wrote, and the released bytes are the bytes the plugin's build job produced.

**Non-Goals:**
- Installing or discovering archives on the host side.
- Monorepos with several plugins, per-plugin tag prefixes, or a `plugin-dir` input.
- CHANGELOG-based release notes or changesets in plugin repos.
- Signing the archive itself, or changing the archive format.
- Publishing the plugin to an npm registry or a container registry.
- Shipping a reusable build workflow or composite action for plugin builds. A plugin that wants one can add it later without touching the publish contract.

## Decisions

### D1. Reusable workflow that only publishes, with a workflow artifact as the hand-over

`.github/workflows/plugin-release.yml` with `on: workflow_call`. A reusable workflow owns its job, permissions and runner, so every plugin gets an identical release job. The plugin repo's caller workflow has two jobs:

```
 PLUGIN REPO (caller)                         SHARED (gh-actions)
 +--------------------------------+           +--------------------------------+
 | job: build  (plugin owns it)   |           | plugin-release.yml             |
 |  checkout, pnpm, node, install |           |  download-artifact             |
 |  prisma generate, test, pack   |   needs   |  artifact contract check       |
 |  upload-artifact (tgz+sha256)  | --------> |  sha256sum -c                  |
 +--------------------------------+           |  tag == archived manifest?     |
                                              |  attest (if attest)            |
                                              |  release already has assets?   |
                                              |  action-gh-release             |
                                              +--------------------------------+
```

The contract between the two is the artifact: a name (`artifact-name`, default `plugin-archive`) and its content (one `.tgz`, one `.tgz.sha256`). `actions/upload-artifact` is used with `if-no-files-found: error`. Nothing else crosses the boundary, so the shared workflow has no Node, pnpm, registry or checkout concern.

Alternatives considered:
- Single job with a `build-command` input: shorter caller, but the shared workflow still sets up Node and pnpm, authenticates to GitHub Packages and installs, so the plugin does not own its build environment.
- Composite action called from the plugin's own job: leaves permissions and job structure to each caller, which is the drift this change removes.

Consumers pin `@v1`, a moving major tag. A breaking change to inputs or behavior ships as `v2`.

### D2. No package auth in the shared workflow

The workflow declares no `secrets:` and never touches GitHub Packages. The plugin's build job does: it uses `actions/setup-node` with `registry-url` and `scope`, supplies `${{ github.token }}` as `NODE_AUTH_TOKEN` for `pnpm install`, and has `packages: read` on that job only. One-time setup per package: add each plugin repo, or the org's plugin repos, under the package's "Manage Actions access". A PAT-based variant is only needed if a plugin repo ever lives outside the org, and is out of scope.

Alternative considered: an `NPM_READ_TOKEN` secret per plugin repo. Rejected because it adds a secret to rotate in every repo for no gain inside one org.

### D3. Step order: cheap checks first, before any side effect

```
download-artifact (artifact-name)
  -> artifact contract: exactly 1 *.tgz + its .sha256
  -> sha256sum -c
  -> read plugin.json from the archive (tar -xzOf, jq)
  -> tag == manifest.version ?  file name == <id>-<version>.tgz ?
  -> release already has assets ? -> fail
  -> attest (if attest)
  -> create release with 2 assets
```

The version check reads `plugin.json` out of the archive rather than from a checkout. That checks the bytes that will be published, not the repo state, so a build that packed a stale manifest cannot slip past a correct repo. `jq` is preinstalled on `ubuntu-latest`, so the workflow needs no setup step for it. The release id and version come from the same manifest and name the asset paths. Tag, manifest and the existing-release guard all run before attestation, so a bad tag or a rerun never produces an attestation.

### D4. Release creation

`softprops/action-gh-release` with `files:` set to the two paths, `generate_release_notes: true`, and `prerelease` computed from the tag. Pre-release is detected with a shell check that the tag contains `-` after the `X.Y.Z` core. The action has no input to forbid replacing assets, so an earlier step runs `gh release view` and fails the run when the tag's release already has assets. A rerun on an already-released tag therefore fails instead of silently swapping bytes, because the checksum is a build identity. Without a checkout, `gh` is pointed at the repo with `GH_REPO`.

Alternative considered: `gh release create` in a script. Equivalent, but the action is already used in the application repo, so we keep one tool for the same job.

### D5. Tests belong to the plugin's build job

The shared workflow runs no tests. A plugin's tests are part of its build job, which is where the release gate belongs: `release` has `needs: build`, so a failing test or pack stops before the shared workflow starts. Lint and typecheck are likewise the plugin's choice.

### D6. Attestation is opt-in and happens in the release job

`actions/attest-build-provenance` needs `id-token: write` and `attestations: write`. A called workflow cannot be granted more than its caller gives it, and GitHub rejects the run at startup when a job asks for more, even if the step is skipped. So the reusable workflow declares no `permissions` and uses the caller's token as granted. A caller that sets `attest: true` adds those two permissions to its release job only; the build job never needs them. This is documented in the README. The attestation covers only the `.tgz`, and its subject is the downloaded file, so it names the shared workflow as the publisher of the bytes the build job produced.

Alternative considered: attesting in the plugin's build job. It would tie the provenance to the real build, but it puts `id-token: write` in every plugin's build job. Revisit if plugins ever need provenance that names their own build.

### D7. Testing the workflow itself

The workflow takes whatever artifact the caller uploaded, so a fixture plugin is not needed for the shared side, but exercising it still needs a caller run with a real tag. This repo gets a `lint.yml` that runs `actionlint` on pull requests, which catches syntax, expression and permission mistakes. End-to-end behavior is checked by the first `hello` release, cut as a pre-release tag (`0.0.1-rc.1`) so it also exercises the pre-release path. The real `v1` tag moves only after that run passes.

## Risks / Trade-offs

- [`@abinest/cli` with `pack` or the SDK packages not yet published] → Publishing them is a prerequisite task in the application repo; the plugin's build job cannot run before it, so the workflow cannot be verified end to end before it.
- [Org setting blocks cross-repo workflow use if this repo is private] → The README lists the Access setting to enable; the first `hello` run exposes a misconfiguration immediately.
- [Moving `v1` tag can break all plugins at once] → Changes pass `actionlint` and an rc release of `hello` first; breaking changes get a new major tag.
- [Each plugin writes its own build job, so build setups can drift] → Accepted; that is the intended ownership. The README gives a copy-paste build job as a starting point.
- [A plugin could upload an archive that was not built from the tagged commit] → The tag/manifest check and the attestation narrow this, but the shared workflow trusts the artifact from the same run. Callers that need stronger guarantees attest in their build job (see D6).
- [`pnpm pack` is pnpm's own command, not the plugin's `pack` script] → The README example calls `pnpm exec abinest pack` / `pnpm run pack`, never `pnpm pack`.
- [No automated end-to-end test inside this repo] → Accepted; the rc release of `hello` is the integration test, and rollback is cheap (delete the pre-release and tag).

## Migration Plan

1. Publish `@abinest/*` packages (including `plugin-sdk-panel`) from the application repo.
2. Land this change, tag `v1`. The earlier single-job draft of `plugin-release.yml` was never tagged or consumed, so it is simply replaced.
3. Move `hello` to its own repo, add the two-job caller workflow, set package Actions access, push a tag.
4. Rollback: delete the bad release and tag in the plugin repo and fix forward; point callers at the previous workflow tag if `v1` was moved wrongly.
