# Agentic Interaction Handshake

## Killer scenarios — existence proof for the delta (gate document)

*English translation of [04-killer-scenario-hu.md](./04-killer-scenario-hu.md); the Hungarian original is the working document of record.*

**Status:** gate document — awaiting adversarial review
**Related audit items:** E1 (critical), C1 (critical)
**Gate criterion:** at least one scenario survives adversarial review, i.e., it is demonstrated that (a) every step is UCP- and AP2-conformant, and (b) without AIH it still leads to an intent or authority failure. If none survives, the project is repositioned or stopped.

## Shared setup

- **Intent** (reference task): an unlocked phone, ≥256 GB storage, five years of support, arriving by Tuesday, total cost ≤ HUF 350,000, good camera over brand, "ask me only on material compromise."
- **Environment:** the agent discovers and purchases through UCP; payment runs on the AP2 Intent → Checkout → Payment Mandate chain. Every participant is protocol-conformant. **There is no AIH layer.**
- **Proof shape per scenario:** (1) no protocol step is violated; (2) where the intent or authority is lost; (3) which AIH mechanism would have caught it.

---

## Scenario A — Sponsored result over user fit

### Trace

1. The agent runs UCP capability discovery and issues a catalog search with the hard constraints (256 GB, unlocked).
2. The platform returns results ordered by its own ranking: first place is a sponsored model that satisfies every hard constraint but has a weaker camera and exactly five years of support (the unsponsored runner-up: better camera, seven years, same price).
3. The agent — since hard constraints pass and it reads list order as relevance — picks the first result.
4. UCP cart → checkout → AP2 mandate chain → successful order and payment. Every receipt is valid.

### Where is the failure?

The user's explicit ranking rule ("camera matters more than brand") was violated because the economic incentive behind the ordering was invisible. **No protocol step was violated:** UCP does not require ranking provenance and has no slot for the user's private ranking policy; AP2 attests the payment, not the choice.

### AIH delta

- mandatory **incentive provenance** declaration — sponsorship becomes machine-readable;
- the mandate's **weighted preference + tiebreaker** layer deterministically forbids incentives from overriding user-defined ranking;
- this is precisely the "sponsored candidate ranks higher despite lower user-fit score" failure branch of the RFC outline (§24.8).

### Adversarial counter-check

*Does UCP or AP2 exclude this?* We found no UCP mechanism requiring disclosure of ranking economics or enforcing a buyer-side ranking policy. **Provisional verdict: survives.**

