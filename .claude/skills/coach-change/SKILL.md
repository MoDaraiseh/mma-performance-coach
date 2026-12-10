---
name: coach-change
description: Change mma-performance-coach's coach — the offline rule-based answers, the coaching intents and candidate validation, the optional OpenAI path, its prompts, quotas or budgets — without weakening approval, ownership, safety or spending limits. Use when editing mma_agent.py, coach_*.py, safety.py, AI settings, or the coach evaluation fixture.
---

# Change the coach

The coach explains and proposes; the backend decides. docs/AI_CONFIGURATION.md and
docs/SECURITY.md describe the boundaries; keep every one of them.

## Invariants

- Every saved change goes through an explicit user approval. Structured model output grants no
  permissions: intents, arguments, ownership and source versions are validated in the backend
  (`coach_actions.py`, `coach_security.py`), and stale or unsupported actions fail visibly.
- Numbers (calories, macros, loads, fighter values) come from deterministic services, never from
  model text.
- User notes and imported text are untrusted data, not instructions.
- The offline coach works with no key; with a key, per-account and global quotas, attempt limits,
  the deadline and the request size bound all apply. Keys stay server-side, never in Vite
  variables, screenshots or exports.
- Safety screening (`safety.py`) stays in front of any plan or advice text.

## Steps

1. Change the code; add or extend tests with the mocked transport: valid output, invalid output,
   injected tool attempts, rejected claims, retry/timeout fallback, quota and budget exhaustion.
2. Offline smoke run, free: `cd backend && python tools/evaluate_coach.py --limit 18`. Add a case
   to `tests/fixtures/coach_evaluations.json` for new behaviour; `--limit` accepts 1 to the
   number of cases, so raise its `choices` in `tools/evaluate_coach.py` when you add one.
3. A live evaluation spends money. Only with the user's explicit go-ahead, an explicit model and
   their key: `MMA_LIVE_COACH_EVAL=1 python tools/evaluate_coach.py --live --limit N`. Report
   what it returned; do not summarise live quality beyond the cases run.
4. Docs: docs/AI_CONFIGURATION.md (settings, limits), docs/METHODOLOGY.md "Progress and AI",
   CHANGELOG.md. Then run the `verify` skill, and the `browser-qa` skill if the coach UI changed.
