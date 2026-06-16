# Churn Pattern Analysis — Q1 2026 NPS Survey

**Source file:** `06-user-feedback/feedback-q1-2026.md`
**Analysis date:** 14-06-2026
**Survey period:** January 5–19, 2026
**Respondents:** 47 (Pro and Team plan users only)

---

## 1. Top Churn Drivers

---

### Churn Driver #1: Action Items Are Wrong or Missing

**Frequency:** `[FREQ: HIGH]` — Widespread (19 of 47 respondents)
**Severity:** `[SEV: CRITICAL]` — Show-stopper

**Why it drives churn:** Users who rely on action items as their task system cannot operate when 34% of items are wrong or missing. Trust breaks, and without trust there is no retention.

**Supporting Quotes:**

> "I can't trust the action items. I still have to go back and check every single one."
— *06-user-feedback/feedback-q1-2026.md, line 25*

> "The gap between promoters and detractors is explained almost entirely by action item accuracy. Detractors rely on action items as their task management system and get burned by the 34% error rate."
— *06-user-feedback/feedback-q1-2026.md, lines 45–46*

---

### Churn Driver #2: Summaries Are Too Long

**Frequency:** `[FREQ: HIGH]` — Widespread (14 of 47 respondents)
**Severity:** `[SEV: HIGH]` — Blocking

**Why it drives churn:** If summaries do not save time, the core value proposition collapses. Users who feel MeetFlow produces walls of text will stop reading — and stop paying.

**Supporting Quote:**

> "I want bullet points, not an essay. Give me the 3 things that matter."
— *06-user-feedback/feedback-q1-2026.md, line 27*

---

### Churn Driver #3: Missing Salesforce Integration

**Frequency:** `[FREQ: MEDIUM]` — Recurring (11 of 47 respondents)
**Severity:** `[SEV: CRITICAL]` — Show-stopper (for Team/sales orgs)

**Why it drives churn:** Sales-heavy Team plan buyers have stated this as a hard blocker. Without Salesforce, MeetFlow cannot justify Team plan pricing for the most commercially valuable segment.

**Supporting Quote:**

> "We're a sales org. No Salesforce = no deal for Team plan."
— *06-user-feedback/feedback-q1-2026.md, line 28*

---

### Churn Driver #4: Privacy and Data Concerns

**Frequency:** `[FREQ: MEDIUM]` — Recurring (8 of 47 respondents)
**Severity:** `[SEV: HIGH]` — Blocking

**Why it drives churn:** Users who cannot answer where their recordings are stored will not feel safe continuing to record sensitive meetings. Unanswered data questions lead to silent cancellations.

**Supporting Quote:**

> "Where are recordings stored? Can I auto-delete after 30 days?"
— *06-user-feedback/feedback-q1-2026.md, line 29*

---

### Churn Driver #5: Price-to-Value Mismatch for Light Users

**Frequency:** `[FREQ: LOW]` — One-off (7 of 47 respondents)
**Severity:** `[SEV: MEDIUM]` — Annoying

**Why it drives churn:** Light Pro users do not perceive enough value to justify $15/month. This signals a feature-gating or pricing tier problem, not a product quality problem.

**Supporting Quote:**

> "I use it twice a week. $15/month doesn't feel worth it."
— *06-user-feedback/feedback-q1-2026.md, line 30*

---

## 2. User Segment Breakdown

| Segment | NPS | n | Risk Level |
|---------|-----|---|------------|
| Pro users | 29 | 38 | HIGH |
| Team users | 52 | 9 | LOW-MEDIUM |

**Source:** *06-user-feedback/feedback-q1-2026.md, lines 53–58*

**Pro users are the highest-risk segment.** Their NPS is 29 — well below Team users at 52. They represent 38 of the 47 survey respondents and map directly to the two dominant complaints: action item accuracy and summary length. These are users who pay $15/month and expect reliable AI output. When accuracy fails them, nothing else compensates.

**Team users are more stable** but carry a concentrated, high-stakes risk: the Salesforce integration gap. A single sales-org cancellation at $49/seat/month represents outsized ARR impact. The sample size of 9 is too small to generalise — treat Team NPS of 52 as a tentative signal, not a firm baseline.

**Free users are not represented in this survey.** The survey was limited to Pro and Team plan respondents. Free-tier churn signals are not observable from this data source.

---

## 3. Early Warning Signals

These language patterns appear in the feedback and indicate users who are approaching cancellation, even without an explicit "I'm going to cancel" statement.

**Signal 1 — Loss of trust language**
Phrases like "I can't trust" and "I still have to go back and check every single one" signal that a user has stopped relying on MeetFlow for a core workflow. Users who verify every output manually have effectively found workarounds. Workarounds precede cancellation.
- Source: *06-user-feedback/feedback-q1-2026.md, line 25*

**Signal 2 — Hard blockers stated as non-negotiables**
"No Salesforce = no deal for Team plan" is not a feature request. It is an ultimatum. Users who frame a missing feature as a deal-breaker are expressing a cancellation intention, not a preference.
- Source: *06-user-feedback/feedback-q1-2026.md, line 28*

**Signal 3 — Price-value rationalisation**
"I use it twice a week. $15/month doesn't feel worth it" is a user auditing their subscription. When users start comparing cost to usage frequency, they are one billing cycle from cancelling.
- Source: *06-user-feedback/feedback-q1-2026.md, line 30*

**Signal 4 — Unanswered data questions**
"Where are recordings stored? Can I auto-delete after 30 days?" represents unresolved anxiety. Users asking this in a feedback survey have not found the answer in-app or in docs. Unresolved trust questions become cancellation reasons.
- Source: *06-user-feedback/feedback-q1-2026.md, line 29*

---

## 4. Top 3 Retention Levers

**Lever 1: Fix action item accuracy**
19 of 47 respondents flagged this. The survey directly states it explains the gap between promoters and detractors (line 45). The file also confirms: "Fixing action item accuracy doesn't just improve NPS — it converts detractors into promoters because the underlying product value (time savings) is already proven" (line 47). This is the single highest-ROI retention action available.

**Lever 2: Ship Salesforce integration**
11 of 47 respondents raised this. The Team segment is commercially the highest-value tier at $49/seat/month. Sales-org accounts have stated it as a hard blocker. Closing this gap removes the explicit exit clause for the most lucrative buyers. (Salesforce integration is already roadmapped for May 2026 per project context.)

**Lever 3: Surface data and privacy controls in-product**
8 of 47 respondents raised storage and deletion questions. These users are not asking for new features. They need existing controls (or clearer documentation of them) to be discoverable. A low-cost, high-impact retention action: add in-app visibility to where recordings are stored and allow users to configure auto-delete from within the product.

---

## Analytical Caveats

- Survey respondents are Pro and Team users only. Free-tier churn is not represented.
- Team plan n=9 is too small to draw segment-level conclusions with confidence.
- The survey was conducted in January 2026. Some drivers (Salesforce, summary length) may have shifted given the fictional now of 14-06-2026.
- All metrics and quotes above are drawn verbatim from `06-user-feedback/feedback-q1-2026.md`. No figures have been invented or extrapolated.
