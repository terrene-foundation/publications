# Trust Lineage Chain: The Five Elements

**Status**: Working Draft
**Version**: 0.9
**Date**: 2026-12-25
**License**: CC BY 4.0
**Editor**: Terrene Foundation Standards Working Group

---

## 0. Conventions

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** in this document are to be interpreted as described in BCP 14 [RFC 2119] [RFC 8174] when, and only when, they appear in all capitals, as shown here.

### 0.1 Version history

This document was first given a version identifier on 2026-08-22. No version number was
published before that date, so no citation can be bound to an earlier state. The table
records the substantive amendments.

The minor number counts them. It does not imply that every number below the first one
listed was ever published.

| Substantive amendment | Version | Date |
| --- | --- | --- |
| Issuance precondition for signed portable artifacts (EATP-02/07) | before numbering | 2026-07-13 |
| Time Bounding serialized field path pinned | before numbering | 2026-07-13 |
| Issuance conformance vectors N02-ISS-01..12 | before numbering | 2026-07-13 |
| Element 5 fixes the signed layout of an Audit Anchor (B-0 to B-7): every anchor states its format, tier, subtype, severity and depth, and names the principal on whose authority the action was taken. It adds the profile conventions, which bar names and contact details from the members of a profile, and two profiles, and narrows the rule on unknown fields. Anchors issued before v0.4 keep their layout | v0.4 | 2026-12-23 |
| B-0b says which positions cannot be proven, and has a verifier report them as `position-unproven`. An export carries every adoption marker, and no anchor without `record_format` may follow its emitter's adoption anchor in a tier, even after a purge. B-0b also says whose an earlier anchor is, and how emitters that share a key adopt. The signed bytes of an anchor do not change | v0.5 | 2026-12-23 |
| The table after B-0 and *Profiles* list `pact/03`, `pact/06` and `pact/07`, and the table lists the new versions of `eatp/09` and `pact/04`. Type `c` may commit to another value where a profile says so. B-0b lets the walk cross a compacted run through its block, and says that emitters whose native anchors one dispatcher key signs adopt together. No other clause changes, and no record already issued changes. A verifier accepts the new subtypes only once it knows their profiles | v0.6 | 2026-12-24 |
| B-7(i) names the member that carries an anchor's signature, and takes from `eatp/08` SIG-1 to SIG-3 what is signed and how it is written. B-7(j) fixes the input of `lineage_hash`. New vectors give keys, signatures and a lineage (N02-LIN-01 to N02-LIN-16). § *What each signature covers* states the same for every other signed record. LR-1 to LR-6 close the member lists of the records of Elements 1 to 4 under a format marker of their own (N02-REC-01 to N02-REC-11). A marked delegation names its delegate's key, and a marked attestation names its source grant. Unmarked records stay valid. The Timestamp of a Genesis Record is carried in `created`. No member is added to an anchor, and no published hash or byte count changes | v0.7 | 2026-12-25 |
| New clauses KP-1 to KP-6 fix one form in which a party proves that it holds its key: an agent to a server, and a delegate to its delegator. New vectors N02-KEY-01 to N02-KEY-18. `delegate_key` may now name the key of an agent that signs only such proofs. LR-7 asks for its proof in this form. LR-7 also says who may attest, and § *Issuance Preconditions* refers to it (N02-REC-12). No record already issued changes, except that an attestation which the agent itself, or a party below it, issued for the agent is no longer verified (LR-7). `eatp-lineage-1` and `eatp-record-1` stay | v0.8 | 2026-12-25 |
| The table after B-0 and *Profiles* list `interoperability/02` N9, the profile of `caller_refusals`, and the table lists the new versions of `eatp/06`, `pact/03`, `pact/04` and `interoperability/02`. `pact_tool_result` has one more value. No other clause changes, and no record already issued changes. A verifier accepts the new subtype and the new value only once it knows them | v0.9 | 2026-12-25 |
| Editorial. The table after B-0 lists `pact/04` v1.12 and `pact/06` v1.2, and the list above it names one more value of `reason.code`. No clause changes, and no clause has a verifier of v0.9 refuse the new value, so the version stays | v0.9 | 2026-12-25 |

**What an existing deployment must do for v0.9.** Verifiers learn the profile of `caller_refusals` (`interoperability/02` N9) and the value `input_required` of `result_status` (`pact/04` §6.3.2). Only then do servers write either. A verifier that stays at v0.8 refuses such an anchor, and reports the first as `profile-unknown` (B-0). `record_format` stays `eatp-record-1`.

**What an existing deployment must do for v0.8.** A verifier that asks for a possession proof accepts the form of KP-1 only, and passes the vectors N02-KEY-01 to N02-KEY-18 of its role, as server or as delegator. From the date on which it adopts this version, a delegator obtains that proof before it signs a marked delegation that names a key, unless it already has proof of that key (KP-5). Delegations already issued stay valid. An issuer that wants an agent's key to be found in the records delegates to the agent itself, and issues the attestation under that delegation (KP-4).

An attestation that an agent issued for itself, or that a party below it issued for it, does not verify under this version, marked or not (LR-7, *Who may attest*). The same holds for the lineage of an anchor that cites one, and the anchor's own signature stays valid. Before verifiers adopt this version, a party above the agent issues the attestation instead, after the checks of § *Issuance Preconditions*. The one that the agent issued is then revoked. The authority of a Genesis Record may go on attesting itself.

**What an existing deployment must do for v0.7.** `record_format` on an anchor stays `eatp-record-1`. In this order:

1. Verifiers accept the form of SIG-3 beside the form they read today, and marked records (LR-1) beside unmarked ones. They apply the other rules of `eatp/08` §3.5 and B-7(j).
2. Emitters correct any signer that signs a digest, write SIG-3, compute `lineage_hash` as B-7(j) states on new anchors, and publish how `principal_ref` resolves. Issuers mark new records, starting with the Genesis Record or the highest delegation that is issued again, and first obtain proof of each key they name (LR-7).
3. Holders of anchors that carry `record_format` write each stored `signature` and `reasoning_signature` in the form of SIG-3. This changes no signed byte and no hash. An anchor already issued keeps its `lineage_hash`, and an unmarked record stays unmarked.
4. Verifiers then refuse every other form of a signature on those anchors, and pass V10 to V12 of `eatp/08`, N02-LIN-01 to N02-LIN-16 and N02-REC-01 to N02-REC-11. They go on accepting unmarked records, and report them (LR-6).

Earlier versions did not say plainly that the signed bytes themselves are the message (`eatp/08` SIG-4). Anchors signed over a digest cannot be signed again (B-7(e)), and their signatures do not verify. An emitter whose adoption anchor was signed over a digest MUST adopt again (B-0b), after it has corrected its signer.

---

## Overview

The Trust Lineage Chain is EATP's core mechanism for establishing, tracking, and verifying trust across agent interactions. It consists of five cryptographically linked elements that answer WHO authorized an action, WHAT was authorized, and WHEN it occurred.

Optional **reasoning traces** may be attached to Delegation Records and Audit Anchors to answer a sixth question: **WHY** was this decision made? Reasoning traces are defined in Section 6.

## Element 1: Genesis Record

### Definition

The foundational trust anchor that establishes the root of authority for an agent ecosystem.

### Components

- **Authority Identifier**: Unique identifier for the governing entity
- **Public Key**: Cryptographic key for verification
- **Policy Reference**: Link to governance policies
- **Timestamp**: Creation time with tamper-evident properties, carried in the member `created`. Where a record issued before v0.7 carries it in `timestamp`, a reader takes it from there. A record that has both, with different values, MUST be rejected
- **Signature**: Self-signed root credential

### Purpose

- Establishes "who is in charge"
- Provides verification root for all downstream trust
- Analogous to root CA in PKI

### Example

```json
{
  "type": "genesis_record",
  "authority_id": "enterprise.acme.corp",
  "public_key": "-----BEGIN PUBLIC KEY-----...",
  "policy_uri": "https://acme.corp/agent-policy/v1",
  "created": "2025-01-15T00:00:00Z",
  "signature": "..."
}
```

## Element 2: Delegation Record

### Definition

A signed record of trust delegation from one entity to another, enabling hierarchical trust models.

### Components

- **Delegator**: Entity granting delegation
- **Delegate**: Entity receiving delegation
- **Scope**: What is being delegated
- **Constraints**: Limitations on delegated authority
- **Dimension Scope** _(optional)_: Which of the five constraint dimensions (Financial, Operational, Temporal, Data Access, Communication) this delegation covers. When present, the delegate's authority is limited to the listed dimensions. Delegations without an explicit dimension scope inherit the delegator's full dimension scope.
- **Delegation Depth**: Distance from the genesis authority (0 = delegated directly by genesis authority, 1 = sub-delegated from a depth-0 delegate, and so on). Implementations SHOULD enforce a configurable maximum depth to prevent unbounded delegation chains.
- **Chain Reference**: Link to parent delegation (or genesis)
- **Signature**: Signed by delegator
- **Reasoning Trace** _(optional)_: Structured rationale for the delegation decision (see Section 6)
- **Reasoning Trace Hash**: SHA-256 hash of canonical reasoning trace serialization; always present in signing payload (`null` when no reasoning trace is attached — see Section 6, Signing Strategy)
- **Reasoning Signature** _(optional)_: Separate signature over the reasoning trace content

### Purpose

- Enables hierarchical authority
- Supports organizational structures
- Maintains trust chain integrity
- Supports dimension-scoped multi-stakeholder oversight
- Documents delegation rationale when reasoning traces are attached

### Example

```json
{
  "type": "delegation_record",
  "delegator": "role:finance-director",
  "delegate": "finance-assistant-001",
  "scope": ["payment_operations"],
  "constraints": {
    "max_amount": 50000,
    "requires_second_approval": true,
    "audit_required": true
  },
  "chain_ref": "genesis_record:enterprise.acme.corp",
  "signature": "..."
}
```

### Example with Reasoning Trace

When the delegator documents WHY authority was transferred:

```json
{
  "type": "delegation_record",
  "delegator": "role:finance-director",
  "delegate": "finance-assistant-001",
  "scope": ["payment_operations"],
  "constraints": {
    "max_amount": 50000,
    "requires_second_approval": true,
    "audit_required": true
  },
  "chain_ref": "genesis_record:enterprise.acme.corp",
  "signature": "...",
  "reasoning_trace": {
    "decision": "Delegate payment operations up to $50K",
    "rationale": "Agent demonstrated 99.7% accuracy over 6-month supervised period. $50K matches department-level authority per policy FIN-2025-003.",
    "confidentiality": "restricted",
    "alternatives_considered": [
      "$25K limit — rejected: would require human escalation for 40% of routine invoices",
      "$100K limit — rejected: exceeds department authority"
    ],
    "evidence": [
      { "type": "performance_report", "ref": "finance-assistant-001:2025-Q4" },
      { "type": "policy", "ref": "FIN-2025-003:v2" }
    ],
    "methodology": "Track record review + policy alignment",
    "confidence": 0.92,
    "timestamp": "2025-01-15T09:30:00Z"
  },
  "reasoning_trace_hash": "sha256:7f83b1657ff1fc53b92dc18148a1d65dfc2d4b1fa3d677284addd200126d9069",
  "reasoning_signature": "..."
}
```

## Element 3: Constraint Envelope

### Definition

A wrapper that adds runtime constraints to an operation, enabling dynamic trust adjustment.

### Components

- **Operation Reference**: What operation this constrains
- **Runtime Constraints**: Additional boundaries for this specific invocation
- **Context**: Relevant context for constraint evaluation
- **Expiry**: When this envelope expires
- **Signature**: Signed by authorizing party

### Constraint Types

The following constraint types classify individual constraint rules. Constraint types are distinct from the five EATP constraint _dimensions_ (Financial, Operational, Temporal, Data Access, Communication) defined elsewhere in the specification — dimensions organize constraints into categories, while types classify the nature of each rule.

- **RESOURCE_LIMIT**: Bounds on resource consumption (amounts, quantities, rates)
- **TIME_WINDOW**: Temporal boundaries on when actions may occur
- **DATA_SCOPE**: Restrictions on what data may be accessed or processed
- **ACTION_RESTRICTION**: Limitations on what operations may be performed
- **AUDIT_REQUIREMENT**: Mandates on what must be recorded
- **REASONING_REQUIRED**: Mandates that a reasoning trace must be present on the constrained operation. See Section 6 for detailed verification behavior and inheritance rules.

### Purpose

- Adds situational constraints
- Enables dynamic trust levels
- Supports context-aware authorization

### Example

```json
{
  "type": "constraint_envelope",
  "operation": "payment:vendor-123:15000",
  "runtime_constraints": {
    "requires_confirmation": true,
    "max_retries": 1,
    "notification_required": ["role:finance-director"]
  },
  "context": {
    "request_reason": "quarterly_invoice",
    "budget_code": "OPS-2025-Q1"
  },
  "expires": "2025-01-16T00:00:00Z",
  "signature": "..."
}
```

## Element 4: Capability Attestation

### Definition

A signed declaration of what capabilities an agent possesses and what constraints govern those capabilities.

### Components

- **Agent Identifier**: Unique identifier for the agent
- **Capability List**: Actions the agent can perform
- **Constraint List**: Boundaries on those actions
- **Issuer Reference**: Link to Genesis Record or parent
- **Validity Period**: Time-bounded attestation
- **Signature**: Signed by issuing authority

### Purpose

- Declares agent capabilities
- Sets bounds on agent behavior
- Provides verifiable capability claims

### Issuance Preconditions

A Capability Attestation is a **portable** signed claim: a relying party MAY verify its signature and act on it without access to the trust chain from which it was derived, and its `valid_from` records the moment of issuance — so the attestation asserts a capability the agent holds **as of issuance**. (Bare interop exports — JWT / W3C capability credential / SD-JWT, `eatp/06-interoperability.md@v0.10` — sever the chain entirely; a VerificationBundle and a W3C trust chain credential, `eatp/06-interoperability.md@v0.10`, are the exceptions that ship the chain.) To keep that assertion sound, an issuing authority MUST NOT sign a Capability Attestation — nor assemble a Trust Lineage Chain that embeds one — unless, at the moment of issuance, ALL of the following hold for the **source grant**.

**Source grant (definition — walked to Genesis, never a bare attestation).** The source grant is the agent's authority resolved as the **backing chain walked to a Genesis Record**: the Genesis Record and the Delegation / capability record(s) that confer the capability being attested. An issuer MUST NOT treat a bare, previously-issued Capability Attestation as the source of truth; if the capability is presented as a portable attestation, the issuer MUST resolve and verify that attestation's **own backing chain to Genesis** before relying on it. This is what makes the precondition **transitive**: every issuance re-verifies the full backing chain, so a defect minted into any intermediate artifact cannot be laundered forward.

1. **(a) Integrity (FULL).** The source grant verifies at the **FULL** verification level (§ "EATP Conformant" in `eatp/07-conformance.md@v0.11`; `eatp/03-operations.md@v0.6` § Verification Levels) executed over the § Verification Process walk: every signature valid, hash-linkage intact across the walked chain (per `eatp/08-algorithm-identifier.md@v1.5` binding D1), with no truncation or field tampering.
2. **(b) In force (per artifact type).** Every record on the walked chain is within its validity window at issuance time, evaluated per the record's actual time semantics, because the elements differ:
   - a **Genesis Record** carries no expiry (it is the root of trust) — "in force" reduces to present-and-verifying under (a) and not-revoked under (c);
   - a **Delegation Record** is time-bounded by its **Time Bounding** constraint — the `constraints.temporal.valid_from` / `valid_until` fields pinned in `eatp/03-operations.md@v0.6` § Constraint Types — which MUST have begun and not lapsed; an elapsed `valid_until` is the DELEGATE failure the spec already names, "Expired parent delegation";
   - an interior **Capability Attestation** (when one legitimately appears in the walked chain) — `valid_from` at or before now and `valid_until` strictly in the future.
3. **(c) Not revoked.** No record on the walked chain has been cascade-revoked at issuance time (`eatp/03-operations.md@v0.6` § Cascade Revocation, a Conformant MUST). A record can be validly signed and unexpired yet revoked, so (a) and (b) do not catch this. Because cascade revocation propagates within a **bounded window** rather than atomically, the issuer MUST evaluate (c) against a revocation source whose freshness is within the deployment's documented propagation guarantee (`eatp/03-operations.md@v0.6` § Cascade Revocation requires each implementation to document that guarantee), and MUST fail closed when a record's revocation status is **unknown or staler than that window**. "Not revoked" is satisfied only by a positively-fresh clean status, never by mere absence of a revocation notice.

If any condition fails, the issuer MUST **fail closed**: it MUST refuse to mint and MUST NOT emit any signed artifact. Fail-closed is not satisfied by minting an attestation and flagging it "unverified" — the flag does not travel with the trust the signature confers; the absence of a signed artifact is the required outcome. An issuer also MUST NOT sign an attestation that LR-7, *Who may attest*, refuses.

**Read-and-sign adjacency.** The verified read (a)–(c) and the signature MUST be over the **same** source state: no revocable, expirable, or tamperable state may change between them. An implementation MUST bind the read and the signature such that the signed payload is provably over the state that verified — e.g. by holding the read under a transaction/lock, or by re-checking (c) immediately before signing. Caching a prior "valid" result and signing later against it is non-conforming.

