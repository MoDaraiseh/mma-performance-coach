---
name: schema-migration
description: Add or change the mma-performance-coach database schema through a new Alembic migration that upgrades and downgrades cleanly on SQLite and compiles for PostgreSQL, without losing athlete data. Use when changing tables or columns in backend/app/db.py, adding an index or constraint, or editing backend/migrations/.
---

# Add a schema migration

Athletes keep their own local databases, and startup refuses an uninitialised one, so every schema
change ships as an explicit, reversible migration. Never edit an existing revision.

1. Change the SQLAlchemy models in `backend/app/db.py`.
2. Add `backend/migrations/versions/00NN_<what>.py` with `revision = "00NN"` and
   `down_revision` = the current head (see the highest file). Write `upgrade()` and
   `downgrade()` by hand, following `0008_identity_operations.py`:
   - add columns nullable, backfill, then constrain;
   - use `op.batch_alter_table(...)` for changes SQLite cannot do in place;
   - no data loss on downgrade where it can be avoided; say so in the docstring where it cannot.
3. Check it from `backend/` against a throwaway database, never `mma.db`:
   ```bash
   DATABASE_URL=sqlite:////tmp/mig.db python -m alembic upgrade head
   DATABASE_URL=sqlite:////tmp/mig.db python -m alembic check      # models and migrations agree
   DATABASE_URL=sqlite:////tmp/mig.db python -m alembic downgrade -1 && \
   DATABASE_URL=sqlite:////tmp/mig.db python -m alembic upgrade head
   ```
4. Tests: extend `tests/test_migrations.py` with a round trip that inserts data at the previous
   revision and checks it survives `upgrade head` (see the serialized-writes test). The PostgreSQL
   offline SQL compilation test must still pass.
5. Real PostgreSQL is opt-in: only with a disposable database named `mma_test*` in
   `MMA_TEST_DATABASE_URL`, run `python tools/verify_postgres.py`. Never point it at a normal
   `DATABASE_URL`.
6. Docs: docs/ARCHITECTURE.md or DEPLOYMENT.md if the storage model or upgrade steps change,
   and a CHANGELOG.md line telling users to run the migration (`run-local.sh` applies it).
7. Run the `verify` skill.
