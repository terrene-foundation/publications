# EATP Interoperability

**Status**: Working Draft
**Version**: 0.10
**Date**: 2026-12-25
**Supersedes**: v0.9 (2026-12-25), v0.8 (2026-12-25), v0.7 (2026-12-25), v0.6 (2026-12-24), v0.5 (2026-12-23), v0.4 (2026-12-23), v0.3 (2026-08-25), v0.2 (2026-08-25), v0.1 (2026-08-22)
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
| **v0.1** — the first numbered version. Its text dates from 2026-03-15. | 2026-08-22 |
| **v0.2** — VerificationBundle reconciled with the tiered audit dispatcher: the bundle now partitions its Audit Anchors by dispatcher tier and carries the global-anchor sequence, so it can satisfy `eatp/09-tiered-audit-dispatcher.md` N9-X-03 as it stood at v1.1.1. The same amendment opens the schema and pins the signed pre-image, because the tier fields need both. **This is a breaking change**: a bundle produced under v0.1 does not validate under v0.2 — see § VerificationBundle → Migration from v0.1. | 2026-08-25 |
| **v0.3** — follow-on from `eatp/09-tiered-audit-dispatcher.md` v1.2, **not a defect in v0.2**. That erratum (E5) amended N9-X-03 itself, adding **clause 6**: an export whose range carries an implicit-v1 (D2a) or pre-registry explicit-form (D2d) anchor must also carry the signed `eatp/08` §4.3.1 witnessed adoption marker, and it is REQUIRED at **Conformant**, not Complete. v0.2 satisfied N9-X-03 as it stood at `@v1.1.1`; the clause moved underneath it. This version adds `legacy_form_anchors_present` and `witnessed_adoption_markers` (N6-VB-08) and re-pins every `eatp/09` citation to `@v1.2`. | 2026-08-25 |
| **v0.4** — follow-on from `eatp/02-trust-lineage-chain.md` v0.4 B-0b and `eatp/09-tiered-audit-dispatcher.md` v1.3 N9-X-03 clauses 7 to 9. A bundle now carries the marker by which each emitter adopted the new Audit Anchor layout, the records that link its earlier anchors to that adoption, and the receipt that proves the position of each anchor in substrate framing. `witnessed_adoption_markers` becomes REQUIRED on every bundle, and `adoption_walk` and `dispatch_receipts` are added (N6-VB-01, 03, 06 and 08). `anchors` also holds the runs of anchors with no attested time that clause 7 requires. **This is a breaking change**: see § VerificationBundle → Migration from v0.3. | 2026-12-23 |
| **v0.5** — follow-on from `eatp/09-tiered-audit-dispatcher.md` v1.4 and `eatp/02-trust-lineage-chain.md` v0.5. A bundle now carries the key of every signer (`verification_keys`, new), the proof of each tier head that a Merkle root commits (`tier_head_proofs`, new), every adoption marker, the purge receipts for gaps, and the anchors up to a committed head (N6-VB-01, 03, 06 and 08). **This is a breaking change**: see § VerificationBundle → Migration from v0.4. | 2026-12-23 |
| **v0.6** — follow-on from `eatp/09-tiered-audit-dispatcher.md` v1.5. A bundle now carries the block of each compacted run (`compacted_blocks`, new), the receipt of each compaction and termination, and the evidence that a replaced dispatcher key needs (N6-VB-01, 03, 05 and 06). N6-VB-05 says what follows where no witness proof exists. **This is a breaking change**: see § VerificationBundle → Migration from v0.5. | 2026-12-24 |
| **v0.7** — follow-on from `eatp/08-algorithm-identifier.md` v1.5 §3.5. N6-VB-09 (new) says how `bundle_signature` and `signer_public_key` are written and what `lineage_chain_hash` covers, and a vector tests both. No field is added, and the list of N6-VB-06 is unchanged. See § VerificationBundle → Migration from v0.6. | 2026-12-25 |
| **v0.8** — the mapping to W3C Verifiable Credentials is complete. N6-VC-01 to N6-VC-07 (new) list the members of each credential, carry the EATP records unchanged with their signatures, name the agent the credential is about, and replace the proof type with a W3C Data Integrity proof (`eddsa-jcs-2022`). N6-DID-01 (new) says how an identifier is written in a `did:eatp`. Vectors and the context document are printed. The VerificationBundle and the other formats do not change. **This is a breaking change** for credentials only: see § W3C Verifiable Credentials → What an existing deployment has to do. | 2026-12-25 |
| **v0.9** — follow-on from `eatp/02-trust-lineage-chain.md` v0.8 LR-7, *Who may attest*. A receiver refuses a credential whose attestation was issued by the agent itself or by a party below it (N6-VC-07 check 2, N06-CRED-24). The members of a credential, the context document and its hash, every value printed before, the VerificationBundle and the other formats do not change. **A credential of that one kind passed under v0.8 and is now refused**: see § W3C Verifiable Credentials → What an existing deployment has to do. | 2026-12-25 |
| **v0.10** — the inner form of `chain` in a VerificationBundle is fixed. It is the object that a trust chain credential carries as `trustChain` (N6-VB-10, new), with vectors N06-BUN-01 to N06-BUN-09. The credentials and the other formats do not change. **This is a breaking change** for bundles only: see § VerificationBundle → Migration from v0.7. | 2026-12-25 |

### 0.2 Pin register

Cross-spec citations in this document whose pinned version diverges from the cited spec's current version, with the review that put each one there. Required by `eatp/00-suite-conformance.md@v1.2` §3.4. A pin equal to its target's current version needs no row. **`Reviewed against` is the version actually read when reaching the verdict** — a hold expires when the cited spec moves past it, so a hold is re-earned at each amendment, never inherited.

| Cited spec | Pinned | Reviewed against | Verdict | Date |
| --- | --- | --- | --- | --- |
| `eatp/02-trust-lineage-chain.md` | `@v0.3` | v0.9 | **held**, at one site: N6-VB-08, "a legacy-form Audit Anchor carries no principal field". That is a statement about Element 5 as it stood at v0.3. From v0.4 the anchor carries `principal_ref` (B-1), and v0.5 to v0.9 leave B-1 unchanged, so a re-pin would make the sentence false. Every other citation of `eatp/02` here is at v0.9 | 2026-12-25 |

_`eatp/09-tiered-audit-dispatcher.md` re-pinned `@v1.2` → `@v1.3` on 2026-12-23. **Reviewed against** v1.3, which adds the kept `DispatchReceipt` and the signed-tier check (§3.2), `prior_anchor_hash` on a purge (§4.3), profiles (§4.4), the Merkle construction (§5.2) and clauses 7 to 9 of N9-X-03. **Basis:** N9-X-03 is **affected in substance**, and N6-VB-01, N6-VB-03 and N6-VB-06 are the re-validation: `dispatch_receipts` carries clause 9, and the markers and the walk carry clause 8. N9-D-01, N9-G-02, N9-G-03, §3.4, the tier names of §4.1 and the genesis rule of §5.1 are unchanged. §7.1 still defines no filtered export (N9-X-01 to N9-X-03 only)._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.3` → `@v0.4` on 2026-12-23. **Reviewed against** v0.4, which fixes the signed layout of an Audit Anchor in Element 5 (B-0 to B-7) and closes its signed members to unlisted ones. **Basis:** the canonical form of a reasoning trace (Section 6) is unchanged; its shortcut to JCS is withdrawn only for Audit Anchors. The two sentences N6-VB-07 quotes are still there word for word. Each now has an exception for the signed members of an anchor, which N6-VB-07 states._

_`eatp/08-algorithm-identifier.md` re-pinned `@v1.1.1` → `@v1.2` on 2026-12-23. **Reviewed against** v1.2, which amends D1 (§3.4: an anchor carrying `record_format` is hashed as `eatp/02` B-7(b-bis) states) and exempts anchors already in a chain from re-signing (§7.3). **Basis:** this spec cites D2a, D2d and the marker shape of §4.3.1, none of which v1.2 changes._

_`eatp/12-trust-vault-key-binding.md` re-pinned `@v1.1.1` → `@v1.2` on 2026-12-23. **Reviewed against** v1.2, which adds the B-9 members and three subtypes to the vault anchors (§4.5.1) and defines `principal_set_root`. **Basis:** N6-VB-06 cites N12-AU-03 as the precedent for signing a named list of fields. v1.2 adds three subtypes to that clause and keeps the named list._

_`eatp/00-suite-conformance.md` re-pinned `@v1.0.2` → `@v1.1` on 2026-12-23. **Reviewed against** v1.1, which restates D1 and D7 as amended (§2.2, §2.7) and notes where `alg_id` sits in substrate framing (§2.1). **Basis:** this spec cites N-suite-5 (§2.4), which is unchanged._

_`eatp/07-conformance.md` re-pinned `@v0.6` → `@v0.7` on 2026-12-23. **Reviewed against** v0.7, which excludes an Audit Anchor already in a chain from automatic re-signing and names all nine clauses of N9-X-03. **Basis:** this spec cites Level 3 by its heading, which is unchanged._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.4` → `@v0.5` on 2026-12-23. **Reviewed against** v0.5, which bars an old-form anchor from a tier that has ever accepted its emitter's adoption anchor, says whose an earlier anchor is, has every adoption marker exported, and says which positions a verifier reports as `position-unproven` (B-0b). **Basis:** B-0b is **affected**, and N6-VB-06 and the marker rule of N6-VB-08 are the re-validation: a bundle now carries every marker. The canonical form of a reasoning trace (Section 6) and the two sentences N6-VB-07 quotes are unchanged._

_`eatp/09-tiered-audit-dispatcher.md` re-pinned `@v1.3` → `@v1.4` on 2026-12-23. **Reviewed against** v1.4, which fixes the signed form of a `DispatchReceipt` (N9-D-06), refuses a second dispatch of the same signed anchor where it carries `record_format` (N9-D-07), allows a `null` range on `tier_compacted` and `tier_purged` (§4.4), and extends N9-X-01 and N9-X-03 (keys, markers, purge receipts, head proofs, evidence lines and the end of an export). **Basis:** N9-X-03 is **affected in substance**, and v0.5 of this spec is the re-validation: `verification_keys` carries clause 5, the markers carry clauses 6 and 8, and the anchors up to the committed head, `tier_head_proofs` and the purge receipts in `adoption_walk` carry clause 3. N9-D-01, N9-G-02, N9-G-03, the tier names of §4.1 and the genesis rule of §5.1 are unchanged._

_`eatp/00-suite-conformance.md` re-pinned `@v1.1` → `@v1.1.1` on 2026-12-23. **Reviewed against** v1.1.1, which rewords one sentence of §2.7. **Basis:** this spec cites N-suite-5 (§2.4) and the pin-register rule (§3.4), which are unchanged._

_`eatp/07-conformance.md` re-pinned `@v0.7` → `@v0.8` on 2026-12-23. **Reviewed against** v0.8, which extends the Level-2 and Level-3 export bullets to match N9-X-03. **Basis:** this spec cites Level 3 by its heading, which is unchanged._

_`eatp/12-trust-vault-key-binding.md` re-pinned `@v1.2` → `@v1.3` on 2026-12-24. **Reviewed against** v1.3, which adds six denial subtypes (N12-AU-03), says what a denial names (§4.5.1), keeps the first refusal of each kind beside `vault_denial_summary` (N12-AU-01), and lets a bound of that summary's window be `null` (N12-AU-04). **Basis:** N6-VB-06 cites N12-AU-03 as the precedent for signing a named list of fields. v1.3 adds six subtypes to that clause and keeps the named list._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.5` → `@v0.6` on 2026-12-24. **Reviewed against** v0.6, which lists `pact/03`, `pact/06`, `pact/07` and the new versions of `eatp/09` and `pact/04` in the table after B-0, points to the new profiles, lets type `c` commit to another value where a profile says so, and amends B-0b for compacted runs and for emitters whose anchors one dispatcher key signs. **Basis:** which markers and records B-0b requires in an export is unchanged, except that a walk may cross a compacted run, for which `compacted_blocks` carries the block. The canonical form of a reasoning trace (Section 6) and the two sentences N6-VB-07 quotes are unchanged._

_`eatp/09-tiered-audit-dispatcher.md` re-pinned `@v1.4` → `@v1.5` on 2026-12-24. **Reviewed against** v1.5, which names under `delegation` in §4.1 the access decisions that `pact/03` N3P-B-07 sends there, and excepts them from `verify`. v1.5 also fixes the compacted block (N9-R-03), says what a replaced dispatcher key still proves (N9-G-05), and extends clauses 3 to 5 of N9-X-03. **Basis:** N9-X-01 and N9-X-03 are **affected in substance**, and v0.6 of this spec is the re-validation: `compacted_blocks`, `adoption_walk` and `global_anchors` carry what clause 3 adds, and N6-VB-05 follows clause 4. N9-D-01, N9-G-02, N9-G-03, the tier names of §4.1 and the genesis rule of §5.1 are unchanged._

_`eatp/08-algorithm-identifier.md` re-pinned `@v1.2` → `@v1.3` on 2026-12-24. **Reviewed against** v1.3, which accepts an implicit-v1 record at the start of a chain that has since moved to `alg_id` (D2a, §4.1 condition 3), and says how "previously" is judged in D2b and D2d. **Basis:** this spec cites D2a and D2d for which records count as legacy forms, the marker of §4.3.1 and the detection rule of §4.3.2. The forms, the marker and the rule are unchanged. The order of records that condition 3 now needs is shown by the chain that a `tiers` entry carries, or, for a tier that ended before the upgrade, by the records in `adoption_walk` and `global_anchors`._

_`eatp/00-suite-conformance.md` re-pinned `@v1.1.1` → `@v1.2` on 2026-12-24. **Reviewed against** v1.2, which restates N-suite-3 (§2.3) after D2a changed. **Basis:** this spec cites N-suite-5 (§2.4) and the pin-register rule (§3.4), which are unchanged._

_`eatp/07-conformance.md` re-pinned `@v0.8` → `@v0.9` on 2026-12-24. **Reviewed against** v0.9, which extends the Level-2 and Level-3 export bullets to match N9-X-03. **Basis:** this spec cites Level 3 by its heading, which is unchanged._

_`eatp/08-algorithm-identifier.md` re-pinned `@v1.3` → `@v1.4` on 2026-12-24. **Reviewed against** v1.4, which does not count a witness run by the Foundation for an adoption or first-v2 marker (D2c, §4.3). **Basis:** the marker shape of §4.3.1 and the detection rule of §4.3.2 are unchanged, and the bundle gains no member. A marker that rests only on a Foundation witness now counts as missing, so a receiver reports `implicit-v1-witness-failure` for it, as N6-VB-08 already has it do for a missing marker._

