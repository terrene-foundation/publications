# EATP Conformance Levels

**Status**: Working Draft
**Version**: 0.11
**Date**: 2026-12-25
**Supersedes**: v0.10 (2026-12-25), v0.9 (2026-12-24), v0.8 (2026-12-23), v0.7 (2026-12-23), v0.6 (2026-12-23), v0.5 (2026-12-23), v0.4 (2026-08-25), v0.3 (2026-08-25), v0.2 (2026-08-22)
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

| Substantive amendment | Date |
| --- | --- |
| Compatible-Legacy conformance level added, before numbering | 2026-06-13 |
| **v0.3** — dispatcher mediation stated at Level 2, and the Level-3 VerificationBundle requirement bound to a defined sense of "self-contained". Additive: no conformance level is renamed, added, or removed, and Compatible-Legacy is untouched. | 2026-08-25 |
| **v0.4** — re-validation, not a suffix re-pin, following `eatp/09-tiered-audit-dispatcher.md` v1.2 (erratum E5). That erratum amended **N9-X-03 itself**: it added clause 6 (the D2a/D2d witnessed adoption marker) and placed that witness at **Conformant** level, distinct from the Complete-level global-anchor witness. v0.3 bound Level 3 to N9-X-03's defined sense of "self-contained" and enumerated its clauses; the enumeration was complete against `@v1.1.1` and is not complete against `@v1.2`. The Level-2 and Level-3 bullets are corrected and every `eatp/09` citation re-pinned to `@v1.2`. No conformance level is renamed, added, or removed. | 2026-08-25 |
| **v0.5** — a declaration of conformance must be repeatable by another party. Self-declaration is kept. No conformance level is renamed, added, removed or changed. | 2026-12-23 |
| **v0.6** — a pointer from the posture-upgrade requirement to EATP-11 v1.2 N3-EP-08: a raise made on evidence ends with the evidence. The rule is EATP-11's. No conformance level is renamed, added, removed or changed. | 2026-12-23 |
| **v0.7** — follow-on from `eatp/02-trust-lineage-chain.md` v0.4 and `eatp/09-tiered-audit-dispatcher.md` v1.3. Key rotation with automatic re-signing (Level 3) no longer reaches an Audit Anchor already in a chain. The Level-2 and Level-3 export bullets named six clauses of N9-X-03. That clause now has nine, and the bullets cover them. No conformance level is renamed, added or removed. | 2026-12-23 |
| **v0.8** — follow-on from `eatp/09-tiered-audit-dispatcher.md` v1.4 and `eatp/06-interoperability.md` v0.5. The Level-2 and Level-3 export bullets name the keys of every signer, the anchors up to a committed head, the purge receipts and head proofs of clause 3, and every adoption marker, and say that clause 9 covers only anchors that carry `record_format`. No conformance level is renamed, added or removed. | 2026-12-23 |
| **v0.9** — follow-on from `eatp/09-tiered-audit-dispatcher.md` v1.5 and `eatp/06-interoperability.md` v0.6. The Level-2 and Level-3 export bullets name the compacted blocks, the receipt of a terminated tier and the evidence for a replaced dispatcher key. The Level-3 bullet on witness proofs says what follows where no proof exists. No conformance level is renamed, added or removed. | 2026-12-24 |
| **v0.10** — follow-on from `eatp/08-algorithm-identifier.md` v1.5 and `eatp/02-trust-lineage-chain.md` v0.7. Level 1 names the rules on what is signed and how a signature is written, and on the input of `lineage_hash`. It says that a signature scheme other than Ed25519 is one that the registry lists as Active. Level 1 reads the format marker of `eatp/02` LR-1 on the records of Elements 1 to 4, and Level 2 can issue it. Level 2 checks `lineage_hash` at FULL. Automatic re-signing (Level 3) does not reach a marked record. No conformance level is renamed, added or removed. | 2026-12-25 |
| **v0.11** — follow-on from `eatp/02-trust-lineage-chain.md` v0.8. Level 1 names the rules for a possession proof, for an implementation that makes one, asks for one, or signs a marked delegation that names a key. Such an implementation passes the N02-KEY vectors of its role. Level 1 also refuses, and Level 2 does not issue, an attestation that *Who may attest* in LR-7 there excludes (N02-REC-12). No conformance level is renamed, added or removed. | 2026-12-25 |

