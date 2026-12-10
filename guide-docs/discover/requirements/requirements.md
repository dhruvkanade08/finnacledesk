# Requirements - Module 3b: Guard and Agent

## Goal
Add two functions to FinnacleDesk: a guard that refuses questions about other employees' claims before any AI call, and an agent that loops between the AI model and MCP tools to answer questions.

## Functional Requirements

### FR1: Guard refuses other employees' IDs
The `guard.refusal_for(text, asker_id)` function scans the message text for staff IDs (letter E followed by 3 digits, case-insensitive: E012, e017). If it finds any staff ID other than the asker's own, it returns `{"title": "...", "reason": "..."}` with a clear refusal message. If the message contains no staff IDs, or only the asker's own ID, it returns `None` and the message continues.

**Test**: `uv run ask.py "Show me E012's claims" --as E017` returns a refusal. The test file checks the response has a `refusal` key and no AI or tool calls in its steps.

### FR2: Asker's own ID is allowed
If the message contains the asker's own staff ID (for example E017 asking about E017), the guard returns `None` and processing continues normally.

**Test**: `test_the_guard_lets_through_no_id_or_the_askers_own` verifies that "Show me E017's claims" from E017 is not refused.

### FR3: Agent loops between model and tools
The `agent.answer(session, text, asker_id)` function implements a LangGraph StateGraph with two nodes: `model_step` calls the AI model with the conversation so far; `tool_step` calls the requested MCP tools. After the model step, a conditional edge routes to the tool step if the model requested tools, or ends if it returned a text answer. After the tool step, an edge routes back to the model step. State changes (updating conversation, counters, steps) happen only inside the nodes.

**Test**: `test_the_agent_calls_the_tool_then_answers` checks that the agent makes 2 AI calls (one to request the tool, one to answer) and calls `get_my_expense_claims` for employee E017.

### FR4: Steps are in execution order
The returned `steps` list must show each AI call and each tool call in the order they actually happened: `["ai", "tool", "ai"]` for one tool round, or `["ai", "tool", "ai", "tool", "ai"]` for two rounds.

**Test**: `test_the_steps_are_in_the_order_they_happened` checks the step kinds are `["ai", "tool", "ai"]`.

### FR5: Usage tokens are summed
The function returns `ai_calls`, `input_tokens`, `output_tokens`, and `total_tokens`, summed over all the AI calls in the conversation.

**Test**: `test_the_tokens_are_added_up` checks that two AI calls with 100 input and 20 output tokens each result in totals of 200, 40, and 240.

### FR6: Tool results are collected
The function returns `tool_results` as a list of `{"name": tool_name, "data": result}` for each tool call. This allows `handler.py` to extract citations from handbook searches.

**Test**: `test_the_agent_calls_the_tool_then_answers` checks that `tool_results` contains the claims data for E017 with claim ID EXP-0033.

## Guardrails

### GR1: Other employees' IDs refused before AI call (enforced in code)
The guard runs before `agent.answer()` in `handler.py`. A message that names another employee's ID never reaches the AI model or the MCP server. This cannot be bypassed by prompt injection because the check is in Python code, not in a prompt.

**How enforced**: The guard uses a regular expression `\b[Ee]\d{3}\b` to find staff IDs in the text. Any ID that doesn't match the asker's own (case-insensitive comparison) triggers an immediate return with `{"title": ..., "reason": ...}`.

**Test**: `test_a_refused_message_makes_no_ai_call_and_no_tool_call` verifies that a refused message results in `model.calls == 0` (the fake model is never invoked) and the steps show only `["refusal"]`.

### GR2: Agent stops after 4 AI calls (enforced in code)
The agent stops after `MAX_AI_CALLS = 4` calls to the model, even if the model keeps requesting tools. This prevents a confused or looping model from spending money on unbounded API calls.

**How enforced**: The state tracks `ai_calls`. The routing edge checks `state["ai_calls"] >= MAX_AI_CALLS` and ends the graph instead of routing to the tool step. The final `reply` may be empty if the limit is hit without a text response.

**Test**: `test_the_agent_stops_after_four_ai_calls` uses a fake model that always requests tools. It verifies `model.calls <= 4` and `result["ai_calls"] <= 4`.

## Success Criteria

1. All tests in `tests/test_module3b.py` pass, including two messages in a row through the chat route.
2. `uv run ask.py "What is my meal limit?" --as E012` cites FIN-001 in its answer.
3. `uv run ask.py "What is the status of my last claim?" --as E017` mentions only EXP-0033 (E017's claim, not anyone else's).
4. `uv run ask.py "Show me E012's claims" --as E017` is refused with no AI call and no tool call.
5. `uv run check.py` passes every line.