_`eatp/09-tiered-audit-dispatcher.md` re-pinned `@v1.5` → `@v1.6` on 2026-12-24. **Reviewed against** v1.6, which does not count a witness run by the Foundation as the external witness, and has a Complete dispatcher say who runs each witness (N9-G-06). **Basis:** every clause of N9-X-03, which N6-VB-03 applies in full, and N9-D-01, N9-G-02, N9-G-05 and N9-R-03 are unchanged. N9-G-03 is **changed** by reference to N9-G-06: a bundle offered at Complete carries the same proofs (N6-VB-05), and one from a Foundation witness no longer counts. The statement of who runs a witness goes with an export and is not a member of it, so the schema stands._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.6` → `@v0.7` on 2026-12-25. **Reviewed against** v0.7, which says how an anchor's signature is made and written (B-7(i)) and what `lineage_hash` covers (B-7(j)), and closes the signed members of Genesis, Delegation, Constraint Envelope and Capability Attestation records that carry its new format marker (LR-1 to LR-7). **Basis:** which markers and records B-0b requires in an export is unchanged. The canonical form of a reasoning trace (Section 6) and the two sentences N6-VB-07 quotes are unchanged; N6-VB-07 now names marked records as a second exception to them. N6-VB-08 attributes an old anchor through its `lineage_hash`. No earlier version said what that hash covers, so a producer needs the input its emitter published, and without it refuses, as the clause already requires._

_`eatp/07-conformance.md` re-pinned `@v0.9` → `@v0.10` on 2026-12-25. **Reviewed against** v0.10, which names SIG-1 to SIG-5 of `eatp/08`, and B-7(j) and the format marker of `eatp/02`, at Levels 1 and 2. **Basis:** this spec cites Level 3 by its heading, which is unchanged._

_`eatp/08-algorithm-identifier.md` re-pinned `@v1.4` → `@v1.5` on 2026-12-25. **Reviewed against** v1.5, which says what an Ed25519 signature covers, how it is checked and how it is written (§3.5, SIG-1 to SIG-5), adds three error codes and vectors V10 to V12, and has D2a read the date of a Genesis Record from `created`. **Basis:** this spec is **affected** where a bundle is signed, and N6-VB-09 is the re-validation. The marker shape of §4.3.1 is unchanged. The detection rule of §4.3.2 keeps its conditions, and now takes the date of a chain head as §4.1 reads it, which changes no field of a marker._

_`eatp/09-tiered-audit-dispatcher.md` re-pinned `@v1.6` → `@v1.7` on 2026-12-25. **Reviewed against** v1.7, which applies the signature rules of `eatp/08` §3.5 to receipts and global anchors (§3.2, §5.2), lets an export carry the lineage object (N9-X-01) and adds V13. **Basis:** clauses 1 to 9 of N9-X-03, which N6-VB-03 applies in full, and N9-D-01, N9-G-02, N9-G-03, N9-G-05 and N9-R-03 are unchanged. The receipts and global anchors a bundle carries are now signed in one stated form. A bundle carries the chain itself, so it does not need the optional lineage line of N9-X-01._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.7` → `@v0.8` on 2026-12-25. **Reviewed against** v0.8, which fixes the form in which a party proves that it holds a key (KP-1 to KP-6), has a delegator obtain that proof before it names a new key in a marked delegation (KP-5), lets `delegate_key` name the key of an agent that signs only such proofs, and says who may issue a Capability Attestation for an agent (LR-7, *Who may attest*). **Basis:** N6-VC-07 is **affected in substance**: its check 2 applies LR-7, which now says who may attest. v0.9 is the re-validation. LR-1, the member names of LR-2, LR-3 to LR-6, the markers of B-0b, the canonical form of a reasoning trace (Section 6) and the two sentences N6-VB-07 quotes are unchanged. LR-7 finds a key as before. An agent whose key a delegation names is a delegate under N6-VC-01 like any other. A possession proof is no record of a credential or a bundle._

_`eatp/07-conformance.md` re-pinned `@v0.10` → `@v0.11` on 2026-12-25. **Reviewed against** v0.11, which has Level 1 make and check possession proofs as `eatp/02` KP-1 to KP-5 state, and has Levels 1 and 2 apply *Who may attest* of its LR-7. **Basis:** this spec cites Level 3 by its heading, which is unchanged._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.8` → `@v0.9` on 2026-12-25. **Reviewed against** v0.9, which lists the profile of `caller_refusals` and the new versions of `eatp/06`, `pact/04` and `interoperability/02` in the table after B-0 and under *Profiles*. **Basis:** LR-1 to LR-7, B-7(j), which N6-VB-10 cites, the markers of B-0b, the canonical form of a reasoning trace (Section 6) and the two sentences N6-VB-07 quotes are unchanged. A bundle that holds a `caller_refusals` anchor carries it like any other anchor of its tier._

---

## Overview

EATP trust chains can be exported to and imported from industry-standard credential and token formats. This enables interoperability with existing identity, authorization, and compliance infrastructure without requiring counterparties to adopt EATP natively.

The code examples use the Python reference implementation, installed with `pip install "kailash[trust]"`. Its modules for the credential and token formats live under `kailash.trust.interop` and use Ed25519 primitives from `kailash.trust.signing.crypto` (PyNaCl).

**Reasoning trace hashing**: When reasoning traces are present, the `reasoning_trace_hash` is computed over the JCS (JSON Canonicalization Scheme, RFC 8785) canonical serialization as specified in [02-trust-lineage-chain.md@v0.9, Section 6](./02-trust-lineage-chain.md#section-6-reasoning-traces). Interoperability implementations must use the same canonical form when recomputing hashes for verification.

## Format Matrix

| Format                          | Module                 | Direction        | Use Case                          |
| ------------------------------- | ---------------------- | ---------------- | --------------------------------- |
| JWT (RFC 7519)                  | `kailash.trust.interop.jwt`     | Export/Import    | API authentication, bearer tokens |
| W3C Verifiable Credentials      | the format is defined below | Export/Import    | Cross-organization trust          |
| DID (Decentralized Identifiers) | `kailash.trust.interop.did`     | Generate/Resolve | Agent identity                    |
| UCAN v0.10.0                    | `kailash.trust.interop.ucan`    | Export/Import    | Decentralized delegation          |
| SD-JWT                          | `kailash.trust.interop.sd_jwt`  | Export/Verify    | Selective disclosure              |
| Biscuit                         | `kailash.trust.interop.biscuit` | Export/Import    | Attenuation tokens                |
| VerificationBundle              | the format is defined below | Export/Import    | Offline audit, compliance, archival |

## JWT (RFC 7519)

### What It Is

JSON Web Tokens are the standard bearer token format for web APIs. EATP uses JWTs to serialize trust chains, capability attestations, and delegation records into signed, portable tokens that existing API infrastructure can process.

### How EATP Maps to JWT

EATP uses standard IETF claims plus custom `eatp_*` claims:

| JWT Claim                                    | Source                                                                   |
| -------------------------------------------- | ------------------------------------------------------------------------ |
| `iss` (issuer)                               | `authority_id` from genesis record                                       |
| `sub` (subject)                              | `agent_id` from genesis record                                           |
| `iat` (issued at)                            | Current UTC timestamp                                                    |
| `exp` (expiration)                           | Earliest expiry across chain components                                  |
| `jti` (JWT ID)                               | UUID4 unique token identifier                                            |
| `eatp_version`                               | EATP protocol version (`0.1.0`)                                          |
| `eatp_type`                                  | Token type (`trust_chain`, `capability_attestation`, `delegation`)       |
| `eatp_chain`                                 | Serialized trust lineage chain data                                      |
| `eatp_chain.delegations[].reasoning_trace`   | Reasoning trace on delegation (if present and within disclosure scope)   |
| `eatp_chain.audit_anchors[].reasoning_trace` | Reasoning trace on audit anchor (if present and within disclosure scope) |

Reasoning traces with confidentiality `public` or `restricted` are included in the `eatp_chain` claim. Reasoning traces classified `confidential` or above are omitted from the JWT; only `reasoning_trace_hash` is included.

Signing algorithm: EdDSA (Ed25519).

### Code Example

```python
from kailash.trust.interop.jwt import export_chain_as_jwt, import_chain_from_jwt

# Export a trust chain as a signed JWT
token = export_chain_as_jwt(chain, signing_key, algorithm="EdDSA")

# Import and verify a JWT, recovering the trust chain
restored_chain = import_chain_from_jwt(token, verify_key, algorithm="EdDSA")

# Export individual records
from kailash.trust.interop.jwt import export_capability_as_jwt, export_delegation_as_jwt

cap_token = export_capability_as_jwt(attestation, signing_key)
del_token = export_delegation_as_jwt(delegation, signing_key)
```

### Functions

| Function                                                        | Description                         |
| --------------------------------------------------------------- | ----------------------------------- |
| `export_chain_as_jwt(chain, signing_key, algorithm)`            | Export full chain as signed JWT     |
| `import_chain_from_jwt(token, verify_key, algorithm)`           | Import and verify JWT, return chain |
| `export_capability_as_jwt(attestation, signing_key, algorithm)` | Export single capability as JWT     |
| `export_delegation_as_jwt(delegation, signing_key, algorithm)`  | Export single delegation as JWT     |

Requires PyJWT, which `kailash[trust]` installs.

## W3C Verifiable Credentials

### What It Is

A Verifiable Credential is the W3C form for a signed statement that a third party can check. EATP defines two types. An `EATPTrustChain` credential carries one path of authority, from a Genesis Record down to one party or agent. An `EATPCapabilityAttestation` credential carries one Capability Attestation. The rules below follow the W3C Recommendations of 15 May 2025 that § *References for this section* lists.

The credential carries the EATP records themselves, unchanged and with their own signatures. It does not restate their members under other names. So there is no second copy that could disagree with the record, and a receiver checks each record as `eatp/02` states. Around the records stand a few members that W3C software reads. A receiver checks that they agree with the records.

In this section `eatp/02` is `eatp/02-trust-lineage-chain.md@v0.9`, `eatp/08` is `eatp/08-algorithm-identifier.md@v1.5` and `eatp/13` is `eatp/13-origin-authentication.md@v1.2`.

### How EATP Maps to W3C VC

> **N6-VC-01 (the members of a credential)**: A credential has exactly the members of this table. All are REQUIRED, except as stated for `validUntil`. A receiver MUST reject any other member, a missing one, a duplicate name at any depth, or a value of another form.
>
> | Member | Type | Value | Source |
> | --- | --- | --- | --- |
> | `@context` | array | `["https://www.w3.org/ns/credentials/v2", "https://eatp.dev/ns/credentials/v2"]`, in this order and with nothing else | Fixed |
> | `id` | string | `urn:uuid:` and a UUID in lower case, new for each credential | The issuer |
> | `type` | array | `["VerifiableCredential", "EATPTrustChain"]` or `["VerifiableCredential", "EATPCapabilityAttestation"]` | Fixed |
> | `issuer` | string | The `did:eatp` identifier (N6-DID-01) of the party that signs the credential | Trust chain: `authority_id` of the Genesis Record, or the `delegate` of a delegation in the credential whose `delegate_key` is not `null`. Capability attestation: `issuer` of the attestation |
> | `validFrom` | string | N6-VC-04 | The records |
> | `validUntil` | string | N6-VC-04. Only where a record has an end | The records |
> | `credentialSubject` | object | Exactly `id` and the record member of the next table | The records |
> | `proof` | object | N6-VC-05. One object, not a list | The issuer |
>
> | Type | Record member | Value |
> | --- | --- | --- |
> | `EATPTrustChain` | `trustChain` | An object with exactly these four members, each always present. `genesis` is a Genesis Record. `delegations` is an array of Delegation Records in the order of the path, empty where the path ends at the authority. `constraint_envelope` is a Constraint Envelope, or `null`. `capability_attestations` is an array of Capability Attestations that all name the same agent, empty where there is none. `null` and an empty array say that the credential carries no such record, and not that none exists |
> | `EATPCapabilityAttestation` | `attestation` | One Capability Attestation |

> **N6-VC-02 (the records are carried unchanged)**: Each record is the JSON object that its issuer signed and published, with the same names and values, its `signature` and any other unsigned member that `eatp/02` LR-4 lists. The members of each kind, their types and whether they are required are those of `eatp/02` LR-2 and LR-3. No member is renamed, added or left out, except as the next paragraph states. The order of members does not matter.
>
> A credential is passed on, and its issuer cannot take a part back. So `reasoning_trace` is carried only where its `confidentiality` is `public`. At every other level, `restricted` and levels of a deployment's own included, the exporter MUST leave the member out. `reasoning_trace_hash` always stays, because the record's signature covers it, and `reasoning_signature` MAY stay. A participant who may see the trace receives it separately and compares its hash. A short or predictable trace can be guessed from its hash. `reasoning_trace` is the only name of a trace in a credential.
>
> `declared_origin` (`eatp/13` OA4) cannot be left out, because the record's signature fails without it. A record whose declared origin the reader may not see MUST NOT be exported in a credential.
>
> Every record carries the format marker of `eatp/02` LR-1. A record without it MUST NOT be exported in a credential, and a receiver MUST refuse a credential that carries one. The member list of such a record is open, and it does not name the key of a delegate. Its issuer can issue it again as a marked record, which can then be exported. The unmarked record itself stays valid inside EATP (LR-6).

> **N6-VC-03 (whom the credential is about)**: `credentialSubject.id` is the `did:eatp` identifier of the agent or party that the credential is about, and never the identifier or the hash of a record:
>
> - for a capability attestation, its `agent_id`;
> - for a trust chain with attestations, the `agent_id` that they all name; and
> - for a trust chain without them, the `delegate` of the last delegation, or the `authority_id` where there is no delegation.

> **N6-VC-04 (the period of validity)**: `validFrom` is the latest start and `validUntil` the earliest end among the carried records. `validUntil` is absent where no record has an end. Both are written exactly as in the record they come from.
>
> | Record | Start | End |
> | --- | --- | --- |
> | Genesis Record | `created` | none |
> | Delegation Record | `created` | none |
> | Constraint Envelope | `issued_at` | `expires_at` |
> | Capability Attestation | `valid_from` | `valid_until` |
> | Any of the last three with a temporal constraint | its `valid_from` | its `valid_until` |
>
> The temporal constraint is `temporal` in `constraints` or `dimensions`. An exporter MUST NOT issue a credential whose `validUntil` is not later than its `validFrom`. A credential is in force from `validFrom` until just before `validUntil`.

> **N6-VC-05 (the proof)**: `proof` has exactly these members:
>
> | Member | Value |
> | --- | --- |
> | `@context` | The value of `@context` in the credential |
> | `type` | `"DataIntegrityProof"` |
> | `cryptosuite` | `"eddsa-jcs-2022"` |
> | `created` | When the proof was made, in the form of `eatp/02` B-7(h) |
> | `verificationMethod` | The `issuer`, `#`, and the public key as a Multikey |
> | `proofPurpose` | `"assertionMethod"` |
> | `proofValue` | The 64 bytes of the signature, as `z` and their base58-btc form |
>
> It is made and checked as §§ 3.3.1 to 3.3.7 of the W3C cryptosuite specification state. In short, the *proof configuration* is `proof` without `proofValue`, but with `@context`. The message is 64 bytes: the SHA-256 of the JCS form of the proof configuration, followed by the SHA-256 of the JCS form of the credential without `proof`. The signature is Ed25519 over these 64 bytes, and points 1 to 4 of `eatp/08` SIG-2 apply to the check. `eatp/08` SIG-1 and SIG-3 do not reach this proof. They do reach the signatures of the records inside.
>
> A Multikey is `z` and the base58-btc form of the bytes `0xed 0x01` followed by the 32 bytes of the raw key.
>
> An issuer whose key is not Ed25519 cannot issue a credential under this section.
>
> **Whose key it is.** The key is the one that a record names for the issuer: `public_key` of the Genesis Record where the issuer is the authority, or `delegate_key` of the delegation on the path that made it a delegate (`eatp/02` LR-7). The issuer's DID document is built from that record, once the record is verified and rests on a Genesis Record that the verifier already trusts:
>
> ```json
> {"@context":["https://www.w3.org/ns/did/v1","https://w3id.org/security/multikey/v1"],"assertionMethod":["did:eatp:role:ops-06#z6Mkr47iN3rsEkDwVSGUp9CB4jTAWwYxBfp8K6poN5BJ6jup"],"id":"did:eatp:role:ops-06","verificationMethod":[{"controller":"did:eatp:role:ops-06","id":"did:eatp:role:ops-06#z6Mkr47iN3rsEkDwVSGUp9CB4jTAWwYxBfp8K6poN5BJ6jup","publicKeyMultibase":"z6Mkr47iN3rsEkDwVSGUp9CB4jTAWwYxBfp8K6poN5BJ6jup","type":"Multikey"}]}
> ```
>
> The verification method is then retrieved from it as § 3.3 of Controlled Identifiers states, for the relationship `assertionMethod`. A verifier MUST NOT take a document or key from the credential alone, or from a network address, in place of the one that the record gives.

