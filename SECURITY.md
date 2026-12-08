# Security

## Reporting a vulnerability

Please report security problems by email to **security@repopages.app**. Do not open a public
issue for them.

This covers the CI client in this repository (the GitHub Action, the Docker image and
`repopages_push.py`) and the RepoPages app for Confluence.

A useful report says:

- what you found and where (file, command or request),
- how to reproduce it,
- what an attacker could do with it.

You will get a reply as soon as possible, normally within a few working days. Please give us
time to release a fix before you publish details.

## Supported versions

Fixes go into the latest 1.x release. The `v1` tag and the `ghcr.io/repopages-app/ci:1` image
follow it, so setups that use them get fixes on their next run. A pinned version (`@v1.0.0`,
`:1.0.0`) stays as it is until you change it.

## How the client handles the secret

- `REPOPAGES_SECRET` signs each request (HMAC-SHA256 over the request body). It is never sent.
- The client reads it from the environment or from `--secret-file`, and never prints it.
- Keep it in your CI's secret store. If it leaks, rotate it on the RepoPages settings page
  (Manage → Rotate secret); the old one stops working at once.
