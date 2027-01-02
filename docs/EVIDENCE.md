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

## 2027-01-02 local verification and PR gate

- Current branch and PR head: `feat/gl-replay-payload-fencing`,
  `cfda9655c40c1c8676df8cb5b7ea86dc854e118b`. Before this addendum the
  worktree was clean; this checkpoint adds documentation and raw test evidence
  only, with no source changes.
- `git diff --stat 363dcfdeba837d25d44058ac78e63016059a2e28...HEAD`:
  8 files changed, 371 insertions, 1 deletion. The slice covers the GL
  source-replay integrity problem; implementation is in
  `backend/app/services/general_ledger.py`, with the regression in
  `backend/tests/test_banking_double_entry.py`.
- Local case: a loopback-only, password-free PostgreSQL connection was
  explicitly pointed at `bankops_test`; `SELECT current_database()` confirmed
  the target before the test ran. The focused case
  `test_replayed_subledger_posting_rejects_conflicting_payload` passed
  (**1 passed in 0.74s**). It covers exact retries and conflicting payload
  rejection and deletes its synthetic journal rows in `finally`. This is a
  local PostgreSQL integration test, not a mock, full-suite run, or E2E claim.
- Raw current output: `docs/evidence/qlk-pr32-local-case-verified-20270102.txt`.
- Read-only PR check: all 8 published check runs succeeded on the exact head;
  run logs are at
  <https://github.com/imtarget05/QuanLyKho/actions/runs/53167980240>.
- Merge state: PR #32 is open and `BLOCKED`; main requires one approving
  review, but there are no submitted reviews and no reviewer requests.
- Possible additional check gate: branch protection requires contexts
  `secret-guard` and `sonar-scan`, while the successful check-run names are
  `Secret Guard (fails on any credential in tracked files)` and `SonarQube
  scan`. The commit status endpoint returned `pending` with no legacy statuses.
  Published checks are green, but those exact required-context names are not
  an exact match; repo maintainers should confirm whether these are outstanding
  required checks.
- No source change, commit, push, merge, or branch-policy edit was made. HTTP
  mapping of the internal replay `ValueError` remains unverified and is a
  separate next slice; this run does not claim that behavior is fixed.

## 2027-01-02 HTTP replay contract check

- Contract paths inspected: `docs/06-api.md` and `docs/10-qa.md` (A3/A4).
  The existing HTTP contract is exact `Idempotency-Key` retry => cached
  response; same key with changed request payload => HTTP 409
  `IDEMPOTENCY_KEY_REUSED` in the documented error envelope.
- Implementation inspected: `backend/app/api/middleware/idempotency.py`
  re-emits the cached status/body for an exact retry and emits 409 for a body
  hash conflict. The existing focused acceptance cases are
  `TestA3A4Idempotency.test_retry_same_key_same_payload_replays` and
  `TestA3A4Idempotency.test_same_key_different_payload_409` in
  `backend/tests/test_acceptance_qa.py`.
- Both tests were attempted with a password-free loopback `bankops_test` URL,
  but did not reach the API: the project Poetry Python 3.11 environment lacks
  FastAPI; the already-installed system Python 3.15 fails app import and is
  outside the declared Python 3.11 range. No test request or DB mutation ran.
- Raw attempts:
  `docs/evidence/qlk-pr32-http-contract-20270102.txt` and
  `docs/evidence/qlk-pr32-http-contract-system-python-20270102.log`.
- Important distinction: the GL source-journal payload mismatch in
  `post_subledger_journal` still raises plain `ValueError`; the app's generic
  exception handler maps an unhandled exception to 500 `INTERNAL_ERROR`.
  That is not the same path as the HTTP A4 idempotency middleware and is not
  covered by the two A3/A4 tests. No 409 mapping or response is claimed for
  the internal GL conflict.
- Blocker/next gate: run the two API tests in a supported, dependency-complete
  local Python 3.11 environment. Separately decide and test the public mapping
  for an internal GL replay conflict before describing that path as HTTP 409.
