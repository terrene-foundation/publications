# Trust Lineage Chain: The Five Elements

**Status**: Working Draft
**Version**: 0.6
**Date**: 2026-12-24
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
- **Timestamp**: Creation time with tamper-evident properties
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
  "reasoning_signature": "Ed25519:..."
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

A Capability Attestation is a **portable** signed claim: a relying party MAY verify its signature and act on it without access to the trust chain from which it was derived, and its `valid_from` records the moment of issuance — so the attestation asserts a capability the agent holds **as of issuance**. (Bare interop exports — JWT / W3C VC / SD-JWT, `eatp/06-interoperability.md@v0.6` — sever the chain entirely; a VerificationBundle, `eatp/06-interoperability.md@v0.6`, is the exception that ships the chain.) To keep that assertion sound, an issuing authority MUST NOT sign a Capability Attestation — nor assemble a Trust Lineage Chain that embeds one — unless, at the moment of issuance, ALL of the following hold for the **source grant**.

**Source grant (definition — walked to Genesis, never a bare attestation).** The source grant is the agent's authority resolved as the **backing chain walked to a Genesis Record**: the Genesis Record and the Delegation / capability record(s) that confer the capability being attested. An issuer MUST NOT treat a bare, previously-issued Capability Attestation as the source of truth; if the capability is presented as a portable attestation, the issuer MUST resolve and verify that attestation's **own backing chain to Genesis** before relying on it. This is what makes the precondition **transitive**: every issuance re-verifies the full backing chain, so a defect minted into any intermediate artifact cannot be laundered forward.

1. **(a) Integrity (FULL).** The source grant verifies at the **FULL** verification level (§ "EATP Conformant" in `eatp/07-conformance.md@v0.9`; `eatp/03-operations.md@v0.6` § Verification Levels) executed over the § Verification Process walk: every signature valid, hash-linkage intact across the walked chain (per `eatp/08-algorithm-identifier.md@v1.4` binding D1), with no truncation or field tampering.
2. **(b) In force (per artifact type).** Every record on the walked chain is within its validity window at issuance time, evaluated per the record's actual time semantics, because the elements differ:
   - a **Genesis Record** carries no expiry (it is the root of trust) — "in force" reduces to present-and-verifying under (a) and not-revoked under (c);
   - a **Delegation Record** is time-bounded by its **Time Bounding** constraint — the `constraints.temporal.valid_from` / `valid_until` fields pinned in `eatp/03-operations.md@v0.6` § Constraint Types — which MUST have begun and not lapsed; an elapsed `valid_until` is the DELEGATE failure the spec already names, "Expired parent delegation";
   - an interior **Capability Attestation** (when one legitimately appears in the walked chain) — `valid_from` at or before now and `valid_until` strictly in the future.
3. **(c) Not revoked.** No record on the walked chain has been cascade-revoked at issuance time (`eatp/03-operations.md@v0.6` § Cascade Revocation, a Conformant MUST). A record can be validly signed and unexpired yet revoked, so (a) and (b) do not catch this. Because cascade revocation propagates within a **bounded window** rather than atomically, the issuer MUST evaluate (c) against a revocation source whose freshness is within the deployment's documented propagation guarantee (`eatp/03-operations.md@v0.6` § Cascade Revocation requires each implementation to document that guarantee), and MUST fail closed when a record's revocation status is **unknown or staler than that window**. "Not revoked" is satisfied only by a positively-fresh clean status, never by mere absence of a revocation notice.

If any condition fails, the issuer MUST **fail closed**: it MUST refuse to mint and MUST NOT emit any signed artifact. Fail-closed is not satisfied by minting an attestation and flagging it "unverified" — the flag does not travel with the trust the signature confers; the absence of a signed artifact is the required outcome.

**Read-and-sign adjacency.** The verified read (a)–(c) and the signature MUST be over the **same** source state: no revocable, expirable, or tamperable state may change between them. An implementation MUST bind the read and the signature such that the signed payload is provably over the state that verified — e.g. by holding the read under a transaction/lock, or by re-checking (c) immediately before signing. Caching a prior "valid" result and signing later against it is non-conforming.

