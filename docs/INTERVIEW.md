# Interview notes: ledger replay integrity

## Explain the problem

The general-ledger projection had a unique source-journal key and safely avoided
duplicate rows, but it treated every conflict as an identical retry. That
silently discarded a different balanced posting if a source journal ID was
reused.

## Walk through the fix

In `backend/app/services/general_ledger.py`, `post_subledger_journal` uses the
existing PostgreSQL unique constraint as the concurrency arbiter. On conflict,
it reads the persisted journal and entries. Sorting normalized entry tuples
makes equality independent of input order. An exact replay returns without
writing; different entries or journal metadata fail explicitly.

## What proves it?

`backend/tests/test_banking_double_entry.py` runs against local PostgreSQL
`bankops_test`. It commits an initial balanced posting, exercises 100 concurrent
replays with reversed entry order, checks that exactly one journal and two
balanced entries remain, and verifies rejection of a different balanced
posting. The focused test file reports 3 passed; Ruff reports all checks passed.
The test and raw command excerpts are linked from `docs/EVIDENCE.md`.

## Trade-off and boundary

The retry path performs reads after a uniqueness conflict. That is more work
than blindly returning, but detects key/payload mismatch. The test does not
prove stock concurrency, tenant isolation, authorization, Odoo reconciliation,
HTTP error mapping, or production behavior.

## Contribution

This was an AI-assisted change to the existing posting service and its
integration test. It adds no upstream code or dependency. The feature branch is
the reviewable source of the contribution; it has not been merged.
