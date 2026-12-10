# Execution Plan - Module 3b

## Files to Change

### 1. guard.py
Fill in `refusal_for(text, asker_id)`:
- Use regex `\b[Ee]\d{3}\b` to find all staff IDs in the text
- Compare each found ID to the asker's ID (case-insensitive)
- Return `{"title": "...", "reason": "..."}` if any other employee's ID is found
- Return `None` otherwise

### 2. agent.py
Fill in `answer(session, text, asker_id)`:
- Import LangGraph: `from langgraph.graph import StateGraph, END`
- Import TypedDict for state: `from typing import TypedDict`
- Define state schema with: conversation, reply, steps, ai_calls, input_tokens, output_tokens, total_tokens, tool_results, last_model_result
- Create `model_step(state)` node: calls `call_model()`, updates conversation and counters, appends ai_step
- Create `tool_step(state)` node: calls `call_tool()` for each requested tool, updates conversation with tool_reply, appends tool_step
- Create `route_after_model(state)` edge function: routes to `tool_step` if model requested tools and ai_calls < MAX_AI_CALLS, else END
- Build graph: add both nodes, conditional edge from model to route function, edge from tool back to model
- Compile with session and asker_id in config
- Invoke with initial conversation containing the user's message
- Return dict with reply, steps, counters, and tool_results

## Tests to Write

No new test files needed. The existing `tests/test_module3b.py` already covers all scenarios:
- Guard refuses other employee IDs
- Guard allows asker's own ID or no ID
- Agent calls tools and returns answer
- Steps are in correct order
- Tokens are summed correctly
- Agent stops after 4 AI calls
- Two messages work through the chat route

## What We Will Not Do

- **No conversation memory** across messages (each message starts fresh)
- **No questions back to the user** (the agent answers or says it can't)
- **No YAML allow-list** for permitted queries (the guard checks only staff IDs)
- **No retry logic** beyond what `call_model()` already has
- **No streaming** of the response
- **No custom error messages** (we use the standard format from handler.py)

These features are in the full production build, but not in this module's scope.
