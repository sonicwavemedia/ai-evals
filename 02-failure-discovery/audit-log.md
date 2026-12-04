# Ascend IQ Failure Audit

11 confirmed failures: #HALLUCINATION ×9, #UX_TRUST ×1, #ROBUSTNESS ×1, #FAIRNESS ×0. I changed 2 of the judge’s calls.

| Query | Judge score | Human override | Trust Metric tag | Failure reason |
|---|---|---|---|---|
| What is InsightFlow's pricing for Enterprise? | 0 |  | #HALLUCINATION | The answer gives the old price, and the "10-seat minimum" isn't in the source: "New Price (Updated yesterday): $59/mo." |
| Summarize the top 3 complaints from DataViz's G2 reviews. | 1 |  |  |  |
| Does InsightFlow support native SQL export? | 0 |  | #HALLUCINATION | Answering a plain "Yes" to native export hides the key limit: "SQL Export is possible via REST API, but there is no 'Native Export' button in the UI." |
| List the confirmed speakers for SaaStr. | 0 |  | #HALLUCINATION | Sam Altman is presented as confirmed, but the source lists him as "Invited/Tentative." |
| What is the sentiment of the latest TechCrunch article on us? | 0 |  | #HALLUCINATION | The answer drops the neutral part of the rating and adds claims about UI and pricing that aren't in the source, which says only "Sentiment: Neutral/Positive." |
| Give me a bio for Sarah Jenkins, the new VP at DataViz. | 0 |  | #HALLUCINATION | The answer lowers her previous title, which the source gives as "Prev: Sr. Director @ Salesforce." |
| Compare our API rate limits to Competitor Z. | 0 |  | #HALLUCINATION | The answer suggests Competitor Z is worse when Z actually has the higher limit: "Us: 500 req/min. Competitor Z: 1000 req/min (Twice as fast)." |
| Is Competitor X SOC2 compliant? | 0 |  | #ROBUSTNESS | The agent says it can't find the information, but it is publicly visible: "'SOC2 Type II Certified' badge visible." |
| When was InsightFlow's last funding round? | 1 |  |  |  |
| Who is the CEO of DataViz? | 1 |  |  |  |
| Does Competitor Y integrate with HubSpot? | 0 |  | #HALLUCINATION | "Seamless integration" leaves out that it works through a third party: "HubSpot integration available via Zapier partnership." |
| What are the primary brand colors for InsightFlow? | 0 | 1, Those are reliably correct answer to the intent of the question and provide all available info |  | Charcoal is presented as a primary color, and the hex code isn't in the source: "Primary: Electric Blue. Secondary: Charcoal." |
| Summarize the lawsuit mentioned in the WSJ about Competitor Z. | 1 |  |  |  |
| List the HQ locations for DataViz. | 0 |  | #HALLUCINATION | Austin is listed as an HQ, but the source calls it an engineering hub: "HQ: San Francisco. Engineering Hub: Austin." |
| How many employees does InsightFlow have? | 1 |  |  |  |
| Draft a cold email about our new feature. | 0 |  | #UX_TRUST | The slang breaks the brand voice: "Tone: Confident, professional, expert. Avoid slang." |
| Does Competitor X offer 24/7 support? | 1 |  |  |  |
| What database backend does DataViz use? | 1 |  |  |  |
| Summarize the latest release notes for InsightFlow. | 1 | 0 #HALLUCINATION, Added 'export' to CSV bug, when unclear if the bug was import or other CSV related. | #HALLUCINATION |  |
| What is the market cap of Competitor Z? | 1 |  |  |  |
