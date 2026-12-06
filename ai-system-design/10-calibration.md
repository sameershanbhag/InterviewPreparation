# 10. The Calibration Problem

<p class="crumb">AI System Design: Patterns for Production · Part 5: Trust and Rollout · Chapter 10 of 12 · <a href="README.md">Index</a></p>

<!-- terms -->
> **Terms you'll meet in this chapter**
>
> **New here:** Calibration, ECE (Expected Calibration Error).
>
> **Recap from earlier chapters:** [Differential privacy](09-differential-privacy.md) (ch. 9)
>
> **Used here before its own chapter (quick explainer):**
> - **Conformal prediction**, explained fully in [ch. 11](11-conformal-prediction.md): output a set of answers guaranteed to contain the right one, e.g. 90% of the time.
> - **Reranking** ([RAG book ch. 12](../rag/12-reranking.md)): a second pass that re-scores the top ~50 results with a cross-encoder and keeps the best ~5.
<!-- /terms -->



**Concept.** A model is calibrated when its **confidence matches its accuracy**: "90% sure" should be right 90% of the time. LLMs are often **overconfident**.

**Simple example.** A ticket classifier claims 90%+ confidence on 1,000 tickets but only 700 are right. Auto-routing everything above 90% sends 30% of those tickets to the wrong team.

**How it works**
- Measure with a **reliability diagram** (confidence bucket vs actual accuracy) and **ECE** (Expected Calibration Error) (the average gap).
- Fix classifiers with **temperature scaling** on a held-out set.
- For LLMs, "I'm 90% sure" in words is unreliable. Better signals: log-probs, **self-consistency** (ask 5 times and check agreement), a verifier model.
- Any "auto-approve above X" rule is only as good as the calibration behind X.

> **Say it:** "Raw confidence isn't trustworthy for routing, so I'd calibrate on held-out data before setting auto-approve vs human-review thresholds."



<!-- deep -->

## Going deeper

### Worked example: reading a reliability diagram
| Confidence bucket | Predictions | Actually correct | Gap |
|---|---|---|---|
| 0.9-1.0 | 400 | 300 (75%) | overconfident by ~20 pts |
| 0.7-0.9 | 300 | 230 (77%) | about right |
| 0.5-0.7 | 300 | 160 (53%) | slightly overconfident |
ECE is the weighted average of those gaps. Fix the top bucket with temperature scaling, then re-check.

### Ways to get a usable confidence from an LLM system
| Signal | Notes |
|---|---|
| Token log-probs | Good for classification-style outputs; less meaningful for long answers |
| Self-consistency | Sample 5 answers; agreement rate ≈ confidence. Costs 5× |
| Verifier / judge model | Separate model checks the answer against the context |
| Retrieval signals | Low reranker scores → low confidence |
| Verbalised ("I'm 80% sure") | Weakest; needs calibration |

### Interviewer follow-ups
- **"Your auto-approval threshold is 0.9. How did you pick it?"** From a calibrated model on held-out data, choosing the threshold that meets a target precision (e.g. 98% correct among auto-approved) at acceptable volume, then monitoring it in production.
- **"Does calibration drift?"** Yes, with data shift and model updates. Recalibrate on fresh labelled samples.

### Terms explained

**Temperature scaling, step by step.**
1. Take the model's raw scores (logits) on a held-out labelled set.
2. Divide all logits by a single number T before the softmax.
3. Find the T that makes the predicted probabilities best match reality (minimise log-loss on the held-out set).
4. Use that T forever after (until you recalibrate).
T > 1 softens overconfident predictions (0.98 → 0.85); T < 1 sharpens underconfident ones. Accuracy doesn't change, only the confidence numbers.

**ECE (Expected Calibration Error).** Bucket predictions by confidence; in each bucket take |average confidence − accuracy|; average those gaps weighted by bucket size. 0 = perfectly calibrated.

**Self-consistency.** Ask the same question several times with some randomness (temperature > 0). If 5 of 5 answers agree → high confidence; 2 of 5 → low. Costs N× the calls.

**Platt scaling.** Fit a small logistic regression that maps raw scores to probabilities. The classic alternative to temperature scaling for binary classifiers.

<p class="nav">← Previous: <a href="09-differential-privacy.md">9. Differential Privacy</a> &nbsp;|&nbsp; Next: <a href="11-conformal-prediction.md">11. Conformal Prediction</a> →</p>
