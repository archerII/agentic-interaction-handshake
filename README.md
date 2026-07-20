# Agentic Interaction Handshake

> **Tool access is not interaction agreement.**

An exploratory design RFC — a **Request for Critique** — about the missing contractual layer between AI agents and the systems they act on. The fact that an agent *can* call a tool, API, or checkout flow establishes neither permission, nor shared understanding of what the operation means, nor acceptable conditions, nor a verified outcome.

The proposal: before an agent crosses a meaningful authority, disclosure, or consequence boundary, the user's private mandate and the system's declared conditions are reconciled into a small, versioned, mutually accepted **Agentic Interaction Contract** whose critical constraints are enforced outside the model, and whose claimed outcome is verified against receipts rather than any single system's success flag.

## Why this might matter — three conformant failures

Three fully UCP/AP2-conformant purchase traces that still betray the user ([full document](./04-killer-scenario-en.md)):

- **A. Loyalty:** a sponsored result outranks the user's stated preference order; ranking incentives are not machine-readable anywhere in the chain.
- **B. Meaning:** the user said "350k *total*"; payment mandates cap single transactions; two individually valid purchases jointly break the promise.
- **C. Outcome:** payment capture succeeds, order commit fails; the agent sees a valid payment receipt and reports "purchased." No phone is coming.

In all three, every protocol artifact validates. The failure lives between the layers.

## What is actually new here (and what is not)

We reviewed UCP, WebMCP, AP2, GNAP, OAuth RAR, UMA, ODRL, W3C Verifiable Credentials, and FIPA Contract Net, and **conceded** everything they already cover (delegation credentials, usage-policy vocabularies, negotiation mechanics, verifiable claims, per-transaction caps). What remains is a six-item delta ([full analysis](./05-prior-art-delta-en.md)):

| # | Delta |
|---|---|
| D1 | Private user mandate ↔ minimally disclosed bilateral contract |
| D2 | Intent-preserving material-change semantics |
| D3 | Claim stratification (guarantee / estimate / unverified) inside the agreement |
| D4 | Contract-version-bound user authorization as a general event |
| D5 | Cross-protocol root-task completion composition |
| D6 | Incentive provenance as first-class agreement metadata |

## Status: gated

This is **not** ready for normative `MUST`/`SHOULD`/`MAY` language. The concept passes its own consistency audit only provisionally, and we are actively trying to kill it first.

**Kill criteria** — the project is repositioned or stopped if:

- no killer scenario survives adversarial review, or
- delta items D1, D2, and D5 are all shown to be covered by existing or imminent standards.

**Live protocol questions** (standing invitations to refute the scenarios):

- [ucp#611](https://github.com/Universal-Commerce-Protocol/ucp/discussions/611) — sponsored placement / ranking provenance in the UCP catalog (scenario A)
- [AP2#302](https://github.com/google-agentic-commerce/AP2/discussions/302) — task-level identity across multiple mandate chains (scenario B)
- [AP2#304](https://github.com/google-agentic-commerce/AP2/discussions/304) — Payment Receipt vs merchant order state: composed outcome (scenario C)

## Reading order

English documents are canonical for the future RFC; Hungarian documents are working artifacts of record, kept public for transparency.

| Doc | Language | What it is |
|---|---|---|
| [02-rfc-outline-en.md](./02-rfc-outline-en.md) | EN | Two-layer structure of the future v0.1 Design RFC (concept layer + protocol layer + commerce binding) |
| [04-killer-scenario-en.md](./04-killer-scenario-en.md) | EN | The three conformant-but-broken traces, with adversarial counter-checks and external evidence |
| [05-prior-art-delta-en.md](./05-prior-art-delta-en.md) | EN | Prior-art review; conceded ground vs. the D1–D6 delta |
| [06-domain-stress-test-en.md](./06-domain-stress-test-en.md) | EN | Non-commerce stress test of the "domain-neutral" claim; consent-fatigue budget |
| [01-decision-record-hu.md](./01-decision-record-hu.md) | HU | Decision record v0.2 with per-decision status flags and audit resolutions |
| [03-consistency-audit-hu.md](./03-consistency-audit-hu.md) | HU | The internal consistency audit that reopened half the decisions |
| [04-killer-scenario-hu.md](./04-killer-scenario-hu.md) | HU | Killer scenarios — original working document |
| [07-adoption-and-threat-hu.md](./07-adoption-and-threat-hu.md) | HU | Supply-side adoption incentives, top-5 threat model, metric measurability |

## How to critique

The most valuable contribution right now is refutation:

1. **Kill a scenario:** show that UCP/AP2 (or another existing mechanism) already prevents one of the three failures. Open an issue titled `Scenario challenge: <A|B|C>`.
2. **Kill a delta item:** show that a D1–D6 item is covered by existing or imminent work. Open an issue titled `Delta challenge: D<n>` — there is an issue template for it.
3. Everything else — sharper framing, missing threats, prior art we ignored — is welcome as a regular issue or discussion.

## Spec pinning

Referenced specifications are pre-standardization and unstable. Pinned as of 2026-07: UCP (ucp.dev snapshot), WebMCP (W3C Community Group Draft), AP2 (v0.2). Before any normative v0.1 text is written, all three are re-verified and diffs affecting D1–D6 recorded.

## License and author

Text licensed under [CC BY 4.0](./LICENSE). Author: **István Kuti** — design systems / DesignOps background, currently working on agent experience (AX) patterns. Feedback of any sharpness is welcome; that is what this repo is for.
