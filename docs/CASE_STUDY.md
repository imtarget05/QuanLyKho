# Case study: Finance-grade ledger replay integrity

## Problem

Operational inventory and cash journals are projected into a general ledger.
The database already enforces uniqueness for `(source_type, source_journal_id)`,
and posting uses PostgreSQL `ON CONFLICT DO NOTHING`. That protects against
duplicate rows on an exact retry, but the previous conflict path discarded the
retry without checking whether its balanced entries matched the persisted
posting. Reusing a source ID with different entries could therefore look like a
successful replay while losing the new posting.

## Decision

Keep the existing PostgreSQL uniqueness constraint and atomic insert. When the
insert reports a conflict, load the existing journal and entries, compare
journal metadata and a sorted canonical representation of the entries, then:

- return normally for an exact replay, regardless of entry ordering;
- raise `ValueError` when the source ID is being reused with different content;
- raise `RuntimeError` if the unique conflict cannot be resolved to an existing
  journal.

No upstream component or new dependency was needed. This keeps PostgreSQL as
the durable idempotency authority and avoids introducing an in-memory lock that
would not coordinate across processes.

## Evidence

`backend/tests/test_banking_double_entry.py` inserts a synthetic balanced
inventory journal, then runs 100 concurrent exact replays with entries in the
opposite order. It verifies one journal, two entries, and equal debit/credit
totals. The same test submits a different but still balanced posting with the
same source ID and verifies an explicit conflict. The test uses the local
`bankops_test` PostgreSQL database and removes its test rows in a `finally`
block.

The regression test was RED before the service change (`DID NOT RAISE`) and
GREEN afterward. The focused test file passed 3 tests and Ruff passed on the
modified source and test files. Raw excerpts and commands are in
[`evidence/qlk-gl-replay-payload-fencing.txt`](evidence/qlk-gl-replay-payload-fencing.txt).

## Trade-offs and limits

- A duplicate posting now reads the persisted journal and entries, adding work
  to the retry path in exchange for detecting payload/key reuse.
- The unique constraint still arbitrates concurrent writers; this test uses
  real PostgreSQL with 16 bounded active sessions, not a distributed load test.
- The failure is an internal `ValueError`; the API status-code mapping for this
  invariant violation was not changed or verified here.
- This slice does not prove negative-stock prevention, maker-checker behavior,
  cross-branch authorization, Odoo end-to-end reconciliation, or production
  readiness. Those require their own acceptance tests.
- The database used was a local, explicitly `_test`-named database. No
  production or customer data was accessed.

## Source and contribution

- Implementation: `backend/app/services/general_ledger.py`,
  `post_subledger_journal`.
- Regression: `backend/tests/test_banking_double_entry.py`,
  `test_replayed_subledger_posting_rejects_conflicting_payload`.
- The change was AI-assisted and reviewed against the existing repository
  service and test patterns. No third-party code was copied or added.
