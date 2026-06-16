# MeetFlow — Triangulated Feedback Report
**Generated:** 15-06-2026
**Sources:** User Interviews (07-user-interviews/), Q1 2026 Survey (06-user-feedback/), Churn & Business Signals (03-product-knowledge/company.md)

---

## Section 1: Triangulated Issues (2+ Sources) — Top Priorities

These issues have been independently confirmed by multiple data sources. Address these first.

---

### 1. Action Item Inaccuracy — Confirmed by 3/3 Sources

**Summary:** MeetFlow's AI fails to reliably identify and extract action items — missing implicit commitments, mislabelling priority, and producing a 34% error rate overall. Users who depend on action items as their primary task system lose trust in the product and cancel.

| Source | Evidence | File |
|--------|----------|------|
| User Interviews | Users spend 10–30 min/day correcting wrong or missing items; implicit commitments like "I'll circle back on that" are not captured; described as a daily trust breakdown | `interview-01-sarah-chen.md`, `interview-04-james-whitfield.md` |
| Q1 2026 Survey | 19/47 respondents (40%) flagged this as a top complaint. Exact phrase: "I can't trust the action items. I still have to go back and check every single one." | `06-user-feedback/feedback-q1-2026.md` |
| Churn Signals | Action item accuracy is cited as the top complaint driving Pro churn; 34% of action items are wrong or missing; survey states this driver "explains the gap between promoters and detractors almost entirely" | `03-product-knowledge/company.md`, `06-user-feedback/feedback-q1-2026.md` |

---

### 2. Summaries Too Long — Confirmed by 3/3 Sources

**Summary:** Meeting summaries are verbose, multi-paragraph outputs that users skim or ignore. The core value proposition — saving time — is undermined when users must read an essay to extract three key decisions. Smart Summaries v2 (Nov 2025) improved this by 30% but did not resolve it.

| Source | Evidence | File |
|--------|----------|------|
| User Interviews | Users want 3–4 bullets covering decisions and owners only; six-paragraph summaries are regularly skipped | `interview-03-priya-nair.md` |
| Q1 2026 Survey | 14/47 respondents (30%) cited this. Exact phrase: "I want bullet points, not an essay. Give me the 3 things that matter." | `06-user-feedback/feedback-q1-2026.md` |
| Churn Signals | Users who opened a summary and found walls of text stopped engaging and stopped paying; persists as a churn driver despite November 2025 improvements | `06-user-feedback/feedback-q1-2026.md` |

---

### 3. Missing Salesforce Integration — Confirmed by 3/3 Sources

**Summary:** Sales-heavy teams on the Team plan ($49/seat/month — the highest-value segment) cannot justify renewal without a Salesforce connection. Meeting notes and action items must be manually copied into CRM, creating daily admin waste and a hard switching trigger toward Fireflies.

| Source | Evidence | File |
|--------|----------|------|
| User Interviews | Estimated 10+ hours/day of admin waste across a single sales team manually copying notes; described as a blocker to expanding MeetFlow usage org-wide | `interview-04-james-whitfield.md` |
| Q1 2026 Survey | 11/47 respondents (23%) cited this. Exact phrase: "We're a sales org. No Salesforce = no deal for Team plan." | `06-user-feedback/feedback-q1-2026.md` |
| Churn Signals | Most-requested integration from sales-heavy teams; direct competitive pressure from Fireflies; cited in company overview as a current priority | `03-product-knowledge/company.md` |

---

### 4. Privacy and Data Control Gaps — Confirmed by 2/3 Sources

**Summary:** Users cannot find clear answers about where recordings are stored or how to auto-delete them. For enterprise-adjacent users recording sensitive meetings, unresolved data anxiety is a silent cancellation driver — and a hard blocker to enterprise contract expansion.

| Source | Evidence | File |
|--------|----------|------|
| User Interviews | No clear data retention policy, no on-prem storage option, no per-meeting recording exclusion — blocking a 120-seat enterprise contract | `interview-02-marcus-okafor.md` |
| Q1 2026 Survey | 8/47 respondents (17%) raised this. Exact phrase: "Where are recordings stored? Can I auto-delete after 30 days?" | `06-user-feedback/feedback-q1-2026.md` |
| Churn Signals | Not directly called out as a churn driver in company.md; enterprise tier launch (Q2 2026) depends on resolving SSO, audit logs, and on-prem storage — indirectly corroborated | — |

---

## Section 2: Source-Specific Issues (1 Source Only) — Watch List

These issues appeared in only one data source. They may be real but require corroboration before prioritization.

---

### Price-to-Value Mismatch for Light Users
- **Source:** Q1 2026 Survey (Worker B)
- **Evidence:** 7/47 respondents (15%) questioned value at $15/month. Exact phrase: "I use it twice a week. $15/month doesn't feel worth it."
- **File:** `06-user-feedback/feedback-q1-2026.md`
- **Recommended next step:** Check interview transcripts for any mention of pricing reluctance or value justification; add a pricing satisfaction question to the next survey wave. This is a packaging/monetization signal, not a product quality signal — escalate to leadership if corroborated.

---

### Implicit Commitments Not Captured
- **Source:** User Interviews (Worker A)
- **Evidence:** Phrases like "I'll circle back on that" or "let's think about revisiting pricing" are treated as discussion points, not action items — captured as a distinct failure mode from general action item inaccuracy.
- **File:** `interview-01-sarah-chen.md`
- **Recommended next step:** This is likely a sub-problem of Issue 1 (Action Item Inaccuracy) but warrants its own test in the next interview round to assess whether users distinguish it from general accuracy failures. If yes, it may need a dedicated NLU model improvement.

---

## Synthesis Note

All three sources converge on the same two core problems: action item inaccuracy (34% error rate, mentioned by 40% of survey respondents, described as a daily trust failure in interviews, and identified as the leading churn driver) and summary verbosity (30% of survey respondents, surfaced independently in interviews and churn data). These are not perception problems — they are reliability failures in MeetFlow's core AI output, and they fall squarely within the AI Intelligence pillar. Salesforce integration is the third high-confidence issue and the strongest retention lever for the highest-value Team plan segment, but its delivery is already roadmapped for May 2026. Privacy and data control sits at 2/3 sources and is a gating condition for enterprise expansion in Q2 2026. The only single-source signal worth watching is price sensitivity among light users, which could indicate a need for a usage-based or tiered pricing model — but this needs corroboration before it enters the prioritization queue.
