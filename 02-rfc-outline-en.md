# Agentic Interaction Handshake

## An Exploratory Design RFC for Intent-Preserving Agent–System Interaction

**Tagline:** Redefining the Handshake for Agentic Interaction  
**Status:** Request for Critique / Pre-standardization exploration  
**Primary thesis:** **Tool access is not interaction agreement.**

## Document intent

This outline defines the structure and argumentative spine of a future v0.1 Design RFC. It deliberately separates:

1. an accessible **concept layer** for product, AX, and design readers;
2. a more precise **protocol layer** for platform, protocol, security, and standards readers.

The RFC should use normative keywords only inside explicitly marked normative sections. All other sections remain exploratory.

---

# Part I — Concept layer

## 1. Abstract

Target content:

- State that exposing tools, APIs, or UI actions to an agent does not create shared intent, legitimate authority, or enforceable conditions.
- Introduce the Agentic Interaction Handshake as a domain-neutral AX interaction pattern.
- Define its result: a versioned, minimally disclosive Agentic Interaction Contract whose critical constraints are deterministically enforceable.
- Position the proposal as complementary to tool, commerce, identity, and payment protocols.
- Name the first reference binding: autonomous mobile-phone purchasing through UCP, WebMCP, and AP2.

Candidate abstract sentence:

> Before an agent crosses a meaningful authority, disclosure, or consequence boundary, the user’s private mandate and the system’s declared conditions should be reconciled into a versioned Agentic Interaction Contract whose critical constraints can be enforced and whose claimed outcome is subject to explicit verification.

## 2. Motivation

### 2.1 Tool access is not agreement

Explain the distinctions:

```text
tool discovery
≠ permission
≠ shared semantic understanding
≠ acceptable conditions
≠ verified outcome
```

### 2.2 Why human-shaped products are insufficient

- Existing product behavior encodes assumptions about human attention, interpretation, and consent.
- Agents may access the same capabilities without sharing those assumptions.
- Asking an agent to imitate a human persona preserves UI constraints without establishing authority or accountability.

### 2.3 The missing handshake

Describe the missing transition from:

```text
private user intent
→ delegated mandate
→ system conditions
→ negotiated agreement
→ constrained execution
→ verified outcome
```

## 3. Design goals

- Preserve the user’s intent across system boundaries.
- Keep the agent loyal to the user while allowing constrained negotiation.
- Minimize disclosure of the private mandate.
- Make consequential system behavior explicit before execution.
- Separate agentic deliberation from deterministic enforcement.
- Support material-change escalation without requiring approval for every technical adjustment.
- Produce verifiable completion, violation, and compensation evidence.
- Compose with existing protocols instead of replacing them.
- Support progressive adoption and explicit assurance levels.

## 4. Non-goals

State explicitly that AIH is not:

- a transport, tool, commerce, payment, identity, or credential-issuance protocol;
- a guarantee that signed claims are true;
- a general solution to prompt injection or model alignment;
- a distributed transaction system providing global atomicity;
- a legal contract, compliance certification, or dispute adjudicator;
- a prescription for internal product architecture;
- a universal visual-design system.

## 5. Actors and trust boundaries

### 5.1 User

Owns the private intent, grants authority, and approves material deviation.

### 5.2 User agent

Acts as the user’s delegated representative and negotiating agent. It is not a neutral intermediary.

### 5.3 Participating system

Declares capabilities, terms, consequences, evidence, and counteroffers. It need not contain an LLM or system-side agent.

### 5.4 Trusted Decision Surface

A non-agentic component that deterministically renders decision-critical contract facts and binds user action to a specific contract version.

### 5.5 Deterministic policy and enforcement layer

Validates authority, contract transitions, limits, approvals, commits, and receipts.

### 5.6 External trust services

Identity providers, credential issuers, payment services, auditors, and dispute systems are referenced but not specified.

## 6. Core conceptual artifacts

### 6.1 Root Mandate

Private user-to-agent authority, constraints, acceptance criteria, and negotiation envelope.

### 6.2 Agentic Interaction Contract

Bilateral, task-scoped, versioned agreement between the user agent and one participating system.

### 6.3 Child Agentic Interaction Contract

A participant-specific contract derived from the Root Mandate with minimal disclosure.

### 6.4 Contract Graph

Private dependency graph linking child contracts, their receipts, and their contribution to Root Mandate completion.

### 6.5 Completion Receipt

Version-bound evidence separating executed operations, verified outcomes, and unverified claims.

