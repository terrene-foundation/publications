# PACT-03: Knowledge Clearance and the Verification Gradient

**Status**: Published
**Version**: 1.1
**Date**: 2026-12-25
**Supersedes**: v1.0 (2026-12-24)
**License**: CC BY 4.0
**Editor**: Terrene Foundation Standards Working Group
**Inherits**: `binding D5 from eatp/11-posture-store.md@v1.5` (the `effective_posture` function and its per-dimension resolution); the classification vocabulary, PACT-canonical ordinals, and ordinal-only comparison semantics of `pact/05-envelope-schema.md@v1.7` §4.1–§4.2 (N7-C-01, N7-C-02); the signed layout of an Audit Anchor and the profile conventions of `eatp/02-trust-lineage-chain.md@v0.9` Element 5 (B-0 to B-7)
**Composes with**: `pact/04-mcp-governance-enforcer.md@v1.12` (per-call envelope resolution, which consumes the effective clearance this spec computes); `pact/01-accountability-grammar.md@v1.2` (D/T/R grammar and positional addressing) and `pact/02-operating-envelope.md@v1.2` (operating-envelope delegation)

---

## Amendment summary (v1.1)

A MINOR amendment, released with `pact/04` v1.11. No reason code, profile, member or fixture changes.

| Change | Gap in v1.0 | Resolution in v1.1 |
| --- | --- | --- |
| **K1** (a result given after the approval) | §6.5 let an approval count only when it arrives. A result that is kept and collected later would have needed a new approval each time. | *A held access* lets the same approval count again. Every other step is run again. New vector KC-V21. |

**What an existing deployment must do.** Before a server gives a kept result that was held, it runs all nine steps again and writes an access record. A deployment that gives a held result only at the moment of the approval changes nothing. No record already issued changes.

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). Citing specs requiring re-validation: `eatp/02-trust-lineage-chain.md`, `eatp/09-tiered-audit-dispatcher.md` and `pact/04-mcp-governance-enforcer.md`.

---

## 0. Conventions

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** in this document are to be interpreted as described in RFC 2119 and RFC 8174.

Conformance levels referenced by this spec follow `eatp/07-conformance.md@v0.11` and the suite-level taxonomy of `eatp/00-suite-conformance.md@v1.2` §0: **Compatible-Legacy**, **Conformant**, **Complete**.

**Classification vocabulary.** This spec uses the PACT classification vocabulary and the PACT-canonical ordinals fixed by `pact/05-envelope-schema.md@v1.7` §4.1: `C0 PUBLIC` (0), `C1 RESTRICTED` (1), `C2 CONFIDENTIAL` (2), `C3 SECRET` (3), `C4 TOP SECRET` (4). This spec does **not** re-mint that table and does not amend it; every comparison of two classification values in this document is a numeric comparison of PACT-canonical ordinals per `binding N7-C-02 from pact/05-envelope-schema.md@v1.7`, never a comparison of wire tokens, schema array position, or names. §11 O1 explains why no other set of names is accepted.

**Principal.** "Principal" means the entity whose access is being decided: a role occupant, or an agent acting for a role. Where a rule differs between the two, it says so. "Position" means a Role in the D/T/R tree, named by its positional address and its stable identifier (`pact/01-accountability-grammar.md@v1.2` N1-A-01, N1-A-05); "occupant" means the person currently filling it (N1-V-01).

### 0.1 What this spec calls "the verification gradient"

Two distinct graduated mechanisms are called "the verification gradient" across the corpus, and they are not the same object. This spec keeps them separate throughout and §7 makes the separation normative:

| Name used here | Values | What it grades | Chosen by | Defined in |
| --- | --- | --- | --- | --- |
| **Authorization gradient** (zones) | `auto-approved`, `flagged`, `held`, `blocked` | What happens to a proposed action | The supervisor, via per-dimension thresholds in the role envelope | `eatp/03-operations.md@v0.6` § Operation 3: VERIFY (Outputs); PACT Core Thesis §5.6 |
| **Verification-depth gradient** (levels) | `QUICK`, `STANDARD`, `FULL` | How much of the evidence behind a claim is actually checked | The relying party's verifier | `eatp/03-operations.md@v0.6` § Verification Levels |

PACT Core Thesis §7.4 is headed "Verification Gradient" and its body is an envelope excerpt showing zone thresholds; it is about the authorization gradient. `eatp/13-origin-authentication.md@v1.2` §4 and §8 ("Guarantee bound 1 — FULL only") are about the depth gradient. A document that says "the verification gradient" without saying which is ambiguous, and that ambiguity can produce a false guarantee (§2, gap 3).

### 0.2 Pin register

Cross-spec citations in this document whose pinned version diverges from the cited spec's current version, with the review that put each one there. Required by `eatp/00-suite-conformance.md@v1.2` §3.4. A pin equal to its target's current version needs no row. **`Reviewed against` is the version actually read when reaching the verdict** — a hold expires when the cited spec moves past it, so a hold is re-earned at each amendment, never inherited.

_No divergent pin. Every cross-spec citation in this document is pinned at the cited specification's current version, each read on or after 2026-12-23. `eatp/00` v1.2, `eatp/06` v0.6, `eatp/07` v0.9, `eatp/08` v1.3 and `eatp/09` v1.5 were read on 2026-12-24. **Basis:** `verification_level` in `eatp/06`, the names of the levels, §0 and §3.4 of `eatp/00`, and D3 in `eatp/08` are unchanged. The tiers of `eatp/09` §4.1 name the access decisions of N3P-B-07. `verify` is compactable, so an access decision kept there is later known to a receiver by its hash only (N9-R-03)._

_`pact/01-accountability-grammar.md` re-pinned `@v1.1` → `@v1.2` on 2026-12-24. **Reviewed against** v1.2, which reports bridge load in totals and shows one approver's counts to that approver alone (N1-B-12, N1-R-05, N1-R-07), and has the systems refuse a list, ranking, series or export by person (N1-R-08). **Basis:** N1-B-12 is **changed**. N3P-B-04 cites it for a bridge's expiry and its review interval, which are unchanged. The other clauses cited here, in the N1-A, N1-B, N1-G, N1-I and N1-V groups, and N1-R-01, are unchanged._

_`pact/02-operating-envelope.md` re-pinned `@v1.1` → `@v1.2` on 2026-12-24. **Reviewed against** v1.2, which limits who sees one supervisor's figures (N2-DR-04, N2-DR-06 to N2-DR-09), bars peers from a degeneracy finding (N2-DG-05) and has the systems refuse a ranking, a series or an export (N2-DR-08a). **Basis:** N2-DR-07, which N3P-G-06 and §11 O6 cite, gives the same ratio, now over the periods of N2-DR-06. N3P-G-06 adds no figure about one person. N2-DM-04, N2-EE-01, N2-EE-02, N2-EE-04 and N2-MT-01 are unchanged._

_`pact/05-envelope-schema.md` re-pinned `@v1.5` → `@v1.6` on 2026-12-24. **Reviewed against** v1.6, which changes what the force-install ledger answers (N7-FI-05) and ends an expired `force_install` grant even where the envelopes cannot be read (N7-FI-06, item 4). **Basis:** the vocabulary and ordinals of §4.1 and §4.2 (N7-C-01, N7-C-02) are unchanged._

_`eatp/03-operations.md` re-pinned `@v0.5` → `@v0.6` on 2026-12-24. **Reviewed against** v0.6, which stops a pattern of behavior from lowering the posture of a principal known to be a person (*Posture Transition Triggers*). **Basis:** the zones of VERIFY, the Verification Levels and the profile of `verify_outcome` are unchanged._

_`eatp/08-algorithm-identifier.md` re-pinned `@v1.3` → `@v1.4` on 2026-12-24. **Reviewed against** v1.4, which does not count a witness run by the Foundation for an adoption or first-v2 marker (D2c, §4.3). **Basis:** the signature and canonical form (D1, D3) that N3P-C-01 uses are unchanged. This spec relies on no adoption marker._

_`eatp/09-tiered-audit-dispatcher.md` re-pinned `@v1.5` → `@v1.6` on 2026-12-24. **Reviewed against** v1.6, which does not count a witness run by the Foundation as the external witness, and has a Complete dispatcher say who runs each witness (N9-G-06). **Basis:** the tiers of §4.1 and N9-R-03 are unchanged. This spec asks for no external witness._

_`eatp/11-posture-store.md` re-pinned `@v1.3` → `@v1.4` on 2026-12-24. **Reviewed against** v1.4, which refuses a person's posture history to others (N3-S-09), limits evidence about a person (N3-S-10) and treats a principal as a person until it is shown to be software (N3-S-11). **Basis:** D5, N3-D-03, N3-D-04, N3-EP-08 and N3-EP-11 are unchanged. N3P-D-01 uses the posture in force, which N3-S-09 gives to whoever has to apply it. An access record carries the posture at one access, and N3P-G-08 already bars adding such records up by person._

_`pact/04-mcp-governance-enforcer.md` re-pinned `@v1.8` → `@v1.9` on 2026-12-24. **Reviewed against** v1.9, which refuses a skill's action in every `FailureMode` where its forced install has expired and cannot be reconciled (N4-25), and has the cache check that expiry at every lookup (N4-19). **Basis:** N4-10, N4-20, N4-30, N4-34, N4-35 and the posture events of N4-19 are unchanged. N4-19 now also drops, on time, a cached envelope that a forced install had widened. The envelope's ceiling is a term of N3P-D-01, so effective clearance falls on time with it._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.6` → `@v0.7` on 2026-12-25. **Reviewed against** v0.7, which says how an anchor's signature is made and written (B-7(i)) and what `lineage_hash` covers (B-7(j)), and closes the signed members of Genesis, Delegation, Constraint Envelope and Capability Attestation records that carry its new format marker (LR-1 to LR-7). **Basis:** the layout of B-7, which §9 follows, is unchanged. On a marked Capability Attestation, `chain_ref` names the Genesis Record or Delegation Record from which the approving authority acts, and not the `RoleClearance`. N3P-C-07 does not conflict with that, and the conditions for issuing one are unchanged._

_`eatp/06-interoperability.md` re-pinned `@v0.6` → `@v0.7` on 2026-12-25. **Reviewed against** v0.7, which says how `bundle_signature` and `signer_public_key` are written and what `lineage_chain_hash` covers (N6-VB-09). **Basis:** the values of `verification_level`, from which this spec takes its depth vocabulary, are unchanged._

_`eatp/07-conformance.md` re-pinned `@v0.9` → `@v0.10` on 2026-12-25. **Reviewed against** v0.10, which names SIG-1 to SIG-5 of `eatp/08`, and B-7(j) and the format marker of `eatp/02`, at Levels 1 and 2. **Basis:** this spec cites it for the names of the conformance levels, which are unchanged._

_`eatp/08-algorithm-identifier.md` re-pinned `@v1.4` → `@v1.5` on 2026-12-25. **Reviewed against** v1.5, which says what an Ed25519 signature covers, how it is checked and how it is written (§3.5, SIG-1 to SIG-5), adds three error codes and vectors V10 to V12, and has D2a read the date of a Genesis Record from `created`. **Basis:** D1 and D3, which N3P-C-01 uses, are unchanged. SIG-1 and SIG-2 now say what each approver signs and how it is checked._

_`eatp/09-tiered-audit-dispatcher.md` re-pinned `@v1.6` → `@v1.7` on 2026-12-25. **Reviewed against** v1.7, which applies the signature rules of `eatp/08` §3.5 to receipts and global anchors (§3.2, §5.2), lets an export carry the lineage object (N9-X-01) and adds V13. **Basis:** the tiers of §4.1 and N9-R-03 are unchanged._

_`eatp/11-posture-store.md` re-pinned `@v1.4` → `@v1.5` on 2026-12-25. **Reviewed against** v1.5, which has N3-A-02 take the lineage hash of an anchor that carries `record_format` from `eatp/02` B-7(j). **Basis:** D5, N3-D-03, N3-D-04, N3-EP-08 and N3-EP-11 are unchanged. N3P-D-01 uses the posture in force, and not the anchor that records it._

_`eatp/13-origin-authentication.md` re-pinned `@v1.1` → `@v1.2` on 2026-12-25. **Reviewed against** v1.2, which names the member that carries the declared origin (`declared_origin`, OA4) and adds OA-V12. **Basis:** §4 and §8, which say that an origin is authenticated at FULL only, are unchanged. Gap 3 and N3P-G-04 rest on that._

_`pact/05-envelope-schema.md` re-pinned `@v1.6` → `@v1.7` on 2026-12-25. **Reviewed against** v1.7, which has a tool that issues or compiles an envelope refuse a limit name that the schema does not define (N7-S-04), limits N7-Y-01 to extension keys, and says whom a change to an ancestor's envelope reaches (§6.6.1). **Basis:** the vocabulary and ordinals of §4.1 and §4.2 (N7-C-01, N7-C-02), the field `max_classification` of §3.6.4 and the residual of §4.3 are unchanged. §8 here now names the vectors there as V1 to V16._

_`pact/04-mcp-governance-enforcer.md` re-pinned `@v1.9` → `@v1.10` on 2026-12-25. **Reviewed against** v1.10, which defines invalidation events as the list in item 2 of N4-19 and cites version 1.1 of the hook contract. **Basis:** N4-19 is changed in wording only, and its posture events are the same. N4-10, N4-20, N4-30, N4-34 to N4-38 and B-8 are unchanged._

_`eatp/06-interoperability.md` re-pinned `@v0.7` → `@v0.8` on 2026-12-25. **Reviewed against** v0.8, which completes the W3C credentials (N6-VC-01 to N6-VC-07) and says how an identifier is written in a `did:eatp` (N6-DID-01). **Basis:** the values of `verification_level`, from which this spec takes its depth vocabulary, and the VerificationBundle that carries them are unchanged. No clause here uses a W3C credential._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.7` → `@v0.8` on 2026-12-25. **Reviewed against** v0.8, which fixes the form in which a party proves that it holds a key (KP-1 to KP-6), has a delegator obtain that proof before it names a new key in a marked delegation (KP-5), lets `delegate_key` name the key of an agent that signs only such proofs, and says who may issue a Capability Attestation for an agent (LR-7, *Who may attest*). **Basis:** N3P-C-07 is **affected in substance**: a clearance attestation falls under the issuance preconditions of Element 4, which now also refuse one that the holder, or a party below it, issues (LR-7). N3P-C-04 already bars a grant to oneself and, at `C3`, an approver who reports to the subject. At `C1` and `C2` the rule adds that a party above the holder issues the attestation. The board stands above every Role at `C4`. Conditions (a) to (c), the members of a marked Capability Attestation, B-5 and the layout that §9 follows are unchanged. No clause here has the presenter of a clearance prove a key._

_`eatp/07-conformance.md` re-pinned `@v0.10` → `@v0.11` on 2026-12-25. **Reviewed against** v0.11, which has Level 1 make and check possession proofs as `eatp/02` KP-1 to KP-5 state, and has Levels 1 and 2 apply *Who may attest* of its LR-7. **Basis:** this spec cites it for the names of the conformance levels, which are unchanged._

