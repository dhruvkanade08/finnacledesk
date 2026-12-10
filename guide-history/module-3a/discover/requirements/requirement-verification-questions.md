# Requirements Verification Questions - Module 3a

## Questions

### 1. How should the tool handle an employee with no claims in the data file?
   - **A) Return an empty JSON list `[]`** (recommended: consistent with "returns a list", simplest for the model to handle)
   - B) Return an error message saying "No claims found"
   - C) Return null
   - D) Other (please describe)

**Why A:** An empty list is JSON-valid, easier for the model to work with than error handling, and matches the tool's description "returns claims... newest first" (zero claims is still a list).

[Answer]: A

### 2. Should the tool validate that the asker_id looks like an employee ID (matches the pattern E-digits)?
   - A) No, just use whatever asker_id is provided
   - **B) No, but log a warning to stderr if the format looks unusual** (recommended: helps debugging without breaking unknown-but-valid IDs)
   - C) Yes, raise an error if it doesn't match E\d{3,}
   - D) Other (please describe)

**Why B:** We don't want to assume all employee IDs follow E-digits forever, but logging helps catch issues during development.

[Answer]: B

### 3. What should happen if the CSV file is missing or unreadable?
   - **A) Raise an error that says the data file is unavailable** (recommended: this is a system failure, not a user error)
   - B) Return an empty list (treat it like "no claims")
   - C) Log the error to stderr and return an error message in the JSON
   - D) Other (please describe)

**Why A:** A missing data file is a configuration or deployment problem the desk operator needs to fix, not something the AI model or employee should work around.

[Answer]: A

### 4. Should amount values be returned as numbers or strings in the JSON?
   - **A) Numbers (integers, since the CSV shows whole rupee amounts)** (recommended: easier for the model to compare and format)
   - B) Strings, exactly as they appear in the CSV
   - C) Numbers with two decimal places (for future cent/paisa values)
   - D) Other (please describe)

**Why A:** The test checks that fields exist and dates are formatted correctly, but doesn't specify amount format. Numbers are more useful for the model and match how amounts are typically represented in JSON APIs.

[Answer]: A

### 5. Should the decided_by field be included even when it's empty (pending claims)?
   - **A) Yes, include all 8 CSV fields in every claim** (recommended: consistent structure, model knows what to expect)
   - B) No, omit decided_by when it's empty
   - C) Include it but use null instead of an empty string
   - D) Other (please describe)

**Why A:** A consistent structure is easier for the model to work with. The test checks for 8 specific fields, suggesting they should all be present.

[Answer]: A

### 6. What's the sort order when multiple claims have the same expense_date?
   - **A) By submitted_on descending (newest submission first) as a tiebreaker** (recommended: consistent, predictable)
   - B) By claim_id descending (newest ID first)
   - C) Undefined/whatever order the CSV or sort gives us
   - D) Other (please describe)

**Why A:** "Newest first" most naturally means when the expense happened, then when it was submitted. The test for E012 expects [EXP-0031, EXP-0027], which are in descending expense_date order.

[Answer]: A

## Assumptions

1. **CSV location**: The expense_claims.csv file is in `data/expense_claims.csv` relative to the project root (where the MCP server runs).

2. **CSV format is stable**: The CSV has exactly the 8 fields shown, with headers, and uses standard CSV parsing (commas, quoted fields if needed).

3. **Date format in CSV**: The dates are already in YYYY-MM-DD format in the CSV, so no conversion is needed.

4. **Empty string vs missing**: In the CSV, empty fields (like decided_by for pending claims) are truly empty strings, not the word "null" or missing entirely.

5. **No duplicate claim IDs**: Each claim_id appears only once in the CSV for data integrity.

6. **Standard error for logging**: The FastMCP logger already writes to stderr by default, so using `logger.info()` is safe.
