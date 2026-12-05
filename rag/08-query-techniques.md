# 8. Query-side Techniques

<p class="crumb">RAG: From Basics to Production · Part 3: Making Retrieval Smarter · Chapter 8 of 17 · <a href="README.md">Index</a></p>

**Concept.** Improve the *question* before retrieving.

| Technique | Simple example | Use when |
|---|---|---|
| **Query rewriting** | "What about the second one?" → "What's the refund policy for the Pro plan?" | Any multi-turn chat (mandatory) |
| **Multi-query / RAG fusion** | 3 phrasings, retrieve each, fuse with RRF | Vague queries; boosts **recall** |
| **Decomposition** | "Compare 2023 vs 2024 revenue" → 2 sub-questions | Multi-part questions |
| **HyDE** | LLM writes a fake answer; embed *that* (it looks more like a doc than a question does) | Short, vague queries; skip if latency matters |
| **Metadata filters** | "2024 HR policy" → filter year=2024, dept=HR | Structured metadata exists |

> **Say it:** "Rewrite follow-ups into standalone questions, use multi-query for recall on vague questions, and extract metadata filters when possible."


<p class="nav">← Previous: <a href="07-hybrid-search-rrf.md">7. Hybrid Search + Reciprocal Rank Fusion</a> &nbsp;|&nbsp; Next: <a href="09-bi-encoder-vs-cross-encoder.md">9. Bi-encoder vs Cross-encoder (the Retrieval Accuracy Gap)</a> →</p>
