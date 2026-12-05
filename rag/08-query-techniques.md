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



<!-- deep -->

## Going deeper

### Worked example: query rewriting in a conversation
```
User: What's the refund policy for the Pro plan?
Bot:  Pro plan refunds are available within 30 days...
User: And for annual billing?
```
Retrieving "And for annual billing?" returns junk. The rewriter (a small, fast model with the last few turns) produces: **"What is the refund policy for the Pro plan with annual billing?"** Retrieval now works.

Rewriter prompt essentials: include the last 3-5 turns; "rewrite the last message into a standalone search query; keep names, numbers and IDs exactly; don't answer". Use the **original** question for reranking and generation.

### Failure modes and fixes
| Failure | Example | Fix |
|---|---|---|
| Rewriter drops key details | "error 5041" becomes "login error" | Instruct to preserve IDs; keep the original query as one of the variants |
| Rewriter invents scope | Adds "in Europe" from nowhere | Low temperature; evaluate rewrites on a sample |
| Multi-query drifts off topic | Variant 3 asks a different question | Generate 2-3 variants max; rerank against the original |
| HyDE hallucination steers retrieval | Fake answer mentions wrong product | Use HyDE alongside the raw query, not instead of it |
| Added latency | Rewrite + 3 searches | Skip rewriting when there's no history; run searches in parallel; small model |

### Routing: the step most people forget
Before retrieving, classify the query:
| Query | Route |
|---|---|
| "Hi, thanks!" | No retrieval, answer directly |
| "How many tickets were opened last week?" | SQL / analytics tool |
| "What does policy X say about Y?" | RAG |
| "Compare our 3 vendor contracts on termination terms" | Decompose or agentic loop |
| "SKU-88213 stock?" | Exact lookup / BM25-heavy |

### Numbers
- Rewrite with a small model: ~100-300 ms.
- Multi-query: 2-4 variants; more adds latency with diminishing recall gain.

### Interviewer follow-ups
- **"How do you handle follow-up questions?"** Condense history + latest message into a standalone query for retrieval; pass the full conversation to the generator.
- **"How do you know rewriting helps?"** Compare Recall@k on multi-turn golden questions with and without the rewriter.
- **"When would you decompose?"** Comparisons, multi-entity, or multi-step questions ("which of our suppliers in Germany had late deliveries and what does their contract say about penalties?").

<p class="nav">← Previous: <a href="07-hybrid-search-rrf.md">7. Hybrid Search + Reciprocal Rank Fusion</a> &nbsp;|&nbsp; Next: <a href="09-bi-encoder-vs-cross-encoder.md">9. Bi-encoder vs Cross-encoder (the Retrieval Accuracy Gap)</a> →</p>
