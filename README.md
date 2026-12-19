# RepoPages CI client

[![CI](https://github.com/repopages-app/ci/actions/workflows/ci.yml/badge.svg)](https://github.com/repopages-app/ci/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/repopages-app/ci)](https://github.com/repopages-app/ci/releases)
[![License: MIT](https://img.shields.io/github/license/repopages-app/ci)](LICENSE)
[![GitHub Marketplace](https://img.shields.io/badge/GitHub%20Marketplace-RepoPages%20for%20Confluence-2ea44f?logo=github)](https://github.com/marketplace/actions/repopages-for-confluence)
[![Atlassian Marketplace](https://img.shields.io/badge/Atlassian%20Marketplace-RepoPages%20for%20Confluence-0052CC)](https://marketplace.atlassian.com/apps/3052580529/repopages-real-pages-from-git-markdown?hosting=cloud&tab=overview)

Publish the Markdown in your Git repository as Confluence pages. This is the CI side of
[RepoPages for Confluence](https://marketplace.atlassian.com/apps/3052580529/repopages-real-pages-from-git-markdown?hosting=cloud&tab=overview):
your CI sends the files that changed, and RepoPages writes one Confluence page per file.

- **Private repositories work.** Confluence never connects to your Git host; only your own CI reads the repository.
- **Diagrams.** Mermaid and PlantUML blocks are rendered on your runner.
- **Images.** Local images are sent with the page.

## Before you start

Map the repository on **Confluence settings → RepoPages**. You get a sync URL and, once, a signing
secret. Store them in your CI's secrets as `REPOPAGES_URL` and `REPOPAGES_SECRET`.

The settings page also shows the snippets below, filled in for your mapping.

## Three ways to run it

| | Use when | What you add |
|---|---|---|
| [GitHub Action](#github-actions) `repopages-app/ci@v1` | the docs live on GitHub | one workflow file |
| [Docker image](#gitlab-ci-and-other-runners-docker-image) `ghcr.io/repopages-app/ci` | GitLab CI, Jenkins, Bitbucket Pipelines, any runner without Chrome or Java | one job using the image |
| [`repopages_push.py`](repopages_push.py) | anything with Python 3 and git | one file, no dependencies |

## GitHub Actions

```yaml
# .github/workflows/repopages.yml
name: RepoPages
on:
  push:
    branches: [main]
    paths: ['**/*.md', '**/*.markdown', '**/*.png', '**/*.jpg', '**/*.jpeg', '**/*.gif', '**/*.webp', '**/*.svg']
  workflow_dispatch:
    inputs:
      full_import:
        description: 'Send every Markdown file (unchanged pages are skipped)'
        type: boolean
        default: false
jobs:
  sync:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 2   # push mode diffs HEAD~1..HEAD
      - uses: repopages-app/ci@v1
        with:
          url: ${{ secrets.REPOPAGES_URL }}
          secret: ${{ secrets.REPOPAGES_SECRET }}
          prefix: docs/    # the mapping's folder; leave empty for the whole repository
          mode: ${{ inputs.full_import && 'import' || 'push' }}
```

First run: open the Actions tab, **RepoPages → Run workflow**, and tick `full_import`. After that,
every push to `main` sends only what the commit changed.

## GitLab CI and other runners (Docker image)

The image has the client, Mermaid and PlantUML, so the runner needs neither Chrome nor Java.

```yaml
# .gitlab-ci.yml  (CI/CD variable, masked and protected: REPOPAGES_SECRET)
repopages:
  image: ghcr.io/repopages-app/ci:1
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
      changes: ['**/*.md', '**/*.markdown', '**/*.png', '**/*.jpg', '**/*.jpeg', '**/*.gif', '**/*.webp', '**/*.svg']
    - if: $CI_PIPELINE_SOURCE == "web"   # Run pipeline with FULL_IMPORT=true for a full import
  variables:
    GIT_DEPTH: "2"
    DOCS_PREFIX: "docs/"
    REPOPAGES_URL: "<sync URL>"
  script:
    - export GITHUB_SERVER_URL="$CI_SERVER_URL" GITHUB_REF="refs/heads/$CI_COMMIT_BRANCH"
    - if [ "$FULL_IMPORT" = "true" ]; then MODE=import; else MODE=push; fi
    - repopages "$MODE" --repo "$CI_PROJECT_PATH"
```

## The script

[`repopages_push.py`](repopages_push.py) is one Python 3 file with no dependencies. It needs git.

```sh
export REPOPAGES_URL='<sync URL>' REPOPAGES_SECRET='<secret>'
curl -fsSLO https://raw.githubusercontent.com/repopages-app/ci/v1/repopages_push.py
python3 repopages_push.py import --repo owner/name --prefix docs/   # first load, once
python3 repopages_push.py push   --repo owner/name --prefix docs/   # on every push
```

[`examples/any-ci.sh`](examples/any-ci.sh) is the same with a connection test first.

## push or import?

| | `push` | `import` |
|---|---|---|
| Sends | the files one commit changed | every Markdown file |
| Deleted file | page archived | page archived |
| Renamed file | page moved, history kept | new page, old one archived |
| Use it for | every push | the first load, after a failed run, or to resend everything |

`import` may also run on every push: Confluence then matches the repository after every run.

## More

- [Reference](docs/reference.md): inputs, flags, diagrams, images, limits, exit codes.
- [Changelog](CHANGELOG.md) and [releases](https://github.com/repopages-app/ci/releases).
  `v1` and `ghcr.io/repopages-app/ci:1` follow the newest 1.x release; pin `@v1.2.0` or `:1.2.0` for a fixed version.
- Questions and problems: support@repopages.app, or open an [issue](https://github.com/repopages-app/ci/issues).
- Security problems: security@repopages.app, see [SECURITY.md](SECURITY.md).
- License: MIT, see [LICENSE](LICENSE).
