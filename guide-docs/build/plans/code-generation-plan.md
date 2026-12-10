# Code Generation Plan - Module 3a

## Steps

- [x] **Step 1:** Create the empty Pydantic input model `GetMyExpenseClaimsInput(BaseModel)` with no fields, following the pattern of `SearchHandbookInput`. Place it after `SearchHandbookInput` and before the tool function.

- [x] **Step 2:** Write the `get_my_expense_claims` function signature: `def get_my_expense_claims(ctx: Context) -> str:`. Add the `@mcp.tool()` decorator above it.

- [x] **Step 3:** Write the docstring for the AI model. It describes: what the tool returns (JSON list of the asker's expense claims), the 8 fields (claim_id, employee_id, expense_date as YYYY-MM-DD, vendor, category, amount in rupees as a number, status, decided_by, submitted_on as YYYY-MM-DD), sort order (newest expense_date first), and that it takes no input.

- [x] **Step 4:** Read the asker_id using `asker_id_from(ctx)`. Check if it's None; if so, raise `ValueError("No asker_id: who is asking?")`.

- [x] **Step 5:** Log the call with `logger.info("get_my_expense_claims called by %s", asker_id)`. Check if the asker_id matches the pattern `E\d+` using a regex; if not, log a warning to stderr with `logger.warning()`.

- [x] **Step 6:** Open and parse `data/expense_claims.csv` using `csv.DictReader`. Read all rows into a list of dictionaries.

- [x] **Step 7:** Filter the claims: keep only rows where `row["employee_id"] == asker_id`. Convert the `amount` field from string to int for each matching claim.

- [x] **Step 8:** Sort the filtered claims by `(expense_date, submitted_on)` descending using `sorted()` with `reverse=True`.

- [x] **Step 9:** Return the claims as JSON using `json.dumps(claims, ensure_ascii=False)`, matching the pattern of `search_handbook`.

- [x] **Step 10:** Add the necessary import at the top of the file: `import csv` and `import re` (for the asker_id pattern check).

- [x] **Step 11:** Run `uv run pytest tests/test_module3a.py` to verify all 7 tests pass.

- [x] **Step 12:** Run `uv run tools_check.py --as E017` and verify it prints EXP-0033 only.

- [x] **Step 13:** Run `uv run tools_check.py --as E012` and verify it prints EXP-0031 and EXP-0027 in that order.

- [x] **Step 14:** Run `uv run check.py` to verify all lines pass.

- [x] **Step 15:** Write a short test report quoting the real output from steps 11-14.
