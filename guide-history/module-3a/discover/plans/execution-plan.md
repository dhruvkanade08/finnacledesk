# Execution Plan - Module 3a

## Files to Add or Change

### 1. `finnacle_mcp_server/server.py` (change)
Add the `get_my_expense_claims` tool after the existing `search_handbook` tool. This includes:
- An empty Pydantic input model `GetMyExpenseClaimsInput(BaseModel)` with no fields
- The `@mcp.tool()` decorated function `get_my_expense_claims(ctx: Context)`
- Code to read `asker_id` from `ctx.request_context.meta` with `getattr()`
- Code to validate the asker is present (raise ValueError if None)
- Code to read and parse `data/expense_claims.csv`
- Code to filter claims by employee_id matching the asker
- Code to sort claims by expense_date descending, then submitted_on descending
- Code to convert amount strings to integers
- Return the claims as a JSON string

The tool's docstring describes what it returns, the 8 fields and their formats, and that it takes no input.

## Tests to Write

No new test files. The locked test file `tests/test_module3a.py` already contains all required tests:
- Tool exists in the MCP server
- Returns only the asker's claims
- Sorts newest first
- Includes all 8 fields with correct date format
- Has no input parameters
- Refuses calls with no asker
- Handles unknown employees (returns empty list)

Additional verification uses `tools_check.py` with different employee IDs.

## Tests to Run

1. `uv run pytest tests/test_module3a.py` - all 7 tests must pass
2. `uv run tools_check.py --as E017` - verify it returns only EXP-0033
3. `uv run tools_check.py --as E012` - verify it returns EXP-0031 and EXP-0027 in that order
4. `uv run check.py` - all lines must pass

## What We Will Not Do

- **Not changing given files:** `mcp_runtime.py`, `tests/test_module3a.py`, and the data CSV files stay as they are.
- **Not adding filtering parameters:** The tool returns all claims for the asker, no filters for status or date range.
- **Not adding new endpoints:** This is a tool for the AI model, not a web API endpoint.
- **Not validating employee ID format:** The tool uses whatever asker_id is provided, logging a warning to stderr if it doesn't match the E-digits pattern.
- **Not adding claim submission or approval:** This tool is read-only.

## Implementation Notes

- Use Python's `csv.DictReader` to parse the CSV file
- The CSV file path is `data/expense_claims.csv` relative to where the MCP server runs (project root)
- Use `logger.info()` for logging (writes to stderr by default)
- Keep the same code style as `search_handbook`: read asker with `asker_id_from(ctx)`, validate input with a Pydantic model
- Amount field: convert from string to int with `int(row["amount"])`
- Sort with `sorted(claims, key=lambda c: (c["expense_date"], c["submitted_on"]), reverse=True)`
