# 15. RAG Evaluation

<p class="crumb">RAG: From Basics to Production · Part 6: Measuring Quality · Chapter 15 of 19 · <a href="README.md">Index</a></p>

<!-- terms -->
> **Terms you'll meet in this chapter**
>
> **New here:** Recall@k, MRR (Mean Reciprocal Rank), Faithfulness / groundedness, Golden set, LLM-as-judge, Precision@k, nDCG (normalized Discounted Cumulative Gain), Answer relevance.
>
> **Recap from earlier chapters:** [RAG (Retrieval-Augmented Generation)](01-rag-in-one-page.md) (ch. 1) · [Chunk / chunking](02-extraction-and-chunking.md) (ch. 2) · [Embedding](03-embeddings-and-vector-dbs.md) (ch. 3) · [Hybrid search](09-hybrid-search-rrf.md) (ch. 9) · [RRF (Reciprocal Rank Fusion)](09-hybrid-search-rrf.md) (ch. 9) · [Query rewriting](10-query-techniques.md) (ch. 10) · [Reranking](12-reranking.md) (ch. 12) · [Grounding](14-prompt-assembly.md) (ch. 14)
>
> **Used here before its own chapter (quick explainer):**
> - **Calibration** ([AI System Design ch. 10](../ai-system-design/10-calibration.md)): making a model's stated confidence match how often it is actually right.
> - **Latency percentiles (p50 / p95 / p99)** ([AI System Design ch. 1](../ai-system-design/01-ai-system-design-framework.md)): p95 = 95% of requests are faster than this value. Example: 100 requests; sort their times; the 95th one took 2.8 s → p95 = 2.8 s. Averages hide slow outliers, percentiles show what unlucky users feel.
> - **Cost per query** ([AI System Design ch. 1](../ai-system-design/01-ai-system-design-framework.md)): (input tokens × input price + output tokens × output price) for one request. Example: 4,000 in + 400 out at $3 / $15 per million tokens = $0.012 + $0.006 = $0.018.
> - **Cache hit rate** ([AI System Design ch. 2](../ai-system-design/02-prefix-caching.md)): share of requests served from a cache. Example: 700 of 1,000 requests reuse the cached prompt prefix → 70% hit rate.
> - **Coverage** ([AI System Design ch. 11](../ai-system-design/11-conformal-prediction.md)): how often the true answer is inside the predicted set. Example: target 90%; in a 500-example check the answer was in the set 452 times → 90.4% coverage.
<!-- /terms -->



**Concept.** Measure **retrieval** and **generation** separately. If the right chunk isn't retrieved, no prompt fix helps.

**Simple example.** A golden set of 100 questions → correct chunk. The right chunk is in the top 5 for 82 of them, so Recall@5 = 0.82. The answers then get checked for being supported by those chunks.

| Layer | Metric |
|---|---|
| Retrieval | **Recall@k**, **MRR** (Mean Reciprocal Rank) (rank 1 → 1, rank 2 → 0.5…), nDCG (normalized Discounted Cumulative Gain) |
| Generation | **Faithfulness** (every claim supported), **answer relevance** |
| Online | Thumbs up/down, "no answer" rate, rephrase rate, escalations |
| Tools | Ragas, TruLens, DeepEval, LLM-as-judge |

**Build the golden set:** real questions from logs or experts (200-500), bootstrapped with LLM-generated questions per chunk and human-reviewed. Rerun it on every change.

> **Say it:** "I evaluate retrieval with Recall@k and MRR and generation with faithfulness on a golden set, run on every change like CI (Continuous Integration)."



<!-- deep -->

## Going deeper

### Worked example: scoring retrieval on 5 questions

Suppose the golden set says which chunk answers each question, and your retriever returned these top-5 lists (✅ = a correct chunk):

| Question | Rank 1 | Rank 2 | Rank 3 | Rank 4 | Rank 5 | First correct at |
|---|---|---|---|---|---|---|
| Q1 | ✅ | | | | | 1 |
| Q2 | | | ✅ | | | 3 |
| Q3 | | ✅ | ✅ | | | 2 |
| Q4 | | | | | | not found |
| Q5 | | | | | ✅ | 5 |

