# development-tool-templates

Shared GitHub Actions workflows. Repos don't copy these files; they keep a
short caller in `.github/workflows/` that points here, so a fix made once
reaches every repo on its next run.

| Shared workflow | What it does |
|---|---|
| [`foundry-ci.yml`](.github/workflows/foundry-ci.yml) | Unit tests, ESLint and an optional extra npm script for a Foundry module |
| [`foundry-release.yml`](.github/workflows/foundry-release.yml) | Beta pre-release (`vX.Y.ZvW-beta`) or stable release (`vX.Y.Z`) from `module.json`, with a stamped `module.json` and `module.zip` attached |
| [`guard-main-pr.yml`](.github/workflows/guard-main-pr.yml) | PRs into `main` only from `beta`, and only with a version that hasn't shipped |

## Version format

| Branch | Format | Release |
|---|---|---|
| `beta` | `X.Y.ZvW` (W = beta build) | pre-release `vX.Y.ZvW-beta` |
| `main` | `X.Y.Z` only | release `vX.Y.Z`, the `vW` dropped |

Set the version on `beta` only. Releases never commit back to the repo;
the `module.json` attached to each release carries its version and links,
and its manifest link is `releases/latest/download/module.json`.

Ready-to-copy callers are in [`callers/`](callers/).

## Versions

Callers use a tag (`@v1`), not a branch. Changes that keep every input
working move the `v1` tag forward; a change that would break a caller goes
out as `v2`, and each repo moves when it's ready.

## Access

This repo is public so public repos can call it; GitHub won't let a public
repo use workflows stored in a private one. Nothing here is secret: a
workflow that needs a token gets it from the calling repo's own settings.
