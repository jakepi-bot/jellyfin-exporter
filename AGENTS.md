# AGENTS.md — jellyfin-exporter

A Jellyfin plugin that exports movies, shows and seasons to a directory using
Jellyfin's own FFmpeg, with named export profiles (codec, resolution, audio)
and a dashboard Exporter page + job history.

**Repo class: Public.** C# / .NET plugin (`Jellyfin.Plugin.Exporter`, .NET SDK
per `global.json`), Python helper scripts, Jellyfin 12.4 target. Branch `main`.

## Commands

```bash
dotnet build -c Release
dotnet test -c Release                 # unit tests + real-FFmpeg export tests
python3 scripts/package.py             # -> artifacts/jellyfin-exporter_<version>.zip
python3 scripts/update_manifest.py --version <X.Y.Z.W> --zip artifacts/jellyfin-exporter_<X.Y.Z.W>.zip --check
bash scripts/verify-install.sh ...     # throwaway jellyfin/jellyfin:12.4 container smoke
```

`dotnet test` needs FFmpeg on PATH (CI installs it); Docker is required only
for the verify scripts.

## Project structure

- `Jellyfin.Plugin.Exporter.slnx` + `src/` — plugin, export worker, FFmpeg
  command builder, dashboard config pages, API endpoints
- `tests/Jellyfin.Plugin.Exporter.Tests/` — unit/contract/real-FFmpeg tests
- `Directory.Build.props` — **single source of truth for the plugin version**
  (`<Version>`) and Jellyfin target ABI; bump here first
- `manifest.json` — Jellyfin plugin-repository manifest (versions, zip checksum);
  updated by the release workflow
- `scripts/` — `package.py`, `update_manifest.py`, `verify-*.sh`, `verify-*.js`
- `artifacts/` — packaged zip output (ignored; not committed)

## Testing

- `dotnet test -c Release` — layout contract, FFmpeg command builder for every
  codec/resolution/audio option, real-FFmpeg export runs, job history/status.
- Optionally `verify-config-error-ui.js`, `verify-status-ui.js`,
  `verify-tv-modal.js` (UI scripts) and `verify-install.sh` against Docker.
- Version/zip/manifest consistency is enforced by `release.yml` and
  `update_manifest.py --check`.

## Conventions

- **Version**: edit `<Version>` in `Directory.Build.props` (e.g. `0.8.1.0`),
  tag `v<Version>`, release workflow builds the zip, publishes the release and
  updates `manifest.json` (with checksum). The README "Status: 0.x" line may
  lag — `Directory.Build.props` + `manifest.json` are authoritative.
- C# style follows existing files; keep FFmpeg command building pure/testable
  and never shell-interpolate untrusted filenames (use argument lists).
- Filesystem export layout (Movies/TV layout) is part of the contract — keep
  tests updated if it changes; leave no partial files behind.
- Never commit secrets, Jellyfin API keys, personal hostnames/paths, or real
  media files; artifacts in `artifacts/` stay out of git.

## Git workflow

- `main` is the source of truth; check `git status --short` and
  `git log @{u}..HEAD`; no force-push. Release identity:
  `jakepi-bot <jakepi-bot@users.noreply.github.com>`.

## Boundaries

- ✅ Always: build + `dotnet test -c Release` before commits; bump
  `Directory.Build.props` and let `scripts/update_manifest.py` update the
  manifest; keep `manifest.json` checksum matching the zip.
- ⚠️ Ask first: changing `Directory.Build.props` version/target ABI, export
  layout, FFmpeg profiles, or adding NuGet packages.
- 🚫 Never: commit `artifacts/` zips, secrets, personal data, or hand-edit
  `manifest.json` versions without the matching checksum/zip.

## Gotchas

- Real export tests invoke FFmpeg; without it on PATH they fail (not a code bug).
- `scripts/package.py` reads `<Version>` and `<JellyfinTargetAbi>` from
  `Directory.Build.props`; a tag that does not match the version fails the
  release workflow.
- `verify-install.sh` expects a Docker host and downloads `jellyfin/jellyfin:12.4`.
