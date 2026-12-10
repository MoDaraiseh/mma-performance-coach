# CLAUDE.md — mma-performance-coach

Never add Co-Authored-By trailers, 'Generated with Claude Code' lines, or session links to commits, PR descriptions or tags.

A local training app for amateur MMA fighters: a guided assessment builds a 12-week training plan
and a seven-day meal plan, tracks workouts and check-ins, compares measurements with 19
source-referenced fighter snapshots, and offers a coach (offline rules by default, OpenAI
optional) that only proposes changes the user must approve. Release candidate for local use;
not publicly deployed.

## Rules that always apply

- Not medical, nutritional or coaching advice, and not reviewed by qualified professionals: keep
  that wording, and never present a heuristic as established science.
- Data rights: fighter records are adapted from Wikipedia (CC BY-SA 4.0) with the exact revision
  cited; foods come from the USDA SR Legacy export. No scraping, no ufc.com data, no images or
  copied biographies. See docs/SOURCES.md.
- Every saved plan change needs explicit user approval; the coach only proposes. Numbers come
  from deterministic, source-backed services, never from the model.
- No paid AI call without the user's explicit go-ahead. Tests use mocked transports.
- Tests and QA never touch a real athlete database (`backend/mma.db`) or production data.
- Report test totals and results only from real runs, with the date; no invented figures.
- Commit in small, focused steps, authored as the repository owner. Push only when asked.

## Commands

From the repository root, once:

```bash
python3 -m venv .venv && .venv/bin/python -m pip install -r backend/requirements.lock.txt "ruff>=0.17,<0.18"
(cd frontend && npm ci)          # also needed by one backend test (font licence notices)
./run-local.sh                   # build frontend, migrate, serve on http://127.0.0.1:8000
```

Checks (as CI runs them; Windows: `.venv\Scripts\...`, `npm.cmd`):

```bash
cd backend && ruff check . && ruff format --check . && python -m pytest -q
cd frontend && npm run test && npm run typecheck && npm run build && npm audit --omit=dev
cd frontend && npx prettier --check src tools vite.config.ts
cd frontend && npm run test:browser      # Playwright, isolated API on :8123 (Edge; PW_CHANNEL=chromium)
```

## Skills (`.claude/skills/`)

- `verify`: backend and frontend checks as CI runs them; before every commit.
- `schema-migration`: add an Alembic migration that works on SQLite and PostgreSQL.
- `fighter-data`: add or update a fighter record with its source revision and licence.
- `food-catalog`: change the USDA-backed ingredient catalog and dietary exclusions.
- `coach-change`: change the coach (offline rules or AI path) without loosening approvals or
  limits.
- `browser-qa`: run the Playwright suite and regenerate the README screenshots.

## Layout

- `backend/app/`: FastAPI (`main.py`), strict input contracts (`schemas.py`), persistence
  (`db.py`, `repository.py`), physical analysis and matching (`analysis.py`, `matching.py`,
  `divisions.py`), training (`training.py`, `programs.py`, `progression.py`, `exercises.py`),
  nutrition (`nutrition*.py`, `ingredients.py`, `dietary.py`, `meal_composition.py`), coach
  (`mma_agent.py`, `coach_*.py`), fighters (`fighters.py` providers, `fighter_*`), identity and
  operations (`identity.py`, `access.py`, `operations.py`, `monitoring.py`), `settings.py`.
- `backend/app/data/`: `fighters_wikimedia.json` (19 reviewed records), `ingredients.json`
  (curated USDA subset).
- `backend/migrations/versions/`: Alembic `0001`–`0008`; migrations are explicit, startup fails
  on an uninitialised database.
- `backend/tests/`: pytest (disposable SQLite), `fixtures/coach_evaluations.json`.
- `backend/tools/`: USDA import, coach evaluation, benchmarks, PostgreSQL and restore checks,
  release tooling.
- `frontend/src/`: React + TypeScript (`App.tsx`, `api.ts`, `types.ts`, `components/`), Vitest
  tests; `frontend/e2e/` Playwright specs; `frontend/screenshots/` README screenshot run.
- `docs/`: user guide, methodology, sources, API, architecture, deployment, security, testing,
  known limitations; `docs/history/` dated phase reports (historical, do not rewrite).
- `deploy/`: Dockerfiles, compose files, nginx and systemd examples.

## Conventions

- Backend Python ≥ 3.12 (CI on 3.12 and 3.14), ruff line length 100. Frontend Node 24 in CI
  (22.12+ locally), TypeScript strict, Prettier.
- CHANGELOG.md: "Unreleased" section, newest first, plain language (no internal phase numbers in
  reader-facing docs).
- `requirements.lock.txt` and `package-lock.json` pin the verified set; Dependabot proposes bumps.
