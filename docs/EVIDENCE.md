# Evidence — QuanLyKho (MilkTea Ops)

| Field | Content |
|-------|---------|
| Project | QuanLyKho — Kho Quản Lý & Ngân Hàng AI (MilkTea Ops core banking / inventory operations) |
| Version | Commit `9c3468e` (`9c3468e334bd2afdfd675c2db3b156d7d9ccc009`, `feat(obs): support LANGFUSE_BASE_URL alias and auto-load .env in e2e smoke test`); tag `prod-20261019` |
| Real vs Simulated | Backend (FastAPI + SQLAlchemy 2.x + Alembic, Python 3.11) runs on real PostgreSQL 16 for tests and validation (isolated local container `postgres:16`; Neon Postgres for cloud validation on Modal). Flutter frontend. AI assessment and background worker paths are partly simulated/stubbed (worker historically a sleep-loop; outbox claim/dispatch verified as a gap and fixed). |
| Environment Tested | Isolated PostgreSQL 16 (`docker run postgres:16-alpine`, local `:5432` and QA `:5433`); FastAPI 0.143 on Python 3.11; Flutter frontend; cloud chain FastAPI on Modal → Neon Postgres verified end-to-end (14/10 and 15/10). |
| Results | 677 passed / 7 skipped / 1 xfailed on isolated PostgreSQL (backend `pytest`). Flutter tests pass; `flutter analyze` clean; `ruff` lint clean; `alembic upgrade head` runs clean from empty DB (revision `014`, 39 tables). |
| Limits / Not Proven | No production deployment yet. Historically open gaps: bcrypt/passlib version pin, Alembic migration syntax, Dockerfile build context, RBAC enforcement (`require_capability` not called on protected routes), missing write endpoints, CSV formula injection (fixed since). `mypy` strict is intentionally xfailed (tech debt, ~481 annotations). Legacy Worker left on `workers.dev` as fallback (not re-deployed). |

## Ledger replay payload fencing — 2027-01-01

- Base: `363dcfdeba837d25d44058ac78e63016059a2e28`
- Branch: `feat/gl-replay-payload-fencing`
- Review: [PR #32](https://github.com/imtarget05/QuanLyKho/pull/32) (open; not merged)
- RED test checkpoint: `a37c7510224c0e6e4c013f1f0b20b533d29bea7a`
- GREEN implementation checkpoint: `19cd62859bc66f8bcc332418e0e7ccb55103c549`
- Source: `backend/app/services/general_ledger.py`, `post_subledger_journal`; regression: `backend/tests/test_banking_double_entry.py`, `test_replayed_subledger_posting_rejects_conflicting_payload`
- Database: local PostgreSQL database `bankops_test` (verified by a read-only `SELECT current_database()`); synthetic UUID journals only. No live customer data or service writes.
- Result: **3 passed** for `poetry run pytest -q tests/test_banking_double_entry.py`; **100** concurrent exact replays, bounded to 16 active sessions, retained one two-entry balanced GL journal. Reusing that source ID with a different but balanced posting raises `ValueError`.
- Lint: `poetry run ruff check app/services/general_ledger.py tests/test_banking_double_entry.py` — all checks passed.
- Not verified by this slice: full backend suite, HTTP status mapping for the internal invariant error, inventory non-negativity under concurrent stock operations, branch authorization, maker-checker, Odoo reconciliation, production behavior.
- Raw command excerpts: `docs/evidence/qlk-gl-replay-payload-fencing.txt`.
