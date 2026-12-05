# 3. Speculative Decoding

<p class="crumb">AI System Design: Patterns for Production · Part 2: Speed and Cost · Chapter 3 of 12 · <a href="README.md">Index</a></p>

**Concept.** A small **draft model** guesses the next few tokens; the big model **verifies them all in one pass**. Correct guesses are free. The output is identical to the big model alone, just faster.

![](diagrams/speculative.png)

**Simple example.** The draft guesses "the cat sat on". The big model checks all 4 at once, accepts "the cat sat", rejects "on" and writes "down". That's 4 tokens for about one big-model step.

**How it works**
- Decoding is memory-bound, so checking 5 tokens costs about the same as generating 1.
- Speed-up depends on acceptance rate. Predictable text (code, JSON, RAG answers that quote context) gets 2-3×.
- Variants: Medusa, EAGLE, prompt-lookup decoding (drafts copied from the prompt).
- Less gain at very high batch sizes.

> **Say it:** "Speculative decoding cuts latency with no quality change, since the target model verifies every token."


<p class="nav">← Previous: <a href="02-prefix-caching.md">2. Prefix Caching</a> &nbsp;|&nbsp; Next: <a href="04-backpressure.md">4. Backpressure</a> →</p>
