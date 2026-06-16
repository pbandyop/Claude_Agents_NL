# Smart Follow-Up PRD — Pressure Test
**Date:** 23-05-2026
**PRD source:** `08-product-features/01-smart-follow-up/prd-smart-follow-ups.md`
**Method:** 3-agent debate (Engineering Lead, Design Lead, Sales/GTM Lead) — 2 rounds

---

## The Debate

### Round 1

---

**Engineering Lead**

1. **The Scoring v2 dependency is already broken.** The PRD says labeling must start by 25-03-2026 or April GA slips. That gate missed by nearly three months. The timeline still lists "Scoring v2 ships: March 2026" as a future event and the PRD status is still Draft. Before this goes to eng planning, the PM must answer: what is the actual current state of Scoring v2, and which of the three listed gaps (implicit commitments, multi-person items, conditional actions) are still open?

2. **"Draft accepted" is not a real metric.** What counts as accepted — sent without editing, sent after editing one word, copied to clipboard? An edited draft could mean the AI was directionally right or completely wrong. If instrumented incorrectly, 90 days of data will tell us nothing actionable about model quality.

3. **"Send via email" is load-bearing and completely unspecified.** If this means OAuth with Gmail and Outlook, that is a multi-sprint platform project with auth token refresh, bounce handling, and rate limits across two different APIs. The PRD treats it as equivalent to "copy to clipboard." If true send-from-MeetFlow, this needs a dependency on Dana Rivera's Platform team and a realistic effort estimate not bundled into April.

4. **The 80% accuracy target has no basis and no owner.** Where does 80% come from — a model eval on labeled test data, or a round number in a PRD? And who owns the monthly 200-meeting labeled audit? "Needs an ML owner" is an open headcount decision dressed as a dependency. Engineering cannot commit to an accuracy trajectory without both.

5. **No error recovery flow for wrong sent emails.** At 66% baseline accuracy, roughly 1 in 3 items will contain an error. At 30% weekly adoption across 3,000 Pro and Team users, that is hundreds of bad emails per week to external recipients. The review screen mitigates but does not eliminate. What is the retraction or correction flow? What is the escalation path? No stance defined.

---

**Design Lead**

1. **The collapsed/expanded pattern assumes confidence equals importance.** A 72% confidence item assigned to the CEO matters more than a 40% trivial scheduling item. Optimizing for review speed over decision quality means a Sarah Chen who trusts collapsed items will eventually send the wrong action item to an executive. The PRD doesn't address what happens when that trust breaks.

2. **"Under 2 minutes" is a vanity benchmark.** It's derived from comparison to Sarah's 30-minute manual process, not from testing the actual review screen. It breaks entirely with 8 Needs Review items, an external recipient list, or any edit. No user testing cited.

3. **Recipient auto-detection is the highest-risk UX assumption in the PRD — and gets one sentence.** How are recipients determined? Calendar attendees? Transcript speakers? Both? What about external consultants who were present but not on the invite? Sending a follow-up with action items to someone who wasn't in the meeting is a data exposure incident, not a UX bug. This deserves its own edge case section.

4. **The accessibility claim is undershooting and overstating simultaneously.** WCAG Level A is the floor, not a design achievement. The PRD says nothing about 2.1.1 keyboard navigation, 4.1.2 name/role/value for collapsed/expanded states, or focus management when the review screen opens. "All confidence states readable by screen readers" is an assertion, not a spec.

5. **Priya's use case is structurally incompatible with the review screen.** The review screen is designed for Sarah's high-volume flow. Priya logs in occasionally, values simplicity, and won't remember confidence labels between sessions. The PRD lists three personas but designs one flow and assumes it serves all three.

---

**Sales / GTM Lead**

1. **The value prop is buried in a feature list.** "Drafts a follow-up email" doesn't sell anything. The pitch is: "34% of your action items are wrong right now, and nobody follows up on the ones that are right." A demo that opens with that converts. A demo that opens with a review screen and a confidence tag does not.

2. **Enterprise is locked out at launch, but they're the ones who care most.** The personas listed — Chief of Staff, Head of Product, Engineering Manager — are enterprise-adjacent. Scoping enterprise out until June is not a staged rollout. It is a six-month delay on the best evangelism channel.

3. **The Free tier cap (5 drafts/month) actively kills word-of-mouth.** Free users are the trial surface for Pro. If a junior PM hits the cap in the first busy sprint week and bounces, that is a lost conversion. Either make the cap generous enough to feel the value, or cut the Free tier feature and make this Pro-only at launch.