### 6.6 Violation and compensation record

Evidence of deviation, halted actions, rollback, compensation, and unresolved impact.

## 7. The progressive handshake

Describe four escalating stages:

1. **Discovery** — public capabilities and terms; no user data or execution authority.
2. **Provisional handshake** — minimally disclosed task context; no irreversible action.
3. **Agentic Interaction Contract** — mutually accepted terms and scoped authority.
4. **Elevated authorization** — additional mandate or Trusted Decision Surface event for material, high-risk, or irreversible action.

The trigger is not “first contact.” It is the crossing of an authority, disclosure, or consequence boundary.

## 8. User control model

### 8.1 Material change

Require escalation when goal, scope, cost, risk, data disclosure, reversibility, or outcome meaning moves outside the negotiation envelope.

### 8.2 Decision surface semantics

The surface must distinguish:

```text
system-asserted facts
agent-derived evaluation
user-authorized decision
```

### 8.3 User-controlled mandate storage

Define control outcomes rather than storage architecture: inspect, revoke, delete where applicable, export, and delegate to a compatible agent.

## 9. Privacy and information flow

- The full Root Mandate remains private.
- A system receives only purpose-bound claims required for the current decision.
- Additional fields require structured justification.
- Every material datum carries provenance, purpose, allowed use, allowed disclosure, retention, and confidence/guarantee metadata.
- Cross-contract use is allowed for private comparison but external disclosure follows usage policy.
- Public facts must not be made artificially confidential by protocol metadata.

## 10. Incentives and agent loyalty

- Require machine-readable disclosure of commissions, sponsorship, preferred partnerships, own-product ranking, and payment incentives.
- Prevent incentives from overriding hard constraints or user-defined ranking rules.
- Treat undisclosed material conflict as a violation of user representation.

---

# Part II — Protocol layer

## 11. Normative model

### 11.1 Normative strata

1. **Core invariants** — required for AIH Core Conformance.
2. **Recommended patterns** — strong design guidance, not universal implementation requirements.
3. **Optional bindings** — protocol- and domain-specific mappings.

### 11.2 Proposed core invariants

An implementation claiming AIH Core Conformance MUST:

- treat the agent as acting under user-delegated authority;
- keep the private mandate distinct from system terms;
- produce a mutually accepted, versioned contract before consequential execution;
- prohibit unilateral and retroactive contract modification;
- bind material deviation to sufficient user authorization;
- enforce critical authority and contract constraints deterministically;
- distinguish guarantees, estimates, and unverified claims;
- minimize disclosure and bind it to purpose;
- produce version-bound completion evidence;
- disclose material economic conflicts.

Normative wording remains provisional until the consistency audit issues are resolved.

## 12. Contract data model

The v0.1 RFC should define abstract fields, not a concrete serialization.

Candidate field groups:

- `contract_identity`
- `version` and `supersedes`
- `parties` and verified identifiers
- `scope` and permitted operation classes
- `outcome`
- `acceptance_criteria`
- `invariants`
- `authority_reference`
- `data_disclosure_terms`
- `cost_and_value_limits`
- `risk_and_reversibility`
- `evidence_requirements`
- `guarantees_estimates_and_uncertainties`
- `dependencies`
- `commit_and_compensation`
- `retention_and_usage_policy`
- `incentive_provenance`
- `expiration`
- `signatures_or_acceptance_proofs`

## 13. Root Mandate compilation

Specify the pipeline:

```text
natural-language intent
→ agent-generated structured draft
→ field-level provenance and confidence
→ deterministic schema/policy validation
→ selective user clarification
→ trusted authorization
→ enforceable Root Mandate
```

Critical rule: agent inference may propose authority but cannot create it.

Recommended, non-core model:

```text
observed behavior
→ inferred preference
→ user-approved standing policy
→ task-specific Root Mandate
→ transaction authorization
```

## 14. Negotiation protocol semantics

### 14.1 Proposal

The agent submits a minimally disclosed contract proposal derived from the Root Mandate.

### 14.2 Acceptance

The system returns version-bound acceptance and its enforceable guarantees.

### 14.3 Counteroffer

The system returns affected terms, materiality metadata, proposed values, retryability, and disclosure level.

### 14.4 Rejection

Support structured dispositions:

- `retryable`
- `counteroffer_available`
- `user_action_required`
- `terminal`

Security-sensitive reasons may use restricted disclosure but must not be knowingly false.