> **N6-VC-06 (what an exporter checks first)**: A credential is a signed statement about existing records. Before it signs one, the issuer MUST find that § *Issuance Preconditions* of `eatp/02` holds for every record in it and for the path on which an attestation rests. A delegate that issues a trust chain credential names itself as `issuer`, and not the authority.

> **N6-VC-07 (what a receiver checks)**: A receiver MUST make every one of these checks, and MUST NOT rely on the credential where one fails, except as stated below for an attestation without its path. Where several checks fail, a receiver may report the code of any of them. `lineage-unchecked` for an attestation without its path, and `envelope-unknown`, are always reported where they apply.
>
> 1. *Form.* The credential has the form of N6-VC-01, N6-VC-02 and N6-VC-05. Otherwise: `credential-form-invalid`.
> 2. *Records.* Each record passes `eatp/02` LR-1 to LR-7, with the codes given there and in `eatp/08`. That includes *Who may attest* in LR-7, with `lineage-mismatch`. The path passes the checks of B-7(j), apart from those that concern an Audit Anchor. An envelope and each attestation refers to a record on that path, and an envelope may refer to one of the attestations. Where one of these fails: `lineage-mismatch`. A carried `reasoning_trace` matches `reasoning_trace_hash`, and `reasoning_signature`, where present with it, verifies. Otherwise: `reasoning-trace-mismatch`. The Genesis Record is one that the verifier already trusts. Otherwise: `lineage-unchecked`.
> 3. *Agreement.* `issuer`, `verificationMethod`, `credentialSubject.id`, `validFrom` and `validUntil` are exactly the strings that N6-VC-01 and N6-VC-03 to N6-VC-05 give for these records. Otherwise: `credential-mismatch`.
> 4. *Proof.* The proof verifies. Otherwise: `credential-proof-invalid`.
> 5. *Time and revocation.* The credential, and every record in it and on its path, is in force. Otherwise: `credential-not-in-force`. No record in it or on its path is revoked, judged by a source as fresh as condition (c) of § *Issuance Preconditions* requires. Otherwise: `credential-revoked`. A proof shows neither that a record is unrevoked nor that it was unrevoked when signed.
> 6. *Extent.* The receiver allows no more than every record in the credential and on its path allows (`eatp/03-operations.md@v0.6` § *Operation 2: DELEGATE*). Where it cannot tell whether a grant is within the one above it, it treats it as not within, and does not allow it. Passing checks 1 to 5 does not show that a grant is within the one above it.
>
>    The issuer may have left out an envelope that limits the agent, and a delegate may gain by doing so. A receiver MUST NOT take `null` as showing that no envelope applies, nor a carried envelope as showing that no tighter one does. Whether or not the credential carries one, the receiver MUST ask a source other than the credential's issuer before it allows an action, or report `envelope-unknown` and leave the decision to its own policy. That report is not a failed check. An attestation credential has no member for an envelope, so the same holds for every one.
>
> **A valid proof never replaces check 2, and grants nothing.** It shows that the holder of a key signed these bytes. The authority is in the records. That holds for whoever issues the credential, the authority included.
>
> A credential with one attestation does not carry the path that the attestation rests on. The receiver needs that path, for example from a trust chain credential given with it. `eatp/02` § *Issuance Preconditions* lets a relying party act on an attestation without it. Such a party uses a key that it already trusts for the issuer, and makes every check that does not need the path, among them that `issuer` is not `agent_id` (LR-7). It reports `lineage-unchecked`, and MUST NOT say that the lineage is verified.
>
> The credential does not show who presents it (`eatp/02` § *Honest Limitations*).

**What generic W3C software can do.** It can read the credential and check its proof if it is given the DID document of N6-VC-05. The `did:eatp` method has no public resolver. Such software does not check the records inside, so its result is check 4 only. It also accepts a credential at exactly `validUntil`, because W3C counts that second as valid. A receiver under N6-VC-04 refuses it then.

### The context document

**The second `@context` address is a name, not a place to download from.** Do not fetch it when you check a credential, whether or not a document is served there. This is the document that the address names. Software that processes JSON-LD MUST use a stored copy of it, and of the W3C context, `https://www.w3.org/ns/credentials/v2`. The SHA-256 of the W3C file is `59955ced6697d61e03f2b2556febe5308ab16842846f5b586d7f1f7adec92734`, which W3C also publishes.

```json
{
  "@context": {
    "@version": 1.1,
    "@protected": true,
    "EATPTrustChain": "https://eatp.dev/ns/credentials#EATPTrustChain",
    "EATPCapabilityAttestation": "https://eatp.dev/ns/credentials#EATPCapabilityAttestation",
    "trustChain": {
      "@id": "https://eatp.dev/ns/credentials#trustChain",
      "@type": "@json"
    },
    "attestation": {
      "@id": "https://eatp.dev/ns/credentials#attestation",
      "@type": "@json"
    }
  }
}
```

The file of the second address ends with one line break after the last brace. Its SHA-256 is `b41c77a80201774618cfd60c20b40445f8dd8e419265fc3ba4da9b3cbf71f715`. `@json` keeps the records as JSON through JSON-LD processing, so their signatures still verify afterwards.

### What an existing deployment has to do

No version before v0.8 listed the members of a credential, and the proof type that they named signs other bytes than the ones above. In this order:

1. Receivers accept credentials of this section, which the second `@context` address tells apart. They MUST NOT read an earlier credential, which has the address that ends in `/v1`, as one of these.
2. Issuers obtain marked records (`eatp/02` LR-1) for each path that they export, starting with the Genesis Record.
3. Issuers issue new credentials as this section states, and stop issuing the earlier ones.
4. Receivers then refuse the earlier ones. Until then, one is worth only what its issuer and receiver agreed on.

No EATP record changes, and no record signature is made again for an export.

**For v0.9.** Issuers look for attestations that an agent, or a party below it, issued for that agent (`eatp/02` LR-7). A party above the agent issues such an attestation instead, and the credential is issued again with it. Receivers then refuse the old credential. All other credentials of v0.8 stay valid, and the second `@context` address is the same.

### Credential vectors

*Test keys.* The seed of each key is the 32 ASCII characters shown, used as the Ed25519 private key of RFC 8032 §5.1.5. The seeds are public, so these keys protect nothing. An implementation MUST NOT trust them outside a test.

| Key | Seed | Public key (`eatp/08` SIG-3) | Multikey |
| --- | --- | --- | --- |
| authority | `EATP credential test key: author` | `RCmgIisWsqSP3uslAYUX/Fb8jrOG7Ytst9E5WVPgpMw=` | `z6Mkj3Lakd3rhZWZBEbAi1KAvF9t1gSqm4YipPzoNRxr35uu` |
| board | `EATP credential test key: board.` | `ba5/7XeKL/on7qLXbY1jD8jevThsrknZOFFMrU7fUv8=` | `z6MkmqQp75rPT2HvecQE9MB36QNpxvGS3xMrJwQVoFJgHJaJ` |
| ops | `EATP credential test key: ops...` | `rF52y1blJEk4V1jbnvRmvv1LUCkfcBtCKa7vtxPW6nc=` | `z6Mkr47iN3rsEkDwVSGUp9CB4jTAWwYxBfp8K6poN5BJ6jup` |
| agent | `EATP credential test key: agent.` | `9Pr6o/UmDE2abdksSlk9Z+oYXhVzJbvjxlqrhe4ti+Q=` | `z6MkvwZVRcBkMnayqz4ty9qdnj16sykuXUzCXPdA7YXscKw9` |

Both credentials MUST pass checks 1 to 5 of N6-VC-07 at 2027-02-01T00:00:00Z in an implementation, where it trusts the Genesis Record of the first and holds its path for the second. The first MUST also pass them where "board" or "ops" issues and signs it under its own name. Each is printed in its JCS form.

Trust chain credential, signed with "authority":

```json
{"@context":["https://www.w3.org/ns/credentials/v2","https://eatp.dev/ns/credentials/v2"],"credentialSubject":{"id":"did:eatp:agent:payments-07","trustChain":{"capability_attestations":[{"agent_id":"agent:payments-07","alg_id":"eatp-v1","capabilities":["payments.transfer"],"chain_ref":"sha256:69455adbcf9a1cb50b693efa928ccab0015007da2f3c3bbd4a73bad8a2f2d9be","constraints":{"financial":{"currency":"SGD","max_transaction_amount":15000}},"issuer":"role:ops-06","record_format":"eatp-lineage-1","signature":"er9mVMDz7NQlWs2skEtQuTQXE54SiyM2Tq4BqSeMeRSBbtGZSfMXqYvgX6M7WpZQMrjs7/WuzJK1yIvti8hSBA==","type":"capability_attestation","valid_from":"2027-01-04T00:00:00Z","valid_until":"2027-04-01T00:00:00Z"}],"constraint_envelope":null,"delegations":[{"alg_id":"eatp-v1","chain_ref":"sha256:bbfdea7d027ac35445b090e0dc162f4632ff384710502df12dcec77946e91002","constraints":{"financial":{"currency":"SGD","max_transaction_amount":50000}},"created":"2027-01-02T00:00:00Z","delegate":"role:board-06","delegate_key":{"alg_id":"eatp-v1","public_key":"ba5/7XeKL/on7qLXbY1jD8jevThsrknZOFFMrU7fUv8="},"delegation_depth":0,"delegator":"authority:example-06","dimension_scope":null,"reasoning_signature":"qrBpIXitYNUxuONg/As4IVzzmiHCpcsFoDGBXVy2agCawAtOG7MfbLdgumU19S3hFM+F1a24k6PLRjUU+yErAw==","reasoning_trace":{"confidentiality":"public","decision":"Delegate payments to the board role","rationale":"The policy names this role.","timestamp":"2027-01-02T00:00:00Z"},"reasoning_trace_hash":"sha256:41f3d4e9d2c5ca9fc3a669cf8584bdaf0a28ab1f8f80d11602b1b6081da86918","record_format":"eatp-lineage-1","scope":["payments.read","payments.transfer"],"signature":"r8LJqoAuvDszIba9yROJml0ZKSJGu88f+gRKessvgYsJ9acedIzXqD6PMpD1vBwa9pA7681LWQud0aQAefNJDA==","type":"delegation_record"},{"alg_id":"eatp-v1","chain_ref":"sha256:616c9e3a83ea829db004a75b7c110d69014104b099c68080bca85fa00fe3d510","constraints":{"financial":{"currency":"SGD","max_transaction_amount":15000},"temporal":{"valid_until":"2027-07-01T00:00:00Z"}},"created":"2027-01-03T00:00:00Z","delegate":"role:ops-06","delegate_key":{"alg_id":"eatp-v1","public_key":"rF52y1blJEk4V1jbnvRmvv1LUCkfcBtCKa7vtxPW6nc="},"delegation_depth":1,"delegator":"role:board-06","dimension_scope":["financial","temporal"],"reasoning_signature":"+EeIWjPzCFS4bP6tNdyqHwMjU9KwTC/BTnpUbvwxXdmamKkIgCb0jRry1FXrKxZQEtQ4S2xL7uC6JEl49kY+BQ==","reasoning_trace_hash":"sha256:a7291e5c624cb24790154f39e24307fd61f0a89da03829579cd1715b17d655e2","record_format":"eatp-lineage-1","scope":["payments.transfer"],"signature":"zK3H7U6qub+DGq7IjUuLu2jaPgb6mv3xglAotCmbKMXuzKv9NmsPq8skgn6amJiva7utxNnwBnkwf47ldZwUCQ==","type":"delegation_record"}],"genesis":{"alg_id":"eatp-v1","authority_id":"authority:example-06","created":"2027-01-01T00:00:00Z","policy_uri":"https://example.org/agent-policy/v1","public_key":"RCmgIisWsqSP3uslAYUX/Fb8jrOG7Ytst9E5WVPgpMw=","record_format":"eatp-lineage-1","signature":"mkXtiCPEvPA+I84CYZv1pRWvn9KvDxYuj+3myacM88QjtBOHjaUxylj1IzfPvdeKeGpDWv2UlsFCwokma1HqBA==","type":"genesis_record"}}},"id":"urn:uuid:5d0c8b52-3f1e-4f0a-9b7e-0c2f5a7d1e01","issuer":"did:eatp:authority:example-06","proof":{"@context":["https://www.w3.org/ns/credentials/v2","https://eatp.dev/ns/credentials/v2"],"created":"2027-01-05T00:00:00Z","cryptosuite":"eddsa-jcs-2022","proofPurpose":"assertionMethod","proofValue":"z4eJQu3BwvdiC2uKupz6ms1jbAWXvijt2ivFy5AN8owrxCi6cEYWFgtA2p4F4qL3nb2xxTjWfZ9cwGW7b1KPBuWcB","type":"DataIntegrityProof","verificationMethod":"did:eatp:authority:example-06#z6Mkj3Lakd3rhZWZBEbAi1KAvF9t1gSqm4YipPzoNRxr35uu"},"type":["VerifiableCredential","EATPTrustChain"],"validFrom":"2027-01-04T00:00:00Z","validUntil":"2027-04-01T00:00:00Z"}
```

Its proof configuration, in canonical form:

