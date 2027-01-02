# GitHub Workflows

Generic reusable GitHub workflows for my projects.

## Contents

- [Docker Build & Push](#docker-build--push)
- [Docker Update App Version](#docker-update-app-version)
- [GitHub Actions Lint](#github-actions-lint)
- [Go Lint](#go-lint)
- [Python Lint](#python-lint)
- [Python Test](#python-test)
- [Android Lint](#android-lint)
- [Android Build](#android-build)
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
    with:
      image-name: ahobsonsayers/my-app
      image-tags: |
        latest
    secrets: inherit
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

## Python Test

```yaml
permissions:
  contents: read

jobs:
  test:
    uses: ahobsonsayers/github-workflows/.github/workflows/python-test.yaml@main
```

## Android Lint

Runs `./gradlew lint ktlintCheck` with Java 21 by default. Requires the ktlint Gradle plugin. Set `java-version` to override the Java version.

```yaml
permissions:
  contents: read

jobs:
  lint:
    uses: ahobsonsayers/github-workflows/.github/workflows/android-lint.yaml@main
```

## Android Build

Builds all APKs produced by `./gradlew assembleDebug` or `assembleRelease` and uploads them as the `android-apk-<build-mode>` workflow artifact.

- `app-name` is required and renames APKs to `<app-name>-*.apk`.
- `build-mode` is `debug` or `release` (default).
- `versionName` is `git describe --tags --always` with a leading `v` stripped. If the commit has an exact `X.Y.Z` or `vX.Y.Z` tag it is that tag without `v`, and `versionCode` is the commit count; otherwise `versionCode` is the workflow run number.
- `release-name` is required when uploading and sets both the tag and release name.
- The workflow passes `-PversionName` and `-PversionCode` to Gradle. The app module must apply them, for example:

```kotlin
android {
    defaultConfig {
        versionName = providers.gradleProperty("versionName").orNull ?: "1.0"
        versionCode = providers.gradleProperty("versionCode").orNull?.toIntOrNull() ?: 1
    }
}
```

- `sign-build: true` signs the APKs with a release keystore. Requires these repository secrets:
  - `KEYSTORE_BASE64`: base64-encoded keystore file
  - `KEY_PROPERTIES`: contents of `key.properties`
  Writes the keystore to `upload-keystore.jks` in the repository root, writes `KEY_PROPERTIES` to `key.properties` in the repository root, and points its `storeFile` at the absolute keystore path. The app module must load `key.properties` for its release signing config.
- `upload-release-artifacts: true` attaches the built APKs to a release and requires `contents: write`.
- `prerelease: true` marks the release as a prerelease.
- `clobber: true` overwrites artifacts with the same name.
- `java-version` defaults to `21`.

To build separate APKs per architecture, enable ABI splits in your app module's `build.gradle.kts`:

```kotlin
android {
    splits {
        abi {
            isEnable = true
            reset()
            include("armeabi-v7a", "arm64-v8a", "x86_64")
            isUniversalApk = false
        }
    }
}
```

With ABI splits enabled, each build produces separate APKs such as `app-arm64-v8a-release.apk`. The workflow renames each one to `<app-name>-<abi>-<mode>.apk` and uploads all of them.

Creates the tag and release if missing. For a rolling `develop` prerelease on push to `main`, pass `app-name: my-app`, `build-mode: debug`, `upload-release-artifacts: true`, `release-name: develop`, `prerelease: true`, and `clobber: true`.

```yaml
permissions:
  contents: write

jobs:
  build:
    uses: ahobsonsayers/github-workflows/.github/workflows/android-build.yaml@main
    with:
      app-name: my-app
      release-name: v1.2.3
      upload-release-artifacts: true
      sign-build: true
    secrets:
      KEYSTORE_BASE64: ${{ secrets.KEYSTORE_BASE64 }}
      KEY_PROPERTIES: ${{ secrets.KEY_PROPERTIES }}
```

## Flutter Lint

Both Flutter workflows read the exact Flutter version from `pubspec.yaml`, which requires an exact `environment.flutter` version.

```yaml
permissions:
  contents: read

jobs:
  lint:
    uses: ahobsonsayers/github-workflows/.github/workflows/flutter-lint.yaml@main
```

## Flutter Build

Builds split APKs with `flutter build apk --split-per-abi` and uploads them as the `flutter-apk-<build-mode>` workflow artifact.

- `app-name` is required and renames `app-*.apk` to `<app-name>-*.apk`.
- `build-mode` is `debug`, `profile`, or `release` (default).
- `versionName` is `git describe --tags --always` with a leading `v` stripped. If the commit has an exact `X.Y.Z` or `vX.Y.Z` tag it is that tag without `v`, and `versionCode` is the commit count; otherwise `versionCode` is the workflow run number.
- `release-name` is required when uploading and sets both the tag and release name.
- `sign-build: true` signs the APKs with a release keystore. Requires these repository secrets:
  - `KEYSTORE_BASE64`: base64-encoded keystore file
  - `KEY_PROPERTIES`: contents of Android key properties file
  Writes the keystore to `android/upload-keystore.jks`, writes `KEY_PROPERTIES` to `android/key.properties`, and points its `storeFile` at the absolute keystore path.
- `upload-release-artifacts: true` attaches `build/app/outputs/flutter-apk/*.apk` to a release and requires `contents: write`.
- `prerelease: true` marks the release as a prerelease.
- `clobber: true` overwrites artifacts with the same name.

Creates the tag and release if missing. For a rolling `develop` prerelease on push to `main`, pass `app-name: my-app`, `build-mode: debug`, `upload-release-artifacts: true`, `release-name: develop`, `prerelease: true`, and `clobber: true`.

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
      sign-build: true
    secrets:
      KEYSTORE_BASE64: ${{ secrets.KEYSTORE_BASE64 }}
      KEY_PROPERTIES: ${{ secrets.KEY_PROPERTIES }}
```

## Release

Requires:
- `secrets: inherit`
- `contents: write` and `packages: write` permissions
- Registry credentials for registries other than `ghcr.io`:
  - `DOCKER_REGISTRY_USERNAME` variable
  - `DOCKER_REGISTRY_PASSWORD` secret

Uses `commit` (default `main`) and `fallback-bump` (default `patch`). Exposes the created release tag as the `tag` output. Promotes `sha-<commit sha>` to `latest` and the release tag when `image-name` is set. Set `promote-image: false` to disable promotion.

```yaml
permissions:
  contents: write
  packages: write

jobs:
  release:
    uses: ahobsonsayers/github-workflows/.github/workflows/release.yaml@main
    with:
      image-name: ahobsonsayers/my-app
    secrets: inherit
```
