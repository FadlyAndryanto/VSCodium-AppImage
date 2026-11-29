# VSCodium AppImage

This repository builds and publishes an **x86_64 VSCodium AppImage** from the official VSCodium Debian package.

The build runs automatically every three hours. You can also start it manually, choose a specific VSCodium version, or rebuild a version that already has a release. The resulting release includes the AppImage, its zsync update data, appinfo metadata, and SHA-256 checksums.

## How it works

The workflow is split into three jobs so it can check for new releases before spending time on a build, and keep release-writing permissions away from the build itself.

1. **Resolve** checks the requested version, or looks up the latest VSCodium release when no version is supplied. It then checks whether this repository already has a release for that version.
2. **Build** downloads the matching AMD64 `.deb`, prepares an AppDir, and creates the AppImage with `pkgforge-dev/appimagetool`.
3. **Publish** downloads the build artifacts, verifies their checksums, and creates or updates the matching GitHub release.

If a release for the selected version already exists, the workflow skips the build by default. This avoids rebuilding the same version on every scheduled run.

## When the workflow runs

The workflow is defined in GitHub Actions and has two triggers:

- **Schedule:** every three hours, at 23 minutes past the hour (`23 */3 * * *`, UTC).
- **Manual:** from the **Actions** tab using **Build VSCodium AppImage** and **Run workflow**.

### Manual options

| Input | What it does |
| --- | --- |
| `version` | Build a specific VSCodium version, such as `1.143.17232`. Leave it empty to use the latest upstream release. A leading `v` is accepted. |
| `rebuild` | Set to `true` to rebuild and replace the assets when this repository already has a release for that version. The default is `false`. |

The version must contain three numeric components. The workflow also confirms that the requested version exists upstream before continuing.

## What's included in a release

Each successful build publishes these files:

| File | Purpose |
| --- | --- |
| `*.AppImage` | The runnable VSCodium application. |
| `*.AppImage.zsync` | Metadata used by zsync-compatible AppImage update tools. |
| `appinfo` | AppImage metadata generated during packaging. |
| `SHA256SUMS` | SHA-256 hashes for the AppImage, zsync file, and appinfo. |

The release title follows this format:

```text
VSCodium <version> — DWARFS AppImage
```

The release notes record the VSCodium version, the appimagetool version used, and the included build files.

## Build details

- **Platform:** Ubuntu 24.04 GitHub-hosted runner.
- **Architecture:** x86_64 / AMD64.
- **Upstream package:** the official VSCodium `codium_<version>_amd64.deb` release asset.
- **Packaging:** the Debian package is extracted into an AppDir. The desktop entry, icon, and `AppRun` launcher are prepared for AppImage use.
- **AppImage tooling:** the latest release of [`pkgforge-dev/appimagetool`](https://github.com/pkgforge-dev/appimagetool) is downloaded for each build.
- **Compression:** DWARFS, with launch optimization enabled and a launch profile generated during packaging.
- **FUSE:** the runner installs the FUSE dependencies required by appimagetool.

The workflow checks that the downloaded Debian package is AMD64 and that the expected VSCodium executable, desktop entry, and icon are present. After packaging, it checks that exactly one non-empty AppImage and one non-empty zsync file were produced, and that the DWARFS profile and `appinfo` sidecar exist.

## Download and run

1. Open this repository's **Releases** page.
2. Open the release for the VSCodium version you want.
3. Download the `.AppImage` file.
4. Make it executable and launch it:

```bash
chmod +x ./<downloaded-file>.AppImage
./<downloaded-file>.AppImage
```

The AppImage is built for **64-bit x86 Linux**. It is not an ARM64 build.

## Verify a download

Download `SHA256SUMS` alongside the AppImage and the other listed files. In the directory containing those files, run:

```bash
sha256sum --check --strict SHA256SUMS
```

Each listed file should report `OK`. A missing file or a checksum mismatch means the downloaded set is incomplete or does not match the published checksums.

## Release behavior

Releases are identified by the VSCodium version, for example `1.143.17232`.

- If the release does not exist in this repository, the workflow creates it.
- If it already exists and `rebuild` is `false`, the workflow exits without building.
- If it already exists and `rebuild` is `true`, the workflow uploads the newly built assets with `--clobber` and updates the release title and notes.

The publishing job verifies `SHA256SUMS` before it changes a release. The build job has read-only repository permissions; only the publishing job receives `contents: write` permission.

## Workflow file

The automation is defined in:

```text
.github/workflows/build-vscodium-appimage.yml
```

GitHub Actions must be enabled for the repository. The workflow uses the repository's `GITHUB_TOKEN` to read release information and publish assets; no separate personal access token is configured in the workflow.

## Upstream projects

- [VSCodium releases](https://github.com/VSCodium/vscodium/releases)
- [pkgforge-dev/appimagetool](https://github.com/pkgforge-dev/appimagetool)
