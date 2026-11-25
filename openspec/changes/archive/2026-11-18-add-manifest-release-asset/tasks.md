# Tasks

## 1. Workflow

- [x] 1.1 In `.github/workflows/plugin-release.yml`, after the "Verify archive against tag" step passes, extract the manifest with `tar -xzOf "$ARCHIVE" plugin.json > "$RUNNER_TEMP/release/plugin.json"` (redirect straight to the file, never through a shell variable, which would strip trailing newlines), keeping it outside `artifact/` so the downloaded files stay untouched; verify `actionlint` passes
- [x] 1.2 Add the extracted `plugin.json` to the `files` list of the "Create GitHub Release" step (with `fail_on_unmatched_files: true` still set) and update the header comment if it names the assets; verify `actionlint` passes and the step lists exactly three files

## 2. Documentation

- [x] 2.1 Update `README.md` (Plugin release section and asset list) to name the three assets, state that `plugin.json` is extracted unchanged from the archive for `abinest/plugin-registry`, and that callers still upload only the archive and checksum; verify the artifact contract section is unchanged

## 3. Verification

- [x] 3.1 Release a pre-release tag of `abinest/hello-plugin` (for example `0.1.1-rc.1`) against the branch of this change and verify the release has exactly `hello-plugin-0.1.1-rc.1.tgz`, its `.sha256`, and `plugin.json`, and that `sha256sum` of the downloaded `plugin.json` equals that of `tar -xzOf hello-plugin-0.1.1-rc.1.tgz plugin.json`; delete the test release and tag afterwards

## Workflow follow-up

- Merge to `main`. `abinest/hello-plugin` calls the workflow at `@main`; this repository has no `v1` tag yet, so moving it is not needed until one exists.
- Archive the change after review.
