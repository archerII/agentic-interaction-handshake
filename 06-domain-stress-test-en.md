# Agentic Interaction Handshake

## Domain stress test and consent-fatigue analysis

**Status:** working analysis — tests the "domain-neutral" claim and the user-attention economics of the pattern
**Method:** walk two deliberately non-commerce scenarios through the full AIH concept set at low depth. For each concept, record: *carries weight* / *degenerates* / *breaks*. Then model the expected number of Trusted-Decision-Surface (TDS) events in the reference phone purchase and define an escalation budget.

---

## Part 1 — Scenario A: third-party meeting scheduling

**Intent:** "Schedule a 60-minute meeting with Dr. K's office in the next two weeks, mornings preferred, never before 8:00, don't reveal my other appointments, reschedulable up to 24h before."

| AIH concept | Fit | Notes |
|---|---|---|
| Private User Mandate | **carries weight** | Availability windows, disclosure limits ("don't reveal my calendar"), rescheduling tolerance map naturally |
| Progressive disclosure | **carries weight** | The core value here: the agent proves availability of specific slots without exporting the calendar — D1 in its purest form |
| Interaction Contract | **carries weight, thinner** | The "contract" is a held slot with cancellation terms; versioning matters (slot changes) |
| Material change | **carries weight** | Slot moved outside the preferred window = material; ±15 min = envelope |
| Claim stratification | **degenerates** | Few claims need assurance levels; "slot is available" is a single system commitment |
| Saga / compensation | **degenerates** | Single participant, trivially reversible (cancel); no compensation machinery needed |
| Completion receipt | **carries weight, thinner** | Confirmed invite = receipt; but no payment/order reconciliation problem |
| Elevated authorization / TDS | **mostly unnecessary** | Low consequence; the initial mandate authorization suffices for the whole task |
| Incentive provenance | **degenerates** | No economic conflict in the loop |

**Finding:** the privacy/mandate half of AIH (D1, D2) generalizes cleanly; the execution half (saga, receipts, evidence policies, incentive provenance) is dead weight here.

## Part 2 — Scenario B: ongoing service (health appointment series / subscription)

**Intent:** "Book and manage my physiotherapy: 8 sessions over 10 weeks, same therapist if possible, cancel free of charge when I'm traveling, never share my diagnosis code, total under X."

| AIH concept | Fit | Notes |
|---|---|---|
| Private User Mandate | **carries weight** | Long-lived standing constraints; the preference→policy→authorization ladder becomes essential, not optional |
| Short-lived contract + expiry | **breaks** | The relationship is the unit, not the transaction. A contract that "closes after commit" misfits a 10-week obligation series |
| Obligation-level lifecycle | **carries weight — as core** | Exactly the L2/L3 audit finding: `closed_for_action` with `outstanding` commitments is the *normal* case here, not the edge case |
| Material change | **carries weight** | Therapist substitution, price change mid-series — materiality over time |
| Data disclosure terms | **carries weight** | "Never share the diagnosis code" is a hard disclosure constraint with real consequences |
| Completion | **strained** | "Completion" is rolling; the root task completes only after week 10; partial completion is the steady state |
| Saga | **partially fits** | Session-level compensation (rebooking) exists, but it's rescheduling, not distributed-transaction compensation |
| Consent under time pressure | **new risk, unmodeled** | A cancellation deadline can force a TDS decision at an inconvenient moment — the pattern has no notion of decision deadlines |

**Finding:** the ongoing-service case *inverts* the architecture's emphasis: obligation-level lifecycle (currently an audit fix) becomes the core, and the short-lived checkout contract becomes the special case. It also exposes a gap: **decision deadlines** (user must decide by T or a default applies) are unmodeled.

## Part 3 — Verdict on "domain-neutral"

The abstraction is **partially commerce-fitted**. What generalizes across all three domains (commerce, scheduling, ongoing service):

1. Private mandate ↔ minimal disclosure (D1)
2. Material-change semantics (D2)
3. Version-bound user authorization (D4)
4. Obligation-level lifecycle (post-14.6 decision)

What is commerce-binding-specific and must not be presented as core: saga/compensation, reservation→commit sequencing, evidence policies for product claims, incentive provenance (economic-conflict domains only), receipt reconciliation across payment rails (D5 — real, but binding-level).

**Recommendation for v0.1:** claim a *domain-neutral core* consisting of items 1–4 above, and present the execution machinery as the Commerce Binding's contribution. Replace "domain-neutral AX pattern" with "a domain-neutral core with domain bindings; commerce is the first binding." Add **decision deadlines / default-on-timeout semantics** to the open-questions list.

---

## Part 4 — Consent-fatigue analysis (phone purchase)

**Premise:** every TDS event costs scarce user attention. If the pattern generates cookie-banner-frequency approvals, users will approve blindly and the pattern *manufactures* the false safety it exists to prevent.

### Expected TDS events, happy path

| # | Event | Avoidable? |
|---|---|---|
| 1 | Mandate authorization (structured draft confirmed, incl. clarifying questions batched into the same surface) | No — this is the pattern's anchor |
| (2) | Elevated authorization at commit (AP2 checkout) | Potentially — if spend is within the pre-authorized envelope, commit should NOT require a second approval; that is the point of pre-authorization |

**Happy-path budget: 1 TDS event** (mandate authorization), with clarifying questions batched into it — not asked one by one. A design in which the happy path needs a second, commit-time approval despite a pre-authorized envelope should be treated as a **materiality-calibration failure**, except where regulation (e.g., SCA) forces it; in that case the payment approval and the AIH authorization must be the *same* surface event, not two.

### Failure branches (from outline §24.8)

| Branch | TDS event? |
|---|---|
| Price above tolerance | Yes (1) — genuine material change |
| Delivery guarantee → estimate | Yes (1) — outcome-meaning change |
| Stock reservation expires | No — retry within envelope |
| Payment ok, order fails | No immediate decision; notification + compensation plan approval only if recovery costs money (≤1) |
| Restricted rejection reason | No — route to alternative merchant within envelope |
| Evidence conflict on support duration | Only if no candidate passes hard constraints (≤1) |
| Sponsored ranking conflict | No — deterministic ranking policy handles it silently |
| Contract changes after authorization | Yes (1) — by definition |

### Escalation budget (proposed, to be validated in the message trace)

- Happy path: **≤1** TDS event.
- Single failure branch: **≤2** total.
- Whole task, worst case: **≤4**; beyond that the agent should prefer aborting with a summary over serial escalation ("escalation storm" is itself a failure mode, reportable in the scorecard's *user control* dimension).

### Design consequences

1. **Batching is mandatory guidance:** clarifications and mandate confirmation are one surface event, not N.
2. **Default-wide tolerances:** material-change thresholds should default wide and narrow via learned, user-approved standing policy — not default narrow.
3. Add a **notification tier** below authorization: material *information* without a required decision must not use the authorization surface, so approvals stay rare and meaningful.
4. Add to the scorecard: **TDS events per completed task** as a first-class efficiency/control metric.