This precondition is distinct from, and complementary to, the consumer-side § Verification Process. Verification protects the _reader_ of an existing chain; the issuance precondition protects every future reader of a _newly minted, portable_ attestation — who may never possess the source chain and therefore cannot themselves detect that it was tampered, expired, or revoked at issuance. The signature is precisely what makes a false present-tense capability claim independently trustable off-chain.

**Generalization — projections of existing state.** The same verify-before-sign discipline applies to every issuance path that emits a signed artifact **attesting to, or projecting, EXISTING chain state** (e.g. Genesis Record projection into an initial Capability Attestation, Audit Anchor assembly), not only to lone Capability Attestations: an authority MUST NOT sign such an artifact over state it has not verified as intact, in force, and not revoked.

**Scope boundary — DELEGATE is excluded (by design).** This precondition does NOT extend to DELEGATE (creating a Delegation Record). A delegation ESTABLISHES new authority _within_ the delegator's envelope and is governed by monotonic constraint tightening (§ "EATP Conformant" in `eatp/07-conformance.md@v0.9`: "delegations can only narrow authority, never expand it") and signer prerogative (§ Honest Limitations: "an authorized signer can always create a new delegation record — not a vulnerability"), not by verify-before-attest. The precondition governs attestation/projection _of existing state_, not the creation of new authority.

**Redaction note.** A source chain may carry a `confidential`/`secret` reasoning trace **redacted to hash-only** for an issuer not cleared to see its content (§ Redaction). FULL verification of a hash-only-redacted trace validates the preserved `reasoning_trace_hash` and `reasoning_signature` over the original content; a redacted trace is therefore **present, not absent**, and MUST NOT be treated as a missing `REASONING_REQUIRED` trace. Issuance is not blocked by a legitimately-redacted source trace.

**Honest limitation — runtime posture is out of scope.** Conditions (a)–(c) are chain-state properties (integrity, validity window, revocation). Transient **runtime posture** — a source currently `Held`/`Blocked` at the verification gradient, or under a reversible trust-violation posture downgrade — is an action-time property that leaves no persistent chain residue and is NOT an issuance precondition. The attestation asserts capability **as of issuance per chain state**, not runtime standing; a relying party that needs runtime-standing assurance MUST perform an action-time VERIFY. Issuance integrity and runtime constraint enforcement are separate gates.

#### Conformance vectors (N02-ISS-01 .. N02-ISS-12)

A conformant implementation MUST pass the following issuance vectors. The `N02-ISS-*` IDs are owned by this section; `eatp/07-conformance.md@v0.9` § "EATP Conformant" references them via its fail-closed-on-issuance MUST. Every "REFUSED" outcome means **no signed artifact is emitted** (fail-closed); a "flagged" or "unverified-but-signed" artifact does not satisfy refusal.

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

## Element 5: Audit Anchor

### Definition

An immutable record that anchors a complete trust lineage to a tamper-evident log, enabling post-hoc verification.

### Components

- **Transaction ID**: Unique identifier for this audit record
- **Lineage Hash**: Hash of complete trust lineage chain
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

These clauses govern every Audit Anchor issued under this version. Cite each by its label, for example `eatp/02-trust-lineage-chain.md@v0.6` B-7(c). In this Element, a specification cited by a short name, such as `eatp/09`, is cited at the version in the table after B-0.

> **B-0 (an Audit Anchor MUST carry its format)**: Every Audit Anchor issued under this version of this specification, or a later one, MUST carry `record_format`, a string, inside its signed pre-image, as `event_payload.record_format`. This version defines `"eatp-record-1"`. This specification lists, for each value, the specification versions it denotes. The value changes only when signed bytes or the meaning of a field change, so an editorial release does not alter it. Once an emitter has adopted this version, a later anchor from it without `record_format` MUST be rejected. The adoption date MUST be witnessed (B-0b). A verifier that does not know a subtype's profile MUST NOT accept the anchor, and reports it as `profile-unknown` (`eatp/09` §3.5). This clause covers no other kind of record.
>
> Without `record_format`, a verifier holding an anchor cannot tell which version's rules apply to it, and would have to infer them from the fields present, which B-0a forbids.