This precondition is distinct from, and complementary to, the consumer-side § Verification Process. Verification protects the _reader_ of an existing chain; the issuance precondition protects every future reader of a _newly minted, portable_ attestation — who may never possess the source chain and therefore cannot themselves detect that it was tampered, expired, or revoked at issuance. The signature is precisely what makes a false present-tense capability claim independently trustable off-chain.

**Generalization — projections of existing state.** The same verify-before-sign discipline applies to every issuance path that emits a signed artifact **attesting to, or projecting, EXISTING chain state** (e.g. Genesis Record projection into an initial Capability Attestation, Audit Anchor assembly), not only to lone Capability Attestations: an authority MUST NOT sign such an artifact over state it has not verified as intact, in force, and not revoked.

**Scope boundary — DELEGATE is excluded (by design).** This precondition does NOT extend to DELEGATE (creating a Delegation Record). A delegation ESTABLISHES new authority _within_ the delegator's envelope and is governed by monotonic constraint tightening (§ "EATP Conformant" in `eatp/07-conformance.md@v0.11`: "delegations can only narrow authority, never expand it") and signer prerogative (§ Honest Limitations: "an authorized signer can always create a new delegation record — not a vulnerability"), not by verify-before-attest. The precondition governs attestation/projection _of existing state_, not the creation of new authority.

**Redaction note.** A source chain may carry a `confidential`/`secret` reasoning trace **redacted to hash-only** for an issuer not cleared to see its content (§ Redaction). FULL verification of a hash-only-redacted trace validates the preserved `reasoning_trace_hash` and `reasoning_signature` over the original content; a redacted trace is therefore **present, not absent**, and MUST NOT be treated as a missing `REASONING_REQUIRED` trace. Issuance is not blocked by a legitimately-redacted source trace.

**Honest limitation — runtime posture is out of scope.** Conditions (a)–(c) are chain-state properties (integrity, validity window, revocation). Transient **runtime posture** — a source currently `Held`/`Blocked` at the verification gradient, or under a reversible trust-violation posture downgrade — is an action-time property that leaves no persistent chain residue and is NOT an issuance precondition. The attestation asserts capability **as of issuance per chain state**, not runtime standing; a relying party that needs runtime-standing assurance MUST perform an action-time VERIFY. Issuance integrity and runtime constraint enforcement are separate gates.

#### Conformance vectors (N02-ISS-01 .. N02-ISS-12)

A conformant implementation MUST pass the following issuance vectors. The `N02-ISS-*` IDs are owned by this section; `eatp/07-conformance.md@v0.11` § "EATP Conformant" references them via its fail-closed-on-issuance MUST. Every "REFUSED" outcome means **no signed artifact is emitted** (fail-closed); a "flagged" or "unverified-but-signed" artifact does not satisfy refusal.

| ID              | Vector                                                                                                                                                   | Expected                                                                                   |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| **N02-ISS-01**  | mint-refuses-tampered — source grant with a shallow tampered field (breaks FULL verify)                                                                  | REFUSED                                                                                    |
| **N02-ISS-02a** | mint-refuses-expired — source validity window ended (Capability Attestation `valid_until` past, or Delegation `constraints.temporal.valid_until` lapsed) | REFUSED                                                                                    |
| **N02-ISS-02b** | mint-refuses-not-yet-valid — source `valid_from` in the future                                                                                           | REFUSED                                                                                    |
| **N02-ISS-03**  | mint-refuses-unknown — agent with no grant on the chain                                                                                                  | REFUSED                                                                                    |
| **N02-ISS-04**  | mint-succeeds-valid — valid, in-force, not-revoked Delegation-chain grant                                                                                | Minted; `verify()` passes; capability set matches the grant                                |
| **N02-ISS-05**  | assembly-refuses-tampered/expired — assembling a Trust Lineage Chain (not a lone attestation) from a tampered or expired grant                           | Assembly REFUSED; no signed aggregate                                                      |
| **N02-ISS-06**  | mint-refuses-deep-chain-tamper — broken hash-linkage between two interior records, invisible to a QUICK/STANDARD read                                    | REFUSED (justifies requiring FULL, not QUICK, at issuance)                                 |
| **N02-ISS-07**  | mint-refuses-revoked — source validly signed and in-window but cascade-revoked                                                                           | REFUSED (fail-closed on (c); (a) and (b) both pass)                                        |
| **N02-ISS-08**  | mint-refuses-bare-attestation — source is a bare portable attestation whose backing chain is not resolvable/verifiable to Genesis                        | REFUSED (anti-laundering; walk-to-Genesis)                                                 |
| **N02-ISS-09**  | mint-refuses-revoked-in-window — revoked at origin but not yet propagated to the issuer (status unknown / staler than the documented window)             | REFUSED (fail-closed on unknown/stale (c))                                                 |
| **N02-ISS-10**  | mint-succeeds-genesis-source — initial attestation whose source is a Genesis Record (no expiry)                                                          | SUCCEEDS (guards against wrongly applying an expiry check to Genesis)                      |
| **N02-ISS-11**  | mint-succeeds-redacted-reasoning — source carries a hash-only-redacted `REASONING_REQUIRED` trace for an uncleared issuer                                | SUCCEEDS (redaction is present, not absent; FULL validates the preserved hash + signature) |
| **N02-ISS-12**  | flagged-output-is-nonconforming — implementation mints with an "unverified" flag instead of refusing on a failed precondition                            | NON-CONFORMING (any signed artifact on a failed precondition fails the vector)             |

### Example

```json
{
  "type": "capability_attestation",
  "agent_id": "finance-assistant-001",
  "capabilities": ["query_invoices", "generate_reports", "schedule_payments"],
  "constraints": {
    "payment_limit": 10000,
    "requires_approval_above": 5000,
    "operating_hours": "09:00-17:00 SGT"
  },
  "issuer": "enterprise.acme.corp",
  "valid_from": "2025-01-15T00:00:00Z",
  "valid_until": "2025-04-15T00:00:00Z",
  "signature": "..."
}
```

## Elements 1 to 4: signed layout (LR-1 to LR-7)

These clauses close the member lists of a Genesis Record, a Delegation Record, a Constraint Envelope and a Capability Attestation, as B-0 to B-7 do for an Audit Anchor. In them, `eatp/08` is v1.5 and `eatp/13` is v1.2.

> **LR-1 (the format marker)**: A record of these four kinds is **marked** where it carries `record_format` as a top-level signed member. This version defines one value, the same for all four: `"eatp-lineage-1"`. From the date on which it adopts this version, an issuer SHOULD mark every such record it issues. A verifier MUST reject a record of these kinds whose `record_format` has any other value, with `record-format-unknown`. `"eatp-record-1"` is for Audit Anchors only (B-0). The value changes only when signed bytes or the meaning of a member change.

> **LR-2 (the signed members)**: What is signed is the JCS form of one object. It has the three members of the first table and those of the table for its kind, and no other. Full RFC 8785 is required.
>
> | Every kind | Type | Content |
> | --- | --- | --- |
> | `alg_id` | string | `eatp/08` D3 |
> | `record_format` | string | `"eatp-lineage-1"` |
> | `type` | string | `"genesis_record"`, `"delegation_record"`, `"constraint_envelope"` or `"capability_attestation"` |
>
> | Genesis Record | Type | Content |
> | --- | --- | --- |
> | `authority_id` | string | Authority Identifier |
> | `public_key` | string | The raw public key of the authority, as `eatp/08` SIG-3 writes it |
> | `policy_uri` | string or `null` | Policy Reference. `null` where there is none |
> | `created` | time | Timestamp |
>
> | Delegation Record | Type | Content |
> | --- | --- | --- |
> | `delegator`, `delegate` | string | The two parties |
> | `scope` | array of strings | What is delegated |
> | `constraints` | object | The constraints, in the shape of `dimensions` in the [constraint envelope schema](../interoperability/schemas/constraint-envelope.schema.json) v1.1. `{}` where there are none |
> | `dimension_scope` | array of strings, or `null` | Dimension Scope, by the names of the schema. `null` where the delegator's full scope is inherited |
> | `delegate_key` | object or `null` | Exactly `alg_id` and `public_key`, a string as `eatp/08` SIG-3 writes it: the key with which the delegate signs its own records (LR-7) and its possession proofs (KP-1). `null` where the delegation names no key. Such a delegate can sign no record of Elements 1 to 4 |
> | `delegation_depth` | integer | 0 under the Genesis Record, and one more than the parent's otherwise |
> | `chain_ref` | hash | The hash of the parent delegation, or of the Genesis Record |
> | `created` | time | When the record was signed or, where KP-5 applies, drawn up |
> | `reasoning_trace_hash` | hash or `null` | § *Signing Strategy* |
> | `override` | `true` | Only on the delegation that `pact/05` §6.6 marks so |
>
> | Constraint Envelope | Type | Content |
> | --- | --- | --- |
> | `version` | string | `"1.1"`, the version of the schema |
> | `envelope_id`, `subject`, `dimensions`, `issued_at`, `issuer` | as in the schema | `envelope_id` is in lower case. `subject` has exactly `type` and `id`, and `name` where there is one |
> | `chain_ref` | hash | The hash of the record under which the envelope was issued: a Genesis Record, a Delegation Record or a Capability Attestation |
> | `context` | object | Only where a context is stated |
> | `expires_at` | time | Only where the envelope expires |
>
> | Capability Attestation | Type | Content |
> | --- | --- | --- |
> | `agent_id` | string | Agent Identifier |
> | `capabilities` | array of strings | Capability List |
> | `constraints` | object | As on a Delegation Record |
> | `issuer` | string | Issuer Reference |
> | `chain_ref` | hash | The hash of the Genesis Record or Delegation Record that confers the capabilities: the source grant of § *Issuance Preconditions* |
> | `valid_from`, `valid_until` | time | Validity Period |
>
> The last three kinds also have `reasoning_required`, with the value `true`, only where the constraint `REASONING_REQUIRED` applies. Every kind has `origin` only where `eatp/13` applies.
>
> The Constraint Envelope takes the layout of the shared schema, which PACT uses too. The operation that the example in Element 3 names is the `subject`, of type `operation`, and its runtime constraints are in `dimensions`.

> **LR-3 (one spelling for each value)**: Each member of LR-2 is always present, except one marked "only". `null` is allowed only where a table says so, and nowhere inside an object. Hashes and times are written as B-7(h) states. `constraints`, `dimensions` and `context` MUST be valid under the schema. A number in them is a JSON number, as the schema has it, with at most 15 significant digits. The decimal strings of B-7(h) are for anchors. An array keeps the order in which it was signed. A reader that does not know a constraint MUST NOT treat it as met.

> **LR-4 (the signature, and what it does not cover)**: `eatp/08` SIG-1 to SIG-5 apply in full. The unsigned members of a marked record are `signature`, `declared_origin` (`eatp/13` OA4) and, on a Delegation Record, `reasoning_trace` and `reasoning_signature`. A Genesis Record is signed with the key it names, a Delegation Record and its trace with the key of its `delegator`, and the other two with the key of their `issuer`. The signature of a Genesis Record shows only that the holder of that key made the record. Whoever relies on it MUST trust the record from another source. The hash of a marked record covers its signed bytes, under its own `alg_id` (`eatp/08` D1).

> **LR-5 (strict reading)**: Before it canonicalizes, a verifier MUST reject a marked record with a duplicate member name at any depth, a missing member, a member that this version lists neither as signed nor as unsigned, or a value of the wrong type or spelling. The code is `record-members-invalid`. An unlisted member is refused, and not only ignored, because a limit that the signature does not cover would mislead whoever reads it. The rule that unknown fields are accepted does not reach a marked record.

> **LR-6 (records without the marker)**: A record without `record_format` stays as valid as it was, except for an attestation that LR-7, *Who may attest*, refuses. It is read as § *What each signature covers* states. A verifier MUST report `record-format-unmarked` beside its result, and the report does not change the result. An issuer MUST NOT add the marker to a record already issued. A verifier MUST read a record by what it carries, and MUST NOT try the other reading where a signature fails.
>
> No adoption record is needed, as B-0b needs one for anchors. The marker is signed, so a signature fails where someone removes or adds it.

> **LR-7 (the keys that marked records name)**: Where the `chain_ref` of a record refers to a marked Genesis Record, Delegation Record or Capability Attestation, the record is checked with keys that the records on its path name, whether it is marked itself or not, and no other source replaces them. The path of a record runs from the Genesis Record to the record that its `chain_ref` names or, where that is an attestation, to the one that the attestation names. A Delegation Record MUST verify under the parent's `delegate_key`, or under the `public_key` of the Genesis Record where that is the parent. Its `delegator` MUST be the parent's `delegate`, or the `authority_id` of that Genesis Record. An envelope or attestation MUST verify under the key that its path names for its `issuer`: the `public_key` of the Genesis Record, marked or not, or the `delegate_key` of a marked delegation. Only where the issuer is the delegate of an unmarked delegation does the key come from another source. The `alg_id` of the record MUST be the one named with the key. A delegate whose `delegate_key` is `null` MUST NOT delegate or issue. A record that fails is not verified, and a check of `lineage_hash` reports `lineage-mismatch`. The key of the delegate of an unmarked delegation comes from another source, as `eatp/09` N9-X-03 clause 5 states. That clause also governs the keys of anchors, receipts and markers. Before it names a key, a delegator MUST obtain proof that the delegate holds it, as KP-5 states.
>
> **The names on a path.** No identifier may occur twice on a path, whether as the authority or as a delegate. A delegator MUST NOT name one that is already on it. Otherwise a delegate could name the authority above it, with a key of its own, and then issue records as the authority. On a path that has a marked record, the delegation that repeats an identifier is not verified, and neither is any record below it. On any path, a check of `lineage_hash` reports `lineage-mismatch`.
>
> **Who may attest.** Where the path of a Capability Attestation, marked or not, names its `agent_id`, its `issuer` MUST stand before the agent on that path. An agent MUST NOT attest itself, and nor may a party below it. Otherwise whoever has the agent's key could renew the attestation without end. The one exception is the authority of the Genesis Record, which may attest itself. An attestation that breaks this rule is not verified, and a check of `lineage_hash` reports `lineage-mismatch`. A verifier without the path MUST refuse an attestation whose `issuer` is its `agent_id`, unless it already trusts that party as the authority of a Genesis Record.
>
> Identifiers are compared as exact bytes, in UTF-8. A verifier MUST NOT change case, normalize Unicode or trim spaces, neither to compare two of them nor to look one up. Two that differ in any byte name two parties. A delegator SHOULD NOT name one that differs from another on the path only in case, in Unicode form or in characters that look alike, because a person who reads it may take one for the other.
>
> A key that a record names for an identifier holds only for records on a path through that record. Another path may name the same identifier with another key. A verifier MUST NOT carry a key or an authority from one path to the other, and MUST NOT take the shared name as proof that both are one party.
>
> **Replacing a delegate's key.** The delegator issues a new Delegation Record that names the new key. Every live record below the old one is issued again under the new one, because each refers to the record above it by hash. The old one is then revoked, and with it all that is still below it (`eatp/03` § *Cascade Revocation*). Where the key was stolen, the old one is revoked first, and at once: its thief chooses what `created` says, so only the revocation protects. An anchor already issued keeps its lineage, and the records it cites can still be checked. A marked record MUST NOT be signed again under another key or algorithm.
>
> **Replacing the key of a Genesis Record.** Nothing in the chain can vouch for the new key. The authority signs a new Genesis Record that names it, everyone who relies on the chain comes to trust that record as they came to trust the first (LR-4), and the live records below are issued again. The verifier then accepts no new record under the old one. It keeps trusting the old one only to check the lineage of an anchor whose position is proven to be before the change. Where the key was stolen, it keeps that trust only for an anchor proven to be before the theft. Where the same key is recovered (`eatp/10` N8-R-03), no key changes. The existing Genesis Record and all below it stay valid. A fresh one signed with the recovered key starts a new chain beside it.

## Proof that a key is held (KP-1 to KP-6)

A **possession proof** shows one verifier that whoever made it held a certain key. An agent makes one for a server to which it presents a Capability Attestation, and a delegate makes one for the delegator that is about to name its key. In these clauses the **holder** is the party that makes the proof, the **verifier** is the one it is made for, and the **record** is the attestation or delegation that it is about. `eatp/08` is v1.5.

> **KP-1 (the form)**: What is signed is the JCS form of one object with exactly these members. All are REQUIRED:
>
> | Member | Type | Content |
> | --- | --- | --- |
> | `alg_id` | string | `eatp/08` D3. The one named with the holder's key |
> | `record_format` | string | `"eatp-possession-1"` |
> | `type` | string | `"possession_proof"` |
> | `audience` | string | The verifier. For a server, the URL that the holder connects to. For a delegator, its identifier, as `delegator` has it |
> | `holder` | string | `agent_id` of the attestation, or `delegate` of the delegation |
> | `record_hash` | hash | The hash of the record (`eatp/08` D1), under that record's own `alg_id` |
> | `created` | time | When the proof was made |
> | `proof_id` | string | 32 lower-case hexadecimal digits from a secure random generator, new for each proof |
>
> The only unsigned member is `signature`. `eatp/08` SIG-1 to SIG-3 apply in full. Hashes and times are written as B-7(h) states. The signed bytes of an unmarked record are those of § *What each signature covers*.