4. **No Salesforce at launch is a competitive own-goal.** The PRD names Fireflies as the direct competitor and Salesforce as the most-requested integration from sales-heavy teams. Smart Follow-Up without Salesforce hands Fireflies a clean counter: "MeetFlow does email drafts. We close your CRM loop."

5. **60% acceptance rate is a sandbagged metric sales can't use.** It means 4 in 10 drafts are thrown out or heavily edited — built on 66% accurate action items. Early adopters who get bad drafts will tell their networks. That is a trust regression, not a launch win.

---

### Round 2

---

**Engineering Lead (responding to Design and GTM)**

1. **Design is right on recipients, and both critiques understate the severity.** Wrong action item plus wrong recipient sent to someone outside the company is not a support ticket — it is a potential GDPR or DPDP incident depending on meeting content. The PRD scopes privacy review only to the feedback loop, not the send flow itself. Recipient inference needs its own privacy gate before Phase 1 dogfood, not just before GA.

2. **GTM's free tier cap concern has an infrastructure dimension they didn't price.** Draft generation is an LLM call per meeting on top of compute-heavy Scoring v2. 12,000 Free users at even 20% weekly activation is 2,400 LLM calls per week at zero revenue. Before GTM argues the cap is too low, product needs to publish unit economics of a draft generation so the cap is set by cost tolerance, not by an arbitrary number. Engineering can instrument cost per call in beta.

3. **Priya vs. Sarah is a data modeling problem, not just a UX problem.** Sarah has many low-stakes items across many short meetings. Priya has fewer items with explicit owner attribution and cross-team dependencies. If the draft template is a single schema, it will be structurally wrong for Priya regardless of how the UI is tuned. The PRD needs either multiple draft templates or an explicit descoping of Priya's use case for launch.

4. **There is no versioning model for sent drafts — and both critiques missed it.** The PRD says "confirmation log saved to meeting record." That is a timestamp and a status flag — it is not a record of what was actually sent. If a user edits the draft before sending, the meeting record shows the AI-generated version, not the sent version. Three weeks later, a dispute about what was committed shows MeetFlow's log and the sent email contradicting each other. The accountability gap this feature is supposed to close is recreated in the audit trail.

---

**Design Lead (responding to Engineering and GTM)**

1. **Agree on the metric ambiguity — and design owns part of the failure.** "Send" and "Send with edits" are currently the same button. There is no design affordance distinguishing an unmodified approval from an edited one. Engineering is right these are different signals. Design needs to track edit state explicitly (dirty vs. clean draft) or split send into two distinct paths. This is a blocking UX requirement, not a metrics instrumentation problem.

2. **The error recovery gap is a trust problem, not just a technical recovery flow.** The PRD has no undo, no recall, no sent-items audit trail. At Phase 3 scale with external recipients, a single high-profile misfire — wrong deliverable to a client, wrong deadline to a partner — is a churn event and a brand incident simultaneously. A sent-email log inside MeetFlow is required before external send is enabled.

3. **GTM's free tier cap instinct is right; their solution (raise the cap) is wrong.** Five drafts is too few for Priya to build a habit, but a hard cap creates an arbitrary cliff with no graceful degradation. The right design is degraded-not-blocked: drafts still generate, but send is gated. The user feels the value, hits the gate at the moment of intent, and upgrades from a position of wanting the feature — not from being locked out before they understood it.

4. **Both Engineering and GTM missed multi-attendee draft ownership.** Smart Follow-Up assumes one sender, one draft, one recipient list per meeting. In any Team account, multiple attendees may want to send their own follow-up to different subsets of recipients. What happens when two attendees open the review screen for the same meeting? Do they see the same draft? Can both send? Do recipients get two emails? This is the default meeting structure for the personas the PRD explicitly names.

---

**Sales / GTM Lead (responding to Engineering and Design)**

1. **Engineering's email send scope problem is a demo-killer, not just a scope problem.** "Send directly from MeetFlow" is the money moment in a 5-minute sales demo. If that button actually means "copy to clipboard and paste into Gmail yourself," every prospect in the room mentally downgrades this from AI assistant to fancy notes app. Either ship the feature or cut the copy from the demo script and the feature list. A half-shipped send flow damages the perception of the whole product.

2. **Design's recipient risk is a sales liability, not just a UX concern.** Wrong recipient plus AI-drafted email containing meeting content is not a support ticket. It is a data exposure incident that a prospect's legal team will ask about in a security review. One publicized incident ends enterprise sales cycles before they start. A confirmed-recipient gate — not a tooltip, not a warning banner — is required before GA.

3. **The edited vs. accepted distinction matters for positioning, not just instrumentation.** If 60% of drafts are sent unedited, that is a compelling efficiency story. If 60% are sent after heavy editing, that is a human-correction tax a competitor will use against us. Sales needs a clean number: "60% of drafts sent as-is within 60 days" is a number worth leading with. "60% acceptance rate" with no edit-depth qualifier fails under scrutiny in a procurement call.

