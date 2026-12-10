---
name: verify
description: Run the full local validation for mma-performance-coach as CI does (backend ruff lint and format, backend pytest, frontend Vitest, TypeScript, production build, npm audit, Prettier) and report the results. Use after any backend, frontend, migration, data or docs change in this repo, before committing, or when asked to check, validate or test the project.
---

# Verify a change

Run from the repository root with the virtual environment set up, in this order, and stop to fix
the first failure. On Windows use `.venv\Scripts\python.exe` and `npm.cmd`.

1. `cd frontend && npm ci` if `node_modules` is missing: one backend test copies font licence
   notices from the installed frontend packages.
2. Backend lint and format: `cd backend && ruff check . && ruff format --check .`
   (`ruff format .` to apply; ruff is pinned to 0.17.x in CI, outside the lock file).
3. Backend tests: `cd backend && python -m pytest -q`. They create disposable SQLite databases,
   use mocked AI transports and never touch `backend/mma.db`.
4. Frontend: `cd frontend && npm run test && npm run typecheck && npm run build`.
5. Frontend format: `npx prettier --check src tools vite.config.ts` (add `e2e` and
   `playwright.config.ts` if you changed browser tests).
6. `npm audit --omit=dev` (CI runs this; a new advisory is a finding to report, not to silence).

For UI changes also run the `browser-qa` skill: unit tests do not cover real-browser layout.

Report: each command, pass/fail, the test counts, and for failures the first error with its file
and line. Say plainly when everything passed.

## What this does not check

PostgreSQL at runtime (only offline SQL compilation is tested; a real check needs
`MMA_TEST_DATABASE_URL` pointing at a disposable `mma_test*` database and
`python tools/verify_postgres.py`), live AI quality, and the Docker build (CI builds
`deploy/Dockerfile`).

## After pushing

```bash
id=$(gh run list --workflow ci.yml --limit 1 --json databaseId -q '.[0].databaseId')
gh run watch "$id" --exit-status
```
