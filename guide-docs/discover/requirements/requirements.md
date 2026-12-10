# Requirements — Module 4: decide_claim()

## Goal
Implement `decide_claim()` in `claim_rules.py` to decide whether an expense claim should be approved, refused, or sent to a manager. The function is pure Python with no AI calls, file access, or database queries. Code can't be fooled by text printed on a receipt.

## Functional Requirements

### FR1: FIN-001 Meal Limit by Grade
Check that the claim amount is at or under the meal limit for the employee's grade (grade 1 = ₹1,500, grade 2 = ₹2,000, grade 3 = ₹2,500). Unknown or empty grades fail the check and go to manager review. Amount exactly at the limit passes.

**Test:** ₹2,500 for grade 3 passes; ₹2,501 goes to manager review; empty grade goes to manager review.

### FR2: FIN-003 Deadline (30 Days)
Check that the expense date is at most 30 days old. Parse expense_date (YYYY-MM-DD string) to `datetime.date` and compare: `(today - expense_date).days <= 30` passes, 31 or more is refused with decided_by "FIN-003".

**Test:** 30 days old passes, 31 days is refused by FIN-003.

### FR3: FIN-008 Duplicate Detection
Check that no earlier claim has the same vendor and date. Build a set of (normalized_vendor, date) pairs from `earlier_claims`. Normalize vendors: lowercase, collapse whitespace runs to single spaces. If the claim's pair is in the set, refuse with decided_by "FIN-008".

**Test:** "Cafe  Aroma " on "2026-12-07" matches earlier "CAFE AROMA" on same date (refused). Same vendor on different date is not a duplicate.

### FR4: Decision Logic
Run all three checks (FIN-001, FIN-003, FIN-008) in order and record results. Then decide:
- Duplicate (FIN-008 fails): refused, decided_by "FIN-008"
- Past deadline (FIN-003 fails): refused, decided_by "FIN-003"
- Over limit or unknown grade (FIN-001 fails): manager_review, decided_by ""
- All pass: approved, decided_by "AUTO-001"

**Test:** When both deadline and duplicate fail, FIN-008 wins. When all pass, decision is approved with AUTO-001.

### FR5: Return Structure
Return dict with `decision` ("approved", "refused", "manager_review"), `decided_by` (rule ID or "AUTO-001" or ""), and `checks` (list of check dicts). Each check: `rule_id`, `name`, `checked` (what was compared), `passed` (bool).

**Test:** Each check has `checked` and `passed` fields.

## Guardrails

**G1: Pure function**  
No AI calls, files, database, or clock access. Everything arrives as arguments. This makes the function deterministic, testable, and impossible to fool.

**How enforced:** Function signature takes all inputs as arguments. Tests run without setup (no key, database, or files).

**G2: Conservative decisions**  
Anything not clearly fine goes to manager review, never to approval. Only claims passing all three rules are approved.

**How enforced:** Decision logic checks all three rules. Unknown grades and amounts over limits fail FIN-001, triggering manager review.

**G3: Duplicate precedence**  
When multiple rules fail, duplicate (FIN-008) takes precedence, then deadline (FIN-003). This prevents duplicate claims from being processed multiple times.

**How enforced:** Decision logic checks FIN-008 first, then FIN-003, then FIN-001.
