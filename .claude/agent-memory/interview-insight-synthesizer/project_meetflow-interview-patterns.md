---
name: meetflow-interview-patterns
description: Recurring pain categories, persona-to-pain mappings, and structural conventions observed across MeetFlow user interview transcripts
metadata:
  type: project
---

## Recurring Pain Categories (Batch 1: Jan–Feb 2026, 4 transcripts)

These themes emerged from the first full synthesis pass across all four interviews in 07-user-interviews/:

1. **Action Item Inaccuracy and AI Output Trust** — appeared in 3 of 4 interviews; the single most cross-persona pain. Specific failure mode: implicit commitments and strategic decisions are missed; low-stakes direct-command phrasing is caught. Confidence score calibration is mistrusted.

2. **Missing Workflow Integration (CRM/Salesforce)** — appeared in 2 of 4 interviews. Sales personas feel this acutely; single-integration casual users (Slack) have a related fragility.

3. **Enterprise Data Governance and Privacy** — appeared in 1 of 4 interviews (Marcus Okafor, Engineering Manager, 120-seat account). Structural objection: SOC 2, on-prem storage, configurable auto-delete, meeting exclusion. Not resolvable by AI feature work.

4. **Low Adoption from Top-Down IT Deployment** — 1 of 4. Distinct from privacy: the tool runs ignored because nobody asked for it; teams have existing processes.

5. **Pricing Mismatch and Switching-Cost Fragility** — 1 of 4. Casual users feel overpriced; Team plan ($49/seat) non-starter for small companies. Notion bundling is the latent substitution threat.

## Persona-to-Pain Mappings

- **Power users (Sarah Chen, Head of Product):** Action item accuracy is the primary pain. Implicit commitment detection is the key gap. Trust erosion cascades to new feature non-adoption. Highest ARPU potential — conversion blocked by accuracy.
- **Enterprise skeptics (Marcus Okafor, Engineering Manager):** Privacy and data governance are the sole concerns. AI quality is irrelevant to them. Churn driven by compliance gaps, not feature gaps.
- **Casual / single-integration users (Priya Nair, Chief of Staff):** Low depth, high satisfaction, vulnerable to bundling by incumbent tools (Notion). Retention is fragile and single-threaded.
- **Sales directors (James Whitfield):** CRM integration is non-negotiable. Action item accuracy matters in a different dimension — client relationship damage, not personal workflow. Fireflies is the active competitive alternative.

## Transcript Format Conventions

- Files named: `interview-0N-firstname-lastname.md`
- Speaker label: Interviewer (Aman Parmar) implicit; user quotes presented as block quotes (> "...")
- Structure: Context block → Key Themes with sub-headers → Researcher Notes
- Verbatim quotes are in Markdown blockquote format; treat these as citable

## Themes That Were Borderline Singleton

- "Summaries too long" (priya-nair) — merged into Theme 1 (AI Output Trust) because it represents AI output quality failure, not a separate UX category
- "Notion bundling threat" (priya-nair) — merged into Theme 5 (Pricing/Switching-Cost) because competitive substitution risk is amplified by low switching costs and price sensitivity

## Key Synthesis Dates

- Batch 1 interview dates: 14-01-2026 to 04-02-2026
- Synthesis run: 15-06-2026
- Output file: outputs/interview-synthesis-15-06-2026.md

**Why:** Institutional memory to avoid re-deriving these persona mappings and merge decisions in future synthesis passes.
**How to apply:** When a new batch of interviews arrives, check whether the same five themes recur or whether new categories emerge. Use the persona-to-pain map to predict which pain categories to look for based on the interviewee's role.
