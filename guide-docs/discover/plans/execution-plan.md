# Execution Plan — Module 4

## Files to Change

### claim_rules.py
Replace the `raise NotImplementedError` in `decide_claim()` with the implementation. This is the only production code file that changes in this module.

**What will be added:**
1. Helper function `_normalize_vendor()` to lowercase and collapse whitespace
2. Build a set of (normalized_vendor, expense_date) pairs from `earlier_claims` for duplicate detection
3. Parse `expense_date` string to `datetime.date` for deadline comparison
4. Run three checks (FIN-001, FIN-003, FIN-008) and collect results in a list
5. Decision logic that picks the final decision and decided_by based on which checks passed
6. Return dict with decision, decided_by, and checks

## Tests to Run

### Module 4 tests (locked, not changed)
`uv run pytest tests/test_module4.py` — 11 tests covering all three rules, boundary conditions, decision precedence, and return structure.

### All project tests
`uv run pytest` — verify that the new code doesn't break anything from earlier modules.

### Integration test
`uv run ask.py --receipt receipts/RC-14.png --as E012` followed by `uv run ask.py "Yes, file it" --as E012` — verify the full flow from receipt reading through decision to storage, expecting approval (AUTO-001).

### Code quality
`uv run check.py` — verify formatting, type hints, and style.

## What Will Not Be Done

- No changes to `claim_decision.py` (the wrapper is already complete)
- No changes to the locked test file `tests/test_module4.py`
- No changes to database schema or data files
- No new features beyond the three rules specified
