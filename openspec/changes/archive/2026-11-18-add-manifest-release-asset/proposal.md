# Proposal

## Why

`abinest/plugin-registry` builds an index of plugin releases across the organization from each release's `plugin.json`. Today the manifest exists only inside `<id>-<version>.tgz`, so the indexer would have to download and unpack every archive. Publishing the manifest as its own release asset lets the registry read a few hundred bytes per release instead.

## What Changes

- The release workflow extracts `plugin.json` from the verified archive and uploads it as a third release asset named `plugin.json`, next to `<id>-<version>.tgz` and `<id>-<version>.tgz.sha256`.
- The uploaded `plugin.json` is byte-identical to the one inside the archive, so the registry sees exactly the manifest that the host will install.
- The artifact contract for callers does not change: callers still upload only the archive and its checksum. No caller change and no new input.
- README describes the three assets and why `plugin.json` is there.

Not a breaking change for callers. Consumers that assumed exactly two assets on a plugin release (none are known) would see a third.

## Capabilities

### New Capabilities
<!-- None. -->

### Modified Capabilities
- `plugin-release-workflow`: the release now carries `plugin.json` as a third asset, extracted unchanged from the archive.

## Impact

- `.github/workflows/plugin-release.yml`: extract the manifest to a file and add it to the release files.
- `README.md`: Plugin release section and asset list.
- Plugin repositories: nothing to change; the next release after the `v1` tag moves picks it up (`abinest/hello-plugin` calls the workflow at `@main`).
- Existing releases are not backfilled. No plugin has released yet (`abinest/hello-plugin` has no releases), so nothing is missing from the registry.
- `abinest/plugin-registry` change `add-plugin-index` depends on this asset; until this ships it reports every release as missing `plugin.json`.
