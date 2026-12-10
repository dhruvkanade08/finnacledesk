# Requirements Verification Questions - Module 3b

## Question 1: Staff ID matching - case sensitivity and format
When detecting staff IDs in a message, should we match:
- A) Only exact format `E` followed by digits (E012, E017) - **Recommended**: strict pattern matching
- B) Case-insensitive (E012, e012, E012) but still the E+digits pattern
- C) Any format that could be a staff ID including spaces (E 012, E-012)
- D) Other (please describe)

**Why recommended:** The test file shows both `E012` and `e012` as examples to refuse, so case-insensitive is needed. The pattern should stay simple: letter E (any case) followed by digits.

[Answer]: A

## Question 2: Partial matches in longer text
If someone writes "Can you check E012's claim for project E015X?", should we:
- A) Refuse because E012 is present (strict: any other ID triggers refusal) - **Recommended**: matches the security requirement
- B) Allow it if E015X isn't a valid employee ID format
- C) Extract all valid IDs and refuse only if any match another employee
- D) Other (please describe)

**Why recommended:** The guardrail says "names a staff ID other than the asker's", so any valid staff ID pattern that isn't theirs should trigger refusal. This prevents people from sneaking in queries.

[Answer]: A

## Question 3: LangGraph state structure
What should the state TypedDict contain at minimum?
- A) Only: conversation (list of Contents), reply (str) - **Recommended**: minimal, focused on the task
- B) Add: ai_calls (int), tool_results (list), steps (list), usage counters
- C) Add: session and asker_id as well for passing through
- D) Other (please describe)

**Why recommended:** The state needs the conversation history for Gemini, and must accumulate the reply, counters, steps, and tool results to return them. Session and asker_id can be passed via config since they don't change during the graph.

[Answer]: A

## Question 4: When to end the graph
The agent should stop when:
- A) Model returns text (no tool requests) OR ai_calls >= MAX_AI_CALLS - **Recommended**: matches the requirement
- B) Only when model returns text (ignore MAX_AI_CALLS limit)
- C) When model returns text OR ai_calls > MAX_AI_CALLS (allow 5 calls)
- D) Other (please describe)

**Why recommended:** The requirement says "stops after 4 AI calls", so we must enforce this limit. The model's text response is the natural end condition.

[Answer]: A

## Question 5: Error handling in tool calls
If a tool call fails (raises an exception), should we:
- A) Pass the error back to the model as a function response, let it decide - **Recommended**: resilient, the model can apologize or retry
- B) Stop the graph immediately and return an error
- C) Skip the failed tool and continue with others
- D) Other (please describe)

**Why recommended:** `model_tools.py` already has `tool_step()` that handles errors, and Gemini can respond to tool errors intelligently. This matches how `tool_reply()` supports errors.

[Answer]: A

## Question 6: Multiple tool calls in one AI response
If the model requests multiple tools in one turn (e.g., search handbook AND get claims), should we:
- A) Call all requested tools, return all results together - **Recommended**: efficient, the model chose them
- B) Call only the first tool
- C) Call them one at a time with separate AI calls
- D) Other (please describe)

**Why recommended:** Gemini can request multiple tools in one response. The `call_model` and `tool_reply` functions already support lists of tool calls, so we should handle them all at once.

[Answer]: A

---

## Assumptions

1. **Staff ID pattern**: Employee IDs follow the format in `employees.csv`: letter E (case-insensitive) followed by exactly 3 digits (E012, e017, etc.). No other patterns are considered staff IDs.

2. **Refusal is immediate**: The guard runs before any AI call, as `handler.py` already enforces. The refusal message goes straight back to the user with no processing.

3. **LangGraph version**: Using LangGraph 1.2.16 as pinned. The StateGraph API in this version uses `add_node()`, `add_edge()`, and conditional edges via `add_conditional_edges()`.

4. **Model and tools**: We call only the provided `call_model()` and `call_tool()` from `model_tools.py`. We don't create our own Gemini client or MCP connections.

5. **Steps order**: The steps list must reflect the actual execution order: AI call 1, tool call(s), AI call 2, tool call(s), etc., until the final AI response or the limit is reached.

6. **Return format**: The `answer()` function returns a dict with keys: `reply`, `steps`, `ai_calls`, `input_tokens`, `output_tokens`, `total_tokens`, and `tool_results`, matching what `handler.handle()` expects.
