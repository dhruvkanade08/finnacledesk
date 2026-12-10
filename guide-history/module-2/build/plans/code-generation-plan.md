# Code Generation Plan - Module 2

## Step 1: Implement split_into_rules() in build_index.py
- [x] Use `RULE_ID_PATTERN.finditer(text)` to find all rule heading matches
- [x] Convert matches to list to access positions: `matches = list(RULE_ID_PATTERN.finditer(text))`
- [x] Loop through matches with index to get current and next positions
- [x] For each match: extract rule_id from group(1), title from group(2)
- [x] Extract text from match.end() to next match.start() (or end of text for last rule)
- [x] Strip trailing whitespace: `text_content = text[start:end].strip()`
- [x] Build full_content: `f"{rule_id} {title}\n\n{text_content}"`
- [x] Append dict with rule_id, title, text (as text_content), full_content
- [x] Return the list of rule dicts

**Why this works:** The regex finds exact heading positions. By iterating with indices, we know where each rule's text starts (after its heading) and ends (at the next heading or EOF). The strip() removes trailing blank lines per our requirements.

## Step 2: Run parsing tests
- [x] Run `uv run pytest tests/test_module2.py::test_the_handbook_splits_into_its_12_rules -v`
- [x] Run `uv run pytest tests/test_module2.py::test_each_rule_has_its_id_title_and_text -v`
- [x] Verify both pass before proceeding

**Why test now:** Confirms parsing works before we build search on top of it.

## Step 3: Implement search() in handbook_search.py
- [x] Call `query_embedding = embed_question(question)` to get the question vector
- [x] Call `collection = open_collection()` to get the ChromaDB collection
- [x] Query: `results = collection.query(query_embeddings=[query_embedding], n_results=TOP_K)`
- [x] Extract results.ids[0], results.distances[0], results.metadatas[0] (ChromaDB returns lists of lists)
- [x] Loop through results using zip(ids, distances, metadatas)
- [x] For each result, calculate score: `score = max(0.0, min(1.0, 1.0 - distance))`
- [x] Build passage dict: rule_id, title, text, source from metadata, plus score
- [x] Return list of passage dicts

**Why this works:** ChromaDB's query returns the closest vectors using cosine distance. Converting distance to similarity (1 - distance) gives higher scores for better matches. Clamping handles floating point edge cases.

## Step 4: Implement found_rule_ids() in handbook_search.py
- [x] Create set of found IDs: `found_ids = {p["rule_id"] for p in passages}`
- [x] Find all rule IDs in reply: `mentioned_ids = RULE_ID.findall(reply)`
- [x] Create result list to maintain order
- [x] Loop through mentioned_ids
- [x] For each ID, if it's in found_ids and not already in result, append it
- [x] Return result list

**Why this works:** We preserve the order IDs appear in the reply (what the user reads) but filter out made-up IDs. Using a list for result and checking membership prevents duplicates while keeping first mention order.

## Step 5: Run search and filtering tests
- [x] Run `uv run pytest tests/test_module2.py::test_the_closest_rule_comes_first -v`
- [x] Run `uv run pytest tests/test_module2.py::test_passages_are_best_first_with_all_their_fields -v`
- [x] Run `uv run pytest tests/test_module2.py::test_only_rule_ids_the_search_found_are_kept -v`
- [x] Run `uv run pytest tests/test_module2.py::test_a_made_up_rule_is_never_shown_as_a_source -v`
- [x] Verify all pass

**Why test now:** Confirms search ranking and citation filtering work correctly with the fake index.

## Step 6: Run all unit tests together
- [x] Run `uv run pytest tests/test_module2.py -v` (all tests except live)
- [x] Verify all 6 tests pass
- [x] Check the output for the summary line showing "6 passed"

**Why test now:** Final verification that all three functions work together.

## Step 7: Build the handbook index
- [x] Run `uv run build_index.py`
- [x] Watch for download/fallback message
- [x] Watch for embedding progress (12 passages)
- [x] Verify it ends with "Rules indexed: 12"
- [x] Check that `chroma_data/` directory now exists

**Why do this:** Creates the real index needed for end-to-end testing with actual handbook data.

## Step 8: Test with real questions
- [x] Run `uv run ask.py "What is my meal limit?" --as E012`
- [x] Verify the reply cites FIN-001
- [x] Check that citations list shows FIN-001 (and possibly other meal-related rules)
- [x] Run `uv run ask.py "What does rule FIN-099 say?" --as E012`
- [x] Verify no citation appears for FIN-099
- [x] The reply should say the rule doesn't exist or similar

**Why test these:** These are the success criteria that prove RAG works and hallucinated sources are blocked.

## Step 9: Run code quality checks
- [x] Run `uv run check.py`
- [x] Verify every line shows PASS
- [x] Fix any linting issues if they appear

**Why do this:** Ensures code meets project style standards (ruff linting).

## Step 10: Final verification
- [x] Review all three functions for clarity and comments
- [x] Confirm no changes to protected files (handler.py, tests, etc.)
- [x] Confirm no API keys in code
- [x] Run complete test suite one more time: `uv run pytest tests/test_module2.py`

**Why do this:** Final safety check before declaring the module complete.
