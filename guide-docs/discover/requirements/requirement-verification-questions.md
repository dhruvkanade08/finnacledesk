# Requirements Verification Questions — Module 4

## Question 1: Duplicate detection vendor normalization
When comparing vendors for duplicates, should "Cafe  Aroma " (with trailing and double spaces) match "CAFE AROMA"?

A. Yes, normalize by converting to lowercase and collapsing all whitespace runs to single spaces [RECOMMENDED]  
B. Only lowercase, preserve all spacing  
C. Exact match only, case-insensitive  
D. Other (please describe)

**Why A is recommended:** The test `test_a_duplicate_is_refused_by_fin_008()` explicitly expects "Cafe  Aroma " to match "CAFE AROMA", and the task rules say "comparing vendors without regard to capitals or extra spaces."

[Answer]: A

## Question 2: When multiple rules fail, which decided_by wins?
If a claim is both past the deadline (FIN-003) and a duplicate (FIN-008), which rule's ID goes in `decided_by`?

A. FIN-008 (duplicate), because it comes last in the check order [RECOMMENDED]  
B. FIN-003 (deadline), because it comes before duplicate  
C. Report both rule IDs  
D. Other (please describe)

**Why A is recommended:** The test `test_a_duplicate_wins_over_the_deadline()` expects `decided_by` to be "FIN-008" when both rules fail.

[Answer]: A

## Question 3: Amount exactly at the limit
When an amount equals the meal limit exactly (e.g., ₹2500 for grade 3), does it pass FIN-001?

A. Yes, "at or under the limit" means <= [RECOMMENDED]  
B. No, only amounts strictly under the limit pass  
C. Send to manager review  
D. Other (please describe)

**Why A is recommended:** The test `test_exactly_at_the_meal_limit_passes()` expects a claim of exactly ₹2500 for grade 3 to be approved, and the docstring says "at or under."

[Answer]: A

## Question 4: Unknown or empty grade
When a claim has an empty grade or a grade not in the rules (e.g., grade "4" or ""), what should happen?

A. Manager review with decided_by "" [RECOMMENDED]  
B. Refuse the claim  
C. Assume a default limit  
D. Other (please describe)

**Why A is recommended:** The test `test_no_known_limit_for_the_grade_goes_to_the_manager()` expects `decision` to be "manager_review" for an empty grade, and the docstring says "anything not clearly fine goes to a person, never to approval."

[Answer]: A

## Question 5: Deadline calculation
When comparing a claim's age, is "30 days old" measured as `today - expense_date <= 30 days`?

A. Yes, 30 days or less passes (30 passes, 31 fails) [RECOMMENDED]  
B. Strictly less than 30 days  
C. Use calendar months  
D. Other (please describe)

**Why A is recommended:** The tests show that `expense_date = "2026-11-09"` with `today = date(2026, 12, 9)` (exactly 30 days) passes, but `expense_date = "2026-11-08"` (31 days) is refused by FIN-003.

[Answer]: A

## Assumptions

1. **Date parsing:** The `expense_date` field in the claim dict is a string in YYYY-MM-DD format that must be parsed to `datetime.date` for comparison.

2. **Checks order:** All three checks (FIN-001, FIN-003, FIN-008) are run and recorded in `checks`, even if one fails. The decision logic then picks which result to return.

3. **Return structure:** The result dict has three keys: `decision` (one of "approved", "refused", "manager_review"), `decided_by` (the rule ID or "AUTO-001" for approved, "" for manager_review), and `checks` (a list of dicts, each with `rule_id`, `name`, `checked`, `passed`).

4. **Pure function:** `decide_claim()` has no side effects, makes no external calls, and always returns the same result for the same inputs, which is what makes it testable and trustworthy.

5. **Vendor normalization in duplicate set:** The set of (vendor, date) pairs from `earlier_claims` will store vendors in normalized form (lowercase, single spaces) so the lookup can compare the new claim's vendor in the same normalized form.
