---
name: meetflow-triangulation-patterns
description: Recurring issue themes, source alignment patterns, and terminology mappings discovered across MeetFlow feedback triangulation runs
metadata:
  type: project
---

## High-Confidence Issue Themes (confirmed 3/3 sources, as of 15-06-2026)

**1. Action Item Inaccuracy**
All three sources (user interviews, Q1 2026 survey, churn signals) independently confirm this as the top product problem. 34% error rate. 40% of Q1 survey respondents flagged it. Described as "explains the gap between promoters and detractors almost entirely" in the feedback file. Falls in the AI Intelligence pillar.

**Why:** This is a reliability failure in MeetFlow's core AI output — not a perception issue.
**How to apply:** Treat any new research or sprint planning around action items as high-priority validation, not discovery. The problem is confirmed — the open question is solution design.

---

**2. Summary Verbosity**
All three sources confirm that summaries are too long. Smart Summaries v2 (Nov 2025) improved this by 30% but did not resolve it. 30% of Q1 survey respondents still cite it.

**Why:** The value proposition is time-saving; verbose summaries undermine it directly.
**How to apply:** Any AI Intelligence work on summaries should target conciseness as a primary metric, not just accuracy.

---

**3. Salesforce Integration Gap**
Confirmed 3/3. Hard blocker for Team plan ($49/seat/month) sales-heavy customers. Roadmapped for May 2026. Direct competitive threat from Fireflies.

**Why:** This is the highest-revenue-risk issue for the Team plan segment.
**How to apply:** Treat as Dana Rivera (Platform & Integrations) territory but flag in any retention or churn analysis.

---

## Terminology Mappings (same issue, different words across sources)

- "Action items wrong or missing" (survey) = "Action item inaccuracy" (interviews) = "34% error rate" (company.md) → all one issue
- "Implicit commitments not captured" (interviews) = sub-category of action item inaccuracy, not a separate issue
- "Summaries too long" (survey) = "six-paragraph summaries get skipped" (interviews) → same issue

---

## Source-Specific Signal Patterns

- **07-user-interviews/** tends to surface granular failure modes (implicit commitments, per-user workarounds) and enterprise blockers (data retention, contract risk) that the survey misses.
- **06-user-feedback/feedback-q1-2026.md** surfaces breadth (% of respondents) and verbatim user language — best for stakeholder communication.
- **03-product-knowledge/company.md** is the authoritative source for churn rate (4.1% monthly Pro churn) and action item error rate (34%) — use these as baseline metrics, not estimates.

---

## Single-Source Signals to Watch

- **Price-to-value mismatch for light users** — survey only (15% of respondents, 7/47). Not yet corroborated in interviews or churn data. Monitor in next research wave.
- **Privacy/data control** — 2/3 sources (interviews + survey). Missing from company.md churn discussion but indirectly corroborated by enterprise tier Q2 2026 roadmap dependency.

[[meetflow-triangulation-patterns]]
