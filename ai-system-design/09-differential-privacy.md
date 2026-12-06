# 9. Differential Privacy

<p class="crumb">AI System Design: Patterns for Production · Part 4: Safety and Privacy · Chapter 9 of 12 · <a href="README.md">Index</a></p>

<!-- terms -->
> **Terms you'll meet in this chapter**
>
> **New here:** Differential privacy, PII (Personally Identifiable Information).
>
> **Recap from earlier chapters:** [Prompt injection](08-prompt-injection.md) (ch. 8)
>
> **Used here before its own chapter (quick explainer):**
> - **Calibration**, explained fully in [ch. 10](10-calibration.md): making a model's stated confidence match how often it is actually right.
> - **RAG (Retrieval-Augmented Generation)** ([RAG book ch. 1](../rag/01-rag-in-one-page.md)): retrieval-augmented generation: fetch relevant document pieces at question time and paste them into the prompt.
> - **Fine-tuning** ([RAG book ch. 1](../rag/01-rag-in-one-page.md)): further training a model on your own examples so its weights change (good for style, bad for changing facts).
> - **ACL (Access Control List) filtering** ([RAG book ch. 16](../rag/16-design-a-production-rag.md)): access-control lists on each chunk, used as a search filter so users only retrieve what they may see.
<!-- /terms -->



**Concept.** A guarantee that the output (a statistic or a trained model) barely changes whether or not **any one person's** data was included, so no one can tell if you were in the data.

<!-- why -->
**DP-SGD = Differentially Private Stochastic Gradient Descent:** the normal training algorithm (SGD) with each step made differentially private by clipping and noise. "Differential" refers to the *difference* of one person's record: the output barely changes whether that record is in or out.


![](diagrams/dp.png)

**Simple example.** A model fine-tuned on support tickets could recite *"Alice's card ending 4421 was charged twice."* With DP training it learns "double charges happen after retries" but can't reproduce Alice's ticket.

**How it works**
- **ε (epsilon)** = privacy budget. Smaller means more noise, more privacy, less accuracy.
- **DP-SGD:** clip each example's gradient, add noise, track ε (Opacus).
- Used by Apple, Google and the US Census.
- For RAG (Retrieval-Augmented Generation) the bigger risk is retrieving docs the user can't see, so use ACL (Access Control List) filters too.

> **Say it:** "If we fine-tune on user data I'd redact PII (Personally Identifiable Information) and use DP-SGD so the model can't memorize records. For RAG, ACL filtering happens in the retriever."



<!-- deep -->

## Going deeper

### Numbers
- ε (epsilon) around 1 is considered strong privacy; 1-10 is common in practice; very large ε gives weak guarantees.
- δ is set very small (less than 1 / number of records).
- DP-SGD typically costs some accuracy and needs larger batches and more compute.

### Related privacy techniques
| Technique | What it protects |
|---|---|
| PII redaction / pseudonymisation | Direct identifiers before training or indexing |
| Federated learning | Raw data never leaves the device; often combined with DP |
| Data minimisation + retention limits | Less data, less risk |
| Access control in RAG | Users only retrieve what they're allowed to see |
| Machine unlearning | Removing a person's influence after training (hard; RAG makes deletion easy, which is another argument for RAG over fine-tuning on personal data) |

### Interviewer follow-ups
- **"A user requests deletion (GDPR (General Data Protection Regulation)). What do you do?"** Delete from the source, all indexes and caches, and logs as policy allows. If their data was used in fine-tuning, you may need to retrain; that's why personal data should flow through RAG, not into weights.
- **"Can a model memorise training data?"** Yes, especially rare or repeated strings (keys, emails). Mitigations: dedupe training data, PII filtering, DP training, and output filters.

### Terms explained

**DP-SGD, step by step.**
1. For each training example in a batch, compute its gradient (how it wants to change the model).
2. **Clip** each gradient to a maximum length C, so no single example can push the model too far.
3. Add up the clipped gradients and add **Gaussian noise** scaled to C.
4. Update the model with that noisy average.
5. A **privacy accountant** tracks the total ε spent across all steps.
*Example:* Alice's unusual ticket produces a large gradient; clipping caps its influence and the noise hides whether it was there at all.

**Laplace mechanism (for counts).** To release a count, add noise drawn from a Laplace distribution with scale `1/ε`. True count 17, ε = 1 → release something like 16.4 or 18.9.

**Membership inference attack.** The attack DP defends against: given a model, guess whether a specific record was in its training data (for example, because the model is unusually confident on it).

**Federated learning.** Train on users' devices; only model updates (not data) are sent to the server and averaged. Often combined with DP so the updates don't leak data either.

<p class="nav">← Previous: <a href="08-prompt-injection.md">8. The 4 Types of Prompt Injection</a> &nbsp;|&nbsp; Next: <a href="10-calibration.md">10. The Calibration Problem</a> →</p>