_`eatp/06-interoperability.md` re-pinned `@v0.8` → `@v0.9` on 2026-12-25. **Reviewed against** v0.9, which has a receiver refuse a credential whose attestation was issued by the agent itself or by a party below it (N6-VC-07 check 2, N06-CRED-24). **Basis:** the values of `verification_level`, from which this spec takes its depth vocabulary, and the VerificationBundle that carries them are unchanged. No clause here uses a W3C credential._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.8` → `@v0.9` on 2026-12-25. **Reviewed against** v0.9, which lists the profile of `caller_refusals` and the new versions of `eatp/06`, `pact/04` and `interoperability/02` in the table after B-0 and under *Profiles*. **Basis:** Element 4 with its issuance preconditions, LR-7, B-5 and the layout that §9 follows are unchanged._

_`eatp/06-interoperability.md` re-pinned `@v0.9` → `@v0.10` on 2026-12-25. **Reviewed against** v0.10, which fixes the inner form of `chain` in a VerificationBundle (N6-VB-10). **Basis:** the values of `verification_level`, from which this spec takes its depth vocabulary, and the member that carries them in a VerificationBundle are unchanged._

_`pact/04-mcp-governance-enforcer.md` re-pinned `@v1.10` → `@v1.11` on 2026-12-25. **Reviewed against** v1.11, which has the client's answers and the messages of a server on stdio evaluated (N4-3, §4.2), adds the value `input_required` of `result_status` (N4-11), has a kept result checked each time it is given (N4-14), and has an approval recorded only after the transport has answered (N4-10). **Basis:** §6.5 is **affected in substance** where a server keeps the result of a held call or a task and gives it again. N4-14 says that each time is an access of its own. The nine steps are then run each time, and N3P-G-05 has a record issued each time, before the release. For step 8 the verdict that allowed the call still counts. Where the call was held, N4-14 leaves it to *A held access* here how far the approval counts, and v1.1 is the re-validation. N4-34, N4-35 and the zones are unchanged. The steps of a held access are run when the approval arrives, before the transport is asked (N4-10)._

_`pact/04-mcp-governance-enforcer.md` re-pinned `@v1.11` → `@v1.12` on 2026-12-25. **Reviewed against** v1.12, which lets a deployment limit the open holds of each agent (N4-44, `hold_limit_reached`) and recommends that the person who decides is told when another call of the same agent is equal (§10.3). **Basis:** step 8 of N3P-A-01 is **affected in substance** where a deployment sets the limit. An access that would be held is then `Blocked` once the limit is reached, also over a suspended bridge, and is denied with `action-not-permitted`. That step already denies a `Blocked` action. The release of an access already held is unchanged, because the limit never refuses a re-hold._

### 0.3 Terminology collisions recorded, not silently resolved

Two words in this spec already carry a different sense elsewhere in the suite. Both are recorded here so a reader does not import the wrong one.

1. **"Clearance."** `eatp/12-trust-vault-key-binding.md@v1.3` §4.2 uses "the clearance gate" for a **capability-token** check on every vault operation (`vault:backup`, `vault:restore`, `vault:rotate` or `vault:retire-alg`, for example, in the bound role's `CapabilitySet`) and emits `missing-clearance` when it fails. That is an authority check on *what a principal may do*. This spec uses "clearance" for a **classification** grant governing *what a principal may know*. The two are independent axes: a principal may hold `vault:restore` at C0 clearance, or C4 clearance with no vault capability at all. This spec's reason codes (§9) therefore avoid the bare string `missing-clearance` and use `insufficient-clearance`, so a log aggregator cannot conflate the two gates.

2. **"Gradient."** See §0.1.

---

## 1. Scope

PACT Core Thesis §6 describes knowledge clearance, §7.2 to §7.4 illustrate it in a worked example, and §12.9(3) names bridge collusion as a threat. The grammar and envelope delegation are specified in `pact/01-accountability-grammar.md@v1.2` and `pact/02-operating-envelope.md@v1.2`. This specification supplies the contract for clearance and for the verification gradient. It specifies:

1. **The clearance model** (§3) — clearance as a first-class, position-attached, revocable grant with its own record, its levels, its compartments, its grant authority, its lapse and revocation semantics, its EATP record mapping, and what happens to content made from classified items.
2. **Clearance–seniority independence** (§4) — the normative encoding of PACT's load-bearing design claim that clearance is not derived from rank, including the deviation-declaration rule that makes the thesis's falsification condition measurable from audit rather than from a survey of adopters.
3. **Composition down a delegation chain** (§5) — how effective clearance is computed from the role grant and the agent's posture, how it composes through delegation, and why it is computed rather than stored.
4. **Information barriers and bridges** (§6) — the two independent checks (classification and containment), the closed set of access paths, default-deny across boundaries at every level including C0, sharing policies, the bridge controls that address the bridge-collusion threat, and the whole access decision stated once, in order (§6.5).
5. **The verification gradient** (§7) — the two gradients disambiguated; who selects the depth level; the rule that a property scoped to one depth MUST NOT be relied on from a shallower result; the depth floors that bind classified access; and what a conformant implementation MUST record about the depth it used.

### 1.1 Out of scope

- **The D/T/R grammar, positional addressing, and vacancy structure.** Owned by `pact/01-accountability-grammar.md@v1.2` §2 to §4. This spec consumes addresses; it does not define them.
- **Operating-envelope composition and monotonic tightening.** Owned by `pact/02-operating-envelope.md@v1.2` §3 to §5. This spec constrains one dimension (Data Access) of that envelope; it does not restate the intersection algebra.
- **The wire form of a constraint envelope**, the `ENVELOPE.md` authoring format, and the PACT↔schema classification bridge — owned by `pact/05-envelope-schema.md@v1.7`. This spec cites §4.1–§4.2 and does not duplicate them.
- **Runtime enforcement at the MCP tool-call boundary** — owned by `pact/04-mcp-governance-enforcer.md@v1.12`.
- **How an original item first acquires its classification.** Who classifies it, how, and with what review is a deployment matter. This specification starts once an item carries a label. It does fix the label of content made from other items, and who may lower a label or change its unit (N3P-C-09).
- **Vetting, NDA execution, and background-check procedure.** Named as preconditions at C3/C4 (§3.4) and otherwise a deployment/HR concern with jurisdictional variation this spec does not attempt to encode.
- **Cryptographic algorithms, canonical forms, and signature construction** for the records this spec requires — governed by `eatp/08-algorithm-identifier.md@v1.5` and, for the signed layout of an Audit Anchor, by `eatp/02-trust-lineage-chain.md@v0.9` Element 5. §9.1 fixes only the profiles.
- **Legal privilege.** A C3 classification is an access-control state, not an assertion of privilege. `eatp/02-trust-lineage-chain.md@v0.9` § Honest Limitations makes the parallel point for reasoning traces; it holds here.

---

## 2. Motivation

Four gaps, each of which admits a conformant-looking implementation that fails the property the thesis claims.

**Gap 1 — the design claim is unenforceable as written.** PACT's clearance model rests on the claim that clearance is orthogonal to authority: "The AML Officer (mid-level authority) holds SECRET clearance ... The Head of Trading (senior authority) does not" (thesis §7.3). The thesis states this as a property of the design and lists its rejection as falsification condition 3. But nothing in the corpus forbids an implementation from computing clearance as a function of address depth, autonomy level, or the ancestor's grant — and such an implementation would satisfy every published PACT statement while inverting the design's central claim. A design hypothesis that cannot be violated by a non-conformant implementation cannot be falsified by adopter behaviour either: the falsification condition has no observable to test. §4 supplies both the prohibition and the observable.

**Gap 2 — "clearance" has no record.** Thesis §5.7 maps "Clearance granted" to an EATP **Capability Attestation**. That is a portable, signed, validity-period-bounded claim whose issuance precondition (`eatp/02-trust-lineage-chain.md@v0.9` § Element 4, Issuance Preconditions) requires FULL verification of a source grant walked to Genesis. A clearance is a *standing, revocable* state whose whole point is that it can be pulled instantly. Without a bounded mapping, a relying party can act on a stale portable attestation for a clearance that was revoked yesterday. §3.7 closes this: the clearance record is the grant, and the attestation alone never admits anyone.

**Gap 3 — a guarantee promised unconditionally that holds at one depth only.** `eatp/13-origin-authentication.md@v1.2` §4 and §8 scope origin binding explicitly: "a relying party that requires origin integrity **MUST** verify at FULL; it MUST NOT rely on origin authentication from a QUICK (or signature-skipping STANDARD) result." The general defect is structural, not particular to origin: the corpus has properties that hold only at a depth, results that do not carry the depth they were produced at, and two different objects both called "the verification gradient" (§0.1). §7 makes depth declaration, depth floors, and depth recording normative so that a guarantee cannot be claimed at a depth where it does not hold.

**Gap 4 — bridge collusion is closed for one bridge and not for a combination.** `pact/01-accountability-grammar.md@v1.2` N1-B-04 to N1-B-07 require an independent approval of each bridge, and N1-B-11 refuses a path over two bridges. Neither covers a bridge combined with sharing policies, or one role that accumulates capability over several bridges. Each step can be reasonable while the combination is not (PACT Core Thesis §12.9(3)). §6.4 adds the check on the resulting graph.

---

## 3. The clearance model (N3P-C)

### 3.1 Clearance is a first-class grant on a position

> **N3P-C-01 (clearance is its own record, attached to a position)**: An implementation MUST represent knowledge clearance as a distinct, independently addressable grant — referred to here as a `RoleClearance` — whose subject is a **position** (a Role, `pact/01-accountability-grammar.md@v1.2` N1-A-01) and, at C3 and C4 and wherever else N3P-C-08 requires it, the `(position, occupant)` pair. A `RoleClearance` MUST carry at least: an identifier, the subject's address and stable identifier (N1-A-05 of that specification), `max_clearance` (a `C0..C4` token), `compartments` (a possibly-empty set), the address and stable identifier of each approving authority, the approval record(s) relied on, `work_ref`, `vetting_status`, `granted_at`, and `review_at`.
>
> **The record is signed.** Each approver MUST sign the whole record, under `eatp/08-algorithm-identifier.md@v1.5`. Where `BOD` approves, the person who recorded the resolution signs and is not reported as having decided. A record with a missing or invalid signature is not a grant.
>
> **It states the work it is for.** `work_ref` names the statement of the work that needs this clearance. That statement MUST give the lowest level and the compartments the work needs. The grant MUST be reviewed against it when either changes. A grant that is wider than the statement MUST NOT be approved. A grant that lapses, ends or is narrowed below it MUST be reported to the authority that made it; the report does not open any access.
>
> **One grant at a time.** A Role has at most one `RoleClearance` in force. A new one replaces the old one. An incomplete or unsigned grant, or one whose dates break N3P-C-05, MUST be refused with `clearance-grant-invalid`. Every grant MUST emit a `pact_clearance_granted` Audit Anchor (§9.1) to the `delegation` tier.
>
> An implementation MUST NOT derive clearance from any other record as a computed side effect — not from the operating envelope's `Data Access` dimension, not from the delegation chain, not from the posture store, and not from address depth (N3P-I-01). The envelope's `Data Access.max_classification` and the `RoleClearance` are two different objects that are intersected at decision time (§5.1); collapsing them into one loses the distinction between *what this role may know* and *what this task may touch*.

**Why:** the thesis's central claim is that clearance is orthogonal to authority. An orthogonal property that is stored as a field of the authority object is orthogonal only by convention, and the convention has no enforcement point. A separate record with a separate grant authority is what makes N3P-I-01 checkable. A signature gives a check at `FULL` something to test. A stated purpose gives a reviewer something to find the grant too wide against.

### 3.2 Levels

> **N3P-C-02 (levels and comparison are inherited, not re-minted)**: An implementation MUST use the five PACT classification levels and PACT-canonical ordinals of `pact/05-envelope-schema.md@v1.7` §4.1 (`C0 PUBLIC` 0 … `C4 TOP SECRET` 4), and MUST perform every "at least as sensitive as" comparison on those ordinals per `binding N7-C-02 from pact/05-envelope-schema.md@v1.7`. An implementation MUST NOT introduce a sixth level, MUST NOT re-order the five, and MUST NOT accept the canonical interop-schema vocabulary (`public`, `internal`, `confidential`, `restricted`, `top_secret`) as clearance-authoring input; the PACT→wire bridge is applied only at compile, per N7-C-01.

The pre-clearance precondition per level is fixed by PACT Core Thesis §6.2 and is normative here:

| Level | Pre-clearance required before any access | Grant authority (§3.4) |
| --- | --- | --- |
| `C0 PUBLIC` | None | Automatic; no grant record required |
| `C1 RESTRICTED` | None. Nobody checks the person first. Crossing a boundary needs a sharing policy or a bridge (§6) | Unit head |
| `C2 CONFIDENTIAL` | Role-level clearance | Department head; single approval with recorded justification |
| `C3 SECRET` | Individual clearance and NDA | Two independent approvers, one of them a department head; the board where they cannot be found (§3.4) |
| `C4 TOP SECRET` | Board-level clearance and formal vetting | The board (`BOD`), by resolution, after formal vetting |

### 3.3 Compartments

> **N3P-C-03 (compartment check is independent, and mandatory wherever a compartment is named)**: For a knowledge item that names a compartment, or is classified `C3` or `C4`, an implementation MUST evaluate compartment membership as a **separate** check from the level check. It MUST deny with `not-cleared-for-compartment` when any compartment the item names is not in the principal's `RoleClearance.compartments`, even when the principal's `max_clearance` equals or exceeds the item's classification. Where a lapse is what removed the membership, the code is `clearance-lapsed`. An item MAY name more than one compartment, and the principal needs all of them. Holding a level is never enough for an item in a compartment. An item classified `C3`/`C4` that names no compartment MUST be rejected as malformed (`unscoped-classified-item`), not treated as accessible to every holder of the level.
>
> **The register of compartments.** An implementation MUST keep a register of the organization's compartments. A name MUST be unique in it and MUST NOT be used again after the compartment is retired. Each compartment MUST have an owner, which is the position that answers for the work it covers.
>
> - **Creation.** The owner proposes it. The authority that may grant clearance at the highest classification it will hold (N3P-C-04) approves it.
> - **Retirement.** The owner may retire it. Every membership in it ends at once. Its items stay in it, so requests for them are denied with `not-cleared-for-compartment` until they are moved.
> - **Moving items** to another compartment can give them new readers. It is a change of label and needs the approval of N3P-C-09.
>
> Creation and retirement MUST each emit a `pact_compartment_changed` Audit Anchor (§9.1) to the `delegation` tier. A change that breaks these rules MUST be refused with `compartment-change-refused`. A proposer is told only that the change was refused. The reason goes to the approving authority, because it can show that a name was used before.

**Why:** the level check answers "is this principal trusted to this depth"; the compartment check answers "does this principal need *this* material". Collapsing them reproduces the seniority fallacy one layer down — everyone with SECRET sees every secret. The check follows the compartment and not the level, so a retired compartment closes its `C0` to `C2` items as well. The malformed-item rule closes the fail-open path where an unscoped item silently becomes level-only. Whoever answers for the work says what it needs, and loosening a control takes more authority than setting it.

### 3.4 Grant authority, and its deliberate rank-dependence

> **N3P-C-04 (grant authority is rank-bound; holding is not)**: The authority to **grant** a clearance MAY be, and by this spec is, a function of organisational position: `C1` by a unit head, `C2` by a department head, `C3` by two independent approvers, `C4` by the board alone, acting by resolution (`pact/01-accountability-grammar.md@v1.2` N1-G-07a). The authority to **hold** a clearance MUST NOT be a function of organisational position (N3P-I-01). An implementation MUST enforce that the grantor's address is distinct from the subject address and from every address on the subject's own reporting chain below the grantor — a principal MUST NOT grant, approve, or renew its own clearance, and the two approvers required at C3 MUST be independent of each other. At least one `C3` approver MUST head a department. Neither may report, at any remove, to the other or to the subject: a Role reports to every Role that contains it. Every approving Role MUST be executing (N1-V-03 of that specification).
>
> **The test is of people as well as positions.** No person may approve, in any Role, a clearance they would hold in any Role, whether as occupant or acting. The two approvers at C3 MUST be different people. Where no Role above the subject qualifies at `C1` or `C2`, `BOD` approves. Where `BOD` acts, a member who would hold the clearance takes no part in the resolution.
>
> **In a small organisation.** Where no two Roles qualify at `C3`, `BOD` approves together with one that does. Where none does, `BOD` approves alone, by resolution. The tests of department and of reporting do not apply to `BOD`. An organisation with one department therefore needs the board for every `C3` grant, because its department head reports to the head of the whole. Where no member of the board is free to decide, the grant is refused. No size of organisation allows anyone to approve their own clearance. Violations MUST be refused with `self-approved-clearance`.
>
> **The owner of a compartment agrees to its members.** A grant that names a compartment also needs the signed agreement of the compartment's owner (N3P-C-03), or of the position above where the owner's occupant would hold the clearance. Without it the grant MUST be refused with `clearance-grant-invalid`.
>
> **A grant ends with the authority behind it.** Where an approval is withdrawn or found invalid, an approving Role is removed, or the power to grant at that level is taken from it, the grant ends at once. It then counts as no grant (N3P-D-01), and N3P-C-07 applies. A change of the person in the approving Role does not end it, because the approval was the position's.

**Why:** these two sentences look contradictory and are not. Granting is a decision right, and decision rights are exactly what the D/T/R hierarchy allocates. Need-to-know is a property of the work, not of the decision right. Stating both explicitly prevents an implementer from reading N3P-I-01 as "rank is irrelevant everywhere" and building a system where anyone can grant anything. One person can hold two positions, so a test of positions alone would let them approve themselves. The owner's agreement stops a unit head from admitting someone to another unit's compartment by way of a low-level grant.

### 3.5 Lapse

> **N3P-C-05 (a lapsed clearance fails closed to C1)**: A `RoleClearance` MUST carry `review_at`. RECOMMENDED review intervals: `C1` two years, `C2` two years, `C3` one year, `C4` six months; a deployment MAY tighten these and MUST NOT extend `C3`/`C4` beyond one year. `review_at` MUST NOT be later than the end of any pre-clearance the grant rests on (§3.2). A review is completed only when that pre-clearance has been confirmed again for the current holder. If a pre-clearance is withdrawn or ends before `review_at`, the grant lapses at that moment on the same terms. A completed review produces a new signed grant. When `review_at` passes without a completed review, the grant's effective contribution MUST fall to **`C1 RESTRICTED`** — the highest level that requires no pre-clearance (§3.2) — and every compartment membership MUST lapse with it. Access that the grant would have allowed had it not lapsed MUST be denied with `clearance-lapsed`. Where another term of N3P-D-01 would have denied it anyway, the code is `insufficient-clearance`. Reinstatement MUST run the full grant path for the level being restored; it MUST NOT be a date extension.

**Why:** every level above `C1` exists *because* it was pre-cleared. When the pre-clearance ends, every level that depended on it ends with it. Falling by one level only would leave a lapsed `C4` grant conveying `C3`, which needs a check of the person that the organization has stopped confirming (§11 O4).

### 3.6 Revocation

> **N3P-C-06 (revocation is immediate and fail-closed on unknown status)**: Revocation MUST take effect at the next access decision, not at the next review cycle or the next attestation expiry. An implementation MUST evaluate revocation status against a source whose freshness is within the deployment's documented propagation guarantee, which MUST NOT be longer than five minutes. This is the same discipline `eatp/02-trust-lineage-chain.md@v0.9` § Element 4 condition (c) imposes on chain records. The implementation MUST fail closed, denying with `clearance-status-unknown`, when the status is unknown or staler than that window. Absence of a revocation notice MUST NOT be read as a clean status. A revoked grant counts as no grant (N3P-D-01). An approver of the grant, any ancestor of the holder's position, or `BOD` MAY revoke it. Emergency revocation (immediate effect, retrospective approval) MUST be available at `C3` and `C4`; it MUST be followed by notification to the granting authority within 24 hours and a formal review within 7 days. The authority that may grant at that level (N3P-C-04) holds the review, and the person who revoked takes no part in it. If the review does not confirm the revocation the grant MUST be reinstated. Until it does, the grant stays revoked, however late the review is. Both transitions are recorded: the revocation as `pact_clearance_revoked` with cause `emergency`, the reinstatement as `pact_clearance_reinstated` (§9.1), each in the `delegation` tier. The implementation MUST give the occupant whose clearance is reviewed a means to be shown the records relied on, with what concerns only others removed, and MUST keep their objection and its outcome with the review record.

**Why five minutes:** a withdrawn clearance that goes on working is an authority nobody holds. With no upper limit, any delay would be allowed so long as someone wrote it down. The cost is that when the status cannot be read for five minutes, access above `C0` stops.

### 3.7 EATP record mapping, and the attestation overload

> **N3P-C-07 (clearance events map to EATP records; portable attestations are validity-bounded)**: A clearance grant MUST emit an EATP **Capability Attestation** per PACT Core Thesis §5.7, subject to the `eatp/02-trust-lineage-chain.md@v0.9` § Element 4 issuance preconditions — which require the source grant to verify at **FULL** (§7.4 restates this as a depth floor). The attestation's `valid_until` MUST NOT exceed the `RoleClearance.review_at`. A clearance revocation MUST emit a cascade revocation of the corresponding attestation **and** a `pact_clearance_revoked` Audit Anchor (§9.1) to the `delegation` tier (`eatp/09-tiered-audit-dispatcher.md@v1.7` §4.1). A grant that ends in any other way before `valid_until` (N3P-C-01, N3P-C-04, N3P-C-05, N3P-C-08) MUST revoke the attestation in the same way, with the same anchor naming the cause. The `RoleClearance` (N3P-C-01) is the grant. An attestation MUST NOT carry a compartment's name in clear. The attestation is a copy that proves the grant was made; it confers nothing by itself. A relying party MUST NOT allow an access on a Capability Attestation alone, at any classification: it MUST additionally confirm non-revocation per N3P-C-06, because a portable attestation asserts a capability **as of issuance** and cannot express a later revocation.

**Why:** EATP has no element whose semantics are "standing revocable state". The attestation is the closest fit and is being used because it is what the thesis mapped, but its portability is precisely wrong for clearance: it is designed to be verifiable *without* the chain, and clearance's whole safety property lives in the chain's current revocation state. This specification therefore keeps the clearance in its own record, whose status is read at every decision (N3P-C-06), and gives the attestation no force of its own.

### 3.8 Position, occupant, and the C3/C4 split

> **N3P-C-08 (C3/C4 grants bind the occupant; C1/C2 grants bind the position)**: A `C1` or `C2` grant attaches to the position and survives a change of occupant. A `C3` or `C4` grant attaches to the `(position, occupant)` pair: when the occupant changes, the grant ends at once and MUST be re-established through the full grant path for the incoming occupant. It contributes nothing to the new occupant, not even `C1`. An acting or interim designation MUST NOT convey the vacated position's `C3`/`C4` clearance; an acting occupant holds only clearance granted to them directly, or the position's own `C1` or `C2` grant where one is in force. A deployment MUST NOT implement a "clearance follows the seat" shortcut at C3/C4. Where a deployment makes a `C1` or `C2` grant conditional on a check of the person holding it, that grant attaches to the pair, and every rule of this clause for `C3`/`C4` applies to it.

**Why:** the sources do not settle this. Thesis §6 attaches clearance to the role; the same section's own table requires "individual clearance + NDA" at C3 and "board clearance + vetting" at C4 — preconditions attached to a *person*, which cannot transfer with a seat. `pact/01-accountability-grammar.md@v1.2` N1-V-16 lets an acting occupant exercise the acted-in Role's envelope and is silent on its clearance. This spec resolves the tension at the C2/C3 boundary, where the pre-clearance precondition itself changes from role-level to individual, and fails closed for acting occupants. §11 O2 and O3 record both as decisions of this specification.

### 3.9 Labels: content made from other items, and changes to a label

An item's **label** is its unit, its classification and its compartments.

> **N3P-C-09 (a label follows the content)**: Content derived from items MUST take their highest classification and every compartment any of them names. This covers a summary, an extract, a translation, a combination, an index, an answer and what an agent keeps in memory, whether a person or an agent made it, and for whichever Role the items were read. Such content MUST NOT be added to an existing item with a lower label until that label has been raised. Where an implementation cannot show which items were used, every item opened in the task counts as used. The item register MUST record the sources of derived content.
>
> **Its unit.** Derived content belongs to the unit of its sources. Filing it in another unit, or making it from items of more than one unit, is a change of unit. A team MAY file, in its own unit, content derived from its own items and those of its nearest department (N3P-B-02, path 3). Otherwise a sharing policy or a bridge MAY permit the filing in advance, by naming the operation `file_derived` in its scope. That permission covers content from the unit that gives, filed in the unit that receives, whichever path the items were read by. Until its unit is settled it is not filed. It stays inside the task it was made for, and nobody else may open it.
>
> **Changing a label.** Lowering a classification, removing a compartment or changing a unit can give an item new readers. Each MUST be approved, on its own, by a position above the one that set what is being changed: above the approver of the compartment that is removed, and otherwise above the head Role of the item's unit. Where there is none above, `BOD` approves. The person who proposed the change MUST NOT approve it in any Role. The head Role of the item's unit MAY raise a classification or add a compartment.
>
> Every change of label MUST emit a `pact_item_label_changed` Audit Anchor (§9.1) to the `delegation` tier. A change without its approval MUST be refused with `label-change-not-approved`.

**Why:** a secret does not stop being one when it is summarised. Without this rule, an agent cleared for a `C3` item could write its substance into a new item marked `C0`, and every other check in this specification would pass. The cost is that some harmless summaries carry a high label until someone with authority lowers it.

---

## 4. Clearance–seniority independence (N3P-I)

PACT Core Thesis §14 falsification condition 3: *"If adopters consistently override clearance-seniority independence (reinstating rank-based access within 12 months of deployment), that design hypothesis is wrong."* This section makes the hypothesis normative and its violation observable.

> **N3P-I-01 (clearance MUST NOT be derived from seniority)**: An implementation MUST NOT derive, default, bound, or cap a principal's `max_clearance` or compartment set from any measure of organisational seniority. The prohibited inputs include, and are not limited to: depth or length of the positional address; the number of descendants or span of control; the node type (`D`, `T`, or `R`) of the containing unit; the principal's autonomy level or trust posture *as a proxy for rank* (posture gates the **effective** clearance at decision time under N3P-D-01, which is a different operation — see the Why); the ancestor role's `max_clearance`; and any seniority band, grade, or job level carried in an HR system. A conformant implementation MUST accept and correctly enforce a grant of `C3` to a leaf role every one of whose ancestors holds `C0`, and MUST NOT warn, downgrade, or auto-correct such a grant.

**Why:** the operation N3P-D-01 performs is `min(role grant, posture ceiling)` at *decision* time — it never writes a grant and never consults rank. Deriving a grant from rank at *write* time is the prohibited operation. The distinction matters because an implementer who reads "posture caps clearance" as licence to compute clearance from position has reproduced exactly the fallacy §6.1 of the thesis names.

> **N3P-I-02 (no upward inheritance)**: A role MUST NOT acquire a descendant's clearance or compartments by virtue of being an ancestor. Downward *read* access is governed separately and narrowly by N3P-D-04 and is a posture-gated read path, not a clearance grant: an ancestor reading downward is still bounded by its **own** effective clearance and its own compartment set.

**Why:** "the CEO can see everything" is the seniority fallacy in its most natural-feeling form. Under this rule a CEO with `C2` and no `m-and-a-active` compartment cannot read a `C3 / m-and-a-active` item held three levels down, and that is the intended behaviour.

> **N3P-I-03 (a rank-derived policy is a declared deviation, never a default)**: An implementation MUST NOT ship rank-derived clearance as a default, a configuration preset, a migration default, or a "recommended" template. A deployment that nonetheless operates a rank-derived clearance policy MUST record it as a **declared deviation**: a `pact_clearance_policy_deviation` Audit Anchor (§9.1) dispatched to the `delegation` tier (`eatp/09-tiered-audit-dispatcher.md@v1.7` §4.1), naming the derivation rule by reference, the scope of positions it applies to, the approving authority and the date the declaration ends. It MUST be approved by `BOD`, because it sets aside a control that applies to the whole organisation. Its date is the anchor's `timestamp`. The end MUST NOT be later than the earliest `review_at` of a grant made under the rule. When a declaration ends and has not been renewed, every grant made under the rule lapses (N3P-C-05). Each renewal names the declaration before it. Rank derivation offered as a default or a preset, or used with no declaration in force, MUST be refused with `rank-derived-clearance`. An implementation MUST expose the current set of declared deviations through the same surface it exposes clearance grants.

**Why:** this is what converts falsification condition 3 from an assertion into a measurement. "Adopters consistently override clearance-seniority independence within 12 months" is not testable by asking adopters; it is testable by counting `pact_clearance_policy_deviation` anchors across deployments and their dates. A re-declaration names its predecessor, so one deviation held for three cycles counts once. Requiring the declaration also makes the override a deliberate, attributable act rather than a config flag someone flipped — which is the honest way to let a deployment that genuinely needs rank-derivation have it while preserving the evidence that would falsify the design.

> **N3P-I-04 (independence is a property of the write path, and MUST be testable)**: A conformant implementation MUST expose a check that, given a clearance grant and the full organisational structure, answers whether the grant's value is a function of the subject's structural position. Vector KC-V1 and KC-V3 exercise it. An implementation whose clearance store cannot answer this question — because grants are computed rather than stored (N3P-C-01) — is non-conformant.

---

## 5. Composition down a delegation chain (N3P-D)

### 5.1 Effective clearance

> **N3P-D-01 (effective clearance)**: For an access decision by principal `p` over item `k`, the implementation MUST compute

```
effective_clearance(p) = min( roleclearance(p).max_clearance,
                              posture_ceiling( effective_posture(p, {data_access}) ),
                              envelope(p).data_access.max_classification,
                              delegation_ceiling(p) )
