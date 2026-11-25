# Tasks

## 1. Repo lint

- [x] 1.1 Add `.github/workflows/lint.yml` that runs `actionlint` on pull requests and pushes to `main`; verify it passes on the empty `.github/workflows` set and fails on a deliberately broken workflow expression (revert the break)

## 2. Reusable workflow (publish only)

- [x] 2.1 Rewrite `.github/workflows/plugin-release.yml` as a publish-only skeleton: `workflow_call`, inputs `artifact-name` (default `plugin-archive`) and `attest` (default `false`), no `secrets:`, no `permissions` block, no checkout, no Node/pnpm setup, and remove the `node-version` and `run-tests` inputs; verify `actionlint` passes
- [x] 2.2 Add `actions/download-artifact` for `artifact-name` and the artifact contract check (exactly one `*.tgz` and its `.tgz.sha256`, nothing else), failing with a message naming the problem; verify by running the extracted shell snippet locally against a good directory, a directory with two archives, and a directory with a missing `.sha256`
- [x] 2.3 Add `sha256sum -c` on the downloaded checksum; verify locally with a matching file and a tampered archive
- [x] 2.4 Add the tag/version check: read `plugin.json` from the archive with `tar -xzOf` and `jq`, fail with both values when the tag differs, and fail when the archive file name is not `<id>-<version>.tgz`; verify locally with a packed `hello` archive using a matching tag, a mismatching tag and a renamed archive
- [x] 2.5 Add the optional `actions/attest-build-provenance` step gated on `attest`, with the downloaded `.tgz` as subject (the caller grants `id-token: write` and `attestations: write` on the release job); verify `actionlint` passes
- [x] 2.6 Add the "release already has assets" guard using `gh release view` with `GH_REPO` set (no checkout), then the release step with `softprops/action-gh-release`: both assets from the downloaded directory, `generate_release_notes: true`, `prerelease` computed from a `-` in the tag; verify the pre-release expression with local checks for `1.0.0` and `1.0.0-rc.1`

## 3. Documentation

- [x] 3.1 Rewrite `README.md` for the publish-only shape: what the workflow does and what it deliberately does not do, a copy-paste two-job caller `release.yml` (tag trigger `[0-9]+.[0-9]+.[0-9]*`; `build` job with `packages: read`, checkout, pnpm/node setup, install, test, `pnpm exec abinest pack --out artifacts`, `upload-artifact` with `if-no-files-found: error`; `release` job with `needs: build`, `contents: write`, `uses: abinest/gh-actions/.github/workflows/plugin-release.yml@v1`), inputs table (`artifact-name`, `attest`), and the `attest` permission note for the release job; verify the caller snippet passes `actionlint` when saved as a workflow file
- [x] 3.2 Document the artifact contract (one `<id>-<version>.tgz` plus its `.tgz.sha256`, `plugin.json` at the archive root, tag equals its `version`) and the `pnpm pack` vs `pnpm run pack` warning; verify the README example uses neither `pnpm pack` nor a missing `--out`
- [x] 3.3 Document the one-time setup in the README: this repo's Actions access setting, and "Manage Actions access" on each `@abinest/*` package for plugin repos (needed by the plugin's own build job); verify each setting is named with the page where it lives

## 4. Integration

- [ ] 4.1 Confirm `@abinest/cli` with `pack` and without the plugin folder-name check (changeset `cli-drop-folder-check`, needed because a checked-out plugin repo is not named after its id) and without the Prisma generate step (change `cli-build-prisma-independent`), `@abinest/plugin-sdk-server` and `@abinest/plugin-sdk-panel` are published to GitHub Packages (release in the application repo if not); verify with `npm view` against `https://npm.pkg.github.com`
- [ ] 4.2 Move `hello` into its own repo with registry versions in place of `workspace:*`, make its `build`/`pack` scripts run `prisma generate` themselves, add the two-job caller workflow, push a tag matching the archived `plugin.json` version, and verify a GitHub pre-release exists with the `.tgz` and its `.sha256` after the run. The main `plugins` spec requires `plugin.json` `version` to have no pre-release part, so decide how the rc path is exercised (for example a spec change allowing it, or checking the pre-release expression separately) before cutting the tag
- [ ] 4.3 Push a mismatched tag in the hello repo and verify the run fails at the version check with no release; delete the tag afterwards
- [ ] 4.4 Create the `v1` tag on `main` of this repo and verify the hello caller resolves `@v1`

## Workflow follow-up

- Archive the change once the `hello` rc release has passed.
