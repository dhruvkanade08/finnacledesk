# Requirements - Module 1: The Gemini Call

## Goal
Implement `call_gemini(message_text, system_instruction)` to send a question to Google's Gemini AI, handle temporary failures with retries, and return the answer with accurate token counts for cost tracking.

## Functional Requirements

### FR1: Call Gemini API
The function must call Gemini's `generate_content` API with:
- The model name `gemini-3.5-flash-lite` (from `MODEL_NAME`)
- The user's message text as contents
- The system instruction in the config
- The API key from the environment variable `GEMINI_API_KEY`

**How tested:** The test `test_it_sends_the_question_and_the_instruction` verifies the model, contents, and config are passed correctly.

### FR2: Return Answer Text
The function must return a dict with a `reply` field containing Gemini's answer text. If Gemini returns no text, `reply` must be an empty string.

**How tested:** The test `test_it_returns_the_answer` checks that the `reply` field contains the expected text.

### FR3: Return Accurate Token Counts
The function must read token counts directly from Gemini's response `usage_metadata` and return them in a `usage_metadata` dict with three fields:
- `input_tokens` (from `prompt_token_count`)
- `output_tokens` (from `candidates_token_count`)
- `total_tokens` (from `total_token_count`)

Token counts must never be estimated or invented. These numbers determine LangSmith's cost calculation.

**How tested:** The test `test_it_returns_the_real_token_counts` verifies the dict structure and that counts come from the response.

### FR4: Report Call Duration
The function must measure and return the total time taken, including all retry attempts, as a `duration` field in seconds (float or int).

**How tested:** The test `test_it_reports_how_long_the_call_took` checks that duration is a non-negative number.

### FR5: Retry Failed Calls
When a call raises an exception, the function must retry automatically:
- Maximum 3 attempts in all (initial call + 2 retries)
- Wait time grows exponentially: approximately 1 second, then 2 seconds, then 4 seconds (using tenacity's `wait_exponential(multiplier=1, min=1, max=4)`)
- Retry any exception (following the test's pattern of retrying `RuntimeError`)

**How tested:** The test `test_a_failure_is_retried` confirms that after one failure, a second attempt succeeds.

### FR6: Raise Error After All Retries Fail
If all 3 attempts fail, the function must raise `GeminiAPIError` with a brief message describing the problem.

**How tested:** The test `test_it_gives_up_after_three_attempts` verifies exactly 3 attempts are made before raising `GeminiAPIError`.

## Guardrails

### G1: Protect the API Key
The API key must never be printed, logged, or written to any file. It must only be read from the environment variable and passed directly to the Gemini client.

**How enforced:** 
- Code reads `os.getenv("GEMINI_API_KEY")` only
- No print, log, or file write statements contain the key
- The finish stage includes a key check on staged files: `git diff --cached --name-only | xargs grep -lsE "AIza[0-9A-Za-z_-]{30}|lsv2_[a-z]{2}_"`

**How tested:** Manual inspection of code and the git staged file check.

### G2: Preserve Tracing Integration
The `@traceable` decorator line above `call_gemini()` must remain unchanged. This decorator sends each call to LangSmith for observability, automatically reading token counts from the returned dict's `usage_metadata` field.

**How enforced:** No changes to the `@traceable` line in the code.

**How tested:** Visual code inspection and verification that LangSmith receives traces (manual check via LangSmith dashboard during `uv run check.py`).

### G3: Maintain Library Versions
All library versions in `pyproject.toml` must remain as specified. These versions are known to work together.

**How enforced:** No changes to `pyproject.toml`.

**How tested:** File comparison before and after implementation.

## Testing Strategy

1. **Unit tests** (`tests/test_module1.py`): Use a fake Gemini client to verify function behavior without calling the real API
2. **CLI test** (`uv run ask.py`): Call the real Gemini API to confirm end-to-end functionality
3. **Integration check** (`uv run check.py`): Verify all components work together, including the web endpoint
4. **Key safety check**: Scan staged files to ensure no keys were accidentally committed