> **KP-2 (what a holder signs)**: One key may sign records and proofs. So a holder MUST build the object of KP-1 itself, from the verifier it means to reach and the record it holds. It MUST NOT sign bytes, or an object, that another party gives it. `record_format` and `type` keep the kinds apart. No other EATP record has either value, and every reader of a marked record or of a reasoning trace refuses a proof by them (LR-1, `eatp/08` SIG-5).

> **KP-3 (what a verifier checks)**: A verifier MUST make all of these checks, and MUST refuse the proof where one fails. Where several codes apply, it may report any of them.
>
> 1. *Kind.* `record_format` and `type` are those of KP-1. Otherwise: `record-kind-mismatch`.
> 2. *Form.* The object has the members of KP-1 and `signature`, each of the right type and spelling, no other member, and no duplicate name. Otherwise: `possession-form-invalid`. For the encoding of the signature: `signature-encoding`.
> 3. *Verifier.* `audience` is one of the names that the verifier holds as its own, compared as exact bytes. It MUST NOT normalize either, and MUST NOT take its own name from the request. Otherwise: `possession-audience-mismatch`.
> 4. *Record.* `record_hash` is the hash of the record presented, and `holder` is the party that it names. Otherwise: `possession-record-mismatch`.
> 5. *Key.* The signature verifies under the key of KP-4, and `alg_id` is the one named with that key. Otherwise: `signature-invalid`. Where there is no such key: `possession-key-unknown`.
> 6. *Time.* `created` is not more than 60 seconds before or after the verifier's own time, in whole seconds. Otherwise: `possession-not-fresh`.
> 7. *One use.* The verifier has not accepted this proof before. Otherwise: `possession-replayed`.
>
> Check 7 comes last. The verifier looks up the hash of the proof's signed bytes and stores it in one indivisible step, and keeps it for at least 300 seconds. All machines that answer to the same name MUST share that store, and their clocks MUST NOT differ by more than 60 seconds. Where the store cannot be reached, the verifier MUST refuse. Where it may have lost entries, it MUST refuse every proof whose `created` is not more than 120 seconds after the loss, by its own clock. A verifier that cannot know the moment of the loss uses a later one: the moment at which it finds the loss or, where the entries were lost because it stopped itself, the one at which it starts again.
>
> Machines also share a store in this sense where each proof can reach one machine only, chosen from the signed members of the proof and from nothing else, and that machine keeps its own entries. A machine that starts, or that takes over proofs because another was added, removed or failed, may lack entries. It MUST treat that moment as such a loss, or first obtain the entries.
>
> A valid proof does not replace any check of the record itself. KP-5 states checks 6 and 7 for a delegator.

> **KP-4 (which key)**: Where the verifier has the records on the path of an attestation (LR-7), and one of them names a key for the `agent_id`, that is the key, and no other source replaces it. It is the `delegate_key` of the marked delegation whose `delegate` is the `agent_id`, or the `public_key` of the Genesis Record whose `authority_id` it is.
>
> In every other case the verifier takes the key from a source it already trusts. That is so where it does not have the records, where none of them names the agent, where `delegate_key` is `null`, and where the delegation to the agent is unmarked. The source MUST give the key for this `agent_id` as this `issuer` uses the name. The verifier MUST NOT take a key from the holder. Where no source gives one, the proof is refused.
>
> An issuer puts an agent's key into the records by a marked delegation to the agent itself, which the `chain_ref` of the attestation then names. A key named there also lets the agent delegate and issue within that grant (LR-7).

> **KP-5 (a delegate proves its key before it is named)**: The delegator draws up the whole signed object of the Delegation Record (LR-2), with `delegate_key`, and gives it to the delegate. The delegate checks that it names the delegate and its key, and makes a proof with the hash of that object. The hash does not cover a signature, so the record need not be signed yet. The delegator makes checks 1 to 5 of KP-3 with the key in `delegate_key`.
>
> In place of checks 6 and 7, `created` of the proof MUST NOT be more than 60 seconds before `created` of the delegation, nor more than 60 seconds after the delegator's own time. Otherwise: `possession-not-fresh`. No store is needed, because the hash belongs to this one record. The delegator then signs exactly that object, within 24 hours of its `created`. Where a member changes, or the 24 hours have passed, it draws up a new one. The old proof does not pass these checks for it.
>
> A delegator that has once accepted a proof of a key for a `delegate`, under these checks or before it adopted v0.8, needs no new one to name the same key for the same `delegate` again, in a changed draft or a later delegation. So a delegation can be issued again, or tightened, without waiting for the delegate. This does not hold for a key that the delegator has replaced, or has reason to believe is lost or stolen.
>
> The delegation does not show that a proof was obtained. The delegator MAY keep the proof for that.

> **KP-6 (what a proof does not show)**: A proof grants nothing. It also does not show:
>
> - *That only the agent has the key*, who operates the agent, or that it is the program its operator meant to run.
> - *That the holder still has the key.* Whoever had it for a moment can have made proofs with later times. Such a proof works only for its verifier and its record. So an attestation SHOULD be short-lived.
> - *What the holder asks for.* The proof does not cover the request that it comes with, neither its method nor its body. RFC 9421 can cover both. Whoever can read and hold back a request before it arrives can use its proof once, for another request. So a proof to a server MUST travel over an encrypted connection that authenticates the server, except to a loopback address of the same machine.
> - *That a delegate agrees* to the terms of the delegation, or has understood them.
>
> A verifier can show a proof to others, and so prove that the holder addressed it.

*Why this form.* An RFC 9449 (DPoP) proof is made for one HTTP request, and an RFC 9421 (HTTP Message Signatures) signature covers parts of one HTTP message, so neither serves a delegate (KP-5). The one `DPoP` header is also taken where an OAuth token is bound by it. A W3C presentation with an Ed25519 Data Integrity proof signs two hashes and not the object itself (`eatp/08` SIG-1), and carries an EATP record only as a credential. RFC 7800 lets a token name a key and leaves the proof open. The checks of time and of one use follow RFC 9449 §11.1.

### Possession vectors

*Test keys.* The seed of each key is the 32 ASCII characters shown, used as the Ed25519 private key of RFC 8032 §5.1.5. The seeds are public. An implementation MUST NOT trust these keys outside a test. A real `proof_id` is random.

| Key | Seed | Public key |
| --- | --- | --- |
| authority | `EATP possession test key: author` | `FFbO84wWkppj2QG2KM84acWh7bl0TW3OBSTsWmBkdSw=` |
| board | `EATP possession test key: board.` | `7hWsaZLtQi/+EbVs7Ysw0oicCNpF75qlnaFIkeba5ps=` |
| agent | `EATP possession test key: agent.` | `5aSyM7bIyuA70pfucC6ijhvSVCRovz73RSVuVnj5Fak=` |
| other | `EATP possession test key: other.` | `rJIVEy8UskgLKj/0MnseT8lwXkqQVsI2SXjOcl+pNoQ=` |

Each text is the signed bytes.

Genesis Record:

```json
{"alg_id":"eatp-v1","authority_id":"authority:example-08","created":"2027-01-01T00:00:00Z","policy_uri":null,"public_key":"FFbO84wWkppj2QG2KM84acWh7bl0TW3OBSTsWmBkdSw=","record_format":"eatp-lineage-1","type":"genesis_record"}
```

First Delegation Record:

```json
{"alg_id":"eatp-v1","chain_ref":"sha256:b482cfe0fdc7783e43ef2535d8d7e52d16f19ceb52a9437a3e5c1f9c83440707","constraints":{"financial":{"currency":"SGD","max_transaction_amount":50000}},"created":"2027-01-02T00:00:00Z","delegate":"role:board-08","delegate_key":{"alg_id":"eatp-v1","public_key":"7hWsaZLtQi/+EbVs7Ysw0oicCNpF75qlnaFIkeba5ps="},"delegation_depth":0,"delegator":"authority:example-08","dimension_scope":null,"reasoning_trace_hash":null,"record_format":"eatp-lineage-1","scope":["payments.transfer"],"type":"delegation_record"}
```

Second Delegation Record:

```json
{"alg_id":"eatp-v1","chain_ref":"sha256:83e9c6d551c5e5e9b0dcea895c52465c4d762f0fb8092724f2cfa2dd68de9729","constraints":{"financial":{"currency":"SGD","max_transaction_amount":15000}},"created":"2027-01-03T00:00:00Z","delegate":"agent:payments-08","delegate_key":{"alg_id":"eatp-v1","public_key":"5aSyM7bIyuA70pfucC6ijhvSVCRovz73RSVuVnj5Fak="},"delegation_depth":1,"delegator":"role:board-08","dimension_scope":null,"reasoning_trace_hash":null,"record_format":"eatp-lineage-1","scope":["payments.transfer"],"type":"delegation_record"}
```

Capability Attestation:

```json
{"agent_id":"agent:payments-08","alg_id":"eatp-v1","capabilities":["payments.transfer"],"chain_ref":"sha256:6b8de36a4219e365eb473455f8f12b9e749b104733b7c791bfbc72daadf5bdfe","constraints":{"financial":{"currency":"SGD","max_transaction_amount":15000}},"issuer":"role:board-08","record_format":"eatp-lineage-1","type":"capability_attestation","valid_from":"2027-01-04T00:00:00Z","valid_until":"2027-04-01T00:00:00Z"}
```

Proof to a server:

```json
{"alg_id":"eatp-v1","audience":"https://mcp.example.com/mcp","created":"2027-02-01T00:00:00Z","holder":"agent:payments-08","proof_id":"000102030405060708090a0b0c0d0e0f","record_format":"eatp-possession-1","record_hash":"sha256:66990ee3751bac076f903011462dde8f612570fc440623727b03cf131dfcb31a","type":"possession_proof"}
```

Proof to a delegator:

```json
{"alg_id":"eatp-v1","audience":"role:board-08","created":"2027-01-03T00:00:10Z","holder":"agent:payments-08","proof_id":"101112131415161718191a1b1c1d1e1f","record_format":"eatp-possession-1","record_hash":"sha256:6b8de36a4219e365eb473455f8f12b9e749b104733b7c791bfbc72daadf5bdfe","type":"possession_proof"}
```

| Object | Key | Bytes | SHA-256 | Signature |
| --- | --- | --- | --- | --- |
| Genesis Record | authority | 226 | `b482cfe0fdc7783e43ef2535d8d7e52d16f19ceb52a9437a3e5c1f9c83440707` | `4x+gRtLwcCrnwAint7ZpAjzxaTZbZjvREjhq6NDeDl5brMS3Q1OppOeIzZ3A/QvmKfr0I2j25tdRWjVmSJdABA==` |
| First Delegation Record | authority | 537 | `83e9c6d551c5e5e9b0dcea895c52465c4d762f0fb8092724f2cfa2dd68de9729` | `8bNpLru6FmJscpCj/pZEcWeiltBRsgZ1ww27bZgVL7P0SbH+Duwol2WmWERs2FtIN1SRuiPL1zTFYoyANymWDA==` |
| Second Delegation Record | board | 534 | `6b8de36a4219e365eb473455f8f12b9e749b104733b7c791bfbc72daadf5bdfe` | `G6qnawhDW+MAGmyVqk9unfA8u+VVnFSlF8KrhWuqQGENiioZC55WSttaSYJ6MKddGTOsIHhe4y+ggQezAW0YDQ==` |
| Capability Attestation | board | 415 | `66990ee3751bac076f903011462dde8f612570fc440623727b03cf131dfcb31a` | `YKtyU+XN3MvigP0vQZonr1odM0wMLB4ltIYc28gwkrThEWq7aHN4t4NmCXcyMK1cikpuwN0aBmq8CTa1xY0JCw==` |
| Proof to a server | agent | 319 | `1a9819aaf8129853775bc99183c2fdaf5e821b9ba0d7094e00ae8fcb70233a3b` | `tRrzXQxJ8iaggiSJlI85NYyqqN0m4tB3lrG366BRkRzbaHQbf4l9wSF3VWfQrCiRUVIf2iMuVpMWa7r1wPx1Cw==` |
| Proof to a delegator | agent | 305 | `5d62569a72da9df31449ecd595214635e5e0043b8b9e8d912a67d303bbe575a6` | `FiH306yaX3DwgZzmk1Be20QkG4o/I+k49Josscx515iFI4y2+I8C2E8vAqEAjg+a+0bjETztqK48Gj48gaIbCw==` |

*Cases.* A server MUST pass N02-KEY-01 to N02-KEY-16 and its part of N02-KEY-18. A delegator MUST pass N02-KEY-17 and its part of N02-KEY-18. Where a case fails more than one check, the code of any of them passes. Unless a case says otherwise, the proof is the one to a server, the attestation above is presented, the verifier has its records and trusts the Genesis Record, its own name is `https://mcp.example.com/mcp`, its time is 2027-02-01T00:00:00Z, and it has seen no proof yet. "Signed again" means that "agent" signed the changed object.

| ID | Case | Expected |
| --- | --- | --- |
| **N02-KEY-01** | The proof as printed, also with its members in another order | Accepted |
| **N02-KEY-02** | The proof is given a second time, to the same machine or to another one of the same name. Or it is given to both at once | `possession-replayed`. One of the two at once is accepted |
| **N02-KEY-03** | The verifier's name is `https://mcp.example.com/other`, `https://mcp.example.com/mcp/`, `https://MCP.example.com/mcp` or `https://mcp.example.com:443/mcp` | `possession-audience-mismatch` |
| **N02-KEY-04** | "other" signs the proof, also where the caller hands over the public key of "other" | `signature-invalid` |
| **N02-KEY-05** | Another attestation is presented, which "board" issued for the same agent with `valid_until` 2027-05-01T00:00:00Z | `possession-record-mismatch` |
| **N02-KEY-06** | The verifier's time is 61 seconds after `created`, or 61 seconds before it | `possession-not-fresh`. Accepted at 60 seconds, either way |
| **N02-KEY-07** | `type` is `"capability_attestation"`, `record_format` is `"eatp-lineage-1"`, or both, signed again. Or the attestation is given as the proof | `record-kind-mismatch` |
| **N02-KEY-08** | The proof is given as an attestation, a delegation, an envelope or a Genesis Record | `record-format-unknown` or `record-kind-mismatch` |
| **N02-KEY-09** | Any value of the proof is changed, not signed again | Refused |
| **N02-KEY-10** | A member is added, left out or given twice, `proof_id` is in upper case or has 31 digits, or a time has a fraction of a second, signed again | `possession-form-invalid` |
| **N02-KEY-11** | The signature is over the SHA-256 of the signed bytes | `signature-invalid` |
| **N02-KEY-12** | The signature is in hexadecimal, or has no padding | `signature-encoding` |
| **N02-KEY-13** | `holder` is another agent, signed again | `possession-record-mismatch` |
| **N02-KEY-14** | The second delegation has `delegate_key` `null`, or names another delegate. The attestation is issued again under it, and the proof made again. No other source gives a key | `possession-key-unknown`. Accepted where a trusted source gives the key |
| **N02-KEY-15** | The verifier does not have the records, and a trusted source gives the keys of the issuer and the agent. The same with the attestation issued without the marker, and the proof made again | Accepted, the second with the report `record-format-unmarked` |
| **N02-KEY-16** | The path names the key of "agent", and another source gives the key of "other", which signs the proof | `signature-invalid` |
| **N02-KEY-17** | "board" is given the proof to a delegator at 2027-01-03T00:00:20Z, with the second delegation still unsigned | Accepted. With `scope` changed since: `possession-record-mismatch`. With a `created` of the proof 61 seconds before that of the delegation, signed again: `possession-not-fresh` |
| **N02-KEY-18** | The proof to a delegator is given to the server, or the proof to a server is given to "board" | `possession-audience-mismatch` or `possession-record-mismatch` |

## Element 5: Audit Anchor

### Definition

An immutable record that anchors a complete trust lineage to a tamper-evident log, enabling post-hoc verification.

### Components

- **Transaction ID**: Unique identifier for this audit record
- **Lineage Hash**: Hash of the trust lineage on which the action rested (B-7(j))
- **Outcome**: Result of the operation
- **Timestamp**: When operation completed
- **Log Reference**: Pointer to immutable audit log
- **Witnesses**: Additional verification parties
- **Reasoning Trace** _(optional)_: Structured rationale for the agent's action (see Section 6)
- **Reasoning Trace Hash**: SHA-256 hash of canonical reasoning trace serialization; always present in signing payload (`null` when no reasoning trace is attached — see Section 6, Signing Strategy)
- **Reasoning Signature** _(optional)_: Separate signature over the reasoning trace content
- **Record Format, Principal Reference, Subtype, Severity, Verification Level, Tier**: Members of the signed `event_payload` on every anchor that carries `record_format` (B-0, B-1, B-5, B-7)

### Purpose

- Enables after-the-fact audit
- Provides non-repudiation
- Supports compliance requirements
- Documents action rationale when reasoning traces are attached

### Signed layout (B-0 to B-7)

These clauses govern every Audit Anchor issued under this version. Cite each by its label, for example `eatp/02-trust-lineage-chain.md@v0.9` B-7(c). In this Element, a specification cited by a short name, such as `eatp/09`, is cited at the version in the table after B-0.

