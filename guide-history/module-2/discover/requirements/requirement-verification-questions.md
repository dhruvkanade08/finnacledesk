# Requirement Verification Questions - Module 2

## Question 1: Rule text boundaries
When parsing rules from the handbook, should the text of a rule include any blank lines that appear before the next rule's heading?

**Options:**
A. Include trailing blank lines (keep everything until the next heading starts)
B. Strip trailing blank lines (trim whitespace from the end of each rule's text) [RECOMMENDED]
C. Preserve exact spacing as-is
D. Other (please describe)

**Recommendation:** B - Strip trailing blank lines. This gives cleaner passages for embedding and display, and the tests check content presence, not exact whitespace.

[Answer]: B

---

## Question 2: Score clamping
Chroma returns cosine distances. Should we clamp the score (1 - distance) if it somehow falls outside [0, 1]?

**Options:**
A. Clamp to [0, 1] using max(0, min(1, score)) [RECOMMENDED]
B. Trust Chroma always returns valid distances in [0, 1]
C. Raise an error if score is out of range
D. Other (please describe)

**Recommendation:** A - Clamp to [0, 1]. This is defensive coding that handles edge cases (floating point rounding) without breaking the system.

[Answer]: A

---

## Question 3: Rule ID matching in reply
When finding rule IDs mentioned in Gemini's reply, should we match them case-insensitively?

**Options:**
A. Case-sensitive only (FIN-001 matches, fin-001 does not) [RECOMMENDED]
B. Case-insensitive (fin-001, Fin-001, FIN-001 all match)
C. Normalize to uppercase before matching
D. Other (please describe)

**Recommendation:** A - Case-sensitive. The handbook uses uppercase IDs (FIN-001), the RULE_ID pattern matches uppercase, and Gemini should return uppercase IDs. Simpler and matches the actual format.

[Answer]: A

---

## Question 4: Duplicate rule IDs in reply
If Gemini mentions the same rule ID multiple times in its reply (e.g., "FIN-001... see also FIN-003 and FIN-001 again"), should we include it once or preserve order of first mention?

**Options:**
A. Each ID appears once, in the order it first appears in the reply [RECOMMENDED]
B. Include each ID every time it appears (duplicates allowed)
C. Sort IDs by their position in passages (search relevance)
D. Other (please describe)

**Recommendation:** A - Each ID once, in order of first mention. This matches the docstring "in the order the reply first names them" and prevents duplicate citations in the UI.

[Answer]: A

---

## Question 5: Empty search results
If the search finds no passages (empty index or collection error), should the handler show an error or fall back to general Gemini?

**Options:**
A. Fall back to general Gemini without handbook context (current behavior in handler.py) [RECOMMENDED]
B. Return an error message to the user
C. Return a message saying "handbook not available, please try again"
D. Other (please describe)

**Recommendation:** A - Fall back gracefully. The handler already does this: if passages is empty, it uses the general system instruction. This provides better user experience.

[Answer]: A

---

## Assumptions

1. **The handbook format is stable:** Rules always start with `### **RULE-ID Title**` matching RULE_ID_PATTERN.

2. **ChromaDB returns at most TOP_K results:** The collection.query() with n_results=TOP_K will return at most 5 passages, possibly fewer if the index has fewer rules.

3. **Embedding dimension consistency:** Gemini's embed_content returns vectors of consistent dimension for both documents (RETRIEVAL_DOCUMENT) and queries (RETRIEVAL_QUERY).

4. **Rule IDs are unique in handbook:** Each rule ID appears exactly once as a heading in the handbook (no duplicate FIN-001 rules).

5. **Test isolation:** The locked tests use their own fake embedder and throwaway collection, so our implementation won't break them by changing any global state.

6. **Gemini reliability:** When given handbook passages, Gemini will cite rule IDs in a recognizable format (the RULE_ID pattern), not creative variations like "per rule fin 001" without the hyphen.
