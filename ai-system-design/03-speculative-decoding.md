# 3. Speculative Decoding

<p class="crumb">AI System Design: Patterns for Production · Part 2: Speed and Cost · Chapter 3 of 12 · <a href="README.md">Index</a></p>

<!-- terms -->
> **Terms you'll meet in this chapter**
>
> **New here:** Speculative decoding, Acceptance rate.
>
> **Recap from earlier chapters:** [Prefix caching](02-prefix-caching.md) (ch. 2)
>
> **Used here before its own chapter (quick explainer):**
> - **Backpressure / rate limits**, explained fully in [ch. 4](04-backpressure.md): pushing back (e.g. HTTP 429) when overloaded instead of queueing forever.
> - **RAG (Retrieval-Augmented Generation)** ([RAG book ch. 1](../rag/01-rag-in-one-page.md)): retrieval-augmented generation: fetch relevant document pieces at question time and paste them into the prompt.
> - **Quantization** ([RAG book ch. 3](../rag/03-embeddings-and-vector-dbs.md)): storing vector numbers with fewer bits (e.g. 4x smaller) to save memory, with a small accuracy loss.
<!-- /terms -->



**Concept.** A small **draft model** guesses the next few tokens; the big model **verifies them all in one pass**. Correct guesses are free. The output is identical to the big model alone, just faster.

![](diagrams/speculative.png)

**Simple example.** The draft guesses "the cat sat on". The big model checks all 4 at once, accepts "the cat sat", rejects "on" and writes "down". That's 4 tokens for about one big-model step.

**How it works**
- Decoding is memory-bound, so checking 5 tokens costs about the same as generating 1.
- Speed-up depends on acceptance rate. Predictable text (code, JSON, RAG (Retrieval-Augmented Generation) answers that quote context) gets 2-3×.
- Variants: Medusa, EAGLE (Extrapolation Algorithm for Greater Language-model Efficiency), prompt-lookup decoding (drafts copied from the prompt).
- Less gain at very high batch sizes.

> **Say it:** "Speculative decoding cuts latency with no quality change, since the target model verifies every token."



<!-- deep -->

## Going deeper

### Numbers
- Typical speed-up: 1.5-3× on decode, depending on acceptance rate.
- Draft length: 3-8 tokens per round; longer drafts help only if acceptance is high.
- Draft model: often 10-50× smaller than the target, same tokenizer.

### Failure modes
| Failure | Fix |
|---|---|
| Low acceptance (creative, high-temperature text) | Shorter drafts, or turn it off for that traffic |
| No gain at high batch size (GPU already compute-bound) | Enable only at low/medium load |
| Extra GPU memory for the draft model | Use Medusa/EAGLE heads or prompt-lookup (no extra model) |
| Tokenizer mismatch between draft and target | Use the same model family |

### Interviewer follow-ups
- **"Does it change the output?"** No. With proper rejection sampling the output distribution is exactly the target model's.
- **"Why is it great for RAG?"** Answers often copy phrases from the retrieved context, so prompt-lookup drafts (copying n-grams from the prompt) are accepted at a high rate.
- **"Other ways to cut decode latency?"** Smaller or quantized models, shorter outputs (ask for concise answers, set max tokens), streaming for perceived latency.

### Each variant explained

**Classic draft model.** A separate small model (e.g. 1B params) from the same family proposes k tokens; the big model verifies them in one pass.

**Medusa.** No separate model. Extra small "heads" are added on top of the big model; head 1 predicts the next token, head 2 the one after, and so on. The big model then verifies. *Pros:* no second model to serve. *Cons:* the heads need training.

**EAGLE.** Like Medusa, but the draft head uses the big model's internal features (not just its output), so its guesses are accepted more often. Among the strongest variants.

**Prompt lookup decoding.** No model at all: look for the last few generated tokens in the prompt; if found, propose the tokens that followed them there.
*Example:* RAG context says "submit the request in the HR portal at least 30 days before the start date". The model has just written "submit the request in the"; prompt lookup proposes "HR portal at least 30 days" and the big model accepts it in one pass.

**Acceptance rate.** The fraction of drafted tokens the big model agrees with. 70% acceptance on 5-token drafts is roughly a 2-3× speed-up.

<p class="nav">← Previous: <a href="02-prefix-caching.md">2. Prefix Caching</a> &nbsp;|&nbsp; Next: <a href="04-backpressure.md">4. Backpressure</a> →</p>