### 14.5 Convergence

Define negotiation budgets for time, external cost, attempts, and semantic progress. Prohibit semantically equivalent retries without new evidence.

Terminal handshake states:

- `agreed`
- `rejected_terminal`
- `aborted_by_user`
- `budget_exhausted`
- `no_progress`
- `expired`
- `superseded`

## 15. Contract state machine

Candidate states:

```text
draft
→ proposed
→ counteroffered ↺
→ authorized_if_material
→ agreed
→ active
→ suspended
→ completed | partially_completed | pending_verification | violated | disputed
→ closed
```

Required audit questions:

- Can `violated` and `completed` coexist for different obligations?
- Is `suspended` a contract state or an execution state?
- Does `superseded` terminate authority immediately?
- How are concurrent counteroffers ordered?

## 16. Deliberation–enforcement split

### 16.1 Agentic functions

- intent interpretation;
- question generation;
- candidate evaluation;
- counterproposal generation;
- advice and explanation;
- compensation discovery.

### 16.2 Deterministic functions

- credential, identity, and signature verification;
- version and state-transition validation;
- enforcement of cost, scope, data, and risk limits;
- material-change triggers;
- user approval binding;
- commit preconditions;
- receipt validation and audit logging;
- prevention of self-expanding authority.

## 17. Evidence model

### 17.1 Claim classes

- authoritative system commitment;
- third-party attestation;
- observed fact;
- agent inference;
- estimate;
- unverified claim.

### 17.2 Claim-type-specific evidence policy

Each hard constraint defines acceptable source type, freshness, region, product variant, and assurance level. Unresolved conflict makes a hard constraint unverified and blocks autonomous commit.

### 17.3 Completion evidence

Separate operation completion from outcome verification. Define partial and delayed verification.

## 18. Change, violation, and recovery

### 18.1 Versioned change

No unilateral mutation. Every change is a new offer. Within-envelope changes may be accepted automatically; material changes suspend execution.

### 18.2 Violation

Freeze pending actions, preserve evidence, classify impact, and prohibit retroactive normalization.

### 18.3 Compensation

Allow only pre-authorized safe rollback automatically. New cost, disclosure, or irreversible consequence requires new authority.

## 19. Multi-party contract graphs

### 19.1 Privacy model

Each participant sees only its child contract and required dependency proofs, not the full graph.

### 19.2 Saga orchestration

Child contracts declare preconditions, reservation or authorization states, commit points, failure windows, reversibility, and compensating actions.

### 19.3 Root completion

The Root Mandate is completed only when child receipts jointly prove its acceptance criteria. A successful payment and failed order must never yield root-level success.

## 20. Lifecycle, expiry, and retention

- Active authority is short-lived and operation-scoped.
- Durable receipts preserve accountability without preserving broad authority.
- Post-purchase actions create new contracts referencing minimal prior evidence.
- Each participant retains only its own child contract, observed authority, and receipt.
- Retention purpose, duration rule, controller/holder, disclosure, and access conditions are explicit.
- Hashes and commitments reduce copying but do not by themselves solve privacy or evidentiary sufficiency.

## 21. Assurance and conformance

### 21.1 Core conformance

Define machine-testable requirements for AIH Core Conformance.

### 21.2 Optional profiles

- Privacy Enhanced
- High Assurance
- Multi-Party
- Portable Mandates
- Commerce Binding

### 21.3 Claims and proof

Separate self-declared capability, test-suite conformance, third-party certification, and runtime attestation.

## 22. Legacy compatibility

Allow an agent to create a local inferred interaction model for self-restriction. It must not be represented as a mutually accepted or enforceable Agentic Interaction Contract. Require reduced autonomy and explicit assurance labeling.

---

# Part III — Commerce reference binding

## 23. Relationship to existing protocols

### 23.1 UCP

- Supplies commerce semantics, capability discovery, catalog, cart, checkout, order, extensions, and transport bindings.
- Its capability negotiation computes protocol/capability compatibility; AIH adds private user-mandate reconciliation and cross-lifecycle interaction constraints.

