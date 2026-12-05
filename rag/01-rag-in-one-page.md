# 1. RAG in One Page

<p class="crumb">RAG: From Basics to Production · Part 1: Foundations · Chapter 1 of 17 · <a href="README.md">Index</a></p>

**Concept.** A model only knows its weights plus its prompt. Instead of retraining when documents change, **retrieve** the relevant pieces at question time and **paste them into the prompt**.

![](diagrams/rag_pipeline.png)

**Two halves**
- **Offline (ingestion):** extract → chunk → embed → index (vector + BM25).
- **Online (query):** rewrite → hybrid retrieve → fuse (RRF) → rerank → assemble prompt → answer with citations.

**Default stack:** recursive or heading chunking + hybrid search + reranker. Add query rewriting for chat. Add contextual retrieval or small-to-big if evals show retrieval misses.

> **Say it:** "Offline I extract, chunk, embed and index into vector and BM25; online I rewrite, retrieve hybrid, fuse, rerank and generate a grounded, cited answer."


<p class="nav">Next: <a href="02-extraction-and-chunking.md">2. Extraction and Chunking</a> →</p>
