# Execution Plan - Module 1

## Files to Change

### 1. `gemini_client.py`
**What changes:** Fill the body of the `call_gemini()` function (currently raises `NotImplementedError`).

**What stays:** 
- All imports at the top
- The `MODEL_NAME` constant
- The `GeminiAPIError` exception class
- The `@traceable` decorator line above `call_gemini()`
- The function signature and docstring

**Why:** This is the only application code that needs implementation. Everything else in the project already works.

## Implementation Order

### Step 1: Set up retry decorator
Add the `@retry` decorator from tenacity above the function body (but below `@traceable`) with:
- `stop=stop_after_attempt(3)` - maximum 3 attempts
- `wait=wait_exponential(multiplier=1, min=1, max=4)` - exponential backoff: ~1s, ~2s, ~4s

**Why this first:** The retry logic wraps the entire function, so we configure it before writing the core logic.

### Step 2: Implement the core function body
1. Record start time for duration measurement
2. Create a Gemini client with the API key from environment
3. Call `generate_content()` with model, contents, and system instruction config
4. Extract the answer text (or empty string if none)
5. Extract token counts from `usage_metadata`
6. Calculate duration
7. Return the dict with reply, usage_metadata, and duration

**Why this order:** We build from the outside in - timing wrapper, then API call, then response parsing.

### Step 3: Add error handling
Wrap the Gemini call in try-except to catch failures after all retries. Raise `GeminiAPIError` with a descriptive message.

**Why last:** Error handling goes around the happy path once the happy path works.

## Tests to Run

1. **Unit tests:** `uv run pytest tests/test_module1.py`
   - Verifies function behavior with fake Gemini client
   - Confirms retry logic, token parsing, and duration measurement
   - Skips the live test (requires `RUN_LIVE=1`)

2. **CLI test:** `uv run ask.py "What is FinnacleDesk?" --as E012`
   - Calls real Gemini API
   - Prints JSON response with reply, steps, and usage
   - Confirms real token counts > 0

3. **Full integration:** `uv run check.py`
   - Tests all 7 checks including endpoints and handler
   - Confirms the entire desk works end-to-end

4. **Key safety:** `git diff --cached --name-only | xargs grep -lsE "AIza[0-9A-Za-z_-]{30}|lsv2_[a-z]{2}_"`
   - Scans staged files for API keys
   - Should print nothing (empty output = safe)

## What We Will Not Do

- Change any other files (`handler.py`, `main.py`, `ask.py`, `check.py`, `ui/*`, `tests/test_module1.py`)
- Modify `pyproject.toml` or library versions
- Add connection pooling or client caching (create fresh client each call)
- Validate API key format (trust the environment)
- Add custom logging beyond what's already in the file
- Handle conversation history (that's Module 3's scope)
- Support image inputs (handler already rejects them)
- Add extra error types beyond `GeminiAPIError`
- Write additional test files (the locked tests are sufficient)
