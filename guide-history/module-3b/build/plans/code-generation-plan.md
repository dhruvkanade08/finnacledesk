# Code Generation Plan - Module 3b

## guard.py

- [x] Import `re` module for regular expressions
- [x] Write `refusal_for(text, asker_id)` function:
  - [x] Use regex pattern `r'\b[Ee]\d{3}\b'` to find all staff IDs in text
  - [x] Extract all matches into a list
  - [x] Normalize asker_id to uppercase for comparison
  - [x] Check if any found ID doesn't match the asker's ID (case-insensitive)
  - [x] If another employee's ID found, return `{"title": "Access Denied", "reason": "You can only view your own expense information."}`
  - [x] If no other IDs found, return `None`

## agent.py

### Imports and State Definition
- [x] Import LangGraph: `from langgraph.graph import StateGraph, END`
- [x] Import TypedDict: `from typing import TypedDict`
- [x] Import model_tools functions: `call_model, call_tool, list_tools, tool_reply, ai_step, tool_step`
- [x] Import `types` from google.genai for Content objects
- [x] Define `AgentState(TypedDict)` with fields:
  - [x] `conversation`: list of Content objects (the conversation with Gemini)
  - [x] `reply`: str (the final text answer from the model)
  - [x] `steps`: list (the "What I did" items)
  - [x] `ai_calls`: int (count of model calls)
  - [x] `input_tokens`: int (total input tokens)
  - [x] `output_tokens`: int (total output tokens)
  - [x] `total_tokens`: int (total tokens)
  - [x] `tool_results`: list ({"name": ..., "data": ...} for each tool)
  - [x] `last_model_result`: dict (the most recent call_model return value)

### Model Step
- [x] Write `model_step(state: AgentState) -> AgentState` function:
  - [x] Call `call_model(state["conversation"], tools)` where tools comes from list_tools
  - [x] Store result in a variable
  - [x] Increment `ai_calls` by 1
  - [x] Add input_tokens, output_tokens, total_tokens from result["usage_metadata"]
  - [x] Append `ai_step(state["ai_calls"], result)` to steps
  - [x] Append result["content"] to conversation
  - [x] Update `reply` with result["text"]
  - [x] Store result in `last_model_result` for routing decision
  - [x] Return updated state

### Tool Step
- [x] Write `tool_step(state: AgentState) -> AgentState` function:
  - [x] Get tool_calls from `state["last_model_result"]["tool_calls"]`
  - [x] For each tool call:
    - [x] Call `call_tool(session, call.name, call.args, asker_id)` (session and asker_id from config)
    - [x] Catch exceptions and store as error
    - [x] Store result or exception
    - [x] Append `tool_step(call.name, result, seconds)` to steps
    - [x] If tool is not an error, append `{"name": call.name, "data": result}` to tool_results
  - [x] Build pairs list: [(call, result_or_error), ...]
  - [x] Create tool response message with `tool_reply(pairs)`
  - [x] Append tool response to conversation
  - [x] Return updated state

### Routing Edge
- [x] Write `route_after_model(state: AgentState) -> str` function:
  - [x] Check if `state["ai_calls"] >= MAX_AI_CALLS`: return END
  - [x] Check if `state["last_model_result"]["tool_calls"]` is non-empty: return "tool_step"
  - [x] Otherwise (model gave text answer): return END

### Answer Function
- [x] Write `async answer(session, text, asker_id)` function:
  - [x] Get available tools with `await list_tools(session)`
  - [x] Define the graph building helper that creates StateGraph:
    - [x] Create `StateGraph(AgentState)`
    - [x] Add node "model_step" with model_step function
    - [x] Add node "tool_step" with tool_step function
    - [x] Add conditional edge from "model_step" to route_after_model
    - [x] Add edge from "tool_step" to "model_step"
    - [x] Set entry point to "model_step"
    - [x] Compile with config containing session and asker_id
  - [x] Build the graph
  - [x] Create initial state with:
    - [x] conversation: `[types.Content(role="user", parts=[types.Part(text=text)])]`
    - [x] reply: ""
    - [x] steps: []
    - [x] ai_calls: 0
    - [x] all token counters: 0
    - [x] tool_results: []
    - [x] last_model_result: {}
  - [x] Invoke the graph with initial state and config `{"configurable": {"session": session, "asker_id": asker_id}}`
  - [x] Extract final state from result
  - [x] Return dict with: reply, steps, ai_calls, input_tokens, output_tokens, total_tokens, tool_results

### Note on session and asker_id
LangGraph nodes can't take extra parameters beyond state. We'll pass session and asker_id through the graph's config, and access them in tool_step via the config parameter that LangGraph provides to nodes.
