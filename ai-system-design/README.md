# AI System Design: Patterns for Production

Read in order: each chapter builds on the one before it. Each chapter starts with a one-page core (concept, example, diagram, interview line), then a **Going deeper** section: failure modes and fixes, interviewer follow-ups with strong answers, numbers and defaults, and production gotchas.

**Acronyms:** full forms of every acronym (HNSW, BM25, RRF, ...) are in the [Glossary](../glossary.md).

## Part 1: The Framework <small>· How to structure any AI design answer</small>

1. [AI System Design Framework](01-ai-system-design-framework.md)

## Part 2: Speed and Cost <small>· Making the model fast and cheap to serve</small>

2. [Prefix Caching](02-prefix-caching.md)
3. [Speculative Decoding](03-speculative-decoding.md)

## Part 3: Staying Up Under Load <small>· Classic reliability patterns applied to AI</small>

4. [Backpressure](04-backpressure.md)
5. [Bulkhead Pattern](05-bulkhead.md)
6. [CQRS (Command Query Responsibility Segregation)](06-cqrs.md)
7. [Saga Pattern](07-saga.md)

## Part 4: Safety and Privacy <small>· Attacks and data protection</small>

8. [The 4 Types of Prompt Injection](08-prompt-injection.md)
9. [Differential Privacy](09-differential-privacy.md)

## Part 5: Trust and Rollout <small>· When to trust the model and how to ship changes</small>

10. [The Calibration Problem](10-calibration.md)
11. [Conformal Prediction](11-conformal-prediction.md)
12. [Canary Deployments for Prompts](12-canary-deployments-for-prompts.md)
