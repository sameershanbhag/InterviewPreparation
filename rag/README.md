# RAG: From Basics to Production

Read in order: each chapter builds on the one before it. Each chapter starts with a one-page core (concept, example, diagram, interview line), then a **Going deeper** section: failure modes and fixes, interviewer follow-ups with strong answers, numbers and defaults, and production gotchas.

**Acronyms:** full forms of every acronym (HNSW, BM25, RRF, ...) are in the [Glossary](../glossary.md).

## Part 1: Foundations <small>· What RAG is and how documents get prepared</small>

1. [RAG in One Page](01-rag-in-one-page.md)
2. [Extraction and Chunking](02-extraction-and-chunking.md)
3. [Embeddings and Vector Databases](03-embeddings-and-vector-dbs.md)

## Part 2: Business Documents <small>· Tables, spreadsheets, charts, slides and scans</small>

4. [Tables and Spreadsheets in RAG](04-tables-and-spreadsheets.md)
5. [Charts, Images, Slides and Scans (Multimodal RAG)](05-charts-images-slides-scans.md)

## Part 3: Finding the Right Chunks <small>· How search actually works under the hood</small>

6. [IVF: Clustering Index ("the Supermarket")](06-ivf-clustering.md)
7. [HNSW: Graph Index ("Flight → Train → Taxi")](07-hnsw-graph-index.md)
8. [BM25 and the Inverted Index](08-bm25-keyword-search.md)
9. [Hybrid Search + Reciprocal Rank Fusion](09-hybrid-search-rrf.md)

## Part 4: Making Retrieval Smarter <small>· Better questions in, better ranking out</small>

10. [Query-side Techniques](10-query-techniques.md)
11. [Bi-encoder vs Cross-encoder (the Retrieval Accuracy Gap)](11-bi-encoder-vs-cross-encoder.md)
12. [Reranking](12-reranking.md)
13. [ColBERT: Late Interaction](13-colbert-late-interaction.md)

## Part 5: Generating the Answer <small>· Turning chunks into a grounded, cited answer</small>

14. [Prompt Assembly (after retrieval)](14-prompt-assembly.md)

## Part 6: Measuring Quality <small>· Knowing whether it works</small>

15. [RAG Evaluation](15-rag-evaluation.md)

## Part 7: Production and the Interview <small>· Putting it all together</small>

16. ["Design a Production RAG System": The Answer](16-design-a-production-rag.md)
17. [What Most Candidates Miss (gaps from your chat)](17-what-most-candidates-miss.md)
18. [Your Pipeline: What to Fix](18-your-pipeline-fixes.md)

## Part 8: Beyond Vectors <small>· Where retrieval is heading</small>

19. [PageIndex: Vectorless, Reasoning-based RAG](19-pageindex-vectorless-rag.md)
