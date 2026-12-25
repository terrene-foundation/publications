# EATP-13: Origin Authentication (SAFR BH3)

**Status**: Published; v1.2 erratum (supersedes v1.1)
**Version**: 1.2
**Date**: 2026-12-25
**Supersedes**: v1.1 (2026-12-23), v1.0.1 (2026-08-25), v1.0 (2026-07-13)
**License**: CC BY 4.0
**Editor**: Terrene Foundation Standards Working Group
**Arbiter**: the byte contract of OA1–OA4, not any implementation (§2)
**Inherits**: `binding D3 from eatp/08-algorithm-identifier.md@v1.5` (JCS canonical form for signed records)
**Composes with**: `subject_hash` of the EATP v3.0 draft, which is not yet published (external-subject anchoring, EATP v3 §5); both are conditional signing-pre-image keys (§10)

---

## 0. Conventions

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** in this document are to be interpreted as described in RFC 2119 and RFC 8174.

Conformance levels referenced by this spec follow `eatp/07-conformance.md@v0.11`: **Compatible**, **Conformant**, **Complete**.

This spec adopts the JSON Canonicalization Scheme (JCS, RFC 8785) as the canonical form for EATP signed records, per `eatp/08-algorithm-identifier.md` §3.2 (binding D3). Every byte-level claim below is stated over JCS-canonical bytes.

> **Resource-bound values (OA1, OA5).** This spec fixes the _shape_ of the origin binding as a cross-SDK byte contract (OA1–OA4), and separately mandates three fail-closed resource bounds (OA1 §3.1) and one anticipatory domain tag (OA5 §3.5). The three resource bounds are **local denial-of-service protections that never enter the signed pre-image**, so their specific limits are **implementation-defined with RECOMMENDED values** rather than a single cross-SDK-pinned constant — two conforming implementations with different limits still produce byte-identical signed records for every origin both accept (§3.1). The OA5 domain tag governs only the anticipatory hash-chain reasoning pre-image (not defined in published EATP) and is **spec-defined and reserved** (§3.5).

### 0.2 Pin register

Cross-spec citations in this document whose pinned version diverges from the cited spec's current
version, with the review that put each one there. Required by `eatp/00-suite-conformance.md` §3.4.
A pin equal to its target's current version needs no
row. **`Reviewed against` is the version actually read when reaching the verdict** — a hold expires
when the cited spec moves past it, so a hold is re-earned at each amendment, never inherited.

_`eatp/03-operations.md` re-pinned `@v0.3` → `@v0.4` on 2026-12-23. **Reviewed against** v0.4, which adds a pointer to `eatp/11` N3-EP-08 under Posture Transition Triggers. **Basis:** this spec cites VERIFY, its levels and its gradient, which are unchanged. Suffix-only._

_`eatp/07-conformance.md` re-pinned `@v0.5` → `@v0.6` on 2026-12-23. **Reviewed against** v0.6, which adds a pointer to `eatp/11` N3-EP-08. **Basis:** this spec cites it for the conformance levels, which are unchanged. Suffix-only._

_`eatp/08-algorithm-identifier.md` re-pinned `@v1.1` → `@v1.2` on 2026-12-23, which ends the hold recorded on 2026-08-23. **Reviewed against** v1.2, which amends D1 (§3.4) and the re-signing advice of §7.3; v1.1.1 clarified D2d (§4.5). **Basis:** this spec inherits D3 alone, at §3.2, and neither version edits it. In substrate framing `origin` is inserted before the anchor is signed, so the hash of B-7(b-bis) covers it._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.3` → `@v0.4` on 2026-12-23. **Reviewed against** v0.4, which fixes the signed layout of an Audit Anchor in Element 5 (B-0 to B-7) and closes its signed members to unlisted ones. **Basis:** Element 5 is **affected**, and E1 and E2 of §0.1.1 are the re-validation. In Section 6, the pre-image of `reasoning_signature` (OA5), the `sha256:<hex>` form (OA1) and the no-float subset for a reasoning trace are unchanged._

_`eatp/03-operations.md` re-pinned `@v0.4` → `@v0.5` on 2026-12-23. **Reviewed against** v0.5, which adds profiles for three Audit Anchors under AUDIT and has a human override cite its justification by reference. **Basis:** the levels of VERIFY, and that signatures are checked only at FULL, are unchanged. §4 rests on both._

_`eatp/07-conformance.md` re-pinned `@v0.6` → `@v0.7` on 2026-12-23. **Reviewed against** v0.7, which excludes an Audit Anchor already in a chain from automatic re-signing and names all nine clauses of N9-X-03. **Basis:** this spec cites it for the names of the conformance levels, which are unchanged._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.4` → `@v0.5` on 2026-12-23. **Reviewed against** v0.5, which bars an old-form anchor from a tier that has ever accepted its emitter's adoption anchor, says whose an earlier anchor is, has every adoption marker exported, and says which positions a verifier reports as `position-unproven` (B-0b). **Basis:** the place of `origin` in each framing (B-7) is unchanged, and so are the rules of Section 6 that OA1 and OA5 use._

_`eatp/07-conformance.md` re-pinned `@v0.7` → `@v0.8` on 2026-12-23. **Reviewed against** v0.8, which extends the Level-2 and Level-3 export bullets to match N9-X-03. **Basis:** this spec cites it for the names of the conformance levels, which are unchanged._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.5` → `@v0.6` on 2026-12-24. **Reviewed against** v0.6, which lists `pact/03`, `pact/06`, `pact/07` and the new versions of `eatp/09` and `pact/04` in the table after B-0, points to the new profiles, lets type `c` commit to another value where a profile says so, and amends B-0b for compacted runs and for emitters whose anchors one dispatcher key signs. **Basis:** the place of `origin` in each framing (B-7) and the rules of Section 6 that OA1 and OA5 use are unchanged._

_`eatp/08-algorithm-identifier.md` re-pinned `@v1.2` → `@v1.3` on 2026-12-24. **Reviewed against** v1.3, which accepts an implicit-v1 record at the start of a chain that has since moved to `alg_id` (D2a, §4.1 condition 3), and says how "previously" is judged in D2b and D2d. **Basis:** this spec inherits D3 (§3.2), which is unchanged, and leaves the acceptance of legacy records to that spec._

_`eatp/07-conformance.md` re-pinned `@v0.8` → `@v0.9` on 2026-12-24. **Reviewed against** v0.9, which extends the Level-2 and Level-3 export bullets to match N9-X-03. **Basis:** this spec cites it for the names of the conformance levels, which are unchanged._

_`eatp/03-operations.md` re-pinned `@v0.5` → `@v0.6` on 2026-12-24. **Reviewed against** v0.6, which stops a pattern of behavior from lowering the posture of a principal known to be a person (*Posture Transition Triggers*). **Basis:** this spec cites VERIFY and its levels, on which the check of an origin rests. Both are unchanged._

_`eatp/08-algorithm-identifier.md` re-pinned `@v1.3` → `@v1.4` on 2026-12-24. **Reviewed against** v1.4, which does not count a witness run by the Foundation for an adoption or first-v2 marker (D2c, §4.3). **Basis:** D3 (§3.2) and D1 (§3.4) are unchanged. §10 leaves everything about `alg_id` to EATP-08, legacy records included, so the limit on markers has nothing to change here._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.6` → `@v0.7` on 2026-12-25. **Reviewed against** v0.7, which says how an anchor's signature is made and written (B-7(i)) and what `lineage_hash` covers (B-7(j)), and closes the signed members of Genesis, Delegation, Constraint Envelope and Capability Attestation records that carry its new format marker (LR-1 to LR-7). **Basis:** the place of `origin` in each framing (B-7) and the rules of Section 6 that OA1 and OA5 use are unchanged. A marked delegation (LR-2) and a trace admit `origin` as OA3 and OA5 place it, and OA-V12 tests both._

