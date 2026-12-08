# Changelog

Releases of the RepoPages CI client. `v1` and `ghcr.io/repopages-app/ci:1` always point at the
newest 1.x release.

## 1.2.0 (2026-12-07)

- `import` now removes what was deleted. After sending the files, it sends the list of every
  Markdown file in the repository, and RepoPages archives the pages of files that are gone.
  Before, only `push` archived pages.
- Safety: when an import would archive every page of a mapping, or more than half of them,
  RepoPages archives nothing and the job fails with an explanation. Run it again with
  `--allow-mass-archive` if that is intended.
- New flags for `import`: `--no-prune` (do not archive anything) and `--allow-mass-archive`.
- Fix: `--repo-dir` pointing at a subdirectory of the repository no longer sends a cut-off file list.

## 1.1.0 (2026-11-10)

- Local images are sent with each page and shown in Confluence. A page that references a
  changed image is sent again.
- SVG images with active content are skipped; at most 500 images per file. The app is told which
  images were left out, and why.
- New command `pull-edits`: turns edits made in Confluence into merge requests.
- Pre-release tags (such as `v2-beta`) publish no image and do not move `v1`.
- README: private and self-hosted repositories.

## 1.0.4 (2026-10-07)

- Warns when `REPOPAGES_SECRET` is not the 64 hex characters RepoPages generates.

## 1.0.3 (2026-10-07)

- Trims whitespace around `REPOPAGES_SECRET` and `REPOPAGES_URL` (pasted values carry newlines).

## 1.0.2 (2026-10-07)

- A `REPOPAGES_URL` without `https://` is reported as a configuration error (exit 2).

## 1.0.1 (2026-10-07)

- `selftest` finds the diagram test vector next to the script too.

## 1.0.0 (2026-10-07)

- First release: the GitHub Action, the Docker image and `repopages_push.py` (`push`, `import`, `selftest`).
