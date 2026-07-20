# Agentic Interaction Handshake

## Prior-art review and minimal semantic delta (C1)

**Status:** working analysis — resolves audit item C1 against a widened prior-art field
**Rule applied:** a candidate delta item survives only if no listed prior art provides the mechanism, and the gap is demonstrated (not merely asserted). Items covered by prior art are explicitly *conceded* and become reuse obligations, not AIH inventions.

## 1. Prior-art field

| Prior art | What it provides | Relation to AIH |
|---|---|---|
| **UCP** | Commerce semantics, capability discovery, profiles, versioning, catalog/cart/checkout/order lifecycle, transport bindings | Reference binding; AIH must not redefine any of it |
| **WebMCP** | Browser-native tool surface with descriptions and structured input schemas | Alternative interaction-surface binding |
| **AP2** | Intent/Checkout/Payment Mandates, authorization evidence, receipts, dispute evidence | Payment binding; mandates can carry per-transaction constraints incl. price caps |
| **GNAP** (IETF) | Delegated, negotiable authorization; rich grant requests; user interaction loops; continuation | Strong overlap with delegation credential and stepped authorization |
| **OAuth 2.0 RAR** (RFC 9396) | Fine-grained, structured authorization details (`authorization_details`) per request | Overlap with scoped, purpose-bound authority |
| **UMA 2.0** | User-managed access: resource-owner policies evaluated at an authorization server, party-to-party sharing | Overlap with user-controlled policy store |
| **ODRL** (W3C) | Policy expression language: permissions, prohibitions, duties, constraints on asset usage | Overlap with usage/retention/disclosure policy fields |
| **W3C Verifiable Credentials** | Cryptographically verifiable, minimally disclosable claims (incl. selective disclosure) | Overlap with attestation and claim provenance |
| **FIPA Contract Net Protocol** + MAS negotiation literature | Iterated propose/counter-propose/accept/reject protocols between agents, task announcement, bid evaluation | Overlap with the entire negotiation loop |

## 2. Conceded ground (prior art covers it — AIH must reuse, not reinvent)

1. **Delegation credentials.** Short-lived, revocable, scoped, purpose-bound authority tokens are GNAP/RAR/UMA territory. AIH §5.2 (decision record) must be rewritten as a *requirements profile over existing mechanisms* — "an AIH deployment needs authority with these properties; GNAP and RAR are candidate carriers" — not as a new credential concept.
2. **Usage-policy vocabulary.** The cross-contract data fields (provenance, purpose, allowed use, allowed disclosure, retention) in decision record §8.2 are expressible as an ODRL profile. AIH should define an ODRL profile (or mapping) rather than a new vocabulary. What ODRL does *not* give is the binding of these policies into a versioned bilateral agreement — that part remains in the delta.
3. **Negotiation mechanics.** Iterated proposal/counteroffer/accept/reject is FIPA CNP (1990s). AIH's negotiation loop is not novel as a *protocol shape*. What survives is only what CNP lacks: materiality semantics, private-mandate derivation, and budget/no-progress governance tied to user authority. The RFC must cite CNP and claim only the delta.
4. **Verifiable claims and selective disclosure.** VC/SD-JWT already provide attestation with minimal disclosure. AIH's claim-class model should *consume* VC-style attestations; the AIH-specific part is the stratification of claim classes *inside an agreement* (guarantee vs estimate vs unverified) and its effect on autonomous-commit rules.
5. **Per-transaction payment constraints.** AP2 Intent Mandates can carry price constraints and dynamic linking. AIH must not claim cost-capping a single payment as its delta (see killer-scenario B, which had to be sharpened for exactly this reason).

## 3. Candidate minimal delta (6 items)

Each item names the closest prior art and why it does not cover the mechanism.

### D1 — Private root mandate ↔ minimally disclosed bilateral contract

The user's full mandate (goals, tolerances, negotiation envelope, budget ceilings) stays private; each system sees only a purpose-bound projection, and the projection is itself a versioned, mutually accepted artifact.
*Closest:* GNAP (client↔AS negotiation) and UMA (owner policies). *Gap:* both disclose the authorization detail to the authorization server / relying parties; neither models a private negotiation envelope from which per-party projections are derived, nor the projection's status as an agreement.

### D2 — Intent-preserving material-change semantics

A deterministic, pre-declared boundary between autonomous technical adjustment and user-escalation, evaluated against the *authorized mandate version*, with suspension of execution on breach.
*Closest:* OAuth/GNAP re-authorization on scope change. *Gap:* scope change is syntactic (new scopes ⇒ new consent); materiality is dimensional (cost, risk, reversibility, disclosure, outcome meaning) with tolerances, and it governs *ongoing execution*, not just token issuance.

### D3 — Claim stratification inside the agreement

Every consequential field of the contract is typed as guarantee / system commitment / third-party attestation / estimate / unverified, with per-claim evidence policy, and autonomous commit is blocked unless hard constraints reach the required assurance.
*Closest:* VC (attestation), AP2 (payment-scoped evidence). *Gap:* neither types the *terms of an agreement* by assurance level nor derives commit-permission from evidence coverage.

### D4 — Contract-version-bound user authorization as a general event

A user approval is cryptographically or procedurally bound to one specific contract version; approval of v3 confers nothing on v4.
*Closest:* AP2 dynamic linking — but payment-only. *Gap:* generalization to arbitrary consequential actions (data disclosure, irreversible non-payment operations, scope elevation), independent of payment rails.

### D5 — Cross-protocol root-task completion composition

Root-task completion is a reconciliation over child receipts (UCP order state, AP2 payment receipt, delivery attestations…) against the mandate's acceptance criteria; no participant's local `success` can produce root success.
*Closest:* nothing found. UCP and AP2 each attest their own layer; saga literature handles atomicity, not user-intent acceptance criteria. *Gap:* the composition rule itself. (Killer-scenario C is the demonstration.)

### D6 — Incentive provenance as first-class agreement metadata

Machine-readable declaration of commissions, sponsorship, own-product preference inside the interaction, with the deterministic rule that declared incentives cannot override hard constraints or user ranking policy.
*Closest:* regulatory disclosure norms (non-protocol); ads-transparency APIs (platform-specific). *Gap:* no interaction protocol carries it, and none binds it to enforcement. *Honest limit (audit N4):* completeness of declaration is self-attested; AIH can only test consistent handling of declared incentives. (Killer-scenario A is the demonstration.)

**Rejected from delta:** deliberation/enforcement split ("the LLM must not be the final judge of its own authority"). This is an architectural principle AIH depends on and should state as a conformance-observable property (audit N2), but close analogues exist in AP2's deterministic mandate verification and in general policy-engine practice (PDP/PEP separation, XACML). Claiming it as novel would weaken the RFC.

## 4. Consequences for the v0.1 draft

1. Rewrite decision record §5.2 (delegation) and §8.2 (usage policy) as *profiles over GNAP/RAR and ODRL* respectively.
2. Cite FIPA CNP in the negotiation section; claim only D1+D2 on top of it.
3. The abstract's novelty claim should enumerate D1–D6 and nothing broader.
4. Each Dx gets one demonstration: D5 ← killer-scenario C; D6 ← killer-scenario A; D1/D2 ← killer-scenario B (task-level ceiling); D3/D4 need a short dedicated example in the message trace (phase 4).
5. If later review shows any Dx is covered elsewhere (e.g., an emerging IETF AI-agent-authorization draft), it moves to §2 (conceded) — the delta list is expected to *shrink*, and the RFC survives as long as D1, D2 and D5 stand. Those three are the kill-criteria core.