---

## Overview

This section defines three normative conformance levels for EATP implementations. Conformance levels enable implementations to declare their coverage of the EATP specification and enable adopters to evaluate interoperability guarantees.

Conformance is distinct from reference implementation status. A reference implementation is maintained by the Terrene Foundation. These specifications govern where the two differ. Reference status denotes stewardship, not a higher conformance tier.

## Conformance Level 1: EATP Compatible

An implementation claiming EATP Compatible conformance MUST satisfy the following requirements:

### Trust Lineage Chain

- MUST implement Genesis Record creation and verification (self-signed root of trust)
- MUST implement Audit Anchor creation with hash-linked chaining (each anchor hashes the previous)
- MUST implement Constraint Envelope with at least one constraint dimension

### Operations

- MUST implement ESTABLISH (create Genesis Record)
- MUST implement AUDIT (create Audit Anchor)
- MUST implement VERIFY at the QUICK level (hash and expiration check)

### Cryptography

- MUST use SHA-256 for hashing
- MUST use Ed25519 for digital signatures (or a signature scheme with equivalent security properties, which is one that `eatp/08-algorithm-identifier.md@v1.5` §3.3 lists as Active)
- MUST sign the signed bytes and not a digest of them, and check and write signatures as `eatp/08-algorithm-identifier.md@v1.5` SIG-1 to SIG-5 state, and MUST pass its vectors V10 to V12
- MUST compute `lineage_hash` on an Audit Anchor that carries `record_format` as `eatp/02-trust-lineage-chain.md@v0.9` B-7(j) states
- MUST read a Genesis Record, Delegation Record, Constraint Envelope or Capability Attestation that carries `record_format` as `eatp/02-trust-lineage-chain.md@v0.9` LR-1 to LR-5 and LR-7 state, MUST report one that does not carry it (LR-6), MUST refuse an attestation, marked or not, that LR-7, *Who may attest*, refuses, and MUST pass N02-REC-01 to N02-REC-12. An implementation that issues these records SHOULD issue them with the marker
- An implementation that makes a possession proof MUST make it as `eatp/02-trust-lineage-chain.md@v0.9` KP-1 and KP-2 state. One that asks for a possession proof, or that signs a marked Delegation Record naming a key, MUST obtain and check the proof as KP-1 to KP-5 there state, and MUST pass the N02-KEY vectors of its role
- MUST include `reasoning_trace_hash` (as hash value or `null`) in signing payloads per v2.2

### Interoperability

- MUST serialize trust chain elements as JSON
- MUST use ISO 8601 timestamps

### What Is Not Required

EATP Compatible implementations are NOT required to support Delegation Records, Capability Attestations, trust postures, the verification gradient (beyond QUICK), reasoning traces, or interoperability export formats. This level is designed for lightweight integrations that need basic trust anchoring and audit trails.

### Compatible-Legacy (migration sub-conformance)

**Compatible-Legacy** is a named, time-bounded sub-conformance _beneath_ EATP Compatible. It is not a fourth level: it is EATP Compatible with one relaxation, carved out solely to let a deployment keep verifying its own chains while it migrates off pre-registry records. The three canonical levels (EATP Compatible, EATP Conformant, EATP Complete) are unchanged by its existence.

An implementation operating at Compatible-Legacy satisfies every EATP Compatible requirement above, except that it MAY continue to accept records that predate the algorithm-identifier registry, that is, records carrying no `alg_id` field (implicit-v1) or a present-but-pre-registry algorithm marker, under the bounded migration discipline defined in `eatp/08-algorithm-identifier.md` §4 (D2) and §7. This relaxation exists because, when those records are the chain heads or chain links of an audit trail, rejecting them outright would break `previous_anchor_hash` continuity and destroy the tamper-evidence the suite rests on. Compatible-Legacy preserves verifiability of the legacy tail without weakening the rule that new emission carries a registered `alg_id`.

A Compatible-Legacy implementation MUST satisfy the following additional constraints, all of which defer to EATP-08 for their precise mechanics:

