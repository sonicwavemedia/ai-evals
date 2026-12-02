# AI Evaluation Strategy Canvas

> Repo file `ai-evals/01-evaluation-strategy/strategy-canvas.md` (the repo is your submission).

## 1. Product Strategy, The Context

**Who it's for:** VP-level strategists and product leaders at Fortune 500 companies who pay upward of $50,000 a year for verified market intelligence.

**What they use it for:** Asking plain-language questions, like “Compare the pricing models of Stripe and Adyen,” and getting answers in seconds instead of digging through the platform.

**What's at stake:** Engagement is dropping, Q4 retention is at risk, and the CPO wants Ascend IQ live for the top 50 enterprise accounts next month. One poor answer to the wrong client can do lasting damage to the relationship.

## 2. Measurements, The Execution

**User promise.** For Fortune 500 strategy leaders, Ascend IQ promises to accurately, and in a timely manner, relevantly answer market-related questions and  facilitate market insight, based on the underlying data sets. 

**Top 3 trust metrics:**
- **Hallucination Rate**, % of outputs that are confidently false or fabricated.
- **Robustness**, Coherence on messy, adversarial, out-of-scope inputs.
- **UX Trust**, Whether the experience feels consistent and trustworthy. It breaks when the tone undermines the user's confidence.

**Why these three:** 
Hallucination: Accuracy is essential when working with large data sets to avoid speculation, hallucinations, or the omission of key information.

Robustness: Response quality and error minimization are paramount to maintain high profile user satisfaction, under high stakes.

UX Trust: Transparency and a level of gravitas inherent in the recommendations and responses is commensurate with the clientele and intended strategic usage.

## 3. Strategic Trade-Offs, The Cost

### Trade-off 1 · Hallucination Rate ↔ Robustness
We prioritize hallucination rate over robustness because of the high stakes nature of and verifiable nature of the data set and clientele.

### Trade-off 2 · Robustness ↔ UX Trust
We prioritize robustness over UX trust because it supports accuracy across a wide range of inputs, minimizing risk in high-stakes relationships where accuracy of results, over the visibility into the process is the main risk.

---
_Generated from the AI Evaluation Strategy Canvas, M1 lab tool, AI Evals Certification._
