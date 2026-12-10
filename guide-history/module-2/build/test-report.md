# Test Report - Module 2

**Date:** 2026-12-09T11:12:53Z

## Unit Tests

**Command:** `uv run pytest tests/test_module2.py -v`

**Result:** All tests passed

```
========================= 6 passed, 1 skipped in 0.37s =========================
```

**Details:**
- ✓ test_the_handbook_splits_into_its_12_rules
- ✓ test_each_rule_has_its_id_title_and_text
- ✓ test_the_closest_rule_comes_first
- ✓ test_passages_are_best_first_with_all_their_fields
- ✓ test_only_rule_ids_the_search_found_are_kept
- ✓ test_a_made_up_rule_is_never_shown_as_a_source
- ⊘ test_live_the_meal_question_finds_fin_001 (skipped - requires RUN_LIVE=1)

## Index Building

**Command:** `uv run build_index.py`

**Result:** Index built successfully

```
✓ Index building complete!
  - Handbook: handbook/finance-policy.md
  - Index: chroma_data/
  - Rules indexed: 12
```

## End-to-End Tests

### Test 1: Valid rule question

**Command:** `uv run ask.py "What is my meal limit?" --as E012`

**Result:** ✓ Success

**Reply excerpt:** "Your meal limit depends on your grade... Grade 1: ₹1,500..."

**Citations:** FIN-001 (Meals) with score 0.71 and confidence level "verified"

**Verification:** The reply cites FIN-001 and FIN-001 appears in the citations list as expected.

### Test 2: Made-up rule question

**Command:** `uv run ask.py "What does rule FIN-099 say?" --as E012`

**Result:** ✓ Success (hallucination blocked)

**Reply:** "The provided handbook passages do not contain a rule with the ID FIN-099. If you have questions about this, please ask the Finance team."

**Citations:** None

**Confidence:** "unsure" with note "The answer cites no handbook rule."

**Verification:** No citation for FIN-099 appears. The made-up rule ID was successfully filtered out.

## Code Quality

**Command:** `uv run check.py`

**Result:** All checks passed

```
Results: 8/8 checks passed
✓ All checks passed! FinnacleDesk is ready to use.
```

**Checks:**
- ✓ All .env settings have values
- ✓ GET / returns the chat page
- ✓ GET /api/employees returns staff list
- ✓ POST /api/chat returns reply, steps, usage
- ✓ Gemini answers test question
- ✓ LangSmith tracing is configured
- ✓ handle() returns a reply
- ✓ Handbook index exists

## Summary

All requirements met:
1. ✓ Handbook splits into 12 rules with correct structure
2. ✓ Search returns passages ranked by similarity with scores 0-1
3. ✓ Only real rule IDs appear as citations, made-up IDs filtered out
4. ✓ Build index completes successfully
5. ✓ End-to-end queries work correctly
6. ✓ Code quality checks pass