`eatp-record-1` denotes the versions in this table. Where a row also names an earlier version, the two differ in rules on dispatch, export, verification, reporting or the use of a record, or in wording. The signed members are the same, with these exceptions. Each describes a case that no earlier record could describe, or gives a meaning that no earlier version stated. None changes a record already issued.

- A time in `tier_purged` and `tier_compacted` may be `null` (`eatp/09` §4.4).
- `compacted_block_hash` in `tier_compacted` is the hash of the block that `eatp/09` v1.5 defines (N9-R-03). No earlier version said what it was the hash of.
- `eatp/12` v1.3 adds six denial subtypes (N12-AU-03), and a bound of the window in `vault_denial_summary` may be `null` (N12-AU-04). On a denial, `missing_capability_or_scope` names a failed scope only as `tenant` or `domain`; earlier records keep their value.
- `pact/05` v1.5 adds the conditional member `envelope_not_in_force_role` and new values of `error_code` to `pact_skill_install_rejected` (§6.6.1, N7-V-07), and says which of its members are `null` when an install is refused early.
- `pact/04` v1.8 adds values of `reason.code` to `pact_verdict`, for a deployment that has adopted `pact/07`. On such a block `gradient_owner` is `null`, and `first_verdict_anchor_hash` is present where the block refuses the approval or the confirmation of a held action (N4-43).

