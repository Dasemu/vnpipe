# CLAUDE.md

`vnpipe`: work-agnostic pipeline that turns a public-domain text into a Ren'Py visual novel.
Works (texts) live in their own repos, e.g. `../Faust-VN`.

## Rules
- Repo content in English; game text comes from the source and is never rewritten.
- Nothing work-specific in `src/vnpipe`: no hard-coded work ids, paths, characters or text.
  Work details go in the work's `work.toml`.
- Every stage must be deterministic and idempotent; LLM/image outputs are cached by input hash.
- Data contracts live in `src/vnpipe/schemas/*.schema.json`; change schema + tests together.
- Tests use only `tests/fixtures/`; never depend on a real work's data.

## Commands
- `uv sync` — install. `uv run pytest` — tests. `uv run ruff check . && uv run ruff format --check .` — lint.
- `uv run vnpipe --help` — CLI (`--work` defaults to the current directory). Stages: `fetch`,
  `parse`, `annotate {run,status,prompt,merge}`, `assets {...}`, `voice {fetch,asr,build,cut}`
  (`docs/voice.md`), `translate {fetch,build,status}` (`docs/translations.md`),
  `renpy [--with-test]` (default output `<work>/vn`).
- `scripts/asr.py` runs on a GPU host (faster-whisper), never as a vnpipe dependency.
- Ren'Py SDK: set `RENPY_SDK` to the unpacked SDK directory (tests that need it are skipped
  otherwise; fallback `tools/renpy-sdk`). See `docs/running.md`.
- In the sandbox: `export UV_CACHE_DIR=$TMPDIR/uv-cache`.

## Git workflow

```
feat/* ─┐
fix/*  ─┴─► development ──(release PR)──► main
                            hotfix/* ───► main
```

- `main` holds released code; `development` is the integration branch and the default branch.
  Both are protected: no deletion, no force push, no direct commits. Changes land only through
  PRs with green CI.
- New work: branch from `development` as `feat/<topic>` or `fix/<topic>` and open the PR against
  `development`. This also applies to Claude Code worktrees and cloud sessions: never use
  `claude/*` or other prefixes, and never target `main` from a feature branch.
- Urgent production fix: branch from `main` as `hotfix/<topic>` and open the PR against `main`.
  CI merges `main` back into `development` afterwards.
- Release: PR from `development` to `main`, merged with a merge commit (no squash or rebase).
- Head branches are deleted automatically after the merge.
- CI (`.github/workflows/ci.yml`, job `ci`) runs lint, tests and build on every push to every
  branch and on every PR. It must pass before merging.
- Versioning is automatic (`.github/workflows/version.yml`), `X.Y.Z` starting at `1.0.0`:
  a merge into `development` bumps Z; `development` → `main` bumps Y and resets Z; `hotfix/*` →
  `main` bumps Z. Every bump on `main` is tagged `vX.Y.Z`. X is only bumped by hand, in a PR that
  edits the files listed in `.github/version-files`. Never change the version otherwise, and leave
  `version-bot` commits alone.

## Layout
`src/vnpipe/` code, `schemas/`, `prompts/`, `renpy_templates/`; `tests/`; `docs/`
(see `docs/pipeline.md`).