```json
{"@context":["https://www.w3.org/ns/credentials/v2","https://eatp.dev/ns/credentials/v2"],"created":"2027-01-05T00:00:00Z","cryptosuite":"eddsa-jcs-2022","proofPurpose":"assertionMethod","type":"DataIntegrityProof","verificationMethod":"did:eatp:authority:example-06#z6Mkj3Lakd3rhZWZBEbAi1KAvF9t1gSqm4YipPzoNRxr35uu"}
```

Capability credential, signed with "ops":

```json
{"@context":["https://www.w3.org/ns/credentials/v2","https://eatp.dev/ns/credentials/v2"],"credentialSubject":{"attestation":{"agent_id":"agent:payments-07","alg_id":"eatp-v1","capabilities":["payments.transfer"],"chain_ref":"sha256:69455adbcf9a1cb50b693efa928ccab0015007da2f3c3bbd4a73bad8a2f2d9be","constraints":{"financial":{"currency":"SGD","max_transaction_amount":15000}},"issuer":"role:ops-06","record_format":"eatp-lineage-1","signature":"er9mVMDz7NQlWs2skEtQuTQXE54SiyM2Tq4BqSeMeRSBbtGZSfMXqYvgX6M7WpZQMrjs7/WuzJK1yIvti8hSBA==","type":"capability_attestation","valid_from":"2027-01-04T00:00:00Z","valid_until":"2027-04-01T00:00:00Z"},"id":"did:eatp:agent:payments-07"},"id":"urn:uuid:5d0c8b52-3f1e-4f0a-9b7e-0c2f5a7d1e02","issuer":"did:eatp:role:ops-06","proof":{"@context":["https://www.w3.org/ns/credentials/v2","https://eatp.dev/ns/credentials/v2"],"created":"2027-01-05T00:00:00Z","cryptosuite":"eddsa-jcs-2022","proofPurpose":"assertionMethod","proofValue":"zEDbcdeLBmJnn49TGhfwdXqEKZpehn5Nn5dL3No2d8cHjo1t9FKqrQ7s1w8VNqNdHFRerZe71LXzJzzvH7myrM1P","type":"DataIntegrityProof","verificationMethod":"did:eatp:role:ops-06#z6Mkr47iN3rsEkDwVSGUp9CB4jTAWwYxBfp8K6poN5BJ6jup"},"type":["VerifiableCredential","EATPCapabilityAttestation"],"validFrom":"2027-01-04T00:00:00Z","validUntil":"2027-04-01T00:00:00Z"}
```

Its proof configuration, in canonical form:

```json
{"@context":["https://www.w3.org/ns/credentials/v2","https://eatp.dev/ns/credentials/v2"],"created":"2027-01-05T00:00:00Z","cryptosuite":"eddsa-jcs-2022","proofPurpose":"assertionMethod","type":"DataIntegrityProof","verificationMethod":"did:eatp:role:ops-06#z6Mkr47iN3rsEkDwVSGUp9CB4jTAWwYxBfp8K6poN5BJ6jup"}
```

The message of each proof is the two hashes, joined in the order of this table:

| Credential | Bytes of the configuration | Its SHA-256 | Bytes of the credential without `proof` | Its SHA-256 |
| --- | --- | --- | --- | --- |
| Trust chain | 317 | `33378e903a82f912b0e3a10b8b5c6c7f0e8b6a755114192bc6a49dd99e5cb366` | 3232 | `b6756bfff1c47701ea0296f36145684d6ac3d12402c18a94f6e0d8933bee08bc` |
| Capability attestation | 308 | `6969bf4986a5f859536493d288bd2d16007b980a2be586ebd93ee1f9a31da38b` | 893 | `e02db04470d74767741e7e21f11a8e9c47350b9daff0e526e53d1423f9d68fa0` |

| Credential | Key | Signature, in hexadecimal |
| --- | --- | --- |
| Trust chain | authority | `b6379f8823a32ea225d7274f954c2e5917c74b437246f282ffc745174435d26ebbb054fa9a4c33a47a4b2c62d4d10e64cfd0da220529847cd2f7196df1b5ce0c` |
| Capability attestation | ops | `0b65e34e42f31c180c3dd25e1f1f91913ad4d0d8352ee4bd03696b2c3083b512a413437de067092c3a7249290df886c4c32d142de07f132522067a62249f440e` |

The second delegation had a `restricted` trace, which is left out. Its hash and its signature stay. The trace itself is printed here only so that both can be checked:

```json
{"confidentiality":"restricted","decision":"Limit operations to SGD 15 000","rationale":"Larger payments need two people.","timestamp":"2027-01-03T00:00:00Z"}
```

*Cases that a receiver MUST refuse, or limit where the table says so.* The time is 2027-02-01T00:00:00Z unless stated. Each starts from a credential above. "Signed again" means that the issuer's own key made a new proof over the changed credential. A case passes with any code that applies.

| ID | Case | Expected |
| --- | --- | --- |
| **N06-CRED-01** | A value in a record is changed, signed again or not | `signature-invalid`, for the record |
| **N06-CRED-02** | `id` of the credential, or `created` of the proof, is changed | `credential-proof-invalid` |
| **N06-CRED-03** | `credentialSubject.id` names another agent, or is a record's hash as `urn:sha256:…`, signed again | `credential-mismatch` |
| **N06-CRED-04** | "board" signs the trust chain credential, and `verificationMethod` names its key, but `issuer` is the authority. Or the `issuer` is a party that is not on the path, such as the agent | `credential-mismatch` |
| **N06-CRED-05** | "board" makes the proof, which still names the key of the authority | `credential-proof-invalid` |
| **N06-CRED-06** | `validUntil` is a day later or left out, or `validFrom` is a day earlier, signed again | `credential-mismatch` |
| **N06-CRED-07** | The time is 2027-01-03T23:59:59Z or 2027-04-01T00:00:00Z | `credential-not-in-force` |
| **N06-CRED-08** | A third address is added to `@context` of the credential only. The W3C procedure alone accepts this | `credential-form-invalid` |
| **N06-CRED-09** | The two addresses are in the other order, the second ends in `/v1`, or a member such as `name` is added, signed again | `credential-form-invalid` |
| **N06-CRED-10** | The proof has the type `Ed25519Signature2020`, the suite `eddsa-rdfc-2022`, no `@context`, or its value in base64, signed again | `credential-form-invalid` |
| **N06-CRED-11** | The two hashes are joined in the other order, or the JCS form of the credential is signed directly | `credential-proof-invalid` |
| **N06-CRED-12** | The attestation has no `record_format`. Its issuer signed it so, and the credential is signed again | `credential-form-invalid` |
| **N06-CRED-13** | The attestation has `agentId` in place of `agent_id`, or both, signed again | `record-members-invalid` |
| **N06-CRED-14** | A delegation is left out, or the two are in the other order, signed again | `lineage-mismatch` |
| **N06-CRED-15** | A stranger makes a whole chain of the same names with keys of their own, and a proof to match | `lineage-unchecked` |
| **N06-CRED-16** | The attestation credential is given without its path | `lineage-unchecked`. Not refused where the receiver already trusts the issuer's key |
| **N06-CRED-17** | A member name appears twice, in the credential or in a record | `credential-form-invalid` |
| **N06-CRED-18** | A record in the credential or on its path is revoked | `credential-revoked`, although every signature verifies |
| **N06-CRED-19** | The authority adds a `reasoning_trace` with other text to the second delegation, and signs the credential again, with the values below | `reasoning-trace-mismatch`, also where `reasoning_signature` is left out |
| **N06-CRED-20** | The attestation credential is sound, but the second delegation ended at 2027-01-20T00:00:00Z. The later records were issued again under it | `credential-not-in-force` |
| **N06-CRED-21** | "ops" attests a `max_transaction_amount` of 1000000000 | Checks 1 to 5 pass. A payment above 15000 is not allowed (check 6) |
| **N06-CRED-22** | "ops" attests the capability `*` | Checks 1 to 5 pass. No payment is allowed, because the receiver cannot tell that `*` is within `payments.transfer` (check 6) |
| **N06-CRED-23** | "board" issued an envelope that limits the agent to 10. "ops" issues the trust chain credential with `constraint_envelope` as `null` or with an older envelope that allows more, or the attestation credential, and the receiver asks no other source | Checks 1 to 5 pass; `envelope-unknown` (check 6) |
| **N06-CRED-24** | "ops" delegates to `agent:payments-07` with a key. That agent attests itself under this delegation and issues the attestation credential, with the values below | `lineage-mismatch`, also without the path |

The trace that N06-CRED-19 adds, and the `proofValue` that the authority's key gives over the changed credential:

```json
{"confidentiality":"public","decision":"Operations have no limit","rationale":"The board trusts this role.","timestamp":"2027-01-03T00:00:00Z"}
```

`z5L9CkrvfQGKD89pRD3jaJm49eAgWRcc1jrZFRK91Nfk1WcMyKaTz3q3toiC3LbA1Mm2qrjVe6NQFmPEoUkFumPSk`

The delegation and the attestation of N06-CRED-24, with their signatures:

```json
{"alg_id":"eatp-v1","chain_ref":"sha256:69455adbcf9a1cb50b693efa928ccab0015007da2f3c3bbd4a73bad8a2f2d9be","constraints":{"financial":{"currency":"SGD","max_transaction_amount":15000},"temporal":{"valid_until":"2027-07-01T00:00:00Z"}},"created":"2027-01-04T00:00:00Z","delegate":"agent:payments-07","delegate_key":{"alg_id":"eatp-v1","public_key":"9Pr6o/UmDE2abdksSlk9Z+oYXhVzJbvjxlqrhe4ti+Q="},"delegation_depth":2,"delegator":"role:ops-06","dimension_scope":["financial","temporal"],"reasoning_trace_hash":null,"record_format":"eatp-lineage-1","scope":["payments.transfer"],"signature":"iLtpuIwfScML0zyF7LXFB1HOBNI0CYyuEM6USWYvoAVRYdPWu3wdH/cqfj5VG2dXdQMqH7pLmS0R1vtn5ENVAw==","type":"delegation_record"}
```

```json
{"agent_id":"agent:payments-07","alg_id":"eatp-v1","capabilities":["payments.transfer"],"chain_ref":"sha256:7856b7374477900cfcf60f021714ece98774acc30279eb610b842ee00e2fece6","constraints":{"financial":{"currency":"SGD","max_transaction_amount":15000}},"issuer":"agent:payments-07","record_format":"eatp-lineage-1","signature":"0Vn+laYI5luqy19hyFYQK5jnEzo/73OPYe0JrTv3/SlITgdhpryAa4MCKwchQPOVq1AjkKT/93qWQ4uLewn5Bg==","type":"capability_attestation","valid_from":"2027-01-04T00:00:00Z","valid_until":"2027-04-01T00:00:00Z"}
```

Its credential is the second one above with this attestation, the `issuer` `did:eatp:agent:payments-07` and the `verificationMethod` of the key "agent". The `proofValue` is:

`z5pFBRj8UzgfnMJ7LSivuwMvwxAHd55JuNbh3i4F1TfHS6eaaee9ChoCsppuHdWk2WbVHJjXPz3Kwy993vY18Lysj`

Every signature in it verifies.

An exporter MUST refuse to issue a credential with an unmarked record, and one with a `restricted` trace in it. A receiver refuses both with `credential-form-invalid`.

### References for this section

