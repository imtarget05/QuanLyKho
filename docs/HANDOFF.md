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

PR #32 is already open for `feat/gl-replay-payload-fencing`, head
`cfda9655c40c1c8676df8cb5b7ea86dc854e118b`. Its visible 8 check runs passed,
but GitHub reports `REVIEW_REQUIRED` and `BLOCKED`: main requires one approval,
and no review or reviewer request is present. The required contexts
`secret-guard` and `sonar-scan` also differ from the actual successful check
names; see the read-only verification in `docs/EVIDENCE.md`. Next gate: obtain
an eligible review and have a repo maintainer confirm required-check context
matching. Do not alter branch protection or merge.

The local replay acceptance case passed against password-free loopback
`bankops_test`; raw output is
`docs/evidence/qlk-pr32-local-case-verified-20270102.txt`. The worktree remains
on the same PR head; this checkpoint adds only local evidence/documentation
changes, with no source changes, commits, pushes, or merges.
The internal replay `ValueError` to HTTP status mapping remains a separate
unverified behavior. Then continue remaining S1-owned repository scope; do not
modify repositories exclusively transferred to S10.

## HTTP replay contract gate — 2027-01-02

The documented HTTP A3/A4 contract and middleware code say same-key/same-body
replays return the cached response and same-key/different-body requests return
409 `IDEMPOTENCY_KEY_REUSED`. The two existing focused API tests were attempted
locally against a password-free loopback `bankops_test`, but neither reached
the app: the project Python 3.11 Poetry environment lacks FastAPI, and the
preinstalled Python 3.15 environment fails app import and is outside the
declared runtime range. No tests reached a request or changed database state.
Logs: `docs/evidence/qlk-pr32-http-contract-20270102.txt` and
`docs/evidence/qlk-pr32-http-contract-system-python-20270102.log`.

Do not conflate A4 with PR #32's internal GL-source mismatch: the latter still
raises plain `ValueError`, which the generic app handler returns as 500
`INTERNAL_ERROR`. The actual HTTP response for that internal path remains
unverified. Next gate: rerun the A3/A4 cases in a complete supported local
Python 3.11 environment, then separately add an explicit, tested response
contract for the internal GL replay conflict if it is exposed through a route.