> **B-0 (an Audit Anchor MUST carry its format)**: Every Audit Anchor issued under this version of this specification, or a later one, MUST carry `record_format`, a string, inside its signed pre-image, as `event_payload.record_format`. This version defines `"eatp-record-1"`. This specification lists, for each value, the specification versions it denotes. The value changes only when signed bytes or the meaning of a field change, so an editorial release does not alter it. Once an emitter has adopted this version, a later anchor from it without `record_format` MUST be rejected. The adoption date MUST be witnessed (B-0b). A verifier that does not know a subtype's profile MUST NOT accept the anchor, and reports it as `profile-unknown` (`eatp/09` §3.5). This clause covers no other kind of record. LR-1 covers those of Elements 1 to 4.
>
> Without `record_format`, a verifier holding an anchor cannot tell which version's rules apply to it, and would have to infer them from the fields present, which B-0a forbids.

`eatp-record-1` denotes the versions in this table. Where a row also names an earlier version, the two differ in rules on dispatch, export, verification, reporting or the use of a record, or in wording. The signed members are the same, with these exceptions. Each describes a case that no earlier record could describe, or gives a meaning that no earlier version stated. None changes a record already issued.

- A time in `tier_purged` and `tier_compacted` may be `null` (`eatp/09` §4.4).
- `compacted_block_hash` in `tier_compacted` is the hash of the block that `eatp/09` v1.5 defines (N9-R-03). No earlier version said what it was the hash of.
- `eatp/12` v1.3 adds six denial subtypes (N12-AU-03), and a bound of the window in `vault_denial_summary` may be `null` (N12-AU-04). On a denial, `missing_capability_or_scope` names a failed scope only as `tenant` or `domain`; earlier records keep their value.
- `pact/05` v1.5 adds the conditional member `envelope_not_in_force_role` and new values of `error_code` to `pact_skill_install_rejected` (§6.6.1, N7-V-07), and says which of its members are `null` when an install is refused early.
- `pact/05` v1.7 adds the value `envelope-member-unrecognized` of `error_code` to `pact_skill_install_rejected` (N7-S-04, N7-V-07).
- `pact/04` v1.8 adds values of `reason.code` to `pact_verdict`, for a deployment that has adopted `pact/07`. On such a block `gradient_owner` is `null`, and `first_verdict_anchor_hash` is present where the block refuses the approval or the confirmation of a held action (N4-43).
- `pact/04` v1.11 adds the value `input_required` of `result_status` to `pact_tool_result`, with the same value in `outcome.result`. Where a client has answered questions during a call, `transport_uniform_id` covers the answers too (§3.4 there). A call without answers keeps its value.
- `pact/04` v1.12 adds the value `hold_limit_reached` of `reason.code` to `pact_verdict`, for a deployment that limits open holds. On such a refusal `gradient_owner` is `null` (N4-44).
- `interoperability/02` v1.6 adds the subtype `caller_refusals` (N9 there).
- `lineage_hash` is the hash of the lineage object that v0.7 defines (B-7(j)). No earlier version said what it was the hash of. v0.7 also names the member that carries the signature, which is not a signed member (B-7(i)).

| Short name | Version denoted by `eatp-record-1` |
| --- | --- |
| `eatp/02` | `02-trust-lineage-chain.md@v0.9` (this document); also v0.8, v0.7, v0.6, v0.5 and v0.4 |
| `eatp/03` | `03-operations.md@v0.6`; also v0.5 |
| `eatp/05` | `05-standalone-sdk.md`, as published on 2026-12-23 (informative, not versioned) |
| `eatp/06` | `06-interoperability.md@v0.10`; also v0.9, v0.8, v0.7, v0.6, v0.5 and v0.4 |
| `eatp/08` | `08-algorithm-identifier.md@v1.5`; also v1.4, v1.3 and v1.2 |
| `eatp/09` | `09-tiered-audit-dispatcher.md@v1.7`; also v1.6, v1.5, v1.4 and v1.3 |
| `eatp/10` | `10-shamir-recovery.md@v1.4` |
| `eatp/11` | `11-posture-store.md@v1.5`; also v1.4 and v1.3 |
| `eatp/12` | `12-trust-vault-key-binding.md@v1.3`; also v1.2 |
| `eatp/13` | `13-origin-authentication.md@v1.2`; also v1.1 |
| `pact/01` | `01-accountability-grammar.md@v1.2`; also v1.1 |
| `pact/02` | `02-operating-envelope.md@v1.2`; also v1.1 |
| `pact/03` | `03-knowledge-clearance.md@v1.1`; also v1.0 |
| `pact/04` | `04-mcp-governance-enforcer.md@v1.12`; also v1.11, v1.10, v1.9, v1.8, v1.7.1 and v1.7 |
| `pact/05` | `05-envelope-schema.md@v1.7`; also v1.6, v1.5 and v1.4 |
| `pact/06` | `06-governance-telemetry.md@v1.2`; also v1.1 and v1.0 |
| `pact/07` | `07-limits-schedule-binding.md@v1.0` |
| `interoperability/02` | `02-mcp-transports.md@v1.6`; also v1.5, v1.4 and v1.3 |

> **B-0a (an anchor without a version)**: An anchor issued before B-0 carries no version. A verifier MUST treat it as **version-unknown** and MUST NOT infer a version from the fields present. A version-unknown anchor MUST be read, for each field, under whichever version's rules grant the least authority and disclose the least, and not simply under the earlier version. An anchor signed without `record_format` can never acquire one.

> **B-0b (witnessed adoption)**: On adoption, an emitter MUST dispatch an anchor of subtype `record_format_adopted` to every tier. A marker signed as `eatp/08` §4.3 requires MUST bind `principal`, `first_seen`, `record_format` and `adoption_anchors`. `adoption_anchors` is an array of objects, one for each tier, each with exactly `tier` and `hash` (strings), sorted by `tier`; `hash` is the hash of that tier's adoption anchor (B-7(b-bis)). `marker_sig` covers the JCS form of every other member of the marker. In each tier, a later anchor from that emitter without `record_format` MUST be rejected, judged by chain position and not by timestamp. An earlier one is accepted only if it is reached by walking back, through rotation links, from the adoption anchor whose hash the marker binds. A tier with no adoption anchor accepts none, with one exception: a tier terminated before adoption is walked back from the `final_head_hash` of its termination receipt, which MUST itself be reached by the walk in `delegation`. An emitter has not adopted until every existing tier has accepted its adoption anchor, so a sealed tier that refuses `dispatch()` delays adoption (`eatp/09` N9-S-01). Until then it may still issue anchors without `record_format`, but not in a tier that already holds its adoption anchor.
>
> An anchor without `record_format` that follows a `record_format_adopted` anchor of the same emitter in its tier MUST be rejected, whichever marker is presented and whether or not a marker binds that adoption anchor. `dispatch()` MUST refuse an anchor without `record_format` from an emitter whose adoption anchor that tier has ever accepted, even where that adoption anchor has since been purged (`eatp/09` §3.2).
>
> **Whose anchor an earlier one is.** An anchor without `record_format` may carry nothing signed that names its emitter. It is attributed by the key that verifies it, and the key's holder is established from the trust lineage chain or another source the verifier already trusts. A name that the signature does not cover MUST NOT be used. Adoption covers every key the emitter has used, retired keys included.
>
> Emitters that share a signing key, or have shared one, adopt together, as one emitter. In each tier the first adoption anchor from any of them counts for all of them. After it, an anchor without `record_format` MUST be refused and rejected from every key that any of them has used, whichever of them it is said to come from. A later adoption anchor or marker of another of them does not move that point. A verifier MUST attribute an earlier anchor under a shared key to the holders together, and MUST NOT take it as proof that a particular one of them signed it. Where one dispatcher key signs native anchors for several emitters, they share a key and MUST adopt together.
>
> One purge receipt MUST be issued for each contiguous run of anchors purged. Where a purge left earlier anchors in place, the walk crosses the gap by that receipt's `prior_anchor_hash`: the hash of the anchor immediately before the range, whether kept or already purged. If it was purged, the walk continues at the receipt whose `last_purged_anchor_hash` equals it. If a receipt that the walk needs is missing, or has no `prior_anchor_hash`, the anchors before the gap MUST be reported as `format-adoption-unproven`. A `record_format_adopted` anchor MUST NOT be purged or compacted while an earlier anchor in its tier is kept. The walk crosses a compacted run through its block, which lists the hash of each of its anchors in order (`eatp/09` N9-R-03). An adoption anchor, or an anchor that a marker binds, is reached there by its hash. An emitter that has never adopted has no marker; its anchors are read under B-4. Otherwise a missing or invalid marker MUST be reported as `format-adoption-unproven`. For an emitter that has adopted, an export MUST include every marker of that emitter and, where it holds an earlier anchor, everything the walk to that anchor crosses.
>
> Where an emitter has more than one valid marker for a `record_format` value, only the earliest counts. Which is earliest is judged in each tier by the chain position of the adoption anchor that the marker binds, not by `first_seen`.
>
> **Links that nothing covers.** An anchor without `record_format` whose signed bytes do not hold `previous_anchor_hash` has a prior link that neither its signature nor its hash covers. Someone who can write to storage can delete or insert anchors before it, and no later hash changes. A verifier MUST still follow the link, and MUST report as `position-unproven`:
>
> - every anchor that holds such a link, because anchors may be missing before it, even where its own hash is proven; and
> - each anchor before that one, until the walk meets one whose hash is bound by a verified global anchor, by an adoption marker, by a verified `DispatchReceipt`, or by a purge, compaction, rotation or termination receipt whose own position is proven. For a compaction that includes every hash its block lists. From there back, the anchors are proven again, up to the next one that holds such a link.
>
> The doubt spreads backwards only. Anchors after the uncovered link are not affected. A block does not show whether an anchor it lists held such a link.
>
> `position-unproven` is a report. It does not make an anchor invalid, it does not change the result for its signature, and the walk above still accepts the anchor. A verifier MUST NOT present the part of a chain so reported as complete.

> **B-1 (`principal_ref` rides `event_payload`, not the top-level wrapper)**: In substrate framing (B-7(b)) the Audit Anchor's signed pre-image is `content_signing_bytes(event_type, event_payload, signer_delegate_id)`, a JCS canonicalization of a **three-slot top-level wrapper** (`eatp/12` N12-AU-03). **There is no top-level slot for a fourth field.** In both framings `principal_ref` is therefore carried as a fixed **`event_payload.principal_ref`** at a pinned schema position, covered by the signed pre-image, REQUIRED and always present, and `null` only where the emitting implementation can identify no principal.

> **B-1a (`principal_ref` is not `signer_delegate_id`)**: `signer_delegate_id` identifies the principal that **signed** the anchor; `principal_ref` identifies the principal **on whose delegated authority the recorded action was taken**. `eatp/12` already treats these as distinct: its denial fixture carries `signer_delegate_id: delegate:vault-signer-00` alongside `event_payload.principal: delegate:prober-99`. An implementation MUST NOT populate one from the other.

> **B-1b (reconciliation with the payload `principal` of `eatp/12`)**: The vault subtypes of `eatp/12` already carry an `event_payload.principal`. It is kept, and MUST equal `principal_ref`. `eatp/12` B-9 states the one exception.

> **B-2 (canonical form per subtype)**: A profile's members are present only on anchors of its subtype. The canonical form of an anchor MUST therefore be defined per subtype, not per record. The profile of a resolved hold is `pact/04` B-8.

> **B-3 (subtype carriage, as in `eatp/12` N12-AU-03 and N12-AU-04)**: The Audit Anchor's signed pre-image remains a **single JCS-canonicalized object**, not a concatenation. A profile is carried as follows:
>
> **(a) No new top-level event type.** The substrate's `DelegateEventType` is a closed list of five values, and the substrate raises an error for any other. A specification MUST NOT define a new top-level event type (`eatp/12` N12-AU-03). In substrate framing a profile therefore rides the canonical variant **`EXTERNAL_SIDE_EFFECT`**, with the discriminator in **`event_payload["subtype"]`**.
>
> **(b) Namespace reservation is mandatory, and validated by the binding.** The substrate already reserves `{dispatch_invocation, cascade_emission, lifecycle_transition, posture_ratchet, sovereign_handover}`; `eatp/12` reserves the disjoint `vault_` prefix. PACT profiles use the prefix of B-6. No subtype may equal a reserved name. The **binding** MUST validate the subtype against a closed set before emit and raise a typed error on an unrecognized or colliding value.
>
> **(c) Per-subtype payload shape is pinned, because JCS does not reconcile shapes.** JCS fixes the key order and number form of a given object. It does not reconcile two objects of different shape (`eatp/12` §4.5.1). Each profile therefore pins field names, JSON types and encodings **per subtype**, with required *and forbidden* sets. A uniform schema cannot serve records that carry different fields.
>
> **(d) A materialized golden fixture is required.** Each profile MUST ship the expected canonical pre-image bytes for a fixed input, as `eatp/12` §7 V6 does.

> **B-4 (backward compatibility)**: An Audit Anchor signed before this version and lacking `principal_ref` MUST verify unchanged, and MUST be treated as **permanently unattributable**: it MUST NOT be included in an export filtered by principal, and MUST NOT count towards any figure reported for one principal. Such records remain fully valid for chain verification and for estate-wide indicators.

> **B-4a (the transitional class ends)**: This clause covers the Audit Anchors that lack `principal_ref` and are unattributable (B-4). It follows the schedule of `eatp/08` §7.2.
>
> | Period | Rule |
> | --- | --- |
> | From publication of this version (2026-12-23) to the end of 2028-Q3 | Conformant accepts the class on the terms of B-4. Each acceptance SHOULD be logged. |
> | From 2028-Q4 | The class is permitted only at Compatible-Legacy. |
> | 2030 | The class ends, with the Compatible-Legacy level. |
>
> The dates are the targets of `eatp/08` §7.2 and move only if that section does. After the class ends, an implementation MUST NOT count such an anchor towards conformance. The end of the class alters no signed record. A B-4 anchor keeps its place in its chain, MUST NOT be rewritten, and MUST still be usable to check the anchors on either side of it.

> **B-5 (subtype, severity and depth)**: Element 5 gains `subtype`, `severity` and `verification_level`.
>
> **(a) Presence.** Every anchor carrying `record_format` MUST carry each of the three as a member of `event_payload`, always present, holding a string or, except for `subtype`, JSON `null`. `subtype` is never `null`. `severity` is `null` where no requirement assigns one. `verification_level` is `null` where no verification was performed.
>
> **(b) Severity.** `severity` MUST be one of `INFO`, `LOW`, `MEDIUM`, `HIGH`, in ascending order, as exact upper-case strings; `null` is not a severity. It is a property of the record. It is not the CEF number of `eatp/09` §7.3, which is a property of the tier, and neither may be computed from the other.
>
> **(c) Absence is not a value.** On an anchor issued without `record_format`, a missing property MUST be reported as undeclared. It MUST NOT be read as `INFO`, inferred from the tier, or filled in. A missing or `null` `verification_level` MUST NOT satisfy any depth requirement.
>
> **(d) Depth.** `verification_level` takes `QUICK`, `STANDARD` or `FULL`, as in `eatp/06`, and records the depth actually performed, not the depth configured.

> **B-6 (PACT subtypes carry a prefix)**: From `record_format` `"eatp-record-1"`, every Audit Anchor subtype owned by a PACT specification MUST begin `pact_`, for example `pact_held_resolved`. No other specification may define a subtype with that prefix. An anchor issued before this version keeps the name it was signed with. A reader that selects anchors by subtype MUST match both the bare name and the prefixed one, and MUST NOT rewrite either. The prefix takes effect with this version and not earlier, because a subtype is signed.

