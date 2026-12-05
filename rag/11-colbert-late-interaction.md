# 11. ColBERT: Late Interaction

<p class="crumb">RAG: From Basics to Production · Part 3: Making Retrieval Smarter · Chapter 11 of 17 · <a href="README.md">Index</a></p>

**Concept.** Keep **one vector per token** instead of one per document. Each query token finds its best-matching document token (MaxSim), and the scores are summed. It sits between a bi-encoder and a cross-encoder.

![](diagrams/colbert.png)

**Simple example.** Query *"EU refund window"*. A single vector can wash out "EU". With ColBERT, "EU" must separately find "Europe" in the doc, so a doc missing the EU part scores lower.

**How it works**
- "Late" = query and doc are encoded separately (doc vectors precomputed), then interact at token level at the end.
- Better fine-grained matching than single vectors, cheaper than a cross-encoder.
- Cost: storage (a 300-token chunk = 300 vectors). ColBERTv2/PLAID compress this.
- Related: ColPali does the same on page images.

> **Say it:** "If single-vector recall isn't enough and a cross-encoder is too slow, ColBERT gives token-level matching with precomputed doc vectors, at the cost of storage."


<p class="nav">← Previous: <a href="10-reranking.md">10. Reranking</a> &nbsp;|&nbsp; Next: <a href="12-prompt-assembly.md">12. Prompt Assembly (after retrieval)</a> →</p>
