# 13. RAG Evaluation

<p class="crumb">RAG: From Basics to Production · Part 5: Measuring Quality · Chapter 13 of 17 · <a href="README.md">Index</a></p>

**Concept.** Measure **retrieval** and **generation** separately. If the right chunk isn't retrieved, no prompt fix helps.

**Simple example.** A golden set of 100 questions → correct chunk. The right chunk is in the top 5 for 82 of them, so Recall@5 = 0.82. The answers then get checked for being supported by those chunks.

| Layer | Metric |
|---|---|
| Retrieval | **Recall@k**, **MRR** (rank 1 → 1, rank 2 → 0.5…), nDCG |
| Generation | **Faithfulness** (every claim supported), **answer relevance** |
| Online | Thumbs up/down, "no answer" rate, rephrase rate, escalations |
| Tools | Ragas, TruLens, DeepEval, LLM-as-judge |

**Build the golden set:** real questions from logs or experts (200-500), bootstrapped with LLM-generated questions per chunk and human-reviewed. Rerun it on every change.

> **Say it:** "I evaluate retrieval with Recall@k and MRR and generation with faithfulness on a golden set, run on every change like CI."


<p class="nav">← Previous: <a href="12-prompt-assembly.md">12. Prompt Assembly (after retrieval)</a> &nbsp;|&nbsp; Next: <a href="14-design-a-production-rag.md">14. "Design a Production RAG System": The Answer</a> →</p>