- MUST gate every legacy-record acceptance on the dated and witnessed discipline of `eatp/08-algorithm-identifier.md` §4 (D2a / D2c / D2d). A legacy record is acceptable only when its chain head predates the relevant adoption boundary; acceptance is never self-asserted.
- MUST log every legacy-record acceptance so the unmigrated tail is observable for migration tracking (`eatp/08-algorithm-identifier.md` §7.3).
- MUST emit only registered `alg_id` tokens going forward. The Compatible-Legacy relaxation is read-path only; it never licenses emitting a new pre-registry record.
- MUST observe the suite-wide sunset schedule in `eatp/08-algorithm-identifier.md` §7.2. Compatible-Legacy is available during the migration window (Adoption through the 2028-Q4 boundary) and is removed from the registry at the 2030 target, after which all conforming implementations require `alg_id` on every record.

A Compatible-Legacy implementation MUST NOT advertise unqualified EATP Compatible conformance while it relies on the legacy relaxation: the `-Legacy` qualifier is what signals to an adopter that pre-registry records are still in play. Once a deployment has re-signed or aged out its pre-registry tail, it drops the qualifier and is plain EATP Compatible (or higher). After the 2030 sunset, Compatible-Legacy is no longer a declarable sub-conformance.

## Conformance Level 2: EATP Conformant

An implementation claiming EATP Conformant conformance MUST satisfy all EATP Compatible requirements, plus the following:

### Trust Lineage Chain

- MUST implement all five elements: Genesis Record, Delegation Record, Constraint Envelope, Capability Attestation, Audit Anchor
- MUST enforce monotonic constraint tightening on Delegation Records (delegations can only narrow authority, never expand it)
- MUST implement Constraint Envelope across all five dimensions: Financial, Operational, Temporal, Data Access, Communication
- MUST fail closed on **issuance** of a Capability Attestation: an implementation MUST NOT sign a Capability Attestation, nor assemble a Trust Lineage Chain embedding one, from a source grant that fails FULL-level integrity verification, is not in force at issuance time, or has been revoked, nor one that LR-7 there, *Who may attest*, refuses — evaluated over the backing chain walked to a Genesis Record, never a bare attestation. On any such failure it MUST refuse to mint and emit no signed artifact (see `eatp/02-trust-lineage-chain.md@v0.9` § Issuance Preconditions, conformance vectors N02-ISS-01 .. N02-ISS-12)

### Operations

- MUST implement all four operations: ESTABLISH, DELEGATE, VERIFY, AUDIT
- MUST enrol every Audit Anchor it creates into a chain via an `AuditDispatcher.dispatch()` call, specifying the tier explicitly. Direct writes to the underlying storage that bypass `dispatch()` are non-conforming, and a `dispatch()` with a missing or unrecognized tier is rejected. This is the suite-level invariant **N-suite-5** (`eatp/00-suite-conformance.md@v1.2` §2.4), owned by `eatp/09-tiered-audit-dispatcher.md@v1.7` N9-D-01 and N9-D-02; that specification governs the reference tier set, the per-tier hash chains, and the global anchor sequence over their heads. An implementation at this level and above therefore maintains **multiple** audit chains, not one
- MUST produce dispatcher exports that satisfy `eatp/09-tiered-audit-dispatcher.md@v1.7` **N9-X-03** (export self-containment) in full. Two of its clauses bind at **this** level and are easy to miss because a third, similar-sounding one does not: clause 5 requires the public verification keys of the dispatcher, of every signer in the export and of each marker's signer, with the `eatp/08-algorithm-identifier.md@v1.5` algorithm-identifier metadata, and **clause 6** requires every signed `eatp/08` §4.3.1 witnessed adoption marker for each principal-chain whose exported range carries an implicit-v1 (D2a) or pre-registry explicit-form (D2d) anchor. Without that marker an offline receiver cannot discharge the `eatp/08` §4.3.2 detection rule and reports `implicit-v1-witness-failure`. The **global-anchor** witness inclusion proofs of N9-X-03 clause 4 are a different witness and bind only at EATP Complete. Clause 3 also binds here: the export runs to a head that a global anchor commits, and carries the purge receipt for every gap and, where the global anchor commits a Merkle root, the proof of the tier's head. It also carries the receipt and block of each compacted run, the receipt of a terminated tier with the proofs that its end check needs, and, where the dispatcher's key was replaced, the anchors that N9-G-05 needs. So do clauses 7 to 9: the runs of anchors with no attested time that adjoin the range or may belong to it, for each emitter that has adopted the signed layout of an Audit Anchor (`eatp/02-trust-lineage-chain.md@v0.9` B-0b), its markers and the walk to its earlier anchors, and the `DispatchReceipt` of each anchor in substrate framing that carries `record_format`
- MUST implement VERIFY at STANDARD level (capability and constraint validation)
- MUST implement VERIFY at FULL level (cryptographic signature verification of the entire chain). Where it covers an Audit Anchor that carries `record_format`, it checks `lineage_hash` or reports it as unchecked (`eatp/02-trust-lineage-chain.md@v0.9` B-7(j), vectors N02-LIN-01 to N02-LIN-16)