_`eatp/07-conformance.md` re-pinned `@v0.9` → `@v0.10` on 2026-12-25. **Reviewed against** v0.10, which names SIG-1 to SIG-5 of `eatp/08`, and B-7(j) and the format marker of `eatp/02`, at Levels 1 and 2. **Basis:** this spec cites it for the names of the conformance levels, which are unchanged._

_`eatp/08-algorithm-identifier.md` re-pinned `@v1.4` → `@v1.5` on 2026-12-25. **Reviewed against** v1.5, which says what an Ed25519 signature covers, how it is checked and how it is written (§3.5, SIG-1 to SIG-5), adds three error codes and vectors V10 to V12, and has D2a read the date of a Genesis Record from `created`. **Basis:** D3 (§3.2) and D1 (§3.4) are unchanged. SIG-1 to SIG-3 now fix the signature that covers an origin, and OA-V12 uses that form. SIG-5 separates kinds of record by their members, and `origin` is not one that it bars._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.7` → `@v0.8` on 2026-12-25. **Reviewed against** v0.8, which fixes the form in which a party proves that it holds a key (KP-1 to KP-6), has a delegator obtain that proof before it names a new key in a marked delegation (KP-5), lets `delegate_key` name the key of an agent that signs only such proofs, and says who may issue a Capability Attestation for an agent (LR-7, *Who may attest*). **Basis:** Section 6, the place of `origin` in each framing (B-7) and in a marked delegation (LR-2) are unchanged. A possession proof carries no origin._

_`eatp/07-conformance.md` re-pinned `@v0.10` → `@v0.11` on 2026-12-25. **Reviewed against** v0.11, which has Level 1 make and check possession proofs as `eatp/02` KP-1 to KP-5 state, and has Levels 1 and 2 apply *Who may attest* of its LR-7. **Basis:** this spec cites it for the names of the conformance levels, which are unchanged._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.8` → `@v0.9` on 2026-12-25. **Reviewed against** v0.9, which lists the profile of `caller_refusals` and the new versions of `eatp/06`, `pact/04` and `interoperability/02` in the table after B-0 and under *Profiles*. **Basis:** Section 6 and the place of `origin` in each framing (B-7) and in a marked delegation (LR-2) are unchanged._

## 0.1 Errata summary (v1.0.1)

v1.0.1 is a **documentation-grade erratum**. It originates no requirement, changes no conformance vector, and alters no byte contract. It makes editorial corrections to the header and §9. The byte contract is the arbiter (§2).

### 0.1.1 Errata summary (v1.1)

This is a MINOR erratum over v1.0.1. `eatp/02-trust-lineage-chain.md` v0.4 B-7 fixes the signed layout of an Audit Anchor and allows two framings. This version says where `origin` sits in each.

| Erratum | Defect in v1.0.1 | Resolution in v1.1 |
| --- | --- | --- |
| E1 (`origin` in substrate framing) | OA2 and OA4 insert `origin` into "the canonical pre-image object". In substrate framing that object is a closed wrapper with three members and has no place for it. | OA2 and OA4 insert it into `event_payload.anchor`. |
| E2 (`subject_hash` on an Audit Anchor) | §10 describes `subject_hash` as a member of an Audit Anchor. B-7 does not list it, and rejects any member it does not list. | §10 and OA-V7 exclude an Audit Anchor under `eatp-record-1`. |
| E3 (the declared-origin object under B-7(d)) | Nothing says how `eatp/02` B-7(d), which lists the unsigned members of an Audit Anchor, treats the declared origin. | §3.4: it is unsigned and used only as OA4 states. It is not detachable. |

The bytes of a record in any other layout do not change. `eatp/02` cites OA2 and OA4 and is published with this version.

### 0.1.2 Errata summary (v1.2)

This is a MINOR erratum over v1.1. No signed byte changes.

| Erratum | Defect in v1.1 | Resolution in v1.2 |
| --- | --- | --- |
| E4 (where the declared origin is) | OA4 has the verifier read the object that the record carries, and no clause names the member. A verifier could not find it, and then treated the record as stripped. | §3.4 names it `declared_origin`. |
| E5 (nothing to test against) | No vector held an origin, a key and a signature. | OA-V12. |

**What an existing deployment must do.** In this order: verifiers read `declared_origin` beside the name they read today; emitters then write it; holders MAY rename the member on stored records, because it is not signed.

## 1. Scope

EATP signed evidence and audit records (Delegation Records, Audit Anchors, and any signed action-trace record per `eatp/02-trust-lineage-chain.md@v0.9` and `eatp/03-operations.md@v0.6`) prove the **integrity** of the record the signer constructs: a valid signature attests that the signed bytes have not been altered since signing. They do **not** today prove that the agent-declared action-trace is bound to the **human instruction or authority that originated it**. The signature covers the record the agent itself assembles and signs, so a well-formed **fabricated** trace — a matching trace structure, a fresh valid signature under the agent's own key, and an **arbitrary declared origin** — passes signature verification. Nothing in the signed pre-image binds the declared trace to a real originating instruction.

This specification adds **origin authentication**: a rule that binds the identity of the originating instruction **into the canonical signing pre-image**, so that a trace whose declared origin does not match the origin the signature actually covers fails verification. It specifies:

1. how the origin hash is derived (OA1);
2. how it is bound into the pre-image as a JCS canonical-JSON key, not a raw-byte suffix (OA2);
3. byte-exact backward compatibility for records that declare no origin (OA3);
4. the verifier's derive-from-declared-origin rule that defeats a post-sign swap or graft, and fails closed on a strip (OA4); and
5. the origin overlay for the reasoning-trace signature, primarily the JSON-object case and, where a deployment uses one, a domain-separated hash-chain case (OA5).

This spec aligns EATP with **MAS SAFR v1.0** (SAFR = **Safeguards for Agentic Finance at Runtime**; MAS white paper, July 2026) **Building-block BH3**, which calls for the agent-declared action-trace to be authenticated against its origin, not merely recorded as what the agent reported. SAFR v1.0 is a non-binding white paper (it specifies / recommends); this spec is the EATP-side normative encoding that makes the property cryptographically enforceable. (BH3 is rendered here as a paraphrase, not a verbatim quotation; see §9.)

### Out of scope

- The **content** or schema of the originating-instruction object itself (the "origin"). This spec treats the origin as an opaque JCS-canonicalizable object and binds a hash of it; what fields an origin carries is defined by the deployment and by upstream instruction-provenance standards, not here.
- **Who** is authorized to be an origin (authorization is EATP trust-lineage and PACT envelope concerns, `eatp/02-trust-lineage-chain.md@v0.9`, PACT-05); this spec authenticates the _binding_, not the _authority_.
- The signature and hash **algorithms** for the record signature (governed by EATP-08; this spec is algorithm-agnostic for the outer record signature and rides whatever `alg_id` the record carries). Note the origin hash itself is always SHA-256 (OA1), like its `reasoning_trace_hash` / `subject_hash` siblings.
- Transport and storage of the declared origin object, apart from the name of the member that carries it (OA4). The rest is implementation-defined; this spec specifies the pre-image contract, not the wire envelope that carries the origin object alongside the record.