**Recall@k ("is a right answer anywhere in the top k?")**
- Recall@1: only Q1 has a correct chunk at rank 1 → 1/5 = **0.20**
- Recall@3: Q1, Q2, Q3 → 3/5 = **0.60**
- Recall@5: Q1, Q2, Q3, Q5 → 4/5 = **0.80**
- *Why it matters:* if Recall@5 is 0.80 and you send 5 chunks to the LLM, then 20% of questions *cannot* be answered correctly, whatever the prompt. "k" is just how many results you look at; you report it at the k you actually send to the model (and at a larger k, like 50, to see if a reranker could help).
- *Same thing, other names:* hit rate@k, success@k. (Some papers define recall@k as the *fraction of all relevant chunks* found in the top k; for Q3 with 2 relevant chunks both in the top 5, that's 2/2. Say which definition you use.)

**Precision@k ("how much of the top k is useful?")**
- Q3 has 2 correct chunks in the top 5 → Precision@5 = 2/5 = 0.40; Q1 → 1/5 = 0.20; Q4 → 0.
- Average over the 5 questions: (0.2 + 0.2 + 0.4 + 0 + 0.2) / 5 = **0.20**
- *Why it matters:* low precision means the prompt is mostly irrelevant chunks: more cost, more distraction, more lost-in-the-middle.

**MRR, Mean Reciprocal Rank ("how high is the first right answer?")**
- Reciprocal ranks: Q1 = 1/1 = 1.0, Q2 = 1/3 = 0.33, Q3 = 1/2 = 0.5, Q4 = 0, Q5 = 1/5 = 0.2
- MRR = (1.0 + 0.33 + 0.5 + 0 + 0.2) / 5 = **0.41**
- *Why it matters:* recall says "it's in there somewhere"; MRR says "it's near the top". A reranker typically leaves Recall@50 unchanged but raises MRR a lot.

**nDCG@5 ("ranking quality with partial credit")**
- Each correct result earns 1 / log2(rank + 1): rank 1 → 1.0, rank 2 → 0.63, rank 3 → 0.5, rank 5 → 0.39.
- Q2: correct only at rank 3 → 0.5. The ideal ranking would put it at rank 1 (1.0). nDCG = 0.5 / 1.0 = **0.5**.
- *Why it matters:* supports graded relevance (perfect / partial / irrelevant) and multiple relevant results, so search teams use it as the main ranking metric.

**Generation metrics on one answer**
Question: "How do I apply for parental leave and by when?" Answer has 4 claims: (1) apply in the HR portal ✅ supported, (2) at least 30 days before ✅, (3) manager approves within 5 days ✅, (4) you need a doctor's note ❌ not in the context.
- **Faithfulness** = 3/4 = **0.75** → the model invented one claim.
- **Answer relevance:** it addresses both "how" and "by when" → high (e.g. 0.9 from a judge).
- **Answer correctness** (vs the reference answer) would also penalise claim 4.

### Metric definitions (precise, because interviewers check)
- **Recall@k:** fraction of questions where at least one relevant chunk is in the top k.
- **Precision@k:** fraction of the top k that are relevant.
- **MRR:** average of 1/rank of the first relevant result.
- **nDCG@k:** rewards relevant results higher up, supports graded relevance.
- **Faithfulness / groundedness:** fraction of answer claims supported by retrieved context.
- **Answer relevance:** does the answer address the question?
- **Answer correctness:** matches the reference answer (needs labels).
- **Context precision/recall (Ragas):** are retrieved chunks relevant, and do they cover what the reference answer needs?

### Building a golden set (step by step)
1. Collect real questions from search logs, support tickets, or subject-matter experts (aim for 200-500).
2. Cover the mix: simple lookups, multi-hop, comparisons, no-answer questions (to test abstention), ambiguous questions, recent-document questions.
3. Label the relevant chunk IDs and a reference answer for each.
4. Bootstrap with an LLM (Large Language Model): generate questions per chunk, then have humans review and remove trivial ones.
5. Version it; add every production failure you fix.

### LLM-as-judge: how to make it trustworthy
- Use clear rubrics (1-5 with definitions) or binary checks ("is every claim supported? yes/no").
- **Calibrate against humans:** label ~100 examples yourself; measure judge agreement before trusting it.
- Known biases: favours longer answers, its own model family, and the first option in pairwise comparisons. Swap order and average.
- Use a strong model as the judge; cheaper models for high-volume online sampling.

### Debugging a bad answer (the triage tree)
1. Was the right chunk in the corpus? No → **coverage gap** (missing doc, extraction failure).
2. Was it retrieved in the top 50? No → **retrieval** (chunking, hybrid, query rewriting).
3. Was it in the top 5 after reranking? No → **ranking** (reranker, k).
4. Was it in the prompt but the answer is wrong? → **generation** (prompt, model, conflicting docs).

### Online metrics
Thumbs up/down rate · "no answer" rate · rephrase-within-60-seconds rate (silent dissatisfaction) · citation click-through · escalations to humans · latency p50/p95 · cost per query · guardrail triggers.

### Interviewer follow-ups
- **"How do you evaluate without labels?"** Reference-free metrics (faithfulness, answer relevance) via LLM judges, plus online signals; then build labels from the failures.
- **"How do you catch regressions?"** The golden set runs in CI on every change to chunking, embeddings, k, reranker, prompt or model; block the deploy if key metrics drop.

### Terms explained

**nDCG@k (normalised Discounted Cumulative Gain).**
*How:* each result has a relevance grade (e.g. 0-3). Add up `grade / log2(position + 1)` so lower positions count less (DCG). Divide by the best possible DCG (the ideal ordering) to get a 0-1 score.
*Example:* relevant results at positions 1 and 2 score close to 1.0; the same results at positions 8 and 9 score much lower.

**MRR worked example.** Q1: first relevant at rank 1 → 1. Q2: rank 3 → 0.33. Q3: not found → 0. MRR = (1 + 0.33 + 0) / 3 = 0.44.

**LLM-as-judge.**
*How:* give a strong LLM the question, retrieved context, answer (and reference answer if you have one) with a rubric, and ask for a score plus reasoning.
*Example rubric (faithfulness):* "List each claim in the answer. For each, say SUPPORTED or NOT SUPPORTED by the context. Score = supported / total."
*Pros:* scales to thousands of examples. *Cons:* biases (length, position, self-preference) and cost; validate against human labels.

**Ragas metrics in one line each.** *Faithfulness:* claims supported by context. *Answer relevancy:* the answer addresses the question. *Context precision:* retrieved chunks are relevant, and relevant ones are ranked high. *Context recall:* retrieved chunks cover everything the reference answer needs.

<p class="nav">← Previous: <a href="14-prompt-assembly.md">14. Prompt Assembly (after retrieval)</a> &nbsp;|&nbsp; Next: <a href="16-design-a-production-rag.md">16. "Design a Production RAG System": The Answer</a> →</p>
