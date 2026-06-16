# PRD: Smart Follow-Up

**Pillar:** AI Intelligence
**Owner:** Senior PM, AI Intelligence
**Target GA:** April 2026
**Status:** Shipped (April 2026) — this document is the canonical one-page spec

---

## Problem

34% of action items MeetFlow extracts are wrong or missing (per `03-product-knowledge/company.md`). Even when the extraction is correct, users have no reliable signal about which items to trust. The result: power users like Sarah Chen spend up to 30 minutes per day manually verifying outputs that should take 2 minutes to review. Action items are the single most-cited complaint in Q1 2026 survey data — 19 of 19 open-text mentions (per `06-user-feedback/feedback-q1-2026.md`).

Pro monthly churn is 4.1% (per `04-strategy/product-vision.md`). The Q1 2026 survey finding is direct: the gap between promoters and detractors is explained almost entirely by action item accuracy. Fixing follow-up reliability converts detractors without requiring the core product to change.

---

## Who It's For

Three personas, three distinct needs:

- **Sarah Chen** (Head of Product, Pro) — runs 8–10 meetings per day, uses AI-generated action items as her primary task list, currently double-checks every output manually. Upgrade to Team plan (8 seats, $4,700/yr) is blocked entirely by accuracy, not price. See `05-user-personas/sarah-chen.md`.
- **Marcus Okafor** (Engineering Manager, Enterprise) — a privacy-focused skeptic who will not approve any feature that sends data without explicit review. His internal detractor status is a renewal risk. See `05-user-personas/marcus-okafor.md`.
- **Priya Nair** (Chief of Staff, Pro) — attends 2–3 meetings per week, distributes outputs via Slack digest, never opens the dashboard. High churn risk; low switching cost. See `05-user-personas/priya-nair.md`.

---

## What It Does

Smart Follow-Up drafts a follow-up email after each meeting using the AI-generated summary and extracted action items. It surfaces a confidence label on every item — **Ready** (model confidence >= 70%) or **Needs review** (< 70%) — and requires explicit user approval before anything is sent.

Core capabilities at GA:
- Automated draft generation within 2 minutes of meeting end
- Review screen with confidence-labeled action items, outbound data preview, and per-item edit/delete/approve controls
- Send via email, post to Slack, or export to Notion
- Low transcript quality banner when audio fidelity falls below threshold
- Jira and Linear export ship May 2026 as fast-followers

**Confidence vocabulary is unified.** One label pair — Ready / Needs review — applies across every surface: review screen, Slack digest, Notion export. No channel-specific variants.

---

## Plan Availability

| Plan | What they get |
|------|--------------|
| Free | Draft generated, no confidence scores, max 5 drafts/month |
| Pro | Full feature: confidence labels, unlimited drafts, all export channels |
| Team | Full feature plus team-wide analytics (sent rate, edit rate by team) |

Source: aligned with tier structure in `03-product-knowledge/product.md`.

---

## User Stories (Key)

- **As Sarah Chen**, I want a follow-up email drafted automatically after each meeting so that I don't spend time writing summaries for 8–10 meetings per day.
- **As Sarah Chen**, I want low-confidence action items flagged visually so that I know exactly what to review before sending.
- **As Marcus Okafor**, I want to review and approve every draft before it sends so that no email leaves on my behalf without my explicit action.
- **As Priya Nair**, I want to post the follow-up draft to Slack from the digest link so that I don't have to open the MeetFlow dashboard.

Full story set in `08-product-features/01-smart-follow-up/user-stories-smart-follow-ups.md`.

---

## What We're NOT Building

- Automatic sending — every draft requires explicit user approval
- Calendar integration or scheduling of follow-up calls
- Custom email templates beyond the default layout
- Multi-language support — English only at launch
- Re-processing of historical meetings
- Jira and Linear export at GA (May 2026 fast-follow)
- Salesforce sync (out of scope for this release)
- Enterprise pilot inclusion at April GA — the three active pilots are deferred to after Enterprise GA (June 2026) when audit logging ships (Tomás's scope). Shipping AI-drafted business comms to enterprise accounts without audit trails creates compliance risk.

---

## Success Metrics

| Metric | Baseline | Target | Timeframe |
|--------|----------|--------|-----------|
| Follow-up draft acceptance rate (sent without major edits) | 0% (new) | 60% | 90 days post-GA |
| Action item accuracy in sent follow-ups | 66% | 80% | End of Q2 2026 |
| Smart Follow-Up adoption (Pro users generating >= 1 draft/week) | 0% | 30% | 60 days post-GA |
| Support tickets: missing/wrong action items | Q1 2026 baseline | -25% | Q2 2026 |

Accuracy is measured two ways: (1) user confirm/dismiss ratio as a real-time proxy; (2) monthly labeled audit of 200 randomly sampled meetings by the ML team — this is the source of truth for the 80% target.

OKR alignment: directly supports O1 KR1 (action item accuracy to 80%) and O1 KR3 (Smart Follow-Up adoption at 40% Pro) per `04-strategy/okrs-q2-2026.md`. Indirectly supports O3 KR1 (Pro churn to 2.5%) and O3 KR2 (NPS to 45).

---

## Dependencies

- **Action Item Scoring v2** must ship first — it powers the Ready / Needs review logic. Hard gate: labeling of new data for implicit, multi-person, and conditional action items must be confirmed started by 25-03-2026 or April GA slips.
- **ML audit ownership** — the monthly 200-meeting labeled audit needs a named ML owner and tooling confirmed before beta. Not a future enhancement.
- **Privacy review** — Scoring v2 logs confirm/dismiss actions as training data. For Team users, confirm with Tomás whether this includes meeting content and whether it meets data retention policy before beta.
- **Transcript quality ceiling** — Transcript Accuracy v2 (Aisha, June 2026) ships after this feature. Noisy-environment transcripts (~80% accuracy) cap action item quality in the interim; the low-quality banner mitigates user trust impact.

---

## Rollout Strategy

Phased rollout, feature-flagged from day one.

| Phase | Audience | Gate to proceed |
|-------|----------|-----------------|
| 1. Internal dogfood | MeetFlow employees | No regressions vs v1 confirm/dismiss |
| 2. Pro power users | Top 10% Pro by meeting volume | Confirm rate >= 75%, no P0 bugs |
| 3. All Pro + Team (excl. enterprise pilots) | All paid non-enterprise | Confirm rate holds, support tickets stable |
| 4. Free tier | All users | No gate — expand after paid tiers stable |
| 5. Enterprise pilots | Three active pilots | After June 2026 Enterprise GA, Tomás sign-off |

Rollback trigger: confirm/dismiss ratio drops below v1 baseline for 48 hours, or P0 bug in draft generation.

---

## Sources

- `03-product-knowledge/company.md` — ARR, user counts, action item accuracy baseline, churn rate
- `04-strategy/product-vision.md` — success metric baselines
- `04-strategy/okrs-q2-2026.md` — Q2 OKR alignment
- `05-user-personas/sarah-chen.md`, `marcus-okafor.md`, `priya-nair.md` — persona detail
- `06-user-feedback/feedback-q1-2026.md` — NPS score, complaint frequency data
- `08-product-features/01-smart-follow-up/prd-smart-follow-ups.md` — source PRD
- `08-product-features/01-smart-follow-up/user-stories-smart-follow-ups.md` — full story set
