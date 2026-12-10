# Code Generation Plan — Module 4

## Steps

### Step 1: Add vendor normalization helper
- [x] Write `_normalize_vendor(vendor: str) -> str` helper function at the top of `claim_rules.py`
- [x] Lowercase the vendor string and collapse all whitespace runs to single spaces using `re.sub(r"\s+", " ", vendor.strip()).lower()`

### Step 2: Parse expense date
- [x] Inside `decide_claim()`, parse `claim["expense_date"]` from string (YYYY-MM-DD) to `datetime.date` using `date.fromisoformat()`

### Step 3: Build duplicate detection set
- [x] Create a set of `(normalized_vendor, expense_date)` tuples from `earlier_claims`
- [x] Iterate through `earlier_claims` and add `(_normalize_vendor(c["vendor"]), c["expense_date"])` to the set

### Step 4: Run FIN-001 meal limit check
- [x] Extract the grade from `claim["grade"]`
- [x] Look up the limit in `rules["meal_limit"].get(grade)`
- [x] Compare `claim["amount"]` <= limit if limit exists, otherwise fail
- [x] Create check dict with rule_id="FIN-001", name describing the check, checked describing what was compared (amount, grade, limit), and passed bool
- [x] Append to checks list

### Step 5: Run FIN-003 deadline check
- [x] Calculate age in days: `(today - expense_date).days`
- [x] Compare age <= `rules["max_age_days"]`
- [x] Create check dict with rule_id="FIN-003", name, checked (age compared to limit), and passed bool
- [x] Append to checks list

### Step 6: Run FIN-008 duplicate check
- [x] Normalize the claim's vendor: `_normalize_vendor(claim["vendor"])`
- [x] Check if `(normalized_vendor, claim["expense_date"])` is in the duplicate set
- [x] Create check dict with rule_id="FIN-008", name, checked (describing the vendor and date), and passed bool
- [x] Append to checks list

### Step 7: Decide based on check results
- [x] Extract the three passed bools from checks (fin001_passed, fin003_passed, fin008_passed)
- [x] Apply decision logic:
  - If FIN-008 failed (duplicate): decision="refused", decided_by="FIN-008"
  - Else if FIN-003 failed (deadline): decision="refused", decided_by="FIN-003"
  - Else if FIN-001 failed (limit): decision="manager_review", decided_by=""
  - Else (all passed): decision="approved", decided_by="AUTO-001"

### Step 8: Return result
- [x] Return dict with keys: decision, decided_by, checks
- [x] Remove the `raise NotImplementedError` line

### Step 9: Add required import
- [x] Add `import re` at the top of the file for the regex in vendor normalization