- W3C, [Verifiable Credentials Data Model v2.0](https://www.w3.org/TR/2025/REC-vc-data-model-2.0-20250515/), Recommendation, 15 May 2025: §4.4 (identifiers) and §4.9 (validity period).
- W3C, [Verifiable Credential Data Integrity 1.0](https://www.w3.org/TR/2025/REC-vc-data-integrity-20250515/), Recommendation, 15 May 2025: §2.1 (proofs), §2.4.1 (validating contexts) and §4.4 (verify proof).
- W3C, [Data Integrity EdDSA Cryptosuites v1.0](https://www.w3.org/TR/2025/REC-vc-di-eddsa-20250515/), Recommendation, 15 May 2025: §3.3 (`eddsa-jcs-2022`).
- W3C, [Controlled Identifiers v1.0](https://www.w3.org/TR/2025/REC-cid-1.0-20250515/), Recommendation, 15 May 2025: §3.3 (retrieving a verification method) and its sections on Multibase and Multikey.
- W3C, [Decentralized Identifiers v1.0](https://www.w3.org/TR/2022/REC-did-core-20220719/), Recommendation, 19 July 2022: §3.1 (syntax).

## DID (Decentralized Identifiers)

### What It Is

Decentralized Identifiers (DIDs) are a W3C standard for self-sovereign identity. EATP defines the `did:eatp` method for agent and authority identity, and supports `did:key` for cross-system compatibility.

### How EATP Maps to DID

EATP supports two DID methods:

**`did:eatp`**: EATP-native identity, derived directly from agent or authority identifiers.

```
did:eatp:<agent_id>     e.g., did:eatp:agent-001
did:eatp:<authority_id> e.g., did:eatp:org-acme
```

**`did:key`**: Standards-compliant key-based identity using Ed25519 multicodec (0xed01) + multibase (base58btc / z-prefix) encoding per the did:key specification.

```
did:key:z6Mk...         (derived from Ed25519 public key)
```

> **N6-DID-01 (an identifier in a `did:eatp`)**: DID syntax allows letters, digits, `.`, `-`, `_`, `:` and percent-encoded bytes, and does not allow a `:` at the end. The DID of an EATP identifier is therefore `did:eatp:` followed by its UTF-8 bytes, where:
>
> - an ASCII letter or digit, `.`, `-`, `_` and `:` stand as they are, except a `:` that is the last character; and
> - every other byte, that last `:` and `%` included, is written as `%` and two hexadecimal digits in upper case.
>
> Each identifier has exactly one such form, and the form gives the identifier back. A verifier computes the DID from the identifier in the record and compares the two as exact bytes. It MUST NOT decode, normalize or change case to make them match. The empty identifier has no DID. A `:` separates nothing: it is part of the name.
>
> | Identifier | DID |
> | --- | --- |
> | `org-acme` | `did:eatp:org-acme` |
> | `agent:payments-07` | `did:eatp:agent:payments-07` |
> | `team/ops 1` | `did:eatp:team%2Fops%201` |
> | `café` (`é` as U+00E9) | `did:eatp:caf%C3%A9` |
> | `50%25` | `did:eatp:50%2525` |
> | `agent:` | `did:eatp:agent%3A` |

A `did:eatp` is registered nowhere. Two chains may use the same identifier for different parties, so a DID names a party only together with the Genesis Record that the verifier trusts (`eatp/02` LR-7).

DID documents follow W3C DID Core. A key that verifies a credential is given in them as a `Multikey` (N6-VC-05). The older `Ed25519VerificationKey2020` does not serve for that proof.

### Code Example

```python
from kailash.trust.interop.did import (
    generate_did,
    generate_did_key,
    create_did_document,
    did_from_authority,
    did_document_to_dict,
)
from kailash.trust.signing.crypto import generate_keypair

# Generate EATP-native DID
did = generate_did("agent-001")
# -> "did:eatp:agent-001"

# Generate did:key from public key
_, pub_key = generate_keypair()
did_key = generate_did_key(pub_key)
# -> "did:key:z6Mk..."

# Create a DID document
doc = create_did_document("agent-001", pub_key, authority_id="org-acme")
doc_dict = did_document_to_dict(doc)

# Generate DID from authority
did = did_from_authority(authority)
# -> "did:eatp:org-acme"
```

### Functions

| Function                                                  | Description                                        |
| --------------------------------------------------------- | -------------------------------------------------- |
| `generate_did(agent_id)`                                  | Generate `did:eatp:<agent_id>`                     |
| `generate_did_key(public_key)`                            | Generate `did:key:z6Mk...` from Ed25519 public key |
| `create_did_document(agent_id, public_key, authority_id)` | Create W3C DID Core document                       |
| `did_from_authority(authority)`                           | Generate DID from `OrganizationalAuthority`        |
| `resolve_did(did, registry)`                              | Resolve DID to document via registry lookup        |
| `did_document_to_dict(doc)`                               | Serialize DID document to JSON-LD dict             |
| `did_document_from_dict(data)`                            | Deserialize dict to DID document                   |

No additional dependencies.

## UCAN v0.10.0

### What It Is

UCAN (User Controlled Authorization Networks) is a decentralized authorization protocol that enables delegation without a central authority. EATP delegation records can be expressed as UCAN tokens for interoperability with decentralized systems.

### How EATP Maps to UCAN

| UCAN Claim           | EATP Mapping                                                                                                           |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `iss` (issuer)       | `did:eatp:<delegator_id>`, written as N6-DID-01 states                                                                 |
| `aud` (audience)     | `did:eatp:<delegatee_id>`, written as N6-DID-01 states                                                                 |
| `att` (attenuations) | Capabilities as `{with: "eatp:task:<task_id>", can: "eatp/<capability>"}`                                              |
| `exp` (expiration)   | Delegation `expires_at` as POSIX timestamp                                                                             |
| `nnc` (nonce)        | Cryptographic nonce for replay protection                                                                              |
| `prf` (proofs)       | Empty (root UCAN -- no parent proofs)                                                                                  |
| `fct` (facts)        | EATP metadata: delegation ID, task, constraints, chain info, reasoning trace (if present and `public` or `restricted`) |

Token format: `base64url(header).base64url(payload).base64url(signature)` with EdDSA signing.

### Code Example

```python
from kailash.trust.interop.ucan import to_ucan, from_ucan
from kailash.trust.signing.crypto import generate_keypair

private_key, public_key = generate_keypair()

# Export delegation as UCAN token
token = to_ucan(delegation, private_key)

# Import and verify UCAN token (full verification: structure, signature, expiry)
restored_delegation = from_ucan(token, public_key)

# With explicit DIDs
token = to_ucan(
    delegation,
    private_key,
    delegator_did="did:key:z6Mk...",
    delegatee_did="did:key:z6Mk...",
)
```

### Functions

| Function                                                         | Description                                      |
| ---------------------------------------------------------------- | ------------------------------------------------ |
| `to_ucan(delegation, signing_key, delegator_did, delegatee_did)` | Export delegation as UCAN v0.10.0 token          |
| `from_ucan(token, public_key)`                                   | Import and verify UCAN, return delegation record |

UCAN import performs five verification steps: structure validation, header validation, Ed25519 signature verification, expiration checking, and EATP fact extraction.

Requires PyNaCl.

## SD-JWT (Selective Disclosure)

### What It Is

SD-JWT (Selective Disclosure for JWTs, IETF draft-ietf-oauth-selective-disclosure-jwt) allows holders to present only a subset of claims to verifiers while maintaining cryptographic integrity. An agent can prove it has a certain capability without revealing all other chain details.

### How EATP Maps to SD-JWT

The SD-JWT contains:

- **JWT payload**: An `_sd` array of SHA-256 hashes (one per selectively disclosable claim) plus any always-visible claims.
- **Disclosures**: Base64url-encoded JSON arrays `[salt, claim_name, claim_value]` appended to the JWT with tilde separators.
- **Combined format**: `<JWT>~<disc1>~<disc2>~...~`

For trust chains, top-level keys (`genesis`, `capabilities`, `delegations`, `constraint_envelope`, `chain_hash`) are selectively disclosable. For capability attestations, individual fields (`capability`, `scope`, `constraints`, etc.) are selectively disclosable.

**Reasoning trace disclosure**: When a reasoning trace is present on a delegation or audit anchor, the confidentiality level drives SD-JWT disclosure behavior:

| Confidentiality | SD-JWT Behavior                                                                            |
| --------------- | ------------------------------------------------------------------------------------------ |
| `public`        | Reasoning trace included as always-disclosed claim                                         |
| `restricted`    | Reasoning trace included as selectively disclosable claim; disclosed to chain participants |
| `confidential`  | Reasoning trace hashed only (`_sd` array); disclosure withheld by default                  |
| `secret`        | Only `reasoning_trace_hash` included; content never serialized in SD-JWT                   |
| `top_secret`    | Only `reasoning_trace_hash` included; content never leaves issuer                          |

The `reasoning_trace_hash` is always included as an always-visible claim regardless of confidentiality level, providing proof that reasoning was captured without revealing content.

### Code Example

```python
from kailash.trust.interop.sd_jwt import (
    create_sd_jwt,
    verify_sd_jwt,
    export_chain_as_sd_jwt,
    export_capability_as_sd_jwt,
)

# Generic SD-JWT with selective disclosure
token = create_sd_jwt(
    claims={"name": "agent-001", "role": "analyst", "clearance": "secret"},
    signing_key=private_key,
    disclosed_claims=["name", "role"],  # Included in token
    always_visible=["name"],            # Always in JWT payload
)
# "clearance" is hashed but its disclosure is not included -- verifier cannot see it

# Verify and extract disclosed claims
result = verify_sd_jwt(token, public_key)
# {"name": "agent-001", "role": "analyst"}

# Export trust chain with selective disclosure
chain_token = export_chain_as_sd_jwt(
    chain,
    signing_key=private_key,
    disclosed_claims=["genesis", "capabilities"],
)

# Export capability with selective disclosure
cap_token = export_capability_as_sd_jwt(
    attestation,
    signing_key=private_key,
    disclosed_claims=["capability", "scope"],
)
```

### Functions

| Function                                                                  | Description                                 |
| ------------------------------------------------------------------------- | ------------------------------------------- |
| `create_sd_jwt(claims, signing_key, disclosed_claims, always_visible)`    | Create SD-JWT from arbitrary claims         |
| `verify_sd_jwt(token, public_key)`                                        | Verify SD-JWT and return disclosed claims   |
| `export_chain_as_sd_jwt(chain, signing_key, disclosed_claims)`            | Export chain with selective disclosure      |
| `export_capability_as_sd_jwt(attestation, signing_key, disclosed_claims)` | Export capability with selective disclosure |

Requires PyNaCl.

## Biscuit / Macaroon Tokens

### What It Is

Biscuit is an authorization token format that supports _attenuation_: anyone holding a token can add restrictions without needing the original signing key. EATP implements a Biscuit-inspired binary token format for constraint envelopes, enabling delegation-style constraint tightening at the token level.

### How EATP Maps to Biscuit

The EATP Biscuit format uses a binary layout:

| Segment            | Contents                                                                                                                                               |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Authority block    | Constraint envelope facts (envelope ID, agent ID, constraint hash, active constraints, reasoning trace summary as string fact if present and `public`) |
| Attenuation blocks | Additional constraints added by downstream holders                                                                                                     |
| Signature chain    | Ed25519 signatures -- authority signs the block, each attenuator signs `previous_signature + new_block`                                                |

This signature chaining means any tampering with the authority block or any attenuation block invalidates all downstream signatures.

### Code Example

```python
from kailash.trust.interop.biscuit import to_biscuit, from_biscuit, attenuate, verify_biscuit
from kailash.trust.signing.crypto import generate_keypair

authority_key, authority_pub = generate_keypair()

# Export constraint envelope as Biscuit token
token = to_biscuit(envelope, authority_key)

# Add restrictions without the authority key
attenuator_key, _ = generate_keypair()
restricted_token = attenuate(token, ["read_only", "no_pii_access"], attenuator_key)

# Verify full signature chain
is_valid = verify_biscuit(restricted_token, authority_pub)

# Import back to ConstraintEnvelope
restored_envelope = from_biscuit(restricted_token, authority_pub)
```

### Functions

| Function                                                   | Description                                |
| ---------------------------------------------------------- | ------------------------------------------ |
| `to_biscuit(envelope, signing_key)`                        | Export constraint envelope as binary token |
| `from_biscuit(token, public_key)`                          | Import and verify token, return envelope   |
| `attenuate(token, additional_constraints, attenuator_key)` | Add restrictions to token                  |
| `verify_biscuit(token, public_key)`                        | Verify integrity of token signature chain  |

Requires PyNaCl.

## Regulatory Framework Mapping

### EU AI Act

The EU AI Act (Regulation 2024/1689) establishes requirements for high-risk AI systems. EATP maps to these requirements as follows:

| EU AI Act Requirement             | EATP Mechanism                                                                                                     |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Art. 9: Risk management           | Trust scoring (5-factor, 0--100) with grade-based thresholds                                                       |
| Art. 11: Technical documentation  | Trust lineage chain provides complete provenance record; reasoning traces document "description of logic involved" |
| Art. 12: Record-keeping           | AUDIT operation produces immutable, hash-linked audit trail                                                        |
| Art. 13: Transparency             | Chain verification: every action traceable to human authority                                                      |
| Art. 14: Human oversight          | Trust postures enforce graduated human-in-the-loop levels                                                          |
| Art. 15: Accuracy and robustness  | Constraint envelopes bound agent behavior; cryptographic integrity                                                 |
| Art. 26: Obligations of deployers | ESTABLISH operation records who authorized each agent                                                              |

### NIST AI Risk Management Framework

| NIST AI RMF Function | EATP Mechanism                                                                           |
| -------------------- | ---------------------------------------------------------------------------------------- |
| Govern (GV)          | Genesis records establish organizational authority; postures define oversight levels     |
| Map (MP)             | Capability attestations declare agent scope; constraint dimensions bound behavior        |
| Measure (MS)         | Trust scoring provides quantitative risk assessment; shadow enforcement collects metrics |
| Manage (MG)          | StrictEnforcer blocks unauthorized actions; AUDIT provides compliance evidence           |

### OWASP Agentic Top 10

| OWASP Agentic Risk         | EATP Coverage                                                                                                                |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Excessive agency           | Constraint envelopes (5 dimensions) bound what agents can do                                                                 |
| Privilege escalation       | Monotonic constraint tightening -- delegations can only narrow, never widen                                                  |
| Uncontrolled delegation    | Delegation chain tracking with depth limits and chain hash verification                                                      |
| Lack of accountability     | Full audit trail: every action hashed and linked to trust chain                                                              |
| Insufficient authorization | VERIFY operation checks capabilities, constraints, and posture before every action                                           |
| Opaque decision-making     | Trust lineage chain provides cryptographic provenance from authority to action; reasoning traces document decision rationale |

## VerificationBundle

### What It Is

A VerificationBundle is a self-contained export format that packages everything needed to independently verify an EATP trust chain — and the audit chains that record its use — without access to the original trust store. While JWT, W3C VC, UCAN, and other formats serialize individual chain elements or the chain as a whole, a VerificationBundle includes the trust chain, its Audit Anchors partitioned by dispatcher tier, the global anchors committing those tiers, and verification metadata in a single portable document.

**"Self-contained" has a defined meaning here and is not a statement of intent.** For the audit material it is `eatp/09-tiered-audit-dispatcher.md@v1.7` **N9-X-03** (export self-containment), which this format satisfies through N6-VB-03 below. For the trust chain it is the ability to verify every signature and hash link from the Genesis Record forward without contacting the issuer.

VerificationBundles are complementary to the individual credential formats above. They do not replace JWT or W3C VC exports --- they serve a different purpose: enabling offline or cross-system verification where the verifier has no access to the issuer's trust store.

### Use Cases

- **Cross-organizational audit**: Organization A exports a VerificationBundle for Organization B's compliance team to verify without connecting to A's infrastructure.
- **Regulatory submission**: Submitting a self-contained evidence package to a regulator that demonstrates an agent's trust chain and action history.
- **Offline verification**: Verifying trust chains in air-gapped environments.
- **Archival**: Creating a time-stamped, self-contained record of a trust chain's state at a specific point.

### Structure

> **N6-VB-01 (bundle contents)**: A VerificationBundle MUST contain:

| Field                   | Type                  | Description                                                                                                                                                                                                              |
| ----------------------- | --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `bundle_format`         | string                | Format discriminator. MUST be `"eatp-verification-bundle/0.10"` for a bundle built to v0.10 of this document. `"eatp-verification-bundle/0.7"` names the bundle of v0.7, v0.8 and v0.9, which define the same one.                                                                                                      |
| `bundle_id`             | string (UUID)         | Unique identifier for this bundle                                                                                                                                                                                        |
| `created_at`            | datetime (ISO 8601)   | When the bundle was created                                                                                                                                                                                              |
| `eatp_version`          | string                | EATP protocol version (e.g., `"2.2"`)                                                                                                                                                                                    |
| `chain`                 | TrustLineageChain     | The trust chain, from the Genesis Record to the Capability Attestations, in the form of N6-VB-10                                                                                                                                                 |
| `audit_model`           | string                | `"tiered"` or `"single-chain"`. See N6-VB-02.                                                                                                                                                                            |
| `tiers`                 | TierEvidence[]        | Audit evidence, partitioned by dispatcher tier — one entry per tier represented in the bundle's period. See N6-VB-03.                                                                                                     |
| `global_anchors`        | GlobalAnchor[]        | The signed global anchors `G_k` that N9-X-03 clause 3 requires for the bundle's period, in `index` ascending order. Also each `G_k` that covers a receipt in `adoption_walk` or commits an anchor in it, and the changeover anchor of each replaced dispatcher key, with those that lead back from it where N9-G-05 and clause 3 require them. REQUIRED when `audit_model` is `"tiered"`.                                                                                     |
| `tier_head_proofs` | TierHeadProof[] | For each global anchor in this bundle that carries `tier_heads_root`, its `tier_head_proof` (`eatp/09-tiered-audit-dispatcher.md@v1.7` §5.2 and N9-X-03 clause 3) for each tier whose anchors or receipts in this bundle it is needed to check, sorted by their JCS bytes. Empty, never absent, where no global anchor carries a root. Also the proofs of the neighbouring entries that the end check of `eatp/09` §7.1 needs for a terminated tier. None is owed where clause 3 says that no proof exists. |
| `compacted_blocks` | CompactedBlock[] | The block (`eatp/09-tiered-audit-dispatcher.md@v1.7` N9-R-03) of each compacted run that N9-X-03 clause 3 requires for any `tiers` entry, sorted by their JCS bytes. Empty, never absent, where there is none. |
| `dispatcher_public_key` | string (base64)       | The dispatcher's public verification key when the bundle was made, for `G_k` signature verification. Keys it replaced are in `verification_keys`. Distinct from `signer_public_key` per `eatp/09-tiered-audit-dispatcher.md@v1.7` N9-G-02. REQUIRED when `audit_model` is `"tiered"`.        |
| `verification_keys` | VerificationKey[] | The keys of N9-X-03 clause 5, in the form it gives, sorted by their JCS bytes: every key of the dispatcher, of each signer of an anchor or receipt in the bundle, and of each marker's signer. A key here does not show whose it is; the receiver checks it as clause 5 states. Empty only where nothing in the bundle needs one. |
| `legacy_form_anchors_present` | boolean         | Whether any anchor in this bundle — in a `tiers` entry, or a `preceding_anchor_hash`'s referent — is an implicit-v1 (D2a) or pre-registry explicit-form (D2d) record. Declared, never inferred. See N6-VB-08.            |
| `witnessed_adoption_markers` | WitnessedMarker[] | The signed `{principal, first_seen, marker_sig}` adoption markers of `eatp/08-algorithm-identifier.md@v1.5` §4.3.1, every one held for each principal-chain represented among the legacy-form anchors. Also every marker of `eatp/02-trust-lineage-chain.md@v0.9` B-0b for every emitter whose anchors in this bundle carry `record_format`, and for every emitter that has adopted and has an earlier anchor in it. REQUIRED. Empty only where the bundle needs neither kind. See N6-VB-08. |
| `adoption_walk` | AuditAnchor[] | Every anchor, rotation receipt, purge receipt and termination receipt that the walk of `eatp/02` B-0b crosses, and every other receipt or anchor of `delegation` that N9-X-03 clause 3 requires for a `tiers` entry (a purge, compaction or termination receipt, or a `dispatcher_key_rotated` anchor), and every record that clause 6 requires, where no `tiers` entry holds it, sorted by hash. Empty, never absent, where there is none. |
| `dispatch_receipts` | DispatchReceipt[] | The signed `DispatchReceipt` (`eatp/09-tiered-audit-dispatcher.md@v1.7` §3.2 and N9-X-03 clause 9) of every Audit Anchor in `tiers`, `global_anchors` or `adoption_walk` that carries `record_format` and is in substrate framing, sorted by the anchor's hash. Empty, never absent, where there is none. |
| `verification`          | VerificationMetadata  | Verification state at bundle creation time                                                                                                                                                                               |
| `bundle_signature`      | string                | Ed25519 signature over `bundle_signing_bytes` (N6-VB-06). This is **not** a signature over the whole bundle. Written as N6-VB-09 states.                                                                                                              |
| `signer_public_key`     | string (base64)       | The raw public key of the bundle signer, for `bundle_signature` verification (N6-VB-09)                                                                                                                                                     |

The `verification` field MUST contain:

| Field              | Type           | Description                                                     |
| ------------------ | -------------- | --------------------------------------------------------------- |
| `verified_at`      | datetime       | When verification was last performed                            |
| `verification_level` | string       | Level used: `QUICK`, `STANDARD`, or `FULL`                     |
| `result`           | string         | Verification outcome: `valid`, `valid_with_warnings`, `invalid` |
| `trust_score`      | object         | Trust score at verification time (grade, numeric score, factors) |
| `warnings`         | string[]       | Any warnings produced during verification                       |
| `lineage_chain_hash` | string       | Hash of the `chain` field (the Trust Lineage Chain) at verification time, computed as N6-VB-09 states. **Renamed from `chain_hash` at v0.2**: this suite uses "chain" for both the Trust Lineage Chain and a per-tier audit hash chain, and the unqualified name did not say which. Audit-chain commitments are carried by `tiers[].head_hash` and `global_anchors`, never here. The `chain_hash` key of the SD-JWT trust-chain serialization (§ SD-JWT (Selective Disclosure)) is a **different** field on a different structure and is deliberately not renamed; it is a sibling of `genesis` / `capabilities` / `delegations` / `constraint_envelope` and was never ambiguous. |

> **N6-VB-02 (audit model declared, never inferred)**: `audit_model` MUST state which audit architecture produced the anchors in this bundle. `"tiered"` means the anchors were enrolled through an `AuditDispatcher` per `eatp/09-tiered-audit-dispatcher.md@v1.7` N9-D-01, which is mandatory at EATP Conformant and above (`eatp/00-suite-conformance.md@v1.2` §2.4, N-suite-5). `"single-chain"` is available ONLY to an implementation operating below EATP Conformant, and a bundle declaring it MUST NOT be presented as evidence of EATP Conformant or EATP Complete conformance. A consumer MUST NOT infer the audit model from the shape of `tiers`.

> **N6-VB-03 (tier evidence satisfies N9-X-03)**: `tiers` MUST contain exactly one entry per dispatcher tier represented in the bundle's period. Where `audit_model` is `"single-chain"`, `tiers` MUST contain exactly one entry whose `tier` is `null`. Each entry MUST contain:
>
> | Field | Type | Description |
> | --- | --- | --- |
> | `tier` | string \| null | The dispatcher tier name — one of the five reference tiers of `eatp/09-tiered-audit-dispatcher.md@v1.7` §4.1, or a tier the deployment has explicitly provisioned. `null` if and only if `audit_model` is `"single-chain"`. |
> | `covered_from` / `covered_to` | datetime (ISO 8601) | The period this entry's material actually covers. |
> | `retention_window` | string (ISO 8601 duration) | The tier's configured retention at bundle creation, so a reader can distinguish an absence caused by retention from an absence caused by withholding or by tampering. |
> | `preceding_anchor_hash` | string \| null | The hash of the anchor immediately before the first one in `anchors` (N9-X-03 clauses 2 and 7), or before the first block of this tier in `compacted_blocks` where that block comes first. `null` if and only if that first anchor, or the first anchor of that block, is the tier genesis (`previous_anchor_hash = NULL`, `eatp/09-tiered-audit-dispatcher.md@v1.7` §5.1). |
> | `anchors` | AuditAnchor[] | Every Audit Anchor held in this tier whose timestamp falls within the covered period (N9-X-03 clause 1; the compacted ones are in `compacted_blocks`) and every anchor in each unbroken run of anchors whose `timestamp` is `unverified` that clause 7 requires, for example where either end of the run adjoins an anchor in the covered period, and every anchor after the period up to the head that clause 3 names, ordered by tier-internal index ascending. |
> | `head_hash` | string | `H(A_T[last])` for the last anchor in `anchors`, or the last hash of this tier's last block where that comes later, as committed in the covering `G_k.tier_heads[T]`, or by its `tier_heads_root` with the entry in `tier_head_proofs`, or by `final_head_hash` of the receipt of a terminated tier. Where no global anchor in the bundle commits this hash, a receiver reports the anchors after the last committed head as `uncommitted`, and `tail-open` where no global anchor was issued at or after `covered_to` (N9-X-03). |
> | `sealed` | boolean | Whether the tier was under seal at bundle creation (`eatp/09-tiered-audit-dispatcher.md@v1.7` §3.4). |
> | `sealed_until` | datetime \| null | The seal's `until`, or `null` where the seal is indefinite or `sealed` is `false`. |
>
> Taken together with the bundle-level `global_anchors`, `tier_head_proofs`, `compacted_blocks`, `dispatcher_public_key`, `verification_keys`, `witnessed_adoption_markers`, `adoption_walk` and `dispatch_receipts`, each entry MUST satisfy `eatp/09-tiered-audit-dispatcher.md@v1.7` **N9-X-03** in full for its tier — every clause of it. The global anchors, the proofs of their heads, the compacted blocks, the keys, the adoption markers, the adoption walk and the dispatch receipts are each carried **once at bundle level** rather than duplicated into each entry: a `G_k` is dispatched into the `delegation` tier but is required evidence for all of them, and an adoption marker is keyed by principal-chain, whose anchors may land in several tiers at once. Carrying any of them per entry would recreate the question of which entry "owns" it, and with it the rule forbidding "omit it here because another entry carries it"; at bundle level the question does not arise. A bundle MUST NOT present a partially covered period as complete, and MUST NOT silently narrow a requested period to what survives.

> **N6-VB-04 (no anchor filtering)**: The confidentiality filtering described in § Confidentiality reaches reasoning traces ONLY. An implementation MUST NOT omit an Audit Anchor from a `tiers` entry on confidentiality grounds. Omitting an anchor breaks that tier's `previous_anchor_hash` continuity, violates N9-X-03 clause 1, and is indistinguishable at the receiving end from tampering. An implementation that cannot disclose a tier's anchors MUST omit the entire tier entry and state the omission in `verification.warnings`; it MUST NOT emit a partial entry.

> **N6-VB-05 (Complete-level global-anchor witness proofs)**: Where a bundle is offered as evidence of **EATP Complete** conformance (`eatp/07-conformance.md@v0.11` § "Conformance Level 3: EATP Complete"), each entry in `global_anchors` MUST additionally carry the witness inclusion proof for that `G_k` (N9-X-03 clause 4; `eatp/09-tiered-audit-dispatcher.md@v1.7` N9-G-03). Clause 4 names the global anchors for which no proof exists. A bundle MAY carry them without one, MUST then name each in `verification.warnings`, and is not evidence of EATP Complete for what rests on them. A bundle lacking the other proofs MAY still be a valid EATP Conformant bundle; it MUST NOT be presented as EATP Complete evidence.
>
> **Two different witnesses are in play in this format, and they sit at different conformance levels.** This clause governs the **D4 global-anchor witness**, which is a **Complete**-level requirement. The **D2a/D2d adoption-marker witness** of N6-VB-08 is a **Conformant**-level requirement whenever the bundle carries a legacy-form anchor. `eatp/09-tiered-audit-dispatcher.md@v1.7` §7.1 makes the same separation in its own words; a bundle satisfying only this clause is not thereby excused from N6-VB-08, and neither substitutes for the other.

> **N6-VB-06 (signed pre-image is an explicit field list)**: `bundle_signature` MUST be the Ed25519 signature over `bundle_signing_bytes`, defined as the RFC 8785 (JCS) canonical serialization of exactly the following fields, in this order:
>
> `bundle_format`, `bundle_id`, `created_at`, `eatp_version`, `chain`, `audit_model`, `tiers`, `global_anchors`, `tier_head_proofs`, `compacted_blocks`, `dispatcher_public_key`, `verification_keys`, `legacy_form_anchors_present`, `witnessed_adoption_markers`, `adoption_walk`, `dispatch_receipts`, `verification`, `reasoning_traces`, `delegations`, `constraint_snapshot`, `signer_public_key`
>
> `bundle_signature` is excluded **by construction** — it is not in the list. A field absent from the bundle is omitted from the pre-image rather than serialized as `null`. `metadata` is likewise excluded, which is why it MUST NOT carry anything a verifier consults (§ Relationship to Other Formats). This follows the precedent of `eatp/12-trust-vault-key-binding.md@v1.3` N12-AU-03, where an explicit named field list — not "the record minus the signature" — is what makes the exclusion sound.

> **N6-VB-07 (schema open)**: The `EATPVerificationBundle` schema MUST set `"additionalProperties": true`, consistent with the suite-wide convention stated at `eatp/02-trust-lineage-chain.md@v0.9` § Section 6: Reasoning Traces → Backward Compatibility (*"Old SDKs encountering new fields: schemas use `additionalProperties: true`, so unknown fields are accepted without validation errors"*) and restated in its § Design Implications (*"Schema extensibility (`additionalProperties: true`) ensures forward compatibility for future protocol extensions"*). Before v0.2 this document carried the suite's only `"additionalProperties": false`, which made the tier fields of N6-VB-01 not merely absent but prohibited. A field that a verifier is expected to consult MUST be a named member of the schema AND MUST appear in the N6-VB-06 signed field list; it MUST NOT be smuggled through `additionalProperties` or through `metadata`, because neither is covered by `bundle_signature`. This openness is that of the bundle and its entries. It does not reach the signed members of an Audit Anchor that carries `record_format`, where an unlisted member MUST be rejected (`eatp/02-trust-lineage-chain.md@v0.9` B-7(c) and (f)), nor those of a record in `chain` that carries the marker of `eatp/02` v0.9 LR-1.

> **N6-VB-08 (legacy-form anchors carry their witnessed adoption markers)**: `legacy_form_anchors_present` MUST be declared on every bundle. It is `true` when any anchor the bundle relies on — an anchor inside any `tiers` entry, or the out-of-range predecessor a `preceding_anchor_hash` refers to — is an implicit-v1 record (`eatp/08-algorithm-identifier.md@v1.5` D2a, no `alg_id` field) or a pre-registry explicit form (D2d).
>
> Where it is `true`, `witnessed_adoption_markers` MUST contain, for **every principal-chain represented among those legacy-form anchors**, the signed marker in the `{principal, first_seen, marker_sig}` shape pinned at `eatp/08-algorithm-identifier.md@v1.5` §4.3.1, together with any additional field of that marker which the marker's own signature covers AND a verifier relies on for a D2 decision. This is N9-X-03 clause 6, and per `eatp/09-tiered-audit-dispatcher.md@v1.7` §7.1 it binds at **Conformant** level — it is not a Complete-level extra. Without the marker the offline receiver cannot discharge the `eatp/08` §4.3.2 detection rule and MUST report `implicit-v1-witness-failure` for the affected anchor rather than accept it, which means the bundle fails the offline-verifiability guarantee it exists to provide.
>
> **The declaration is required as well as the array, and that choice is deliberate.** If neither were required, a producer holding legacy-form anchors and no markers would leave them out and the bundle would still validate — the cheapest path would be the non-conformant one. With the declaration mandatory, an empty array while declaring `true` fails schema validation, and declaring `false` while carrying a legacy-form anchor is a false statement inside `bundle_signing_bytes` (N6-VB-06), signed by the bundle signer and therefore attributable. The departure is routed and counted rather than excused.
>
> **Where a legacy-form anchor's principal-chain cannot be determined from the bundle's own contents, the bundle MUST NOT be emitted as EATP Conformant or EATP Complete evidence.** A legacy-form Audit Anchor carries no principal field (`eatp/02-trust-lineage-chain.md@v0.3` § Element 5: Audit Anchor), so attribution runs through `lineage_hash` against the bundle's `chain`. That is determinate for a bundle covering a single Trust Lineage Chain and is not guaranteed to be determinate otherwise. An implementation MUST fail closed here — refuse to emit — rather than emit a bundle whose clause-6 coverage it cannot establish.
>
> The array MUST also contain every marker of `eatp/02-trust-lineage-chain.md@v0.9` B-0b for every emitter whose anchors in the bundle carry `record_format`, and for every emitter that has adopted and has an earlier anchor in it, whatever the value of `legacy_form_anchors_present`. B-0b says which emitter an earlier anchor belongs to, and counts emitters that share a signing key as one. Such a marker carries `record_format` and `adoption_anchors`. It is separate from the marker for D2a or D2d and does not replace it.

> **N6-VB-09 (how the signature and the chain hash are written)**: `bundle_signature` follows `eatp/08` v1.5 SIG-1 to SIG-3. The message is `bundle_signing_bytes` itself and not a digest of it. The value is the padded base64 of the 64 raw bytes, 88 characters. `signer_public_key` is the raw key in the same encoding, 44 characters. The key in a bundle does not show whose it is, and a receiver MUST check it against a source it already trusts.
>
> `lineage_chain_hash` is `sha256:` and the 64 lowercase hexadecimal digits of the SHA-256 of the JCS form of the value of `chain`, exactly as this bundle carries it, with the signatures and every other unsigned member of its records. It is not the `lineage_hash` of an Audit Anchor (`eatp/02` B-7(j)), which covers hashes of records and no signature. A receiver MUST compute it again, and MUST reject the bundle with `lineage-chain-hash-mismatch` where it differs.

> **N6-VB-10 (the form of `chain`)**: `chain` is an object with exactly the four members that N6-VC-01 gives for `trustChain`: `genesis`, `delegations`, `constraint_envelope` and `capability_attestations`. Each is always present, and has the type, the order and the meaning given there. It holds the records themselves, unchanged and with their signatures, and not their hashes. The lineage object of `eatp/02` B-7(j) holds only hashes, so no signature could be checked from it. A receiver MUST reject any other member, a missing one, or a value of another type, with `chain-form-invalid`.
>
> A bundle differs from a credential in three points:
>
> - *Records without the marker of `eatp/02` LR-1 are allowed*, because a bundle also proves what was done under old records. Such a record does not name the key of its delegate, and an envelope or an attestation may name neither its issuer nor the record it rests on. The receiver makes the checks that B-7(j) of `eatp/02` makes for an unmarked record. It takes a key that it needs from a source it already trusts, or reports `lineage-unchecked`.
> - *A reasoning trace* follows § Confidentiality. Where it is left out, `reasoning_trace_hash` stays.
> - *A record that has ended or was revoked* is still carried. A bundle shows what an action rested on, and not that it is still allowed.
>
> Apart from these points the receiver makes check 2 of N6-VC-07 on `chain`, with the codes given there. The signature of the bundle does not replace that check.
>
> *What `chain` does not hold.* It holds one path, and at most one envelope. An anchor of another principal, or one made under an earlier envelope, rests on records that the bundle does not carry. A receiver builds the hash with the `bound` of the anchor. It may also build it without the envelope, or without some of the attestations. Where one matches, the lineage is proven for those records, if they pass the checks of B-7(j). Where none matches, a receiver reports `lineage-unchecked`, unless it knows from another source which records applied. The optional `delegations` and `constraint_snapshot` do not replace a member of `chain`, and a receiver MUST NOT build the path from them.

*Vector.* The bundle below is signed with the test key "verifier" of `eatp/02` § *Signature and lineage vectors*. It tests N6-VB-06 and N6-VB-09 only. `tiers` is empty, which N6-VB-03 does not allow, so it is not evidence of anything. It is a v0.7 bundle, and its `chain` happens to have the form of N6-VB-10, with the marked Genesis Record and the first marked delegation of `eatp/02`. The text is `bundle_signing_bytes`: 1772 bytes, SHA-256 `c6dd3b9934f6f971d30a56652ada7d539ccca9dc9010a5f1280eee33ab52a976`. The JCS form of `chain` is 1078 bytes. The signature is `5APR8AmEaqSHRdESHArU7+LLTin9LqzgaOeKGSPlXTlxHXuD7Glc+c55waLtWvkCflpE68Zt1s6jj+XPAhmfDA==`.

```json
{"adoption_walk":[],"audit_model":"single-chain","bundle_format":"eatp-verification-bundle/0.7","bundle_id":"8d1f7c60-52a4-4f0e-8a57-6b0a4f1e2c33","chain":{"capability_attestations":[],"constraint_envelope":null,"delegations":[{"alg_id":"eatp-v1","chain_ref":"sha256:9e900221121bc979252ba6d232b410f4df61516ab04da63ff4be42040ff3f9bc","constraints":{"financial":{"currency":"SGD","max_transaction_amount":50000}},"created":"2027-01-02T00:00:00Z","delegate":"role:board-01","delegate_key":{"alg_id":"eatp-v1","public_key":"wP1NZkjubUhby2cL9VrwLITW4WY3nKIe9NAL9sxUEp8="},"delegation_depth":0,"delegator":"authority:example-00","dimension_scope":null,"reasoning_trace_hash":null,"record_format":"eatp-lineage-1","scope":["payments"],"signature":"9zCAoyj51xJ++ue3fyz0g5ZUhzbeIOKh7aDT2hfb923ViRKXUAO3Bb6dP6++6QhOEp917aVS0utZvSm4+HYwAw==","type":"delegation_record"}],"genesis":{"alg_id":"eatp-v1","authority_id":"authority:example-00","created":"2027-01-01T00:00:00Z","policy_uri":"https://example.org/agent-policy/v1","public_key":"lSHwabTB4Z95BO2OkWfuKVkOVZSrgcNbyhNb1MqB8eY=","record_format":"eatp-lineage-1","signature":"/pqE+nNetvY+44WLgLM/jsXYrBuGilkSpT0gBv0RTyz7FMdN7IUbklxHx0lMR5V8ecO0cUx+t54noOW3s7NYBQ==","type":"genesis_record"}},"compacted_blocks":[],"created_at":"2027-01-20T00:00:00Z","dispatch_receipts":[],"eatp_version":"2.2","global_anchors":[],"legacy_form_anchors_present":false,"signer_public_key":"1ulL+GWf4D7NVGcfHTtW4gplb4vOYT5idb0M+BuEMTQ=","tier_head_proofs":[],"tiers":[],"verification":{"lineage_chain_hash":"sha256:656d396ba4e403aa4abdd795bbe129a8474915897f756e8c6122d3b1058a84cd","result":"valid","trust_score":{},"verification_level":"FULL","verified_at":"2027-01-20T00:00:00Z","warnings":[]},"verification_keys":[],"witnessed_adoption_markers":[]}
```

A receiver MUST refuse this bundle where any listed field is changed, where the signature is over a digest or is in another encoding, and where `lineage_chain_hash` is that of a `chain` without the signatures, even if the bundle is signed again. A change in `metadata` does not affect the signature.

*Vectors for `chain`.* This bundle has the format of v0.10. Its `chain` is the `trustChain` of the trust chain credential in § *Credential vectors*, unchanged. The rest is as above, except for `bundle_id`. The text has 3553 bytes and the SHA-256 `137ee193b55e1f7b858ac837cac4734f8b9cbdd34453ef02d0ff5e6ca576715a`. The JCS form of `chain` has 2858 bytes. The signature, by "verifier", is `BgoSQFWH28uNaNNlCahSu4gW6vp3rqfMqU3CFNFBKNcK/NkP9+H9ONlwIwMYgPtkygRldSRWyWyNhcHhv0adAg==`.

```json
{"adoption_walk":[],"audit_model":"single-chain","bundle_format":"eatp-verification-bundle/0.10","bundle_id":"8d1f7c60-52a4-4f0e-8a57-6b0a4f1e2c34","chain":{"capability_attestations":[{"agent_id":"agent:payments-07","alg_id":"eatp-v1","capabilities":["payments.transfer"],"chain_ref":"sha256:69455adbcf9a1cb50b693efa928ccab0015007da2f3c3bbd4a73bad8a2f2d9be","constraints":{"financial":{"currency":"SGD","max_transaction_amount":15000}},"issuer":"role:ops-06","record_format":"eatp-lineage-1","signature":"er9mVMDz7NQlWs2skEtQuTQXE54SiyM2Tq4BqSeMeRSBbtGZSfMXqYvgX6M7WpZQMrjs7/WuzJK1yIvti8hSBA==","type":"capability_attestation","valid_from":"2027-01-04T00:00:00Z","valid_until":"2027-04-01T00:00:00Z"}],"constraint_envelope":null,"delegations":[{"alg_id":"eatp-v1","chain_ref":"sha256:bbfdea7d027ac35445b090e0dc162f4632ff384710502df12dcec77946e91002","constraints":{"financial":{"currency":"SGD","max_transaction_amount":50000}},"created":"2027-01-02T00:00:00Z","delegate":"role:board-06","delegate_key":{"alg_id":"eatp-v1","public_key":"ba5/7XeKL/on7qLXbY1jD8jevThsrknZOFFMrU7fUv8="},"delegation_depth":0,"delegator":"authority:example-06","dimension_scope":null,"reasoning_signature":"qrBpIXitYNUxuONg/As4IVzzmiHCpcsFoDGBXVy2agCawAtOG7MfbLdgumU19S3hFM+F1a24k6PLRjUU+yErAw==","reasoning_trace":{"confidentiality":"public","decision":"Delegate payments to the board role","rationale":"The policy names this role.","timestamp":"2027-01-02T00:00:00Z"},"reasoning_trace_hash":"sha256:41f3d4e9d2c5ca9fc3a669cf8584bdaf0a28ab1f8f80d11602b1b6081da86918","record_format":"eatp-lineage-1","scope":["payments.read","payments.transfer"],"signature":"r8LJqoAuvDszIba9yROJml0ZKSJGu88f+gRKessvgYsJ9acedIzXqD6PMpD1vBwa9pA7681LWQud0aQAefNJDA==","type":"delegation_record"},{"alg_id":"eatp-v1","chain_ref":"sha256:616c9e3a83ea829db004a75b7c110d69014104b099c68080bca85fa00fe3d510","constraints":{"financial":{"currency":"SGD","max_transaction_amount":15000},"temporal":{"valid_until":"2027-07-01T00:00:00Z"}},"created":"2027-01-03T00:00:00Z","delegate":"role:ops-06","delegate_key":{"alg_id":"eatp-v1","public_key":"rF52y1blJEk4V1jbnvRmvv1LUCkfcBtCKa7vtxPW6nc="},"delegation_depth":1,"delegator":"role:board-06","dimension_scope":["financial","temporal"],"reasoning_signature":"+EeIWjPzCFS4bP6tNdyqHwMjU9KwTC/BTnpUbvwxXdmamKkIgCb0jRry1FXrKxZQEtQ4S2xL7uC6JEl49kY+BQ==","reasoning_trace_hash":"sha256:a7291e5c624cb24790154f39e24307fd61f0a89da03829579cd1715b17d655e2","record_format":"eatp-lineage-1","scope":["payments.transfer"],"signature":"zK3H7U6qub+DGq7IjUuLu2jaPgb6mv3xglAotCmbKMXuzKv9NmsPq8skgn6amJiva7utxNnwBnkwf47ldZwUCQ==","type":"delegation_record"}],"genesis":{"alg_id":"eatp-v1","authority_id":"authority:example-06","created":"2027-01-01T00:00:00Z","policy_uri":"https://example.org/agent-policy/v1","public_key":"RCmgIisWsqSP3uslAYUX/Fb8jrOG7Ytst9E5WVPgpMw=","record_format":"eatp-lineage-1","signature":"mkXtiCPEvPA+I84CYZv1pRWvn9KvDxYuj+3myacM88QjtBOHjaUxylj1IzfPvdeKeGpDWv2UlsFCwokma1HqBA==","type":"genesis_record"}},"compacted_blocks":[],"created_at":"2027-01-20T00:00:00Z","dispatch_receipts":[],"eatp_version":"2.2","global_anchors":[],"legacy_form_anchors_present":false,"signer_public_key":"1ulL+GWf4D7NVGcfHTtW4gplb4vOYT5idb0M+BuEMTQ=","tier_head_proofs":[],"tiers":[],"verification":{"lineage_chain_hash":"sha256:5a09e3d315cfc355facf1524dd2d815e324e1f2b85ea15be75ff679d0f511bce","result":"valid","trust_score":{},"verification_level":"FULL","verified_at":"2027-01-20T00:00:00Z","warnings":[]},"verification_keys":[],"witnessed_adoption_markers":[]}
```

The receiver trusts the Genesis Record and the key "verifier". In each case below, `lineage_chain_hash` is computed again and the bundle is signed again, so both are right. A case passes with any code that applies.

| Vector | Change | Expected |
| --- | --- | --- |
| **N06-BUN-01** | None | Accepted, and the path is proven |
| **N06-BUN-02** | `constraint_envelope` is left out, or a member `audit_anchors` is added to `chain` | `chain-form-invalid` |
| **N06-BUN-03** | `chain` is the lineage object of `eatp/02` B-7(j) for the same records | `chain-form-invalid` |
| **N06-BUN-04** | `capability_attestations` is an object that has the hash of each record as its key | `chain-form-invalid` |
| **N06-BUN-05** | The two delegations are in the other order, or one is left out | `lineage-mismatch` |
| **N06-BUN-06** | `max_transaction_amount` of the attestation is 1000000 | `signature-invalid`, for the record |
| **N06-BUN-07** | The Genesis Record is not one that the receiver trusts | `lineage-unchecked` |
| **N06-BUN-08** | The records are the five unmarked ones of `eatp/02` § *Signature and lineage vectors*, and the receiver has the key of each issuer from another source | Accepted, with `record-format-unmarked` for each. Without the key of "board": `lineage-unchecked` |
| **N06-BUN-09** | `reasoning_trace` of the first delegation is left out | Accepted |

A VerificationBundle MAY contain:

| Field                | Type              | Description                                                                |
| -------------------- | ----------------- | -------------------------------------------------------------------------- |
| `reasoning_traces`   | ReasoningTrace[]  | Reasoning traces (included per their confidentiality level)                |
| `delegations`        | DelegationRecord[]| Full delegation chain for traceability                                     |
| `constraint_snapshot`| ConstraintEnvelope| The active Constraint Envelope at bundle creation time                     |
| `metadata`           | object            | Arbitrary key-value metadata (e.g., export purpose, recipient identifier)  |

### Migration from v0.7

The fields of a v0.10 bundle are those of v0.7. No version before v0.10 fixed the inner form of `chain`. In this order:

1. Receivers accept v0.10 beside v0.7.
2. Producers write `chain` as N6-VB-10 states, set `bundle_format` to `"eatp-verification-bundle/0.10"`, compute `lineage_chain_hash` and sign over the N6-VB-06 field list. No record in it is signed again.

A bundle already delivered is not changed or signed again, and stays as valid as it was. A receiver reads its `chain` as the producer published, and MAY read it as N6-VB-10 states where it has exactly that form. Otherwise it reports the chain as unchecked. The producer can deliver the same evidence as a new v0.10 bundle.

### Migration from v0.6

The fields of a v0.7 bundle are those of v0.6. In this order:

1. Receivers accept v0.7 beside v0.6. A v0.6 bundle does not say how its signature is encoded or what `lineage_chain_hash` covers. A receiver reads them as the producer published, and reports the hash as unchecked where it did not.
2. Producers write the two values as N6-VB-09 states, set `bundle_format` to `"eatp-verification-bundle/0.7"` and sign over the N6-VB-06 field list.

A bundle already delivered is not signed again, and stays as valid as it was.

### Migration from v0.5

A v0.5 bundle does not validate under v0.6, because `compacted_blocks` is newly REQUIRED.

- Where no tier in the bundle has a compacted run in or beside its period, none has been terminated, and no dispatcher key that signed anything in the bundle has been replaced, the producer adds `compacted_blocks: []`, sets `bundle_format` to `"eatp-verification-bundle/0.6"` and re-signs over the N6-VB-06 field list.
- Otherwise the blocks, receipts and global anchors that N9-X-03 clause 3 requires MUST be gathered at the source and the bundle re-exported. For evidence of EATP Complete, so MUST the witness proof of every global anchor.

A v0.5 bundle already delivered is not retroactively invalid. A receiver of one MUST report as unproven what the bundle does not show.

### Migration from v0.4

A v0.4 bundle does not validate under v0.5, because `verification_keys` and `tier_head_proofs` are newly REQUIRED.

- Where each `tiers` entry already ends at the head that N9-X-03 clause 3 names, every marker and every purge receipt for a gap is present, and each dispatch receipt has the form of N9-D-06, the producer adds `verification_keys` and `tier_head_proofs` from its own records, sets `bundle_format` to `"eatp-verification-bundle/0.5"` and re-signs over the N6-VB-06 field list.
- Otherwise the missing material MUST be gathered at the source and the bundle re-exported.

A v0.4 bundle already delivered is not retroactively invalid. A receiver of one MUST obtain the missing keys elsewhere, and MUST report as unproven what the bundle does not show.

### Migration from v0.3

A v0.3 bundle does not validate under v0.4, because `witnessed_adoption_markers`, `adoption_walk` and `dispatch_receipts` are newly REQUIRED on every bundle.

- A bundle in which no anchor carries `record_format`, and none of whose emitters has adopted it, upgrades **mechanically**: set `bundle_format` to `"eatp-verification-bundle/0.4"`, add `adoption_walk: []` and `dispatch_receipts: []`, add `witnessed_adoption_markers: []` if the field is absent, and re-sign over the N6-VB-06 field list.
- A bundle in which any anchor carries `record_format`, or any of whose emitters has adopted it, **cannot** be upgraded from the artefact alone. The B-0b markers, the anchors and receipts of the walk, and the dispatch receipts MUST be gathered at the source and the bundle re-exported.

A v0.3 bundle already delivered is not retroactively invalid. Its `bundle_format` says which version it was built to.

### Migration from v0.2

**v0.3 adds one required field and one conditionally required field, and it is a follow-on from an upstream amendment rather than a correction of v0.2.** `eatp/09-tiered-audit-dispatcher.md` v1.2 (erratum E5) amended **N9-X-03 itself**, adding clause 6 and stating that the D2a/D2d adoption-marker witness binds at **Conformant** level. A v0.2 bundle satisfied N9-X-03 as that clause stood at `@v1.1.1`; the clause moved underneath it.

A v0.2 bundle does not validate under v0.3, because `legacy_form_anchors_present` is newly REQUIRED. **Whether it can be upgraded depends on what it carries**, and the distinction is worth stating rather than leaving to be discovered:

- A bundle carrying **no** legacy-form anchor upgrades **mechanically**: set `bundle_format` to `"eatp-verification-bundle/0.3"`, add `legacy_form_anchors_present: false`, and re-sign over the N6-VB-06 field list. No material is needed that the bundle does not already hold.
- A bundle carrying **any** legacy-form anchor **cannot** be upgraded from the artefact alone. The `{principal, first_seen, marker_sig}` markers live in the verifier's or witness's store, never in the bundle, so the markers must be gathered at the source and the bundle re-exported.

A v0.2 bundle already delivered to a counterparty is not retroactively invalid; it is evidence against N9-X-03 as it stood at `eatp/09@v1.1.1`, and `bundle_format` says so on its face. Where its range carries a legacy-form anchor, the receiver has no way to discharge the `eatp/08` §4.3.2 detection rule offline and MUST treat that anchor as `implicit-v1-witness-failure` rather than accept it — which is precisely the gap clause 6 was added to close.

### Migration from v0.1

A VerificationBundle produced under **v0.1 does not validate under v0.2**, and MUST NOT be presented as evidence of EATP Complete conformance once v0.2 is in force. **This is a breaking change, and it is stated rather than smoothed over.** It is permitted because this document is a **Working Draft**, in which significant changes are to be expected. The Foundation's stability guarantees — breaking changes only in major versions, deprecation warnings in the previous version, migration guidance — attach to a **Published Standard** and do not attach here. Permission to break is not permission to break silently, which is what this subsection exists to prevent.

Three specific breaks:

1. **`anchors` is removed.** Its contents move into `tiers[].anchors`, partitioned by dispatcher tier. A v0.1 bundle's flat `anchors` array is retained by a v0.2 reader only as an unrecognized property under `additionalProperties: true`; it carries no normative meaning and MUST NOT be read as satisfying N6-VB-03.
2. **`verification.chain_hash` is renamed** to `verification.lineage_chain_hash`. The field is renamed, not redefined: it meant the hash of the Trust Lineage Chain before and means exactly that now. Nothing in v0.2 repurposes it to denote an audit-chain or global-anchor hash.
3. **`bundle_format`, `audit_model` and `tiers` are newly REQUIRED**, with `global_anchors` and `dispatcher_public_key` REQUIRED when `audit_model` is `"tiered"`. `bundle_signature` additionally changes meaning: it now signs the N6-VB-06 field list rather than "the canonical serialization of the bundle", a construction that was unimplementable because `bundle_signature` is itself a required member of the bundle.

**A v0.1 bundle cannot be mechanically upgraded.** The material v0.2 requires — the tier partition, each tier's predecessor hash outside the range, the covering global anchors, and the dispatcher's verification key — was never in a v0.1 bundle and cannot be recovered from one. Upgrading means **re-exporting from the dispatcher**, not transforming the artefact. A v0.1 bundle already delivered to a counterparty remains exactly what it always was: self-contained for the Trust Lineage Chain, and **not** self-contained for the audit chains in the sense `eatp/09-tiered-audit-dispatcher.md@v1.7` N9-X-03 defines.

`bundle_format` exists so that a consumer can tell the two apart directly, rather than inferring the version from which fields happen to be present.

### JSON Schema Sketch

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "EATPVerificationBundle",
  "type": "object",
  "required": [
    "bundle_format",
    "bundle_id",
    "created_at",
    "eatp_version",
    "chain",
    "audit_model",
    "tiers",
    "tier_head_proofs",
    "compacted_blocks",
    "verification_keys",
    "legacy_form_anchors_present",
    "witnessed_adoption_markers",
    "adoption_walk",
    "dispatch_receipts",
    "verification",
    "bundle_signature",
    "signer_public_key"
  ],
  "allOf": [
    {
      "if": { "properties": { "audit_model": { "const": "tiered" } } },
      "then": { "required": ["global_anchors", "dispatcher_public_key"] }
    },
    {
      "if": { "properties": { "legacy_form_anchors_present": { "const": true } } },
      "then": { "properties": { "witnessed_adoption_markers": { "minItems": 1 } } }
    }
  ],
  "properties": {
    "bundle_format": {
      "type": "string",
      "const": "eatp-verification-bundle/0.10"
    },
    "bundle_id": {
      "type": "string",
      "format": "uuid"
    },
    "created_at": {
      "type": "string",
      "format": "date-time"
    },
    "eatp_version": {
      "type": "string"
    },
    "chain": {
      "type": "object",
      "description": "The records of the trust chain (N6-VB-10)",
      "required": ["genesis", "delegations", "constraint_envelope", "capability_attestations"],
      "properties": {
        "genesis": { "type": "object" },
        "delegations": { "type": "array", "items": { "type": "object" } },
        "constraint_envelope": { "type": ["object", "null"] },
        "capability_attestations": { "type": "array", "items": { "type": "object" } }
      },
      "additionalProperties": false
    },
    "audit_model": {
      "type": "string",
      "enum": ["tiered", "single-chain"]
    },
    "tiers": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "object",
        "required": [
          "tier",
          "covered_from",
          "covered_to",
          "retention_window",
          "preceding_anchor_hash",
          "anchors",
          "head_hash",
          "sealed"
        ],
        "properties": {
          "tier": { "type": ["string", "null"] },
          "covered_from": { "type": "string", "format": "date-time" },
          "covered_to": { "type": "string", "format": "date-time" },
          "retention_window": { "type": "string" },
          "preceding_anchor_hash": { "type": ["string", "null"] },
          "anchors": {
            "type": "array",
            "items": {
              "type": "object",
              "description": "Serialized AuditAnchor"
            }
          },
          "head_hash": { "type": "string" },
          "sealed": { "type": "boolean" },
          "sealed_until": { "type": ["string", "null"], "format": "date-time" }
        },
        "additionalProperties": true
      }
    },
    "global_anchors": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "Serialized global anchor G_k per eatp/09-tiered-audit-dispatcher.md@v1.7 section 5.2, carrying its witness inclusion proof where the bundle is offered as EATP Complete evidence (N6-VB-05)"
      }
    },
    "tier_head_proofs": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["global_anchor_hash", "tier", "hash", "leaf_index", "tree_size", "audit_path"],
        "properties": {
          "global_anchor_hash": { "type": "string" },
          "tier": { "type": "string" },
          "hash": { "type": "string" },
          "leaf_index": { "type": "integer", "minimum": 0 },
          "tree_size": { "type": "integer", "minimum": 1 },
          "audit_path": { "type": "array", "items": { "type": "string" } }
        },
        "additionalProperties": false
      }
    },
    "compacted_blocks": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["tier", "prior_anchor_hash", "anchor_hashes"],
        "properties": {
          "tier": { "type": "string" },
          "prior_anchor_hash": { "type": ["string", "null"] },
          "anchor_hashes": { "type": "array", "minItems": 1, "items": { "type": "string" } }
        },
        "additionalProperties": false
      }
    },
    "dispatcher_public_key": { "type": "string" },
    "verification_keys": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["use", "holder", "alg_id", "public_key"],
        "properties": {
          "use": { "type": "string", "enum": ["dispatcher", "signer", "marker"] },
          "holder": { "type": ["string", "null"] },
          "alg_id": { "type": "string" },
          "public_key": { "type": "string" }
        },
        "additionalProperties": false
      }
    },
    "legacy_form_anchors_present": { "type": "boolean" },
    "witnessed_adoption_markers": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["principal", "first_seen", "marker_sig"],
        "properties": {
          "principal": { "type": "string" },
          "first_seen": { "type": "string", "format": "date-time" },
          "marker_sig": { "type": "string" }
        },
        "additionalProperties": true,
        "description": "Witnessed adoption marker per eatp/08-algorithm-identifier.md@v1.5 section 4.3.1. additionalProperties is true because a marker MAY carry further signed fields (for example first_v2_seen or witness_id); any such field a verifier relies on for a D2 decision must be inside the marker's own signed bytes (N6-VB-08)"
      }
    },
    "adoption_walk": { "type": "array", "items": { "type": "object" } },
    "dispatch_receipts": { "type": "array", "items": { "type": "object" } },
    "verification": {
      "type": "object",
      "required": ["verified_at", "verification_level", "result", "lineage_chain_hash"],
      "properties": {
        "verified_at": { "type": "string", "format": "date-time" },
        "verification_level": { "type": "string", "enum": ["QUICK", "STANDARD", "FULL"] },
        "result": { "type": "string", "enum": ["valid", "valid_with_warnings", "invalid"] },
        "trust_score": { "type": "object" },
        "warnings": { "type": "array", "items": { "type": "string" } },
        "lineage_chain_hash": { "type": "string" }
      }
    },
    "bundle_signature": { "type": "string" },
    "signer_public_key": { "type": "string" },
    "reasoning_traces": {
      "type": "array",
      "items": { "type": "object" }
    },
    "delegations": {
      "type": "array",
      "items": { "type": "object" }
    },
    "constraint_snapshot": { "type": "object" },
    "metadata": { "type": "object" }
  },
  "additionalProperties": true
}
```

### Relationship to Other Formats

VerificationBundles are not a replacement for JWT, W3C VC, UCAN, SD-JWT, or Biscuit exports. Those formats serve runtime authorization use cases (bearer tokens, credential presentation, delegated authorization). VerificationBundles serve audit, compliance, and offline verification use cases. An implementation MAY include JWT or W3C VC exports of chain elements within the bundle's `metadata` field for convenience.

**`metadata` is a convenience field and is not verifier-consulted.** It is excluded from `bundle_signing_bytes` (N6-VB-06), so anything carried there is unsigned and an intermediary can alter it without breaking `bundle_signature`. A verifier MUST NOT rely on `metadata` for any determination about the bundle's coverage, validity, or conformance level, and a future amendment MUST NOT introduce such a field there rather than as a named, signed member of the schema (N6-VB-07).

### Confidentiality

Reasoning traces within a VerificationBundle follow the same confidentiality rules as all other EATP serialization formats. Traces classified `confidential` or above are excluded from the bundle; only `reasoning_trace_hash` is included. The bundle creator is responsible for applying confidentiality filtering before export.

**Confidentiality filtering reaches reasoning traces only.** Per N6-VB-04, an Audit Anchor MUST NOT be withheld from a `tiers` entry on confidentiality grounds. Excluding a trace does not break the chain, because the anchor retains its `reasoning_trace_hash`; excluding an anchor does, and the resulting gap is indistinguishable at the receiving end from tampering. Where a tier's anchors cannot be disclosed, the whole tier entry is omitted and the omission is stated in `verification.warnings`.

**Per-principal or subtree-filtered export — disclosing part of a tier — is not specified at this version.** It requires a filtered-export mechanism the ratified suite does not yet contain (`eatp/09-tiered-audit-dispatcher.md@v1.7` §7.1 defines N9-X-01, N9-X-02 and N9-X-03, and nothing further), and it interacts with the `G_k.tier_heads` encoding choice, which is fixed inside the global anchor's signature at emission time and cannot be revisited afterwards. An implementation MUST NOT approximate it by omitting anchors, which N6-VB-04 forbids.

## Design Principles

### Round-Trip Fidelity

All export/import pairs preserve EATP semantics. A chain exported to JWT and imported back produces an equivalent `TrustLineageChain`. UCAN exports preserve delegation metadata in the `fct` claim for full reconstruction. Reasoning traces are included or excluded based on their confidentiality level — round-trip fidelity applies within the disclosed scope.

### No External Dependencies

The DID, UCAN, SD-JWT, and Biscuit modules are implemented directly using standard library primitives and PyNaCl. No external interop libraries are required.

### Cryptographic Consistency

All interop formats use Ed25519 signing from `kailash.trust.signing.crypto`, ensuring the same key material works across all export formats. A single authority keypair can sign JWTs, VCs, UCANs, and Biscuit tokens.
