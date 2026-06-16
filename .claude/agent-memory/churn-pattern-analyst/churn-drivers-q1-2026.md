---
name: churn-drivers-q1-2026
description: Top churn drivers from Q1 2026 NPS survey (feedback-q1-2026.md) — action items, summary length, Salesforce gap, privacy, price-value for Pro segment
metadata:
  type: project
---

## Key Churn Signals — Q1 2026 NPS Survey

**Source file:** `06-user-feedback/feedback-q1-2026.md`
**Survey period:** January 5–19, 2026 | **Respondents:** 47 (Pro and Team only)

### Top Churn Drivers (ranked)

1. **Action item accuracy** — 19/47 mentions. Show-stopper for Pro users who use action items as their task system. Error rate cited as 34% in product context. Explains the promoter/detractor split entirely per line 45.
2. **Summaries too long** — 14/47 mentions. High severity; undermines the time-saving value prop.
3. **No Salesforce integration** — 11/47 mentions. Hard blocker for Team plan sales orgs. "No Salesforce = no deal for Team plan" (line 27).
4. **Privacy/data concerns** — 8/47 mentions. Unanswered storage and auto-delete questions signal cancellation risk.
5. **Price-to-value for light users** — 7/47 mentions. "$15/month doesn't feel worth it" (line 29) is a subscription-audit signal.

### Segment Risk
- Pro users (NPS 29, n=38): highest churn risk
- Team users (NPS 52, n=9): more stable but Salesforce is a hard exit clause; small sample
- Free users: NOT represented in this survey

### High-Signal Quotes (all from feedback-q1-2026.md)
- "I can't trust the action items. I still have to go back and check every single one." (line 25)
- "I want bullet points, not an essay. Give me the 3 things that matter." (line 26)
- "We're a sales org. No Salesforce = no deal for Team plan." (line 27)
- "Where are recordings stored? Can I auto-delete after 30 days?" (line 28)
- "I use it twice a week. $15/month doesn't feel worth it." (line 29)

### Early Warning Language Patterns
- Loss of trust language ("I can't trust", "I still have to go back and check")
- Hard-blocker ultimatums ("no deal")
- Price-frequency rationalisation ("I use it twice a week, doesn't feel worth it")
- Unanswered data anxiety (storage/deletion questions surfaced in feedback, not resolved in-app)

### Retention Levers
1. Fix action item accuracy (highest ROI — converts detractors to promoters per line 47)
2. Ship Salesforce integration (removes hard exit clause for Team segment)
3. Surface data/privacy controls in-product (low effort, removes cancellation anxiety)

**Why:** These drivers are persistent across product context (company.md cites 34% error rate and 4.1% Pro monthly churn) and survey data — convergent signal.
**How to apply:** In any future feedback analysis or retention strategy work, anchor to these three levers as the baseline. Watch for action item accuracy improvement in future surveys as the leading indicator of NPS recovery.

### Source File Limitation (critical — read before quoting)
The survey aggregation table at lines 23–29 provides **one example verbatim per complaint theme**. Individual respondent transcripts are not available. When a task requires two distinct user quotes per driver, only one true user verbatim exists per theme. Analyst context from lines 45–47 can supplement but must be labelled clearly as analyst text, not user text. This limitation was surfaced and documented in the filed report.

### Reports Filed
- `outputs/churn-drivers-23-05-2026.md` — filed 23-05-2026, includes Priority Matrix, line citations, and data limitation notes
