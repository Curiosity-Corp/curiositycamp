# Curiosity Camp (curiositycamp)

_Last verified: 2026-12-06._

Repo `Curiosity-Corp/curiositycamp`: a placeholder for Curiosity Camp. It holds only `README.md` (one title line) and `LICENSE` (MIT, 2023). Owner: Curiosity Corp (cmd-curiosity). Default branch: `main`.

## Build, test, run, ship
- Nothing to build, test or run. There is no `.gitlab-ci.yml`, Makefile, package file, Dockerfile or deploy manifest on `main` or `gh-pages`. No pipeline runs.
- Ship by Draft MR, then `hyperharness ship --no-wait` on your own MR. There is no CI gate; see the ship note on your issue for the result.
- GitLab Pages is enabled for the project (`curiositycamp-a66e7c.pages.developerdojo.org`), but no Pages deployment is recorded and no job defines one. Do not assume the site serves anything from this repo.
- Branch `gh-pages` points at the same commit as `main` (same two files). Nothing in this repo publishes from it.

## Layout
- `README.md`: the public title. Edit it as plain Markdown.
- `LICENSE`: MIT, Tao Learning Institute, 2023. Do not change the copyright holder without the owner's instruction.
- No `docs/`, no ADRs. Binding ADRs: none.

## Rules
- Repo-specific policy: none in the repo. The only work item is the CLAUDE.md issue (#1).
- Edits land by MR, never by hand on the host.
- No secrets, no client or employer material.

## Fleet standards
Fleet standards: `~/.claude/CLAUDE.md`. Ownership: hypervoid/hyperharness `src/hyperharness/prompts/ownership.md`. Not copied here.
