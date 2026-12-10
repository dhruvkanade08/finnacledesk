# Requirements - Module 3a: get_my_expense_claims Tool

## Goal

Add a secure `get_my_expense_claims` MCP tool that returns an employee's own expense claims, sorted newest first. The tool enforces data privacy: an employee sees only their own claims, never anyone else's, because the tool reads who is asking from server context, never from the AI model's input.

## Functional Requirements

### FR1: Return the asker's claims only
The tool returns a JSON list of expense claims belonging to the employee who is asking. Each claim is a JSON object with 8 fields: `claim_id`, `employee_id`, `expense_date`, `vendor`, `category`, `amount`, `status`, `decided_by`, and `submitted_on`.

**Test:** Call the tool as E017; it returns only EXP-0033. Call it as E012; it returns only EXP-0031 and EXP-0027.

### FR2: Sort claims newest first
Claims are sorted by `expense_date` descending (newest expense first). If two claims have the same expense date, sort by `submitted_on` descending as a tiebreaker.

**Test:** Call the tool as E012; the claims are returned in order [EXP-0031, EXP-0027] because EXP-0031's expense_date (2026-12-02) is newer than EXP-0027's (2026-11-20).

### FR3: Format dates and amounts correctly
Dates are returned as strings in YYYY-MM-DD format. Amounts are returned as integers (whole rupees).

**Test:** A claim's `expense_date` field is `"2026-12-07"` (string), and its `amount` field is `4200` (number).

### FR4: Handle employees with no claims
If the asker has no claims in the data file, return an empty JSON list `[]`.

**Test:** Call the tool as E999 (not in the data); it returns `[]`.

### FR5: The tool accepts no input
The tool has zero parameters. Its Pydantic input model accepts no fields. This prevents the AI model from requesting another employee's claims.

**Test:** The tool's input schema has no properties.

## Guardrails

### G1: Asker identity comes from server context only
The tool reads `asker_id` from `ctx.request_context.meta` using `getattr(ctx.request_context.meta, "asker_id", None)`. The AI model never provides the employee ID; the desk's MCP runtime passes it in the request metadata.

**How enforced:** The tool's Pydantic input model has no fields. The tool function signature includes only `ctx: Context`, no other parameters. The code reads the asker with `getattr()` on the meta object.

**Test:** The tool's input schema has an empty `properties` dictionary.

### G2: Calls without an asker are refused
If `asker_id` is missing from the request metadata, the tool raises an error that says the asker is missing.

**How enforced:** After reading the asker with `getattr(..., None)`, the code checks `if asker_id is None` and raises a `ValueError` with a message mentioning "asker".

**Test:** Call the tool with no `asker_id` in the request's `_meta`. The result's `isError` is true, and the error message contains the word "asker".

### G3: Data file errors are reported
If `data/expense_claims.csv` is missing or unreadable, the tool raises an error saying the data file is unavailable.

**How enforced:** The file read is not wrapped in a try/except that swallows the exception. If `open()` or the CSV reader fails, the exception propagates to the caller.

**Test:** This is verified by code review, since the test suite expects the file to exist.

### G4: No secrets in logs or output
The tool logs to standard error only (never standard output, which carries MCP protocol messages). Log messages include the asker's ID but no sensitive claim data.

**How enforced:** Use `logger.info()` for logging, which FastMCP routes to stderr. Log lines contain only the asker_id, not claim amounts or vendor names.

**Test:** Verified by code review and by running the tool; MCP communication continues to work, proving nothing was printed to stdout.

## Out of Scope

- **Filtering claims by status or date range:** The tool returns all of the asker's claims. Part 3b's agent will decide what to show the employee.
- **Claim details beyond the 8 CSV fields:** No calculated fields, no related data from other tables.
- **Write operations:** This tool is read-only. Submitting or approving claims is not part of module 3a.
