# Night-before Cheat Sheet

**Framework:** Clarify → Data → Retrieval → Model → Serving → Reliability → Safety → Eval & Rollout.

**Acronyms:** full forms of every acronym (HNSW, BM25, RRF, ...) are in the [Glossary](glossary.md).

| Concept | One line |
|---|---|
| Bi vs cross-encoder | Bi = separate vectors, fast, rough; cross = reads both, precise. Retrieve 50 → rerank → 5 |
| ColBERT | A vector per token; best match per query token, summed |
| Prefix caching | Reuse KV of an identical prefix; static first, dynamic last |
| Speculative decoding | Draft guesses, big model verifies in one pass; same output, faster |
| Backpressure | Bounded queue + 429; rate-limit tokens; backoff + jitter |
| Bulkhead | Isolated pools per dependency; one failure ≠ total outage |
| CQRS | Source of truth → events → read models (vector/BM25 index) |
| Saga | Steps with undo actions; irreversible steps last |
| Prompt injection | Direct, indirect (docs/web), stored, multimodal; limit blast radius |
| Differential privacy | Noise + ε budget so no one person's data is recoverable |
| Calibration | Confidence should equal accuracy; temperature scaling |
| Conformal | Prediction sets with guaranteed coverage; big set → human |
| Canary prompts | 5% → 25% → 100% with auto-rollback |
| IVF / HNSW | Aisles (nprobe) / flight→train→taxi (M, ef_search) |
| BM25 | Frequency × rarity × length; exact tokens |
| Hybrid + RRF | Run both, fuse by **rank** Σ1/(k+rank) |
| Rerank | Fusion = recall; reranker = precision |
| Prompt | Labels, "only from context", best at edges, citations; 4-8 chunks |
| Eval | Recall@k, MRR; faithfulness, relevance; golden set |
| Tables | Keep whole as markdown; embed a summary, return the raw table; rows as sentences for lookups; SQL for math |
| Charts, slides, scans | VLM captions; one chunk per slide + notes; multimodal embeddings; ColPali page images; vision LLM answers |
| PageIndex | ToC tree + LLM navigation, page-cited; for long structured docs |

**Production RAG must-mentions:** ACLs in retrieval · tenants · incremental index · embedding versions · router · latency budget · cost · caching · fallbacks · injection via docs · golden set · canary.
