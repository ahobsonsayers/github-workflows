# AGENTS.md

Reusable GitHub Actions workflows consumed by projects as `ahobsonsayers/github-workflows/.github/workflows/<name>.yaml@main`.

## Rules

- Look for and follow any code style skill available, including its GitHub Actions reference. The skill name may vary.
- Every reusable workflow has `workflow_call`. Keep inputs explicit and hyphenated. `.github/workflows/github-actions-lint.yaml` also runs on push and pull requests to `main` for this repo's CI.
- No header comments in workflow files. Caller requirements, permissions, and usage live in `README.md`.
- Add or update a workflow section and the Contents list in `README.md` when changing inputs or behavior. Keep caller `permissions:` above `jobs:` in examples.
- Put permissions at top level with least scope. Use job-level permissions only when a job needs a different scope.
- No context expressions (`${{ }}`) inside `run:`. Bind values through `env:`. Assign before export. Exit early instead of nesting guards.
- Use "artifact" consistently, not "asset", in the Flutter build workflow and docs.

## Workflow behavior

- Docker images default to `ghcr.io`. Registry credentials are only needed for other registries. `docker-build-push.yaml` always adds a `sha-<github.sha>` tag alongside caller tags.
- `release.yaml` creates a tag and GitHub release from `commit`, maps `fallback-bump` to `default_bump`, skips PR events, and optionally promotes `sha-<commit>` to `latest` and the release tag.
- `flutter-build.yaml` requires `app-name` and renames `app-*.apk` to `<app-name>-*.apk`. Always uploads the `flutter-apk-<build-mode>` workflow artifact. `release-name` is the release name and tag and is required when uploading artifacts. When the checked-out commit has an exact `X.Y.Z` or `vX.Y.Z` tag, `versionName` is that tag without `v` and `versionCode` is the commit count. Otherwise `versionName` is `git describe --tags --always` with `v` stripped and `versionCode` is the workflow run number. `flutter-build.yaml` and `android-build.yaml` share the same version rules. `android-build.yaml` passes `-PversionName` and `-PversionCode` to Gradle. Release upload uses `softprops/action-gh-release` and can create the tag and release if missing. When `sign-build` is true, it checks the `KEYSTORE_BASE64` and `KEY_PROPERTIES` secrets, decodes the keystore to `android/upload-keystore.jks`, writes `android/key.properties`, and points its `storeFile` at the absolute keystore path before building.
- Python lint reads the Python version from `pyproject.toml` and runs `uv sync --locked`, `uv run ruff check .`, `uv run ruff format --check .`, and `uv run ty check .`. Python test runs `uv sync --locked` and `uv run pytest .`.
- Go lint reads the Go version from `go.mod` and runs `golangci-lint`. Flutter lint and build read the exact Flutter version from `pubspec.yaml`, which needs an exact `environment.flutter` version. Flutter lint runs `flutter analyze` and `dart format --output=none --set-exit-if-changed .`.

## Verification

No test suite. CI runs actionlint and yamllint on workflow changes. Run them locally with:

```bash
docker run --rm -v "$PWD:/repo" -w /repo rhysd/actionlint:latest
uvx yamllint .github
```

Run `bash -n` on changed shell blocks when editing validation or upload logic.
