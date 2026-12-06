# 2. Prefix Caching

<p class="crumb">AI System Design: Patterns for Production · Part 2: Speed and Cost · Chapter 2 of 12 · <a href="README.md">Index</a></p>

<!-- terms -->
> **Terms you'll meet in this chapter**
>
> **New here:** Prefix caching, KV (Key-Value) cache, Cache hit rate.
>
> **Used here before its own chapter (quick explainer):**
> - **Speculative decoding**, explained fully in [ch. 3](03-speculative-decoding.md): a small model guesses several tokens and the big model checks them in one pass; same output, faster.
> - **RAG (Retrieval-Augmented Generation)** ([RAG book ch. 1](../rag/01-rag-in-one-page.md)): retrieval-augmented generation: fetch relevant document pieces at question time and paste them into the prompt.
> - **Semantic cache** ([RAG book ch. 16](../rag/16-design-a-production-rag.md)): reuse a stored answer when a new question is nearly identical to an old one.
<!-- /terms -->



**Concept.** When many requests start with the **same prompt prefix** (system prompt, tool definitions), compute its KV (Key-Value) cache once and reuse it, instead of re-reading those tokens every time.

<!-- why -->
**KV cache = Key-Value cache:** in attention, each token produces a **key** (what it offers to be matched on) and a **value** (the information it passes on). Caching them avoids recomputing the prompt.


![](diagrams/prefix_cache.png)

**Simple example.** A 2,000-token system prompt × 1,000 requests a minute. Without caching, 2M identical tokens are recomputed. With caching, they're computed once and each request only processes its own ~50 new tokens.

**How it works**
- Exact prefix match only: one changed character early on breaks the cache after it.
- **Order prompts static first, dynamic last:** system prompt → tools → examples → retrieved docs → history → question. Never put a timestamp at the top.
- Cuts time-to-first-token and input cost (providers discount cached tokens).
- Different from a **semantic cache**, which reuses whole answers for similar questions.

> **Say it:** "I order prompts static-to-dynamic so the system prompt and tool definitions hit the prefix cache. Lower latency and cost for free."



<!-- deep -->

## Going deeper

### Numbers
- Provider prompt caching typically discounts cached input tokens heavily (often around 90% off) and cuts time-to-first-token substantially on long prefixes. Cache writes may cost a little extra. Check current pricing.
- Cache lifetime is minutes (some providers offer longer TTLs), so it pays off with steady traffic.
- Minimum cacheable prefix length applies (often ~1k tokens).

### Failure modes
| Failure | Cause | Fix |
|---|---|---|
| Hit rate near zero | Timestamp, user name or request ID at the top of the prompt | Move all dynamic content to the end |
| Hit rate drops after a deploy | Prompt text or tool order changed | Expected; keep the static prefix stable, version it |
| Cache misses across servers (self-hosted) | Requests with the same prefix land on different GPUs | **Prefix-aware routing**: send same-prefix requests to the same replica |
| Memory pressure (self-hosted) | KV cache for many prefixes fills GPU memory | Eviction policy (LRU (Least Recently Used)), limit cached prefixes |

### Interviewer follow-ups
- **"Prefix cache vs semantic cache?"** Prefix cache reuses computation for identical prompt *beginnings*; the answer is still generated fresh. Semantic cache returns a stored *answer* for a similar question; it's faster but can be stale or wrong for subtly different questions.
- **"How do you design a RAG (Retrieval-Augmented Generation) prompt for caching?"** System prompt + tool schemas + few-shot examples first, retrieved docs next, conversation, then the question. If many users query the same doc, put that doc in the cached section.

### Terms explained

**KV cache.** While reading a prompt, each transformer layer computes a "key" and "value" vector for every token. Later tokens attend to those. Saving them means you never recompute them for the same prefix.

**PagedAttention / RadixAttention (self-hosted engines).** vLLM stores the KV cache in fixed-size blocks (pages), so identical prefix blocks can be shared across requests. SGLang keeps a tree (radix tree) of prefixes, so requests sharing any common beginning reuse it automatically.

**Prefix-aware routing.** With many GPU replicas, route requests with the same system prompt to the same replica (e.g. hash the prefix), otherwise each replica holds its own cold cache.

<p class="nav">← Previous: <a href="01-ai-system-design-framework.md">1. AI System Design Framework</a> &nbsp;|&nbsp; Next: <a href="03-speculative-decoding.md">3. Speculative Decoding</a> →</p>
