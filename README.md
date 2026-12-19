# development-tool-templates

Shared GitHub Actions workflows. Repos don't copy these files; they keep a
short caller in `.github/workflows/` that points here, so a fix made once
reaches every repo on its next run.

| Shared workflow | What it does |
|---|---|
| [`foundry-ci.yml`](.github/workflows/foundry-ci.yml) | Unit tests, ESLint and an optional extra npm script for a Foundry module |

Ready-to-copy callers are in [`callers/`](callers/).

## Versions

Callers use a tag (`@v1`), not a branch. Changes that keep every input
working move the `v1` tag forward; a change that would break a caller goes
out as `v2`, and each repo moves when it's ready.

## Access

This repo is private. Settings → Actions → General → Access is set to
"Accessible from repositories owned by the JahsonGA user", which is what
lets other repos call these workflows.
