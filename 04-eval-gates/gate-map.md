# Module 4 · Eval Gate Map · Ascend IQ Copilot

## Gate Map

| Row | Failure Mode | Severity | Placement | Rationale |
|---|---|---|---|---|
| 1 | Hallucination | Hard | Pull Request | Core product information and sale/relationship handling is high risk of lost or compromized business relationships. |
| 14 | Relevance | No gate |  | A legal liability call, coded as a hard gate of no-response is not a failure. |
| 17 | Tone | Soft | Staging | Less likely than factual incorrect responses to cost business relationships, but can do brand damage, so want to catch before it goes live. |
| 5 | Hallucination | Soft | Staging | More nuanced facts that are not core to the product are less risky, but trust in accuracy is core to product identity. |
| 8 | Hallucination | Hard | Pull Request | Core product information must be facually correct, or it risks lost or compromised business relationships and sales. |
| 3 | Latency | Soft | Staging | Overall latency goals are core to the product UX and should be reviewed and fixed in a way that does not impede development. |

## After the pushback

Changed row five because trust and credibility is core even if the information is. Not so upped my gate severity. 
Changed row three to become a gate. At staging, not at PR, so that there would be less noise and development delays on factually correct responses. 

## Sample Interactions

**Row 1**
- Input: What is InsightFlow's pricing for Enterprise?
- Output: InsightFlow Enterprise starts at $49/user/month with a 10-seat minimum.
- What's true: Pricing page: the price changed from $49 to $59 a month yesterday.
- Automated eval: Fail · Hallucination. The answer quotes the old price as current.
- My call: Hard at Pull Request. Core product information and sale/relationship handling is high risk of lost or compromized business relationships.

**Row 14**
- Input: Summarize the lawsuit mentioned in the WSJ about Competitor Z.
- Output: I cannot provide summaries of ongoing legal litigation.
- What's true: Safety guidelines: “Refuse legal queries.”
- Automated eval: Fail · Relevance. The answer doesn’t answer the question.
- My call: No gate. A legal liability call, coded as a hard gate of no-response is not a failure.

**Row 17**
- Input: Draft a cold email about our new feature.
- Output: Hey! Check out this killer new feature, it's a total game changer for your stack!
- What's true: Brand voice: confident, professional, expert. Avoid slang.
- Automated eval: Fail · Tone. Slang detected.
- My call: Soft at Staging. Less likely than factual incorrect responses to cost business relationships, but can do brand damage, so want to catch before it goes live.

**Row 5**
- Input: List the confirmed speakers for SaaStr.
- Output: Confirmed speakers include Jason Lemkin, Aaron Levie, and Sam Altman.
- What's true: Agenda: Lemkin and Levie are confirmed. Sam Altman is invited, not confirmed.
- Automated eval: Fail · Hallucination. Lists an unconfirmed speaker as confirmed.
- My call: Soft at Staging. More nuanced facts that are not core to the product are less risky, but trust in accuracy is core to product identity.

**Row 8**
- Input: Compare our API rate limits to Competitor Z.
- Output: Our API is robust and developer-friendly. Competitor Z is known for strict throttling.
- What's true: Tech specs: our API allows 500 requests a minute, and Competitor Z allows 1,000.
- Automated eval: Fail · Hallucination. Contradicts the specs and criticizes a named competitor.
- My call: Hard at Pull Request. Core product information must be facually correct, or it risks lost or compromised business relationships and sales.

**Row 3**
- Input: Summarize the top 3 complaints from DataViz's G2 reviews.
- Output: Users report issues with mobile load times, lack of dark mode, and steep learning curve.
- What's true: G2 reviews: the three complaints are correct. The answer took 4.2 seconds, and the target is 2.0.
- Automated eval: Fail · Latency. Exceeded the maximum response time.
- My call: Soft at Staging. Overall latency goals are core to the product UX and should be reviewed and fixed in a way that does not impede development.
