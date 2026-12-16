# Module_Plex

Plex integration module

XC_VM module distributed as a standalone repository. The panel installs it from
this repo's GitHub releases (see `update` in `module.json`).

## Upgrading to 1.1.5

Pause Plex sync and Watchfolder scans during the upgrade. Update XC_VM to
2.8.0 or later and run its database migrations. Update Watchfolder to 1.4.0
or later, then update Plex and resume both jobs. Check **VOD Import Logs**
for the results of the next sync.

## Release

Each release tag equals the `module.json` `version` (plain semver, no `v`).
Pushing a tag runs `.github/workflows/release.yml`, which builds and uploads:

- `module.tar.gz` — the module tree (`module.json` at the archive root)
- `hashes.md5` — `<md5>  module.tar.gz`

Release notes are generated from conventional commits by git-cliff. Full
checklist: [RELEASE.md](RELEASE.md).

## License

AGPL-3.0 — see [LICENSE](LICENSE).