## 2. Motivation

Three properties are absent from the pre-origin-auth signing pre-image:

1. **No origin binding.** The signature attests integrity of the agent-assembled record. An agent (or an attacker holding the agent's key) can assemble a trace declaring any origin and sign it; verification passes. SAFR BH3 names exactly this gap: authentication against origin, not merely a record of what the agent reported.
2. **No strip/swap resistance for the declared origin.** Even where a record _carries_ a declared-origin object, if that object is not folded into the signed bytes, an intermediary can replace or remove it after signing without invalidating the signature — the origin is unauthenticated metadata riding alongside an authenticated record.
3. **No cross-SDK byte agreement.** Two independent implementations that each "bind the origin" by an ad-hoc mechanism (one concatenates bytes after the JSON, another nests a field) produce different signed bytes for identical inputs, so a record signed by one fails under the other. Independent implementations with matching semantics need a single pinned byte contract.

The byte contract below closes all three. The **byte contract is the arbiter**, not any one implementation. (The three OA1 resource bounds and the OA5 hash-chain tag are separate from this byte contract — see §3.1 and §3.5.)

## 3. Byte contract (OA1–OA5)

### 3.1 OA1 — Origin hash derivation

Let `origin` be the originating-instruction object the record declares. The **origin hash** is:

```
origin_hash = SHA-256( JCS-canonical-bytes( origin ) )
```

`origin_hash` is **always SHA-256**, independent of the record's `alg_id`. It is rendered for binding (OA2) as the lowercase-hex string `sha256:<64-lowercase-hex>` — the same `sha256:<hex>` rendering EATP uses for `reasoning_trace_hash` (`eatp/02-trust-lineage-chain.md@v0.9` §6) and EATP v3 `subject_hash` (§5). Origin hash rides SHA-256 for the same reason those two component hashes do: it is an internal component of _this_ record's own pre-image, computed by this record's signer and re-checked by this record's verifier — it never crosses a record boundary, so the EATP-08 D1 parent's-algorithm rule (which governs a _parent's_ hash across a chain ref) does not reach it. A future hash-agility migration retires `origin_hash`, `reasoning_trace_hash`, and `subject_hash` uniformly, as one decision, not per-record via `alg_id`.

**Canonicalization regime — full RFC 8785.** The origin is canonicalized under **full RFC 8785**, including RFC 8785 number canonicalization (floats permitted). This matches the sibling `subject_hash` (EATP v3 §5), which requires full RFC 8785 precisely because an external instruction/subject object may carry arbitrary JSON including non-integer numbers. The origin is NOT restricted to the EATP no-float sort-keys subset that `eatp/02-trust-lineage-chain.md@v0.9` §6 permits for the reasoning trace; §10 records this deliberate parity with `subject_hash`. Conformance MUST include RFC 8785 float-canonicalization vectors for `origin` (aligned with the `subject_hash` float vectors).

**Origin equality is _canonical_ equality (numeric-identity caveat).** Because canonicalization is deliberately non-injective over numbers, two origin objects that differ only in a **canonically-equivalent number** produce identical canonical bytes and therefore the identical `origin_hash`: `{"n":1}` / `{"n":1.0}` / `{"n":1e0}` are one origin; `-0` and `0` are one origin; and, under RFC 8785 / I-JSON, two distinct integers **above 2⁵³** that round to the same IEEE-754 double are one origin. This is a property of canonicalization, not of SHA-256. Consequently, **security-relevant origin identity MUST NOT be carried in a raw number**: an origin whose identity distinguishes instructions by a numeric field above 2⁵³, or by float precision, is not reliably bound. Implementations and deployments **MUST** encode any identity-bearing origin field as a **string** (or a number ≤ 2⁵³ used only where exact-integer semantics hold). §8 states the guarantee accordingly; OA-V9 exercises the collision pairs so an implementation cannot silently treat two canonically-equal origins as distinct.

**Bounds (fail-closed), three of them.** Implementations MUST enforce all three, in order:

1. A **raw-input** byte bound `ORIGIN_MAX_RAW_BYTES`, checked **before canonicalization**.
2. A **max nesting depth** `ORIGIN_MAX_DEPTH`, checked **during the raw parse** (before canonicalization). A byte bound alone does not bound depth — a few kilobytes of `[[[[…]]]]` drives a recursive canonicalizer to stack-exhaustion — so the depth cap is the actual protection for the canonicalizer, and an implementation MAY additionally use an iterative canonicalizer.
3. A **canonical** byte bound `ORIGIN_MAX_CANONICAL_BYTES`, checked **after canonicalization and before hashing**, so origin hashing cannot be turned into an unbounded-work vector.

If any bound is exceeded, the implementation MUST reject with `origin-oversize-rejected` (§7) and MUST NOT sign or verify — rejection is **fail-closed** (reject, never sign-and-hope). An origin that is not a valid JSON value canonicalizable under RFC 8785 (e.g. not an object, or malformed JSON) MUST be rejected with `origin-malformed` (§7).

**The three limits are implementation-defined; the requirement to enforce them is normative.** Unlike the byte-contract members (OA1 digest, OA2 key), these bounds gate _acceptance_ and never enter the signed pre-image, so two conforming implementations with _different_ limits still produce byte-identical signed records for every origin they both accept — the limits are therefore **not** part of the cross-SDK byte contract and need not match across SDKs. What is normative is that all three bounds exist, are checked in the stated order, and fail closed. This spec RECOMMENDS, as a safe default calibrated to typical instruction sizes:

| Bound                        | RECOMMENDED default | Rationale                                                                                             |
| ---------------------------- | ------------------- | ----------------------------------------------------------------------------------------------------- |
| `ORIGIN_MAX_RAW_BYTES`       | 65 536 (64 KiB)     | An originating instruction is a small structured object, not a document; 64 KiB is generous.          |
| `ORIGIN_MAX_DEPTH`           | 32                  | Well below the recursion ceiling of common canonicalizers; no legitimate instruction nests this deep. |
| `ORIGIN_MAX_CANONICAL_BYTES` | 65 536 (64 KiB)     | Bounds post-canonicalization work; set at parity with the raw bound.                                  |

A deployment MAY tighten or (with documented justification) loosen these; it MUST NOT omit any of the three. Where a deployment participates in a closed federation that requires identical accept/reject behavior across parties, that federation MAY additionally pin the three limits by profile — but that is a deployment-profile decision, not a requirement of this spec.

This rule is binding **OA1**. Cross-spec citation form: `binding OA1 from eatp/13-origin-authentication.md@v1.2`.

### 3.2 OA2 — Binding is a sorted canonical-JSON key, not a raw-byte suffix

When a record declares an origin, the signer MUST insert the member

```
"origin":"sha256:<64-lowercase-hex>"
```

**into the canonical pre-image object** before canonicalization. JCS lexicographic key ordering then places `origin` deterministically among the record's existing members. This is the **same mechanism every other signed field uses** (D3): reproduction across SDKs is "insert the key, canonicalize" — never an ad-hoc byte concatenation applied outside the JSON object.

