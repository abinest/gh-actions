# abinest/gh-actions

Shared GitHub Actions workflows for abinest repositories.

## Plugin release

`.github/workflows/plugin-release.yml` publishes a plugin archive that the plugin repository built itself. It downloads the archive from a workflow artifact, verifies the checksum, checks that the pushed tag equals the `version` in `plugin.json`, and creates a GitHub Release with the archive, its checksum and the manifest.

In your plugin repository, a `build` job packs the plugin and uploads the artifact, and a `release` job calls the shared workflow:

```yaml
  release:
    needs: build
    permissions:
      contents: write
    uses: abinest/gh-actions/.github/workflows/plugin-release.yml@v1
```

Then release by pushing a version tag that equals the `version` in `plugin.json`:

```sh
git tag 0.2.0 && git push origin 0.2.0
```

The full workflow file, the artifact contract, the inputs and build provenance are in the documentation:

**[Releasing a plugin →](https://abinest.github.io/docs/plugins/releasing)**

## Maintaining this repository

- **Access.** While this repository is private or internal, allow the organization's repositories to call it: Settings → Actions → General → Access → "Accessible from repositories in the 'abinest' organization".
- **Versioning.** Plugin repositories pin `@v1`, a moving major tag. A breaking change to inputs or behaviour is released as `v2`.
- **Checks.** Pull requests are checked with `actionlint`.

## License

[Apache-2.0](./LICENSE)
