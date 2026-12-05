# RAG: From Basics to Production

Read in order: each chapter builds on the one before it. Each chapter starts with a one-page core (concept, example, diagram, interview line), then a **Going deeper** section: failure modes and fixes, interviewer follow-ups with strong answers, numbers and defaults, and production gotchas.

## Part 1: Foundations <small>· What RAG is and how documents get prepared</small>

1. [RAG in One Page](01-rag-in-one-page.md)
2. [Extraction and Chunking](02-extraction-and-chunking.md)
3. [Embeddings and Vector Databases](03-embeddings-and-vector-dbs.md)

## Part 2: Finding the Right Chunks <small>· How search actually works under the hood</small>

4. [IVF: Clustering Index ("the Supermarket")](04-ivf-clustering.md)
5. [HNSW: Graph Index ("Flight → Train → Taxi")](05-hnsw-graph-index.md)
6. [BM25 and the Inverted Index](06-bm25-keyword-search.md)
7. [Hybrid Search + Reciprocal Rank Fusion](07-hybrid-search-rrf.md)

## Part 3: Making Retrieval Smarter <small>· Better questions in, better ranking out</small>

8. [Query-side Techniques](08-query-techniques.md)
9. [Bi-encoder vs Cross-encoder (the Retrieval Accuracy Gap)](09-bi-encoder-vs-cross-encoder.md)
10. [Reranking](10-reranking.md)
11. [ColBERT: Late Interaction](11-colbert-late-interaction.md)

## Part 4: Generating the Answer <small>· Turning chunks into a grounded, cited answer</small>

12. [Prompt Assembly (after retrieval)](12-prompt-assembly.md)

## Part 5: Measuring Quality <small>· Knowing whether it works</small>

13. [RAG Evaluation](13-rag-evaluation.md)

## Part 6: Production and the Interview <small>· Putting it all together</small>

14. ["Design a Production RAG System": The Answer](14-design-a-production-rag.md)
15. [What Most Candidates Miss (gaps from your chat)](15-what-most-candidates-miss.md)
16. [Your Pipeline: What to Fix](16-your-pipeline-fixes.md)

## Part 7: Beyond Vectors <small>· Where retrieval is heading</small>

17. [PageIndex: Vectorless, Reasoning-based RAG](17-pageindex-vectorless-rag.md)
