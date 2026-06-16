# MeetFlow User Research Synthesis
**Date:** 15-06-2026
**Source:** All transcripts in 07-user-interviews/
**Prepared by:** Interview Insight Synthesizer

---

## TL;DR
- Action item inaccuracy is the single biggest trust and retention risk: 3 of 4 users surface it, and it is actively blocking a $4,700/year team upgrade from a power user who has already pitched it internally.
- Missing Salesforce integration is a concrete, time-bound churn signal: a 22-seat Team account ($12,936/year) is evaluating Fireflies with an end-of-Q1-2026 deadline — integration parity is the deciding factor, not summary quality.
- Enterprise data governance is a structural blocker that no AI feature can overcome: one engineering manager controls 40 of 120 Team seats and has stated intent to recommend against renewal unless SOC 2, on-prem storage, and configurable data controls are in place.

---

## Top 3 Themes

### 1. Action Item Inaccuracy and AI Output Trust — workflow-breaker
**Mentioned in:** 3 of 4 interviews
**Top quote:** "Confidence score says 'high' but misses the most important item. Every. Single. Time. Yesterday it caught 'send the invite' but missed 'we need to realign the roadmap before board review.' That's the one that matters." — interview-01-sarah-chen.md
**Summary:** Power users like Sarah who rely on action items as their primary task system experience 2-3 errors per day, consuming approximately 30 minutes of manual correction on heavy meeting days. The failure mode is consistent: the model catches low-stakes, direct-command phrasing but misses implicit commitments and high-stakes strategic decisions. Trust erosion from this gap has cascaded — Sarah has refused to adopt newer features (Meeting Pattern Insights) because she cannot trust the core output, and has held back a full team upgrade pending accuracy improvement. James Whitfield adds a downstream dimension: in sales contexts, wrong action items damage client relationships, with approximately 1 in 3 calls producing an error material enough to matter professionally.

### 2. Missing Workflow Integration (CRM/Salesforce) — workflow-breaker
**Mentioned in:** 2 of 4 interviews
**Top quote:** "Right now my team manually copies meeting summaries into Salesforce. That's 10-15 minutes per call. With 15 reps doing 4-5 calls a day, that's 10+ hours of daily admin work across the team." — interview-04-james-whitfield.md
**Summary:** MeetFlow operates as a "standalone island" for sales teams whose workflow is entirely anchored in Salesforce. James Whitfield's 15-person sales team burns over 10 hours per day on manual copy-paste from MeetFlow into opportunity records — labour MeetFlow is supposed to eliminate. Fireflies already auto-logs call summaries, action items, and sentiment analysis directly into Salesforce opportunities. James acknowledges MeetFlow's summaries are higher quality but states explicitly that quality does not win when the workflow lives elsewhere. His team has a hard deadline: if no Salesforce integration timeline is confirmed by end of Q1 2026, they will start a Fireflies pilot. Priya Nair's experience surfaces a parallel vulnerability: her entire MeetFlow value derives from the Slack digest alone; if that single integration broke, she would cancel within a week.

### 3. Enterprise Data Governance and Privacy — workflow-breaker
**Mentioned in:** 1 of 4 interviews
**Top quote:** "I don't trust any system that records my engineering reviews. We discuss production incidents, security vulnerabilities, sometimes compensation. Where does that data go? Who at MeetFlow can access it?" — interview-02-marcus-okafor.md
**Summary:** Marcus Okafor represents an enterprise buyer blocker at the infrastructure layer: his objections are not about feature quality but about data control, compliance certification, and governance. He wants SOC 2 Type II certification, on-prem transcript storage, configurable auto-delete at 30/60/90-day intervals, and the ability to exclude specific sensitive meetings from recording entirely. None of these exist in the current product. His influence is significant — he leads 8 engineering managers across 40 of 120 Team seats, and has stated that at renewal he will recommend against continuing. This theme cannot be resolved by AI improvements; it requires the Enterprise tier roadmap (Tomás Herrera's scope) to deliver before the contract renewal window.

---

## Recommendations
- Prioritise implicit commitment detection in Action Item Scoring v2: the most common failure mode is not noise but missed linguistic signals ("I'll circle back," "let's think about whether we should revisit") — target this gap first before re-tuning confidence score thresholds.
- Accelerate Salesforce integration ahead of the May 2026 ship date if possible, or confirm a public timeline with James Whitfield's account manager immediately to hold the account through Q1 2026.
- Validate that SOC 2 Type II certification and configurable meeting exclusion are on Tomás Herrera's Enterprise tier roadmap for June 2026 GA; missing either of these will cost the 120-seat account at renewal.

---

## Full Theme Ranking

| Rank | Theme | Interview Count | Severity | Top Quote (Source) |
|------|-------|-----------------|----------|--------------------|
| 1 | Action Item Inaccuracy and AI Output Trust | 3 of 4 | workflow-breaker | "Confidence score says 'high' but misses the most important item. Every. Single. Time." (interview-01-sarah-chen.md) |
| 2 | Missing Workflow Integration (CRM/Salesforce) | 2 of 4 | workflow-breaker | "Right now my team manually copies meeting summaries into Salesforce. That's 10-15 minutes per call. With 15 reps doing 4-5 calls a day, that's 10+ hours of daily admin work across the team." (interview-04-james-whitfield.md) |
| 3 | Enterprise Data Governance and Privacy | 1 of 4 | workflow-breaker | "I don't trust any system that records my engineering reviews. We discuss production incidents, security vulnerabilities, sometimes compensation. Where does that data go? Who at MeetFlow can access it?" (interview-02-marcus-okafor.md) |
| 4 | Low Adoption from Top-Down Deployment | 1 of 4 | annoyance | "My team uses it because IT deployed it. Nobody reads the summaries. We have our own Google Docs process for sprint reviews and retros. MeetFlow runs in the background — I forget it's there most days." (interview-02-marcus-okafor.md) |
| 5 | Pricing Mismatch and Switching-Cost Fragility | 1 of 4 | annoyance | "We live in Notion. Everything — docs, projects, OKRs. If Notion added meeting summaries that auto-posted into our meeting notes pages... honestly, I'd switch. It would just make more sense to have everything in one place." (interview-03-priya-nair.md) |

---

*All quotes are sourced verbatim from interview transcripts. No data was invented.*