| Short name | Version denoted by `eatp-record-1` |
| --- | --- |
| `eatp/02` | `02-trust-lineage-chain.md@v0.6` (this document); also v0.5 and v0.4 |
| `eatp/03` | `03-operations.md@v0.6`; also v0.5 |
| `eatp/05` | `05-standalone-sdk.md`, as published on 2026-12-23 (informative, not versioned) |
| `eatp/06` | `06-interoperability.md@v0.6`; also v0.5 and v0.4 |
| `eatp/08` | `08-algorithm-identifier.md@v1.4`; also v1.3 and v1.2 |
| `eatp/09` | `09-tiered-audit-dispatcher.md@v1.6`; also v1.5, v1.4 and v1.3 |
| `eatp/10` | `10-shamir-recovery.md@v1.4` |
| `eatp/11` | `11-posture-store.md@v1.4`; also v1.3 |
| `eatp/12` | `12-trust-vault-key-binding.md@v1.3`; also v1.2 |
| `eatp/13` | `13-origin-authentication.md@v1.1` |
| `pact/01` | `01-accountability-grammar.md@v1.2`; also v1.1 |
| `pact/02` | `02-operating-envelope.md@v1.2`; also v1.1 |
| `pact/03` | `03-knowledge-clearance.md@v1.0` |
| `pact/04` | `04-mcp-governance-enforcer.md@v1.9`; also v1.8, v1.7.1 and v1.7 |
| `pact/05` | `05-envelope-schema.md@v1.6`; also v1.5 and v1.4 |
| `pact/06` | `06-governance-telemetry.md@v1.1`; also v1.0 |
| `pact/07` | `07-limits-schedule-binding.md@v1.0` |
| `interoperability/02` | `02-mcp-transports.md@v1.3` |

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
> **(d) Outside the signature**: the signature itself, `reasoning_trace`, `reasoning_signature`, any detachable disclosure, the declared-origin object, which is used only as `eatp/13` OA4 states, the transport metadata that `interoperability/02` N4 keeps out of the hashed bytes (`transport_metadata`, as `pact/04` V10 names it) and, in substrate framing, `previous_anchor_hash`, which is relied on only through the chain. A trace or disclosure whose signed hash is `null`, or that is neither the redaction sentinel (§ *Privacy Model*, **Redaction**) nor a match, MUST be rejected. Where the hash is present and the content is absent or a sentinel, a verifier MUST report the content as withheld or removed. A verifier that finds any other unsigned member MUST report it as unsigned and MUST NOT rely on it.
>
> **(e) Earlier anchors** keep the layout they were signed under. A verifier MUST NOT re-serialize one into this layout.
>
> **(f) Strict reading.** Before canonicalizing, a verifier MUST reject a record with a duplicate member name at any depth, a missing required member, or an unlisted signed member. Missing is not `null`. An unsigned top-level copy of `alg_id` MUST equal the signed one. The rule that unknown fields are accepted does not reach the signed members of an anchor under `"eatp-record-1"`.
>
> **(g) The tier is signed.** `event_payload.tier` is REQUIRED in both framings. `dispatch()` MUST refuse an anchor whose `tier` differs from its tier argument, and a verifier MUST reject an anchor found in another tier's chain. Otherwise a genesis or substrate anchor could be moved from `delegation` to `verify`, where it would be purged after 90 days instead of being kept for years.
>
> **(h) One spelling for each value.** Hashes are `sha256:` followed by 64 lowercase hexadecimal digits under `eatp-v1`, except where `eatp/12` pins bare hexadecimal, and except `evidence_ref` and `config_ref`, which are `<alg_id>:<hex>` (`eatp/11` N3-E-03 and N3-S-08), and except the keyed hashes `transport_uniform_id` and `result_hash`, which are `hmac-sha256:<key_id>:<hex>` (`pact/04` §3.4 and N4-11). A number in a constraint value, or in a value compared with one, is a decimal string with no exponent, plus sign, leading zeros or trailing fractional zeros; a number between 0 and 1 is written `0.5`, a negative number takes a leading `-`, and zero is `0`. Times are RFC 3339 UTC in whole seconds with `Z`, except the `eatp/12` value `"unverified"`. Inside `outcome.transition_result` every time, including `metadata.ended_at`, has exactly three fractional digits instead (`eatp/11` N3-E-07), and so has `effective_at` on the two subtypes of `eatp/11` N3-S-08. A date without a time is written at `00:00:00Z`. In substrate framing `event_type` is `external_side_effect` (`eatp/12` N12-AU-03). `witnesses` is sorted bytewise. Durations round down to whole seconds. Full RFC 8785 is required; sorted keys without whitespace are not enough in general.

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

The other profiles are in the specifications that own them: `eatp/03` § *Audit Anchor profiles*, `eatp/09` §4.4, `eatp/10` §9.1, `eatp/11` §6.5, `eatp/12` §4.5.1, `pact/01` §6.2, `pact/02` §13.2, `pact/03` §9.1, `pact/04` §3.6 and §6.3, `pact/05` §6.6, `pact/06` §8.1, and `pact/07` §9.1.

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
  "reasoning_signature": "Ed25519:..."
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
- Classification drives: SD-JWT disclosure policy, encryption requirements, redaction defaults, and retention policy. See [06-interoperability.md@v0.6](./06-interoperability.md) for SD-JWT integration details.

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
- **Canonical serialization**: The canonical form for hashing and signing uses JSON Canonicalization Scheme (JCS, RFC 8785). This ensures deterministic byte-level output across implementations regardless of key ordering, whitespace, or Unicode normalization differences. **Implementation note**: EATP reasoning traces use only string, integer, boolean, null, array, and object types — no floating-point values. For this subset of JSON, sorted-key serialization with no whitespace (e.g., `json.dumps(obj, sort_keys=True, separators=(',', ':'))`) produces output identical to JCS. Implementations MAY use sorted-key serialization as a conformant shortcut, provided the JSON content remains within this subset. The shortcut does not extend to an Audit Anchor that carries `record_format`, which requires full RFC 8785 (B-7(h)).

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
- This does not apply to the signed members of an Audit Anchor that carries `record_format`. An unlisted signed member MUST be rejected (B-7(c) and (f)).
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