Binding as a JSON key rather than a trailing-byte suffix is normative for two reasons. First, it inherits EATP-08 D3's JCS ordering unchanged, so any conforming implementation reproduces the bytes by the identical "insert-then-canonicalize" step it runs for every other member; a raw-byte suffix would be an out-of-JSON construction each implementation would have to reimplement identically by hand (the exact class of divergence D3 exists to prevent). Second, it composes: a record that also carries `alg_id` (EATP-08) and/or `subject_hash` (EATP v3, §5; see §10) canonicalizes with all conditional keys present, and JCS orders the whole set deterministically — there is no ordering interaction to specify pairwise.

**`origin` is a reserved pre-image member.** The member name `origin` is **spec-owned** in the signing pre-image: it is inserted by OA2 and derived by OA4, never carried as an independently-settable serialized field (OA4). A record type whose own signable member set already contains a member named `origin` for any other purpose would collide with the binding — the OA2 insertion would clobber it (or produce a duplicate member, which RFC 8785 forbids). An implementation therefore **MUST reject**, with `origin-member-reserved` (§7), any record whose signable member set already contains an `origin` member from a source other than this binding; it MUST NOT insert, clobber, or silently reinterpret a pre-existing `origin`. (Record types in the EATP suite do not use `origin` as a payload field; this rule reserves it so a future record type or an attacker-influenced payload cannot smuggle a value into the binding position.) OA-V11 exercises the rejection.

In substrate framing (`eatp/02-trust-lineage-chain.md@v0.9` B-7(b)), `origin` is inserted into `event_payload.anchor`, not at the top level of the signed object.

This rule is binding **OA2**. Cross-spec citation form: `binding OA2 from eatp/13-origin-authentication.md@v1.2`.

#### 3.2.1 Reference canonical form (illustrative)

For an evidence record whose signable member set is
`{record_id, agent_id, action_type, action_details, outcome, resource_consumed, timestamp, parent_record_id}`,
JCS orders the members lexicographically by UTF-16 code unit:

```
action_details < action_type < agent_id < origin < outcome
              < parent_record_id < record_id < resource_consumed < timestamp
```

so the inserted `origin` key sorts **between `agent_id` and `outcome`**:

```json
{
  "...": "...",
  "agent_id": "…",
  "origin": "sha256:<64-hex>",
  "outcome": "…",
  "...": "..."
}
```

This ordering is a **consequence of JCS applied to this member set**, not an independently-pinned position: the normative rule is OA2 (insert the key; JCS orders it). A different record type with a different member set places `origin` at whatever position JCS assigns for that set.

### 3.3 OA3 — Backward compatibility is byte-exact

A record that declares **no** origin inserts **no** `origin` key. Its canonical pre-image bytes are therefore **byte-identical** to the pre-origin-auth form. Every record signed before this spec — and every post-spec record that legitimately declares no origin — keeps verifying unchanged, and a verifier that predates this spec computes the identical pre-image for such a record.

This mirrors the EATP-08 implicit-v1 discipline (a record with no `alg_id` field is canonicalized without one, §3.4 D1) and the EATP v3 `subject_hash` discipline (present in the signed payload only when an external subject is anchored). Origin authentication therefore introduces **no** flag-day and **no** re-signing obligation: the property is opt-in per record, and its absence is indistinguishable at the byte level from a legacy record.

**Forward-compatibility asymmetry (expected, opt-in).** The symmetry runs one way. A no-origin record verifies under both an old and a new verifier (byte-identical pre-image). A _with-origin_ record does **not** verify under a pre-origin-auth verifier — that verifier reconstructs the no-key pre-image and the signature (over the with-key bytes) fails — and, at FULL level, an origin-bound `reasoning_signature` (OA5) does not verify under a pre-origin-auth FULL verifier. Both are the expected consequence of an opt-in binding: a relying party that wants to _trust_ origin authentication must run an origin-auth-aware verifier.

**No sunset of its own.** Because absence is byte-identical to the legacy form, OA introduces no implicit-vN acceptance window and no sunset clause. The deeper reason: unlike EATP-08 (where a stripped `alg_id` could force _alternate-algorithm_ semantics on a v2 payload, requiring the dated/witnessed/sunset envelope), an origin strip changes the _pre-image_ and so **fails closed against the record's own signature**; and origin is permanently **opt-in**, so absence is never a violation and there is no ambiguous legacy corpus to bound. This conclusion rests on origin remaining permanently opt-in: if a future deployment or spec _mandates_ origin on a record class, the presence-discriminator and sunset questions reopen (see the OA4 strip note and §8). Where an origin-bound record also participates in EATP-08's implicit-v1 / D2d transition population, the EATP-08 rules govern the `alg_id` surface unchanged; OA composes with them (§5).

This rule is binding **OA3**. Cross-spec citation form: `binding OA3 from eatp/13-origin-authentication.md@v1.2`.

### 3.4 OA4 — The verifier derives the origin hash from the origin the record itself declares

The `origin` key of OA2 exists **only in the transient signing pre-image bytes**. It is **not** an independently-settable serialized field of the record. What the record serializes is the **declared-origin object** itself (the opaque instruction object of OA1), carried alongside the record in its wire envelope.

The record carries that object in the member `declared_origin`, at the top level beside `signature`, in both framings and outside the signed object. The same object serves `reasoning_signature` (OA5). A signer MUST NOT put `declared_origin` in the signed bytes. A record issued before v1.2 may carry the object under another name, and a verifier MAY read it from where its emitter published. A record that carries it in two places, with different values, MUST be rejected with `origin-binding-mismatch`.

On verification, the verifier MUST:

1. Read the declared-origin object the record **itself** carries (never a separately-supplied wire field, never a caller-provided hash);
2. Recompute `origin_hash` from that object per OA1;
3. Reconstruct the pre-image by inserting `"origin":"sha256:<recomputed>"` per OA2; and
4. Verify the signature against the reconstructed pre-image.

In substrate framing, the verifier derives the origin hash in the same way and inserts it into `event_payload.anchor` before canonicalizing. A stored `event_payload.anchor` that already has an `origin` member MUST be rejected with `origin-member-reserved`.

On an Audit Anchor that carries `record_format`, the declared-origin object is an unsigned member used only as this clause states. It is not detachable: without it the signature does not verify, and the withheld rule of `eatp/02` B-7(d) does not apply.

Consequences:

- A **post-sign swap** of the declared origin (an intermediary replaces the origin object with a different one) recomputes a **different** `origin_hash`, yields a different pre-image, and the signature **FAILS** with `origin-binding-mismatch` (§7).
- A **post-sign graft** onto a legitimately no-origin record (an intermediary _adds_ an origin object to a record that was signed with no `origin` key) puts the verifier on the derive path; it reconstructs a **with-key** pre-image that the no-key signature does not cover, and the signature **FAILS** with `origin-binding-mismatch`.
- A **post-sign strip** of the declared origin (an intermediary removes the origin object to force the no-origin pre-image of OA3) leaves a record **byte-indistinguishable from a legitimately no-origin record**: the verifier reconstructs the **no-key** pre-image (OA3), which does not match the with-key bytes the signature covered, so **signature verification fails and the record is rejected** by the generic fail-closed signature check — the same way EATP v3 handles a stripped `subject_hash` (§5: "the signature mismatches, and the record is rejected"). It does **not** emit `origin-binding-mismatch`, because a stripped record carries no declared origin to derive from and is not affirmatively distinguishable from a legitimate no-origin record. See the strip/discriminator note below.
- A **fabricated trace** declaring an arbitrary origin the agent never received is exactly a record whose declared origin the signer hashed and signed; it is authenticated _as bound to that declared origin_. Fabrication is not prevented by cryptography alone — but the origin the trace is bound to is now **cryptographically fixed and non-repudiable**, so a fabricated origin is attributable and a swapped/grafted/stripped origin is detectable (as `origin-binding-mismatch` for swap/graft, as a fail-closed signature rejection for strip). This is the SAFR BH3 property: the trace is authenticated _against its origin_, not merely _as what the agent reported_.

