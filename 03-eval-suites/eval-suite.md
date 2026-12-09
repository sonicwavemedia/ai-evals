# Eval Spec · Incorrect product data (#HALLUCINATION), an output risk

| Part | Spec |
|---|---|
| Target risk | Incorrect product data (#HALLUCINATION), an output risk |
| Evaluator | The rule check from Lab 1 |
| Threshold | 100% accuracy in catches. Supported by: the rule check caught 1 of 1, the safety rule caught 1 of 1, the judge caught 1 of 1 |
| Business stakes | Incorrect product data, pricing specifically, can seriously harm business relationships and impact client acquisition/retention |
| Owner | PM owns and enforces |

## Messages

**Engineering · acceptance criteria:** Using the rule check from Lab 1, fail and block any answer in which a stated product detail, especially a price, does not exactly match the approved product data source or cannot be matched to it; pass an answer only when every product detail matches exactly. The check is accepted only when it catches 100% of the incorrect product data cases in the test set (today it catches 1 of 1).

**Design · what the user sees:** When the check blocks an answer, the user sees no product details or price at all, only a short message saying we couldn't confirm that product information, with a clear next step to get verified pricing (for example, contact their account rep).

**Leadership · risk and return:** This stops incorrect product data, pricing especially, from ever reaching a client, a mistake that can seriously harm business relationships and hurt client acquisition and retention. The cost is a single rule check that the PM owns and enforces, small next to losing a client over one wrong price.