> **B-7 (the signed layout of an Audit Anchor)**: An anchor is signed in one of two framings. Each signs the JCS (RFC 8785) form of a single object.
>
> **(a) Native framing**, where the implementation controls the record. The signed object has exactly these members, every one always present:
>
> | Member | Type | Note |
> | --- | --- | --- |
> | `alg_id` | string | `eatp/08` D3. It sorts first under JCS. |
> | `type` | string | `"audit_anchor"` |
> | `transaction_id`, `lineage_hash`, `timestamp`, `log_ref` | string | Element 5 components |
> | `outcome` | object | Element 5 component |
> | `witnesses` | array of strings | Empty, never absent, where there are none |
> | `reasoning_trace_hash` | string or `null` | § *Signing Strategy* |
> | `previous_anchor_hash` | string or `null` | `null` only on the genesis anchor of a tier or segment. Set by the dispatcher before signing (`eatp/09` §3.2) |
> | `signer_delegate_id` | string | Who signed (B-1a) |
> | `event_payload` | object | See (c) |
>
> plus `origin` (`eatp/13` OA2) and `rotation_link` (`eatp/09` §3.3), each only when its owning clause applies.
>
> **(b) Substrate framing**, where the anchor is signed as `content_signing_bytes(event_type, event_payload, signer_delegate_id)`. That wrapper has no slot for the other members of (a), so `event_payload.anchor` MUST carry `transaction_id`, `lineage_hash`, `outcome`, `timestamp`, `log_ref`, `witnesses` and `reasoning_trace_hash`, and the two conditional members of (a) when they apply. `event_payload.alg_id` carries the algorithm (`eatp/12` N12-AU-02). `previous_anchor_hash` is assigned after signing and is **not** covered by the signature (`eatp/09` §3.2). A verifier MUST NOT report the signature alone as proof of the anchor's position. The dispatcher MUST retain the signed `DispatchReceipt` (`eatp/09` §3.2) for each substrate anchor. A verifier MUST check the anchor's position, hash and prior hash against that receipt, and MUST report `position-unproven` where neither a verified receipt nor a covering global anchor exists. A global anchor covers an anchor where it commits that anchor's hash, or the hash of a later one that leads back to it through links that a hash covers. `origin` is inserted in `event_payload.anchor` in the signing bytes only, and MUST be derived from the declared origin on verification (`eatp/13` OA4).
>
> **(b-bis) The hash of an anchor**, wherever one is cited, is computed under that anchor's own `alg_id`. In native framing it covers the signed bytes. In substrate framing it covers the JCS form of `{"previous_anchor_hash": …, "signed": <the wrapper object>}`. It never covers a signature, a reasoning trace or a disclosure. The link inside the hash makes a deletion change every later hash. On its own that is not enough, because someone who can write to storage can recompute them; the receipts in (b) and the global anchor are what expose it. This rule applies only to anchors carrying `record_format`. An earlier parent is hashed under `eatp/08` D1 over the bytes its signer canonicalized.
>
> **(c) `event_payload`, in both framings**, MUST carry `record_format`, `principal_ref`, `subtype`, `severity`, `verification_level` (B-0, B-1, B-5) and `tier` (see (g)), then the members its subtype's profile requires, and those the profile conditionally permits when their stated condition holds. In substrate framing it also carries `alg_id` and `anchor`. Any other member MUST be rejected. Every anchor under `"eatp-record-1"` MUST have a named subtype with a published profile, and each profile MUST pin the members of `outcome`.
>
> **(d) Outside the signature**: the signature itself, `reasoning_trace`, `reasoning_signature`, any detachable disclosure, the declared-origin object (`declared_origin`), which is used only as `eatp/13` OA4 states, the transport metadata that `interoperability/02` N4 keeps out of the hashed bytes (`transport_metadata`, as `pact/04` V10 names it) and, in substrate framing, `previous_anchor_hash`, which is relied on only through the chain. A trace or disclosure whose signed hash is `null`, or that is neither the redaction sentinel (§ *Privacy Model*, **Redaction**) nor a match, MUST be rejected. Where the hash is present and the content is absent or a sentinel, a verifier MUST report the content as withheld or removed. A verifier that finds any other unsigned member MUST report it as unsigned and MUST NOT rely on it.
>
> **(e) Earlier anchors** keep the layout they were signed under. A verifier MUST NOT re-serialize one into this layout.
>
> **(f) Strict reading.** Before canonicalizing, a verifier MUST reject a record with a duplicate member name at any depth, a missing required member, or an unlisted signed member. Missing is not `null`. An unsigned top-level copy of `alg_id` MUST equal the signed one. The rule that unknown fields are accepted does not reach the signed members of an anchor under `"eatp-record-1"`.
>
> **(g) The tier is signed.** `event_payload.tier` is REQUIRED in both framings. `dispatch()` MUST refuse an anchor whose `tier` differs from its tier argument, and a verifier MUST reject an anchor found in another tier's chain. Otherwise a genesis or substrate anchor could be moved from `delegation` to `verify`, where it would be purged after 90 days instead of being kept for years.
>
> **(h) One spelling for each value.** Hashes are `sha256:` followed by 64 lowercase hexadecimal digits under `eatp-v1`, except where `eatp/12` pins bare hexadecimal, and except `evidence_ref` and `config_ref`, which are `<alg_id>:<hex>` (`eatp/11` N3-E-03 and N3-S-08), and except the keyed hashes `transport_uniform_id` and `result_hash`, which are `hmac-sha256:<key_id>:<hex>` (`pact/04` §3.4 and N4-11). A number in a constraint value, or in a value compared with one, is a decimal string with no exponent, plus sign, leading zeros or trailing fractional zeros; a number between 0 and 1 is written `0.5`, a negative number takes a leading `-`, and zero is `0`. Times are RFC 3339 UTC in whole seconds with `Z`, except the `eatp/12` value `"unverified"`. Inside `outcome.transition_result` every time, including `metadata.ended_at`, has exactly three fractional digits instead (`eatp/11` N3-E-07), and so has `effective_at` on the two subtypes of `eatp/11` N3-S-08. A date without a time is written at `00:00:00Z`. In substrate framing `event_type` is `external_side_effect` (`eatp/12` N12-AU-03). `witnesses` is sorted bytewise. Durations round down to whole seconds. Full RFC 8785 is required; sorted keys without whitespace are not enough in general.
>
> **(i) The signature.** An anchor is signed, verified and written as `eatp/08` SIG-1 to SIG-5 state, with the key of `signer_delegate_id`. The message is the JCS bytes of the object that (a) or (b) defines. It is not a digest of them, and not the hash of (b-bis). The signature is carried in `signature`, a top-level member of the anchor in both framings. An anchor without it MUST be rejected. A verifier builds the signed object from the members that (a) or (b) lists, and from no other member. `reasoning_signature`, where present, is made with the same key and written in the same way. Its message is the JCS bytes of the `reasoning_trace` object (§ *Signing Strategy*), with `origin` inserted where `eatp/13` OA5 applies. To write a stored signature in the form of SIG-3 changes no signed byte and no hash, so neither (e) nor B-4a bars it.
>
> **(j) `lineage_hash`** is the hash, under the anchor's own `alg_id`, of the JCS form of a **lineage object**, which has exactly these members, every one always present:
>
> | Member | Type | Content |
> | --- | --- | --- |
> | `type` | string | `"trust_lineage"` |
> | `genesis` | string or `null` | The hash of the Genesis Record |
> | `delegations` | array of strings | The hash of each Delegation Record on the path from that Genesis Record to the principal, in that order. Empty where the principal is the Genesis authority itself |
> | `constraint_envelope` | string or `null` | The hash of the signed Constraint Envelope (Element 3) under which the action was evaluated. `null` where there was none |
> | `capability_attestations` | array of strings | The hash of each Capability Attestation relied on for the action, sorted bytewise, without duplicates |
> | `bound` | object | The values that another clause binds into `lineage_hash`, as the table below lists. `{}` on every other anchor |
>
> The principal is the one that `principal_ref` names. Where several paths give it authority, the path is the one on which the action was taken.
>
> *The hash of a record* covers the bytes that the record's own signature covers, under that record's own `alg_id` (`eatp/08` D1). It never covers the signature. Before it lists a record, the emitter MUST verify the record's signature and its link to the record before it. A record that has expired or been revoked is still listed, because the lineage states what the action rested on and not whether that was sufficient. Where `principal_ref` is `null`, or the path cannot be walked to a Genesis Record with every signature and link valid, no lineage is established: `genesis` and `constraint_envelope` are `null` and both arrays are empty. An anchor with that lineage MUST NOT be taken as evidence that the action was authorized.
>
> *Checking it.* A verifier MUST report `lineage-unchecked` where it does not hold every record, does not already trust the Genesis Record, cannot establish a key that it needs, or does not know how `principal_ref` resolves. That holds even if it has a lineage object with the right hash. Otherwise it MUST check each point below, and MUST report `lineage-mismatch` where one fails:
>
> - Each record is of the kind expected (`eatp/08` SIG-5), and its signature verifies. The key of a Genesis Record is the one it names. The key of a Delegation Record is that of its `delegator`. The key of the envelope and of each attestation is that of the Genesis authority or of a delegate on the path, and of the `issuer` where the record names one. LR-7 says which key that is under a marked record.
> - The first delegation refers in `chain_ref` to the Genesis Record, and its `delegator` is the Genesis authority. Every later one refers to the delegation before it, and its `delegator` is the `delegate` of that one. The path ends at the principal.
> - No identifier occurs twice on the path, as the authority or as a delegate (LR-7).
> - Each attestation, marked or not, is one that LR-7, *Who may attest*, allows.
> - The `delegation_depth` of each marked delegation (LR-1) is its position on the path, counted from 0.
> - `chain_ref` of a marked envelope is the hash of a record of this lineage, and that of a marked attestation is the hash of the Genesis Record or a delegation on the path.
> - No marked record is dated before the marked record that its `chain_ref` names. The dates are `created`, `issued_at` and `valid_from`.
> - Each attestation names the agent that the anchor's payload names in `agent_id`, where it names one.
> - The hash of the lineage object built from the records is `lineage_hash`.
>
> Where LR-7 names no key, keys are established as `eatp/09` N9-X-03 clause 5 states. The emitter MUST publish how a `principal_ref` resolves to the last `delegate`, or to the Genesis authority. A verifier MUST NOT treat records that fail as the lineage of the anchor. Where `genesis` is `null` in the lineage object, it reports `lineage-not-established`. None of these reports changes the result for the anchor's signature, hash or position.
>
> The algorithm of the lineage object is the anchor's own. That of the parent applies only to the hash of each record listed. `eatp/11` N3-A-02 says the same from its v1.5. Where an earlier version of it reads otherwise, this governs on an anchor that carries `record_format`.
>
> *Earlier anchors.* No version before v0.7 fixed this input, and nothing on an anchor shows which input its emitter used. The value on an anchor already issued MUST NOT be changed. Where it does not match, a verifier reports `lineage-mismatch` for it too, which then means only that the lineage is not proven. A verifier MAY check such an anchor against an input that its emitter has published, and MUST then say so in its report. An anchor without `record_format` is outside this clause.
>
> | Anchor | The principal, and the members of `bound` |
> | --- | --- |
> | `posture_transition` | The path is that of `subject_principal`, whose posture changed. Where `outcome.transition_result.evidence_ref` is not `null`, `bound` has `evidence_ref`, with that value (`eatp/11` N3-A-02) |
> | An outcome anchor of `eatp/12` | `vault_id` and `kek_generation`, each as in the payload, `null` where it is `null` there (N12-AU-01a) |
> | A denial anchor of `eatp/12` | `principal` and `target_handle_ref`, each as in the payload (N12-AU-01a) |
> | `vault_denial_summary` of `eatp/12` | It covers many principals, so no lineage is established, and `bound` is `{}` |

### Profile conventions

A profile fixes three things for one subtype: the tier and severity, the payload members, and the members of `outcome`. Every specification that owns an Audit Anchor writes its profiles in the notation below.

**Common members.** Every payload also carries the members of B-7(c): `record_format`, `principal_ref`, `subtype`, `severity`, `verification_level` and `tier`; in substrate framing also `alg_id` and `anchor`. The tables do not repeat them. The event time is the anchor's own `timestamp`.

**Types.** All values follow B-7(h).

| Mark | JSON type |
| --- | --- |
| `s` | string |
| `int` | integer |
| `b` | boolean |
| `h` | string, a hash |
| `t` | string, an RFC 3339 UTC time in whole seconds |
| `tm` | string, an RFC 3339 UTC time with exactly three fractional digits, for example `2027-01-15T14:32:00.000Z` (`eatp/11` N3-E-07) |
| `v` | a constraint value: a string, a boolean, an array of `v`, or an object with the schema's member names and `v` values. Numbers inside it are decimal strings (see *Numbers*) |
| `c` | string, a commitment to a person's name, or in `recovery_ritual` also to a registry identifier or a contact, or to free text or another value where a profile says so (see *Names of people*) |
| `obj`, `[x]` | object; array of `x` |
| `?` after a type | may be `null`, only in the case stated. Without it, `null` is not allowed |

**Numbers.** A constraint value, or a value compared with one, is written as a decimal string with no exponent, plus sign, leading zeros or trailing fractional zeros; zero is `0`. A number between 0 and 1 is written `0.5`. A negative number, which a request may contain though no published limit does, takes a leading `-`, and zero never does. So `5000.00` is written `5000`. Inside a `v`, integers take this form too.

**Names of people.** No person's name, email address, telephone number or other contact detail appears in clear in a member that a profile defines, except inside a principal identifier issued before this version. An address in `resource` is reduced to its host, or to its channel where it has no host. `violations` and `outcome.result` hold codes, never prose. A member that says who acted holds an identifier of a principal or a role. Where an owning clause requires a name, the signed member holds a commitment `c`, whose claim is the member's name without `_sd` and whose value is the name. The clause is met only while the organization holds the disclosure and can produce it.

> The disclosure is the unpadded base64url encoding of the JCS bytes of `[salt, claim, value]`. The commitment hashes its ASCII bytes under the record's `alg_id`. The salt is at least 128 bits from a secure random generator, encoded in unpadded base64url and never reused. It MUST NOT appear in signed bytes or logs, and MUST NOT be exported except inside a disclosure whose release is authorized.

*Worked commitment.* The salt is fixed here so that the result can be reproduced. A real salt is random.

| Step | Value |
| --- | --- |
| Salt, the 16 bytes `00` to `0f` | `AAECAwQFBgcICQoLDA0ODw` |
| JCS of `[salt, claim, value]` | `["AAECAwQFBgcICQoLDA0ODw","recorded_by","Example Person"]` |
| Disclosure | `WyJBQUVDQXdRRkJnY0lDUW9MREEwT0R3IiwicmVjb3JkZWRfYnkiLCJFeGFtcGxlIFBlcnNvbiJd` |
| Commitment, the value of `recorded_by_sd` | `sha256:639a7516dc3a8c37487790a368d1bd353411c904131ab702ed1ce61ebe3ae403` |

**Reasons for an override.** `justification`, on any subtype, is a reference to a document held outside the record, such as `override-memo-01:v1`, and never prose. A reference is 1 to 200 visible ASCII characters with no white space. A sentence explaining an override can easily name someone, and no test finds every name. The organization keeps that document for as long as the anchor.

**Presence.** An *always* member is present on every anchor of the subtype. A *conditional* member is present exactly when its condition holds, and otherwise absent, not `null`. Any other member is rejected (B-7(c)).

**Arrays.** An array that is a set is sorted bytewise and has no duplicates; where its elements are not strings, it is sorted by their JCS bytes, unless the profile names another order. An array marked *ordered* keeps the order its owner gives it.

**`outcome`** has exactly two members, `status` and `result`, both `s`, unless a profile adds one. `status` is one of:

| `status` | Meaning | CEF `outcome` (`eatp/09` §7.3) |
| --- | --- | --- |
| `completed` | the recorded event took place | Success |
| `approved` | allowed | Success |
| `flagged` | allowed and flagged for review | Success, detail in `cs2` |
| `held` | paused for a person | Success, detail in `cs2` |
| `refused` | not allowed | Failure |
| `failed` | attempted and not achieved | Failure |

`result` is the code given in the profile.

**Severity.** *null* means that no clause assigns one, as B-5 requires. It is never inferred from the tier.

**`principal_ref` on a system event.** A global anchor, a rotation or a purge has no agent behind it. `principal_ref` is then the lineage address under which the acting component was authorized, and `null` only where there is none.

**`verification_level`** is the depth performed on a verdict, verification or access record, and `null` on every other subtype.

**Two tiers.** Where a clause requires emission to two tiers, two anchors are issued. They differ in `tier` and in the members that identify or place an anchor.

**Names.** A PACT subtype is `pact_` plus the published name, with hyphens changed to underscores. An EATP subtype takes its published name in lower snake case and no prefix; `eatp/12` keeps `vault_`. No name may equal one of the five the substrate reserves (B-3(b)).

**Roles.** `pact/01` N1-A-05 requires the stable identifier of a role or node beside its address. A group marked **ROLE** is an `obj` with `address` `s` and `stable_id` `s`. Where the owning clause already names a plain address member, the identifier sits beside it as `…_stable_id`, the form `pact/05` §6.2 uses. `BOD` is its stable identifier and the empty address, which is not `null`.

**Dimensions and postures.** Dimensions are `financial`, `operational`, `temporal`, `data_access`, `communication` (`eatp/11` §3.2). Postures are spelled as in the table of `eatp/11` §3.3, for example `Shared Planning`.

### Profiles

| Subtype | Owner | Tier | Severity | `outcome` status / result |
| --- | --- | --- | --- | --- |
| `action_outcome` | Element 5, outcome of an operation | `verify`; `delegation` where the action was held and then approved | null | `completed` or `failed` / a code for the operation, for example `payment_processed` |
| `record_format_adopted` | B-0b | every tier, one anchor each | null | `completed` / `record_format_adopted` |

| Subtype | Always | Conditional |
| --- | --- | --- |
| `action_outcome` | `agent_id` `s`; `action` `s`; `verdict_anchor_hash` `h?`, `null` where no verdict anchor was issued | none |
| `record_format_adopted` | `emitter_principal` `s`, equal to `principal` in the B-0b marker | none |

The other profiles are in the specifications that own them: `eatp/03` § *Audit Anchor profiles*, `eatp/09` §4.4, `eatp/10` §9.1, `eatp/11` §6.5, `eatp/12` §4.5.1, `pact/01` §6.2, `pact/02` §13.2, `pact/03` §9.1, `pact/04` §3.6 and §6.3, `pact/05` §6.6, `pact/06` §8.1, `pact/07` §9.1, and `interoperability/02` N9.

#### Fixtures