**Strip vs. discriminator (honest limitation).** Unlike its sibling `subject_hash`, which carries an unsigned-but-fail-closed `schema_version` presence discriminator, origin has **no signed or fail-closed signal that a record was minted origin-bound**. Origin presence is signalled only by the strippable, unsigned wire object. The consequence is the one above: a _strip_ is caught by fail-closed signature mismatch (correct and safe) but is not _affirmatively attributable_ as a strip. This is acceptable while origin is opt-in (a stripped record is byte-identical to a legitimate no-origin record, so there is nothing to attribute). If a future deployment mandates origin on a record class, it MUST add a presence discriminator analogous to `schema_version` so that "origin-bound but no origin object" becomes an affirmative `origin-binding-mismatch`; that is out of scope for this opt-in spec.

This rule is binding **OA4**. Cross-spec citation form: `binding OA4 from eatp/13-origin-authentication.md@v1.2`.

### 3.5 OA5 — Reasoning-signature origin overlay

EATP records may carry an optional reasoning trace with its own `reasoning_signature`. Per `eatp/02-trust-lineage-chain.md@v0.9` §6 (Signing Strategy), the `reasoning_signature` pre-image in current EATP is the **JCS-canonical serialization of the `reasoning_trace` JSON object**. This is the **primary and authoritative** overlay case:

- **JSON-object pre-image (authoritative, matches `eatp/02` §6).** Origin binding is the OA2 key insertion applied to the reasoning-trace object: insert `"origin":"sha256:<hex>"` into the reasoning object before canonicalization. No new mechanism, no domain tag.

> **`[DISCREPANCY / anticipatory]` — hash-chain reasoning pre-image.** A deployment could build the reasoning-signature pre-image as a **raw domain-separated hash chain** rather than the `eatp/02` §6 JSON object. **No such hash-chain reasoning pre-image is defined in the published EATP spec** — `eatp/02` §6 specifies only the JCS-JSON-object form. The rule below is therefore **anticipatory / deployment-specific** and reserved; it MUST NOT be read as amending `eatp/02` §6, and it becomes a closed conformance requirement only once a named reasoning-chain construction is pinned in published EATP.

- **Hash-chain pre-image (anticipatory, reserved).** Where a deployment's reasoning-signature pre-image is a raw domain-separated hash chain, a JSON key cannot be inserted; the same `origin_hash` (OA1) MUST instead be bound as a **domain-separated suffix**:

  ```
  reasoning_preimage' = reasoning_preimage || REASONING_ORIGIN_DOMAIN || origin_hash
  ```

  where `origin_hash` is the 32 raw bytes of OA1 (not the `sha256:`-prefixed hex rendering; the hex rendering is used only for the JSON key of OA2), and `REASONING_ORIGIN_DOMAIN` is the **spec-defined, fixed-length domain-separation tag**:

  ```
  REASONING_ORIGIN_DOMAIN = "EATP-reasoning-origin-chain-v1"   (30-byte US-ASCII, no terminator)
  ```

Domain-separation for the hash-chain case:

1. The tag is a **fixed-length constant** (30 US-ASCII bytes) so that `preimage || tag || hash` admits no boundary ambiguity; this part is closed-form testable and normative. Additionally, `REASONING_ORIGIN_DOMAIN` SHOULD be distinct from and unconfusable with every other domain tag in the deployment's reasoning hash-chain construction — but because that construction is not defined in published EATP (the `[DISCREPANCY]` note above), "distinct from every other tag" cannot be a closed conformance MUST here; it becomes a normative MUST, with a runnable distinctness fixture, only once a named reasoning-chain construction is pinned. Until then it is deployment guidance. The tag value is spec-defined precisely so that when a hash-chain construction is later pinned, every implementation already agrees on the tag bytes.
2. The JSON-key binding and the hash-chain-suffix binding are **two encodings of the same `origin_hash`**, selected by the pre-image shape. A single pre-image MUST NOT carry both encodings of the origin binding.

A reasoning-overlay origin binding that is stripped or swapped fails by the same derive-from-declared-origin logic as OA4 (the verifier recomputes `origin_hash` from the declared origin and reconstructs the overlay); a swap/graft fails with `reasoning-origin-binding-mismatch`, a strip fails closed against the `reasoning_signature`.

This rule is binding **OA5**. Cross-spec citation form: `binding OA5 from eatp/13-origin-authentication.md@v1.2`.

## 4. Verification

A verifier presented with a signed record that carries a declared-origin object MUST:

1. **Size/shape gate (OA1).** Check the raw origin against the implementation's `ORIGIN_MAX_RAW_BYTES` and `ORIGIN_MAX_DEPTH`; if either is exceeded, emit `origin-oversize-rejected` and stop. Canonicalize under full RFC 8785; if not canonicalizable, emit `origin-malformed` and stop; if the canonical size exceeds `ORIGIN_MAX_CANONICAL_BYTES`, emit `origin-oversize-rejected` and stop.
2. **Derive (OA1/OA4).** Compute `origin_hash = SHA-256(canonical origin)`.
3. **Reconstruct (OA2/OA4).** Insert `"origin":"sha256:<origin_hash-hex>"` into the pre-image object (in substrate framing, into its `event_payload.anchor`) and JCS-canonicalize.
4. **Verify.** Check the record signature against the reconstructed pre-image. On mismatch (swap or graft), emit `origin-binding-mismatch`.
5. **Reasoning overlay (OA5), if a reasoning signature is present and FULL level applies.** For the authoritative JSON-object pre-image, apply step 3's key insertion to the reasoning object; for a deployment-specific hash-chain pre-image, append `REASONING_ORIGIN_DOMAIN || origin_hash`. Verify `reasoning_signature`; on mismatch (swap/graft) emit `reasoning-origin-binding-mismatch`.

A verifier presented with a record that carries **no** declared-origin object MUST reconstruct the **no-key** pre-image (OA3) and verify exactly as a pre-origin-auth verifier would. It MUST NOT synthesize an empty or default origin key (doing so would break byte-identity with the legacy form and fail every legacy signature). A _stripped_ record reaches this path and fails the generic signature check (OA4 strip consequence) — a fail-closed rejection, not `origin-binding-mismatch`.

