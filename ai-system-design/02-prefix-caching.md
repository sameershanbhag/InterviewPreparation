# 2. Prefix Caching

<p class="crumb">AI System Design: Patterns for Production · Part 2: Speed and Cost · Chapter 2 of 12 · <a href="README.md">Index</a></p>

**Concept.** When many requests start with the **same prompt prefix** (system prompt, tool definitions), compute its KV cache once and reuse it, instead of re-reading those tokens every time.

![](diagrams/prefix_cache.png)

**Simple example.** A 2,000-token system prompt × 1,000 requests a minute. Without caching, 2M identical tokens are recomputed. With caching, they're computed once and each request only processes its own ~50 new tokens.

**How it works**
- Exact prefix match only: one changed character early on breaks the cache after it.
- **Order prompts static first, dynamic last:** system prompt → tools → examples → retrieved docs → history → question. Never put a timestamp at the top.
- Cuts time-to-first-token and input cost (providers discount cached tokens).
- Different from a **semantic cache**, which reuses whole answers for similar questions.

> **Say it:** "I order prompts static-to-dynamic so the system prompt and tool definitions hit the prefix cache. Lower latency and cost for free."


<p class="nav">← Previous: <a href="01-ai-system-design-framework.md">1. AI System Design Framework</a> &nbsp;|&nbsp; Next: <a href="03-speculative-decoding.md">3. Speculative Decoding</a> →</p>