Each row pins the bytes for one fixed input (B-3(d)). The text below the table is the native signed object in JCS form, so its UTF-8 bytes are the expected signed bytes, and their SHA-256 is also the anchor's hash. The substrate object holds the same values, placed as B-7(b) states, with `event_type` `external_side_effect`. The hash of a substrate anchor covers `{"previous_anchor_hash": …, "signed": …}`. An implementation MUST reproduce every value in the framing it uses. Identifiers and repeated-digit hashes are illustrative.

| Subtype | Native bytes | Native SHA-256 | Substrate bytes | Substrate SHA-256 | Substrate anchor hash |
| --- | --- | --- | --- | --- | --- |
| `action_outcome` | 877 | `3cfbd2d8ea8f6e855f0dfdf7e928ce33fd1f6e340e9d144a3264d398c76e6b06` | 805 | `4de1bbe351219752849f3855479ec3176989d8a805c18685a1862cd61081d02d` | `86ea3a034a3e86773dc91428aee0f394bbf50efe9647a31ddd0be18260e5f513` |
| `record_format_adopted` | 735 | `b8fae1da50afe912a4128f654fda77536d59215756d596c40bb8260ceccccd4c` | 663 | `8d6fcac26f5af25540b7c853ccea9a33d442bdcc8170dd730a88124bb1d49fed` | `4079f699c587ec1deb8a025713b6926daf646671e80a4e1108e59a3cd8b92a3f` |

`action_outcome`:

