# QuanLyKho handoff

## Checkpoint

- Repository: <https://github.com/imtarget05/QuanLyKho>
- Base branch/revision: `main` at `363dcfdeba837d25d44058ac78e63016059a2e28`
- Feature branch: `feat/gl-replay-payload-fencing`
- RED test commit: `a37c7510224c0e6e4c013f1f0b20b533d29bea7a`
- GREEN source commit: `19cd62859bc66f8bcc332418e0e7ccb55103c549`
- PR: [#32](https://github.com/imtarget05/QuanLyKho/pull/32) (open; not merged)
- Existing open PRs checked before work: #25, #26, #27, #28; none targets this ledger replay slice.
- Changed source: `backend/app/services/general_ledger.py`
- Changed tests: `backend/tests/test_banking_double_entry.py`
- Evidence and portfolio docs: `docs/EVIDENCE.md`, `docs/evidence/qlk-gl-replay-payload-fencing.txt`, `docs/CASE_STUDY.md`, `docs/INTERVIEW.md`, this file, and the top-level README.

## Verified commands

Run from `backend/`:

```text
poetry run pytest -q tests/test_banking_double_entry.py
3 passed in 0.90s

poetry run ruff check app/services/general_ledger.py tests/test_banking_double_entry.py
All checks passed!
```

The test used local PostgreSQL `bankops_test`; the test's generated journal rows
are removed in `finally`. The earlier baseline was 2 passed. The new regression
test was RED before the implementation (`DID NOT RAISE`) and GREEN afterward.
The focused Python 3.11 environment was assembled from lock-constrained test
dependencies; no project manifest or lockfile changed.

## Scope and limitations

Exact source-journal replays remain idempotent under entry reordering. Reuse of
the same source ID with a different balanced posting now raises an explicit
error. This checkpoint does not claim full-suite verification, production
readiness, stock non-negativity, tenant/branch isolation, maker-checker
correctness, HTTP conflict mapping, or Odoo end-to-end reconciliation.

No secrets, real customer data, paid services, or deployments were used. No
third-party code was adopted. The source and tests are AI-assisted.

## Next action

Open a reviewable PR for `feat/gl-replay-payload-fencing`; do not merge it.
Then continue with the remaining S1-owned repository scope. Do not modify the
three repositories exclusively transferred to S10.
