# Agent rules

This repository is `popovfreewind/brs-engine`.

<!-- freewind-agents-template:begin v1 -->

# Agent rules (FreeWind common)

Mandatory reading for every Cursor cloud agent and bot that changes FreeWind code or docs:

- [facts/apps-platforms.md](https://github.com/popovfreewind/freewind_docs/blob/main/facts/apps-platforms.md) — verified app × platform facts (store ids, free/paid, analytics, ads, kids, config paths, art, versions, framework pins). Prefer this over guessing. Write `unknown` only when updating that page with a missing verified value.
- [frameworks/contract.md](https://github.com/popovfreewind/freewind_docs/blob/main/frameworks/contract.md) — FreeWind frameworks contract.

## Commits and CI

- Every commit message must contain `[skip ci]`, except in `popovfreewind/html5_freewindsoftware` and `popovfreewind/app-configs`, where deploy runs on push to `main`. Merges (and commit messages that land on `main`) in those two repositories must **not** carry `[skip ci]`.
- Before every push, run `freewind_docs/scripts/ci-local.sh` from the repository root (or pass the repo path). Push only when the result is green (`RESULT: PASS`).
- Never change existing tests without Dmytro's explicit approval. New tests are fine.

## Languages

- The 11 FreeWind catalog languages are: `de`, `en`, `es`, `fr`, `it`, `ja`, `nl`, `pl`, `pt`, `sv`, `zh` (see `frameworks/webos.md` in freewind_docs). An app may ship a subset; do not invent languages beyond this list.

## Art and QR codes

- No AI-generated art. Draw text in code over designer backgrounds. Always use this app's own art; never another app's art.
- No promotional QR codes. Support QR codes (for example `mailto:` to support) are allowed. A rate-screen review QR that links to the store review page for this app is allowed where the platform guide says so.

## Purchases and remote config

- Agents must not make purchases of any kind, including test purchases on Roku (or any other platform).
- Remote app configs are edited only in `popovfreewind/app-configs`. That repository's `.github/workflows/deploy.yml` publishes `configs/` to S3 and CloudFront on push to `main`. Do not invent another config host or path.

## Frameworks, PRs, and who may change code

- Pin frameworks to a git tag (not a floating branch tip).
- Never merge pull requests. Open PRs for Dmytro's review.
- All code changes are made only by Cursor cloud agents (not by hand-editing around the agent workflow).

<!-- freewind-agents-template:end v1 -->

## Repo specifics

- **Platform:** Roku framework / engine.
- **Framework submodule:** `external/dev-doc` → `dev-doc` pinned at commit `810bfafbd1c20c24d3d4be92de21251ac7ab2bb9`.
- This repository **is** a FreeWind framework/engine; apps pin a tag or commit of this repo.
- **Build / test:**
  - `npm run test`
  - `npm run build`
  - `npm run lint`
  - CI workflows: `build.yml`
  - `npm run build:api`
  - `npm run build:cli`
- **Store / listing paths:** none found at `store/`.
- **Remote config:** N/A or not an app config consumer; app configs live only in `popovfreewind/app-configs`.
- **Tests:** never change existing tests without Dmytro's explicit approval; new tests are fine.
- Never copy signing passwords, DevIDs, or apiSecrets from READMEs into docs, PRs, or chat.