4. **Priya's use case being incompatible is a segmentation problem GTM needs to resolve now.** If the review screen is optimized for Sarah and Priya gets a friction-heavy experience she doesn't need, then the Slack digest angle in the PRD is doing positioning work the product doesn't back up. That means two separate demo scripts, potentially two separate talk tracks. This needs to be a deliberate choice — not discovered during an enterprise pilot when a Chief of Staff files a support ticket saying the tool feels designed for someone else.

---

## Lead's Synthesis

### Top 5 Issues to Fix Before the Eng Walkthrough

**1. Recipient auto-detection is unspecified and is a launch blocker.**
Three reviewers converged on this independently. The PRD gives it one sentence. The failure mode — wrong recipient receiving AI-drafted meeting content — is a data exposure incident (GDPR/DPDP risk per Engineering), a sales liability that ends enterprise cycles (GTM), and a trust-destruction event worse than any accuracy problem (Design). This needs its own section: how recipients are inferred, the edge case list, what the confirmed-recipient gate looks like, and a privacy sign-off before Phase 1 dogfood — not Phase 3 GA.

**2. "Send via email" needs a clear definition before engineering estimates any work.**
If it means OAuth with Gmail and Outlook, it is a multi-sprint Platform dependency that cannot land in April. If it means mailto/clipboard copy, the demo script must be rewritten — because "send directly from MeetFlow" as currently written will be the headline feature claim and it will not be true. Resolve this in the next 48 hours. One sentence. No ambiguity.

**3. Define "draft accepted" before instrumentation is built.**
The primary success metric is unmeasurable as written. Design confirmed "Send" and "Send with edits" are the same button — there is currently no way to distinguish a clean approval from a correction. The fix is a dirty/clean draft state tracked from the moment the user makes their first edit. This needs to be a blocking requirement on the review screen spec, not a post-launch instrumentation task.

**4. The sent-draft version must be stored, not just a sent flag.**
The confirmation log records AI output. The sent email records what the human actually approved. If they diverge — and they will, because users edit — MeetFlow's accountability log contradicts the email in any dispute. Store the final sent content in the meeting record. This is the accountability infrastructure the feature is supposed to provide. Without it, the feature promise is hollow.

**5. Multi-attendee draft ownership is undefined and will break Team accounts on day one.**
One canonical draft per meeting doesn't work when multiple attendees want to send to different recipient subsets. The PRD explicitly names Team tier as a target. Decide: one draft, one sender per meeting (and document the UX for who owns it when multiple attendees open the screen), or multiple drafts with explicit ownership assignment. Either answer is acceptable. No answer ships a broken Team experience.

---

### 3 Questions I Need Answers to Before the Meeting

**1. What is the actual current state of Action Item Scoring v2?**
The PRD's hard gate was 25-03-2026. It is now 14-06-2026. The timeline section still lists March 2026 as future. Before this goes to eng planning, confirm: has Scoring v2 shipped? If yes, update the PRD. If no, the April GA date is already moot and the PRD needs a new target date before the walkthrough. Engineering will not plan against a timeline that has already expired.

**2. What does "send via email" actually mean in the April release?**
OAuth from MeetFlow, or copy-to-clipboard / mailto link? This single answer changes the Platform dependency, the effort estimate, the demo script, and the GTM positioning. It cannot remain ambiguous going into eng planning.

**3. What are the unit economics of one draft generation call?**
The Free tier cap, the cost of raising it, and the sustainability of the feedback loop all depend on knowing what a draft costs to generate (LLM call + Scoring v2 compute). Engineering can instrument this in beta, but the cap decision needs to be made before GA. Confirm who owns this number — ML team, Platform, or Finance — and when it will be available.

---

### 1 Thing in the PRD That's Strong and Should Stay

**The phased rollout with explicit gate criteria.**
No reviewer attacked it. The structure — internal dogfood with a defined regression trigger, power-user cohort with a quantified accuracy gate, enterprise explicitly excluded until audit logging ships — is the right way to ship an ML-powered feature that touches external communications. The rollback trigger (confirm/dismiss ratio drops below v1 baseline for 48 hours) is specific and actionable. The enterprise exclusion rationale (AI-drafted business comms without audit trails = compliance risk) is correctly argued. Keep this section intact. Tighten everything around it.

---

*Source: `08-product-features/01-smart-follow-up/prd-smart-follow-ups.md`. All critique positions generated by role-playing subagents across 2 debate rounds. No metrics invented.*
