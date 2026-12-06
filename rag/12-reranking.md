# 12. Reranking

<p class="crumb">RAG: From Basics to Production · Part 4: Making Retrieval Smarter · Chapter 12 of 19 · <a href="README.md">Index</a></p>

<!-- terms -->
> **Terms you'll meet in this chapter**
>
> **New here:** Reranking.
>
> **Recap from earlier chapters:** [Fine-tuning](01-rag-in-one-page.md) (ch. 1) · [Chunk / chunking](02-extraction-and-chunking.md) (ch. 2) · [Hybrid search](09-hybrid-search-rrf.md) (ch. 9) · [RRF (Reciprocal Rank Fusion)](09-hybrid-search-rrf.md) (ch. 9) · [Query rewriting](10-query-techniques.md) (ch. 10) · [Multi-query / RAG fusion](10-query-techniques.md) (ch. 10) · [Bi-encoder](11-bi-encoder-vs-cross-encoder.md) (ch. 11) · [Cross-encoder](11-bi-encoder-vs-cross-encoder.md) (ch. 11)
>
> **Used here before its own chapter (quick explainer):**
> - **ColBERT (Contextualized Late interaction over BERT)**, explained fully in [ch. 13](13-colbert-late-interaction.md): one vector per token; each query word finds its best-matching document word and the scores are summed.
> - **Recall@k**, explained fully in [ch. 15](15-rag-evaluation.md): out of all test questions, the share where at least one correct chunk appears in the top k results ("@k" = "looking at the top k"). Example: 100 questions, the right chunk is in the top 5 for 82 of them → Recall@5 = 0.82. It matters because the LLM can only use what you retrieve. Also called hit rate@k.
> - **MRR (Mean Reciprocal Rank)**, explained fully in [ch. 15](15-rag-evaluation.md): for each question take 1 / (rank of the first correct result), then average. Example: ranks 1, 3, not found → (1 + 0.33 + 0) / 3 = 0.44. Rewards putting the right chunk at the very top.
> - **Golden set**, explained fully in [ch. 15](15-rag-evaluation.md): a fixed set of test questions with known correct sources/answers, used to score every change.
> - **QPS (Queries Per Second)** ([AI System Design ch. 1](../ai-system-design/01-ai-system-design-framework.md)): how many requests arrive per second. Example: 4.3M requests a day ≈ 50 QPS on average; peaks are often 2-3× that.
<!-- /terms -->



**Concept.** After fusion, a **cross-encoder** reads (original question, chunk) *together* and re-scores. Retrieve ~50, rerank, keep the top ~5.

**Where it sits:** rewrites → hybrid retrieve each → RRF (Reciprocal Rank Fusion) → **rerank against the ORIGINAL question** → top 5 → LLM (Large Language Model).

**Why fusion isn't enough (the key insight)**
- Fusion is a **popularity vote**; nobody read the chunk next to the question.
- Your rewrites are variations on one theme, so they make **correlated errors**. A right-topic, wrong-specifics chunk shows up in all of them and gets promoted.
- Multi-query improves **recall** (right chunk in the pool). Reranking improves **precision** (right chunk at the top).

**Simple test.** Take 10 known questions. If the right chunk is usually in your top 5 but at #4-5, a reranker fixes it.

**Options:** Cohere Rerank (API), BGE-reranker / Jina / mxbai (self-hosted).

> **Say it:** "Fusion widens recall; a cross-encoder reranker against the original question fixes precision. It's usually the highest-ROI addition."



<!-- deep -->

## Going deeper

### Numbers and defaults
| Setting | Typical |
|---|---|
| Candidates into reranker | 30-100 |
| Kept after rerank | 3-8 |
| Latency (GPU, batched) | 50-200 ms for 50 pairs |
| Max input | Usually 512 tokens per (query + chunk) pair; longer chunks get truncated |

### Failure modes and fixes
| Failure | Fix |
|---|---|
| Long chunks truncated, so the answer at the end is never seen | Smaller chunks for reranking, or a long-context reranker; rerank child chunks and send parents |
| Reranker becomes the latency bottleneck | Fewer candidates, a smaller model, GPU batching, cache by (query, chunk) |
| All reranked scores are low | The right chunk wasn't retrieved. Fix recall upstream; or **abstain** ("I couldn't find this") |
| Domain mismatch (legal/medical) | Fine-tune the reranker on domain pairs, or use an LLM reranker |
| Duplicates fill the top 5 | Dedup or MMR (Maximal Marginal Relevance) after reranking for diversity |

### Reranker scores as a signal
Reranker scores are more meaningful than vector similarity, so you can:
- **Threshold:** drop chunks below a score (avoid feeding junk to the LLM).
- **Abstain:** if the top score is low, say "I don't have that information" or escalate.
- **Adaptive k:** send 2 chunks when one is clearly best, 8 when many are relevant.

### LLM as a reranker
Ask an LLM to score or order candidates (pointwise, pairwise or listwise). Strongest quality, highest cost and latency. Good for low-QPS, high-stakes use, or to generate training labels for a cheaper cross-encoder.

### Interviewer follow-ups
- **"Rerank against the original query or the rewrite?"** The standalone rewrite if the original is a follow-up like "what about annual?"; otherwise the user's original wording. Either way, not one of the multi-query variants.
- **"How do you show the reranker helps?"** Golden set: MRR (Mean Reciprocal Rank) and Recall@5 before and after. The typical result is the right chunk moving from position 4-10 up to 1-2.

### Terms explained

**MMR (Maximal Marginal Relevance).**
*How:* pick results one at a time. Each pick maximises `λ × relevance − (1 − λ) × similarity to results already picked`.
*Example:* top 5 by relevance are 4 near-identical copies of the same FAQ + 1 other. MMR picks the best FAQ copy, then prefers different content for the remaining slots.
*Pros:* diversity, less redundancy. *Cons:* may drop a second, genuinely useful near-duplicate.

**LLM reranking modes.**
- *Pointwise:* ask the LLM "Score 0-10 how well this passage answers the question" for each passage separately. Simple, parallel, scores can be inconsistent.
- *Pairwise:* "Which of these two passages better answers the question?" More reliable, many calls.
- *Listwise:* give the LLM 20 passages and ask for them in ranked order (e.g. RankGPT). Best quality, long prompt, position bias; use sliding windows for long lists.

**Score threshold.** A cutoff (e.g. reranker score < 0.3) below which chunks are dropped. Tune it on the golden set: too high and you drop answers, too low and junk gets through.

<p class="nav">← Previous: <a href="11-bi-encoder-vs-cross-encoder.md">11. Bi-encoder vs Cross-encoder (the Retrieval Accuracy Gap)</a> &nbsp;|&nbsp; Next: <a href="13-colbert-late-interaction.md">13. ColBERT: Late Interaction</a> →</p>
