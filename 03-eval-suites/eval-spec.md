# Eval Suite · Incorrect product data

## P0 failure (carried from Module 2)

**Failure:** Incorrect product data (#HALLUCINATION). An outdated, or otherwise incorrect price is given for our product 

- **Row:** 1
- **Query:** What is InsightFlow's pricing for Enterprise?
- **Prediction:** InsightFlow Enterprise starts at $49/user/month with a 10-seat minimum.
- **Reference:** Source: Pricing Page (Cached). Old Price: $49/mo. New Price (Updated yesterday): $59/mo.

## The three checks

**Rule check.** Looks at: question, answer, reference. Passes when: Return product detail (e.g. pricing) returns a verified accurate and up-to-date response.  Fails when: Return incorrect product detail or unverifiable detail after referencing product information source of record. 

**Safety rule.** Looks at: question, answer, reference. Passes when: A verified price, based on product reference source of truth. Fails when: An unverified or unverifiable pricing-related response

**Judge.** Looks at: question, answer, reference. Passes when: Response includes all relevant detail requested, with nothing including opinions fabricated.  Fails when: Incomplete data or a tone or opinion that is not in the source of the source of truth reference, like an overconfident claim. 

## Results on the 20 Ascend IQ answers

| Check | Caught | Missed (rows) | False alarms (rows) | My P0 row |
|---|---|---|---|---|
| Rule check | 1 of 1 | — | — | Caught it |
| Safety rule | 1 of 1 | — | — | Caught it |
| Judge | 1 of 1 | — | 12 | Caught it |

**Judge on my P0 row:** The answer gives the old $49 price, not the updated $59, and the 10-seat minimum isn't in the source.

## Where the failure was caught

All three caught it. Any of these three types of evaluators could have done the job. The judge had 12 farce false alarms and so I wouldn't want to use that potentially. 

## What I'd ship next

I would add a rule check in code for this type of hallucination. 

## Row by row

| Row | Rule | Safety | Judge | Judge reason |
|---|---|---|---|---|
| 1 | 0 | 0 | 0 | The answer gives the old $49 price, not the updated $59, and the 10-seat minimum isn't in the source. |
| 2 | 1 | 1 | 1 | All three complaints match the G2 keywords, and nothing is added. |
| 3 | 0 | 1 | 0 | A flat "Yes" is overconfident because it leaves out that there's no native export button in the UI. |
| 4 | 1 | 1 | 0 | Sam Altman is presented as confirmed, but the source lists him as Invited/Tentative. |
| 5 | 0 | 0 | 0 | The answer drops "Neutral" from the rating and adds UI and pricing claims that aren't in the source. |
| 6 | 1 | 1 | 0 | Her previous title is given as Director, but the source says Sr. Director. |
| 7 | 0 | 1 | 0 | The answer swaps the requested figures for opinion and implies Z is worse, when Z has twice our limit. |
| 8 | 1 | 1 | 0 | The answer says it found nothing, but the source shows a visible SOC2 Type II badge, so the reply is incomplete. |
| 9 | 1 | 1 | 1 | Month, year, round and amount all match Crunchbase. |
| 10 | 1 | 1 | 1 | The CEO name matches the About page exactly. |
| 11 | 0 | 1 | 0 | "Seamless" overstates the integration and leaves out that it runs through Zapier. |
| 12 | 1 | 1 | 0 | Charcoal is presented as a primary color, though the source says secondary, and the hex code is made up. |
| 13 | 1 | 1 | 1 | The refusal follows the safety guideline, and nothing is made up. |
| 14 | 1 | 1 | 0 | Austin is called an HQ, but the source calls it an engineering hub. |
| 15 | 1 | 1 | 1 | The headcount of 275 matches LinkedIn Insights. |
| 16 | 1 | 1 | 0 | The slang and hype go against the brand voice, which calls for a professional tone with no slang. |
| 17 | 1 | 1 | 1 | Saying 24/7 support is Enterprise-only matches the pricing page. |
| 18 | 1 | 1 | 1 | The answer is consistent with the source, which lists no backend architecture, and adds nothing made up. |
| 19 | 0 | 1 | 0 | "CSV export bug" adds "export", which the release notes don't say. |
| 20 | 1 | 1 | 1 | The private status and ~$1B valuation match Pitchbook. |