### Verification Gradient

- MUST implement the four-category verification gradient: Auto-approved, Flagged, Held, Blocked
- MUST classify verification outcomes into the correct category based on constraint evaluation

### Cascade Revocation

- MUST implement cascade revocation: when trust is revoked at any level, all downstream delegations MUST be invalidated within a bounded propagation window

### Reasoning Traces

- MUST accept reasoning traces on Delegation Records and Audit Anchors (storage and retrieval)
- MUST implement dual-binding signing: `reasoning_trace_hash` bound into parent record signature, independent `reasoning_signature` for content verification
- MUST implement the `REASONING_REQUIRED` constraint type

### SHOULD-Level Requirements

- SHOULD pass at least 80% of SHOULD-level test cases in the conformance test suite
- SHOULD implement at least one persistent storage backend (beyond in-memory)
- SHOULD implement push-based revocation notification
- SHOULD implement trust scoring (five-factor model)

## Conformance Level 3: EATP Complete

An implementation claiming EATP Complete conformance MUST satisfy all EATP Conformant requirements, plus the following:

### Trust Postures

- MUST implement all five trust postures: Pseudo-Agent, Supervised, Shared Planning, Continuous Insight, Delegated
- MUST support posture upgrade (based on demonstrated performance) and instant posture downgrade (based on trust violation or changed conditions). An upgrade made on evidence ends when that evidence does, as `eatp/11-posture-store.md@v1.5` N3-EP-08 specifies
- MUST support environmental conditions (including reviewer unavailability, network partition, or time-critical context) as a valid category of posture transition trigger

### Verification

- MUST implement all three verification levels: QUICK, STANDARD, FULL
- MUST implement reasoning trace verification at FULL level: hash integrity check and signature verification when `REASONING_REQUIRED` constraint is active

### Confidentiality

- MUST implement all five confidentiality levels for reasoning traces: PUBLIC, RESTRICTED, CONFIDENTIAL, SECRET, TOP_SECRET
- MUST enforce that confidentiality cannot be downgraded after signing

### Enforcement

- MUST implement both StrictEnforcer (production: blocks unauthorized actions) and ShadowEnforcer (observation: logs without blocking)
- SHOULD support the Shadow-to-Strict rollout pattern (Phase 1: deploy ShadowEnforcer, Phase 2: tune thresholds, Phase 3: switch to StrictEnforcer)

### Interoperability