```json
{"alg_id":"eatp-v1","event_payload":{"action":"payments.transfer","agent_id":"agent:payments-07","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","severity":null,"subtype":"action_outcome","tier":"verify","verdict_anchor_hash":"sha256:2222222222222222222222222222222222222222222222222222222222222222","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"payment_processed","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`record_format_adopted`:

```json
{"alg_id":"eatp-v1","event_payload":{"emitter_principal":"genesis:example-00","principal_ref":"genesis:example-00","record_format":"eatp-record-1","severity":null,"subtype":"record_format_adopted","tier":"verify","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"record_format_adopted","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

*Adoption marker.* These five native anchors differ from the one above only in `tier`. The marker below binds their hashes. `marker_sig`, which is not shown, covers the JCS form of this object: 625 bytes, SHA-256 `c84f8f675d539732d1bbb3beb21d8462b55459144f321203a290feab47807a7d`.

```json
{
  "principal": "genesis:example-00",
  "first_seen": "2027-01-15T14:32:00Z",
  "record_format": "eatp-record-1",
  "adoption_anchors": [
    {
      "tier": "delegation",
      "hash": "sha256:0e904de4b2b881da3c4b18827e59dba3732770f73b834f3ea4f2283b1222bac1"
    },
    {
      "tier": "posture",
      "hash": "sha256:71161f92ff0b3381522be089493d18786aeba197dd5c29a15259476c83521768"
    },
    {
      "tier": "recovery",
      "hash": "sha256:25f4056b7566008228cd20d9120e5a26172e761248aac181a57cf26c7b12d5b8"
    },
    {
      "tier": "safety",
      "hash": "sha256:73bdaef2b35b340272ed1fec137cf2916530284737dacf787e0089b3fb070e43"
    },
    {
      "tier": "verify",
      "hash": "sha256:b8fae1da50afe912a4128f654fda77536d59215756d596c40bb8260ceccccd4c"
    }
  ]
}
```

#### Signature and lineage vectors

These vectors add keys and signatures to the fixtures. An implementation MUST reproduce every byte count, hash and lineage object, and MUST accept every signature.

*Test keys.* The seed of each key is the 32 ASCII characters shown, used as the Ed25519 private key of RFC 8032 §5.1.5. The seeds are public, so these keys protect nothing. An implementation MUST NOT trust them outside a test.

| Key | Seed | Public key (SIG-3) |
| --- | --- | --- |
| authority | `EATP public test key: authority.` | `lSHwabTB4Z95BO2OkWfuKVkOVZSrgcNbyhNb1MqB8eY=` |
| board | `EATP public test key: board.....` | `wP1NZkjubUhby2cL9VrwLITW4WY3nKIe9NAL9sxUEp8=` |
| signer | `EATP public test key: signer....` | `UMDw43yG2qvpeSs6mSSa1D+NaH6ISjL9tNk478/U78Q=` |
| dispatcher | `EATP public test key: dispatcher` | `WWlLdhZSKobKAlGnIhXsBSACXvhReHUwibliqCZrDZw=` |
| verifier | `EATP public test key: verifier..` | `1ulL+GWf4D7NVGcfHTtW4gplb4vOYT5idb0M+BuEMTQ=` |

*Signatures over fixtures already printed.* The signed bytes are the text above, or for a substrate anchor the object of B-7(b) with the same values. The key named "signer" is the key of `delegate:example-signer-00`.

| Signed object | Key | Bytes | SHA-256 | Signature |
| --- | --- | --- | --- | --- |
| `action_outcome`, native | signer | 877 | `3cfbd2d8ea8f6e855f0dfdf7e928ce33fd1f6e340e9d144a3264d398c76e6b06` | `WAx26PYtQaRdif9PqlrT3PiBxZtxizhnLl2ImzGiYBLeyCEXvLHRz6cj6k+dn0B4BPuFc4BfXqMppvt6U1kMDA==` |
| `action_outcome`, substrate | signer | 805 | `4de1bbe351219752849f3855479ec3176989d8a805c18685a1862cd61081d02d` | `2wMYWiZf+CijKd2u1epTzL0FFzCxWTkx71FpmoSg2n/PS9Ctpvl26qE6XIPSgsAvAmga3dCsGPU5SnYrCG6HCQ==` |
| `record_format_adopted`, native | signer | 735 | `b8fae1da50afe912a4128f654fda77536d59215756d596c40bb8260ceccccd4c` | `ioKf+8KWatHDr8b4S+71gnW5KCyT71Iwbb42AbzjJs9dMlocoxGoDhHYqRSD+0SSrlQR1XjDnd05lrKNq1NOCg==` |
| `record_format_adopted`, substrate | signer | 663 | `8d6fcac26f5af25540b7c853ccea9a33d442bdcc8170dd730a88124bb1d49fed` | `qN49mM8pOWpCB6NkuR/mtNES5vYCKHrYohhrf+d3sBe2x0z+hxNktkqb68ZnVeWDrs4qQVsNG16xRLYMR6dkAg==` |
| The adoption marker, whose signature is `marker_sig` | verifier | 625 | `c84f8f675d539732d1bbb3beb21d8462b55459144f321203a290feab47807a7d` | `VnUDgxxFMX4UpdDWeQsEDPcnCQ97T1df+FRVD4JqsquMHJK8kVykd9FUgZrJqToX1K9YuvLpjhyMy0IfHiHkAg==` |

*A lineage.* One Genesis Record, two delegations, a Constraint Envelope and a Capability Attestation, none of them marked (LR-6). Each text is the signed bytes. The member lists of these five records are examples. In every vector here, a `principal_ref` that ends in `delegation:ops-07` resolves to the delegate `role:ops-07`. The key "authority" is that of `authority:example-00`, and "board" that of `role:board-01`.

Genesis Record:

```json
{"alg_id":"eatp-v1","authority_id":"authority:example-00","created":"2027-01-01T00:00:00Z","policy_uri":"https://example.org/agent-policy/v1","public_key":"-----BEGIN PUBLIC KEY-----\nMCowBQYDK2VwAyEAlSHwabTB4Z95BO2OkWfuKVkOVZSrgcNbyhNb1MqB8eY=\n-----END PUBLIC KEY-----\n","type":"genesis_record"}
```

First Delegation Record:

```json
{"alg_id":"eatp-v1","chain_ref":"sha256:38bc2edf84230e4f58275977f4e5ca7b6288370756ffcf3e0df6fb2dd5c603dc","constraints":{"financial":{"max_amount":"50000"}},"delegate":"role:board-01","delegation_depth":0,"delegator":"authority:example-00","reasoning_trace_hash":null,"scope":["payments"],"type":"delegation_record"}
```

Second Delegation Record:

```json
{"alg_id":"eatp-v1","chain_ref":"sha256:baeddb7b04f02f73e1553c65c0f80bb464b4cd59f51e5bde1d13f44623b12bad","constraints":{"financial":{"max_amount":"15000"}},"delegate":"role:ops-07","delegation_depth":1,"delegator":"role:board-01","reasoning_trace_hash":null,"scope":["payments.transfer"],"type":"delegation_record"}
```

Constraint Envelope:

```json
{"alg_id":"eatp-v1","context":{"budget_code":"OPS-2027-Q1"},"expires":"2027-01-16T00:00:00Z","operation":"payments.transfer","runtime_constraints":{"max_retries":1},"type":"constraint_envelope"}
```

Capability Attestation:

```json
{"agent_id":"agent:payments-07","alg_id":"eatp-v1","capabilities":["payments.transfer"],"constraints":{"payment_limit":"15000"},"issuer":"authority:example-00","type":"capability_attestation","valid_from":"2027-01-01T00:00:00Z","valid_until":"2027-04-01T00:00:00Z"}
```

| Record | Key | Bytes | SHA-256 | Signature |
| --- | --- | --- | --- | --- |
| Genesis Record | authority | 298 | `38bc2edf84230e4f58275977f4e5ca7b6288370756ffcf3e0df6fb2dd5c603dc` | `3J+dZg6IzTBt8qZrvZdI32zoSWEgWZER7KzCC03xXFVX3CyC3yy7/b1jbdHZi+/xiEL8k2N5YkVVEsHUHETlAg==` |
| First Delegation Record | authority | 316 | `baeddb7b04f02f73e1553c65c0f80bb464b4cd59f51e5bde1d13f44623b12bad` | `bDMc8uRAqCkOStIsYPHXP6CV2wSPP24tfpmKXfonLemYUIruEm1SA1WriEqudZ1qkIkoVUZNQ8gIofVg65NpAw==` |
| Second Delegation Record | board | 316 | `b3518b9d50e1c1111f2db30b040f9668a3faf6f3ee98c570b21fe4f072056be2` | `TTtULIBcwGHGkwU46Le2s3ZKjkV5P+055lvOeQY6zBIZ+HxppekCFHfAuyfIR8y/EFu7mniiwYj3lgdiOUS0AQ==` |
| Constraint Envelope | authority | 194 | `17f2984bcec6b32b2d2e8d64fdab66141ffc83988b45393eb029d94e93b7e9e8` | `wIDURGItfg29+unYQecdBHJ1w+J1gu+1tnQt+OYoOG9RknwWoTgrBFmtf8PU6ENk3j8y8RziDY+5o7cv32OsDQ==` |
| Capability Attestation | authority | 265 | `ce7da3371a4e34077a113ee17d9ccf852aba0f43cacbea1fbed85dd301682afc` | `dsPqJelqVT3zIjUx0RdD3DTeXOgSEB4au4QUNKb5gZcyxL6Omg6o3LqrNivIY9//nVt+SZ+ehH3DMdgClDOKAw==` |

The lineage object of an action taken under the second delegation is 481 bytes. Its hash is `sha256:bab11f98dca61df04841a746051baf2373eb4b3ac7c003abb0975344441a9061`:

```json
{"bound":{},"capability_attestations":["sha256:ce7da3371a4e34077a113ee17d9ccf852aba0f43cacbea1fbed85dd301682afc"],"constraint_envelope":"sha256:17f2984bcec6b32b2d2e8d64fdab66141ffc83988b45393eb029d94e93b7e9e8","delegations":["sha256:baeddb7b04f02f73e1553c65c0f80bb464b4cd59f51e5bde1d13f44623b12bad","sha256:b3518b9d50e1c1111f2db30b040f9668a3faf6f3ee98c570b21fe4f072056be2"],"genesis":"sha256:38bc2edf84230e4f58275977f4e5ca7b6288370756ffcf3e0df6fb2dd5c603dc","type":"trust_lineage"}
```

With `bound` equal to `{"kek_generation":3,"vault_id":"vault:example-00"}`, as on an outcome anchor of `eatp/12`, the hash is `sha256:589e63eb61fd8923c324c4524e15c8a787443668ea641414225ac01d6a8e8b7f`. The lineage object where no lineage is established is the text below, and its hash is `sha256:c9727cf0bb34cb639b42a7355cc493c19a34c1add32a4c430a0049b0d47f408b`:

```json
{"bound":{},"capability_attestations":[],"constraint_envelope":null,"delegations":[],"genesis":null,"type":"trust_lineage"}
```

*An anchor with that lineage and a reasoning trace.* The trace was given with a `confidence` of 1.0, which JCS writes as `1`, and holds a character outside ASCII, which JCS writes as itself. Both texts are the signed bytes.

```json
{"confidence":1,"confidentiality":"restricted","decision":"Pay invoice 0042","rationale":"Within the limit of €15 000. Order, receipt and invoice match.","timestamp":"2027-01-15T14:31:58Z"}
```

```json
{"alg_id":"eatp-v1","event_payload":{"action":"payments.transfer","agent_id":"agent:payments-07","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","severity":null,"subtype":"action_outcome","tier":"verify","verdict_anchor_hash":"sha256:2222222222222222222222222222222222222222222222222222222222222222","verification_level":null},"lineage_hash":"sha256:bab11f98dca61df04841a746051baf2373eb4b3ac7c003abb0975344441a9061","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"payment_processed","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":"sha256:bae0e639c9dc8ce91ccad0cee019e9621f11e87600d27a60dcbfb638a722bd60","signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00002","type":"audit_anchor","witnesses":[]}
```

| Signed object | Key | Bytes | SHA-256 | Signature |
| --- | --- | --- | --- | --- |
| The trace, whose signature is `reasoning_signature` | signer | 191 | `bae0e639c9dc8ce91ccad0cee019e9621f11e87600d27a60dcbfb638a722bd60` | `oX76NaClOljQNRFlUnOrS/ltvw2GWj9AU2YurpLykgwPP4pDZmnuDmJX/9I0yqh4RKQE+p5pcwSjXLhSdyNtDw==` |
| The anchor, native | signer | 946 | `4ceb47d75087fc720e3cf6bec8b8d76edb755e065869f3da8ded5da1d321b2bc` | `mCkZYSw+NhxUtJyGXAEosx0rOD3UrqtUT29e0RCsgQYuWVH3jJMI9/yEWo1bfnZ9FWHEAQjO4NGWLU145SA5Dg==` |
| The anchor, substrate | signer | 874 | `c61f070cba6d87f07c7e0fb4c4ef74ac1f328d68db705a90eb2ecf84fa8f8cd6` | `pD/OFmGp/9dkTiFlrbhPsXM6qr8l7sc+QDPV3Z/vJGkINuoz2GXs8VxPE+4U9V9vW0fL5H8GCFGrdP70PP1GDg==` |

In substrate framing the hash of this anchor is `sha256:b93c1638b5dfa810cccf0644e01084b2e5acb2a0681c065428962de31a265405`.

*Marked records.* The same lineage with the format marker of LR-1. Each text is the signed bytes.

Marked Genesis Record:

```json
{"alg_id":"eatp-v1","authority_id":"authority:example-00","created":"2027-01-01T00:00:00Z","policy_uri":"https://example.org/agent-policy/v1","public_key":"lSHwabTB4Z95BO2OkWfuKVkOVZSrgcNbyhNb1MqB8eY=","record_format":"eatp-lineage-1","type":"genesis_record"}
```

First marked Delegation Record:

```json
{"alg_id":"eatp-v1","chain_ref":"sha256:9e900221121bc979252ba6d232b410f4df61516ab04da63ff4be42040ff3f9bc","constraints":{"financial":{"currency":"SGD","max_transaction_amount":50000}},"created":"2027-01-02T00:00:00Z","delegate":"role:board-01","delegate_key":{"alg_id":"eatp-v1","public_key":"wP1NZkjubUhby2cL9VrwLITW4WY3nKIe9NAL9sxUEp8="},"delegation_depth":0,"delegator":"authority:example-00","dimension_scope":null,"reasoning_trace_hash":null,"record_format":"eatp-lineage-1","scope":["payments"],"type":"delegation_record"}
```

Second marked Delegation Record:

```json
{"alg_id":"eatp-v1","chain_ref":"sha256:2ed67c0c2972afdd230ae8f81927163b6ba531e78d94167700ba45b0afcf429f","constraints":{"financial":{"currency":"SGD","max_transaction_amount":15000},"temporal":{"valid_until":"2027-07-01T00:00:00Z"}},"created":"2027-01-03T00:00:00Z","delegate":"role:ops-07","delegate_key":null,"delegation_depth":1,"delegator":"role:board-01","dimension_scope":["financial","temporal"],"reasoning_required":true,"reasoning_trace_hash":null,"record_format":"eatp-lineage-1","scope":["payments.transfer"],"type":"delegation_record"}
```

Marked Constraint Envelope:

```json
{"alg_id":"eatp-v1","chain_ref":"sha256:e7fec5618bfe6f382ae4336f2dca9cf6c42da5bf8fcf8ce48abc6dc11ff0d6a4","context":{"environment":"production"},"dimensions":{"financial":{"currency":"SGD","max_transaction_amount":15000,"requires_approval_above":7500.5},"operational":{"max_retries":1}},"envelope_id":"3f0c2a5e-7b1d-4c55-9a63-0d5d1c1f7a10","expires_at":"2027-01-16T00:00:00Z","issued_at":"2027-01-15T00:00:00Z","issuer":"role:board-01","record_format":"eatp-lineage-1","subject":{"id":"payments.transfer","type":"operation"},"type":"constraint_envelope","version":"1.1"}
```

Marked Capability Attestation:

```json
{"agent_id":"agent:payments-07","alg_id":"eatp-v1","capabilities":["payments.transfer"],"chain_ref":"sha256:e7fec5618bfe6f382ae4336f2dca9cf6c42da5bf8fcf8ce48abc6dc11ff0d6a4","constraints":{"financial":{"currency":"SGD","max_transaction_amount":15000}},"issuer":"authority:example-00","record_format":"eatp-lineage-1","type":"capability_attestation","valid_from":"2027-01-04T00:00:00Z","valid_until":"2027-04-01T00:00:00Z"}
```

| Record | Key | Bytes | SHA-256 | Signature |
| --- | --- | --- | --- | --- |
| Marked Genesis Record | authority | 259 | `9e900221121bc979252ba6d232b410f4df61516ab04da63ff4be42040ff3f9bc` | `/pqE+nNetvY+44WLgLM/jsXYrBuGilkSpT0gBv0RTyz7FMdN7IUbklxHx0lMR5V8ecO0cUx+t54noOW3s7NYBQ==` |
| First marked Delegation Record | authority | 528 | `2ed67c0c2972afdd230ae8f81927163b6ba531e78d94167700ba45b0afcf429f` | `9zCAoyj51xJ++ue3fyz0g5ZUhzbeIOKh7aDT2hfb923ViRKXUAO3Bb6dP6++6QhOEp917aVS0utZvSm4+HYwAw==` |
| Second marked Delegation Record | board | 548 | `e7fec5618bfe6f382ae4336f2dca9cf6c42da5bf8fcf8ce48abc6dc11ff0d6a4` | `deG9bGhMP8ylwTzzc9jAvedzNKMgeZr14OahrZ963s4QVFW9b6nOwVRcddMPv0ujyubQETIQmNBj6iNkOjr2Cw==` |
| Marked Constraint Envelope | board | 570 | `5935232fd94d431c41fa121fe137fed4945f2f0af348cd171a4237aafb99058b` | `VkBGniwyLHHoPrpMoMIY9guv3KXqGX4oMEAcH61c3vpoMAc90KDuNf8qP+HCDxPWwP4HFyI2uuY5Wd89gdDPBg==` |
| Marked Capability Attestation | authority | 422 | `0ea285a245bde217a09b6a66b3f824eac0463928c9924a48b693a1ade3600f6e` | `hxORp8Zfa42iMTkKypJ6kKiU5XSO//7Tmtz+XM4TVNt7/rvsNOfBQJvn+jgK2JZ2YZkukOL8rTUkxaDM+aGHAg==` |

The hash of the lineage object of these five records, with an empty `bound`, is `sha256:c275627213b5d1c5b286f4664a5fafba5b2363acd05a1c72ce0624a68c09736b`:

```json
{"bound":{},"capability_attestations":["sha256:0ea285a245bde217a09b6a66b3f824eac0463928c9924a48b693a1ade3600f6e"],"constraint_envelope":"sha256:5935232fd94d431c41fa121fe137fed4945f2f0af348cd171a4237aafb99058b","delegations":["sha256:2ed67c0c2972afdd230ae8f81927163b6ba531e78d94167700ba45b0afcf429f","sha256:e7fec5618bfe6f382ae4336f2dca9cf6c42da5bf8fcf8ce48abc6dc11ff0d6a4"],"genesis":"sha256:9e900221121bc979252ba6d232b410f4df61516ab04da63ff4be42040ff3f9bc","type":"trust_lineage"}
```

*Cases for marked records.* Each starts from the records above. "Signed again" means that the issuer's key signed the changed record.

| ID | Case | Expected |
| --- | --- | --- |
| **N02-REC-01** | The five records, also with their members in another order, or with 15000 written `15000.0` | Valid, and the lineage above is proven |
| **N02-REC-02** | `record_format` is removed | `signature-invalid`, read as an unmarked record |
| **N02-REC-03** | `record_format` is `"eatp-lineage-2"` or `"eatp-record-1"`, signed again | `record-format-unknown` |
| **N02-REC-04** | A member `expires` is added to the Genesis Record, signed again or not | `record-members-invalid` |
| **N02-REC-05** | `dimension_scope` is left out, or `valid_until` of the attestation is `null`, signed again | `record-members-invalid` |
| **N02-REC-06** | A limit is written `"15000"`, a time has a fraction of a second, `public_key` is in PEM form, or `override` is `false`, signed again | `record-members-invalid` |
| **N02-REC-07** | Any value is changed to another valid one | `signature-invalid` |
| **N02-REC-08** | The signature is in hexadecimal, or has no padding | `signature-encoding` |
| **N02-REC-09** | One of the five records above without the marker | Valid, with the report `record-format-unmarked` |
| **N02-REC-10** | A record of one kind is given where another kind is expected | `record-kind-mismatch` (`eatp/08` SIG-5) |
| **N02-REC-11** | The delegation below, whose limit has a misspelt name | Valid. The reader does not know the constraint `max_transacton_amount`, so it does not treat it as met (LR-3), and allows no payment on this delegation |
| **N02-REC-12** | With the records of § *Possession vectors*: (a) `agent:payments-08` attests itself under the second delegation. (b) `agent:deep-08`, to which that agent delegates, attests it. (c) The authority attests itself under the Genesis Record | (a) and (b): not verified, and `lineage-mismatch` in a check of the path, although every signature verifies. (a) is also refused without the path. (c): valid |

The delegation of N02-REC-11 is signed by "authority". The schema allows names that it does not define, so it does not catch this one:

```json
{"alg_id":"eatp-v1","chain_ref":"sha256:9e900221121bc979252ba6d232b410f4df61516ab04da63ff4be42040ff3f9bc","constraints":{"financial":{"currency":"SGD","max_transacton_amount":50000}},"created":"2027-01-02T00:00:00Z","delegate":"role:board-01","delegate_key":{"alg_id":"eatp-v1","public_key":"wP1NZkjubUhby2cL9VrwLITW4WY3nKIe9NAL9sxUEp8="},"delegation_depth":0,"delegator":"authority:example-00","dimension_scope":null,"reasoning_trace_hash":null,"record_format":"eatp-lineage-1","scope":["payments"],"type":"delegation_record"}
```

It has 527 bytes, the SHA-256 `078bc50bea63bb28100522a3811f43d32ca661776c61bc1453ea51f132443957` and the signature `JXeFGN2+MdNWeD5zSfWgUtWcva9a+mAoT0oLSGZqitUVFYRjzr9TuytIigsMskjRUR7vTE0b5N0GjFzit22xBg==`.

The records of N02-REC-12 are those of § *Possession vectors* with these members changed. The keys are the ones printed there:

| Record | Changed members | Key | Bytes | SHA-256 | Signature |
| --- | --- | --- | --- | --- | --- |
| (a), the attestation | `issuer`: `"agent:payments-08"` | agent | 419 | `a43768df660f048fe9e597e3cbf2afb0dfd80c9a425baa7bd2a40489bdf34f0c` | `XZ+KrIvl6TnU1nIQ+pg5NzzidslPQ5KbjJeqyGtWJLZbiMNVfobLIfqARWUbN023CoRjcs5iVu842mj8Jm/EBA==` |
| (b), the delegation under the second one | `delegator`: `"agent:payments-08"`, `delegate`: `"agent:deep-08"`, `delegate_key`: `{"alg_id":"eatp-v1","public_key":"rJIVEy8UskgLKj/0MnseT8lwXkqQVsI2SXjOcl+pNoQ="}`, `delegation_depth`: `2`, `chain_ref`: `"sha256:6b8de36a4219e365eb473455f8f12b9e749b104733b7c791bfbc72daadf5bdfe"`, `created`: `"2027-01-04T00:00:00Z"` | agent | 534 | `d998096311db3c6498165650fa6637c7387bd10ebea680dfb54ddbdd1a3b2c1d` | `mv0EjguFcnn9u1jB44SmGrjEMUTl+of8ZmLauxJlHQlQLUWzrOnYyf5WxBtkxvf9KAOyfxJND+G902/DRs/JBg==` |
| (b), the attestation | `issuer`: `"agent:deep-08"`, `chain_ref`: `"sha256:d998096311db3c6498165650fa6637c7387bd10ebea680dfb54ddbdd1a3b2c1d"` | other | 415 | `de3e0204a3626a2a8d5216477a08461d48e796253e96c8f064629f8e1a8a46ed` | `yZiKE+BPUNfIs3TTJV57DzeF4MTqiHFMWzINaTOZchf+15xxg+C+bUpTeTmwkPUldZyedoK0nrGPPvxTy7+oBA==` |
| (c), the attestation | `agent_id`: `"authority:example-08"`, `issuer`: `"authority:example-08"`, `chain_ref`: `"sha256:b482cfe0fdc7783e43ef2535d8d7e52d16f19ceb52a9437a3e5c1f9c83440707"` | authority | 425 | `e3e9737f9a566ba09bd5600462ac49b3dd84f6a664340309199950fad6298df4` | `qXhxeJFH9lTSl6zUDKF14q7eXFmkYv7SWGdbqO3e3pNR7TnYn7+akgqqVEDE/4qDVj2e1DxQyLhZIusADDyNDg==` |

*Cases for a lineage.* A verifier that checks `lineage_hash` MUST pass these. Each starts from the native anchor above. The verifier trusts the Genesis Record and the test keys, except where a case says otherwise.

| ID | Case | Expected |
| --- | --- | --- |
| **N02-LIN-01** | The five records are given | The signature is valid and the lineage is proven |
| **N02-LIN-02** | The records of another chain, all validly signed, are given, and the verifier trusts its Genesis Record too | The signature is valid; `lineage-mismatch` |
| **N02-LIN-03** | The two delegations are listed in the reverse order, or one is left out | `lineage-mismatch` |
| **N02-LIN-04** | Only the lineage object is given, or nothing | The signature is valid; `lineage-unchecked` |
| **N02-LIN-05** | A member of a record other than the Genesis Record is altered, with or without a lineage object made to match it | `lineage-mismatch`. Where the Genesis Record is altered: `lineage-unchecked`, because it is no longer the one the verifier trusts |
| **N02-LIN-06** | `lineage_hash` on the anchor is replaced by that of another chain, whose records are given | `signature-invalid` (`eatp/08` §5.3) |
| **N02-LIN-07** | A validly signed anchor carries the hash of the lineage object above in which nothing is established | The signature is valid; `lineage-not-established`. The anchor is not accepted as evidence of authority |
| **N02-LIN-08** | An anchor carries the hash of a lineage whose Genesis Record someone invented and signed with a key of their own, and all its records are given | The anchor's own signature is judged as before; `lineage-unchecked` |
| **N02-LIN-09** | The lineage lists an attestation for another agent, or one signed by an issuer that is not on the path | `lineage-mismatch` |
| **N02-LIN-10** | The second delegation is signed with a key other than its `delegator`'s, or its `delegator` is not the delegate before it | `lineage-mismatch` |
| **N02-LIN-11** | With the marked records and an anchor that carries the hash of their lineage: the second delegation has `delegation_depth` 7, or is dated before the first, signed again | `lineage-mismatch` |
| **N02-LIN-12** | As N02-LIN-11, but the second delegation is signed with a key that is not the `delegate_key` of the first, and another source gives that key for `role:board-01` | `lineage-mismatch` |
| **N02-LIN-13** | As N02-LIN-11, but the second delegate, whose `delegate_key` is `null`, delegates further, or issues the envelope | `lineage-mismatch` |
| **N02-LIN-14** | As N02-LIN-11, but `chain_ref` of the attestation names a grant that is not on the path | `lineage-mismatch` |
| **N02-LIN-15** | As N02-LIN-11, but the second delegation names a key for `role:ops-07`, which delegates to `authority:example-00` with a key of its own. The new delegate signs the envelope and an attestation with that key, as `issuer` `authority:example-00` | `lineage-mismatch`, also where the path has no marked record. With `Authority:example-00` as the new delegate: `lineage-mismatch` where the `issuer` is still `authority:example-00`, and proven where it is `Authority:example-00`, which is another party |
| **N02-LIN-16** | As N02-LIN-11, but the Genesis Record is unmarked and issues the envelope, or `chain_ref` of the envelope names the attestation | Proven. Where another key signs the envelope, even one that another source gives for its `issuer`: `lineage-mismatch` |

### Example

This example shows the layout used before `eatp-record-1`. A worked anchor in the new layout is in `pact/04` B-8.

```json
{
  "type": "audit_anchor",
  "transaction_id": "txn-2025-01-15-00001",
  "lineage_hash": "sha256:abc123...",
  "outcome": {
    "status": "completed",
    "result": "payment_processed"
  },
  "timestamp": "2025-01-15T14:32:00Z",
  "log_ref": "audit-log://acme.corp/2025/01/15/00001",
  "witnesses": ["witness:audit-service-01", "witness:compliance-01"]
}
```

### Example with Reasoning Trace

When the agent documents WHY it chose its action:

This example shows the layout used before `eatp-record-1`. A worked anchor in the new layout is in `pact/04` B-8.

```json
{
  "type": "audit_anchor",
  "transaction_id": "txn-2025-01-15-00001",
  "lineage_hash": "sha256:abc123...",
  "outcome": {
    "status": "completed",
    "result": "payment_processed"
  },
  "timestamp": "2025-01-15T14:32:00Z",
  "log_ref": "audit-log://acme.corp/2025/01/15/00001",
  "witnesses": ["witness:audit-service-01", "witness:compliance-01"],
  "reasoning_trace": {
    "decision": "Process payment of $15,000 to Vendor-123",
    "rationale": "Invoice INV-2025-0042 matches PO-2025-0018. Amount within delegated authority ($50K). Three-way match verified: PO, goods receipt, invoice.",
    "confidentiality": "restricted",
    "alternatives_considered": [
      "Escalate to human — rejected: amount within delegation, all checks passed",
      "Defer to batch processing — rejected: invoice has 3-day payment terms"
    ],
    "evidence": [
      { "type": "purchase_order", "ref": "PO-2025-0018" },
      { "type": "goods_receipt", "ref": "GR-2025-0018-001" },
      { "type": "invoice", "ref": "INV-2025-0042" }
    ],
    "methodology": "Three-way match + delegation authority check",
    "confidence": 0.97,
    "timestamp": "2025-01-15T14:31:58Z"
  },
  "reasoning_trace_hash": "sha256:4d7a214614ab238672af8e0b3c6d8c1ff30dba6c0a30e4b0e5a5b8e5c2a83f01",
  "reasoning_signature": "..."
}
```

## Section 6: Reasoning Traces

### Overview

The five elements establish WHO authorized an action, WHAT was authorized, and WHEN it occurred. Reasoning traces extend the chain with WHY — a structured, optionally signed record of decision rationale.

Reasoning traces are **optional**. Not every action requires documented reasoning. Some sensitive matters cannot have reasoning traced. The protocol operates identically with or without reasoning traces attached.

### Attachment Points

Reasoning traces attach to two elements:

- **Delegation Record** — answers "why was this authority delegated?" The delegator documents their rationale for granting trust to a specific agent with specific constraints.
- **Audit Anchor** — answers "why did the agent choose this action?" The agent (or its orchestrator) documents the decision rationale for the specific action taken.

Reasoning traces do not attach to Genesis Records (root authority is a policy decision, not a per-action decision), Constraint Envelopes (constraints express WHAT boundaries apply, not WHY), or Capability Attestations (capabilities are declared, not justified per-action).

### ReasoningTrace Structure

A ReasoningTrace contains the following fields:

| Field                     | Type                 | Required | Description                                                                                                                                       |
| ------------------------- | -------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `decision`                | string               | Yes      | What was decided                                                                                                                                  |
| `rationale`               | string               | Yes      | Why — human-readable explanation of the reasoning                                                                                                 |
| `confidentiality`         | ConfidentialityLevel | Yes      | Classification level (default: `restricted`)                                                                                                      |
| `alternatives_considered` | string[]             | No       | What other options were evaluated and why they were rejected                                                                                      |
| `evidence`                | EvidenceRef[]        | No       | References to inputs, data, or policies that informed the decision                                                                                |
| `methodology`             | string               | No       | How the decision was reached (e.g., "policy lookup", "track record review", "multi-criteria analysis")                                            |
| `confidence`              | float (0.0–1.0)      | No       | Self-assessed confidence in the decision. MUST be in range [0.0, 1.0] inclusive; values outside this range MUST be rejected at construction time. |
| `timestamp`               | datetime (ISO 8601)  | Yes      | When reasoning was captured                                                                                                                       |

The `decision` field states WHAT was decided. The `rationale` field explains WHY. These are separate because the same decision may have different rationales in different contexts, and because auditors need to evaluate the quality of reasoning, not just the outcome.

The `confidentiality` field is required: every reasoning trace must declare its classification. If no explicit classification is provided by the caller, implementations should default to `restricted`.

The `timestamp` records when the reasoning was captured, which may differ from the parent record's timestamp. For example, a Delegation Record's timestamp records when the delegation was created, while the reasoning trace's timestamp records when the rationale was documented — these may be minutes or hours apart if the delegator formalized their reasoning after the fact.

**EvidenceRef structure**: Each entry in the `evidence` array is an object with the following fields:

| Field  | Type   | Required | Description                                                                         |
| ------ | ------ | -------- | ----------------------------------------------------------------------------------- |
| `type` | string | Yes      | Category of evidence (e.g., `"performance_report"`, `"policy"`, `"purchase_order"`) |
| `ref`  | string | Yes      | Identifier or URI that resolves to the evidence source                              |

Additional fields are permitted. The protocol does not validate that evidence references resolve — that is a deployment responsibility. The evidence structure provides a consistent format for audit review, not a guarantee of evidence availability.

### ConfidentialityLevel

Reasoning traces contain the most privacy-sensitive information in the trust chain — they reveal thought processes, decision criteria, and business logic. A first-class confidentiality classification governs disclosure, encryption, and retention.

| Level            | Value          | Disclosure Scope                                             |
| ---------------- | -------------- | ------------------------------------------------------------ |
| **PUBLIC**       | `public`       | Visible to all parties in the chain                          |
| **RESTRICTED**   | `restricted`   | Visible to direct chain participants only                    |
| **CONFIDENTIAL** | `confidential` | Visible to the issuing organization only                     |
| **SECRET**       | `secret`       | Visible to named individuals only                            |
| **TOP_SECRET**   | `top_secret`   | Encrypted with designated authority key; only hash disclosed |

Design properties:

- Confidentiality is a **first-class field**, not metadata. It is included in the reasoning signature computation.
- **Confidentiality cannot be downgraded** after signing. Because the level is included in the `reasoning_signature` computation, changing the level invalidates the signature — any downgrade attempt is cryptographically detectable.
- Enterprises may extend with custom levels (the field is a string, not a closed enum), but the five standard levels define interoperable baseline behavior.
- Classification drives: SD-JWT disclosure policy, encryption requirements, redaction defaults, and retention policy. See [06-interoperability.md@v0.10](./06-interoperability.md) for SD-JWT integration details.

### Signing Strategy

Reasoning traces use a **dual-binding** signing model: the `reasoning_trace_hash` is included in the parent record's signing payload to bind the reasoning to the delegation, while the `reasoning_signature` provides independent verification of the reasoning trace content.

Three fields are added to DelegationRecord and AuditAnchor:

| Field                  | Type                               | Description                                                                                                                                                                           |
| ---------------------- | ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `reasoning_trace`      | ReasoningTrace (optional)          | The structured reasoning content                                                                                                                                                      |
| `reasoning_trace_hash` | string (always in signing payload) | SHA-256 hash of the canonical JSON serialization of the reasoning trace, formatted as `sha256:<hex-digest>` (lowercase hex, 64 characters); `null` when no reasoning trace is present |
| `reasoning_signature`  | string (optional)                  | Signature over the reasoning trace content, created by the record's signer using their private key                                                                                    |

Key design properties:

- The parent record's `to_signing_payload()` **always includes `reasoning_trace_hash`**. When a reasoning trace is present, this is the SHA-256 hash of its JCS-canonicalized content. When no reasoning trace is present, this is `null`. This binding prevents same-signer substitution: once a record is signed, the reasoning trace cannot be changed without invalidating the parent signature.
- The signing payload structure is deterministic regardless of whether a reasoning trace is present. There is no canonicalization ambiguity — the field is always present in the payload, either as a hash string or as `null`.
- New SDKs verify both: the record signature (which now covers the reasoning trace hash) and the `reasoning_signature` (independent verification of reasoning content).
- The `reasoning_trace_hash` enables integrity verification even when the full reasoning trace has been redacted.
- The `reasoning_signature` is computed over the canonical JSON serialization of the `reasoning_trace` object, including the `confidentiality` field — preventing confidentiality downgrade attacks.
- **Canonical serialization**: The canonical form for hashing and signing uses JSON Canonicalization Scheme (JCS, RFC 8785). This ensures deterministic byte-level output across implementations regardless of key ordering or whitespace. JCS does not normalize Unicode, and an implementation MUST NOT do so before it hashes or signs: two texts that differ only in normalization are different texts. **Implementation note**: EATP reasoning traces use only string, integer, boolean, null, array, and object types — no floating-point values. For this subset of JSON, sorted-key serialization with no whitespace (e.g., `json.dumps(obj, sort_keys=True, separators=(',', ':'))`) produces output identical to JCS. Implementations MAY use sorted-key serialization as a conformant shortcut, provided the JSON content remains within this subset and the output is UTF-8 with no escape that JCS does not use. A `confidence` can fall outside it, because JCS writes `1.0` as `1`. The shortcut does not extend to an Audit Anchor or another record that carries `record_format`, which requires full RFC 8785 (B-7(h) and LR-2).

### Privacy Model

The confidentiality level drives how reasoning traces are handled across serialization, export, and storage:

**PUBLIC**: Included in all serialization formats. No special handling.

**RESTRICTED**: Selectively disclosed via SD-JWT. Included in chain exports to direct participants. Redacted in cross-organization exports unless the receiving party is a chain participant.

**CONFIDENTIAL**: Selectively disclosed via SD-JWT only to the issuing organization. Redacted in all external exports. The `reasoning_trace_hash` is preserved in exports as proof that reasoning was captured.

**SECRET**: Encrypted at rest. Disclosed only to named individuals (identified by public key). External exports contain only the `reasoning_trace_hash`. Requires key management integration.

**TOP_SECRET**: Encrypted with a designated authority key. Only the `reasoning_trace_hash` is ever disclosed in chain exports. The full content never leaves the issuing system without an explicit key grant from the designated authority.

**Redaction**: When a reasoning trace is redacted (for export, for storage reduction, or for confidentiality enforcement), the content is replaced with a sentinel value. The `reasoning_trace_hash` is preserved, proving that reasoning existed at the time of signing. The `reasoning_signature` remains valid over the original content — a verifier with access to the original can confirm the hash matches.

### Verification Interaction

Reasoning traces interact with the three verification levels:

| Level        | Latency | Reasoning Check                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| ------------ | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **QUICK**    | ~1ms    | None. Reasoning traces are ignored.                                                                                                                                                                                                                                                                                                                                                                                                                    |
| **STANDARD** | ~5ms    | Presence check only, and only when a `REASONING_REQUIRED` constraint is active. If the constraint requires reasoning and none is present, the verification result is **valid with a warning** — `VerificationResult.valid` remains `true`, but the missing reasoning is recorded in the violations list as a non-blocking finding. This design reflects that reasoning is an organizational policy control, not a cryptographic integrity requirement. |
| **FULL**     | ~50ms   | If `REASONING_REQUIRED` constraint is active and no reasoning trace is present, verification **fails**. When a reasoning trace is present: hash verification (the content hash matches `reasoning_trace_hash`) and signature verification (the `reasoning_signature` is valid against the signer's public key).                                                                                                                                        |

### REASONING_REQUIRED Constraint

The `REASONING_REQUIRED` constraint type mandates that a reasoning trace must be present on the constrained operation. The name expresses organizational policy intent; enforcement strictness follows the verification gradient (advisory at STANDARD, mandatory at FULL). Detailed behavior:

- **Inheritance**: This constraint follows the "constraints can only tighten" principle. A parent delegation with `REASONING_REQUIRED` passes it to all children in the delegation chain. A child cannot remove or weaken a `REASONING_REQUIRED` constraint inherited from a parent.
- **Verification at STANDARD level**: When active, STANDARD-level verification checks for the presence of a `reasoning_trace` field. If absent, the result is valid with a warning (non-blocking). Organizations that want to make this a hard failure at STANDARD level should implement that policy in their verification callback.
- **Verification at FULL level**: When `REASONING_REQUIRED` is active and no reasoning trace is present, verification **fails** (`VerificationResult.valid = false`). When a reasoning trace is present, FULL verification checks hash integrity (`reasoning_trace_hash`) and signature validity (`reasoning_signature`). This creates a complete verification gradient: QUICK ignores, STANDARD warns, FULL fails.
- **Dimension**: `REASONING_REQUIRED` is a meta-constraint — it applies across all constraint dimensions rather than belonging to a single dimension (Financial, Operational, etc.). It governs the documentation requirements of the delegation, not the operational boundaries.

### Backward Compatibility

- Operations without reasoning traces include `reasoning_trace_hash: null` in the signing payload. The signing payload structure is deterministic regardless of whether a reasoning trace is present.
- `reasoning_trace` and `reasoning_signature` default to absent (not null).
- The signing payload change (`reasoning_trace_hash` always present) is a breaking change for pre-v2.2 implementations. Pre-v2.2 records that were signed without `reasoning_trace_hash` in the payload must be re-signed to include the updated payload structure — this affects all Delegation Records and Audit Anchors, not only those with reasoning traces. An Audit Anchor that is already in a chain when the emitter adopts v0.4 is not re-signed. It keeps the layout it was signed under (B-4a, B-7(e)).
- Old SDKs encountering new fields: schemas use `additionalProperties: true`, so unknown fields are accepted without validation errors.
- This does not apply to the signed members of an Audit Anchor that carries `record_format`. An unlisted signed member MUST be rejected (B-7(c) and (f)). Nor does it apply to a marked record of Elements 1 to 4 (LR-5).
- A reasoning trace may have further members, but not those that `eatp/08` SIG-5 bars.
- New SDKs encountering old records: if the record was signed under v2.2 (includes `reasoning_trace_hash` in payload), verification proceeds normally. Pre-v2.2 records that do not include `reasoning_trace_hash` in their signing payload will fail v2.2 signature verification.

## Chain Linkage

The five elements link together to form verifiable trust chains. Reasoning traces optionally attach to Delegation Records and Audit Anchors:

```
┌──────────────────────────────────────────────────────────────────┐
│                      TRUST LINEAGE CHAIN                         │
├──────────────────────────────────────────────────────────────────┤
│                                                                   │
│  Genesis Record                                                  │
│       │                                                          │
│       ▼                                                          │
│  Delegation Record (may be multiple in chain)                    │
│       │          ╰── [Reasoning Trace] "why delegate?"           │
│       ▼                                                          │
│  Constraint Envelope (runtime context)                           │
│       │                                                          │
│       ▼                                                          │
│  Capability Attestation                                          │
│       │                                                          │
│       ▼                                                          │
│  Audit Anchor (immutable record)                                 │
│                  ╰── [Reasoning Trace] "why this action?"        │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

[ ] = optional attachment
```

### What each signature covers

For every signed record: the message of an Ed25519 signature is the signed bytes themselves and never a digest of them (`eatp/08` SIG-1), and the signed bytes are the JCS form of one object that includes `alg_id` where the record has one.

| Signature | The object that is signed | Where it is fixed |
| --- | --- | --- |
| Audit Anchor that carries `record_format`, global anchors and receipts of a rotation, seal, purge, compaction or termination included | The object of B-7(a) or (b). A global anchor is signed with the dispatcher's key | B-7(i) |
| Earlier Audit Anchor or global anchor | Whatever its signer canonicalized (B-7(e)). No version fixed it | Open, and will stay so |
| `reasoning_signature` | The whole `reasoning_trace` object, with `origin` where `eatp/13` OA5 applies | § *Signing Strategy* |
| `DispatchReceipt` | The six members of `eatp/09` N9-D-06 | N9-D-06 |
| Marker of B-0b | Every member of the marker except `marker_sig` | B-0b |
| Genesis Record, Delegation Record, Constraint Envelope, Capability Attestation, each with the marker of LR-1 | The members that LR-2 lists | LR-1 to LR-7 |
| Possession proof | The eight members of KP-1 | KP-1 |
| `bundle_signature` | The fields that `eatp/06` N6-VB-06 lists | N6-VB-06 and N6-VB-09 |
| The same four records without the marker | The members of the record, without the signature. A Delegation Record always includes `reasoning_trace_hash` | Open, as below |

**Records without the marker of LR-1.** For the last row of the table no version closed the list of members, and such a record carries no mark of the layout it was signed under. So:

- An issuer that does not mark its records SHOULD sign the whole record as it publishes it: every member except `signature`, `reasoning_trace` and `reasoning_signature`. It SHOULD carry the signature in `signature`, in the form of `eatp/08` SIG-3. The unmarked records in § *Signature and lineage vectors* are signed in this way.
- An issuer that signs anything else MUST publish which members it signs.
- A verifier that cannot rebuild the signed bytes MUST treat the record as not verified. It MUST NOT try one selection after another.

## Verification Process

1. **Resolve Genesis**: Find and verify root authority
2. **Walk Chain**: Follow references through delegation chain
3. **Validate Signatures**: Verify cryptographic signatures at each step
4. **Check Constraints**: Ensure all constraint boundaries are satisfied
5. **Verify Reasoning**: At STANDARD level, if `REASONING_REQUIRED` constraint is active, check reasoning trace presence (valid with warning if absent). At FULL level, if `REASONING_REQUIRED` is active and no reasoning trace is present, verification fails. If reasoning traces are present at FULL level, verify `reasoning_trace_hash` matches content and `reasoning_signature` is valid.
6. **Record Audit**: Create Audit Anchor for the verification itself

## Honest Limitations

Reasoning traces extend the trust chain's traceability, but they have real limitations:

- **Reasoning traces do not prevent bad judgment.** An agent can document flawless reasoning and still make the wrong decision. The trace captures the stated rationale, not the quality of the decision.
- **Reasoning traces can be gamed.** Post-hoc rationalization — writing a convincing rationale after the decision is already made — is a real risk. Structural verification (e.g., checking that evidence references resolve, that timestamps are consistent) mitigates but does not eliminate this.
- **Reasoning traces add storage cost.** A typical reasoning trace is 500 bytes to 5 KB. In high-volume delegation chains (millions of delegations), this adds material storage and bandwidth cost.
- **Reasoning traces create discovery risk.** In litigation, a detailed reasoning trace is a discoverable record. Organizations must weigh the compliance benefit of documented reasoning against the legal exposure of having that reasoning available to opposing counsel. The confidentiality classification system provides some control, but it is not a legal privilege.
- **Confidentiality levels are classification, not cryptographic enforcement.** PUBLIC through CONFIDENTIAL are disclosure policies enforced by cooperating systems. SECRET and TOP_SECRET add encryption, but enforcement depends on correct key management at the deployment level — the protocol defines the classification, not the key infrastructure.
- **Reasoning traces are bound to the parent record at signing time.** The `reasoning_trace_hash` is included in the parent record's signing payload, so replacing a reasoning trace invalidates the parent signature. This prevents same-signer substitution. However, an authorized signer can always create a _new_ delegation record with different reasoning — this is not a vulnerability but a property of any system where authorized parties can issue records.
- **REASONING_REQUIRED mandates presence, not quality.** A minimal reasoning trace with trivial content satisfies the protocol-level presence check. Content quality enforcement (minimum field lengths, substantive rationale, non-empty evidence) is a deployment responsibility.
- **An identifier does not prove who presents a record.** A Capability Attestation names its agent in `agent_id` and names no key for it. It proves what the issuer stated about that agent, and not that whoever presents it is that agent. A relying party needs separate proof of that. KP-1 to KP-6 give its form, and say what it leaves unproven. Nor does the protocol detect two identifiers that only look alike. They name two parties (LR-7).
- **Cross-organizational confidentiality conflicts are unresolved.** When trust chains cross organizational boundaries, conflicting confidentiality policies may apply to reasoning traces. For example, Organization A may classify reasoning as `confidential` while Organization B's compliance policy requires disclosure for all incoming delegations. The protocol's design principle is that confidentiality can only be tightened at import, never relaxed — consistent with the "constraints can only tighten" principle governing delegation chains. The issuing organization's classification is sovereign; the receiving organization decides whether to accept hash-only verification, request disclosure through a governance channel, or reject the delegation. A full cross-organizational confidentiality negotiation protocol is deferred to the multi-organization federation specification.

### Input Validation

Implementations SHOULD enforce maximum lengths on free-text fields (`decision`, `rationale`, `methodology`, evidence `ref`) to prevent denial-of-service via oversized reasoning traces. The reference SDK uses the following defaults:

| Field                     | Recommended Maximum              |
| ------------------------- | -------------------------------- |
| `decision`                | 10,000 characters                |
| `rationale`               | 50,000 characters                |
| `methodology`             | 1,000 characters                 |
| `alternatives_considered` | 100 items, 5,000 characters each |
| `evidence`                | 100 items                        |

Deployments MAY adjust these limits based on operational requirements. The `confidence` field MUST be in range [0.0, 1.0] — this is a type constraint, not a deployment preference.

Reasoning trace fields are included in hash computation and signing. Oversized inputs affect performance (serialization and hashing time) but not cryptographic integrity (the hash output is constant-size regardless of input). Implementations SHOULD validate free-text fields at construction time rather than at verification time.

## Design Implications

- Standard implementations must support all five elements
- Reasoning traces are optional; implementations may support them at any level (ignore, store, verify)
- Interoperability requires common serialization formats
- Audit anchors need reliable immutable storage
- Key management becomes critical infrastructure, especially for SECRET and TOP_SECRET reasoning traces
- Schema extensibility (`additionalProperties: true`) ensures forward compatibility for future protocol extensions
- This does not apply to the signed members of an Audit Anchor that carries `record_format`. An unlisted signed member MUST be rejected (B-7(c) and (f)).