**Origin authentication holds only where the record signature is verified — i.e. at FULL.** The verification-gradient interaction follows `eatp/03-operations.md@v0.6` §VERIFY: origin binding is checked as part of the record-signature check, so a swap/graft is caught **only** where full record-signature verification runs (FULL level; and STANDARD only insofar as a given deployment's STANDARD performs the signature check). At QUICK (hash/expiry only) origin binding is **not** checked and a swapped, grafted, or stripped origin is **not** detected. Therefore: a relying party that requires origin integrity **MUST** verify at FULL; it MUST NOT rely on origin authentication from a QUICK (or signature-skipping STANDARD) result. §8 states this as a security bound, and §1/§8's "fails verification" claims are scoped to FULL. The reasoning-overlay origin check (OA5) rides the existing FULL-level reasoning-signature check.

## 5. Backward compatibility and composition

- **With legacy records (OA3).** Byte-identical when no origin is declared; no re-signing, no flag-day, no sunset window. Forward-compat is one-way (§3.3): a with-origin record needs an origin-auth-aware verifier.
- **With EATP-08 (`alg_id`).** OA rides whatever `alg_id` the record's outer signature uses; the origin hash itself is always SHA-256 (OA1). A record carrying both `alg_id` and `origin` canonicalizes with both keys in JCS order (OA2). An EATP-08 implicit-v1 / D2d record MAY additionally bind an origin; the EATP-08 rules govern the `alg_id` surface and OA governs the `origin` surface independently — neither reinterprets the other.
- **With EATP v3 (`subject_hash`).** See §10. Both are conditional pre-image keys; a record may carry neither, either, or both, and JCS orders whatever is present. Both use full RFC 8785 (float-safe), a deliberate parity.
- **Cross-spec citation versioning.** Any amendment to OA1–OA5 MUST emit a follow-up amendment-issue listing every citing spec for re-validation (the EATP-08 §8 cross-spec-dependency discipline). This spec inherits `binding D3 from eatp/08-algorithm-identifier.md@v1.5`; if EATP-08 amends D3's canonical-form surface, this spec MUST re-pin or confirm it is unaffected.

## 6. Conformance vectors

A conformant implementation MUST pass OA-V1 through OA-V6 and OA-V8 through OA-V12 at the **Conformant** level; OA-V7 (compose) is required at **Complete** level. The OA1-bound vectors (OA-V5, OA-V10) assert **fail-closed rejection at the implementation's configured bound**, not a specific pinned size — an implementation passes by rejecting an origin that exceeds _its own_ limit, per §3.1.

### OA-V1: origin-bound round-trip

**Inputs**: A record declaring a well-formed origin, signed with the OA2 key inserted. Include a float-bearing origin fixture (full RFC 8785, OA1).
**Expected**: `verify` returns success; the verifier's recomputed `origin_hash` matches the signed key; the float fixture canonicalizes identically across SDKs.

### OA-V2: no-origin byte-identity

**Inputs**: A record declaring no origin, plus the byte-identical record as produced by a pre-origin-auth signer.
**Expected**: Both canonicalize to identical bytes (OA3); both verify; an EATP-13 verifier and a pre-EATP-13 verifier agree on the pre-image.

### OA-V3: origin-strip attack (fail-closed)

**Inputs**: A legitimately origin-bound record `R`; an attacker removes the declared-origin object.
**Expected**: `verify(R')` reconstructs the no-key pre-image, which does not match the signed bytes; **signature verification fails and the record is rejected** (generic fail-closed rejection). A stripped record is byte-indistinguishable from a legitimate no-origin record, so the code is a signature failure, NOT `origin-binding-mismatch` (OA4 strip consequence).

### OA-V4: origin-swap attack

**Inputs**: A legitimately origin-bound record `R`; an attacker replaces the declared origin with a different well-formed origin.
**Expected**: The recomputed `origin_hash` differs; MUST emit `origin-binding-mismatch`.

### OA-V5: oversized / malformed origin fail-closed

**Inputs**: (a) A record whose raw origin exceeds the implementation's `ORIGIN_MAX_RAW_BYTES`; (b) a record whose canonical origin exceeds the implementation's `ORIGIN_MAX_CANONICAL_BYTES`; (c) a record whose origin is not RFC-8785-canonicalizable (e.g. not a JSON object).
**Expected**: (a) and (b) MUST emit `origin-oversize-rejected`; (c) MUST emit `origin-malformed`. None is signed or accepted; all fail closed. (The fixture sizes the input relative to the implementation's configured bounds, per §3.1.)

### OA-V6: reasoning-overlay origin binding

**Inputs**: (required) A record whose `reasoning_signature` uses the authoritative JSON-object pre-image (`eatp/02` §6), origin-bound by OA2 key insertion into the reasoning object, plus an attacker variant that swaps/grafts the declared origin. (conditional) If the deployment defines a hash-chain reasoning pre-image, the OA5 suffix variant plus a fixture asserting `REASONING_ORIGIN_DOMAIN` is distinct from every other tag in the construction.
**Expected**: The clean record's `reasoning_signature` verifies; the swap/graft variant MUST emit `reasoning-origin-binding-mismatch`; a strip fails closed. The hash-chain sub-case is required only for deployments that define that pre-image.

### OA-V7: composition (Complete only)

**Inputs**: A record carrying `alg_id` (EATP-08) **and** `origin` (OA2) **and** `subject_hash` (EATP v3), all three conditional keys present. The record is not an Audit Anchor under `eatp-record-1`, which has no `subject_hash` (§10).
**Expected**: JCS orders all keys deterministically; `verify` succeeds. Tampering with any one of the three keys is detected: a **swap/graft** of the origin emits `origin-binding-mismatch`; a **strip** of any key fails closed via the generic record-signature check (per OA4 / OA-V3 — a strip is NOT that key's own affirmative code). No key masks another key's tamper. Confirms the three conditional pre-image keys compose without pairwise ordering rules. If EATP v3 finalizes, this becomes a joint conformance fixture.

### OA-V8: origin-graft attack

**Inputs**: A legitimately no-origin record (signed with no `origin` key); an attacker adds a well-formed declared-origin object.
**Expected**: The verifier takes the derive path, reconstructs a with-key pre-image the no-key signature does not cover; MUST emit `origin-binding-mismatch`. (Distinct from OA-V3 strip and OA-V4 swap.)

### OA-V9: numeric-identity canonical collision

**Inputs**: Pairs of origins that are byte-distinct but canonically equal under RFC 8785 — `{"id":1}`/`{"id":1.0}`, `{"id":-0}`/`{"id":0}`, and two distinct integers above 2⁵³ that round to the same IEEE-754 double.
**Expected**: Each pair produces the **identical** `origin_hash` and the identical pre-image; a record bound to one member of a pair verifies when presented with the other. This is the documented canonical-equality property (OA1), NOT a bypass: it confirms an implementation treats canonically-equal origins as one origin (and, by the OA1 rule, that identity-bearing fields are string-encoded, not raw numbers). A conformance harness asserts the equality and flags any implementation that reports the pair as distinct origins.

### OA-V10: deep-nesting fail-closed

**Inputs**: A small (few-KB) origin of extreme nesting depth (`[[[[…]]]]`) exceeding the implementation's `ORIGIN_MAX_DEPTH`.
**Expected**: MUST emit `origin-oversize-rejected` at the pre-canonicalization depth check; the canonicalizer MUST NOT be driven to stack-exhaustion. (Guards the DoS the raw byte bound alone does not close.)

### OA-V11: reserved-member collision

**Inputs**: A record whose signable member set already contains an `origin` member from another source, presented for origin-bound signing/verification.
**Expected**: MUST emit `origin-member-reserved` (OA2); the implementation MUST NOT clobber, duplicate, or reinterpret the pre-existing `origin`.

### OA-V12: signature-known-answer

**Inputs**: The origin below. Its canonical bytes are the text, and its hash is `sha256:e07fcbf67eaf485664f7bbdbd4c5d68b22e590e22e05309c87d196c67b9fb774`. The records are fixtures of `eatp/02`, each with this object in `declared_origin` and `origin` inserted in the signed bytes. The keys are the test keys printed there.

```json
{"instruction_id":"instr-2027-01-03-0001","issued_by":"role:board-01","text":"Pay approved supplier invoices up to SGD 15 000."}
```

| Record | Key | Bytes | SHA-256 | Signature |
| --- | --- | --- | --- | --- |
| Second marked Delegation Record | board | 631 | `06b80ceef6262734883033dc22ae6b1d5e3eae61e2b6f3a06c591968105678d2` | `F6mi2X03t49A/xa3vj8OpqtZ8o8ogGSwrrz+GSoZbJAkByLLLendHzrZZ7QVjNLPSNZi0NVy649nq4VxyKuSDA==` |
| `action_outcome`, native | signer | 960 | `03c286c9f9a3c3168426a74b5d008e9c8e63486c6f4bbc1c75917bcae6302e2e` | `avHIMU1h+mOi4GX376u4hVimJQNhIwvVEJPn4K25/X2A2EOSaY4Rb68/G+33A4tUpfLuz3OOlxHWyz7q8cfVCg==` |
| `action_outcome`, substrate | signer | 888 | `e671f638774bc9b86c7382c12af2d7981e509a9497002ce15ee2aa505fb40a48` | `LD9ABlhpXuaDq6/8C+9e8ZC3OpyDB1RjOpqjTA/RVHIectEpVmLDeSklebZXXzCxs3VZKilm65PxNdPHEatHAA==` |
| The reasoning trace of the lineage vector, whose signature is `reasoning_signature` | signer | 274 | `efcf718ae45c2b9efae81371c4558665c0cf1e7b5e37f5f853b7ec4dbe4343ba` | `KOwHSXVQ6OT8DKkcV+xIe8SNcdk6+TrwbJDZISngvD7ef+4I/oZgHvlx8mWpfb67xMyJMoo9Bz7Ga/h8sv+lBg==` |

The signed bytes of the first are:

```json
{"alg_id":"eatp-v1","chain_ref":"sha256:2ed67c0c2972afdd230ae8f81927163b6ba531e78d94167700ba45b0afcf429f","constraints":{"financial":{"currency":"SGD","max_transaction_amount":15000},"temporal":{"valid_until":"2027-07-01T00:00:00Z"}},"created":"2027-01-03T00:00:00Z","delegate":"role:ops-07","delegate_key":null,"delegation_depth":1,"delegator":"role:board-01","dimension_scope":["financial","temporal"],"origin":"sha256:e07fcbf67eaf485664f7bbdbd4c5d68b22e590e22e05309c87d196c67b9fb774","reasoning_required":true,"reasoning_trace_hash":null,"record_format":"eatp-lineage-1","scope":["payments.transfer"],"type":"delegation_record"}
```

**Expected**: Every signature is accepted. With the origin changed, each record gives `origin-binding-mismatch`, and the trace `reasoning-origin-binding-mismatch`. With `declared_origin` removed, the signature fails. A record whose stored members include `origin` gives `origin-member-reserved`.

## 7. Error codes

The following error codes are normative. An implementation MUST emit one of these when the corresponding failure occurs. (A **strip** of a declared origin does not have its own code: it is caught by the generic fail-closed record-signature check, OA4 / OA-V3.)

| Code                                | Meaning                                                                                                                                                                                               |
| ----------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `origin-binding-mismatch`           | A **present** declared origin's recomputed `origin_hash` does not match the origin the signature covers — a post-sign **swap** or **graft** (OA4).                                                    |
| `origin-oversize-rejected`          | The raw or canonical declared-origin size, or its nesting depth, exceeds the implementation's `ORIGIN_MAX_RAW_BYTES` / `ORIGIN_MAX_CANONICAL_BYTES` / `ORIGIN_MAX_DEPTH`; rejected fail-closed (OA1). |
| `origin-malformed`                  | The declared origin is not a valid JSON value canonicalizable under RFC 8785 (OA1).                                                                                                                   |
| `origin-member-reserved`            | The record's signable member set already contains an `origin` member from another source, colliding with the reserved binding member (OA2).                                                           |
| `reasoning-origin-binding-mismatch` | The reasoning-overlay origin binding (OA5) recomputed from a present declared origin does not match — a swap or graft on the reasoning overlay.                                                       |

## 8. Security considerations

- **What OA does and does not prevent.** OA makes the origin a trace is bound to **cryptographically fixed and swap/graft/strip-evident at FULL verification** (see the two bounds below). It does **not**, by cryptography alone, prevent an agent that holds its own signing key from _fabricating_ a trace declaring an origin it never received — no signature scheme can, because the fabricator controls the key. What OA guarantees is that the fabricated origin is **attributable** (the signer signed _that_ origin) and that a _third party_ cannot alter the origin of a genuine trace undetected. This is precisely the SAFR BH3 scope: authentication against origin, not proof of good faith.
- **Guarantee bound 1 — FULL only.** Origin binding is enforced only where the record signature is verified (FULL; and STANDARD only where it performs the signature check). At QUICK, a swapped/grafted/stripped origin is **not** detected. The "fixed / evident" guarantee is scoped to FULL; a relying party needing origin integrity MUST verify at FULL (§4).
- **Guarantee bound 2 — canonical identity.** Origin equality is _canonical_ equality (OA1): two origins that canonicalize identically are one origin, so identity carried in a raw number ≥ 2⁵³ or in float precision is not reliably distinguished. Security-relevant origin identity MUST be string-encoded (OA1); OA-V9 exercises the collision pairs. This is a canonicalization property, not a SHA-256 weakness.
- **Strip resistance, the missing discriminator, and error-code forensics.** OA4's derive-from-declared-origin rule makes a _swap_ or _graft_ an affirmative `origin-binding-mismatch`. A _strip_ is caught fail-closed by the record signature but is not affirmatively attributable, because origin — unlike `subject_hash` with its `schema_version` — carries no signed presence discriminator (OA4 note). This is safe while origin is opt-in (a stripped record equals a legitimate no-origin record); a deployment that _mandates_ origin MUST add a discriminator. **Because the attacker chooses whether to strip (→ generic signature failure) or swap/graft (→ `origin-binding-mismatch`), the specific error code is NOT a reliable forensic discriminator of attacker intent** — every origin tamper is rejected, but operational monitoring MUST NOT treat the presence/absence of `origin-binding-mismatch` as a trustworthy signal of which manipulation occurred.
- **DoS via oversized or deeply-nested origin.** OA1's three fail-closed bounds — raw bytes (pre-canonicalization), **max depth** (pre-canonicalization), and canonical bytes (pre-hashing) — prevent an oversized origin from exhausting the canonicalizer or the hasher. The **depth** bound is the one that actually protects a recursive canonicalizer (a byte bound does not bound nesting); all three MUST be enforced in that order. The specific limits are implementation-defined (§3.1) — a relying party in a closed federation that needs identical accept/reject behavior across parties pins them by profile — but every conforming implementation enforces all three, so the DoS surface is closed regardless of the exact limit chosen.
- **Domain separation (OA5 hash-chain case).** A reasoning-overlay origin suffix that shared a tag with another chain segment would admit a tag-confusion attack. The distinct, fixed-length `REASONING_ORIGIN_DOMAIN` (spec-defined, §3.5) closes this; the tag MUST NOT collide with any existing reasoning-chain tag once such a construction is pinned. The authoritative JSON-object overlay has no domain tag and no such concern.
- **Composition safety.** Because origin binding is a JCS key (OA2), it composes with `alg_id` and `subject_hash` with no pairwise ordering rule; JCS totally orders the key set. The composition vector (OA-V7) asserts no key masks another's check.

## 9. Cross-references

- `eatp/08-algorithm-identifier.md@v1.5` — JCS canonical form for signed records (binding D3, inherited). (EATP-08 v1.2 amends D1 at §3.4 and the re-signing advice at §7.3, v1.3 and v1.5 amend D2a at §4.1, and v1.4 amends D2c at §4.3. D3, at §3.2, is unchanged.)
- `eatp/02-trust-lineage-chain.md@v0.9` §6 — reasoning traces, `reasoning_trace_hash`/`reasoning_signature` (JCS over the reasoning JSON object), the `sha256:<hex>` rendering OA1 reuses.
- `eatp/03-operations.md@v0.6` — VERIFY operation and the verification gradient OA §4 rides.
- `eatp/07-conformance.md@v0.11` — conformance levels (Compatible / Conformant / Complete).
- EATP v3.0 draft, not yet published (`subject_hash`, external-subject anchoring) — the sibling conditional pre-image key (§10); full-RFC-8785 float precedent and `schema_version` discriminator.
- **MAS SAFR v1.0 (Safeguards for Agentic Finance at Runtime), July 2026, Building-block BH3** — the origin-authentication recommendation this spec encodes. SAFR v1.0 is a non-binding white paper (specifies / recommends). BH3 is rendered in §1/§2 as a paraphrase, not a verbatim quotation; a deployment quoting BH3 verbatim MUST verify the exact string against the MAS primary document.
- RFC 2119, RFC 8174 — normative keyword conventions.
- RFC 8785 — JSON Canonicalization Scheme (JCS).
- RFC 8032 — Ed25519. FIPS 180-4 — SHA-256.

## 10. Composition with EATP v3 `subject_hash` (informative)

The EATP v3.0 draft adds a conditional `subject_hash` to the Audit Anchor signing payload — present only when an external governed artifact is anchored, byte-identical to v2.2 when absent. `subject_hash` and `origin` are **orthogonal and complementary** conditional pre-image keys:

An Audit Anchor under `record_format` `"eatp-record-1"` MUST NOT carry `subject_hash`, because `eatp/02-trust-lineage-chain.md@v0.9` B-7 does not list it. Adding it there needs a new `record_format` value. What follows applies to other records, and to Audit Anchors without `record_format`.

- `subject_hash` binds a record to the **external artifact it governs** (what the action was _about_).
- `origin` binds a record to the **instruction that originated it** (what the action _came from_).

Both are inserted as JCS keys into the same canonical pre-image and ordered by JCS with no pairwise rule (OA2). Both use full RFC 8785 (float-safe) — a deliberate parity (OA1). A record may carry neither, either, or both; OA-V7 exercises all-three-present. Should EATP v3 and this spec both finalize, the two specs SHOULD cross-cite at a shared version pin, the float-canonicalization regime SHOULD be reconciled jointly, and the composition vector OA-V7 becomes a joint conformance fixture. This section is informative; the normative composition contract is OA2 (insert the key; JCS orders it) applied independently to each conditional key.

---

## Annotations

- **Why origin_hash is always SHA-256 (OA1).** It is an internal component of this record's own pre-image — computed by the signer, re-checked by the verifier, never crossing a record boundary — so the EATP-08 D1 parent's-algorithm rule (a cross-record constraint) does not reach it. Its two siblings, `reasoning_trace_hash` and `subject_hash`, are fixed SHA-256 for the identical reason. Tying it to the record's `alg_id` would have created a latent cross-SDK divergence the moment a second hash family goes Active; fixing it removes that seam and lets all three component hashes migrate together.
- **Why full RFC 8785, not the no-float subset (OA1).** The origin is an arbitrary external instruction object, exactly like the external subject that `subject_hash` binds — and EATP v3 adopts full RFC 8785 for `subject_hash` precisely so a float-bearing subject is not rejected. Restricting origin to the reasoning-trace no-float subset would reject valid instructions and diverge from the sibling key it composes with; full RFC 8785 keeps the two float-safe and identical.
- **Why the resource bounds are implementation-defined, not cross-SDK-pinned (OA1).** The three DoS bounds gate _acceptance_ and never enter the signed bytes, so two SDKs with different limits still produce byte-identical signed records for every origin both accept — a single pinned constant would over-specify the byte contract with a value that byte-agreement does not need. What byte-agreement _does_ need (the digest, the key insertion, the ordering) is pinned; what it does not (the local reject threshold) is left implementation-defined with a recommended default. This is the same distinction EATP draws between a signed field and a verifier's local policy.
- **Why a JSON key, not a byte suffix (OA2).** The whole point of inheriting D3 is that any conforming implementation runs "insert member → JCS-canonicalize" for `alg_id`, `subject_hash`, and every other field. Binding origin the same way means it reproduces the bytes with code it already has; a raw-byte suffix would be a bespoke out-of-JSON step each implementation writes by hand — the exact divergence class D3 was written to kill.
- **Why byte-exact backward compat (OA3) matters.** It is what lets origin authentication ship with no flag-day: absence of the key is indistinguishable from a legacy record at the byte level, so every prior signature still verifies and adoption is opt-in per record. The forward direction is deliberately one-way — trusting origin auth requires an origin-auth-aware verifier.
- **Why derive-not-serialize (OA4) is the load-bearing decision, and why strip differs from swap.** Making the `origin` key a pure function of the declared object — existing only in transient signing bytes — removes the seam an attacker would exploit to present one origin while the signature covers another: a _swap_ or _graft_ recomputes a different key and is an affirmative `origin-binding-mismatch`. A _strip_ is different only because a stripped record is byte-identical to a legitimate no-origin record; it is caught fail-closed by the record signature but cannot be _attributed_ as a strip without a presence discriminator (which opt-in origin deliberately omits, matching how `subject_hash`'s `schema_version` would be needed if origin were mandated).
- **Why the reasoning overlay is mostly the JSON case (OA5).** The published EATP reasoning signature (`eatp/02` §6) is a JCS JSON object, so origin binding there is just the OA2 key insertion — no new mechanism. The hash-chain suffix rule is anticipatory and reserved: it covers a reasoning pre-image shape the published spec does not define, so its tag is spec-defined ahead of any consumer to guarantee cross-SDK agreement the day a hash-chain construction is pinned, rather than presented as inherited.
- **Why the numeric-identity and depth fixes matter (OA1).** Full RFC 8785 is right for float-safety and `subject_hash` parity, but canonicalization is non-injective over numbers — so the honest guarantee is _canonical_ equality, and identity-bearing fields must be strings, not raw large integers/floats (OA-V9). Separately, a byte bound never bounds nesting depth, so a few-KB deeply-nested origin could stack-exhaust a recursive canonicalizer; the explicit depth cap (OA-V10) is the real protection.