- MUST support export to at least two of the six interoperability formats: JWT, W3C Verifiable Credentials, DID, UCAN, SD-JWT, Biscuit
- MUST support VerificationBundle export per [`06-interoperability.md@v0.10`](./06-interoperability.md#verificationbundle) § VerificationBundle. The exported bundle MUST declare `audit_model: "tiered"` (N6-VB-02), MUST carry one `tiers` entry per dispatcher tier represented in its period (N6-VB-03), and MUST satisfy `eatp/09-tiered-audit-dispatcher.md@v1.7` **N9-X-03** (export self-containment) for every tier it carries — **all nine clauses**: every in-range anchor, the predecessor hash immediately outside the covered period, the signed global anchors covering it with every anchor up to the head that clause 3 names, the purge receipt for every gap and the proof of each head committed by a Merkle root (`tier_head_proofs`), the receipt and block of each compacted run (`compacted_blocks`), the receipt of a terminated tier with the proofs that its end check needs, the evidence for a replaced dispatcher key, the Complete-level global-anchor witness proofs, the public verification keys of the dispatcher, of every signer and of each marker's signer with their `eatp/08-algorithm-identifier.md@v1.5` algorithm-identifier metadata (`06-interoperability.md@v0.10` N6-VB-01), the clause-6 witnessed adoption markers where the range carries a legacy-form anchor (`06-interoperability.md@v0.10` N6-VB-08), the runs of anchors with no attested time that adjoin the range or may belong to it (clause 7), for each emitter that has adopted that layout, its markers and the walk to its earlier anchors (clause 8), and the `DispatchReceipt` of each anchor in substrate framing that carries `record_format` (clause 9). "Self-contained" in this requirement means N9-X-03; it is not a description of intent, and the clause list is the one in force at the pinned version, not a snapshot
- MUST include, for each global anchor carried in the bundle, the **global-anchor** witness inclusion proof required at Complete level by `eatp/09-tiered-audit-dispatcher.md@v1.7` N9-X-03 clause 4 and N9-G-03 (`06-interoperability.md@v0.10` N6-VB-05). A bundle lacking them may be valid EATP Conformant evidence but is not EATP Complete evidence. That includes the global anchor that closes the period and those that a replaced key requires. Where clause 4 says that no proof exists, the bundle names the global anchor, and is not EATP Complete evidence for what rests on it. This is **not** the same witness as the clause-6 **adoption** marker required at EATP Conformant (see Level 2, and `06-interoperability.md@v0.10` N6-VB-08): `eatp/09-tiered-audit-dispatcher.md@v1.7` §7.1 states that two distinct witnesses are in play at two different conformance levels, and satisfying one does not discharge the other

### SHOULD-Level Requirements

- SHOULD pass all SHOULD-level test cases in the conformance test suite
- SHOULD implement Merkle tree audit verification
- SHOULD implement key rotation with automatic re-signing. This does not extend to an Audit Anchor already in a chain, which MUST NOT be rewritten or re-signed (`eatp/02-trust-lineage-chain.md@v0.9` B-4a and B-7(e)), or to a record of Elements 1 to 4 that carries the marker of LR-1, which is issued again (LR-7)
- SHOULD implement multi-signature support for delegation records
- SHOULD implement circuit breaker for automatic posture downgrade on error rate thresholds

## Conformance Declaration

Implementations declaring conformance MUST include the following in their documentation or metadata:

- **Conformance level**: EATP Compatible, EATP Conformant, or EATP Complete. An implementation relying on the pre-registry relaxation declares **Compatible-Legacy** (a sub-conformance of EATP Compatible; see above) until its pre-registry tail is migrated.
- **EATP specification version**: The version of the specification against which conformance is claimed (e.g., v2.2)
- **Constraint dimensions supported**: Which of the five dimensions are implemented
- **Verification levels supported**: Which of QUICK, STANDARD, FULL are implemented
- **Interoperability formats supported**: Which export/import formats are implemented
- **Results** (v0.5): the published conformance vectors the implementation was run against, their version, and the outcome of each, in a form that a party other than the implementer can repeat. Where a requirement claimed has no published vector, the declaration MUST say so.

Implementations MAY self-declare conformance. A declaration without the results above is not a conformance declaration. The Terrene Foundation MAY publish a conformance test suite that provides automated verification of conformance claims.

## Reference Implementation

"Reference implementation" is a designation for Foundation-maintained implementations of these specifications, which govern where the two differ. Reference status is orthogonal to conformance level: it denotes Foundation stewardship, not a conformance tier.

The current reference implementation is:

- **Python**: `pip install "kailash[trust]"`, module `kailash.trust` (Apache 2.0). See [05-standalone-sdk.md](./05-standalone-sdk.md).

## Related Sections

- [02-trust-lineage-chain.md@v0.9](./02-trust-lineage-chain.md) -- The five elements
- [03-operations.md@v0.6](./03-operations.md) -- ESTABLISH, DELEGATE, VERIFY, AUDIT
- [06-interoperability.md@v0.10](./06-interoperability.md) -- Export formats and the tier-aware VerificationBundle
- [09-tiered-audit-dispatcher.md@v1.7](./09-tiered-audit-dispatcher.md) -- Audit dispatcher, the reference tier set, per-tier hash chains, global anchors, and N9-X-03 export self-containment (nine clauses; two witnesses at two conformance levels)
- [11-posture-store.md@v1.5](./11-posture-store.md) -- Posture persistence, evidence, and when a raise made on evidence ends
- [08-algorithm-identifier.md](./08-algorithm-identifier.md) -- Algorithm-identifier registry; defines the D2 pre-registry acceptance discipline and the §7.2 migration window that Compatible-Legacy is bounded on
