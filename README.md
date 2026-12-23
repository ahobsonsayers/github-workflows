# GitHub Workflows

Generic reusable GitHub workflows for my projects.

## Contents

- [Docker Build & Push](#docker-build--push)
- [Docker Update App Version](#docker-update-app-version)
- [Go Lint](#go-lint)
- [Python Lint](#python-lint)
- [Flutter Lint](#flutter-lint)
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