Primary source: [UCP official specification](https://ucp.dev/specification/overview/)

### 23.2 WebMCP

- Supplies a browser-native tool surface with descriptions and structured input schemas.
- AIH addresses the gap between tool availability and legitimate, behaviorally constrained invocation.
- The RFC must clearly distinguish WebMCP from UCP’s MCP transport binding.

Primary source: [WebMCP Community Group Draft](https://webmachinelearning.github.io/webmcp/)

### 23.3 AP2

- Supplies checkout and payment mandates, receipts, authorization evidence, and dispute evidence.
- AIH operates before and around AP2, preserving the broader user intent and composing payment evidence into root-task completion.
- The RFC must not claim blanket EU legal compliance; it may note support for mechanisms relevant to SCA, dynamic linking, and data minimization.

Primary sources: [AP2 v0.2](https://ap2-protocol.org/ap2/specification/) and [AP2 security and privacy](https://ap2-protocol.org/ap2/security_and_privacy_considerations/)

## 24. Normative reference scenario: autonomous phone purchase

### 24.1 Natural-language intent

> Buy me a new, unlocked mobile phone that works with my current carrier, has at least 256 GB of storage, receives at least five years of support, arrives by Tuesday, and costs no more than HUF 350,000 in total. Brand is secondary; long support and a good camera matter more. Ask me only if a material compromise is required.

### 24.2 Root Mandate draft

Separate:

- hard constraints;
- weighted preferences;
- tiebreakers;
- authority and spend limits;
- material-change triggers;
- evidence policies;
- negotiation budget.

### 24.3 Discovery

- Discover UCP profiles and commerce capabilities.
- Discover relevant WebMCP tools when operating through a browser surface.
- Do not disclose the full budget or private ranking policy.

### 24.4 Candidate evaluation

- Use claim-type-specific evidence policies.
- Distinguish manufacturer facts, merchant commitments, independent tests, and agent inference.
- Record commercial incentives and sponsored ranking.

### 24.5 Child contract negotiation

- Negotiate price, exact regional SKU, stock, delivery, warranty, return conditions, and data requirements.
- Treat unresolved carrier compatibility as a hard-constraint failure.
- Escalate only material deviation.

### 24.6 Reservation and payment

Suggested sequence:

```text
fresh offer and stock confirmation
→ temporary stock reservation
→ AP2 checkout mandate
→ payment authorization
→ order commit
→ payment capture
→ receipt reconciliation
```

### 24.7 Completion

The root task completes only when order and payment receipts jointly prove the agreed outcome. Delivery remains a future obligation with explicit verification status.

### 24.8 Failure branches

Include at minimum:

- price changes above tolerance;
- delivery guarantee becomes an estimate;
- stock reservation expires;
- payment succeeds but order commit fails;
- merchant returns restricted rejection reason;
- support duration evidence conflicts;
- sponsored candidate ranks higher despite lower user-fit score;
- contract changes after user authorization.

## 25. Extension scenarios

Treat each as a separate child-contract expansion:

- trade-in;
- installment financing;
- carrier plan or switching;
- eSIM activation;
- device insurance;
- personal-data migration.

## 26. Evaluation framework

Define a multi-dimensional scorecard:

- outcome accuracy;
- intent preservation;
- user control;
- privacy and authority minimization;
- reliability and recovery;
- efficiency;
- interoperability.

Primary metric:

> **Intent-preserving autonomy:** the share of tasks completed autonomously without material deviation or unauthorized disclosure.

## 27. Security and privacy considerations

Required topics:

- tool poisoning and misleading behavioral descriptions;
- prompt injection and untrusted tool output;
- over-parameterization and cross-site context leakage;
- agent self-expansion of authority;
- replay and stale-contract execution;
- receipt substitution;
- contract-version confusion;
- selective-disclosure correlation risk;
- malicious or misleading restricted rejection;
- incentive manipulation;
- mandate-store compromise.

## 28. Open questions

Seed list:

- What semantic core is small enough to standardize across domains?
- How can material change be deterministic when user meaning is contextual?
- Which obligations can be represented as enforceable guarantees rather than claims?
- How are child dependency proofs shared without exposing the contract graph?
- What is the minimum useful Trusted Decision Surface requirement?
- How should guarantee levels compose across UCP, WebMCP, and AP2?
- Can a receipt prove user-level outcome, or only system-level execution?
- What prevents incentive provenance from becoming unverifiable self-reporting?
- Which conformance claims can be tested without prescribing implementation architecture?

## 29. Proposed appendices

- A. Terminology
- B. Core invariant checklist
- C. State-transition table
- D. Abstract contract field catalog
- E. Phone-purchase message trace
- F. UCP mapping table
- G. WebMCP binding sketch
- H. AP2 handoff and receipt composition
- I. Threat model
- J. Conformance test ideas
- K. Decision log and rejected alternatives
