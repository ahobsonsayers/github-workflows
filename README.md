# GitHub Workflows

Generic reusable GitHub workflows for my projects.

## Contents

- [Docker Build & Push](#docker-build--push)
- [Docker Update App Version](#docker-update-app-version)
- [GitHub Actions Lint](#github-actions-lint)
- [Go Lint](#go-lint)
- [Python Lint](#python-lint)
- [Flutter Lint](#flutter-lint)
- [Flutter Build](#flutter-build)
- [Release](#release)

## Docker Build & Push

Requires:
- `secrets: inherit`
- Registry credentials for registries other than `ghcr.io`:
  - `DOCKER_REGISTRY_USERNAME` variable
  - `DOCKER_REGISTRY_PASSWORD` secret

Pushes to `ghcr.io` by default. For `ghcr.io`, use `image-name: owner/repo`. Also pushes a `sha-<commit sha>` tag alongside the given tags.

```yaml
permissions:
  contents: read
  packages: write

jobs:
  build:
    uses: ahobsonsayers/github-workflows/.github/workflows/docker-build-push.yaml@main
    secrets: inherit
    with:
      image-name: ahobsonsayers/my-app
      image-tags: |
        latest
```

## Docker Update App Version

```yaml
permissions:
  contents: write

jobs:
  update:
    uses: ahobsonsayers/github-workflows/.github/workflows/docker-update-app-version.yaml@main
    with:
      app-name: My App
      dockerfile: Dockerfile
      version-arg: APP_VERSION
      version-source: github
      version-source-github-repo: owner/repo
```

## GitHub Actions Lint

Lints workflows with actionlint and YAML with yamllint. Also runs on push and pull requests to `main` in this repo.

```yaml
permissions:
  contents: read

jobs:
  lint:
    uses: ahobsonsayers/github-workflows/.github/workflows/github-actions-lint.yaml@main
```

## Go Lint

```yaml
permissions:
  contents: read

jobs:
  lint:
    uses: ahobsonsayers/github-workflows/.github/workflows/go-lint.yaml@main
```

## Python Lint

```yaml
permissions:
  contents: read

jobs:
  lint:
    uses: ahobsonsayers/github-workflows/.github/workflows/python-lint.yaml@main
```

## Flutter Lint

```yaml
permissions:
  contents: read

jobs:
  lint:
    uses: ahobsonsayers/github-workflows/.github/workflows/flutter-lint.yaml@main
```

## Flutter Build

Builds an APK with `flutter build apk` and uploads it as the `flutter-apk` workflow artifact. `app-name` is required and renames `app-*.apk` files to `<app-name>-*.apk` before upload. `build-mode` defaults to `release` and maps to `--release`, `--debug`, or `--profile`. `release-name` is required when uploading and used as both the release tag and release name. Set `upload-release-artifacts: true` to attach `build/app/outputs/flutter-apk/*.apk` to a release; it requires `contents: write`. `prerelease: true` marks the release as a prerelease. `clobber: true` overwrites artifacts with the same name. Creates the tag and release if missing.

For a rolling `develop` prerelease on push to `main`, pass `app-name: my-app`, `upload-release-artifacts: true`, `release-name: develop`, `prerelease: true`, and `clobber: true`.

```yaml
permissions:
  contents: write

jobs:
  build:
    uses: ahobsonsayers/github-workflows/.github/workflows/flutter-build.yaml@main
    with:
      app-name: my-app
      release-name: v1.2.3
      upload-release-artifacts: true
```

## Release

Requires:
- `secrets: inherit`
- `contents: write` and `packages: write` permissions
- Registry credentials for registries other than `ghcr.io`:
  - `DOCKER_REGISTRY_USERNAME` variable
  - `DOCKER_REGISTRY_PASSWORD` secret

Promotes `sha-<commit sha>` to `latest` and the release tag when `image-name` is set.
Set `promote-image: false` to disable promotion.

```yaml
permissions:
  contents: write
  packages: write

jobs:
  release:
    uses: ahobsonsayers/github-workflows/.github/workflows/release.yaml@main
    secrets: inherit
    with:
      image-name: ahobsonsayers/my-app
```
