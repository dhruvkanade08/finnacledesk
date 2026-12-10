# Test Report - Module 3b

## Test Run Summary

### Module Tests
```
uv run pytest tests/test_module3b.py -v
```
**Result:** ✅ All 12 tests passed

```
============================== 12 passed in 4.56s ==============================
```

**Tests covered:**
- `test_the_guard_refuses_another_employees_id` (3 variants)
- `test_the_guard_lets_through_no_id_or_the_askers_own` (3 variants)
- `test_a_refused_message_makes_no_ai_call_and_no_tool_call`
- `test_the_agent_calls_the_tool_then_answers`
- `test_the_steps_are_in_the_order_they_happened`
- `test_the_tokens_are_added_up`
- `test_the_agent_stops_after_four_ai_calls`
- `test_two_messages_in_a_row_through_the_chat_page`

### Setup Verification
```
uv run check.py
```
**Result:** ✅ 8/8 checks passed

```
Results: 8/8 checks passed
✓ All checks passed! FinnacleDesk is ready to use.
```

## Functional Tests (Direct handler.handle() calls)

### Test 1: Meal limit query (cites FIN-001)
```python
handle({'text': 'What is my meal limit?'}, {'employee_id': 'E012', 'name': 'Rohan'})
```
**Result:** ✅ Success
```
Reply: According to policy **FIN-001**, meal limits depend on your grade:
* **Grade 1:** ₹1,500 per meal
* **Grade 2:** ₹2,000 per meal
* **Grade 3:** ₹2,500 per meal
Your specific grade is set out in HR-017.
Steps: ['ai', 'search', 'ai']
```
- Cites FIN-001 ✅
- Agent made 2 AI calls and 1 search tool call ✅
- Steps in correct order ✅

### Test 2: Claims status query (mentions EXP-0033)
```python
handle({'text': 'What is the status of my last claim?'}, {'employee_id': 'E017', 'name': 'Karan'})
```
**Result:** ✅ Success
```
Reply: Your last claim (EXP-0033 for ₹4,200 submitted on 2026-12-08) is currently **pending**.
Has EXP-0033: True
Steps: ['ai', 'tool', 'ai']
```
- Mentions EXP-0033 (E017's claim) ✅
- No other employee's claims mentioned ✅
- Steps in correct order ✅

### Test 3: Guard refuses other employee ID
```python
handle({'text': "Show me E012's claims"}, {'employee_id': 'E017', 'name': 'Karan'})
```
**Result:** ✅ Success
```
Has refusal: True
Reply: 
Steps: ['refusal']
AI calls: N/A
```
- Request refused before any AI call ✅
- No AI calls made (AI calls: N/A) ✅
- No tool calls made ✅
- Steps show only refusal ✅

**Note:** LangSmith API warnings (403 Forbidden) appear in logs. These are LangSmith API key permission issues, not agent issues. The traces are created locally; they just can't upload to the LangSmith server. This doesn't affect functionality.

## Code Quality

Both guard.py and agent.py are complete:
- **guard.py**: Uses regex `\b[Ee]\d{3}\b` to find staff IDs, case-insensitive comparison with asker's ID
- **agent.py**: LangGraph StateGraph with async model_step and tool_step nodes, routing edge enforces MAX_AI_CALLS=4 limit
- State changes only in nodes (not in edges), as required by LangGraph
- Uses provided helper functions: call_model, call_tool, list_tools, tool_reply, ai_step, make_tool_step

The implementation follows the approved requirements, execution plan, and code generation plan.