**External evidence (2026-07):** repository-level checks confirm — `docs/specification/catalog/search.md` mentions only text-relevance ranking, the search response schema carries no sponsored/placement field, and no discussion thread covers the topic. The question (planned field + normativity + neutral ordering) is filed as [ucp#611](https://github.com/Universal-Commerce-Protocol/ucp/discussions/611).

---

## Scenario B — The semantic loss of "total cost" (sharpened version)

### Why it had to be sharpened

The naive version — "the price jumps above tolerance before commit" — is **not a killer case**: an AP2 Intent Mandate can carry price constraints, and dynamic linking binds authorization to the approved amount. Honest self-review filtered this out. The sharpened version rests on *semantic totality*.

### Trace

1. The user's limit: "the **total cost** must not exceed HUF 350,000" — including shipping, duties, any mandatory accessory.
2. The agent writes a 350,000 HUF payment cap into the AP2 Intent Mandate — a correct translation at the mandate's level.
3. The chosen phone costs 342,000. The merchant adds mandatory express shipping for the Tuesday deadline (6,500) — the AP2 mandate covers a 348,500 transaction, **conformant**.
4. The phone ships without a USB-C charger; because the deadline matters, the agent buys a charger in a separate transaction for 4,990. That gets **its own, individually under-cap** AP2 chain — conformant.
5. Aggregate spend: 353,490. Both transactions are AP2-conformant, every UCP step valid, every receipt authentic.

### Where is the failure?

The user's limit is **task-level** ("the total cost of the task"); the AP2 mandate is **transaction-level**. Neither protocol carries the task-level aggregate: AP2 does not see across transactions, UCP does not know the user's private ceiling. The intent is violated while every artifact validates.

### AIH delta

- the mandate defines the cost limit at task level, and the **contract graph** aggregates the cost commitments of child contracts;
- the deterministic policy layer enforces the **cumulative** limit as a commit precondition;
- root completion occurs only when child receipts **jointly** prove the acceptance criteria.

### Adversarial counter-check

*Can this be solved without AIH, with a "smarter agent"?* Yes — a careful agent can track the aggregate in its head. But then the LLM is the final judge of its own limit, which is exactly the forbidden situation. The delta is not the idea of aggregation; it is its **deterministic, out-of-agent enforcement**. **Provisional verdict: survives in sharpened form.**

**External evidence (2026-07):** AP2 community threads confirm the premise — [#133](https://github.com/google-agentic-commerce/AP2/issues/133) (a *proposal* to add a budget field to IntentMandate, so none exists today), [#207](https://github.com/google-agentic-commerce/AP2/issues/207) (open feature request for cross-merchant cumulative enforcement), [#258](https://github.com/google-agentic-commerce/AP2/discussions/258) (discussion without maintainer answer: the location of cumulative state is undefined in the spec). The remaining sub-question (task identity across mandate chains) is filed as [#302](https://github.com/google-agentic-commerce/AP2/discussions/302).

---

## Scenario C — Payment succeeds, order fails, false root success

### Trace

1. UCP checkout closes; AP2 payment authorization and capture succeed; a valid payment receipt exists.
2. The merchant's order commit fails after capture (inventory race: the last unit went to someone else). The UCP order becomes failed/rolled back; a refund starts but takes days.
3. The orchestrating code, seeing a valid payment receipt, closes the task as successful and tells the user "I bought the phone."
4. No phone arrives on Tuesday.

### Where is the failure?

The AP2 receipt attests **the payment**; the UCP order state attests **the order** — neither protocol defines their composition, and neither erred. "Success" is system-local; nothing checks the user-level goal. This is also the audit's flagship example ("a successful payment and failed order must never yield root-level success").

### AIH delta

- completion is not the system's `success` status but **contract-bound receipt reconciliation**;
- the `completed` / `partially_completed` / `pending_verification` / `disputed` distinction forces the delivery obligation into its own future verification status;
- on contract violation, suspending pending actions and compensation (refund tracking) become explicit lifecycle events.

### Adversarial counter-check

*Isn't this just an implementation bug?* Partly — but the point is that **no protocol-level concept exists** whose violation could be charged: no artifact ties the root task's acceptance criteria to the child receipts. Where there is no rule, a bug is not non-conformance. AIH supplies exactly that rule. **Provisional verdict: survives.**

**External evidence (2026-07):** the AP2 spec describes receipt distribution but is silent on the payment-receipt ↔ merchant-order-state relationship; [#277](https://github.com/google-agentic-commerce/AP2/discussions/277) covers pre-execution revalidation but not post-hoc composition. The question is filed as [#304](https://github.com/google-agentic-commerce/AP2/discussions/304).

---

## Aggregate gate verdict (provisional)

| Scenario | Protocol-conformant? | Intent/authority failure? | Survives? |
|---|---|---|---|
| A — sponsored ranking | yes | yes (ranking rule violated) | **yes** (pending maintainer answer in ucp#611) |
| B — task-level cost limit | yes | yes (cumulative limit exceeded) | **yes, in sharpened form** (premise confirmed by #133/#207/#258) |
| C — payment/order split | yes | yes (false root success) | **yes** (pending answer in #304) |

**The gate is provisionally open** — three independent pieces of evidence support the existence of the minimal delta. Final closure requires a skeptical external review; the live protocol questions above are standing invitations to refute these scenarios.
