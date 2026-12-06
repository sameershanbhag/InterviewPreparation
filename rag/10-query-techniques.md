# 10. Query-side Techniques

<p class="crumb">RAG: From Basics to Production · Part 4: Making Retrieval Smarter · Chapter 10 of 19 · <a href="README.md">Index</a></p>

<!-- terms -->
> **Terms you'll meet in this chapter**
>
> **New here:** Query rewriting, Multi-query / RAG fusion, HyDE (Hypothetical Document Embeddings).
>
> **Recap from earlier chapters:** [RAG (Retrieval-Augmented Generation)](01-rag-in-one-page.md) (ch. 1) · [Agentic retrieval](01-rag-in-one-page.md) (ch. 1) · [Chunk / chunking](02-extraction-and-chunking.md) (ch. 2) · [Embedding](03-embeddings-and-vector-dbs.md) (ch. 3) · [BM25 (Best Matching 25)](08-bm25-keyword-search.md) (ch. 8) · [Hybrid search](09-hybrid-search-rrf.md) (ch. 9) · [RRF (Reciprocal Rank Fusion)](09-hybrid-search-rrf.md) (ch. 9)
>
> **Used here before its own chapter (quick explainer):**
> - **Bi-encoder**, explained fully in [ch. 11](11-bi-encoder-vs-cross-encoder.md): embeds the query and the document separately, then compares vectors (fast, rough).
> - **Cross-encoder**, explained fully in [ch. 11](11-bi-encoder-vs-cross-encoder.md): reads the query and a document together and scores relevance (slow, precise).
> - **Reranking**, explained fully in [ch. 12](12-reranking.md): a second pass that re-scores the top ~50 results with a cross-encoder and keeps the best ~5.
> - **Recall@k**, explained fully in [ch. 15](15-rag-evaluation.md): out of all test questions, the share where at least one correct chunk appears in the top k results ("@k" = "looking at the top k"). Example: 100 questions, the right chunk is in the top 5 for 82 of them → Recall@5 = 0.82. It matters because the LLM can only use what you retrieve. Also called hit rate@k.
<!-- /terms -->



**Concept.** Improve the *question* before retrieving.

<!-- why -->
**HyDE = Hypothetical Document Embeddings:** you embed a **hypothetical document** (a fake answer) instead of the question.


| Technique | Simple example | Use when |
|---|---|---|
| **Query rewriting** | "What about the second one?" → "What's the refund policy for the Pro plan?" | Any multi-turn chat (mandatory) |
| **Multi-query / RAG (Retrieval-Augmented Generation) fusion** | 3 phrasings, retrieve each, fuse with RRF (Reciprocal Rank Fusion) | Vague queries; boosts **recall** |
| **Decomposition** | "Compare 2023 vs 2024 revenue" → 2 sub-questions | Multi-part questions |
| **HyDE** | LLM (Large Language Model) writes a fake answer; embed *that* (it looks more like a doc than a question does) | Short, vague queries; skip if latency matters |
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

### Each technique explained step by step

#### Multi-query retrieval / RAG fusion
1. Ask an LLM: "Write 3 different search queries for this question."
2. Run retrieval for each (ideally hybrid).
3. Fuse all the ranked lists with RRF.
4. Rerank against the original question.

*Example:* "Why is my bill higher this month?" → (a) "reasons for increased monthly charges", (b) "billing changes price increase 2026", (c) "unexpected extra fees on invoice". Each finds different relevant chunks (price change notice, add-on fees, proration).
*Pros:* better recall for vague questions. *Cons:* 1 extra LLM call + N searches; can drift off topic.

#### Query decomposition
1. Ask an LLM to break the question into independent sub-questions.
2. Retrieve (and optionally answer) each separately.
3. Give the LLM all sub-answers or chunks to compose the final answer.

*Example:* "Compare the refund policies of the Basic and Pro plans" → "What is the Basic plan refund policy?" + "What is the Pro plan refund policy?"
*Pros:* each sub-question retrieves cleanly. *Cons:* more calls; sub-questions that depend on each other need sequential (multi-hop) handling: "Who manages the team that owns service X, and what's their escalation policy?" needs the first answer before the second search.

#### HyDE (Hypothetical Document Embeddings)
1. Ask an LLM to write a short, plausible *answer* to the question (it may be wrong).
2. Embed that fake answer instead of (or as well as) the question.
3. Search with that vector.

*Example:* "How long do refunds take?" → fake answer: "Refunds are processed within 5-7 business days after approval and appear on the original payment method." This looks like a policy paragraph, so it lands near the real policy chunk.
*Pros:* bridges the question-vs-document wording gap. *Cons:* extra LLM call; if the fake answer is about the wrong thing, it steers search wrong.

#### Metadata filter extraction (self-query)
1. Give the LLM the list of filterable fields (year, department, doc_type, product).
2. Ask it to output a structured query: search text + filters.
3. Run the search with those filters.

*Example:* "What did the 2024 HR handbook say about remote work?" → `{query: "remote work policy", filters: {year: 2024, department: "HR", doc_type: "handbook"}}`
*Pros:* precise, removes irrelevant years/departments. *Cons:* a wrong filter silently returns nothing relevant, so fall back to unfiltered search when results are empty.

#### Step-back prompting (bonus)
Ask a more general version of the question first. "Why did my Pro-plan job fail with error 5041 on Tuesday?" → step back: "What does error 5041 mean?" Retrieve for both.

<p class="nav">← Previous: <a href="09-hybrid-search-rrf.md">9. Hybrid Search + Reciprocal Rank Fusion</a> &nbsp;|&nbsp; Next: <a href="11-bi-encoder-vs-cross-encoder.md">11. Bi-encoder vs Cross-encoder (the Retrieval Accuracy Gap)</a> →</p>
