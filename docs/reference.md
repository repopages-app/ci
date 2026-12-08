# Reference

Everything the [README](../README.md) leaves out: the action's inputs, the Docker image, the
script's flags, how diagrams and images are handled, limits and exit codes.

## GitHub Action inputs

| Input | Default | Meaning |
|---|---|---|
| `url`, `secret` | required | sync URL and signing secret from the settings page, as repository secrets |
| `mode` | `push` | `push` sends the files changed by the commit; `import` sends the whole tree in two passes, so links between pages resolve, then archives the pages whose files are no longer in the repository |
| `prefix` | `''` | the folder the mapping covers, with a trailing slash |
| `force` | `false` | rewrite pages even when the file is unchanged |
| `exclude` | `''` | comma-separated globs to leave out, e.g. `CLAUDE.md,drafts/**` |
| `render` | `auto` | `off` sends diagram blocks as code and needs no renderer |
| `args` | `''` | extra client flags, e.g. `--allow-partial` or `--allow-missing-renderer` |
| `mermaid-cli`, `plantuml-version`, `plantuml-sha256` | pinned | the renderers; the runner's Chrome and Java are used, the PlantUML jar is cached |

[`examples/github-actions.yml`](../examples/github-actions.yml) adds a `force` input that rewrites every page.

Diagrams render on `ubuntu-latest` without any setup. On another runner, a missing renderer fails
the job with exit 2 and nothing is sent, so a broken runner can never strip the images from
pages. Set `render: off` or `args: --allow-missing-renderer` to send such blocks as code instead.

## Docker image

`ghcr.io/repopages-app/ci` has the client, the Mermaid CLI with Chromium and PlantUML with a
headless JRE. Tags: `1` (latest 1.x), a full version such as `1.2.0`, and `latest`.

`--repo` must be the repository exactly as mapped (`owner/name`, GitLab `group/project`). The
image works anywhere Docker runs:

```sh
docker run --rm -v "$PWD:/repo" -w /repo -e REPOPAGES_URL -e REPOPAGES_SECRET \
  ghcr.io/repopages-app/ci:1 repopages push --repo owner/name --prefix docs/
```

## Script commands

```sh
export REPOPAGES_URL='<sync URL>' REPOPAGES_SECRET='<secret>'
python3 repopages_push.py push   --repo owner/name --prefix docs/      # the files changed by HEAD
python3 repopages_push.py import --repo owner/name --prefix docs/      # the whole tree; archives pages of deleted files
python3 repopages_push.py import --no-prune --repo owner/name --prefix docs/  # the whole tree, archive nothing
python3 repopages_push.py push   --dry-run --repo owner/name docs/a.md  # show the payload, send nothing
python3 repopages_push.py selftest                                      # offline checks, no network
```

`python3 repopages_push.py --help` lists every flag.

## push and import

- `push` sends the files changed by the commit (`HEAD~1..HEAD`), each marked as added, modified,
  removed or renamed. The checkout needs the previous commit (fetch depth 2 or more).
- `import` sends the whole tree in two passes, so links between pages resolve. It ends with one
  call that lists every Markdown path in the repository, and the app archives the pages whose
  files are gone.
- That list ignores `--prefix` and `--exclude`, so a narrower prefix or an exclude never makes an
  existing file look deleted.
- `--no-prune` skips that call.
- The app refuses to archive every page of a mapping, or more than half of them, in one import.
  `--allow-mass-archive` allows it.
- If the list does not fit one call, the client prints a `WARN` and archives nothing.

## What is sent

- Content is read from git at `--rev` (default `HEAD`), not from the working tree, so what is
  sent is what was committed.
- `--exclude GLOB` (repeatable, or comma-separated): a pattern without `/` matches a file name at
  any depth (`CLAUDE.md`), one with `/` matches the repository path (`drafts/**`). The mapping's
  own include and exclude patterns in Confluence always apply on top.
- Code includes in the FastAPI style, `{* ../../docs_src/app.py ln[1:9] *}`, are expanded from
  the repository before sending.

## Diagrams

- `--render auto|off`, `--diagram-format svg|png|both`, `--diagram-theme neutral|light|dark`,
  `--diagram-background COLOR`.
- Mermaid needs `mmdc` on `PATH`, or `MERMAID_CLI` set to a command.
- PlantUML needs `PLANTUML_JAR` with `java`, or `plantuml` on `PATH`.

## Images

`--images on|off` (default `on`).

- Local images the Markdown uses (`![alt](img/a.png)`, reference images, `<img src>`) are read
  from the repository and sent with the page, which shows them as attachments.
- Formats: PNG, JPEG, GIF, WebP and SVG, up to 2 MiB each.
- A missing or unsupported image is logged and the page shows a note. Images left out are also
  listed in the payload (`imagesSkipped`, with the reason), so the app can report them.
- `push` also re-sends the pages that use an image the commit added, changed, renamed or deleted
  (not with explicit `push PATH...`).
- Images in Git LFS need `lfs: true` on `actions/checkout` (or `git lfs pull`); otherwise the
  client reports them as LFS pointers.
- If a page does not fit one call with all its images, only the largest ones are left out.
- Images on `https://` URLs are embedded by URL and not sent.

## Limits

Calls carry at most 15 files and 4 MB. A run sends them one after another and retries once on
429 or 5xx.

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Everything accepted, or nothing to send |
| `1` | A call failed after the retry |
| `2` | Configuration or renderer error; nothing sent |
| `3` | Every chunk was sent, but some files failed on the Confluence side (HTTP 207). The settings page lists them under Manage → Last run. `--allow-partial` turns this into a warning |

`pull-edits` has its own exit codes: see [Edits made in Confluence](pull-edits.md).
