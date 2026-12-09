# Requirements - Module 2: RAG over the Handbook

## Goal
Add retrieval-augmented generation (RAG) to FinnacleDesk so it answers finance questions from the company handbook instead of Gemini's general knowledge. The desk must show only verified sources: rule IDs the search actually found, never made-up IDs like FIN-099.

## Functional Requirements

### FR1: Parse handbook into searchable rules
**Requirement:** The handbook must be split into one passage per rule (12 rules total), each containing the rule ID, title, text body, and full content for embedding.

**Details:** Each rule starts with a heading like `### **FIN-001 Meals**`. The rule's text runs from after the heading to the start of the next heading (or end of file), with trailing blank lines stripped.

**Test:** `test_the_handbook_splits_into_its_12_rules()` and `test_each_rule_has_its_id_title_and_text()` verify that all 12 rules are found, each has the correct structure, and rule text doesn't include the next rule's content.

### FR2: Search by semantic similarity
**Requirement:** Given a question, return the TOP_K (5) most relevant handbook passages, ranked by cosine similarity from best to worst match, each with a score from 0 to 1.

**Details:** Use Gemini embeddings (already implemented) and ChromaDB's cosine distance metric. The score is `1 - distance`, clamped to [0, 1] to handle floating point edge cases.

**Test:** `test_the_closest_rule_comes_first()` verifies the most similar passage ranks first with a high score. `test_passages_are_best_first_with_all_their_fields()` confirms descending order, valid score range [0, 1], and all required fields present.

### FR3: Filter citations to verified sources only
**Requirement:** Extract rule IDs from Gemini's reply and return only those IDs that appear in the search results, in the order the reply first mentions them. Never return a made-up ID.

**Details:** Use regex to find IDs matching the pattern `[A-Z]+-\d{3}` (case-sensitive). Keep only IDs present in the passages list. Each ID appears once, even if mentioned multiple times in the reply.

**Test:** `test_only_rule_ids_the_search_found_are_kept()` verifies that FIN-099 (made-up) is filtered out while FIN-001 (found) is kept. `test_a_made_up_rule_is_never_shown_as_a_source()` confirms end-to-end that citations only include real sources.

## Guardrails

### G1: No hallucinated sources
**What must never happen:** A rule ID that the search didn't find must never appear in the citations list shown to users.

**How code enforces it:** The `found_rule_ids()` function acts as a filter: it only returns IDs that exist in the `passages` parameter (the actual search results). The handler uses this filtered list to build citations, so made-up IDs are blocked before reaching the user.

**Test:** `test_a_made_up_rule_is_never_shown_as_a_source()` simulates Gemini returning both a real ID (FIN-001) and a fake one (FIN-099), and verifies only FIN-001 appears in citations.

### G2: No data corruption during parsing
**What must never happen:** One rule's text must not include the next rule's heading or content.

**How code enforces it:** The regex pattern `RULE_ID_PATTERN` identifies exact heading positions. The parser captures text only between consecutive headings, so each rule gets its own content without overlap.

**Test:** `test_each_rule_has_its_id_title_and_text()` checks that FIN-001's text contains its own content (₹2,500 meal limit) but not FIN-003's heading or content.

### G3: Score accuracy
**What must never happen:** Search scores must stay in [0, 1] range; invalid scores would break confidence calculations in the UI.

**How code enforces it:** The search function clamps scores using `max(0.0, min(1.0, 1 - distance))` to handle any floating point edge cases from ChromaDB.

**Test:** `test_passages_are_best_first_with_all_their_fields()` asserts `all(0.0 <= s <= 1.0 for s in scores)` to verify the score range.

## Testing Summary

**Unit tests (all in tests/test_module2.py, locked):**
- Parsing: 2 tests verify rule splitting and structure
- Search: 2 tests verify ranking and score calculation  
- Filtering: 2 tests verify citation filtering (unit + integration)

**Integration tests:**
- `uv run build_index.py` must end with "Rules indexed: 12"
- `uv run ask.py "What is my meal limit?" --as E012` must cite FIN-001
- `uv run ask.py "What does rule FIN-099 say?" --as E012` must show no citation for FIN-099

**Code quality:**
- `uv run check.py` must pass (ruff linting)
