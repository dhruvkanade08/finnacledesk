# Code Generation Plan - Module 1

## Implementation Steps

### Step 1: Add the retry decorator
- [x] Add `@retry` decorator from tenacity above the function body (below `@traceable`)
- [x] Configure `stop=stop_after_attempt(3)` for maximum 3 attempts
- [x] Configure `wait=wait_exponential(multiplier=1, min=1, max=4)` for exponential backoff

**Why:** The tenacity library's `@retry` decorator automatically wraps the function to catch exceptions and retry with the specified strategy. This keeps retry logic separate from business logic.

### Step 2: Set up timing measurement
- [x] Record the start time using `time.time()` at the beginning of the function
- [x] Keep the variable name descriptive (e.g., `start_time`)

**Why:** We need to measure wall-clock time including all retries. Recording at the function start (inside the retry wrapper) captures the total duration.

### Step 3: Create the Gemini client
- [x] Call `genai.Client(api_key=os.getenv("GEMINI_API_KEY"))` to create a client instance
- [x] Store in a variable (e.g., `client`)

**Why:** Each call gets a fresh client. The API key comes from the environment (already loaded by `load_dotenv()` at module level).

### Step 4: Call Gemini's generate_content API
- [x] Call `client.models.generate_content()` with three arguments:
  - `model=MODEL_NAME` (the constant already defined)
  - `contents=message_text` (the function parameter)
  - `config=types.GenerateContentConfig(system_instruction=system_instruction)` (wrapping the second function parameter)
- [x] Store the response in a variable (e.g., `response`)

**Why:** This is the actual API call that sends the question to Gemini. The config object wraps the system instruction as Gemini's API expects.

### Step 5: Extract the reply text
- [x] Get the text from `response.text`
- [x] Handle the case where text might be None or missing by using `getattr(response, "text", "") or ""`
- [x] Store in a variable (e.g., `reply_text`)

**Why:** Per FR2, if Gemini returns no text, we return an empty string. The `getattr` with default and `or ""` handles both missing attribute and None value.

### Step 6: Extract token counts from usage_metadata
- [x] Read `response.usage_metadata`
- [x] Extract three counts:
  - `input_tokens` = `usage_metadata.prompt_token_count`
  - `output_tokens` = `usage_metadata.candidates_token_count`
  - `total_tokens` = `usage_metadata.total_token_count`
- [x] Build the `usage_metadata` dict with these three keys

**Why:** Per FR3, we read the actual token counts from Gemini's response. These exact field names match what the test expects and what LangSmith's `@traceable` decorator reads.

### Step 7: Calculate duration
- [x] Record end time with `time.time()`
- [x] Calculate `duration = end_time - start_time`

**Why:** Per FR4, duration includes all retries. Since we record start time inside the retry wrapper, this captures the total time.

### Step 8: Build and return the result dict
- [x] Create a dict with three keys:
  - `"reply": reply_text`
  - `"usage_metadata": usage_metadata` (the dict from step 6)
  - `"duration": duration`
- [x] Return this dict

**Why:** This is the structure `handler.py` expects and that the tests verify. The `@traceable` decorator automatically reads `usage_metadata` for LangSmith.

### Step 9: Wrap in try-except for final error handling
- [x] Wrap the entire implementation (steps 3-8) in a try-except block
- [x] Catch any exception after all retries are exhausted
- [x] Raise `GeminiAPIError` with a brief message like "Gemini API unavailable after 3 attempts"

**Why:** Per FR6, after tenacity exhausts retries, we convert any exception into our custom `GeminiAPIError` that `handler.py` knows how to handle gracefully.

### Step 10: Run tests and verify
- [x] Run `uv run pytest tests/test_module1.py` - all tests must pass
- [x] Run `uv run ask.py "What is FinnacleDesk?" --as E012` - must print reply with real token counts
- [x] Run `uv run check.py` - all 7 checks must pass
- [ ] Check staged files for keys - must find nothing

**Why:** These four checks prove the implementation meets all requirements and guardrails.

## Technical Notes

**Import check:** All necessary imports are already at the top of `gemini_client.py`:
- `time` for duration measurement
- `os` for reading environment variables
- `genai` and `types` from `google.genai` for the API client
- `retry`, `stop_after_attempt`, `wait_exponential` from tenacity for retry logic

**Decorator order matters:** The decorators stack from bottom to top:
```python
@traceable(...)         # outer: LangSmith traces the entire call including retries
@retry(...)             # middle: tenacity handles retries
def call_gemini(...):   # inner: our implementation
```

**Error flow:** When a call fails:
1. Tenacity catches the exception
2. If attempts < 3, tenacity waits and retries
3. If attempts = 3, tenacity re-raises the last exception
4. Our try-except catches it and raises `GeminiAPIError`
5. `handler.py` catches `GeminiAPIError` and returns a friendly message

**Duration behavior:** Because `start_time` is recorded inside the retry wrapper, the duration includes:
- Wait time between retries
- All failed attempts
- The final successful (or failed) attempt