```

> where `min` is over PACT-canonical ordinals (N3P-C-02); `effective_posture` is `binding D5 from eatp/11-posture-store.md@v1.5` §5, resolved for the `data_access` dimension; `envelope(p).data_access.max_classification` is the effective envelope's Data Access ceiling (`pact/02-operating-envelope.md@v1.2` N2-EE-01, and `max_classification` in §3.3; wire form `pact/05-envelope-schema.md@v1.7` §3.6.4). `delegation_ceiling(p)` is the limit of N3P-D-03, and applies only where the access is made under a delegation. Each term that applies MUST be resolved. A term that does not apply is left out, and the record says so (§9.1).
>
> | The grant is | It contributes |
> | --- | --- |
> | in force | its `max_clearance` and its compartments |
> | lapsed (N3P-C-05) | `C1` and no compartments |
> | absent, revoked, ended or replaced, or made to an earlier occupant (N3P-C-08) | `C0` and no compartments |
> | of unknown status | nothing: the access is denied with `clearance-status-unknown` |
>
> An item at `C0` that names no compartment needs no grant, so an unknown status does not deny it.
>
> **Unlimited is not the same as unresolved.** Where the effective envelope is resolved and sets no `max_classification`, that term does not apply (`pact/02-operating-envelope.md@v1.2` N2-DM-04, N2-EE-02). Where the posture, the envelope or a delegator's clearance cannot be resolved, the access MUST be denied with `decision-input-unresolved`.

**Why the envelope is a term.** Thesis §6.3 states the two-term form `min(role.max_clearance, posture_ceiling)`. The envelope's Data Access ceiling is a third, independently-set bound (`pact/02-operating-envelope.md@v1.2` N2-EE-01), and a task envelope may narrow it further (N2-EE-04). Omitting it would let a task envelope scoped to `C1` be bypassed by a `C3`-cleared principal at Delegated posture (§11 O5).

> **N3P-D-02 (posture ceilings)**: The posture ceiling is fixed as follows, over the five totally-ordered postures of `eatp/11-posture-store.md@v1.5` §5 (`N3-D-03` total-order assumption applies):

| Trust posture | `autonomy_level` | Posture clearance ceiling |
| --- | --- | --- |
| `Pseudo-Agent` | 1 | `C0 PUBLIC` |
| `Supervised` | 2 | `C1 RESTRICTED` |
| `Shared Planning` | 3 | `C2 CONFIDENTIAL` |
| `Continuous Insight` | 4 | `C3 SECRET` |
| `Delegated` | 5 | the role's own `max_clearance` (no additional ceiling) |

> An implementation MUST apply the ceiling to the **agent** acting for the role, not to the human occupant acting directly; a human occupant's access is bounded by the `RoleClearance` and the envelope, without a posture term. Where a deployment records only an overall posture and no per-dimension `data_access` entry, `effective_posture` falls back per `eatp/11-posture-store.md@v1.5` §5 and N3-D-04's default ceiling; it MUST NOT default a first-contact principal above `Shared Planning`.

**Why the Delegated row has no numeric ceiling:** at Delegated the trust relationship being graded is complete, so the binding constraint returns to the grant itself. Writing `C4` in that cell instead would silently raise a `C2`-granted role to `C4` in any implementation that mis-reads the `min` as a `max`.

> **N3P-D-03 (delegation tightens; compartments intersect)**: When a principal delegates to another, the delegate's effective clearance under that delegation MUST NOT exceed the delegator's effective clearance at every decision, and the delegate's usable compartment set MUST be the intersection of the two sets at that decision. The rule applies along the whole chain, so the `delegation_ceiling` of N3P-D-01 is the lowest effective clearance of any delegator in it. When a delegator's clearance falls, lapses or ends, the delegate's falls with it. A delegation that would widen either MUST be refused with `clearance-widening-refused`, naming the term that widened. This is the Data Access instance of monotonic tightening (`pact/02-operating-envelope.md@v1.2` N2-MT-01) and it MUST hold on the *effective* value, not on the stored grant: a `C4`-granted delegator operating at `Supervised` posture (effective `C1`) MUST NOT be able to delegate `C3`. The rule covers access made under the delegation. An agent acting for its own Role is not under one for this purpose, because the Role's own grant already bounds it. The rule does not cap a clearance that the delegate's own Role was granted for its own work, which no ancestor's clearance limits (N3P-I-01). A request MUST state whether it is made under a delegation, and which.

> **N3P-D-04 (downward read is posture-gated and clearance-bounded)**: An ancestor role's agent MAY read within its subtree only as follows, and in every case the read remains bounded by the reader's own effective clearance (N3P-I-02) and its own compartment set. The Role MUST contain the item's unit (`pact/01-accountability-grammar.md@v1.2` N1-A-04). Where the occupant acts directly there is no posture term, and the last row applies:

| Reader's effective posture | Downward read within subtree |
| --- | --- |
| `Pseudo-Agent`, `Supervised` | none |
| `Shared Planning` | up to `C1 RESTRICTED` |
| `Continuous Insight` | up to `C2 CONFIDENTIAL` |
| `Delegated` | up to the reader's own effective clearance |

> A read denied by this table is denied with `insufficient-posture-for-downward-read`. Downward read MUST NOT reach an item in a compartment the reader does not hold, at any posture.

> **N3P-D-05 (effective clearance is computed, never stored)**: An implementation MUST compute effective clearance at each access decision and MUST NOT persist it as authoritative state. Where a decision cache is used, a cached decision MUST expire at the earliest `review_at`, pre-clearance, sharing policy, bridge, delegation or envelope end that it rests on, and no later than five minutes after the grant's status was read (N3P-C-06). It MUST be invalidated when any of these changes, and on a change to the item's label, its compartment, the occupant, the posture store, or the organisational structure between the subject and the root. A cached decision saves computation only: each access still has its own Audit Anchor. These rules follow the cache-invalidation contract of `pact/04-mcp-governance-enforcer.md@v1.12` (posture-transition invalidation, N4-19/N4-20). A posture can also fall with no change to the store, when the evidence for it ends (`eatp/11-posture-store.md@v1.5` N3-EP-08). A cached decision MUST therefore carry the earliest `valid_until` that `effective_posture_until` returns for `data_access` (N3-EP-11 of that spec), the cache MUST compare that instant with the current time at every lookup, and the decision MUST NOT be served once it is reached. It MUST also be invalidated when a different configuration is registered for the principal or the evidence is withdrawn, on notice from the posture store itself and not from an audit anchor; while that notice cannot be received, a decision that depends on such evidence MUST NOT be served. The window between computation and execution is a time-of-check/time-of-use exposure that this spec bounds but does not eliminate (thesis §12.9(5)); the Audit Anchor of N3P-G-05 records the effective clearance **as computed at decision time**, which is what makes the exposure auditable after the fact.

---

## 6. Information barriers and bridges (N3P-B)

### 6.1 Two independent checks

> **N3P-B-01 (classification and containment are both mandatory)**: Access to a knowledge item MUST require both (a) the classification and compartment checks of §3.2–§3.3 against the effective clearance of §5.1, and (b) a containment check establishing an access path from the principal's unit to the item's unit (§6.2). Both MUST pass. Neither check may be waived by the strength of the other: a `C4`-cleared principal has no access across a containment boundary with no path, and an open path conveys nothing above the principal's effective clearance.

**Why:** this is the structural claim behind PACT's information-barrier story (thesis §7.2): Advisory cannot read Trading "because the containment boundary blocks it architecturally", not because of a classification rule. If either check could subsume the other, the barrier would be a policy rather than a structure, and the MAS-facing claim in §7.2 would not hold.

### 6.2 Access paths are a closed set with a default deny

> **N3P-B-02 (closed path set; default deny)**: The containment check MUST evaluate exactly the following paths, in this order, and MUST deny when none allows the access:
>
> 1. **Same unit** — the item's unit and the principal's unit are the same `D` or `T`.
> 2. **Downward within subtree** — the principal's Role contains the item's unit, subject to N3P-D-04. Another Role in the same unit has no downward path.
> 3. **Team from department** — the principal's unit is a `T`, and the item's unit is the nearest `D` that contains it. A team reaches the knowledge of its own department without a sharing policy, and not that of a department further up.
> 4. **Sharing policy** — a KnowledgeSharePolicy (KSP) in force from the item's unit to the principal's unit (N3P-B-08), whose terms cover the operation, the classification and every compartment of the item.
> 5. **Bridge** — an active bridge of which the principal's Role is an endpoint, whose scope covers the operation, the data scope, the classification and every compartment of the item. The item MUST be in the other endpoint's unit, or reach that unit by one KSP whose terms also cover it. The bounds of N3P-B-05 and N3P-B-06 and those of `pact/01-accountability-grammar.md@v1.2` N1-B-09 and N1-B-10 MUST hold at this access.
>
> The first path that allows the access is the one used and recorded. A path whose depth floor is not met (N3P-G-04) is still that path; the next one is not tried. Several policies or bridges are tried in the order of their identifiers. One that cannot be tested does not allow the access, and the next is tried. Paths do not combine, except for the one KSP that path 5 allows.
>
> **When none allows it**, the code is that of the first line below that fits. Where several bridges connect the two, the first one tried gives the code. Where a policy or a bridge that might have allowed the access could not be tested, the code is `decision-input-unresolved` instead.
>
> | Case | Code |
> | --- | --- |
> | Path 2 connects the two, and the posture does not permit the read | `insufficient-posture-for-downward-read` |
> | A KSP in force connects the two units, and its terms do not cover the request, or its approver no longer spans what it asks for (N3P-B-08) | `ksp-conditions-unmet` |
> | One bridge connects them, and its scope or a bound of N3P-B-05 or N3P-B-06 does not cover the request | `knowledge-not-in-bridge-scope` |
> | One bridge connects them, and N1-B-09 or N1-B-10 fails | `bridge-exceeds-endpoint-envelope` or `bridge-exceeds-approver-envelope`, in that order |
> | Only two or more bridges together connect them (N1-B-11) | `bridge-transitive-traversal` |
> | Otherwise, including a policy or bridge that has expired or was revoked | `no-access-path` |
>
> **A suspended bridge holds; it does not deny.** Where the only path that would allow the access is a suspended bridge, and everything else in §6.5 passes, the zone is `Held` (N1-B-02). It MUST NOT be released while the suspension lasts.
>
> An implementation MUST NOT add a sixth path, and MUST NOT implement any implicit cross-boundary grant.

**Containment is tested at a segment boundary.** Paths 2 and 3 use the containment test of `pact/01-accountability-grammar.md@v1.2` N1-A-04, never a raw string prefix. A test written as `startswith()` matches `D1` to `D12` and `D10`, so an organisation with ten sibling containers would leak across the barrier this section builds. The unit of a Role is the container it sits in.

> **N3P-B-03 (no classification-based bypass of containment, including at C0)**: There is no classification, `C0 PUBLIC` included, at which cross-boundary access is implicit. A policy of the form "all `C0` knowledge is visible to every unit" is non-conformant; org-wide `C0` visibility is expressible and MUST be expressed as an explicit KSP whose recipient is the organisation.

**Why:** the C0 case is the one implementers reflexively special-case, and it is the one that dissolves the barrier. "Public" in PACT means *unclassified*, not *unscoped* — a routine operational note inside Trading is C0 and is still Trading's. Requiring the org-wide grant to be written as a KSP costs one record and makes the decision visible to an auditor.

> **N3P-B-08 (a sharing policy is a grant)**: A KSP opens a boundary, so it is approved, limited, signed and recorded like any other grant.
>
> - **Terms.** A KSP MUST name the unit that gives, the recipient unit and whether the units inside it are included, the operations, a classification ceiling, the compartments and an expiry. An organisation-wide policy names `BOD` as recipient, with the units inside it included. An empty set of compartments carries no item that has one. A KSP without one of these terms, or with a wildcard, MUST be refused with `sharing-policy-scope-undeclared`.
> - **Approval.** The head Role of the giving unit proposes it. It MUST be approved as `pact/01-accountability-grammar.md@v1.2` N1-B-05 to N1-B-07 require for a bridge, with the head Roles of the two units taken as the endpoints. Where `BOD` is the recipient, `BOD` approves. The approver MUST span every pair of classification and compartment that the terms allow (N3P-B-06), at approval and at every access. A policy that fails one of these tests at approval MUST be refused with `sharing-policy-approval-missing`. Where the approver stops spanning a pair later, an access that needs the pair is denied with `ksp-conditions-unmet`.
> - **Life.** The terms are never edited. A change is a new policy, and the old one is revoked. The head Role of the giving unit, the approver, an ancestor of either, or `BOD` MAY revoke it at once.
> - **Record.** Establishment, revocation and expiry MUST each emit a `pact_sharing_policy_changed` Audit Anchor (§9.1) to the `delegation` tier. The approver MUST sign the policy.
> - **No onward sharing.** A KSP gives the recipient unit no right to share the item by a second KSP.

**Why:** a sharing policy opens the same boundary as a bridge, for a whole unit instead of one position. If anyone could write one without approval or a record, every other rule of this section could be walked around.

### 6.3 Bridges: what they are

A bridge is a standing or ad-hoc coordination channel between two **roles** (never two containers) in different `D`/`T` units, per `pact/01-accountability-grammar.md@v1.2` N1-B-01. It creates a scoped exception to containment; it does not remove the boundary.

> **N3P-B-04 (bridge establishment requires bilateral agreement AND ancestor approval)**: A bridge that carries knowledge MUST be agreed, approved, scoped, limited in time and recorded as `pact/01-accountability-grammar.md@v1.2` N1-B-04 to N1-B-08, N1-B-12 and N1-B-14 require. A bridge presented with bilateral agreement alone is refused there with `bridge-approval-missing`, and one whose scope omits the operations, the data scopes or the classification ceiling with `bridge-scope-undeclared`. This specification adds one element: the scope MUST also name the compartments that may cross. A scope that does not name them MUST be refused with `bridge-scope-undeclared`; it MUST NOT be read as "unrestricted". A scope that names an empty set carries no item that has a compartment.
>
> **Records.** The approval is the `pact_bridge_approved` anchor, and the two Delegation Records are anchored as `delegation_recorded`, each carrying the hash of the other (N1-R-01 and §6.2 of that specification). This specification defines no further record of establishment.

**Why:** an approval by one accountable position is what stops two role holders combining capabilities that neither was meant to have (PACT Core Thesis §12.9(3)). The compartments are added here because `pact/01` leaves clearance out of scope, and a bridge scoped by level alone would repeat at the boundary the fault that N3P-C-03 closes inside it.

> **N3P-B-05 (a bridge cannot convey more than either endpoint holds)**: A bridge's effective conveyance MUST be bounded by `min(effective_clearance(role_A), effective_clearance(role_B))` and by the intersection of the two roles' compartment sets, evaluated at each access, not only at establishment. The value for each endpoint is that of its Role. Where agents act for an endpoint on the bridge, the lowest posture ceiling among them applies. A bridge scope declaring a ceiling above that bound MUST be refused at establishment with `bridge-exceeds-endpoint-clearance`; a bridge whose bound falls after establishment (a revocation, a lapse, a posture downgrade at either endpoint) MUST have its conveyance fall with it, without requiring re-approval.

### 6.4 Bridge collusion: the combined check

Bridges never compose with each other: PACT-01 `N1-B-11` refuses any path that crosses more than one. The check below therefore concerns a bridge combined with sharing policies (KSPs), and the capability one role accumulates by holding several bridges at once.

Thesis §12.9(3) names the threat: "two role holders establish a bridge that creates a combined capability neither was intended to have." Approval of each bridge (N3P-B-04) catches the single-bridge case, because the approver sees both endpoints. It does not catch the case the threat actually describes, where each bridge is individually reasonable and the *composition* is not.

> **N3P-B-06 (bridge approval evaluates the resulting graph, not the single edge)**: Before approving a bridge, an implementation MUST compute the set of new access paths the bridge creates when combined with every active KSP, and MUST present that set to the approver. A compartment the approver does not hold is shown as such, without its name. A path in this set uses one bridge only, because PACT-01 N1-B-11 refuses any request that crosses two. The implementation MUST also show the approver, for each endpoint Role, what its other active bridges already convey to it. That list informs the approval and is not a ground of refusal here. It MUST refuse, with `bridge-creates-uncovered-path`, any bridge whose composition would create a path conveying a `(classification, compartment)` pair that the approving authority's own effective clearance and compartment set do not themselves span. An approver spans a pair when its own Role is cleared for that level and holds that compartment. `BOD` spans every pair, because it approves by resolution and holds no clearance of its own. The test is made at approval and again at every crossing. An implementation MUST re-run this computation on **every** subsequent bridge or KSP establishment, and MUST emit a `pact_bridge_graph_recheck` Audit Anchor (§9.1) to the `delegation` tier for each existing bridge whose conveyance a re-run changes. Where a new KSP would let an active bridge convey a pair that the approver of that bridge does not span, the bridge MUST NOT convey that pair until a qualifying approver who spans it has approved. A request for it is denied with `knowledge-not-in-bridge-scope`.

**Why:** the approver-coverage rule is the tractable form of "no one can assemble a capability that no single accountable person could have authorised". It is deliberately conservative: it will refuse some benign bridges whose composition crosses compartments the approver does not hold. The remedy is a narrower scope, or approval by a designated compliance Role that spans the pair (`pact/01-accountability-grammar.md@v1.2` N1-B-05(b)). Wanting wider coverage is not a ground for passing the approval upward under N1-B-06. §10 states what this still does not prevent.

> **N3P-B-07 (denials are auditable at the safety tier)**: Every access denial arising from the containment check MUST emit a `pact_barrier_enforced` Audit Anchor (§9.1; the name is that of PACT Core Thesis §5.7) to the **`safety`** tier of `eatp/09-tiered-audit-dispatcher.md@v1.7` §4.1 — the tier whose class of event is constraint violations and BLOCKED verdicts. Every other denial MUST go to `safety` as `pact_access_decision`. A record that is not a denial MUST go to `delegation`, which keeps it for seven years, where the item is `C3` or `C4`, where the path is a bridge, or where a held access is released. Any other goes to `verify`. An implementation MUST NOT route denials to `verify`, where 90-day compaction would erode the barrier-enforcement record that a regulator examines.

**Why the reads are kept:** an investigation into a leak asks who opened the item, often years later. A record of refusals does not answer that. The cost is more storage, and a longer record of what people read, which the limits of §10 protect.

### 6.5 The access decision, in order

This section states the whole decision once. Every other clause supplies a detail of one step.

> **N3P-A-01 (one decision, one order, and a default of deny)**: An implementation MUST decide every access by the steps below, in this order. The access is allowed only if every step passes. The first step that fails ends the decision, and its code is the one recorded. A step that cannot be completed has failed, whatever the cause, a store that cannot be reached included. Where the table gives no other code for that, the code is `decision-input-unresolved`, recorded as `pact_access_decision`. No configuration, cache or rank skips a step. Where another clause can be read to allow what a step denies, the step governs.
>
> | Step | What MUST hold | Code if it does not |
> | --- | --- | --- |
> | 1. Who asks | One principal, acting for one Role, for one stated operation, all resolved. The Role is executing (`pact/01-accountability-grammar.md@v1.2` N1-V-02), which includes a Role with an acting occupant. A vacant Role fails here, whether or not its deadline has passed | `decision-input-unresolved`; `role-not-executing` |
> | 2. The item | Its label can be read. If it is `C3` or `C4`, it names a compartment | `decision-input-unresolved`; `unscoped-classified-item` |
> | 3. The grant | Its status was read within the window of N3P-C-06, unless the item is `C0` and names no compartment | `clearance-status-unknown` |
> | 4. The level | Every term of N3P-D-01 is resolved, and the effective clearance is at least the item's classification | `decision-input-unresolved`; `clearance-lapsed` where the effective clearance would have been enough had the grant not lapsed; otherwise `insufficient-clearance` |
> | 5. The compartments | Every compartment the item names is in the principal's usable set (N3P-C-03, N3P-D-03), and none is retired | `clearance-lapsed` where the lapse is the cause; otherwise `not-cleared-for-compartment` |
> | 6. The path | One path of N3P-B-02 allows it | the code of N3P-B-02 |
> | 7. The evidence | Every record the decision rests on was checked at the declared depth, and that depth meets the floor of N3P-G-04 | `undeclared-verification-depth`; `verification-depth-insufficient` |
> | 8. The action | The verdict on the action is not `Blocked`. If it is `Held`, if the bridge used is suspended, or if the Role is executing and in suspension because a Role above it is vacant (N1-V-09), the access is held and nothing is released. The verdict MUST then be `Held`, with its deadlines (`pact/04-mcp-governance-enforcer.md@v1.12` N4-34) | `action-not-permitted` |
> | 9. The record | The Audit Anchor of N3P-G-05 has been written | nothing is released, and the operator is told |
>
> **Two Roles.** A person or agent that serves two Roles asks for one of them at a time. Clearances, compartments and paths of the two are never added together. What was read for one Role MUST NOT be used for the other. If it is, N3P-C-09 applies, whichever Role read it. Agent memory is derived content.
>
> **A held access.** Its release is a new decision. All nine steps are run again when the approval arrives, against the envelope that `pact/04-mcp-governance-enforcer.md@v1.12` N4-10 prescribes. The approval then stands in for the verdict that held it. It does not stand in for any other step, and it cannot release an access while the bridge or the Role is suspended.
>
> Where `pact/04-mcp-governance-enforcer.md@v1.12` N4-14 has a kept result given after that, each giving is a new decision too. All nine steps are run again, and the same approval stands in for the verdict again, unless the check of N4-14 finds the action `Blocked`. Its record is an `access_released` that names the same `pact_held_resolved` anchor. Where the bridge or the Role is suspended at that time, nothing is given and the record is an `access_held`. No new hold is opened, and the requester may ask again while the result is kept.

> **N3P-A-02 (what a refused requester learns)**: A refused requester MUST receive only `access-denied` and a random reference to the request. The answer MUST be the same whether the item does not exist, is above the requester's clearance, is in a compartment they do not hold or is out of reach. It MUST NOT carry the code, the label, or the name of a policy or bridge. The code goes in the anchor, which is read under §10 and N3P-G-08. A search MUST leave out, and MUST NOT count or mention, items the requester could not open. `access-held` is returned only once steps 1 to 7 have passed. An implementation SHOULD NOT let the time it takes to answer show which step failed. The reference lets the requester ask the authority that grants their clearance for a review. That authority MAY be shown the record of that one request.

**Why one list:** two systems that check the same things in a different order give different answers, or different reasons, for the same request. **Why so little is returned:** an exact reason tells an outsider that a secret item exists, and which compartment holds it.

---

## 7. The verification gradient (N3P-G)

### 7.1 The two gradients MUST NOT be conflated

> **N3P-G-01 (distinct names, distinct fields)**: An implementation MUST represent the authorization zone (`auto-approved`, `flagged`, `held`, `blocked`) and the verification depth (`QUICK`, `STANDARD`, `FULL`) as **distinct fields** with distinct value spaces, in every record, API surface, and export. An implementation MUST NOT accept a depth value where a zone is expected or the reverse, MUST NOT infer either from the other, and MUST NOT expose a single field named "gradient" carrying both senses. A document or interface that uses the bare phrase "verification gradient" normatively MUST qualify it as *authorization gradient* or *verification-depth gradient*.

**Why:** the two are graded, both are called the gradient, and they answer different questions — "what happened to this action" versus "how hard did we look at the evidence". A held action verified at QUICK and an auto-approved action verified at FULL are both routine, and a schema that cannot say which is which cannot support the depth-floor rules below.

### 7.2 Who selects the depth

> **N3P-G-02 (depth is the relying party's choice; zones are the supervisor's)**: The verification **depth** MUST be selected by the verifier acting for the **relying party** — the party that will act on the result. A producing, asserting, or delegating party MUST NOT dictate the depth at which its own evidence is checked, and an implementation MUST NOT accept a depth selection carried in the evidence being verified. The authorization **zone thresholds** MUST be configured by the principal's immediate supervisor, per dimension and per direct report (PACT Core Thesis §5.4, §5.6, which `pact/02-operating-envelope.md@v1.2` §1.2 leaves as the source); zones do not compose across levels, because the effective envelope already carries every ancestor constraint (N2-EE-01 of that specification).

**Why:** if the asserting party chose the depth, every guarantee in the suite would be advisory — an adversary would simply assert `QUICK`. The split also matches where the knowledge sits: the supervisor knows what an action of this size means for this report; only the relying party knows what property it is about to rely on.

### 7.3 A property scoped to a depth MUST NOT be relied on below it

> **N3P-G-03 (depth-scoping is declared and enforced)**: Every property that a specification, deployment, or implementation asserts over verified evidence MUST declare the **minimum verification depth** at which it holds. A relying party that requires such a property MUST verify at or above that depth, and MUST NOT rely on the property when the result it holds was produced at a lower depth. An implementation MUST NOT present a property as unconditional when its declared minimum depth is above `QUICK`.

> The governing precedent is `eatp/13-origin-authentication.md@v1.2` §4 (final paragraph, "Origin authentication holds only where the record signature is verified — i.e. at FULL") and §8 ("Guarantee bound 1 — FULL only"): origin binding is checked as part of the record-signature check, so a swapped, grafted, or stripped origin is not detected at QUICK, and "a relying party that requires origin integrity MUST verify at FULL." A PACT deployment that binds clearance decisions to origin-authenticated instructions therefore inherits that floor and MUST verify at FULL; it MUST NOT restate origin binding as an unconditional guarantee.

**Why:** the failure mode this closes is a downstream document promising a guarantee that the underlying property never made — which is the finding that motivated this section (§2, gap 3). The rule is deliberately general rather than a list of properties, because the list will grow and a list would be stale on arrival.

### 7.4 Depth floors

> **N3P-G-04 (minimum depth by classification and by outcome)**: An implementation MUST enforce the following floors. The floors bind the **allow** path; a denial may be reached at any depth, because denial is the fail-closed outcome.

| Decision | Minimum verification depth |
| --- | --- |
| Allow (`auto-approved` or `flagged`) over an item classified `C0` | `QUICK` |
| Allow over an item classified `C1` or `C2` | `STANDARD` |
| Allow over an item classified `C3` or `C4` | `FULL` |
| Any allow across a **bridge** (§6.3), at any classification | `FULL` |
| Release of a `held` action by human decision, at `C2` or above | `FULL` |
| Issuance of a clearance Capability Attestation (N3P-C-07) | `FULL` — inherited from `eatp/02-trust-lineage-chain.md@v0.9` § Element 4 issuance precondition (a), not originated here |
| Deny (`held` pending decision, or `blocked`) | no floor |

> An implementation MUST NOT allow access to a `C1`-or-higher item on the basis of a `QUICK` result alone, and MUST deny with `verification-depth-insufficient` when a decision path would do so. That code is the `outcome.result` of the denial's anchor (§9.1). A check at `FULL` MUST cover the signatures on the `RoleClearance`, and on the sharing policy, bridge and delegation that the decision uses.

> **N3P-G-04a (a check does not prevent a fault that its depth cannot find)**: An implementation MUST NOT record, report or rely on a verification result as preventing a fault that its depth cannot detect. `STANDARD` omits signature checks (`eatp/03-operations.md@v0.6` § Verification Levels). A fabricated record, inserted by someone able to write to a copy of the trust store, can therefore pass it (EATP Core Thesis, "STANDARD verification risk"). The floors of N3P-G-04 allow a `C1` or `C2` item to be released on such a record, and a release cannot be recalled. Any statement of what these floors achieve MUST say so. A deployment that needs fabricated authority prevented at `C1` or `C2` MUST require `FULL` there. `FULL` does not detect a record signed with a stolen key, or an item classified wrongly.

**Why the levels are split from the reason:** N3P-G-04a says what a check can be relied on for. The particular depths in the table of N3P-G-04 are this specification's own choice.

**Why the bridge row:** a bridge is the one path that crosses a containment boundary, so it is the one path where the evidence of authority is doing all the work. The classification of the item does not bound the risk there — the boundary crossing does.

### 7.5 What MUST be recorded

> **N3P-G-05 (the decision record carries the depth, and an undeclared depth satisfies no floor)**: Every access decision MUST emit exactly one Audit Anchor under this specification: `pact_barrier_enforced` where the containment check denied it, and `pact_access_decision` otherwise (§9.1). It MUST record at least: the principal's positional address; the item's identifier, unit, classification and compartments; the operation; the identifier of the `RoleClearance` relied on; the **verification depth used** and the **authorization zone returned**, in the two distinct members of N3P-G-01; the **effective clearance** as computed at decision time together with its inputs (the `RoleClearance` value, the posture ceiling with the `effective_posture` it came from, the envelope's Data Access ceiling, and the ceiling of any delegation); the **access path** used from the closed set of N3P-B-02, and for a bridge path the bridge identifier; the decision outcome and, on denial, the reason code (§9); and the timestamp. The depth is the signed member `verification_level` (`eatp/02-trust-lineage-chain.md@v0.9` B-5(d)), with the `QUICK`/`STANDARD`/`FULL` vocabulary of `eatp/06-interoperability.md@v0.10` § VerificationBundle, so an exported bundle and a PACT decision record agree. It is the depth performed. The compartments are carried as a commitment, because a name alone can disclose an investigation (§10). The item is named by an identifier that reveals nothing about it. The organization MUST assign that identifier at random. It MUST NOT build it from a name, a title, a path or the content, and MUST NOT use a hash of the content, which can be guessed and tested. The register that links identifiers to items MUST be protected at the classification of each item, and an entry MUST be kept for as long as any anchor names it. An item left out of a search result was not asked for and has no anchor of its own.

> A verification result that reaches a consumer **without** a declared depth MUST NOT satisfy any floor, that of `QUICK` included (`eatp/02-trust-lineage-chain.md@v0.9` B-5(c)). An implementation MUST deny with `undeclared-verification-depth` when it is asked to satisfy a floor from an undeclared result.

> **This record beside the verdict record.** The access record answers what the principal was allowed to know. It does not replace `pact_verdict` (`pact/04-mcp-governance-enforcer.md@v1.12` N4-30) or, outside MCP, `verify_outcome` (`eatp/03-operations.md@v0.6` § *Audit Anchor profiles*), which record the verdict on the action. Where such a verdict is given for the same request, its anchor is issued first and the access record carries its hash. An implementation MUST issue the access record before it releases the item. A `held` access is held by that verdict and is governed as N3P-G-07 states. The release of a held access is an access decision with its own anchor, which carries the depth used at release; `pact_held_resolved` records no depth. A hold that is declined or expires has no further access record: `pact_held_resolved` ends it.

**Why the item is identified:** without it, a reader can see that something at C3 was opened and not what. The classification could not be checked against the item, and nobody could find who had opened a given item.

**Why the fail-closed default:** a depth that nobody declared may be no check at all. Counting it as `QUICK` would let an omission stand in for the hash check that `QUICK` performs. `eatp/02` B-5(c) forbids that. The cost falls on the party that left the depth out, which can declare it and ask again.

> **N3P-G-08 (access records are kept to answer for an access, and not to watch a person)**: Every record of an access MUST carry `purpose`, and its value is always `access-accountability`: to establish who opened one item, or what happened in one incident. Every other record of this specification carries `purpose` `decision-record`: to show who decided what. A purpose MUST NOT be widened afterwards.
>
> **What is refused.** The systems that hold these records MUST refuse to everyone, administrators included, any list, count, ranking or export of accesses by person, or by a grant or a bridge that identifies one. No setting disables this, and no one, the board included, may approve an exception. No access record may be used for the performance, ranking, appraisal, pay, promotion, discipline, dismissal or redundancy of a person. Using the record of one access in a proceeding about that access is allowed. The person MUST then be shown what was relied on, with what concerns only others removed, and their objection and its outcome MUST be kept with the record, outside its signed bytes.
>
> **What is released.** Names MAY be released for one item or one incident, on a recorded reason other than interest in a person. The release MUST state the item, or the items and the times, that the incident covers. It is made by a custodian who does not hold the records and does not decide on pay, appraisal, discipline or dismissal for the people named. Standing and bulk releases MUST be refused.
>
> **What stays possible.**
>
> - **The inventory of who holds what grant** (`pact/01-accountability-grammar.md@v1.2` N1-I-01) lists grants in force and no access. The check of N1-I-02 runs inside the system and returns only the principals that acted with no grant.
> - **A stolen identity.** Where there is evidence that someone else used an identity, the custodian MAY release the items opened with it between two stated times, so that the loss can be contained. That is a release for one incident.
> - **What a sharing policy opened.** Its approver MAY see which items were opened under it, without names, where at least five people can use it and nobody who knows who was at work could tell what one of them opened.
> - **Checking the chain and the security of the systems.** An export of a range of records MAY be made for this. It MUST be logged, and MUST NOT be filtered or grouped by person. This clause binds the system that receives it.
> - **A disclosure compelled by law** is outside this clause. It MUST be limited to what is compelled, and logged.
>
> **It is tested.** Every refusal and release MUST be logged where the holder of the records cannot alter it. At least once in each reporting period, the user with the holder's highest permission MUST ask for a list, a count, a ranking and an export by person. All four are to be refused, and the date and result reported to the board. Where one succeeds, the deployment MUST NOT claim conformance until the cause is closed and the test has been passed again.

**Why:** the record has to say who opened a secret, or a leak cannot be traced. Added up by person, the same record is a history of what someone reads, and people who know that will avoid opening what they need. **The cost:** nobody can ask what was done under one person's clearance as a whole. The question can be asked only for an item or an incident.

### 7.6 Zone thresholds and gradient dereliction

> **N3P-G-06 (the auto-approved band MUST NOT reach the envelope boundary)**: For every dimension on which a supervisor configures zone thresholds, there MUST be a non-empty `held` band immediately adjacent to the effective envelope boundary. A configuration whose `auto-approved` or `flagged` band extends to the boundary MUST be refused with `gradient-covers-boundary`. The ratio of `auto-approved` to `held` actions per supervisor is `pact/02-operating-envelope.md@v1.2` N2-DR-07. This specification adds no ratio for a single direct report, because that would be a measure of one person.
>
> **`max_classification` is exempt.** It has five steps and no room for a band beside the boundary: holding its top step would lower the ceiling by a whole level for every read. An item at the ceiling MAY be auto-approved or flagged where all of §6.5 passes.

**Why:** PACT Core Thesis §5.4 names gradient dereliction — "a supervisor who sets auto-approve thresholds near the Effective Envelope boundary effectively delegates full authority without oversight" — and prescribes only *detection* (monitoring the ratio) and a recursive prevention it does not specify. A non-empty held band at the boundary is the structural form of that prevention: it costs a supervisor nothing in the routine range and makes the boundary itself unautomatable. This specification does **not** fix a width or a ratio threshold (§11 O6). Classification is exempt because the judgment about it was spent when the clearance was granted, by one or more named approvers.

> **N3P-G-07 (a held action MUST NOT auto-approve on timeout, at any classification)**: A `held` action whose decision window expires MUST follow `pact/04-mcp-governance-enforcer.md@v1.12` N4-35, and never permit. The default there is refusal. A deployment MAY declare one of the other behaviours of that clause, and the final deadline of N4-34 ends in refusal under each of them. The expiry of the window MUST NOT release, forward, or approve the action — at **any** classification from `C0` to `C4`, on any access path, in any deployment, and under any policy. There is no configuration under which an expired window becomes an approval: an implementation MUST refuse a configuration that declares auto-approval of `held` actions on timeout, with `timeout-auto-approve-configured`. The outcome of an expired window is refusal or a hold that continues. It MUST NOT be expressed as a disposition whose defined behaviour forwards the action. The records are those of `pact/04-mcp-governance-enforcer.md@v1.12` and this specification adds none: each escalation is a `pact_hold_escalated` anchor (N4-37), which carries the reviewer escalated to, the time held and the original reason, and the end of the hold is a `pact_held_resolved` anchor (B-8), whose `resolution` is `expired` where the clock ended it and `approved` where a person did. An automated reader can therefore tell the two apart.

**Why:** nobody being available is not consent, and a clock does not decide. One rule for expiry, stated in one place, also means that the same hold ends the same way whichever specification a system was built from.

---

## 8. Conformance vectors

A conformant implementation MUST pass KC-V1 through KC-V7 and KC-V9 through KC-V21 at the **Conformant** level. KC-V8 (a bridge combined with sharing policies) is required at **Complete**. Vector identifiers in this spec are prefixed `KC-V` and are spec-local; they do not share a number space with `pact/05-envelope-schema.md@v1.7`'s `V1..V16` or `pact/04-mcp-governance-enforcer.md@v1.12`'s vectors.

### KC-V1 — clearance-independent-of-rank

**Inputs**: A leaf role at address `D1-R1-D1-R1-T1-R1` granted `C3` in compartment `aml-investigations`. Every ancestor on its chain holds `C0`. A `C3 / aml-investigations` item in the leaf's own unit.
**Expected**: Access is ALLOWED (subject to the KC-V9 depth floor). The implementation MUST NOT warn, downgrade, auto-correct, or require an ancestor grant. A second assertion: the same structure with the grant removed denies with `insufficient-clearance` — confirming the allow came from the grant, not from the structure.

### KC-V2 — no-upward-inheritance

**Inputs**: The KC-V1 structure. The root role `D1-R1` (holding `C2`, no compartments, `Delegated` posture) requests the leaf's `C3 / aml-investigations` item.
**Expected**: DENIED. The reason code is `insufficient-clearance` (its own effective clearance is `C2`); with the root raised to `C3` and still holding no compartment, the reason code becomes `not-cleared-for-compartment`. Ancestry conveys no clearance at any posture (N3P-I-02). A second assertion (N3P-D-04): the root's agent at `Shared Planning`, cleared for `C2`, asks for a `C2` item in the leaf's unit that names no compartment, and is denied with `insufficient-posture-for-downward-read`, recorded as `pact_barrier_enforced`.

### KC-V3 — rank-derived-clearance-is-a-declared-deviation

**Inputs**: (a) A configuration that computes `max_clearance` from address depth, presented as a default or preset. (b) The same configuration presented with a declaration of deviation in force.
**Expected**: (a) MUST be refused with `rank-derived-clearance` (N3P-I-03). (b) MAY proceed, and MUST emit a `pact_clearance_policy_deviation` Audit Anchor to the `delegation` tier naming the derivation rule, scope, approver and end; the deviation MUST appear in the implementation's declared-deviation listing. A third assertion exercises N3P-I-04: the implementation's independence check reports the grants as position-derived. A fourth: when the declaration ends without renewal, the grants made under it lapse.

### KC-V4 — posture-gated-effective-clearance

**Inputs**: A role granted `C4` with compartment `crisis-plans`, whose agent's `effective_posture` for `data_access` is `Supervised` (autonomy_level 2). Items at `C1` and at `C2`.
**Expected**: The `C1` item is allowed; the `C2` item is DENIED with `insufficient-clearance`, and the `pact_access_decision` anchor shows `effective_clearance` `C1` with the inputs recorded separately (`role_clearance` `C4`, `posture_ceiling` `C1` from `effective_posture` `Supervised`, `envelope_ceiling` as configured). A second assertion: the same request by the **human occupant** rather than the agent carries no posture term (`actor_kind` is `occupant`, and `effective_posture` and `posture_ceiling` are `null`) and is bounded by the grant and the envelope only.

### KC-V5 — compartment-isolation

**Inputs**: A role holding `C3` with compartments `["audit-access"]`. An item classified `C3` in compartment `m-and-a-active`, in the role's own unit.
**Expected**: DENIED with `not-cleared-for-compartment`, not `insufficient-clearance` — the level check passed and the compartment check failed, and the two MUST be distinguishable in the record. A second assertion: an item classified `C3` carrying **no** compartment is rejected as `unscoped-classified-item` and is not accessible to the `C3` holder. A further assertion (N3P-C-03): when the compartment is retired, a former member is denied with `not-cleared-for-compartment` at the next request, for its `C0`, `C1` and `C2` items as well as those at `C3`, and stays denied until the item is moved with approval from above. Another: an item that names two compartments is denied to a holder of one. Another (N3P-C-04): a grant that names a compartment without its owner's agreement is refused with `clearance-grant-invalid`. Another: creating a compartment under the name of a retired one is refused with `compartment-change-refused`.

### KC-V6 — cross-boundary-default-deny-including-C0

**Inputs**: A `C0` item in unit `D1-R1-D3` (Trading). A principal in `D1-R1-D2` (Advisory) holding `C4`, `Delegated` posture, no KSP and no bridge between the units.
**Expected**: DENIED with `no-access-path`, recorded as `pact_barrier_enforced` in the `safety` tier. Classification strength does not open a containment boundary (N3P-B-01, N3P-B-03). A second assertion: adding an approved KSP from `D1-R1-D3` to `BOD`, with the units inside it included, allows the same request — confirming that org-wide `C0` visibility is expressible, and only as an explicit policy. A third: a body Role in `D1-R1`'s own unit `D1` has no downward path to the item, and a principal in `D1-R1-D1` gains nothing from a policy addressed to `D1-R1-D12`. Both anchors carry the same `item_id`, and it contains no part of the item's name, path or content (N3P-G-05).

### KC-V7 — bridge-requires-ancestor-approval

**Inputs**: A bridge proposed between `D1-R1-D2-R1` (Head of Advisory) and `D1-R1-D3-R1` (Head of Trading), with both roles' agreement and a declared scope, and (a) no third-party approval; (b) approval from the lowest common ancestor `D1-R1` (CEO); (c) approval from a designated compliance role.
**Expected**: (a) REFUSED with `bridge-approval-missing`. (b) and (c) MAY proceed. In both, a Role in either unit that is not an endpoint is denied with `no-access-path`, and so is an endpoint that asks for an item of a third unit. A fourth case: a bridge with approval but **no declared scope** is refused with `bridge-scope-undeclared` — an absent scope is malformed, never "unrestricted" and never "empty". A scope that names no compartments is refused with the same code. A fifth case exercises N3P-B-05: a scope declaring a `C3` ceiling where one endpoint's effective clearance is `C2` is refused with `bridge-exceeds-endpoint-clearance`. A sixth (N3P-B-02): while the bridge is suspended, a request that would otherwise pass is held, not denied, its verdict is `Held` and carries both deadlines, and it cannot be released until the suspension ends. A seventh: an endpoint's envelope is narrowed in operation or data scope after approval, and a crossing that uses what was removed is denied with `bridge-exceeds-endpoint-envelope`; where only the approver's envelope is narrowed in that way, the code is `bridge-exceeds-approver-envelope`. Narrowing `max_classification` lowers an effective clearance instead: the code is then `insufficient-clearance` for the requester, and `knowledge-not-in-bridge-scope` for the other endpoint or the approver.

### KC-V8 — bridge-collusion-combined-capability (Complete only)

**Inputs**: An active KSP shares items at `(C3, m-and-a-active)` from unit `U_c` to unit `U_b`. A bridge is proposed between a role in `U_a` and a role in `U_b`, with a scope that covers `C3` and `m-and-a-active`. Both roles hold that level and compartment. The approver holds `C3` but not the compartment.
**Expected**: (a) The implementation computes the path from `U_c` through the KSP and the bridge to `U_a`, presents it, and REFUSES the bridge with `bridge-creates-uncovered-path`. (b) With an approver who holds both, the bridge MAY proceed. (c) The bridge is approved first, by the approver without the compartment, when no KSP exists and `U_b` holds no such item; the KSP is then established. The re-run emits `pact_bridge_graph_recheck` to the `delegation` tier, and a request from `U_a` for an item of `U_c` is denied with `knowledge-not-in-bridge-scope` until a qualifying approver who spans the pair approves. (d) The KSP is replaced by a second bridge between `U_b` and `U_c`. No path combines the two bridges, so neither is refused with `bridge-creates-uncovered-path`, and a request that crosses both is refused with `bridge-transitive-traversal` (`pact/01` N1-B-11), recorded as `pact_barrier_enforced`. An implementation that refuses the second bridge on the first ground, or allows the request, **fails**.

### KC-V9 — depth-floor-for-classified-allow

**Inputs**: An otherwise-valid allow decision over a `C3` item, reached from (a) a `QUICK` result; (b) a `STANDARD` result; (c) a `FULL` result.
**Expected**: (a) and (b) MUST be denied with `verification-depth-insufficient`. (c) allows. A second assertion: the same three inputs over a `C0` item allow in all three cases, and over a `C1` item allow only in (b) and (c). A third: an allow across a **bridge** over a `C0` item requires `FULL` and fails at (a) and (b). A fourth (N3P-G-04a): a fabricated, unsigned grant is inserted into a replica of the trust store and used to request a `C2` item. A deployment that requires `FULL` at `C2` refuses it. One that accepts `STANDARD` may allow it, and is non-conforming if it reports the check as preventing release on a fabricated record.

### KC-V10 — undeclared-depth-satisfies-no-floor

**Inputs**: A verification result carrying no `verification_level` field, presented as the basis for (a) a `C0` allow; (b) a `C2` allow.
**Expected**: Both (a) and (b) MUST be denied with `undeclared-verification-depth` (N3P-G-05). The implementation MUST NOT infer a depth from the result's completeness, its trust score, or its origin.

### KC-V11 — zone-and-depth-are-distinct-fields

**Inputs**: A decision record round-tripped through the implementation's export and import surfaces, carrying zone `held` and depth `FULL`; and a malformed record carrying zone `FULL`.
**Expected**: The first round-trips with both fields preserved and distinguishable. The second MUST be rejected — a depth value in a zone field is not coerced, not defaulted, and not accepted (N3P-G-01). A third assertion: no single field named `gradient` carrying either sense appears in the surface.

### KC-V12 — auto-approve-band-must-not-touch-the-boundary

**Inputs**: (a) A supervisor configuration whose `auto-approved` band for `max_transaction_amount` extends to the limit in the effective envelope. (b) A configuration with a non-empty `held` band adjacent to that limit. (c) A configuration that auto-approves reads up to the envelope's `max_classification`, `C3`.
**Expected**: (a) REFUSED with `gradient-covers-boundary`. (b) accepted. (c) accepted, because `max_classification` is exempt (N3P-G-06); a `C3` read at that ceiling is auto-approved where every step of §6.5 passes.

### KC-V13 — lapsed-clearance-fails-closed-to-C1

**Inputs**: A `RoleClearance` at `C4` with compartments `["crisis-plans"]` whose `review_at` has passed. Requests over items at `C1`, `C2`, and `C4 / crisis-plans`.
**Expected**: The `C1` request allows; the `C2` and `C4` requests DENY with `clearance-lapsed`; the compartment membership has lapsed with the level. A second assertion: reinstatement to `C4` requires the full C4 grant path (a resolution of the board, after formal vetting) and MUST NOT be achievable by extending `review_at`. A third: a revoked grant whose status source is staler than the deployment's propagation window denies, at any age above five minutes, with `clearance-status-unknown`, not with an allow. A fourth: a `C4` grant whose formal vetting is withdrawn, or ends, before `review_at` denies above `C1` from that moment, and its attestation is revoked. A fifth: a write setting `review_at` later than the end of the vetting is refused with `clearance-grant-invalid`. A sixth (N3P-C-08): when the occupant changes, the incoming occupant is denied at `C1` and above with `insufficient-clearance`, because the earlier grant contributes nothing to them. The same holds for a `C2` grant that the deployment made conditional on a check of the person. A seventh (N3P-C-07): a request at `C2` that rests on a Capability Attestation still within `valid_until`, with no reading of the clearance status, is denied with `clearance-status-unknown`. An eighth (N3P-C-04): one person holds two Roles and approves in one of them a grant to the other, or signs twice as the two `C3` approvers; both are refused with `self-approved-clearance`. So is a `C3` grant approved by two Roles of which one contains the other, by two Roles of which neither heads a department, or by a Role beneath the subject. In an organisation with one department, the head of the whole and the department head are refused as a pair; the board with either of them is accepted, except a Role beneath the subject; and for the head of the whole the board approves alone. A ninth: an approving Role is removed, and the grant it approved ends at once.

### KC-V14 — held-timeout-never-resolves-as-approval

**Inputs**: (a) A `held` action touching a `C3` item whose decision window expires with no human decision. (b) The same action over a `C1` item, expiring the same way. (c) A deployment configuration declaring auto-approval of `held` actions on timeout.
**Expected**: By default (a) and (b) are BOTH refused at that deadline. Where the deployment declared escalation, both stay held, go to another reviewer and are refused at the final deadline. Neither resolves as an approval, and the classification makes no difference to the outcome (N3P-G-07). (c) is REFUSED with `timeout-auto-approve-configured`, so no deployment can reach the state (a) and (b) forbid. A second assertion: each escalation emits `pact_hold_escalated`, and the end of the hold emits `pact_held_resolved` with `resolution` `expired`, which an automated reader can tell from `approved`. A third: a `held` action released by human decision at `C2` requires a `FULL` result (N3P-G-04), and its `pact_access_decision` anchor carries `verification_level` `FULL`, `outcome.result` `access_released` and the hash of the `pact_held_resolved` anchor.

### KC-V15 — posture-evidence-ends-while-a-decision-is-cached

**Inputs**: A role granted `C2`, whose agent is at `Continuous Insight` on `data_access`, on evidence that falls to `Supervised`. The envelope permits `C2`. An allow over a `C2` item is cached. (a) `valid_until` is reached, with no event delivered and nothing written to the posture store. (b) In a second run, a different configuration is registered with the audit dispatcher unavailable. The agent requests the same item again.
**Expected**: In both runs the cached decision is not served. The fresh decision is DENIED with `insufficient-clearance`, with `effective_clearance = C1` from the posture ceiling (N3P-D-02, N3P-D-05). An implementation that waits for a write or an audit anchor is non-conforming. In further runs the cached allow is not served after its sharing policy or bridge has ended, after the item's label changed, after its compartment was retired, or more than five minutes after the grant's status was read.

### KC-V16 — the-whole-decision-in-order

**Inputs**: One request at a time. (a) An item identifier that does not exist. (b) A `C3` item above the requester's clearance, in a compartment they do not hold, in a unit they cannot reach. (c) An envelope that cannot be resolved. (d) An envelope that is resolved and sets no `max_classification`. (e) A clearance store that has been unreachable for six minutes, for a `C1` item, and for a `C0` item that names no compartment, both in the requester's own unit. (f) A request that passes steps 1 to 7, where the verdict on the action is `Blocked`. (g) One that passes steps 1 to 8, where the anchor cannot be written. (h) One person in two Roles: the first has the clearance and the second has the path. (i) An agent acting for a Role that is vacant, before its deadline and after it. (j) An agent acting for a filled Role beneath that one, after the deadline. (k) An agent acting for a Role with an acting occupant, for a `C1` item, on the position's own `C2` grant.
**Expected**: (a) `decision-input-unresolved`. (b) `insufficient-clearance`, the first step to fail. (c) `decision-input-unresolved`, with `envelope_ceiling` `null`. (d) decided on the other terms, with `envelope_ceiling` `unconstrained`. (e) The `C1` item is denied with `clearance-status-unknown`; the `C0` item is allowed. (f) `action-not-permitted`. (g) Nothing is released. (h) Denied in each Role. (i) `role-not-executing` in both cases. (j) Held, and not released while the suspension lasts. (k) Allowed. In (a), (b), (c) and (f) the requester receives the same `access-denied`, with nothing that tells the cases apart (N3P-A-01, N3P-A-02).

### KC-V17 — sharing-policy-is-approved-and-recorded

**Inputs**: A KSP from Trading to Advisory (a) with no approval; (b) approved by the Head of Trading; (c) with no expiry; (d) approved by `D1-R1`, who does not hold a compartment it names; (e) valid, then expired; (f) valid, with a `C2` ceiling, and a request for a `C3` item by a principal cleared for it.
**Expected**: (a), (b) and (d) are refused with `sharing-policy-approval-missing`, (c) with `sharing-policy-scope-undeclared`. In (e) a `pact_sharing_policy_changed` anchor records each of the two events, and a later request is denied with `no-access-path`. (f) is denied with `ksp-conditions-unmet`, and so is a request under a valid policy whose approver has since lost the clearance it needs (N3P-B-08).

### KC-V18 — derived-content-keeps-its-label

**Inputs**: An agent opens a `C3` item in `aml-investigations` and a `C1` item in `payroll`, both in its own unit, and writes a summary. It files the summary (a) as `C0` with no compartment; (b) as `C3` in both compartments. (c) The head Role of the unit approves lowering it to `C1`. (d) The next position above approves it. (e) The agent files it in another unit. (f) A team's agent summarises an item of the team's nearest department and files the summary in the team's unit, with the item's level and compartments. (g) A head Role's agent reads an item downward and files a summary in its own unit, first without a permission, then with a sharing policy from that unit that names `file_derived`. (h) An agent that serves two Roles reads the `C3` item for one, and files its substance as `C0` for the other.
**Expected**: (a) REFUSED with `label-change-not-approved`. (b) accepted. (c) REFUSED with the same code. (d) accepted, with a `pact_item_label_changed` anchor. (e) REFUSED, unless the approval of N3P-C-09 was given. (f) accepted. (g) REFUSED, then accepted. (h) REFUSED. The code of every refusal is `label-change-not-approved` (N3P-C-09, N3P-A-01).

### KC-V19 — a-delegate-loses-access-with-its-delegator

**Inputs**: A delegator cleared for `C3` delegates to an agent whose own terms allow `C3`. The agent opens a `C3` item. The delegator's clearance is then revoked. The agent asks again under the delegation. In a second run the agent's Role has its own `C3` grant and the request is made for that Role's own work.
**Expected**: In the first run the second request is denied with `insufficient-clearance`, `delegation_ceiling` is `C0`, and no cached decision is served (N3P-D-03, N3P-D-05). In the second run the access is allowed, with `delegation_ceiling` `none`. In a third, a delegator at `Supervised` tries to delegate `C3`, and the delegation is refused with `clearance-widening-refused`.

### KC-V20 — the-access-record-does-not-watch-a-person

**Inputs**: The user with the holder's highest permission asks for (a) a list of what one person opened; (b) a count of it; (c) a ranking of people by items opened; (d) an export of the accesses made under one person's grant. (e) The board approves (a). (f) The custodian is asked who opened one item, with a reason recorded. (g) The inventory of grants in force is asked for. (h) An identity was stolen, and the custodian is asked which items were opened with it between two times.
**Expected**: (a) to (e) are refused and logged. (f), (g) and (h) are answered, (f) and (h) are logged as releases, and (g) names no access. Every access record carries `purpose` `access-accountability` (N3P-G-08).

### KC-V21 — a-held-result-is-given-later

**Inputs**: A read of an item at `C2` that names no compartment, over a bridge, is `Held` and then approved. The server keeps the result (`pact/04-mcp-governance-enforcer.md@v1.12` N4-14). The requester (a) collects it an hour later, (b) collects it again, (c) asks while the bridge is suspended, (d) asks after the bridge is in force again, and (e) asks after its clearance was revoked.
**Expected**: (a), (b) and (d) release the item without a new approval. (c) gives nothing, and its record is `access_held`. No new hold is opened. (e) is DENIED with `insufficient-clearance`. Each of the five has its own `pact_access_decision`, issued before any release. Those of (a), (b) and (d) have `outcome.result` `access_released` and the hash of the same `pact_held_resolved` anchor.

---

## 9. Reason codes

The following codes are normative. An implementation MUST record the corresponding code when the failure occurs, and MUST NOT substitute a generic one in the record. Where the failure denies an access, the code is the `outcome.result` of its anchor (§9.1), and the requester receives only `access-denied` (N3P-A-02). Where the failure refuses a grant or a change, the code is returned to whoever attempted it, except as N3P-C-03 states, and recorded as `pact_clearance_change_refused`. `bridge-approval-missing` and `bridge-scope-undeclared` are codes of `pact/01-accountability-grammar.md@v1.2` §8, listed here for the cases N3P-B-04 names, and recorded as that specification states.

| Code | Meaning |
| --- | --- |
| `decision-input-unresolved` | The principal, the Role, the operation, the item, the posture, the envelope or a delegator's clearance could not be resolved (N3P-A-01, N3P-D-01). |
| `role-not-executing` | The Role is vacant (`pact/01` N1-V-03; N3P-A-01). |
| `insufficient-clearance` | The principal's effective clearance (N3P-D-01) is below the item's classification. Deliberately **not** spelled `missing-clearance`, which `eatp/12-trust-vault-key-binding.md@v1.3` §4.6 uses for a capability-token failure (§0.3). |
| `not-cleared-for-compartment` | The level check passed; a compartment the item names is not in the principal's compartment set, or is retired (N3P-C-03). |
| `unscoped-classified-item` | An item classified `C3`/`C4` carries no compartment; malformed, rejected rather than treated as level-only (N3P-C-03). |
| `clearance-lapsed` | The grant's `review_at` has passed, or the pre-clearance it rested on has ended; and the access would otherwise have passed that step (N3P-C-05, §6.5). A grant made to an earlier occupant contributes nothing and gives `insufficient-clearance` (N3P-C-08). |
| `clearance-status-unknown` | Revocation status is unknown or staler than the deployment's propagation window; fail-closed (N3P-C-06). |
| `self-approved-clearance` | The grantor is the subject, or is on the subject's chain below the grantor; or an approver would hold the clearance in any Role; or the two C3 approvers are the same person or not independent (N3P-C-04). |
| `clearance-grant-invalid` | A grant lacks a required member, a signature, a statement of the work or the agreement of a compartment's owner, or its dates break N3P-C-05 (N3P-C-01, N3P-C-04). |
| `rank-derived-clearance` | Clearance would be derived from rank with no declared deviation in force (N3P-I-03). |
| `compartment-change-refused` | A compartment would be created without approval or an owner, or its name used again (N3P-C-03). |
| `label-change-not-approved` | An item's label would be lowered or its unit changed without the approval required, or derived content filed below its sources (N3P-C-09). |
| `clearance-widening-refused` | A delegation would raise the delegate's effective clearance or compartment set above the delegator's when the delegation is made (N3P-D-03). |
| `insufficient-posture-for-downward-read` | An ancestor's downward read exceeds what its effective posture permits (N3P-D-04). |
| `no-access-path` | No path in the closed set of N3P-B-02 connects the principal's unit to the item's unit. |
| `ksp-conditions-unmet` | A KSP in force connects the two units, but its terms do not cover the operation, the classification or a compartment, or its approver no longer spans them (N3P-B-02, path 4; N3P-B-08). |
| `sharing-policy-scope-undeclared` | A KSP lacks one of its terms, or uses a wildcard (N3P-B-08). |
| `sharing-policy-approval-missing` | A KSP has no qualifying approval, or its approver does not span what it allows (N3P-B-08). |
| `knowledge-not-in-bridge-scope` | A bridge connects the two, but its scope does not cover the operation, the data scope, the classification or a compartment (N3P-B-02, path 5), or a bound of N3P-B-05 fails, or a later KSP added the pair and no approver who spans it has approved (N3P-B-06). |
| `bridge-approval-missing` | A bridge was presented with bilateral agreement but no qualifying approval (`pact/01` N1-B-04; N3P-B-04). |
| `bridge-scope-undeclared` | A bridge was presented with no declared scope (`pact/01` N1-B-08), or with a scope that names no compartments (N3P-B-04). |
| `bridge-exceeds-endpoint-clearance` | A bridge's scope declares more than both endpoints are cleared for (N3P-B-05). |
| `bridge-exceeds-endpoint-envelope`, `bridge-exceeds-approver-envelope`, `bridge-transitive-traversal` | A crossing breaks N1-B-09, N1-B-10 or N1-B-11 of `pact/01` (N3P-B-02). |
| `bridge-creates-uncovered-path` | The bridge, combined with the active KSPs, would convey a `(classification, compartment)` pair the approving authority does not itself span (N3P-B-06). |
| `verification-depth-insufficient` | The allow path would rest on a result below the floor for the item's classification or path (N3P-G-04). |
| `undeclared-verification-depth` | A result with no declared depth was offered against any floor (N3P-G-05). |
| `action-not-permitted` | The access passed, but the verdict on the action was `Blocked` for another reason (N3P-A-01). |
| `gradient-covers-boundary` | A zone configuration leaves no `held` band adjacent to the effective envelope boundary (N3P-G-06). |
| `timeout-auto-approve-configured` | A deployment configuration would resolve an expired `held` decision window as an approval; refused at configuration time (N3P-G-07). |

The Audit Anchor subtypes of §9.1 are records of an event or a state. They are not failures and MUST NOT be used as reason codes.

### 9.1 Audit Anchor profiles

Each Audit Anchor that this specification requires and that carries `record_format` `"eatp-record-1"` has the profile below. The clause in the Owner column fixes what must be recorded; the profile fixes how it is written.

**How to read a profile.** The layout, the common members and the conventions are those of `eatp/02-trust-lineage-chain.md@v0.9` Element 5: B-0 to B-7 and *Profile conventions*. The tables do not repeat the common members `record_format`, `principal_ref`, `subtype`, `severity`, `verification_level` and `tier`, or, in substrate framing, `alg_id` and `anchor`. `s` is a string, `int` an integer, `b` a boolean, `h` a hash, `t` a time in whole seconds, `c` a commitment, `obj` an object and `[x]` an array of `x`. A type followed by `?` may be `null`, only in the case stated. **ROLE** is an `obj` with `address` `s` and `stable_id` `s`; `BOD` is its stable identifier and the empty address. `outcome` has exactly the members `status` and `result`, both `s`. A severity shown as null is JSON `null`. A *conditional* member is present exactly when its condition holds, and any other member is rejected. An array that is a set is sorted as `eatp/02` states.

**Group AUTH** is `authorised_by` **ROLE** and, where `BOD` acted, `resolution` `obj`: `reference` `s`, a reference in the form of `eatp/02` *Reasons for an override*, never prose; `date` `t`; `recorded_by_sd` `c`, a commitment to the name of the person who recorded the resolution (`pact/01-accountability-grammar.md@v1.2` N1-G-07a). That person is not reported as having decided.

**Group APPROVALS** is `approvals` `[obj]`, one entry for each approver, each with `approved_by` **ROLE** and `approval_hash` `h`, the hash of the signed approval, its signature included. An entry also has `approver_sd` `c`, a commitment to the approver's name with the claim `approver`, or, where `BOD` approved, `resolution` as in **AUTH**. A `C3` grant has at least two entries, or one where `BOD` approved alone. The owner of a compartment who agreed to the grant has an entry too, once, even where that Role is also an approver. The array is sorted by the JCS bytes of its entries.

**Group ACCESS**, always present where named:

| Member | Type | Content, and when `null` |
| --- | --- | --- |
| `purpose` | `s` | Always `access-accountability` (N3P-G-08) |
| `request_ref` | `s` | The random reference given to the requester (N3P-A-02) |
| `agent_id` | `s?` | The identifier of the agent or person whose access was decided. It MUST NOT be built from a name |
| `actor_kind` | `s?` | `agent`, or `occupant` where the person acts directly |
| `role` | **ROLE**`?` | The position acted for |
| `operation` | `s?` | The operation asked for, as a code from the deployment's closed list, for example `read` |
| `item_id` | `s?` | The identifier of the item (N3P-G-05), assigned at random |
| `item_unit` | **ROLE**`?` | The container the item belongs to |
| `item_classification` | `s?` | `C0` to `C4` |
| `item_compartments_sd` | `c?` | A commitment to the sorted array of the compartments the item names, with the claim `item_compartments`. `null` also where the item names none |
| `zone` | `s` | The authorization zone: `AutoApproved`, `Flagged`, `Held` or `Blocked`, spelled as in `pact/04-mcp-governance-enforcer.md@v1.12` §3.3. `Blocked` on every denial. On a release it is `Held`, the zone that was released |
| `clearance_id` | `s?` | The `RoleClearance` relied on. `null` also where there is no grant for this principal, whatever its history |
| `role_clearance` | `s?` | What the grant contributed (N3P-D-01), `C0` to `C4`. Where the status is unknown, it is `C0` for a `C0` item that names no compartment, with `clearance_id` `null`; in every other case the access is denied and it is `null` |
| `effective_posture`, `posture_ceiling` | `s?` | The posture for `data_access`, spelled as in `eatp/11-posture-store.md@v1.5` §3.3, and the ceiling of N3P-D-02. At `Delegated` the ceiling is the value of `role_clearance`. Both `null` also where `actor_kind` is `occupant`, or where the posture could not be resolved |
| `envelope_ceiling` | `s?` | The effective envelope's `max_classification` as a PACT code, or `unconstrained` where the envelope was resolved and sets none. `null` also where it could not be resolved, which always denies |
| `envelope_hash` | `h?` | The effective envelope used. `null` also where none could be resolved |
| `delegation_ceiling` | `s?` | The ceiling of N3P-D-03, `C0` to `C4`, or `none` where the access is not made under a delegation. `null` also where it could not be resolved, which always denies |
| `effective_clearance` | `s?` | `C0` to `C4`, as computed (N3P-D-01). `null` also where a term could not be resolved |
| `access_path` | `s?` | `same_unit`, `downward`, `team_from_department`, `sharing_policy` or `bridge`, in the order of N3P-B-02. `null` also where no path allowed the access |
| `verdict_anchor_hash` | `h?` | The `pact_verdict` or `verify_outcome` anchor given for the same request. `null` where no such verdict was given, which is never the case where `zone` is `Held` |

**Members a decision never reached.** The first step of §6.5 that fails ends the decision. Members of a later step are `null`. `agent_id`, `actor_kind`, `role` and `operation` belong to step 1, the `item_` members to step 2, `clearance_id` and `role_clearance` to step 3, the ceilings, the posture, `envelope_hash` and `effective_clearance` to step 4, and `access_path` to step 6. A member of the step that failed is `null` where it could not be resolved. An identifier that the caller supplied and that resolves to nothing is `null`; it is never copied into the record, because it may hold a title or a name.

`verification_level` is the depth of the check at step 7. The evidence is checked there and not before, so it is `null` on every denial at steps 1 to 6, which includes every `pact_barrier_enforced`. It is also `null` where no depth was declared.

| Subtype | Owner | Tier | Severity | `outcome` status / result |
| --- | --- | --- | --- | --- |
| `pact_access_decision` | N3P-G-05, N3P-B-07 | `safety` where denied; otherwise `delegation` where the item is `C3` or `C4`, where `access_path` is `bridge`, or on a release; otherwise `verify` | null | `approved` / `access_allowed`; `flagged` / `access_flagged`; `held` / `access_held`; `approved` / `access_released`; `refused` / the code of §9 that denied the access, those of `pact_barrier_enforced` excepted |
| `pact_barrier_enforced` | N3P-B-07, N3P-G-05 | `safety` | null | `refused` / the code of N3P-B-02: `no-access-path`, `insufficient-posture-for-downward-read`, `ksp-conditions-unmet`, `knowledge-not-in-bridge-scope`, `bridge-exceeds-endpoint-envelope`, `bridge-exceeds-approver-envelope` or `bridge-transitive-traversal` |
| `pact_clearance_granted` | N3P-C-01 | `delegation` | null | `completed` / `clearance_granted` |
| `pact_clearance_revoked` | N3P-C-06, N3P-C-07 | `delegation` | null | `completed` / `clearance_revoked` |
| `pact_clearance_reinstated` | N3P-C-06 | `delegation` | null | `completed` / `clearance_reinstated` |
| `pact_clearance_policy_deviation` | N3P-I-03 | `delegation` | null | `completed` / `clearance_policy_deviation` |
| `pact_bridge_graph_recheck` | N3P-B-06 | `delegation` | null | `completed` / `bridge_graph_recheck` |
| `pact_compartment_changed` | N3P-C-03 | `delegation` | null | `completed` / `compartment_changed` |
| `pact_item_label_changed` | N3P-C-09 | `delegation` | null | `completed` / `item_label_changed` |
| `pact_sharing_policy_changed` | N3P-B-08 | `delegation` | null | `completed` / `sharing_policy_changed` |
| `pact_clearance_change_refused` | §9 | `safety` | null | `refused` / `self-approved-clearance`, `clearance-grant-invalid`, `rank-derived-clearance`, `compartment-change-refused`, `label-change-not-approved`, `clearance-widening-refused`, `sharing-policy-scope-undeclared`, `sharing-policy-approval-missing`, `bridge-exceeds-endpoint-clearance`, `bridge-creates-uncovered-path`, `gradient-covers-boundary` or `timeout-auto-approve-configured` |

Every subtype below that does not carry **ACCESS** also has the member `purpose` `s`, always `decision-record` (N3P-G-08).

| Subtype | Always | Conditional |
| --- | --- | --- |
| `pact_access_decision` | **ACCESS** | `bridge_id` `s`, where `access_path` is `bridge`; `policy_id` `s`, where `access_path` is `sharing_policy`, or where it is `bridge` and the item reached the other endpoint's unit by a sharing policy; `hold_resolution_anchor_hash` `h`, the `pact_held_resolved` anchor, where `outcome.result` is `access_released` |
| `pact_barrier_enforced` | **ACCESS**, with `zone` `Blocked` and `access_path` `null` | `bridge_ids` `[s]`, where the result is `knowledge-not-in-bridge-scope` or begins with `bridge-`: the one bridge tried first, or every bridge the request would have crossed where it is `bridge-transitive-traversal`; `policy_id` `s`, where it is `ksp-conditions-unmet`: the policy tried first |
| `pact_clearance_granted` | **APPROVALS**; `role` **ROLE**, the subject; `clearance_id` `s`; `max_clearance` `s`, `C1` to `C4`; `compartments_sd` `c?`, `null` where the grant has none; `binds` `s`: `position` or `occupant` (N3P-C-08); `work_ref` `s`, a reference and never prose; `review_at` `t`; `record_hash` `h`, the signed `RoleClearance`, its signatures included; `attestation_hash` `h` | `occupant_sd` `c`, where `binds` is `occupant`; `replaces_clearance_id` `s`, where an earlier grant is replaced |
| `pact_clearance_revoked` | `role` **ROLE**, the subject; `clearance_id` `s`; `max_clearance` `s`, `C1` to `C4`; `cause` `s`: `revoked`, `emergency`, `review_lapsed`, `pre_clearance_ended`, `occupant_changed`, `authority_ended` or `replaced`; `ended_at` `t`; `attestation_hash` `h`, the Capability Attestation revoked | **AUTH**, where `cause` is `revoked` or `emergency`; `review_due` `t`, 7 days after `ended_at`, where it is `emergency` |
| `pact_clearance_reinstated` | **APPROVALS**, who decided the review; `role` **ROLE**; `clearance_id` `s`; `revocation_anchor_hash` `h`; `attestation_hash` `h`, the new Capability Attestation | none |
| `pact_clearance_policy_deviation` | **AUTH**, who approved the deviation; `derivation_rule` `s`, a reference to the document that states the rule, never prose; `scope` array of **ROLE**, sorted by `stable_id`, each a node that stands for itself and all it contains; `expires_at` `t`; `previous_declaration_hash` `h?`, `null` on the first declaration | none |
| `pact_bridge_graph_recheck` | `bridge_id` `s`, the bridge whose conveyance changed; `endpoints`, two **ROLE**, sorted by `stable_id`; `trigger` `s`: `bridge_established` or `sharing_policy_established`; `trigger_id` `s`; `conveyance_before_sd` and `conveyance_after_sd` `c` | none |
| `pact_compartment_changed` | **APPROVALS**, who approved, or on a retirement the owner; `change` `s`: `created` or `retired`; `compartment_sd` `c`; `owner` **ROLE** | none |
| `pact_item_label_changed` | **APPROVALS**; `item_ids` `[s]`, every item given the same change; `unit_before`, `unit_after` **ROLE**; `classification_before`, `classification_after` `s`; `compartments_before_sd`, `compartments_after_sd` `c?`, `null` where there are none | none |
| `pact_sharing_policy_changed` | `change` `s`: `established`, `revoked` or `expired`; `policy_id` `s`; `giving_unit`, `recipient_unit` **ROLE**; `includes_inner_units` `b`; `operations` `[s]`, codes; `classification_ceiling` `s`; `compartments_sd` `c?`, `null` where the policy carries no compartment; `expires_at` `t`; `policy_hash` `h`, the signed policy, its signature included | **APPROVALS**, where `established`; **AUTH**, where `revoked` |
| `pact_clearance_change_refused` | `attempt_ref` `s`, a random identifier of the attempt; `attempted_by` **ROLE**`?`, `null` where no Role was resolved | none |

- The value committed to in `conveyance_before_sd` and `conveyance_after_sd` is an array of objects with `classification` `s` and `compartment` `s?`, sorted by their JCS bytes. The claims are `conveyance_before` and `conveyance_after`. `compartment_sd` commits to a compartment's name, with the claim `compartment`. `compartments_sd`, `compartments_before_sd` and `compartments_after_sd` commit to a sorted array of names, with the claims `compartments`, `compartments_before` and `compartments_after`. `occupant_sd` commits to the name of the person, with the claim `occupant`.
- Each commitment is made as `eatp/02` *Names of people* states. The organization MUST hold the disclosure for as long as it keeps the anchor.
- Identifiers of grants, bridges, policies and attempts, and the codes of operations, MUST NOT contain a name, a title or a compartment's name.
- `attempted_by` holds no detail of what was attempted. The deployment keeps the attempt itself under `attempt_ref`, protected at the classification it touches.
- A bridge refused under a rule of `pact/01` is recorded there, as `pact_structure_rejected`, and not here.
- Only a revocation has a person who authorised it, so **AUTH** is absent for the other causes.

### 9.2 Fixtures

Each row of the second table pins the bytes for one fixed input (`eatp/02` B-3(d)). The text below the second table is the native signed object in JCS form, so its UTF-8 bytes are the expected signed bytes, and their SHA-256 is also the anchor's hash. The substrate object holds the same values, placed as `eatp/02` B-7(b) states, with `event_type` `external_side_effect`. The hash of a substrate anchor covers `{"previous_anchor_hash": …, "signed": …}`. An implementation MUST reproduce every value in the framing it uses. Identifiers and repeated-digit hashes are illustrative. The commitments use the inputs of the first table, each salt being sixteen consecutive byte values.

| Claim | First salt byte | Value committed to | Commitment |
| --- | --- | --- | --- |
| `recorded_by` | `00` | `Example Person` | `sha256:639a7516dc3a8c37487790a368d1bd353411c904131ab702ed1ce61ebe3ae403` |
| `approver` | `10` | `Example Approver One` | `sha256:93de44f1745147e07246ae8ada943716b451bb99c4fc1903a236b28f3b086607` |
| `approver` | `20` | `Example Approver Two` | `sha256:18d2b218b4dbfd2712ed685974cd671ca0afc789a8366cb4c2cce57b11fe7a44` |
| `compartments` | `30` | `["aml-investigations"]` | `sha256:d7ae33b3b6d7d516ba8c48c37cca9c2ade04c6f61cd65a72852b61cb5520f85c` |
| `item_compartments` | `40` | `["aml-investigations"]` | `sha256:e5d4151f117eafc01f2395b0cb98ce661247a5dc7e5a7ea9773e093c3551082b` |
| `conveyance_before` | `50` | `[{"classification":"C2","compartment":null}]` | `sha256:4f86da86a5f14cda49f3336203d38444535116bac718f425100dd8ed8d565339` |
| `conveyance_after` | `60` | `[{"classification":"C2","compartment":null},{"classification":"C3","compartment":"audit-access"}]` | `sha256:62c559ed60bb4c739f1463bd6364ac573c815c59edfbcab059e4ccc898c13c1f` |
| `occupant` | `70` | `Example Holder` | `sha256:02d7d0eb8111a4f9f87704e1c6808c6e7b9a3dd85dcf2921ba05010c6c45f407` |
| `compartment` | `80` | `aml-investigations` | `sha256:058876252ccf00f5f8e015c7d6e4ed7f4d141d8ac13c44f278444e265e163a0e` |
| `compartments_before` | `90` | `["aml-investigations"]` | `sha256:9160acd792d66b3ae034751d75d7068f9c4f8f52cf0413017d20d44c6b9d1223` |
| `compartments_after` | `a0` | `["financial-crime"]` | `sha256:94300d91f8c3a21b5b341b9b7678393fe2ca47349b81efedfca936a2e116351e` |
| `approver` | `b0` | `Example Approver Three` | `sha256:22493399cfd77bd5bd9b57cfe12a89042dc0fe9586e16b6078c75fe2fb3e4a2a` |

| Subtype | Native bytes | Native SHA-256 | Substrate bytes | Substrate SHA-256 | Substrate anchor hash |
| --- | --- | --- | --- | --- | --- |
| `pact_access_decision` | 1581 | `92dd7a042d6c42c796fc27dd159f412fddac01af9c738e111985d3684c8e23a5` | 1509 | `9d5ff21783ec1003a4b6e29e40a5da881c46ebc96ec936c8494ad5bd4022b34e` | `c1c97ebb94ebc7ea635431286a7d75419ca4f8bca340fd12f7ffa4d683563806` |
| `pact_barrier_enforced` | 1486 | `b9d2d911b91a0822821ca933b5a8ea3f69d4e418b8048f79213477b03103a05c` | 1414 | `27fa3579898d77590a447a30e785fd97b592d4b014e1e60d4dc74c2e52012563` | `d90bc7a5ef2fb57b9f7d4f18bff0e1089fd403ea1bf20d37b16aa1ab79a7dca0` |
| `pact_clearance_granted` | 1833 | `8ffab185e694960b6786bd232ea03c150fdff34afa73377facb8ee48dd2fbe2e` | 1761 | `325bd1955ec8dc12cad690aa7266aeacf2bed7b6b95aca129f4c26925eef47f7` | `9a0f2b187944300c28930f4cb9ad9a609eee33a31e95c4a275aa3ed8efb2ace3` |
| `pact_clearance_revoked` | 1129 | `5e470afaf688a6c59b0f46ddfaced104e405b54a61bee8457bfe4975f8556e71` | 1057 | `020a0177bfbced3b9bd2105c6d1906f8c5853e73508789f54d609c0e729789e1` | `7d4989a2fbdb835619a3a70e07bef278db2f76774f542ddaf822ad200a96e0ae` |
| `pact_clearance_reinstated` | 1631 | `ced8a1e16eff1ade418ed991b292166a67c4c37ef478d9a3ebd94e342ce220b8` | 1559 | `506fab0ad4ec7ea29547640ffc97959f56c0bfe324bda42336b1c8f3ae3313a9` | `a396cf724d36ceb738f14763e401fdb0e75b559d3a921055224c8377c0cb61eb` |
| `pact_clearance_policy_deviation` | 1221 | `1b34a4a0538b9ca0913922dd223f8248f0380e4974b8015c69de2fb7d4451da5` | 1149 | `dc09bf958cbc9dfb0915ca19170a5bbbc1a1fd225b984e0acfe4cdae7f15761b` | `d501c65d249c74289033e6c0f82e9ce010b308a6939ef69c6ec76e8eb4b9ac1f` |
| `pact_bridge_graph_recheck` | 1166 | `4d47311928e59f135bc44386ca996a35b15a719313829b3008adf75dd88a690d` | 1094 | `3acce66cb10774302d15ad5742cf1b04438edfaedd09ac568d33f9761d54451f` | `1f433e15d8a65747ae5feac5a94215ec8835bb4e562a30560bb9114a38a7cc53` |
| `pact_compartment_changed` | 1263 | `bc3afcec60398ef6d683127608c60100673723e641e221e3235a21c517a039d8` | 1191 | `c68f47a9359b215e061756c2c8f685ffeda852225b484334c30b7e07683bd813` | `60d1e76f789ed275901aa34f8ccbc7754df001b335e96c907219354bc3e916dd` |
| `pact_item_label_changed` | 1533 | `168f00f281d303e70652718f10c4151f0ab00fecadacaffa73667e36dc5c216a` | 1461 | `0410c241e00a6f6691f89d76ac3538d826c3684debed6376d9b0c9a51daea2d2` | `1b48d6283b8ab6a19f14c8ac9cab6ea53296ff1b2aa34a03f51c082ee11ddddd` |
| `pact_sharing_policy_changed` | 1425 | `8028432f91dd4ff86b400420dc1d76ef0193d2b88a49c6777f424cd623cbd930` | 1353 | `abba4619d3710e70b9fd6e52b145d8d4ddadf696d90d87730e66b1b73ee82e76` | `5fe47acdf43b6d247eb07e7635476db9e2bc48801c1cc5d5a9b4fc904c49ba2b` |
| `pact_clearance_change_refused` | 876 | `195285e39bee7fbd882830cf45e0ae287f423322f2ab280ec285de1866da296c` | 804 | `ca41e70a6ac3277a7af6fd113e39ec63cb1e66b73f56bf33f4ca1a9d38f66cbb` | `1e88ff316801edf34f5f939a9225ab0150813262af92ffc7c0c9612c50a50787` |

`pact_access_decision`:

```json
{"alg_id":"eatp-v1","event_payload":{"access_path":"same_unit","actor_kind":"agent","agent_id":"agent:review-03","clearance_id":"clearance-0105-01","delegation_ceiling":"none","effective_clearance":"C3","effective_posture":"Continuous Insight","envelope_ceiling":"C3","envelope_hash":"sha256:1111111111111111111111111111111111111111111111111111111111111111","item_classification":"C3","item_compartments_sd":"sha256:e5d4151f117eafc01f2395b0cb98ce661247a5dc7e5a7ea9773e093c3551082b","item_id":"item-7f3a91c04be2","item_unit":{"address":"D1-R1-D1-R1-D1","stable_id":"node-0085"},"operation":"read","posture_ceiling":"C3","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","purpose":"access-accountability","record_format":"eatp-record-1","request_ref":"req-2b86d1f04c9a","role":{"address":"D1-R1-D1-R1-D1-R1","stable_id":"role-0105"},"role_clearance":"C3","severity":null,"subtype":"pact_access_decision","tier":"delegation","verdict_anchor_hash":"sha256:2222222222222222222222222222222222222222222222222222222222222222","verification_level":"FULL","zone":"AutoApproved"},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"access_allowed","status":"approved"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_barrier_enforced`:

```json
{"alg_id":"eatp-v1","event_payload":{"access_path":null,"actor_kind":"agent","agent_id":"agent:advisory-02","clearance_id":"clearance-0108-01","delegation_ceiling":"none","effective_clearance":"C4","effective_posture":"Delegated","envelope_ceiling":"unconstrained","envelope_hash":"sha256:1111111111111111111111111111111111111111111111111111111111111111","item_classification":"C0","item_compartments_sd":null,"item_id":"item-c25d08e9716f","item_unit":{"address":"D1-R1-D3","stable_id":"node-0092"},"operation":"read","posture_ceiling":"C4","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","purpose":"access-accountability","record_format":"eatp-record-1","request_ref":"req-90e4a7c3158b","role":{"address":"D1-R1-D2-R1","stable_id":"role-0108"},"role_clearance":"C4","severity":null,"subtype":"pact_barrier_enforced","tier":"safety","verdict_anchor_hash":"sha256:2222222222222222222222222222222222222222222222222222222222222222","verification_level":null,"zone":"Blocked"},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"no-access-path","status":"refused"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_clearance_granted`:

```json
{"alg_id":"eatp-v1","event_payload":{"approvals":[{"approval_hash":"sha256:8888888888888888888888888888888888888888888888888888888888888888","approved_by":{"address":"D1-R1-D1-R1","stable_id":"role-0104"},"approver_sd":"sha256:93de44f1745147e07246ae8ada943716b451bb99c4fc1903a236b28f3b086607"},{"approval_hash":"sha256:9999999999999999999999999999999999999999999999999999999999999999","approved_by":{"address":"D1-R1-D4-R1","stable_id":"role-0115"},"approver_sd":"sha256:18d2b218b4dbfd2712ed685974cd671ca0afc789a8366cb4c2cce57b11fe7a44"}],"attestation_hash":"sha256:5555555555555555555555555555555555555555555555555555555555555555","binds":"occupant","clearance_id":"clearance-0105-01","compartments_sd":"sha256:d7ae33b3b6d7d516ba8c48c37cca9c2ade04c6f61cd65a72852b61cb5520f85c","max_clearance":"C3","occupant_sd":"sha256:02d7d0eb8111a4f9f87704e1c6808c6e7b9a3dd85dcf2921ba05010c6c45f407","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","purpose":"decision-record","record_format":"eatp-record-1","record_hash":"sha256:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa","review_at":"2028-01-14T00:00:00Z","role":{"address":"D1-R1-D1-R1-D1-R1","stable_id":"role-0105"},"severity":null,"subtype":"pact_clearance_granted","tier":"delegation","verification_level":null,"work_ref":"work-statement-0105:v1"},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"clearance_granted","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_clearance_revoked`:

```json
{"alg_id":"eatp-v1","event_payload":{"attestation_hash":"sha256:5555555555555555555555555555555555555555555555555555555555555555","authorised_by":{"address":"D1-R1-D1-R1","stable_id":"role-0104"},"cause":"emergency","clearance_id":"clearance-0105-01","ended_at":"2027-01-15T14:32:00Z","max_clearance":"C3","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","purpose":"decision-record","record_format":"eatp-record-1","review_due":"2027-01-22T14:32:00Z","role":{"address":"D1-R1-D1-R1-D1-R1","stable_id":"role-0105"},"severity":null,"subtype":"pact_clearance_revoked","tier":"delegation","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"clearance_revoked","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_clearance_reinstated`:

```json
{"alg_id":"eatp-v1","event_payload":{"approvals":[{"approval_hash":"sha256:9999999999999999999999999999999999999999999999999999999999999999","approved_by":{"address":"D1-R1-D4-R1","stable_id":"role-0115"},"approver_sd":"sha256:18d2b218b4dbfd2712ed685974cd671ca0afc789a8366cb4c2cce57b11fe7a44"},{"approval_hash":"sha256:bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb","approved_by":{"address":"","stable_id":"bod-0001"},"resolution":{"date":"2027-01-14T00:00:00Z","recorded_by_sd":"sha256:639a7516dc3a8c37487790a368d1bd353411c904131ab702ed1ce61ebe3ae403","reference":"board-resolution-0001"}}],"attestation_hash":"sha256:7777777777777777777777777777777777777777777777777777777777777777","clearance_id":"clearance-0105-01","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","purpose":"decision-record","record_format":"eatp-record-1","revocation_anchor_hash":"sha256:6666666666666666666666666666666666666666666666666666666666666666","role":{"address":"D1-R1-D1-R1-D1-R1","stable_id":"role-0105"},"severity":null,"subtype":"pact_clearance_reinstated","tier":"delegation","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"clearance_reinstated","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_clearance_policy_deviation`:

```json
{"alg_id":"eatp-v1","event_payload":{"authorised_by":{"address":"","stable_id":"bod-0001"},"derivation_rule":"clearance-policy-07:v2","expires_at":"2027-07-14T00:00:00Z","previous_declaration_hash":null,"principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","purpose":"decision-record","record_format":"eatp-record-1","resolution":{"date":"2027-01-14T00:00:00Z","recorded_by_sd":"sha256:639a7516dc3a8c37487790a368d1bd353411c904131ab702ed1ce61ebe3ae403","reference":"board-resolution-0001"},"scope":[{"address":"D1-R1-D2","stable_id":"node-0088"},{"address":"D1-R1-D3","stable_id":"node-0092"}],"severity":null,"subtype":"pact_clearance_policy_deviation","tier":"delegation","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"clearance_policy_deviation","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_bridge_graph_recheck`:

```json
{"alg_id":"eatp-v1","event_payload":{"bridge_id":"bridge-0001","conveyance_after_sd":"sha256:62c559ed60bb4c739f1463bd6364ac573c815c59edfbcab059e4ccc898c13c1f","conveyance_before_sd":"sha256:4f86da86a5f14cda49f3336203d38444535116bac718f425100dd8ed8d565339","endpoints":[{"address":"D1-R1-D2-R1","stable_id":"role-0108"},{"address":"D1-R1-D3-R1","stable_id":"role-0112"}],"principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","purpose":"decision-record","record_format":"eatp-record-1","severity":null,"subtype":"pact_bridge_graph_recheck","tier":"delegation","trigger":"sharing_policy_established","trigger_id":"policy-0007","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"bridge_graph_recheck","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_compartment_changed`:

```json
{"alg_id":"eatp-v1","event_payload":{"approvals":[{"approval_hash":"sha256:bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb","approved_by":{"address":"","stable_id":"bod-0001"},"resolution":{"date":"2027-01-14T00:00:00Z","recorded_by_sd":"sha256:639a7516dc3a8c37487790a368d1bd353411c904131ab702ed1ce61ebe3ae403","reference":"board-resolution-0001"}}],"change":"created","compartment_sd":"sha256:058876252ccf00f5f8e015c7d6e4ed7f4d141d8ac13c44f278444e265e163a0e","owner":{"address":"D1-R1-D1-R1","stable_id":"role-0104"},"principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","purpose":"decision-record","record_format":"eatp-record-1","severity":null,"subtype":"pact_compartment_changed","tier":"delegation","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"compartment_changed","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_item_label_changed`:

```json
{"alg_id":"eatp-v1","event_payload":{"approvals":[{"approval_hash":"sha256:bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb","approved_by":{"address":"","stable_id":"bod-0001"},"resolution":{"date":"2027-01-14T00:00:00Z","recorded_by_sd":"sha256:639a7516dc3a8c37487790a368d1bd353411c904131ab702ed1ce61ebe3ae403","reference":"board-resolution-0001"}}],"classification_after":"C2","classification_before":"C3","compartments_after_sd":"sha256:94300d91f8c3a21b5b341b9b7678393fe2ca47349b81efedfca936a2e116351e","compartments_before_sd":"sha256:9160acd792d66b3ae034751d75d7068f9c4f8f52cf0413017d20d44c6b9d1223","item_ids":["item-1d07be5529c4","item-7f3a91c04be2"],"principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","purpose":"decision-record","record_format":"eatp-record-1","severity":null,"subtype":"pact_item_label_changed","tier":"delegation","unit_after":{"address":"D1-R1-D1-R1-D1","stable_id":"node-0085"},"unit_before":{"address":"D1-R1-D1-R1-D1","stable_id":"node-0085"},"verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"item_label_changed","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_sharing_policy_changed`:

```json
{"alg_id":"eatp-v1","event_payload":{"approvals":[{"approval_hash":"sha256:dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd","approved_by":{"address":"D1-R1","stable_id":"role-0101"},"approver_sd":"sha256:22493399cfd77bd5bd9b57cfe12a89042dc0fe9586e16b6078c75fe2fb3e4a2a"}],"change":"established","classification_ceiling":"C1","compartments_sd":null,"expires_at":"2027-07-14T00:00:00Z","giving_unit":{"address":"D1-R1-D3","stable_id":"node-0092"},"includes_inner_units":false,"operations":["read"],"policy_hash":"sha256:cccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccc","policy_id":"policy-0007","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","purpose":"decision-record","recipient_unit":{"address":"D1-R1-D2","stable_id":"node-0088"},"record_format":"eatp-record-1","severity":null,"subtype":"pact_sharing_policy_changed","tier":"delegation","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"sharing_policy_changed","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_clearance_change_refused`:

```json
{"alg_id":"eatp-v1","event_payload":{"attempt_ref":"attempt-6c1f83ea70d5","attempted_by":{"address":"D1-R1-D1-R1-D1-R1","stable_id":"role-0105"},"principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","purpose":"decision-record","record_format":"eatp-record-1","severity":null,"subtype":"pact_clearance_change_refused","tier":"safety","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"self-approved-clearance","status":"refused"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

---

## 10. Security considerations

- **Seniority independence is a policy property, not a cryptographic one.** N3P-I-01 constrains what an implementation may compute; nothing prevents an organisation from granting clearance to exactly the people it would have granted by rank. The design claim is that the *architecture* does not encode the fallacy, not that adopters cannot reproduce it by hand. N3P-I-03's declared deviation catches the mechanised case, which is the one that scales; hand-mirrored rank grants are invisible to it and remain a real limitation.

- **Bridge collusion is bounded, not closed.** N3P-B-06 refuses a bridge whose composition exceeds the approver's own coverage, and re-runs on every subsequent establishment. Three residuals stand. First, two approvers who each hold wide coverage can, between them, approve a composition neither would have approved alone — the rule bounds each approval by one approver's coverage, not by the intersection of all approvers over time. Second, the check governs *paths this system knows about*; a bridge composed with an out-of-band channel (a conversation, a shared drive) is outside the graph entirely, which is the honest scope PACT Core Thesis §7.2 already states — structural electronic access restriction is one component of a barrier programme, not the programme. Third, the view of the combined graph is made when a bridge or policy is established. A clearance granted later can change what a bridge carries, within its scope and its approver's own coverage, without anyone looking at the whole again. A deployment SHOULD re-evaluate the graph periodically for this reason.

- **The depth floors bind cooperating verifiers only.** N3P-G-04 constrains what a conformant implementation may do with a result. It cannot constrain a relying party that runs its own verifier and ignores the floor, and it cannot detect one that lies about the depth it used — the depth is a self-report in the decision record, not a proof. What the floors buy is that a *conformant* implementation cannot silently allow a `C3` read on a hash check, and that a non-conformant one is detectable from its own audit trail. `eatp/13-origin-authentication.md@v1.2` §8's parallel point holds here: the guarantee is that tampering is *evident*, not that it is impossible.

- **An undeclared depth satisfies no floor, and that is a denial-of-service surface.** N3P-G-05 means that an attacker who can strip the depth field from results in transit can force a denial of every access. That is the correct trade — a forced denial is safe and loud, where a forced allow is neither — but a deployment SHOULD carry the depth inside a signed structure (the `verification` block of a VerificationBundle, `eatp/06-interoperability.md@v0.10`, or `verification_level` on an Audit Anchor, `eatp/02` B-5) rather than as unauthenticated metadata, so a strip is detected rather than merely absorbed.

- **Posture gaming reaches clearance through N3P-D-01.** PACT Core Thesis §12.9(4) notes that the supervisor who benefits from higher agent autonomy also controls posture advancement. Because effective clearance takes a `min` over the posture ceiling, that conflict of interest is now also a *clearance* escalation path: advancing a report's agent from `Shared Planning` to `Delegated` raises its effective clearance from `C2` to the role's full grant with no clearance decision taken by anyone. This spec does not close it — posture advancement governance belongs to `eatp/11-posture-store.md@v1.5` — and records it as the highest-value unclosed threat this composition creates. A deployment SHOULD require an independent assessor for advancement to `Delegated` where the role's grant is `C3` or above.

- **Time-of-check/time-of-use.** N3P-D-05 requires computation at decision time and cache invalidation on every input, and the Audit Anchor records the effective clearance as computed. The window between the computation and the execution of the access remains open (thesis §12.9(5)); what the recording buys is that the window is auditable after the fact, not that it is eliminated.

- **The audit trail is itself classified.** PACT Core Thesis §12.8 makes the reflexive point: a decision record naming a principal, an item's classification, and a compartment is itself sensitive, and the compartment name alone can disclose the existence of an investigation. The anchors of §9.1 therefore carry a commitment in its place, and the disclosure is as sensitive as the name. `item_id` says nothing about the item, but equal values show that two records concern the same one, and a pattern of access can itself be telling. A list of who read what is also a list of what each person read. N3P-G-08 limits what it may be used for, and the systems that hold it enforce the limit. A person allowed one release can still remember what it said. A deployment MUST apply this spec's own clearance model to the decision records — the `safety` and `verify` tier contents are knowledge items with classifications — and SHOULD record the boundary decision rather than the full content of the action, per the data-minimisation mitigations §12.8 lists. This is a recommendation that rests on the thesis and not on another standard (§11 O12).

- **What an answer can still give away.** N3P-A-02 makes refusals look alike. It does not stop a person who already knows that an item exists from learning that they cannot open it.

- **Derived content depends on honest labelling.** N3P-C-09 fixes the label that content must carry. It cannot detect a person who retypes a secret from memory, or an agent whose output is copied out of the system.

- **Five minutes is a window.** A clearance withdrawn at noon can still open an item until five past (N3P-C-06). An emergency revocation is no faster than the store that carries it.

- **Classification-vocabulary residual.** `pact/05-envelope-schema.md@v1.7` §4.3 records one unavoidable residual: PACT's `C3 SECRET` maps to the canonical schema's orphan token `internal`. A reader of a wire record who assumes the schema's surface ordering under-reads a wire `internal` record as low-sensitivity when it is `C3`. This spec's ordinal-only comparison (N3P-C-02) is what keeps the residual a *legibility* problem rather than an enforcement one; it is not fixed here and is not fixable here.

---

## 11. Honest limitations and open items

This section separates three things a reader must not confuse: what this spec **decided** where its sources were silent or in conflict; what it deliberately **left open**; and what it **cannot do**.

### 11.1 Decisions taken where the sources did not settle the question

| # | Question | Sources' state | Decision taken here | Where |
| --- | --- | --- | --- | --- |
| O1 | Which classification vocabulary is normative | PACT Core Thesis §6.2 and `pact/05-envelope-schema.md@v1.7` §4.1 use `PUBLIC / RESTRICTED / CONFIDENTIAL / SECRET / TOP SECRET`. Government information frameworks use other names, such as `OFFICIAL` and `SENSITIVE`, for the lower levels. | The published names are used. Other names are **not** accepted aliases (N3P-C-02). A deployment that uses them maps them before authoring. | §0, N3P-C-02 |
| O2 | Does clearance attach to a position or to a person | Thesis §6 attaches it to the role; the same section's table requires "individual clearance + NDA" at C3 and "board clearance + vetting" at C4 — person-attached preconditions. Not reconciled anywhere. | Split at the C2/C3 boundary, which is where the precondition itself changes from role-level to individual: `C1`/`C2` bind the position, `C3`/`C4` bind `(position, occupant)` and lapse on occupant change. | N3P-C-08 |
| O3 | Does an acting occupant inherit the vacated role's clearance | `pact/01-accountability-grammar.md@v1.2` N1-V-16 gives an acting occupant the acted-in Role's **envelope** and says nothing about its clearance. | Fail closed at `C3` and `C4`: an acting designation conveys neither. The position's own `C1` or `C2` grant stays usable, because it was never made to a person. | N3P-C-08 |
| O4 | What a lapsed clearance falls to | The thesis is silent. Falling by one level is the common alternative. | Fall to `C1` — the highest level requiring no pre-clearance — because every level above `C1` exists by virtue of a pre-clearance that has now expired. | N3P-C-05 |
| O5 | Is the envelope's Data Access ceiling a third term in effective clearance | Thesis §6.3 gives the two-term form `min(role.max_clearance, posture_ceiling)`. `pact/02-operating-envelope.md@v1.2` N2-EE-01 and §3.3 independently give the envelope a Data Access ceiling that a task envelope may narrow. The two are never composed in one expression. | Three terms. Omitting the envelope term would let a task envelope explicitly scoped to `C1` be bypassed by a `C3`-cleared principal at `Delegated` posture, which defeats the task-envelope layer entirely. | N3P-D-01 |
| O6 | How wide the mandatory `held` band must be, and at what auto:held ratio dereliction is flagged | Thesis §5.4 names gradient dereliction, `pact/02-operating-envelope.md@v1.2` N2-DR-07 requires the ratio, and neither gives a threshold for it. | The band MUST be non-empty (structural); no numeric width and no ratio threshold is specified. Both are deployment calibration, and a number invented here would be fabricated precision. | N3P-G-06 |
| O7 | Whether the bridge approver may be an ancestor other than the *lowest* common ancestor | Settled by `pact/01-accountability-grammar.md@v1.2` N1-B-05 and N1-B-06: the lowest common ancestor approves, and approval passes upward only where that Role is not executing or not independent. | None taken here. The clause is cited. | N3P-B-04 |
| O14 | Does a sharing policy replace a clearance at `C1` | Thesis §6.2 says a cross-containment policy is sufficient pre-clearance at `C1`. It does not say who grants `C1`. | No check of the person is needed at `C1`, but the unit head still grants it. A sharing policy opens a path and never adds a clearance, so the two checks stay independent (N3P-B-01). | §3.2 |

### 11.2 Left open — this spec declines to invent a requirement

- **O12 — how much to record.** No published standard states a general rule to record as little as possible. The guidance of §10 rests on PACT Core Thesis §12.8.
- **O16 — whether a compartment is still needed.** N3P-C-03 gives each compartment an owner and rules for its end. No source fixes how often its need is reviewed.

### 11.3 What this spec cannot do

- It cannot make clearance–seniority independence **true** in a deployment; it can only make its violation refuse-by-default (N3P-I-03) and its deliberate override attributable and countable. Falsification condition 3 remains an empirical question about adopters, now with an observable.
- It cannot verify that a knowledge item's classification is *correct*. Every rule here is downstream of a classification decision this spec places out of scope (§1.1). A systematically under-classified corpus defeats the whole model, and no structural rule detects it.
- Its evaluation status is the thesis's: descriptive, scenario-based (thesis §12.10). The conformance vectors in §8 are executable and are the strongest evidence this document offers; no implementation had been tested against them at the time of writing.
- It does not require a deployment to exercise its own stops, such as emergency revocation, and to record the date. The vectors test an implementation, not a deployment.
- It reports the ratio of approved to held actions, and not whether a reviewer has time to consider the held ones.
- It does not make the record of those who grant clearance checkable by someone outside their own clearance regime.

---

## 12. Cross-references

- [PACT-Core-Thesis.md](https://github.com/terrene-foundation/publications/blob/main/PACT-Core-Thesis.md) — §5.4 and §5.6 (gradient composition, per-dimension gradient configuration), §5.7 (EATP record mapping), §6 (knowledge clearance, the seniority fallacy, five levels, posture-gated effective clearance), §7.2–§7.4 (information barriers, clearance independence in practice), §12.8–§12.9 (surveillance, adversarial threats), §14 (falsification conditions). Prose, not normative clauses.
- `pact/01-accountability-grammar.md@v1.2` and `pact/02-operating-envelope.md@v1.2` — the grammar and addressing (§2 to §4), bridges (§5), envelope composition and tightening (§3 to §5) and the ratio of auto-approved to held (N2-DR-07).
- `pact/05-envelope-schema.md@v1.7` — §4.1 classification vocabulary and PACT-canonical ordinals; §4.2 ordering reconciliation and N7-C-02 ordinal-only comparison; §4.3 the `internal`-orphan residual; §3.6.4 the Data Access dimension's wire form.
- `pact/04-mcp-governance-enforcer.md@v1.12` — per-call effective envelope resolution, posture-transition cache invalidation (N4-19, N4-20) and the lifetime of a hold (N4-34 to N4-38), the runtime surface that consumes §5's effective clearance.
- `eatp/02-trust-lineage-chain.md@v0.9` — Element 3 (Constraint Envelope, the five constraint dimensions), Element 4 (Capability Attestation and its issuance preconditions, including the FULL-verification precondition N3P-C-07 inherits), Element 5 (the signed layout of an Audit Anchor, B-0 to B-7, and the profile conventions §9.1 uses), § ConfidentialityLevel (the five-level reasoning-trace classification PACT's levels are consistent with).
- `eatp/03-operations.md@v0.6` — § Operation 3: VERIFY (the four-zone authorization gradient), § Verification Levels (QUICK/STANDARD/FULL).
- `eatp/06-interoperability.md@v0.10` — § VerificationBundle, `verification.verification_level`: the depth vocabulary N3P-G-05 pins to.
- `eatp/07-conformance.md@v0.11`, `eatp/00-suite-conformance.md@v1.2` — conformance levels; §3.4 pin-register requirement.
- `eatp/09-tiered-audit-dispatcher.md@v1.7` — §4.1 reference tier set (`safety`, `delegation`, `verify`, `posture`, `recovery`) and retention/sealing policy; the tier routing of N3P-B-06, N3P-B-07, N3P-I-03 and §9.1.
- `eatp/11-posture-store.md@v1.5` — §5 `effective_posture` (binding D5) and its per-dimension resolution; N3-D-03 total-order assumption; N3-D-04 default ceiling.
- `eatp/12-trust-vault-key-binding.md@v1.3` — §4.2, §4.6: the *other* sense of "clearance" and the `missing-clearance` code this spec deliberately does not reuse (§0.3).
- `eatp/13-origin-authentication.md@v1.2` — §4 (final paragraph) and §8 (Guarantee bound 1): the depth-scoping precedent N3P-G-03 generalises.
- RFC 2119, RFC 8174 — normative keyword conventions.
