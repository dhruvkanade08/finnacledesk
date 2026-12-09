# Requirements Verification Questions - Module 1

## Question 1: Error Handling Scope
When a Gemini API call fails, which exceptions should trigger a retry versus immediate failure?

A. Retry any exception (network errors, rate limits, server errors, authentication failures)  
B. Retry only network and server errors (5xx), fail immediately on client errors (4xx)  
C. Retry all RuntimeError exceptions as shown in the test, treat other exceptions as fatal  
D. Other (please describe)

**Recommended:** C  
**Reason:** The test file shows `RuntimeError("503 The model is overloaded")` being retried. This suggests we retry generic runtime exceptions (which would include 503, 429, 500 errors) but let authentication or configuration errors fail fast.

[Answer]: C

---

## Question 2: Response Text Handling
If Gemini's response has no text (empty or None), what should the reply field contain?

A. Return empty string "" as the docstring suggests  
B. Return None to signal no response  
C. Raise an error because an empty response is invalid  
D. Other (please describe)

**Recommended:** A  
**Reason:** The docstring explicitly states: `reply: the answer's text ("" if there is none)`. An empty reply is valid; the handler can decide what to tell the user.

[Answer]: A

---

## Question 3: Duration Measurement
Should the duration include only the successful API call time, or the total time including all retry attempts?

A. Only the final successful call  
B. Total time from first attempt to final success or failure  
C. Sum of all individual attempt durations  
D. Other (please describe)

**Recommended:** B  
**Reason:** The docstring says "the seconds the call took, including any retries." From a cost and performance monitoring perspective, the user needs to know the total wall-clock time the function blocked.

[Answer]: B

---

## Question 4: Token Count Validation
Should we validate that token counts from Gemini are present and reasonable (e.g., > 0)?

A. Yes, raise an error if any count is missing or negative  
B. No, trust Gemini's response completely; if counts are missing, let the calling code handle it  
C. Use 0 as a fallback for any missing counts  
D. Other (please describe)

**Recommended:** B  
**Reason:** The test expects us to read the counts directly from `usage_metadata`. If Gemini's API changes or returns unexpected values, the traceable decorator and handler should surface that issue. Our job is to pass through what we receive.

[Answer]: B

---

## Question 5: Retry Wait Time Verification
The rules specify `wait_exponential(multiplier=1, min=1, max=4)`. Should we validate this produces the expected wait pattern?

A. Yes, write a test to confirm wait times are approximately 1s, 2s, 4s  
B. No, trust tenacity's implementation; the test checks retry count only  
C. Add logging to show actual wait times in development  
D. Other (please describe)

**Recommended:** B  
**Reason:** The locked test file only verifies that exactly 3 attempts are made. Tenacity is a well-tested library, and verifying exact timing would make tests flaky. The configuration parameters are clear enough.

[Answer]: B

---

## Assumptions

1. **API Key validity**: The `.env` file contains a valid `GEMINI_API_KEY`. We don't validate the key format; we just pass it to the client.

2. **Model availability**: The model name `gemini-3.5-flash-lite` exists and is accessible with the provided key. If the model doesn't exist, Gemini will return an error that we'll retry and eventually raise as `GeminiAPIError`.

3. **Thread safety**: Each call to `call_gemini()` is independent. We don't need locks or connection pooling since `genai.Client` is created fresh for each call.

4. **LangSmith integration**: The `@traceable` decorator automatically reads our returned dict's `usage_metadata` field. We don't need to manually log to LangSmith.

5. **Response structure**: Gemini's response object will have a `.text` attribute and a `.usage_metadata` attribute with `prompt_token_count`, `candidates_token_count`, and `total_token_count` fields, as shown in the test's `SimpleNamespace` mock.
