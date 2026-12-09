# Execution Plan - Module 2

## Files to Change

### 1. build_index.py
**Function:** `split_into_rules(text)` (line ~60)

**Current state:** Raises `NotImplementedError`

**Changes:**
- Use `RULE_ID_PATTERN.finditer()` to find all rule headings with their positions
- For each match, extract rule_id (group 1) and title (group 2)
- Extract text from end of heading to start of next heading (or end of file)
- Strip trailing whitespace from text
- Build full_content as `f"{rule_id} {title}\n\n{text}"`
- Return list of dicts with keys: rule_id, title, text, full_content

**Why:** This parses the handbook into individual searchable passages, one per rule, which will be embedded and stored in ChromaDB.

### 2. handbook_search.py
**Function:** `search(question)` (line ~50)

**Current state:** Raises `NotImplementedError`

**Changes:**
- Call `embed_question(question)` to get query vector
- Call `open_collection()` to get ChromaDB collection
- Call `collection.query(query_embeddings=[vector], n_results=TOP_K)`
- Extract results: ids, distances, metadatas
- For each result, build dict with rule_id, title, text, source from metadata
- Calculate score as `max(0.0, min(1.0, 1.0 - distance))` (clamped)
- Return list of passage dicts

**Why:** This performs semantic search using the same embedding model and returns ranked results with similarity scores.

**Function:** `found_rule_ids(reply, passages)` (line ~65)

**Current state:** Raises `NotImplementedError`

**Changes:**
- Create set of rule IDs from passages: `found_ids = {p["rule_id"] for p in passages}`
- Use `RULE_ID.findall(reply)` to extract all IDs mentioned in reply
- Filter to keep only IDs in `found_ids`, preserving order
- Remove duplicates while preserving first occurrence
- Return filtered list

**Why:** This prevents hallucinated rule IDs from appearing as sources by filtering against the actual search results.

## Tests to Write

No new test files needed. The locked test file `tests/test_module2.py` already contains 6 tests covering:
- Rule parsing (2 tests)
- Search ranking and scoring (2 tests)
- Citation filtering (2 tests)

If time permits, I could add an extra test file for edge cases, but it's not required for module completion.

## What We Will NOT Do

- ❌ Change `handler.py` - it already orchestrates search and uses our functions correctly
- ❌ Change the given helpers: `open_collection()`, `embed_question()`, embedding logic, download logic
- ❌ Modify `tests/test_module2.py` - it's locked
- ❌ Add new dependencies - chromadb 1.5.9 is already pinned
- ❌ Build a UI for browsing rules - out of scope for this module
- ❌ Add ranking adjustments (boosting, filters) - simple cosine similarity is sufficient
- ❌ Implement caching - not needed for this module's requirements

## Execution Order

1. Implement `split_into_rules()` in build_index.py
2. Run parsing tests to verify rule splitting works
3. Implement `search()` in handbook_search.py  
4. Implement `found_rule_ids()` in handbook_search.py
5. Run all unit tests in test_module2.py
6. Build the index with `uv run build_index.py`
7. Test end-to-end with `uv run ask.py` commands
8. Run `uv run check.py` for code quality

This order ensures each piece works before building on it: parse → search → filter → integrate.
