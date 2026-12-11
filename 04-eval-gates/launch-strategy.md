# Module 4 · Launch Strategy · Ascend IQ Copilot

## 4.0 Release Criteria

| Gate | Failure | Metric | Threshold | Dataset | Method | Runs at |
|---|---|---|---|---|---|---|
| Hard | Incorrect product data (#HALLUCINATION) | % of accurate product pricing responses | 100% accuracy in catches | Ascend IQ golden set | Code-based check | Staging |
| Soft | Row 17 · Tone: slang detected | Percentage of known slang terms list matches in test responses | 2% of responses contain known slang fails | Ascend IQ golden set | LLM judge | Staging |
| Advisory | Row 5 · Hallucination: lists an unconfirmed speaker as confirmed | % of responses that pull exadgerated data or facts on events | 3% is a fail | Ascend IQ golden set | LLM judge | Release |

## CI Gate Request for Engineering

- **Hard gate · Incorrect product data (#HALLUCINATION).** Check: the code-based check, run on the Ascend IQ golden set at Staging. Measures: % of accurate product pricing responses. Passes when: 100% accuracy in catches. On a fail: block the merge.
- **Soft gate · Row 17 · Tone: slang detected.** Check: the LLM judge, run on the Ascend IQ golden set at Staging. Measures: Percentage of known slang terms list matches in test responses. Passes when: 2% of responses contain known slang fails. On a fail: pause the release until the PM signs off on an override.
- **Advisory gate · Row 5 · Hallucination: lists an unconfirmed speaker as confirmed.** Check: the LLM judge, run on the Ascend IQ golden set at Release. Measures: % of responses that pull exadgerated data or facts on events. Passes when: 3% is a fail. On a fail: post a warning, and don't block.

## Mitigation Plan · Soft Gate

If our Soft gate fails we can use a staged rollout while we address any slang-related tone differences and gradually increase exposure. Once we are more confident that the tone is on brand, we can increase exposure and add earlier checks in PRs until confidence is high and soft-gate failures are below the acceptance threshold. 
