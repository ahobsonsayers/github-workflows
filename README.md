# GitHub Workflows

Generic reusable GitHub workflows for my projects.

## Usage

```yaml
jobs:
  build:
    uses: ahobsonsayers/github-workflows/.github/workflows/docker-build-push.yaml@main
    secrets: inherit
    with:
      image-name: my-app
      image-tags: |
        latest
```
