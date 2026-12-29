# development-tool-templates

Shared GitHub Actions workflows. Repos don't copy these files; they keep a
short caller in `.github/workflows/` that points here, so a fix made once
reaches every repo on its next run.

| Shared workflow | What it does |
|---|---|
| [`foundry-ci.yml`](.github/workflows/foundry-ci.yml) | Unit tests, ESLint and an optional extra npm script for a Foundry module |
| [`foundry-release.yml`](.github/workflows/foundry-release.yml) | Beta pre-release (`vX.Y.ZvW-beta`) or stable release (`vX.Y.Z`) from `module.json`, with a stamped `module.json` and `module.zip` attached |
| [`guard-main-pr.yml`](.github/workflows/guard-main-pr.yml) | PRs into `main` only from `beta`, and only with a full version (`X.Y.Z`) that hasn't shipped |

## Version format

| Branch | Format | Release |
|---|---|---|
| `beta` | `X.Y.ZvW` (W = beta build) | pre-release `vX.Y.ZvW-beta` |
| `main` | `X.Y.Z` only | release `vX.Y.Z` |

Set the version on `beta` only. When a beta is ready, change `X.Y.ZvW` to
`X.Y.Z` there, which releases nothing, then merge `beta` into `main`. A beta
version fails the pull request check and is never released from `main`. Releases never commit back to the repo;
the `module.json` attached to each release carries its version and links,
and its manifest link is `releases/latest/download/module.json`.

Ready-to-copy callers are in [`callers/`](callers/).

## Versions

Callers use a tag (`@v2`), not a branch. Changes that keep every input
working move the newest tag forward; a change that would break a caller goes
out under the next number, and each repo moves when it's ready.

- `v2`: `main` refuses beta versions (`X.Y.ZvW`).
- `v1`: `main` took `X.Y.ZvW` and dropped the `vW`.

## Access

This repo is public so public repos can call it; GitHub won't let a public
repo use workflows stored in a private one. Nothing here is secret: a
workflow that needs a token gets it from the calling repo's own settings.
