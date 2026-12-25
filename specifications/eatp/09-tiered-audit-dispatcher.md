# EATP-09: TieredAuditDispatcher

**Status**: Published; v1.7 amendment (supersedes v1.6)
**Version**: 1.7
**Date**: 2026-12-25
**Supersedes**: v1.6 (2026-12-24), v1.5 (2026-12-24), v1.4 (2026-12-23), v1.3 (2026-12-23), v1.2 (2026-08-25), v1.1.1 (2026-08-23), v1.1 (2026-06-15), v1.0 (2026-04-26)
**License**: CC BY 4.0
**Editor**: Terrene Foundation Standards Working Group

---

## 0. Conventions

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** in this document are to be interpreted as described in RFC 2119 and RFC 8174.

Conformance levels referenced by this spec follow `eatp/07-conformance.md@v0.11`: **Compatible**, **Conformant**, **Complete**.

This specification cites the foundational algorithm-identifier rules from `eatp/08-algorithm-identifier.md@v1.5` (decision identifiers D1, D2a/b/c/d, D3). Any amendment to that spec triggers a re-validation of this spec per the cross-spec amendment rule in `eatp/00-suite-conformance.md` §3.2, recorded in the §0.2 Pin register per §3.4 of that document.

## 0.1 Errata summary (v1.1)

This version is an erratum over v1.0. It adds one new normative clause (the sealed-tier dispatch-acceptance interlock, N9-S-01) and an authoritative statement of the reference tier set and its recognition outcome. It makes no breaking change to a conformant v1.0 deployment. Each entry below names the defect closed and the section that closes it; the rationale is recorded inline so an implementer can see why each change exists, not merely that it exists.

| Erratum                              | Defect in v1.0                                                                                                                                                                                                                                                             | Resolution in v1.1                                                                                                                                                                                                                                                                                                                                                                    |
| ------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| E1 (`wrong-tier` phantom)            | `eatp/10-shamir-recovery.md` N8-A-01 referenced a `wrong-tier` error code pointing at an `info` tier that is not in this spec's reference tier set, and the `dispatch()` contract has no machinery that produces `wrong-tier`. The code was unreachable against this spec. | §4.1 declares the five-tier reference set **authoritative at the reference level**, routes any unrecognized tier through **`unknown-tier`** (N9-D-02), and **retires `wrong-tier` with the name permanently reserved-never-reissued** (there is no reference `info` tier). Paired with the EATP-10 v1.1 strike of N8-A-01.                                                            |
| E2 (recovery-seal fail-closed brick) | §3.4 let a deployment restrict `dispatch()` against a sealed tier; the `recovery` tier is sealed **indefinitely** (§4.1), so a fail-closed dependent (e.g. EATP-12 N12-AU-02b) could be permanently bricked.                                                               | §3.4 adds **N9-S-01**: an indefinitely-sealed tier MUST accept `dispatch()` for the life of the seal (the seal blocks `rotate()`/compaction, **not** `dispatch()`); a transient at-rotation seal carrying a fail-closed dependent degrades as a retryable operational incident, never a permanent brick. §4.1 recovery-row sealing cell amended; §8 adds producer-side vector **V9**. |

This erratum and the coupled EATP-10 v1.1 erratum must be applied together. Per §10 cross-spec amendment propagation, this erratum touches **D4-adjacent** lifecycle text but does **not** amend binding **D4** itself, so it forces no D4 re-validation cascade; it forces only the paired EATP-10 N8-A-01 fix and a citation refresh in EATP-12 (`@v1.0` → `@v1.1`).

### 0.1.1 Errata summary (v1.1.1 — correction)

This is a PATCH erratum. It changes **no requirement, no conformance vector, and no runtime behaviour**; it corrects a §11 Appendix A record that was factually false and, by being false, granted a downstream hold that produced a safety-relevant defect.

| Erratum                   | Defect in v1.1                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | Resolution in v1.1.1                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| E3 (Appendix A inventory) | §11 grants a `@v1.0` hold to "a spec whose only dependency is the unchanged D4", and its inventory cell for **EATP-11** listed only the `posture` tier — omitting the `recovery` (N3-A-04) and `safety` (N3-A-05) emissions whose seal semantics the v1.1 erratum changed. EATP-11 is therefore not a D4-only consumer, and the hold the table appeared to authorise let the N9-S-01 fix sit unclaimed while a conformant v1.0 deployment could suppress the mandatory D6 downgrade. The PACT-04 and MCP-02 cells were incomplete in the same way (both name tiers this spec does not define); the PACT-05 pin cell was stale (it re-pinned to `@v1.1` and the table never caught up); EATP-00 and MCP-02 were absent from the table altogether. | §11 restates the deferral as a predicate the **consumer** determines and records in its own Pin register per `eatp/00-suite-conformance.md` §3.4, states explicitly that a consumer depending on §3.4 seal semantics or the §4.1 tier set is not a D4-only consumer, and demotes the "Inherits" column to a navigational summary that MUST NOT be read as authoritative. The table is corrected and completed: the EATP-11, PACT-04 and MCP-02 inventories now name their tier dependence, the PACT-05 pin cell is corrected, and EATP-00 and MCP-02 are added. |

Because this erratum touches neither **D4** nor any normative clause, every consumer re-pin it forces is a suffix-only hygiene bump. It predicted that the two consumers then holding at `@v1.0` would refresh their `Reviewed against` and keep their holds; **in the event both holds were discharged**, because PACT-04 v1.1 and MCP-02 v1.1 re-validated the §4.1 tier set itself rather than re-earning a hold against it. Corrected here rather than left standing.

### 0.1.2 Errata summary (v1.2 — reconciliation)

This version is a MINOR erratum over v1.1.1. It re-pins this spec's `eatp/08-algorithm-identifier.md` citation from `@v1.0` to `@v1.1.1` and performs the re-validation that pin was held open for. It is **not** documentation-grade: E4 changes the disposition of a record a v1.1.1 verifier was required to reject, and E5 adds a REQUIRED export clause, so a conformant v1.1.1 deployment must change behaviour. Each entry below names the defect closed and the section that closes it.

| Erratum                                | Defect in v1.1.1 | Resolution in v1.2 |
| -------------------------------------- | ---------------- | ------------------ |
| E4 (receipt rule contradicts D2d)      | §3.1 states *"A receipt without a parseable `alg_id` MUST be rejected per D2b."* That was correct against the pinned `eatp/08@v1.0`, a version in which §3.1 typed `alg_id` only as a string with no pinned on-wire shape and §5.3 carried no `alg-id-shape-mismatch` code, so "unparseable" and "absent" were one condition and **D2b** (§4.2) owned it. `eatp/08` v1.1 §4.5 created a **mandatory acceptance path** — D2d — for exactly the unparseable form: a signed nested-object `alg_id`, or the algorithm carried only in unsigned `algorithm` metadata. Its §3.1 and §5.1 step 1 both require routing a candidate record through §4.5 **before** any shape rejection applies, and §5.3 assigns the residual rejections to `alg-id-shape-mismatch`, `monotonic-upgrade-violation` and `pre-registry-form-after-sunset` — none of which D2b owns. Re-pinning without amending §3.1 would have shipped two contradictory MUSTs into a Published standard. | §3.1 is replaced with a disposition that separates **emission** (a top-level JSON string registry token per `eatp/08` §3.1 / D2b; D2d is an acceptance path, never an emission licence) from **verification** (absent `alg_id` → D2a/b/c; nested-object or unsigned-`algorithm`-metadata → D2d §4.5; an unregistered top-level string, including the deprecated literal `ed25519+sha256` → `unsupported-algorithm`, which no witness rescues). §3.5 gains the D2a/D2d acceptance-logging obligation `eatp/08` §4.1 and §4.5 place on every verifier. §0, §9, §10 and §11 re-pin to `@v1.1.1` and their decision inventories gain **D2d**. |
| E5 (export omits the D2a/D2d witness)  | N9-X-03 clause 5 delegates to *"any algorithm-identifier metadata required by `eatp/08`@v1.0"*, and §7.1's closing paragraph names the witness service as a **Complete**-level dependency. `eatp/08` v1.1 §4.1 added a **third** D2a condition — the chain head's date MUST be independently witnessed under §4.3 — and §4.3.1 pinned the marker to `{principal, first_seen, marker_sig}` with a normative detection rule at §4.3.2. An export whose range carries an implicit-v1 or D2d anchor is therefore **not** offline-verifiable at **Conformant** level: the receiver holds no marker, and the only witness the section mentions is the unrelated D4 global-anchor witness. Two different witnesses at two different conformance levels were being named by one word. | N9-X-03 gains clause **6** — the signed `eatp/08` §4.3.1 marker for every legacy anchor in the exported range, including the out-of-range predecessor of clause 2 — and the closing paragraph separates the two witnesses by conformance level: the D2a/D2d adoption-marker witness is REQUIRED at **Conformant** whenever the range carries a legacy anchor, while the D4 global-anchor inclusion proofs of clause 4 remain a **Complete**-level requirement. |

No **D4** surface is touched: E4 and E5 amend §3.1, §3.5 and §7.1 N9-X-03, none of which D4 owns, so a consumer whose dependence on this spec is D4 alone re-pins suffix-only under the §11 predicate. Per §10 cross-spec amendment propagation, the specifications that cite this one are: **EATP-00, EATP-10, EATP-11, EATP-12, PACT-04, PACT-05, MCP-02**.

This erratum also re-pins `eatp/07-conformance.md` `@v0.2` → `@v0.3`. That draft's v0.3 change is additive — a Level-2 dispatcher-mediation bullet and two Level-3 VerificationBundle bullets — and this spec cites EATP-07 only for the conformance-level taxonomy (§0), which v0.3 leaves untouched; the re-pin is suffix-only.

### 0.1.3 Errata summary (v1.3)

This is a MINOR erratum over v1.2. It carries into the dispatcher the signed layout of an Audit Anchor that `eatp/02-trust-lineage-chain.md` v0.4 fixes (B-0 to B-7). A conformant v1.2 deployment must change behaviour. Anchors issued before adoption keep their layout and their names.

| Erratum | Defect in v1.2 | Resolution in v1.3 |
| --- | --- | --- |
| E6 (an anchor signed before it is linked) | §3.2 assumes that the dispatcher sets `previous_anchor_hash` and then signs. Where the anchor is signed first, nothing signed records its position. | §3.2 has the dispatcher keep the signed `DispatchReceipt` for as long as the anchor, and refuse an anchor whose signed `tier` is not its tier argument. A purge removes the receipt with the anchor (§4.3). |
| E7 (order of a rotation) | §3.3 records the hash of the new segment's genesis in the receipt, but does not say that the genesis comes first. | §3.3 states the order. |
| E8 (a purge breaks the backward walk) | A `PurgeReceipt` does not name the anchor before the purged range, so anchors kept before it cannot be reached. | §4.3 adds `prior_anchor_hash`, one receipt for each contiguous run, and a rule that keeps the adoption anchor. |
| E9 (Merkle root undefined) | §5.2 allows a Merkle root and defines no construction. | §5.2 names the RFC 6962 tree hash and its leaves. |
| E10 (free text in a signed record) | N9-D-05 puts the justification for an override inside a record that cannot be edited. | N9-D-05 carries a reference to the document instead. |
| E11 (export) | N9-X-03 does not cover an anchor with no attested time, the evidence that an emitter adopted the new layout, or the receipt that proves the position of an anchor signed before it was linked. | N9-X-03 gains clauses 7 to 9. |
| E12 (anchors with no fixed members) | This specification requires several anchors and does not fix their members. | §4.4 adds a profile and a fixture for each. §4.1 sends the result of an action that was held and then approved to `delegation`. §7.3 maps `severity`. |

**D4** is unchanged: the global anchor stays mandatory at Conformant, and external witnessing at Complete. Specifications that cite this one and require re-validation: EATP-00, EATP-06, EATP-07, EATP-10, EATP-11, EATP-12, PACT-01, PACT-02, PACT-04, PACT-05 and MCP-02.

### 0.1.4 Errata summary (v1.4)

This is a MINOR erratum over v1.3. It adds requirements on dispatch, export and verification, so an implementation of v1.3 must change. The signed bytes of an Audit Anchor do not change.

| Erratum | Defect in v1.3 | Resolution in v1.4 |
| --- | --- | --- |
| E13 (the receipt had no form) | §3.2 relies on a signed `DispatchReceipt` and fixes neither its members nor its key. Two implementations could not read each other's receipts. | §3.2 (**N9-D-06**) fixes the members, the signed bytes, the encoding and the key, with a fixture. |
| E14 (one signed anchor, dispatched twice) | In substrate framing the signature does not cover the anchor's position. A signed approval dispatched again received a new hash and a valid receipt. | **N9-D-07**: a signed anchor that carries `record_format` enters a tier once. |
| E15 (keys) | Clause 5 of N9-X-03 exports the dispatcher's key only, so the other signatures cannot be checked offline. | Clause 5 covers every signer, and says that a signature under a key the receiver cannot check proves nothing. |
| E16 (a dropped tail) | The head that a global anchor commits can lie after the exported range, so anchors missing from the end of an export went unnoticed. | Clause 3 extends the export to a committed head. A receiver reports `tail-incomplete`, `tail-open` and `uncommitted`. |
| E17 (markers and unproven positions) | An export could leave out one of two adoption markers, and could omit the global anchors that prove part of a walk. | Clause 8 requires both. §3.5 reports `position-unproven`. §3.2 has the dispatcher refuse an anchor in the old layout after adoption, even when the adoption anchor has been purged. |
| E18 (a time that does not exist) | `range_start` and `range_end` could not describe a run whose end has no attested time. | They may be `null` (§4.4), on `tier_purged` and `tier_compacted`. |
| E19 (evidence without a place) | N9-X-01 allows only anchors in a JSONL export. | N9-X-01 defines the other lines. |
| E20 (a root that cannot be opened) | Where a global anchor commits a Merkle root, a receiver of one tier could not check that tier's head against it. | §5.2 defines `tier_head_proof`, with a fixture, and N9-X-01 and clause 3 export it. |
| E21 (a gap without its receipt) | No clause exported the receipt for a purge inside the exported chain, so an honest export looked altered. | Clause 3 exports it, and §3.5 says when a gap is accepted. |

Vector V10 tests these. **D4** is unchanged: what a global anchor commits, and who signs and witnesses it, stay the same. Specifications that cite this one and require re-validation: EATP-00, EATP-02, EATP-03, EATP-06, EATP-07, EATP-10, EATP-11, EATP-12, PACT-01, PACT-02, PACT-04, PACT-05 and MCP-02.

### 0.1.5 Amendment summary (v1.5)

| Change | Gap in v1.4 | Resolution in v1.5 |
| --- | --- | --- |
| E22 (access decisions) | `pact/03-knowledge-clearance.md@v1.1` N3P-B-07 keeps some access decisions for seven years. §4.1 gave `delegation` no such class of event, and gave `verify` every outcome that is not a denial. | §4.1 names these decisions under `delegation` and excepts them from `verify`. |
| E23 (compaction) | §4.1 calls compaction hash-preserving, and V7 requires `verified`. Nothing fixed the block or let a walk cross it, so an honest compacted chain read as `tampered_at`. | §4.3 (**N9-R-03**) fixes the block, with a fixture. §3.5 says when a walk crosses it and what the receiver no longer sees. |
| E24 (a replaced dispatcher key) | A retired or stolen key could still sign receipts and global anchors that a verifier accepted. | §5.2 (**N9-G-05**) says what the replaced key still proves, how the change is made, and how honest records stay provable after a theft. |
| E25 (the witness of the closing global anchor) | Clause 4 of N9-X-03 asked for proofs only for global anchors in the range. The one that closes the export lies after it, and a stolen key could forge it unnoticed at Complete. | Clause 4 covers every global anchor that the export carries. |
| E26 (a terminated tier) | Global anchors commit no head for a tier that has ended, so a complete export read as `tail-incomplete`. | The end check uses `final_head_hash` of the termination receipt. Where a root is committed, two proofs show that the tier was not opened again. |
| E27 (three gaps in wording) | §3.2 did not say what happens when the list of adopted emitters cannot be rebuilt. Clause 3 asked for proofs that cannot exist. `eatp/02` B-0b did not say plainly that emitters whose anchors one dispatcher key signs share a key. | §3.2, clause 3 and B-0b say so. |
| E28 (three gaps in reporting) | §3.5 named no result for an anchor whose profile the verifier does not know, and did not say which receipt decides where a compacted run was later purged. Clause 6 did not export what shows that an older tier ended before the upgrade. | §3.5 adds `profile-unknown` and says that the purge receipt decides. Clause 6 exports the evidence. |

**What an existing deployment must do.**

- *Access decisions.* A deployment that adopts `pact/03` sends these decisions to `delegation`, and plans storage for seven years of them.
- *Compaction.* A dispatcher that compacts writes the block of N9-R-03 and keeps it. For a run compacted earlier it issues a second receipt, if it still holds the hashes of the run.
- *Key replacement.* A dispatcher that has replaced its key exports the evidence of N9-G-05, and reissues receipts where that clause requires it.
- *Exports.* They carry the new evidence of clauses 3 and 4. A verifier applies §3.5, N9-G-05 and the end check as amended.

The members of an Audit Anchor and of a receipt do not change, and no record already issued becomes invalid. The tier set, retention and sealing do not change. **D4** is unchanged: the global anchor stays mandatory at Conformant, and external witnessing at Complete. Vectors V7 and V11 test these.

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). Citing specifications requiring re-validation: EATP-00, EATP-02, EATP-03, EATP-06, EATP-07, EATP-10, EATP-11, EATP-12, PACT-01, PACT-02, PACT-04, PACT-05 and MCP-02.

### 0.1.6 Amendment summary (v1.6)

| Change | Gap in v1.5 | Resolution in v1.6 |
| --- | --- | --- |
| E29 (who may be the outside witness) | §5.4 listed a witness service run by the Foundation. The Foundation publishes this standard, so its own record could have been what proves conformance to it. | §5.4 lists an independent organization instead. **N9-G-06** bars the Foundation from counting as the witness, and has a Complete dispatcher say who runs each one. New vector V12 tests it at Complete. |

**What an existing deployment must do.** A deployment at Complete publishes who runs each witness it uses. One that relies on a Foundation witness moves to another. Until it has, it follows N9-G-04(c) and claims Conformant only. What such a witness recorded before 2026-12-24 keeps its standing.

No signed byte, hash or fixture changes. **D4** is amended in one respect: which witness counts at Complete. The global anchor stays mandatory at Conformant, and external witnessing at Complete.

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). Citing specifications requiring re-validation: EATP-00, EATP-02, EATP-03, EATP-06, EATP-07, EATP-10, EATP-11, EATP-12, PACT-01 to PACT-07 and MCP-02.

### 0.1.7 Amendment summary (v1.7)

| Change | Gap in v1.6 | Resolution in v1.7 |
| --- | --- | --- |
| E30 (signatures that two implementations read alike) | §3.2 fixed the encoding of a receipt's signature, and no clause fixed that of an anchor. Neither said whether the bytes or their digest are signed. | §3.2, §5.2 and N9-X-01 take the rules of `eatp/08` §3.5 (SIG-1 to SIG-3) and `eatp/02` B-7(i). |
| E31 (nothing to test against) | The receipt and the global anchor were printed without a signature. | §3.2 and §5.2 print keys and signatures. |
| E32 (a lineage nobody can check) | An export gave `lineage_hash` and no way to see what it covers. | N9-X-01 lets an export carry the lineage object of `eatp/02` B-7(j). §3.5 says what a chain walk does not check. |
| E33 (a section that does not exist) | §1.1 sent key management to a section that `eatp/05` does not have. | §1.1 says that no specification of the suite covers it, and which rules here bind the key. |

**What an existing deployment must do.** In this order:

1. *Receivers* accept the form of SIG-3 beside the form they read today, and accept the line `trust_lineage`.
2. *Dispatchers and emitters* sign and export in the form of SIG-3, and export lineage objects where wanted. One that signed digests corrects its signer first. A dispatcher that did so issues new receipts, as N9-D-06 allows for a receipt of another form.
3. *Holders of stored anchors* write each `signature` and `reasoning_signature` of an anchor that carries `record_format`, and each receipt's, in the form of SIG-3. No signed byte, hash or link changes.
4. *Receivers* then refuse every other form, and pass V13.

The members of an Audit Anchor and of a receipt, the tier set, retention, sealing and **D4** do not change. No published hash changes.

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). Citing specifications requiring re-validation: EATP-00, EATP-02, EATP-03, EATP-06, EATP-07, EATP-08, EATP-10, EATP-11, EATP-12, PACT-01 to PACT-07 and MCP-02.

### 0.2 Pin register

Cross-spec citations in this document whose pinned version diverges from the cited spec's current
version, with the review that put each one there. Required by `eatp/00-suite-conformance.md` §3.4.
A pin equal to its target's current version needs no
row. **`Reviewed against` is the version actually read when reaching the verdict** — a hold expires
when the cited spec moves past it, so a hold is re-earned at each amendment, never inherited.

_No divergent pin: as of v1.2 every cross-spec citation in this document is current. The `eatp/08-algorithm-identifier.md` `@v1.0` hold recorded here on 2026-08-23 is **discharged** — see §0.1.2 E4/E5 for the re-validation that discharged it._

_`pact/05-envelope-schema.md` re-pinned `@v1.1` → `@v1.2` on 2026-12-23. **Reviewed against** v1.2, which corrects the direction of classification-ceiling comparison (the lower ordinal is the more restrictive) says that `force_install` is one of two widening primitives, and adds the installer Role's stable identifier to the `force_install` anchor. **Basis:** this spec cites it only as a source of audit events, and v1.2 changes no event, tier or severity. The added field is in an anchor's body, which the dispatcher does not read. Suffix-only; this spec's version does not move._

_`pact/04-mcp-governance-enforcer.md` re-pinned `@v1.4` → `@v1.5` on 2026-12-23. **Reviewed against** v1.5, which records a `BOD` decision by its resolution (N4-13a), adds a stable identifier beside each role address (N4-30, N4-37), says that role reassignment includes a move of any ancestor (N4-19), re-holds an action whose bypass was revoked (N4-10), and evicts a cached envelope when the bypass that widened it ends (N4-19). **Basis:** this spec cites it as a source of anchors and depends on the tier each goes to. v1.5 adds no anchor type and changes no tier, severity or priority. Suffix-only; this spec's version does not move._

_`eatp/11-posture-store.md` re-pinned `@v1.1.1` → `@v1.2` on 2026-12-23. **Reviewed against** v1.2, which ends a raise made on evidence when that evidence ends (N3-EP-08), requires the configuration to be registered (N3-S-08) and adds `effective_posture_until` (N3-EP-11). **Basis:** this spec cites it as a source of anchors for the `posture` tier. v1.2 adds three kinds of anchor to that tier: the fall when evidence ends, the registration of a configuration and the withdrawal of evidence. It names no other tier and changes no retention, sealing or dispatch rule. The caller names the tier (N9-D-02), so the dispatcher needs no change. The `posture` row of §4.1 describes the tier as holding posture transitions; the last two are the events that cause one. A fall takes effect even where its anchor is written late, which is a rule for the store and not for `dispatch()`. Suffix-only; this spec's version does not move._

_`pact/04-mcp-governance-enforcer.md` re-pinned `@v1.5` → `@v1.6` on 2026-12-23. **Reviewed against** v1.6, which stops serving a cached envelope once the evidence behind a posture it depends on has ended (N4-19, N4-20), and re-holds an approved action when that evidence has ended or its skill's binding is suspended (N4-10). **Basis:** this spec cites it as a source of anchors and depends on the tier each goes to. v1.6 adds no anchor and changes no tier. Suffix-only._

_`pact/05-envelope-schema.md` re-pinned `@v1.2` → `@v1.3` on 2026-12-23. **Reviewed against** v1.3, which applies a skill's posture floor at every execution (N7-V-04a) and replaces a reference to an undefined rule with the rule in words (§5.1). **Basis:** this spec cites it as a source of audit events. v1.3 adds none. Suffix-only._

_`eatp/03-operations.md` re-pinned `@v0.3` → `@v0.4` on 2026-12-23. **Reviewed against** v0.4, which adds a pointer to `eatp/11` N3-EP-08 under Posture Transition Triggers. **Basis:** this spec cites the AUDIT operation, which is unchanged. Suffix-only._

_`eatp/07-conformance.md` re-pinned `@v0.5` → `@v0.6` on 2026-12-23. **Reviewed against** v0.6, which adds a pointer to `eatp/11` N3-EP-08. **Basis:** this spec cites it for the conformance levels, which are unchanged. Suffix-only._

_`eatp/10-shamir-recovery.md` re-pinned `@v1.2` → `@v1.3` on 2026-12-23. **Reviewed against** v1.3, which gives its vector V6 an `EvidenceBasis` and amends D6 so that a recovery never raises a posture. **Basis:** this spec cites it for the ritual records sent to the `recovery` tier, which are unchanged. Suffix-only._

_`eatp/08-algorithm-identifier.md` re-pinned `@v1.1.1` → `@v1.2` on 2026-12-23. **Reviewed against** v1.2, which amends D1 (§3.4: an anchor carrying `record_format` is hashed as `eatp/02` B-7(b-bis) states) and exempts anchors already in a chain from re-signing (§7.3). **Basis:** §3.2, §3.5 and §5.1 apply D1 and are **affected**. §5.1 now says what `H` covers for a parent that carries `record_format`, and §3.2 and §3.5 take the rule from D1 by reference. The §3.1 disposition of a receipt rests on D2a to D2d, §4.5 and §5.1 of that spec, all unchanged. The mid-chain rotation of V5 is unchanged._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.3` → `@v0.4` on 2026-12-23. **Reviewed against** v0.4, which fixes the signed layout of an Audit Anchor in Element 5 (B-0 to B-7) and closes its signed members to unlisted ones. **Basis:** §1 now names the layout among the things Element 5 specifies. The chain property that §2 reasons from, each anchor hashing the one before it, is unchanged._

_`eatp/03-operations.md` re-pinned `@v0.4` → `@v0.5` on 2026-12-23. **Reviewed against** v0.5, which adds profiles for three Audit Anchors under AUDIT and has a human override cite its justification by reference. **Basis:** the AUDIT lifecycle, whose submission step this spec specifies, is unchanged. The new `verify_outcome` goes to `verify`, or to `safety` when `BLOCKED`, which is what §4.1 says of those tiers._

_`eatp/10-shamir-recovery.md` re-pinned `@v1.3` → `@v1.4` on 2026-12-23. **Reviewed against** v1.4, which makes the `RecoveryRitualRecord` an Audit Anchor whose people are carried as commitments (§9.1, N8-A-03 to N8-A-09). **Basis:** the ritual record still goes to the `recovery` tier (N8-A-01), with a second anchor to `safety` in the cases N8-A-02 and N8-PO-04 already named. N8-A-09 cites N9-X-03 and relaxes nothing in it._

_`eatp/11-posture-store.md` re-pinned `@v1.2` → `@v1.3` on 2026-12-23. **Reviewed against** v1.3, which gives the posture anchors a fixed layout (§6.5), makes `reason` a code (N3-T-01) and forbids new identifiers that contain `@` (N3-R-04). **Basis:** §6.5 of that spec sends every posture anchor to `posture`, and adds `recovery` or `safety` in the two cases N3-A-04 and N3-A-05 already required. §4.1 is unchanged by it._

_`pact/04-mcp-governance-enforcer.md` re-pinned `@v1.6` → `@v1.7` on 2026-12-23. **Reviewed against** v1.7, which adds a reason code to N4-21 (`content_hash_key_unavailable`, `Blocked` in every `FailureMode`), keyed hashes (N4-39 to N4-42), profiles (§6.3, B-8) and two tier rules (N4-8a, N4-11). **Basis:** this spec depends on the tier of each PACT-04 anchor, and is **affected**: the result of an action held and then approved now goes to `delegation`, which §4.1 states and Appendix A records, and a hold for an unavailable engine goes to `safety`._

_`pact/05-envelope-schema.md` re-pinned `@v1.3` → `@v1.4` on 2026-12-23. **Reviewed against** v1.4, which gives its anchors profiles (§6.6.1), records a call to a server without an envelope by its verdict anchor (N7-T-03) and records a fixed acknowledgement marker (N7-FI-03). **Basis:** its anchors go to `delegation` and `safety`, as before. The separate anchor for a call to a server without an envelope is withdrawn, and this spec never named it._

_`eatp/07-conformance.md` re-pinned `@v0.6` → `@v0.7` on 2026-12-23. **Reviewed against** v0.7, which excludes an Audit Anchor already in a chain from automatic re-signing and names all nine clauses of N9-X-03. **Basis:** this spec cites it for the names of the conformance levels, which are unchanged._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.4` → `@v0.5` on 2026-12-23. **Reviewed against** v0.5, which bars an old-form anchor from a tier that has ever accepted its emitter's adoption anchor, says whose an earlier anchor is, has every adoption marker exported, and says which positions a verifier reports as `position-unproven` (B-0b). **Basis:** B-0b is **affected**, and clauses 6, 8 and 9 of N9-X-03 are the re-validation: they carry every marker and use the report `position-unproven`, and §3.2 keeps the list that B-0b's refusal needs. The signed members of an anchor and what its hash covers (B-7(a) to B-7(b-bis)) are unchanged, except that the ranges of §4.4 here may be `null`._

_`pact/04-mcp-governance-enforcer.md` re-pinned `@v1.7` → `@v1.7.1` on 2026-12-23. **Reviewed against** v1.7.1, which rewords one sentence of N4-21 and corrects one basis in its own §0.2. **Basis:** this spec depends on the tier of each PACT-04 anchor. v1.7.1 changes no anchor and no tier._

_`eatp/07-conformance.md` re-pinned `@v0.7` → `@v0.8` on 2026-12-23. **Reviewed against** v0.8, which extends the Level-2 and Level-3 export bullets to match N9-X-03. **Basis:** this spec cites it for the names of the conformance levels, which are unchanged._

_`pact/05-envelope-schema.md` re-pinned `@v1.4` → `@v1.5` on 2026-12-24. **Reviewed against** v1.5, which refuses an install whose envelopes cannot be read or are not in force (N7-V-06), gives each refusal one code (N7-V-07), and says how a refused upgrade is recorded (§6.7). **Basis:** this spec cites it only as a source of audit events. v1.5 adds no subtype and moves no anchor to another tier or severity. The new codes and the new member are in the anchor's body, which the dispatcher does not read._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.5` → `@v0.6` on 2026-12-24. **Reviewed against** v0.6, which lists `pact/03`, `pact/06`, `pact/07` and the new versions of `eatp/09` and `pact/04` in the table after B-0, points to the new profiles, lets type `c` commit to another value where a profile says so, and amends B-0b for compacted runs and for emitters whose anchors one dispatcher key signs. **Basis:** the signed members of an anchor, what its hash covers (B-7) and B-0b's rule on what an adoption anchor bars are unchanged. B-0b now lets a walk cross a compacted run, which N9-R-03 defines, and says that emitters whose anchors one dispatcher key signs adopt together; §3.2 applies the list to them as one emitter._

_`pact/04-mcp-governance-enforcer.md` re-pinned `@v1.7.1` → `@v1.8` on 2026-12-24. **Reviewed against** v1.8, which adds N4-43, on the blocks that `pact/07` requires, and says that the list of N4-21 covers unavailability only. **Basis:** this spec depends on the tier of each PACT-04 anchor. A block under N4-43 goes to `safety`, as every `Blocked` verdict does (N4-8a)._

_`pact/03-knowledge-clearance.md` `@v1.0` is a new citation on 2026-12-24. **Reviewed against** v1.0. **Basis:** §4.1 takes from N3P-B-07 which access decisions go to `delegation`, and changes none of them._

_`eatp/08-algorithm-identifier.md` re-pinned `@v1.2` → `@v1.3` on 2026-12-24. **Reviewed against** v1.3, which accepts an implicit-v1 record at the start of a chain that has since moved to `alg_id` (D2a, §4.1 condition 3), and says how "previously" is judged in D2b and D2d. **Basis:** D1, D2c, D3 and the error codes of §5.3 are unchanged. §3.1 and §3.5 here apply D2a and D2d by reference. **V5 and V10 are unaffected.** A walk under §3.5 is what shows the order that condition 3 asks for, so a chain with older records and later ones that carry `alg_id` verifies._

_`eatp/07-conformance.md` re-pinned `@v0.8` → `@v0.9` on 2026-12-24. **Reviewed against** v0.9, which extends the Level-2 and Level-3 export bullets to match N9-X-03. **Basis:** this spec cites it for the names of the conformance levels, which are unchanged._

_`eatp/11-posture-store.md` re-pinned `@v1.3` → `@v1.4` on 2026-12-24. **Reviewed against** v1.4, which refuses a person's posture history to everyone but that person (N3-S-09 to N3-S-11). **Basis:** v1.4 adds no anchor, tier or signed member. N3-S-09 also binds a system that holds posture anchors, which includes a dispatcher. It allows an export of a range to verify the chain, which is what §7 defines, and bars one filtered or grouped by person, which §7 does not offer._

_`pact/01-accountability-grammar.md` re-pinned `@v1.1` → `@v1.2` and `pact/02-operating-envelope.md` `@v1.1` → `@v1.2` on 2026-12-24. **Reviewed against** v1.2 of each. Both limit what is reported about one person, and refuse other uses of the anchors behind it. **Basis:** §4.4 cites both for the form of an anchor. Neither changes a profile, a subtype or a tier._

_`pact/05-envelope-schema.md` re-pinned `@v1.5` → `@v1.6` on 2026-12-24. **Reviewed against** v1.6, which refuses a list of one person's past installs (N7-FI-05) and says when an expired `force_install` is reconciled (N7-FI-06). **Basis:** this spec cites it only as a source of audit events. v1.6 changes no subtype, tier or fixture._

_`eatp/03-operations.md` re-pinned `@v0.5` → `@v0.6` on 2026-12-24. **Reviewed against** v0.6, which stops a pattern of behavior from lowering the posture of a principal known to be a person (*Posture Transition Triggers*). **Basis:** this spec cites it for the lifecycle of AUDIT, which is unchanged._

_`eatp/08-algorithm-identifier.md` re-pinned `@v1.3` → `@v1.4` on 2026-12-24. **Reviewed against** v1.4, which does not count a witness run by the Foundation for an adoption or first-v2 marker (D2c, §4.3). **Basis:** D1, D3 and the marker shape of §4.3.1, which clause 6 of N9-X-03 carries, are unchanged. The new limit is N9-G-06 of this spec, applied to markers._

_`pact/04-mcp-governance-enforcer.md` re-pinned `@v1.8` → `@v1.9` on 2026-12-24. **Reviewed against** v1.9, which refuses a skill's action in every `FailureMode` where its forced install has expired and cannot be reconciled (N4-25), and has the cache check that expiry at every lookup (N4-19). **Basis:** this spec cites it as a source of audit events. The new refusal is a `Blocked` verdict, which N4-8a there already sends to `safety`. No subtype, tier or signed member changes._

_`eatp/08-algorithm-identifier.md` re-pinned `@v1.4` → `@v1.5` on 2026-12-25. **Reviewed against** v1.5, which adds SIG-1 to SIG-5 (§3.5), the codes `signature-invalid`, `signature-encoding` and `record-kind-mismatch` and vectors V10 to V12, requires V9, and reads the date of a Genesis Record from `created`. **Basis:** this spec is **affected** where it signs or exports, and §3.2, §5.2 and N9-X-01 are the re-validation. The JCS bytes that N9-D-06 signs and its padded base64 already meet SIG-1 and SIG-3. D1, D2b to D2d and D3 are unchanged, and so is D2a apart from that date._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.6` → `@v0.7` on 2026-12-25. **Reviewed against** v0.7, which adds B-7(i) on the signature and B-7(j) on the input of `lineage_hash`, with vectors. **Basis:** the signed members of an anchor, what its hash covers and B-0b are unchanged, so every fixture of §4.4.1 stands. Their `lineage_hash` is a placeholder. §3.5 and N9-X-01 take the lineage reports and the lineage object from B-7(j)._

_`eatp/07-conformance.md` re-pinned `@v0.9` → `@v0.10` on 2026-12-25. **Reviewed against** v0.10, which names SIG-1 to SIG-5, B-7(j) and the format marker of `eatp/02` LR-1 at Levels 1 and 2. **Basis:** this spec cites it for the names of the conformance levels, which are unchanged._

_`eatp/11-posture-store.md` re-pinned `@v1.4` → `@v1.5` on 2026-12-25. **Reviewed against** v1.5, which has N3-A-02 take the lineage hash of an anchor that carries `record_format` from `eatp/02` B-7(j). **Basis:** N3-A-02 changes how one signed value is computed and adds no anchor, tier or member. The tiers that N3-A-01, N3-A-04 and N3-A-05 use are unchanged. §3.5 already says that a chain walk does not check that value._

_`pact/04-mcp-governance-enforcer.md` re-pinned `@v1.9` → `@v1.10` on 2026-12-25. **Reviewed against** v1.10, which defines invalidation events as the list in item 2 of N4-19 and cites version 1.1 of the hook contract. **Basis:** this spec cites it as a source of audit events. No subtype, tier, severity or signed member changes, and N4-8a and N4-11 read as before._

_`pact/05-envelope-schema.md` re-pinned `@v1.6` → `@v1.7` on 2026-12-25. **Reviewed against** v1.7, which has a tool that issues or compiles an envelope refuse a limit name that the schema does not define (N7-S-04), limits N7-Y-01 to extension keys, and says whom a change to an ancestor's envelope reaches (§6.6.1). **Basis:** this spec cites it only as a source of audit events. v1.7 adds one code, `envelope-member-unrecognized`, to the body of `pact_skill_install_rejected`, which the dispatcher does not read. No subtype, tier or fixture changes._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.7` → `@v0.8` on 2026-12-25. **Reviewed against** v0.8, which fixes the form in which a party proves that it holds a key (KP-1 to KP-6), has a delegator obtain that proof before it names a new key in a marked delegation (KP-5), lets `delegate_key` name the key of an agent that signs only such proofs, and says who may issue a Capability Attestation for an agent (LR-7, *Who may attest*). **Basis:** the content of an Audit Anchor, its layout (B-7), B-0b and the profile conventions are unchanged. A possession proof is not an anchor and is not dispatched. A check of `lineage_hash` now also reports `lineage-mismatch` where the lineage has an attestation that the agent, or a party below it, issued (LR-7). That report stands beside the results of this specification, as before._

_`eatp/07-conformance.md` re-pinned `@v0.10` → `@v0.11` on 2026-12-25. **Reviewed against** v0.11, which has Level 1 make and check possession proofs as `eatp/02` KP-1 to KP-5 state, and has Levels 1 and 2 apply *Who may attest* of its LR-7. **Basis:** this spec cites it for the names of the conformance levels, which are unchanged._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.8` → `@v0.9` on 2026-12-25. **Reviewed against** v0.9, which lists the profile of `caller_refusals` and the new versions of `eatp/06`, `pact/04` and `interoperability/02` in the table after B-0 and under *Profiles*. **Basis:** the layout of B-7, B-0b and the profile conventions are unchanged. The new subtype names `safety` as its tier, which exists. A verifier that does not know it reports `profile-unknown`, as §3.5 states._

_`pact/04-mcp-governance-enforcer.md` re-pinned `@v1.10` → `@v1.11` on 2026-12-25. **Reviewed against** v1.11, which has the client's answers and the messages of a server on stdio evaluated (N4-3, §4.2), adds the value `input_required` of `result_status` (N4-11), has a kept result checked each time it is given (N4-14), and has an approval recorded only after the transport has answered (N4-10). **Basis:** this spec cites it as a source of audit events, and depends on the tier of each. N4-8a and the tier rule of N4-11 are unchanged. The new value is in the anchor's body, which the dispatcher does not read. The later check of N4-14 issues no verdict anchor and no result record. An access record of `pact/03` goes to the tier that N3P-B-07 names, as before._

_`pact/03-knowledge-clearance.md` re-pinned `@v1.0` → `@v1.1` on 2026-12-25. **Reviewed against** v1.1, which lets the approval of a held access count again when a kept result is given later (§6.5, KC-V21). **Basis:** §4.1 takes from N3P-B-07 which access decisions go to `delegation`, and that is unchanged. Each later giving of a held result adds one record there, because it is a release._

_`pact/04-mcp-governance-enforcer.md` re-pinned `@v1.11` → `@v1.12` on 2026-12-25. **Reviewed against** v1.12, which lets a deployment limit the open holds of each agent (N4-44, `hold_limit_reached`) and recommends that the person who decides is told when another call of the same agent is equal (§10.3). **Basis:** this spec cites it as a source of audit events, and depends on the tier of each. A refusal for the limit is `Blocked` and goes to `safety`, as N4-8a already has it. N4-8a and N4-11 are unchanged._

## 1. Scope

EATP `02-trust-lineage-chain.md@v0.9` Element 5 specifies the **content** of an Audit Anchor (`transaction_id`, `lineage_hash`, `outcome`, `timestamp`, `log_ref`, `witnesses`), its signed layout (B-0 to B-7) and the chain property: each anchor hashes the previous anchor. EATP `03-operations.md@v0.6` AUDIT specifies the **lifecycle**: collect lineage, hash, create anchor, sign, submit to immutable log, verify acceptance. Neither specifies **how** anchors are dispatched into one or more chains, how chains are isolated by class of event, how retention varies by class, how sealed-rotation works, or how tier isolation is reconciled with the global tamper-evidence guarantee.

This specification fills that gap. It defines:

1. The `AuditDispatcher` trait with `dispatch`, `rotate`, `seal`, `verify_chain`, `verify_global_anchor`, and `export` operations.
2. A reference set of audit tiers with class-of-event semantics and retention policies.
3. A two-layer integrity model: per-tier hash chains plus a periodic global anchor over all tier heads.
4. The cross-tier impossibility theorem that justifies tier isolation as a tamper-evidence-preserving operation.
5. Conformant-versus-Complete conformance levels, distinguished by witness binding for the global anchor.
6. A SIEM export contract with self-contained verification semantics.
7. Thirteen conformance vectors (V1–V13), of which V4, V12 and one case of V11 are required only at the **Complete** level.
8. A profile for each Audit Anchor that this specification requires (§4.4).

This specification depends on EATP-08. It is consumed by EATP-10 (Shamir Recovery), EATP-11 (PostureStore), PACT-04 (McpGovernanceEnforcer), and PACT-05 (ENVELOPE.md) for their audit-emit paths. Downstream specs inherit the witness-binding rule (D4) from this spec via the cross-suite inheritance table in Appendix A.

### 1.1 Out of scope

- Cryptographic specification of the signature and hash primitives (delegated to `eatp/08-algorithm-identifier.md@v1.5`).
- Implementation of the underlying append-only storage (file system, object store, transparency log, distributed ledger). This spec specifies the contract, not the storage substrate.
- Dispatcher-key management, rotation policy, and HSM integration. No specification of this suite covers them. What this one requires of the key is in N9-G-02 (it is distinct), N9-G-05 (it is replaced) and §10 (custody).
- The witness-service infrastructure (Trillian, certificate-transparency-style log, independently run witness service, public-chain anchoring). The witness binding **requirement** is specified at the Complete level, and N9-G-06 says who cannot be the witness; the **mechanism** is implementation-defined.
- Alternative tier sets beyond the reference set in §4. Implementations MAY introduce additional tiers; they MUST NOT collapse the protected high-retention tiers (`safety`, `delegation`, `recovery`) into shorter retentions without explicit operator override.

## 2. Motivation

Three independent failure modes motivate this specification.

**First, without this specification audit emission is implementation-defined.** Where Audit Anchors are emitted by direct calls into a single logical log, no typed component mediates the emission. A direct write to the underlying storage is indistinguishable, at the storage layer, from a properly-emitted anchor. Tamper-evidence at the chain level holds, but the chain's first link is whatever the storage layer accepted. A malicious caller that bypasses the emission path can plant a record that subsequently chains correctly and is undetectable from the audit trail alone.

**Second, EATP without tiers supports one logical audit log per ecosystem.** A constraint violation, a delegation creation, a routine VERIFY outcome, and a Shamir recovery ritual all flow into the same chain, with the same retention, the same query surface, and the same export semantics. The retention required for safety-relevant events (years, often legally mandated) is wasted on routine VERIFY traffic that need only be retained for compliance windows of days to months. Operators who need scoped export (give the auditor only delegation events) cannot do so without disclosing the full chain.

**Third, the cross-tier integrity question is unaddressed.** The chain property in `02-trust-lineage-chain.md@v0.9` says each anchor hashes the previous anchor. If we introduce tiers and isolate the per-tier chains, "the previous anchor" becomes ambiguous: previous within the tier, or previous globally? Tier isolation without a global commitment is a **weakening** of tamper-evidence: an attacker controlling one tier's storage can rewrite that tier without disturbing others. This spec resolves the question by defining a global anchor whose Merkle commitment over tier heads makes per-tier rewrites detectable from outside the tier.

A deployment needs (a) tiered emission, (b) class-of-event retention, (c) sealed-rotation lifecycle, and (d) SIEM export. The rest of EATP does not specify these. This spec does.

## 3. Trait `AuditDispatcher`

### 3.1 Interface

The `AuditDispatcher` trait is the typed component through which all Audit Anchors are enrolled into a chain. The trait is language-neutral; the surface below uses Python type-hint syntax for clarity.

```python
class AuditDispatcher(Protocol):
    def dispatch(self, anchor: AuditAnchor, tier: AuditTier) -> DispatchReceipt: ...
    def rotate(self, tier: AuditTier) -> RotationReceipt: ...
    def seal(self, tier: AuditTier, until: datetime) -> SealReceipt: ...
    def verify_chain(self, tier: AuditTier, range: TimeRange) -> ChainIntegrityReport: ...
    def verify_global_anchor(self, range: TimeRange) -> GlobalAnchorReport: ...
    def export(self, tier: AuditTier, range: TimeRange, format: ExportFormat) -> bytes: ...
```

Each method returns a typed receipt. Receipts are themselves signed records and inherit the algorithm-identifier rules from `eatp/08-algorithm-identifier.md@v1.5` (D1 for chained hashes, D3 for `alg_id` precedence, D2a/b/c/d for the legacy corpus).

**Emission.** A receipt emitted by a conformant dispatcher MUST carry `alg_id` as a **top-level JSON string** drawn from the EATP-08 §3.3 registry (EATP-08 §3.1; D2b, §4.2). Neither the nested-object encoding nor the unsigned-`algorithm`-metadata encoding is a conformant emission at any conformance level: per EATP-08 §4.5, D2d is an acceptance path for already-emitted legacy records, never a licence to emit one.

**Verification.** A receipt presented for verification whose `alg_id` is absent, or is present but not a top-level string, MUST be dispositioned by the EATP-08 §5.1 resolver rather than rejected outright:

- `alg_id` **absent** — D2a/D2b/D2c apply (EATP-08 §4.1–§4.3). The receipt is accepted as `eatp-v1` only when its chain head is dated before the pinned `adoption_date` (§7.1) **and** that head date is witnessed under §4.3; otherwise it MUST be rejected with `missing-alg-id-post-adoption` or `monotonic-upgrade-violation`.
- `alg_id` present as a **nested object**, or the algorithm present only in **unsigned `algorithm` metadata** — the receipt MUST be routed through **D2d** (EATP-08 §4.5) **before** any shape rejection applies. It is accepted as `eatp-v1` under the same dated-and-witnessed constraints; it MUST be rejected with `alg-id-shape-mismatch` if it matches neither D2d encoding, with `monotonic-upgrade-violation` if its principal-chain has already emitted a registry-form record, and with `pre-registry-form-after-sunset` once the §7.2 Compatible-Legacy sunset has passed.
- `alg_id` present as a **top-level string that is not a registry token** — including the deprecated literal `ed25519+sha256` — the receipt MUST be rejected with `unsupported-algorithm`. This is not a D2d form and a witness MUST NOT rescue it (EATP-08 §4.5 exhaustiveness note; §5.1 step 2).

Every D2a or D2d acceptance MUST be logged for migration tracking (EATP-08 §4.1, §4.5).

### 3.2 `dispatch(anchor, tier) -> DispatchReceipt`

`dispatch` enrols an `AuditAnchor` into the per-tier chain identified by `tier`. The dispatcher computes the parent's hash per D1 of `eatp/08-algorithm-identifier.md@v1.5`, sets the new anchor's `previous_anchor_hash` field, signs the resulting record (except in substrate framing, below), appends it to the tier's storage, and returns a `DispatchReceipt` containing the anchor's tier-internal index, its signed hash, and the hash of the prior anchor in the same tier.

In substrate framing (`eatp/02-trust-lineage-chain.md@v0.9` B-7(b)) the anchor is signed before the dispatcher sets `previous_anchor_hash`, which the signature does not cover. The dispatcher MUST NOT re-sign the anchor. It MUST keep the signed `DispatchReceipt`, whose form is fixed by N9-D-06. It MUST keep that receipt for at least as long as it keeps the anchor, and every export of the anchor MUST include it (N9-X-03, clause 9). A purge removes both (§4.3). In either framing, `dispatch()` MUST refuse an anchor whose signed `tier` differs from its tier argument.

`dispatch()` MUST refuse an anchor without `record_format` from an emitter whose adoption anchor that tier has ever accepted (`eatp/02` B-0b). For this the dispatcher MUST keep, for each tier and for as long as the tier exists, a list of the emitters that have adopted in it, with every signing key each has used. The list is separate from the chain. A purge, a compaction or a rotation does not shorten it, and no anchor so removed is needed to read it. Where the list is lost or in doubt, the dispatcher MUST refuse every anchor without `record_format` in that tier until it has rebuilt the list, from the adoption markers and the anchors it still holds. Where neither markers nor adoption anchors survive for a tier, the list cannot be rebuilt, and the refusal is permanent. A rebuilt list can look complete and not be, because an emitter whose marker and adoption anchor are both lost looks like one that never adopted. The dispatcher MUST treat a rebuilt list as in doubt for every emitter that has had an anchor in the tier and that no marker or adoption anchor accounts for. Such an emitter ends the refusal for its later anchors by adopting. B-0b says whose anchor an earlier one is where a signing key is shared.

> **N9-D-06 (the form of a `DispatchReceipt`)**: A `DispatchReceipt` is a JSON object with exactly these members and `signature`:
>
> | Member | Type | Content |
> | --- | --- | --- |
> | `alg_id` | string | The algorithm of the receipt's own signature |
> | `type` | string | `"dispatch_receipt"` |
> | `tier` | string | The tier that holds the anchor |
> | `index` | integer | The anchor's tier-internal index. It counts from 0 at the first anchor of the tier. A rotation, a purge or a compaction does not reset it, and no index is used twice |
> | `anchor_hash` | string | The hash of the anchor (`eatp/02` B-7(b-bis)) |
> | `prior_anchor_hash` | string or `null` | The anchor's `previous_anchor_hash`, `null` where that is `null` |
>
> The signature covers the JCS form of the six members, without `signature`. It is made with the dispatcher's signing key, the one that signs the global anchors (N9-G-02), and is written in `signature` in standard base64 with padding. `eatp/08` SIG-1 to SIG-3 fix the message, the check and the encoding. A verifier MUST reject a receipt with any other member, a missing member or an invalid signature. It MUST reject an anchor whose tier, hash or prior hash differs from those in its receipt, and MUST reject two receipts of one tier that give one index to different anchors. Two receipts for one anchor that differ only in `alg_id` and `signature` do not conflict (N9-G-05).
>
> v1.3 fixed no form. Before it exports an anchor whose receipt has another form, the dispatcher that issued that receipt MUST check the anchor against it and issue a receipt in this form.

*Receipt fixture.* This is the receipt of the substrate `tier_sealed` anchor of §4.4.1, at index 41. The text is the signed bytes: 259 bytes, SHA-256 `79a998833ad25edb171d13e713f8c8d1a84723d2e82bca3a3295e7bf93f08d9a`. Its signature under the test key "dispatcher" of `eatp/02` § *Signature and lineage vectors*, whose public key is `WWlLdhZSKobKAlGnIhXsBSACXvhReHUwibliqCZrDZw=`, is `yaCfyzC/xciay92QHuc+X+kZ92r4b9cpIi9V6d9rdXaCuGT5nS31u3CEsibFiCr7lOlb1Bf/TQQYj8xiPXQZAA==`.

```json
{"alg_id":"eatp-v1","anchor_hash":"sha256:b7f8ed4d5f50398693737b2c1dd1a4930196a72a85f09bd640035cb51cac4460","index":41,"prior_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","tier":"delegation","type":"dispatch_receipt"}
```

> **N9-D-07 (a signed anchor enters a tier once)**: In substrate framing, for an anchor that carries `record_format`, `dispatch()` MUST NOT append an anchor whose signed bytes are identical to those of an anchor already dispatched to that tier. It MUST answer `duplicate-anchor` and return the receipt already issued, where it still holds one. A caller that lost the answer to a successful dispatch can therefore retry safely, and a dispatch that failed left nothing in the chain and can be repeated. The rule still holds after the first anchor is purged or compacted; keeping the hash of its signed bytes is enough. Anchors that share a `transaction_id` but differ in any signed member, such as a verdict and its result, or copies in two tiers, are not duplicates. An emitter MUST make the signed bytes of two different events differ, for which a new `transaction_id` or `log_ref` is enough.
>
> A verifier that finds the same signed bytes twice in one tier MUST reject the later anchor with `duplicate-anchor`. Where the anchors carry no `record_format`, it MUST report the repeat and not reject it. Nothing in the signed bytes of such anchors has to differ between two events: two denials with no attested time can be byte for byte the same. So `dispatch()` accepts them, nothing prevents a repeat of one, and the report is the only protection. It ends for each emitter when that emitter adopts.
>
> One signed anchor given to two dispatchers is accepted by both, and each export verifies. Only someone who holds both exports can see the repeat.

> **N9-D-01 (dispatcher mediation)**: All Audit Anchors created by an EATP-conformant implementation MUST be enrolled into a chain via an `AuditDispatcher.dispatch()` call. Direct writes to the underlying storage that bypass `dispatch()` MUST NOT be considered conformant. Conformance test V1 exercises this rule.

> **N9-D-02 (tier required)**: Every `dispatch()` invocation MUST specify a tier. Implementations MUST NOT silently assign a default tier; the caller (or a policy layer above the dispatcher) chooses the tier explicitly. A `dispatch()` with a missing or unrecognized tier MUST be rejected with `unknown-tier`.

> **N9-D-03 (atomicity)**: The append-and-sign step MUST be atomic with respect to global anchor emission. An anchor MUST NOT be observable in the per-tier chain until its contribution to the next global anchor (§5) is computable. Implementations MAY achieve atomicity through transactional storage, write-ahead logging, or two-phase append; the mechanism is not normative.

### 3.3 `rotate(tier) -> RotationReceipt`

`rotate` ends the current per-tier chain segment and begins a new segment within the same tier. It produces a `RotationReceipt` that:

1. Records the terminal hash of the previous segment.
2. Records the genesis hash of the new segment.
3. Includes a `rotation_link` field bridging the two segments. A verifier walking from the new segment's genesis backward MUST be able to follow `rotation_link.previous_terminal_hash` to the previous segment's last anchor and continue verifying from there.
4. Is itself dispatched as an Audit Anchor into the `delegation` tier (rotations are auditable events; see §4.2).

`rotate()` MUST issue the genesis anchor of the new segment before it issues the `RotationReceipt`, which carries that anchor's hash.

> **N9-R-01 (rotation auditability)**: A `RotationReceipt` MUST be emitted as an Audit Anchor in the `delegation` tier and MUST be retained for the `delegation` tier's full retention window, regardless of the rotated tier's retention. A silent rotation is non-conforming.

### 3.4 `seal(tier, until) -> SealReceipt`

`seal` makes a tier append-only with no `rotate()` permitted until the time `until`. Sealing under regulatory hold or pending-investigation is the canonical use. A `SealReceipt`:

1. Records the tier head hash at sealing.
2. Records `until`.
3. Is dispatched as an Audit Anchor in the `delegation` tier.

A `rotate()` invocation against a sealed tier before `until` MUST be rejected with `tier-sealed`. A seal makes a tier **append-only**: it blocks `rotate()` and compaction; it does **not** block `dispatch()`. A `dispatch()` against a sealed tier MUST be permitted by default (sealing is append-only, not append-prohibited). Implementations MAY make `dispatch()`-against-a-sealed-tier configurably restrictable per deployment **only for tiers that have no fail-closed dependent**, and subject to the interlock in N9-S-01 below.

> **N9-S-01 (sealed-tier dispatch-acceptance interlock — no fail-closed brick)**: A tier that is sealed **indefinitely** (the `recovery` tier per §4.1, and any deployment-defined tier configured with an indefinite seal) MUST accept `dispatch()` for the lifetime of the seal. The discretionary "tier policy further restricts" option above MUST NOT be exercised against `dispatch()` for an indefinitely-sealed tier, because a fail-closed dependent — a consumer for whom a successful `dispatch()` is a hard precondition for completing a security-critical operation (e.g. EATP-12 N12-AU-02b: the vault KEK does not go active until the recovery anchor is dispatched) — would be **permanently** unable to make progress. An indefinite seal that blocked `dispatch()` would convert "no action without an audit anchor" (a fail-closed _safety_ property) into "this action can never complete" (a _liveness_ failure / permanent brick), which is never the intended effect of a seal. The interlock is: **indefinite seal ⇒ `rotate()`/compaction blocked, `dispatch()` guaranteed.** A transient seal (a tier `sealed at rotation`, e.g. `safety`/`delegation` per §4.1) that carries a fail-closed dependent MUST treat a seal-induced `dispatch()` restriction as a **retryable operational incident** surfaced to the operator, NOT as a silent drop and NOT as a permanent brick.

### 3.5 `verify_chain(tier, range) -> ChainIntegrityReport`

`verify_chain` walks the per-tier hash chain over the time range and returns a structured report. The walk MUST apply D1 of `eatp/08-algorithm-identifier.md@v1.5` at every `previous_anchor_hash` boundary: the parent's hash is computed under the parent's `alg_id` and the parent's canonical form. A v2-canonical-form recomputation against an implicit-v1 parent will produce `chain-ref-canonical-form-mismatch` per the EATP-08 error taxonomy.

The report distinguishes:

- `verified`: every anchor's `previous_anchor_hash` matches the computed parent hash, or crosses a gap that a purge receipt or a compacted block accounts for, as below.
- `tampered_at(index)`: a specific anchor index where verification fails. The report includes the expected and computed hashes for forensic analysis.
- `unsupported_algorithm(index)`: an anchor's `alg_id` is not implemented; the walk halts.
- `profile-unknown(index)`: the verifier does not know the profile of the anchor's subtype, and so does not accept the anchor (`eatp/02` B-0). It still checks the anchor's signature, hash and link, and the walk goes on. This does not show that the anchor is invalid, and it does not stop the chain from being `verified`.
- `position-unproven(index)`: nothing proves where the anchor stands in the chain, or what stood before it (`eatp/02` B-0b and B-7(b)).
- `uncommitted(index)`: the anchor comes after the last head of the tier that a verified global anchor commits.
- `tail-open`: no global anchor was issued at or after the end of the range, so later anchors may be missing.
- `tail-incomplete`: anchors are missing between the last one held and a committed head (§7.1).
- `key-unverified(holder)`: the receiver could not establish whose key this is (N9-X-03, clause 5).
- `compacted(range)`: these anchors are known by their hashes only (N9-R-03).
- `compaction-unproven(index)`: a verified compaction receipt accounts for the gap before this anchor, but no block matches it. The anchors on the two sides are not shown to belong to one chain.

The last seven are reports. They do not make an anchor invalid, and they are given beside `verified`. With `tail-incomplete` or `compaction-unproven` the range MUST NOT be treated as complete. With `key-unverified`, `verified` speaks of the hash links only.

A gap left by a purge is accepted only where a `PurgeReceipt` with a verified signature names this tier, its `last_purged_anchor_hash` is the `previous_anchor_hash` of the anchor after the gap, or its `rotation_link.previous_terminal_hash` where that anchor opens a segment, and its `prior_anchor_hash` leads to the anchor before the gap, directly or through further such receipts and accepted blocks (§4.3). Where such a receipt carries no `record_format` and has no `prior_anchor_hash`, the verifier MUST report the anchors before the gap as `format-adoption-unproven` (`eatp/02` B-0b), and not `tampered_at`.

A gap left by a compaction is accepted only where a `tier_compacted` receipt with a verified signature and its block (N9-R-03) fit each other and the anchors on both sides. The block's `tier` is this tier and the receipt's `compacted_tier`. Its hash is `compacted_block_hash`. Its last entry is `last_compacted_anchor_hash`, and is also the `previous_anchor_hash` of the anchor after the gap, or its `rotation_link.previous_terminal_hash` where that anchor opens a segment. Its `prior_anchor_hash` leads to the anchor before the gap, directly or through further accepted blocks and purge receipts. It is `null` only where the run starts at the first anchor of the tier. Where a tier or an exported range ends or begins with a block, that side has nothing to match. The verifier MUST report `compacted` for the run, beside `verified`. A block that fits no verified receipt MUST be rejected. Where the receipt is verified and accounts for the gap but no block is held, the verifier MUST report `compaction-unproven`, and not `tampered_at`.

A block may be purged later while its `tier_compacted` receipt is kept. Where a verified purge receipt accounts for a gap, it outranks a compaction receipt for the same run: the gap is judged as a purge, no block is owed, and `compaction-unproven` is not reported.

Any other gap is `tampered_at`.

A walk that accepts an anchor under D2a (`eatp/08` §4.1) or D2d (§4.5) MUST record that acceptance in the `ChainIntegrityReport` and log it for migration tracking, as those clauses require of every verifier. `verified` is the correct outcome for such an anchor; the acceptance is not silent.

`verify_chain` proves the hash links, the order and the signatures of the anchors. It does not check `lineage_hash`. A verifier that checks it reports `lineage-mismatch` or `lineage-unchecked` for the anchor, as `eatp/02` B-7(j) states, beside the results above. A verifier that does not check it MUST NOT say that the lineage of an anchor is proven.

### 3.6 `verify_global_anchor(range) -> GlobalAnchorReport`

`verify_global_anchor` validates the global-anchor sequence (§5) over the time range. It does **not** walk per-tier chains; it validates the global anchor's signature, the chain of `previous_global_anchor` references, and (at Complete level) the witness binding for each global anchor in range.

This separation is load-bearing: a verifier with access to the global-anchor sequence and an external witness can detect cross-tier tampering without reading any per-tier records (§5.3 theorem).

### 3.7 `export(tier, range, format) -> bytes`

`export` produces a self-contained verification artefact for a tier over a time range. See §7.

## 4. Tier model

### 4.1 Reference tier set

The Foundation publishes a reference tier set. Implementations MUST recognize all five reference tiers (`safety`, `delegation`, `verify`, `posture`, `recovery`). This set is **authoritative at the reference level**: any tier name a caller presents that is neither one of these five reference tiers nor a tier the deployment has explicitly provisioned is **unrecognized**, and `dispatch()` against it MUST be rejected with **`unknown-tier`** per N9-D-02 — there is no separate `wrong-tier` outcome and no reference `info` tier. Implementations MAY define additional tiers; they MUST NOT collapse the high-retention tiers (`safety`, `delegation`, `recovery`) into shorter retentions without an explicit operator-level configuration override that is itself logged in the `delegation` tier.

| Tier         | Class of event                                                                  | Default retention | Sealing policy                                                                                          | Compaction      |
| ------------ | ------------------------------------------------------------------------------- | ----------------- | ------------------------------------------------------------------------------------------------------- | --------------- |
| `safety`     | Constraint violations, BLOCKED verdicts, posture EMERGENCY_DOWNGRADE            | 7 years           | Append-only, sealed at rotation                                                                         | Not compactable |
| `delegation` | Genesis emission, delegation creation, cascade revocation, dispatcher rotations, results of actions that were held and then approved, access decisions that are not denials and that concern a `C3` or `C4` item, use a bridge or release a held access (`pact/03` N3P-B-07) | 7 years           | Append-only, sealed at rotation                                                                         | Not compactable |
| `verify`     | All VERIFY outcomes (auto-approved, flagged, held), except the access decisions listed under `delegation` | 90 days           | Compactable                                                                                             | Hash-preserving |
| `posture`    | Posture transitions (per `eatp/11-posture-store.md@v1.5`)                       | 1 year            | Append-only                                                                                             | Not compactable |
| `recovery`   | Shamir ritual events (per `eatp/10-shamir-recovery.md@v1.4`)                    | 7 years           | Append-only, sealed indefinitely (seal blocks `rotate()`/compaction, **not** `dispatch()`; see N9-S-01) | Not compactable |

The `verify` tier's compaction is hash-preserving: a compacted block summarizes a window of anchors but retains the hash of every one of them, in order (N9-R-03), so that `verify_chain()` over the original range still produces a valid integrity report. Compaction is itself an auditable event in the `delegation` tier.

> **Note (erratum v1.1) — disposition of the `wrong-tier` code and the `info` tier.** A prior reading, inherited by `eatp/10-shamir-recovery.md` N8-A-01, referenced a `wrong-tier` error code for records dispatched to a lower-importance **`info`** tier. EATP-09 defines no `info` tier and no `wrong-tier` code: the dispatcher's only tier-recognition outcome is `unknown-tier` (N9-D-02), and tier _importance_ (retention, sealing, severity) is a property of the recognized tier, not a dispatch-time rejection class. **`wrong-tier` is retired, and the code name is reserved**: an implementation MUST NOT emit it, a downstream spec MUST NOT rely on it, and the string `wrong-tier` MUST NOT be re-minted by any future amendment with a new meaning — the name is permanently reserved-never-reissued so a later code cannot collide with the old semantics an external implementer may have pattern-matched. A consumer that wishes to forbid a record from landing on a low-importance tier does so by **targeting the correct tier at the call site** (e.g. `tier="recovery"`), not by expecting the dispatcher to second-guess the tier argument. This disposition is the one that EATP-12 §4.6 relies on, and is paired with the EATP-10 v1.1 erratum that strikes the phantom reference from N8-A-01.

> **Note (erratum v1.1) — what "sealed indefinitely" means for `recovery`.** The `recovery` tier's indefinite seal exists to guarantee that recovery-ritual history is never rotated away or compacted (a recovery event from 2027 may matter to a 2037 investigation). It does **not** make the tier read-only: new recovery anchors MUST still be dispatchable, because recovery operations themselves are the things that produce those anchors and several of them are fail-closed on a successful dispatch (N9-S-01). Reading the indefinite seal as `dispatch`-prohibiting would deadlock every future recovery on the very tier meant to record it.

### 4.2 Tier isolation

> **N9-T-01 (per-tier-chain identity)**: A record dispatched to tier T MUST contribute to the hash chain of T and only T. The `previous_anchor_hash` field within an anchor MUST point to the immediately preceding anchor in the same tier.

> **N9-T-02 (no cross-tier hash chaining)**: An Audit Anchor in tier T MUST NOT include a `previous_anchor_hash` field that points to an anchor in tier T'. Cross-tier ordering is established only by the global anchor (§5), not by per-tier chain links.

> **N9-T-03 (no cross-tier reads in the per-tier path)**: A query against tier T's iterator MUST NOT return records dispatched to tier T'. This is observable at the query surface; conformance test V2 exercises it.

The reason for N9-T-02 is operational: tier retention varies. If tier T's chain depended on a record in tier T', the eventual purge of tier T' would orphan tier T's chain. Cross-tier ordering is established at the global anchor level, where every tier head is committed but no individual record's continued retention is required to validate the commitment.

### 4.3 Retention and purge

Each tier has a retention window. After the window expires, anchors are either purged (default for `verify`-class events with no regulatory hold) or compacted (where compaction is configured). A purge MUST emit a `PurgeReceipt` into the `delegation` tier specifying the tier purged, the time range purged (§4.4 says when an end of it is `null`), and the hash of the last purged anchor. Without the receipt, a purge is indistinguishable from a tamper. Unless the purged range starts at the first anchor of the tier, the `PurgeReceipt` MUST also carry `prior_anchor_hash`, the hash of the anchor immediately before the range, whether kept or already purged. If it was purged, the walk continues at the receipt whose `last_purged_anchor_hash` equals it. One receipt MUST be issued for each contiguous run of anchors purged. A `record_format_adopted` anchor MUST NOT be purged while an earlier anchor in its tier is kept (`eatp/02` B-0b). Where a `DispatchReceipt` is kept for an anchor (§3.2), a purge of the anchor MUST remove that receipt too. A `PurgeReceipt` is a different record. It is an Audit Anchor in the `delegation` tier and is kept as N9-R-02 states.

> **N9-R-02 (retention-policy auditability)**: Every retention-driven purge or compaction MUST emit a receipt into the `delegation` tier. The receipt MUST be retained for the `delegation` tier's full retention window. A silent purge is non-conforming.

> **N9-R-03 (the compacted block)**: A compaction replaces one contiguous run of anchors with a compacted block, a JSON object with exactly these members:
>
> | Member | Type | Content |
> | --- | --- | --- |
> | `tier` | string | The tier compacted |
> | `prior_anchor_hash` | string or `null` | The hash of the anchor immediately before the run, whether that anchor is kept, compacted or purged. `null` only where the run starts at the first anchor of the tier |
> | `anchor_hashes` | array of strings | The hash of every anchor of the run (`eatp/02` B-7(b-bis), or `eatp/08` D1 for an earlier anchor), oldest first. Never empty |
>
> `compacted_block_hash` in the `tier_compacted` receipt is the hash of the block's JCS form, under the hash function of the receipt's `alg_id`. `last_compacted_anchor_hash` is the last entry. The block carries no signature, because the signed receipt fixes its hash.
>
> A run MAY cross a rotation. Where its first anchor opens a segment, `prior_anchor_hash` is the terminal hash of the segment before, which that anchor held in its `rotation_link`.
>
> The dispatcher MUST walk the run (§3.5) before it compacts it, and MUST NOT compact a run that is not `verified`. It issues one block and one receipt for each run, and MUST NOT compact a block again. It MUST NOT compact a `record_format_adopted` anchor while an earlier anchor in its tier is kept (`eatp/02` B-0b). Compaction removes the anchors and their `DispatchReceipt`s. The block MUST be kept until it is purged, and then it is purged whole, as if the anchors it lists were still there: the `PurgeReceipt` names its last hash as the last anchor purged. The `tier_compacted` receipt MUST be kept for at least as long as its block, even beyond the retention of `delegation`.
>
> A dispatcher that compacted a run before this clause existed, and still holds the hash of each of its anchors, MUST build this block and issue a second `tier_compacted` receipt for the run. Where the hashes are gone, the gap is reported as `compaction-unproven` (§3.5).

**What a receiver no longer sees.** A block gives the number, the order and the hashes of the anchors in a run. It does not give what they said, who signed them, when each was made, or whether their signatures and links were valid. For all of that the receiver relies on the dispatcher, which checked the run before it signed the receipt. A global anchor that committed a hash in the list still shows that this hash was the head of the tier when that global anchor was issued. Someone who holds a copy of a compacted anchor can show that it was in the run, because its hash is in the list.

*Block fixture.* This block lists three anchors of `verify`. Its JCS form is the text below: 351 bytes, SHA-256 `2caf9d14898d65399e8382522b8580baf96af0d3c1e37405a4d7496ed18e0c18`.

```json
{"anchor_hashes":["sha256:6666666666666666666666666666666666666666666666666666666666666666","sha256:8888888888888888888888888888888888888888888888888888888888888888","sha256:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"],"prior_anchor_hash":"sha256:5555555555555555555555555555555555555555555555555555555555555555","tier":"verify"}
```

This is the `tier_compacted` receipt of that run, in native framing: 1083 bytes, SHA-256 `903c3362e59217470a4b87579d1216b45c4d0b78839125177747889bd9283167`. The `tier_compacted` fixture of §4.4.1 is the same record with an illustrative `compacted_block_hash`.

```json
{"alg_id":"eatp-v1","event_payload":{"compacted_block_hash":"sha256:2caf9d14898d65399e8382522b8580baf96af0d3c1e37405a4d7496ed18e0c18","compacted_tier":"verify","last_compacted_anchor_hash":"sha256:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa","pre_compaction_head_hash":"sha256:7777777777777777777777777777777777777777777777777777777777777777","principal_ref":"genesis:example-00","range_end":"2026-10-15T00:00:00Z","range_start":"2026-10-01T00:00:00Z","record_format":"eatp-record-1","severity":null,"subtype":"tier_compacted","tier":"delegation","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"tier_compacted","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

A tier MUST NOT be deleted entirely except via a `seal-with-purge` operation that itself emits a `TierTerminationReceipt` into the `delegation` tier. The receipt records the deletion event and the final tier head hash. The `delegation` tier itself MUST NOT be deleted; operators with a use case for `delegation` deletion MUST instead rotate to a fresh dispatcher with a new genesis (which is itself audited).

### 4.4 Audit Anchor profiles

These are the profiles (`eatp/02-trust-lineage-chain.md@v0.9` B-7(c)) of the anchors this specification requires, and of the anchors for the genesis and the delegations of §4.1. They use the notation of `eatp/02` § *Profile conventions*. Names of the form B-*n* are clauses of `eatp/02`, `pact/01` is cited at `01-accountability-grammar.md@v1.2` and `pact/02` at `02-operating-envelope.md@v1.2`.

| Subtype | Owner | Tier | Severity | `outcome` status / result |
| --- | --- | --- | --- | --- |
| `genesis_recorded` | §4.1 | `delegation` | null; `HIGH` where it creates a PACT organization (`pact/01` N1-R-01) | `completed` / `genesis_recorded` |
| `delegation_recorded` | §4.1 | `delegation` | null; `HIGH` where it creates a bridge (`pact/01` N1-R-01) | `completed` / `delegation_recorded` |
| `segment_genesis` | §5.1 | the tier it opens | null | `completed` / `tier_opened` or `segment_opened` |
| `tier_rotated` | N9-R-01, §3.3 | `delegation` | null | `completed` / `tier_rotated` |
| `tier_sealed` | §3.4 | `delegation` | null | `completed` / `tier_sealed` |
| `tier_purged` | N9-R-02, §4.3 | `delegation` | null | `completed` / `tier_purged` |
| `tier_compacted` | N9-R-02, §4.1 | `delegation` | null | `completed` / `tier_compacted` |
| `tier_terminated` | §4.3 | `delegation` | null | `completed` / `tier_terminated` |
| `tier_retention_override` | §4.1 | `delegation` | null | `completed` / `retention_overridden` |
| `global_anchor` | §5.2, N9-G-01 | `delegation` | null | `completed` / `global_anchor` |
| `witness_unavailable` | N9-G-04(c) | `safety` | null | `failed` / `witness_unavailable` |
| `dispatcher_config_override` | N9-D-05 | `delegation` | null | `completed` / `delta_floor_overridden` |
| `dispatcher_config_change` | §6.2 | `delegation` | null | `completed` / `delta_changed` |
| `dispatcher_key_rotated` | §10 | `delegation` | null | `completed` / `key_rotated` |

| Subtype | Always | Conditional |
| --- | --- | --- |
| `genesis_recorded` | `genesis_record_hash` `h`; `authority_id` `s` | `named_roles` and `resolution`, as below |
| `delegation_recorded` | `delegation_record_hash` `h`; `parent_record_hash` `h`, the parent delegation or the genesis; `delegator` `s`; `delegate` `s` | `named_roles` and `resolution`, as below; `counterpart_record_hash` `h`, the other record of a bridge (`pact/01` N1-B-14); `affected_subtree` **ROLE**, where the record defines or changes an envelope (`pact/02` §13.2) |
| `segment_genesis` | `segment_index` `int`, `0` for the first segment of a tier | none in the payload. After a rotation the anchor carries `rotation_link` where B-7(a) or (b) places it |
| `tier_rotated` | `rotated_tier` `s`; `previous_terminal_hash` `h`; `new_genesis_hash` `h`, the hash of the `segment_genesis` anchor; `rotation_link` `obj`: `previous_terminal_hash` `h` | none |
| `tier_sealed` | `sealed_tier` `s`; `tier_head_hash` `h`; `sealed_until` `t?`, `null` for an indefinite seal | none |
| `tier_purged` | `purged_tier` `s`; `range_start` `t?`; `range_end` `t?`, each `null` only where the anchor at that end of the range has the time `unverified`; `last_purged_anchor_hash` `h`; `pre_purge_head_hash` `h` (vector V7) | `prior_anchor_hash` `h`, the hash of the anchor immediately before the range, whether kept or already purged. Present except where the range starts at the first anchor of the tier. If that anchor was purged, the walk continues at the receipt whose `last_purged_anchor_hash` equals it. One receipt is issued for each contiguous run of anchors purged |
| `tier_compacted` | `compacted_tier` `s`; `range_start` `t?`; `range_end` `t?`, each `null` only where the anchor at that end of the range has the time `unverified`; `last_compacted_anchor_hash` `h`; `pre_compaction_head_hash` `h`; `compacted_block_hash` `h` | none |
| `tier_terminated` | `terminated_tier` `s`, never `delegation`; `final_head_hash` `h` | none |
| `tier_retention_override` | `affected_tier` `s`; `default_retention_days` `int`; `configured_retention_days` `int`; `operator_id` `s` | none |
| `global_anchor` | `index` `int`; `previous_global_anchor` `h?`, `null` only on the first | exactly one of: `tier_heads` `[obj]`, sorted by `tier`, one entry for each populated tier, each with `tier` `s` and `hash` `h`; or `tier_heads_root` `h`, where the heads are committed as a Merkle root: the RFC 6962 tree hash, under the anchor's hash function, whose leaves are the JCS bytes of the `tier_heads` entries, sorted by `tier` |
| `witness_unavailable` | `global_anchor_hash` `h`, the anchor not deposited; `witness_id` `s`; `degraded_to` `s`: `Conformant` | none |
| `dispatcher_config_override` | `justification` `s`, a reference to a document held outside the record and never prose; `delta_seconds` `int`; `operator_id` `s`; `override_duration_seconds` `int` | none |
| `dispatcher_config_change` | `previous_delta_seconds` `int`; `new_delta_seconds` `int` | none |
| `dispatcher_key_rotated` | `previous_key_hash` `h`; `new_key_hash` `h`, each over the raw public key; `new_alg_id` `s` | none |

- `named_roles`, an array of **ROLE** sorted by `stable_id`, is present where the record names any position in a PACT structure (`pact/01` N1-R-04). `resolution`, as in `pact/01` §6.2, is present where `BOD` acted (N1-R-02).
- A `record_format_adopted` anchor is not purged while an earlier anchor in its tier is kept (B-0b).
- The `delegation` head committed in a `global_anchor` is the head before that anchor is added.
- `new_genesis_hash` can be recorded only if the new segment's genesis already exists. The `segment_genesis` anchor is therefore issued as part of `rotate()`, before the receipt.
- A `global_anchor` is signed with the dispatcher's signing key, never with a tier's key (N9-G-02).

#### 4.4.1 Fixtures

Each row pins the bytes for one fixed input (B-3(d)). The text below the table is the native signed object in JCS form, so its UTF-8 bytes are the expected signed bytes, and their SHA-256 is also the anchor's hash. The substrate object holds the same values, placed as `eatp/02` B-7(b) states, with `event_type` `external_side_effect`. The hash of a substrate anchor covers `{"previous_anchor_hash": …, "signed": …}`. An implementation MUST reproduce every value in the framing it uses. Identifiers and repeated-digit hashes are illustrative.

| Subtype | Native bytes | Native SHA-256 | Substrate bytes | Substrate SHA-256 | Substrate anchor hash |
| --- | --- | --- | --- | --- | --- |
| `genesis_recorded` | 822 | `ab2be7001a94b2fbf2ed387b6d8ff488c28709dd0ac6f7590c9ed6e90ec69e79` | 750 | `95c07779298a3da032bf18741e493f0db56e4290c4477c4d1bf4371327235161` | `67afc531856ea1ea4016e950e47e39c967d17ff776b3db16a6ab2b762fe85442` |
| `delegation_recorded` | 993 | `742e8c4d456e15168314790d24c8cfa2d6d3f8dc242f0efc7d5f927c5cd62d11` | 921 | `ee68c53b4f7aee53d5a2017b391d63f07a7d01c41d803c1bc0d4e99d480d1e54` | `624664ec00e23af10f4281871ef4a0bf53c5e67050ac34bff7c1d66d080dbaff` |
| `segment_genesis` | 747 | `8dff1c80706e85a3bb366d16eaf2e7acada4819e7edf7183436d27531bdf9426` | 744 | `460fdd6a600bd9733e041b0cefa130fe82853a31cc1cf7e4196c16e932b95ec0` | `7f5fdcdb8e79c7ab2d6845032125474686af51ce22a04f4f4fb877f3724a79ec` |
| `tier_rotated` | 1013 | `e0de107cd3876b61222ddf305d3bb49b663b21bf3ba2c5c04654395516aec40b` | 941 | `3bfd86a7db8daba71df547da1323e9f8636dd6a83bb0ff0a90c982d0e900e86e` | `cbfbf005a713a7dfb69ec50156f627cb3fcffc5375838f6880a2e055f6070085` |
| `tier_sealed` | 814 | `960a9c6a1142ef2d5a10e2fc6471de208d20d9cc2d4708162f122c131bf05e6b` | 742 | `7cc29e18d68de540b5899325788e684af5aa34a09913719e830cc5fe7165050c` | `b7f8ed4d5f50398693737b2c1dd1a4930196a72a85f09bd640035cb51cac4460` |
| `tier_purged` | 1063 | `7e99f235969396ec49f2e807430a6072d386a9100b83686c194e1f892b86d7c8` | 991 | `6d63b266efb4e2a49a69044e360ad49ea5568e37d69ec16eb82e426a1143ae67` | `9d8d8f363638642a714b5c2e28a80a21cb322ae4b72af41de0fd19040856f7dd` |
| `tier_compacted` | 1083 | `ff54e31e47cc2f3335c16eaab2e360fc9e475287ad7e494207b53012ffbfc46e` | 1011 | `b757903514a06b8b640fee7d11b91566e8c30b4a8eb09d447ffb34b4edaa8a3e` | `36932902e7b75f2a895d2e1c74143398954afccffb037418cc52c2fa2da1ae13` |
| `tier_terminated` | 806 | `b47555e18f2a2bdccb2e77fde5161a6a479053a6af2a7cf85ba684c828c403c9` | 734 | `c8da2bb2ca1dcd644f0cb5e7abb4c98d3b56740e837dda4de0ebaa52aaa38211` | `edf38620f9a425f8e4ebc8365be2d4cde23bb8f46656aaaa8eabc516227b84cf` |
| `tier_retention_override` | 821 | `42c4a2a1c71f5f7aad6fae0841e662a325c192b1cc6c3f43f6da022e928281c3` | 749 | `884ef76f86f438cc372a9b5bbcf52fd952f5f86d690cd1bc61919b820853b6b8` | `665f28d2ebf3189cde66e42a087de6eb3346eb986b8edffda96c0b4f74e702c6` |
| `global_anchor` | 1308 | `c973a664c9aaf515cba40291dbef1d509d0e67ce7709ec03e5a0af9a951fdbb7` | 1236 | `62dcaebc43fce1f190af9cc20a473b140e79c2d997f92cd0e039498ca5250be8` | `1199aab486981bd00be27ab63aed915f0437bdc78fc81e5e3fa6dd3d809b8c2a` |
| `witness_unavailable` | 852 | `979cb421f483804d53ab84cf23b095eaf9ebd81d858da21a46cd50a7faea94c8` | 780 | `79970248f1a5e22b8fba5ff7164bb5cec74c65842fd4a80b823b5fb8c41b97a4` | `6843def350596986f96d4a9cbaecbdcfed4c39279d67f0fb744d7a38b7621e14` |
| `dispatcher_config_override` | 829 | `4cd4ab647ce8cc6766400b5644cdaacf181cb63be27937ec82c2fcdcc90d6b06` | 757 | `f70394ce25c95845f6c1535034e2aa991fa830be3b77bd69aebb860c1ab4ebab` | `3aed6a6616bc50411945c1dbc781b8ed91705fc42617d2845dd8d79c43c8041e` |
| `dispatcher_config_change` | 747 | `e58f4757b89184577c8f5d0edec20c8c1219b2357479407ba47aadc448825c7a` | 675 | `afc994378045e2dfea2c08e0ee8474bc7297187172b4cd0a362d73b3eecffffd` | `13799ba7b031edef145f5a8086bb6c5817b797fd7f1f44e6a966aab5193ef9d8` |
| `dispatcher_key_rotated` | 895 | `c8ae3d4310c58960127c086eaf342f3e039cb7693c4db5009bff1447924c839f` | 823 | `fd3f9bc86da3b23e156b4069f4b89321f733afe0b4c2493c59c9bbc277bb9c6f` | `af9dac58434141cea33c8f34d8f7de10302764233151a750d4210a951b707c19` |

`genesis_recorded`:

```json
{"alg_id":"eatp-v1","event_payload":{"authority_id":"authority:example-00","genesis_record_hash":"sha256:5555555555555555555555555555555555555555555555555555555555555555","principal_ref":"genesis:example-00","record_format":"eatp-record-1","severity":null,"subtype":"genesis_recorded","tier":"delegation","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"genesis_recorded","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`delegation_recorded`:

```json
{"alg_id":"eatp-v1","event_payload":{"delegate":"agent:payments-07","delegation_record_hash":"sha256:6666666666666666666666666666666666666666666666666666666666666666","delegator":"role:finance-director","parent_record_hash":"sha256:5555555555555555555555555555555555555555555555555555555555555555","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","severity":null,"subtype":"delegation_recorded","tier":"delegation","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"delegation_recorded","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`segment_genesis`:

```json
{"alg_id":"eatp-v1","event_payload":{"principal_ref":"genesis:example-00","record_format":"eatp-record-1","segment_index":1,"severity":null,"subtype":"segment_genesis","tier":"verify","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"segment_opened","status":"completed"},"previous_anchor_hash":null,"reasoning_trace_hash":null,"rotation_link":{"previous_terminal_hash":"sha256:7777777777777777777777777777777777777777777777777777777777777777"},"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`tier_rotated`:

```json
{"alg_id":"eatp-v1","event_payload":{"new_genesis_hash":"sha256:8888888888888888888888888888888888888888888888888888888888888888","previous_terminal_hash":"sha256:7777777777777777777777777777777777777777777777777777777777777777","principal_ref":"genesis:example-00","record_format":"eatp-record-1","rotated_tier":"verify","rotation_link":{"previous_terminal_hash":"sha256:7777777777777777777777777777777777777777777777777777777777777777"},"severity":null,"subtype":"tier_rotated","tier":"delegation","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"tier_rotated","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`tier_sealed`:

```json
{"alg_id":"eatp-v1","event_payload":{"principal_ref":"genesis:example-00","record_format":"eatp-record-1","sealed_tier":"recovery","sealed_until":null,"severity":null,"subtype":"tier_sealed","tier":"delegation","tier_head_hash":"sha256:9999999999999999999999999999999999999999999999999999999999999999","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"tier_sealed","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`tier_purged`:

```json
{"alg_id":"eatp-v1","event_payload":{"last_purged_anchor_hash":"sha256:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa","pre_purge_head_hash":"sha256:7777777777777777777777777777777777777777777777777777777777777777","principal_ref":"genesis:example-00","prior_anchor_hash":"sha256:bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb","purged_tier":"verify","range_end":"2026-10-15T00:00:00Z","range_start":"2026-10-01T00:00:00Z","record_format":"eatp-record-1","severity":null,"subtype":"tier_purged","tier":"delegation","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"tier_purged","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`tier_compacted`:

```json
{"alg_id":"eatp-v1","event_payload":{"compacted_block_hash":"sha256:cccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccc","compacted_tier":"verify","last_compacted_anchor_hash":"sha256:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa","pre_compaction_head_hash":"sha256:7777777777777777777777777777777777777777777777777777777777777777","principal_ref":"genesis:example-00","range_end":"2026-10-15T00:00:00Z","range_start":"2026-10-01T00:00:00Z","record_format":"eatp-record-1","severity":null,"subtype":"tier_compacted","tier":"delegation","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"tier_compacted","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`tier_terminated`:

```json
{"alg_id":"eatp-v1","event_payload":{"final_head_hash":"sha256:dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd","principal_ref":"genesis:example-00","record_format":"eatp-record-1","severity":null,"subtype":"tier_terminated","terminated_tier":"default","tier":"delegation","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"tier_terminated","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`tier_retention_override`:

```json
{"alg_id":"eatp-v1","event_payload":{"affected_tier":"safety","configured_retention_days":1825,"default_retention_days":2555,"operator_id":"operator:audit-01","principal_ref":"genesis:example-00","record_format":"eatp-record-1","severity":null,"subtype":"tier_retention_override","tier":"delegation","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"retention_overridden","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`global_anchor`:

```json
{"alg_id":"eatp-v1","event_payload":{"index":1,"previous_global_anchor":"sha256:0000000000000000000000000000000000000000000000000000000000000000","principal_ref":"genesis:example-00","record_format":"eatp-record-1","severity":null,"subtype":"global_anchor","tier":"delegation","tier_heads":[{"hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","tier":"delegation"},{"hash":"sha256:eeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeee","tier":"posture"},{"hash":"sha256:9999999999999999999999999999999999999999999999999999999999999999","tier":"recovery"},{"hash":"sha256:ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff","tier":"safety"},{"hash":"sha256:7777777777777777777777777777777777777777777777777777777777777777","tier":"verify"}],"verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"global_anchor","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`witness_unavailable`:

```json
{"alg_id":"eatp-v1","event_payload":{"degraded_to":"Conformant","global_anchor_hash":"sha256:0000000000000000000000000000000000000000000000000000000000000000","principal_ref":"genesis:example-00","record_format":"eatp-record-1","severity":null,"subtype":"witness_unavailable","tier":"safety","verification_level":null,"witness_id":"witness:transparency-log-01"},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"witness_unavailable","status":"failed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`dispatcher_config_override`:

```json
{"alg_id":"eatp-v1","event_payload":{"delta_seconds":30,"justification":"override-memo-02:v1","operator_id":"operator:audit-01","override_duration_seconds":86400,"principal_ref":"genesis:example-00","record_format":"eatp-record-1","severity":null,"subtype":"dispatcher_config_override","tier":"delegation","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"delta_floor_overridden","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`dispatcher_config_change`:

```json
{"alg_id":"eatp-v1","event_payload":{"new_delta_seconds":900,"previous_delta_seconds":3600,"principal_ref":"genesis:example-00","record_format":"eatp-record-1","severity":null,"subtype":"dispatcher_config_change","tier":"delegation","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"delta_changed","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`dispatcher_key_rotated`:

```json
{"alg_id":"eatp-v1","event_payload":{"new_alg_id":"eatp-v1","new_key_hash":"sha256:2222222222222222222222222222222222222222222222222222222222222222","previous_key_hash":"sha256:1111111111111111111111111111111111111111111111111111111111111111","principal_ref":"genesis:example-00","record_format":"eatp-record-1","severity":null,"subtype":"dispatcher_key_rotated","tier":"delegation","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"key_rotated","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`tier_heads_root` for the five `tier_heads` entries of the `global_anchor` above: `sha256:86b4816d9f34db0c702ca0a7319b93bb9a8b90d55a45cfc678e1fc5fba8b0ac0`.

## 5. Hash chain integrity (D4)

This section defines the two-layer integrity model and states the cross-tier impossibility theorem that justifies tier isolation. It owns suite decision **D4**.

### 5.1 Per-tier chain (cites D1)

For every tier T, the dispatcher maintains an ordered sequence of Audit Anchors `A_T[0], A_T[1], …, A_T[n]` where:

```
A_T[i].previous_anchor_hash = H( serialize_canonical( A_T[i-1] ) )
```

The hash function `H` and the canonical-form selection are determined by `A_T[i-1]`'s `alg_id` and canonical form, per binding D1 from `eatp/08-algorithm-identifier.md@v1.5`. An algorithm rotation **mid-chain** is permitted: the verifier dispatches the hash primitive per the parent's `alg_id`, not the current record's. Conformance test V5 exercises this case.

For a parent that carries `record_format`, `H` covers what `eatp/02` B-7(b-bis) states.

The genesis anchor `A_T[0]` of a tier has `previous_anchor_hash = NULL` and is signed as an explicit genesis. After a `rotate()`, the new segment's genesis carries `rotation_link.previous_terminal_hash` referencing the prior segment's last anchor; the verification walk follows the rotation link backward across the rotation boundary.

### 5.2 Global anchor `G_k` (mandatory at Conformant)

At each rotation interval `Δ`, the dispatcher computes a global anchor `G_k` over all tier heads at the moment of computation:

```
G_k = (
  alg_id:                  <dispatcher's current alg_id>,
  index:                   k,
  timestamp:               t_k,
  tier_heads: [
    { tier: "safety",     hash: H( A_safety[last] ) },
    { tier: "delegation", hash: H( A_delegation[last] ) },
    { tier: "verify",     hash: H( A_verify[last] ) },
    { tier: "posture",    hash: H( A_posture[last] ) },
    { tier: "recovery",   hash: H( A_recovery[last] ) },
    ...
  ],
  previous_global_anchor:  H( G_{k-1} ),
  signature:               <signed by the dispatcher's signing key>,
)
```

`G_k` is itself signed and chained. The `tier_heads` field MAY be encoded as a Merkle root (RECOMMENDED) so that disclosure of one tier head does not require disclosure of other tier heads' hashes; a flat signed list is acceptable at conformance level **Compatible**. The Merkle root is the RFC 6962 tree hash, under the hash function of the anchor's `alg_id`. Its leaves are the JCS bytes of the `tier_heads` entries, sorted by `tier`.

A receiver of one tier checks its head against the root with a `tier_head_proof`: an object with exactly `global_anchor_hash` (the hash of `G_k`), `tier`, `hash` (the head that `G_k` commits for that tier), `leaf_index` (counted from 0), `tree_size` (the number of leaves) and `audit_path`. `audit_path` is an array of hashes in the form of `hash`, in the order of RFC 6962 §2.1.1, from the leaf's sibling up to the level below the root. It is empty where the tree has one leaf. The receiver computes the leaf from `tier` and `hash`, applies the path, and compares the result with `tier_heads_root` in the signed `G_k`. A proof that does not give that root MUST be rejected. The proof has no signature, because the root is signed. A dispatcher that commits a root MUST be able to produce the proof for every tier for as long as it keeps `G_k`; keeping the `tier_heads` entries is enough.

*Proof fixture.* This `global_anchor` commits three tiers by a root. Its signed bytes are the text below: 883 bytes, SHA-256 `3430d448d827dec0a4035da9026fc590aaaf04d83e99cdb66822f0cd7354961d`.

```json
{"alg_id":"eatp-v1","event_payload":{"index":1,"previous_global_anchor":"sha256:0000000000000000000000000000000000000000000000000000000000000000","principal_ref":"genesis:example-00","record_format":"eatp-record-1","severity":null,"subtype":"global_anchor","tier":"delegation","tier_heads_root":"sha256:b79e5e4cde0f4210cbb929e362fe3dc4d02d6b81a4231de96961b2378c86bb9a","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"global_anchor","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

In this fixture only, `delegate:example-signer-00` stands for the dispatcher, and its key is the test key "dispatcher". Under that key its signature is `tW+gO1tqUAMHtvUdRb5sJQuQreFcWFbgCPEaC0g0t+Qxj87OaXlePN6J1R6dVR8nrIazvTfGfDBY5If95igoBw==`. In substrate framing the same values give 811 signed bytes with SHA-256 `c82fcd4c960f6f23e06f291718e4e0a2ae0330176e9d17911d01370cd43010cb`, the anchor hash `44cd145bb8b69fb45b007f5c1f7c641e8f906af97d2ee353010096216b7cc180` and the signature `oMoqePNOymk67AXc8G8YjOwb4iN0kynpRpKc78iRAJxljeJuvhcCqQ8GS0ikkbrkmOc2+HDlpjd11mF8oetWDQ==`.

The leaves are the `delegation`, `safety` and `verify` entries of the `global_anchor` in §4.4.1, in that order. The proof for `delegation` has two hashes in its path, and the proof for `verify`, the last of three leaves, has one:

```json
{"audit_path":["sha256:9cb2c935c71e7ebd2f68fd8298a4b55f5e536caa43339bd81dd72353586dc241","sha256:3c036e347fa58bdd1c3be5ac6ca70181b196bb9c35f45c72cd4fe594a8e006ef"],"global_anchor_hash":"sha256:3430d448d827dec0a4035da9026fc590aaaf04d83e99cdb66822f0cd7354961d","hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","leaf_index":0,"tier":"delegation","tree_size":3}
```

```json
{"audit_path":["sha256:e81a9a4daa2a445ce4a24fc4ed933e8845222855cd401e5d233b6d6ec64f0c00"],"global_anchor_hash":"sha256:3430d448d827dec0a4035da9026fc590aaaf04d83e99cdb66822f0cd7354961d","hash":"sha256:7777777777777777777777777777777777777777777777777777777777777777","leaf_index":2,"tier":"verify","tree_size":3}
```

On an anchor that carries `record_format`, `G_k` is an Audit Anchor of subtype `global_anchor`. `index`, `previous_global_anchor` and the tier heads are members of its payload (§4.4), and the other fields above are the anchor's own. It is signed as `eatp/02` B-7(i) states, with the dispatcher's key. For a global anchor without `record_format`, no version of this specification fixed the signed bytes. A verifier that cannot rebuild the bytes its dispatcher signed MUST treat it as not verified.

`G_k` is dispatched as an Audit Anchor into the `delegation` tier. Storing global anchors in `delegation` keeps them under the longest retention, makes them queryable through the standard audit surface, and preserves their position in the auditable history of the dispatcher itself.

> **N9-G-01 (global anchor mandatory at Conformant)**: Every Conformant `AuditDispatcher` MUST produce a signed global anchor at a configured interval `Δ`. Absence of the global anchor is non-conforming. Conformance test V3 exercises this rule.

> **N9-G-02 (global anchor signing key)**: The dispatcher's signing key MUST be distinct from any per-tier signing key in use. Re-using a tier's signing key for the global anchor undermines the cross-tier theorem of §5.3, because compromise of any tier's signing key would then forge the global anchor as well.

> **N9-G-05 (replacing the dispatcher's key)**: This clause is about the key with which a dispatcher signs receipts (N9-D-06) and global anchors, and about whatever else that key signed. It does not touch an anchor that its own signer signed with another key. That signature stays valid. Only the proof of the anchor's position can be affected.
>
> *The dispatcher.* When it replaces its key, for any reason, the dispatcher MUST stop signing with the old key, dispatch a `dispatcher_key_rotated` anchor to `delegation`, and issue a global anchor under the new key before it accepts any other dispatch. The first global anchor under the new key is the **changeover anchor** of the old key. It commits the head of every tier, so it covers every anchor dispatched before the change. Before it issues that anchor, the dispatcher MUST walk every tier against its own records.
>
> *The verifier.* Once a key has been replaced, a verifier MUST:
>
> - reject a global anchor signed with that key whose `index` is not lower than that of the changeover anchor;
> - reject any other anchor signed with that key that stands after the `dispatcher_key_rotated` anchor in `delegation`, or, in another tier, after the head that the changeover anchor commits; and
> - treat a receipt signed with that key as not verified, for every clause of this suite, where its anchor stands after the head that the changeover anchor commits for the tier. The anchor itself is not rejected for that. Its position is unproven until another receipt or a global anchor proves it.
>
> A `dispatcher_key_rotated` anchor shows when the change was made. It does not show that the new key is genuine. The receiver takes the new key from the source of N9-X-03, clause 5. Where that source does not confirm the key, the anchor replaces nothing, and the receiver reports `key-unverified`.
>
> Where the source says that a key was replaced and the export lacks the `dispatcher_key_rotated` anchor or the changeover anchor, nothing signed with that key counts as verified.
>
> *New receipts for old anchors.* A dispatcher MAY replace any receipt with one under its current key, after it has checked the anchor against its own chain. Only `alg_id` and `signature` change. It MUST do so for every anchor it holds whose receipt no longer counts as verified. An honest receipt issued just before the change, or for an anchor that reached the chain while the change was being made, therefore never leaves its anchor without proof.
>
> *A stolen key.* The source of clause 5 says from when the key could not be trusted. Where it cannot say, that is from the key's first use. A receipt carries no time, so no receipt under a stolen key counts as verified. A global anchor signed with that key at or after that time counts only where the changeover anchor, or a later one, leads back to it through `previous_global_anchor`, or, at Complete, where an external witness recorded it before that time. A time that the global anchor itself states MUST NOT be used for this, because the thief can choose it: until one of these two is shown, every global anchor under the key is treated as issued after the theft. Any other anchor signed with that key counts only where a global anchor that counts commits it, or commits a later one that leads back to it. Nothing honest is lost, because the changeover anchor covers it and new receipts can be issued.
>
> **Limit.** Whatever a thief placed in the dispatcher's own storage before the change is committed by the changeover anchor with everything else. At Conformant nothing here reveals it. At Complete, comparison with the witness's record does. A retired key can still sign a global anchor with an `index` lower than that of the changeover anchor, and a verifier accepts it until the source says that the key was stolen. A receiver that wants to exclude this earlier asks for every global anchor up to the changeover anchor, and checks that the changeover anchor leads back to the one it relies on.

### 5.3 Cross-tier impossibility theorem with proof sketch

The load-bearing claim of this specification:

> **Theorem (cross-tier tamper detection).** If an attacker modifies any Audit Anchor `A_T[i]` in any tier T at or before `A_T[last]` such that `last ≥ i`, where `A_T[last]`'s hash was committed in a global anchor `G_k`, then verification of `G_k` against the modified tier T MUST fail.

**Proof sketch.**

1. By construction, `G_k.tier_heads[T] = H(A_T[last])` was the hash committed at time `t_k` and is bound by the dispatcher's signature on `G_k`.
2. Modifying `A_T[i]` changes its serialized bytes, hence its hash. The per-tier chain property propagates the change forward: `A_T[i+1].previous_anchor_hash` no longer matches the hash of the modified `A_T[i]`. By induction on the chain, the hash of every subsequent anchor through `A_T[last]` is altered.
3. A verifier holding `G_k` recomputes `H(A_T[last])` from the modified tier and finds it does not equal `G_k.tier_heads[T]`. Verification fails.
4. To re-issue `G_k` covering the modified tier, the attacker would need the dispatcher's signing key. Per the witness-binding distinction below (D4), the strength of this guarantee depends on whether `G_k` is externally witnessed.

**Honest limitation: tampering within Δ.** An attacker who modifies an anchor `A_T[i]` between the time it was dispatched and the time the next global anchor `G_{k}` is computed leaves no trace in the global anchor (the modified hash is what `G_k` will commit). This is a **bounded** attack window: it cannot exceed Δ. Reducing Δ tightens the window. The Δ floor in §6 (≥ 1 minute) and the Δ ceiling (≤ 24 hours) bracket the operational range. Per-tier verification still detects the tampering once it propagates across Δ; the global anchor is the cross-tier additional layer, not the only one.

**Honest limitation: dispatcher-key compromise.** If the attacker compromises the dispatcher's signing key, the attacker can re-issue `G_k` covering any modified state. The cross-tier theorem then reduces to "trust the dispatcher". The witness-binding distinction in §5.4 closes this case at the Complete level.

### 5.4 Conformant vs Complete witness binding (D4)

Under binding D4, which this section states, the witness binding for `G_k` distinguishes the two main conformance levels:

**Conformant**: `G_k` is signed by the dispatcher's signing key. The cross-tier theorem holds **under the assumption that the dispatcher's key is uncompromised**. This is the operational baseline: it requires no external infrastructure beyond the dispatcher's own key management. It is sufficient for deployments where the dispatcher operates within a trust boundary that includes its key.

**Complete**: External witness binding is REQUIRED. Each `G_k` MUST be deposited with at least one external witness whose record of the original `G_k` is independently retrievable. The witness mechanism MAY be:

- A Trillian-style transparency log producing a signed inclusion proof.
- A public-chain anchoring (e.g., Bitcoin OP_RETURN, Ethereum calldata commitment) producing an on-chain transaction hash that commits the `G_k` digest.
- A cooperative-witness federation where multiple independent organizations sign the `G_k` digest and the inclusion proof requires a quorum.
- A witness service run by an organization other than the Foundation (N9-G-06), whose own key management is independent of any single dispatcher operator.

Under the Complete level, the cross-tier theorem holds **even under dispatcher-key compromise**: the original `G_k` is independently retrievable from the witness, and any attacker-issued substitute `G_k'` will not match the witness's record.

> **N9-G-03 (Complete witness binding)**: A `Complete`-level dispatcher MUST deposit every `G_k` with an external witness before the next `G_k` interval begins. The witness MUST produce an independently-retrievable record of the original `G_k`. The witness's own signing key MUST be cryptographically and operationally independent of the dispatcher's signing key. Conformance test V4 exercises the dispatcher-key-compromise scenario. N9-G-06 says who does not count as external.

> **N9-G-06 (the Foundation does not count as the outside witness)**: The Terrene Foundation publishes this standard and MUST NOT be the party whose record proves conformance to it. A witness run by the Foundation, by a body it controls or by anyone acting for it MUST NOT be counted as the external witness of N9-G-03, towards the quorum of a federation, or as the fallback witness of N9-G-04(b). This applies to every deployment without being declared. No setting, contract or consent lifts it, whether the deployment's or the Foundation's. Only a published amendment of this specification can make an exception, and there is none. A dispatcher that the Foundation runs for itself needs a witness outside the Foundation in the same way.
>
> A `Complete`-level dispatcher MUST publish who runs each witness it uses, and MUST give that statement to the receiver of an export, with the export. The statement is not a member of the export (N9-X-03).
>
> A receiver MUST treat a global anchor as one without a valid proof (N9-X-03, clause 4) where its only proof comes from a witness that this clause excludes, or from one that the statement does not cover. What an excluded witness recorded before 2026-12-24, by the date in its own record, keeps the standing it had. No other witness is affected.

> **N9-G-04 (witness-failure recovery)**: If the witness service is unavailable at the moment a `G_k` would be deposited, the dispatcher MUST either (a) hold the next `dispatch()` until witness deposit succeeds (fail-closed), (b) deposit with a fallback witness (if configured), or (c) emit a `witness-unavailable` audit anchor in the `safety` tier and degrade to Conformant level for the duration of the outage. Implementations MUST NOT silently skip witness deposit. Operators choosing (c) MUST log the degradation and MUST restore Complete-level operation as soon as the witness recovers. On an anchor that carries `record_format`, the subtype is written `witness_unavailable`.

This distinction is inherited unchanged by EATP-10 (Shamir Recovery, audit-emit path), EATP-11 (PostureStore, audit-emit path), and PACT-04 (McpGovernanceEnforcer, decision audit anchors). Each downstream spec MUST cite the binding via the cross-suite inheritance table in Appendix A.

## 6. Δ interval policy

The global-anchor interval `Δ` is the central operational parameter of the dispatcher. It bounds the per-tier-only attack window (§5.3 honest limitation), determines the rate of dispatcher signing operations, and (at Complete level) determines the rate of witness deposits.

### 6.1 Δ bounds

> **N9-D-04 (Δ ceiling)**: `Δ` MUST NOT exceed 24 hours. A dispatcher configured with `Δ > 24h` is non-conforming.

> **N9-D-05 (Δ floor)**: `Δ` MUST NOT be less than 1 minute except when paired with a documented operational justification recorded as a `dispatcher-config-override` Audit Anchor in the `delegation` tier. The override record MUST include a reference to the document that holds the justification, the configured `Δ`, the operator identity that approved the override, and the planned duration of the override. The reference MUST NOT be prose, and the document MUST be kept outside the record for as long as the record. On an anchor that carries `record_format`, the subtype is written `dispatcher_config_override`.

The Δ floor limits a denial-of-service attack. Without a floor, an attacker capable of triggering high-frequency dispatch-events could potentially DoS the dispatcher by forcing global-anchor production every few hundred milliseconds. The signing-key rotation pressure, the witness deposit rate (at Complete), and the storage cost all scale inversely with Δ. The 1-minute floor preserves the operational regime in which the dispatcher was designed to operate.

The operational-justification escape hatch is intentional. Some deployments (high-frequency trading audit, real-time safety-critical control, sub-second-latency regulatory feeds) may require sub-minute Δ. The escape hatch makes the choice explicit and auditable rather than silent.

### 6.2 Δ default and configurability

The RECOMMENDED default is `Δ = 1 hour`. This matches the existing EATP cascade-revocation guidance for short-lived credential validity windows and provides a 1-hour bound on the per-tier-only attack window, which is operationally tight without being infeasible.

`Δ` MAY be configured per dispatcher deployment. A configuration change is itself an auditable event: every `Δ`-change MUST emit a `dispatcher-config-change` Audit Anchor in the `delegation` tier recording the previous value, the new value, and the timestamp. On an anchor that carries `record_format`, the subtype is written `dispatcher_config_change`.

### 6.3 Δ in practice

At Δ = 1 hour, a dispatcher operating continuously produces 24 global anchors per day, each requiring one signature (Conformant) or one signature plus one witness deposit (Complete). At Complete level with a Trillian-style witness, the witness deposit imposes a network round-trip per Δ. Operators sizing Δ should consider witness availability SLOs alongside the attack-window argument.

At the Δ floor (1 minute), a dispatcher produces 1440 global anchors per day. Witness services capable of this throughput exist (Trillian production deployments operate above this rate). Operators choosing the floor MUST verify their witness service can keep pace with N9-G-04 (witness-failure recovery) without persistent degradation.

## 7. SIEM export

Audit data is operationally useful only if it can be exported to the security and compliance tooling the organization already operates. This section specifies the export contract.

### 7.1 Format expectations

> **N9-X-01 (JSONL export REQUIRED)**: A conformant `AuditDispatcher` MUST support export in newline-delimited JSON (JSONL): one Audit Anchor per line, sorted by tier-internal index ascending. Each anchor line MUST be a complete JSON object including the anchor's `alg_id`. The format is suitable for `tail -f`-style streaming and for batch ingestion by SIEM platforms that accept JSONL.
>
> An anchor line is the anchor as stored. In substrate framing it is the signed wrapper with `previous_anchor_hash` and the signature beside it, as unsigned top-level members.
>
> The other material that N9-X-03 requires follows the last anchor line, one item per line. Each such line is an object with exactly two members, `export_record` and `value`. No anchor has a member named `export_record`, so a consumer that wants only anchors skips these lines. They come in the order of this table and, within a kind, global anchors by `index` and the others by the JCS bytes of `value`:
>
> | `export_record` | `value` | N9-X-03 |
> | --- | --- | --- |
> | `scope` | `tier`, `range_start` and `range_end`: what was asked for. Exactly one line | |
> | `preceding_anchor_hash` | The hash, or `null` where the first anchor exported is the first of the tier. Exactly one line | clause 2 |
> | `global_anchor` | A global anchor that has no anchor line of its own | clauses 3 and 8 |
> | `tier_head_proof` | `global_anchor_hash`, `tier`, `hash`, `leaf_index`, `tree_size` and `audit_path` (§5.2). REQUIRED where a global anchor in the export carries `tier_heads_root` and a proof exists (clause 3) | clauses 3 and 8 |
> | `witness_proof` | `global_anchor_hash` and `proof`, whose form is the witness's | clause 4 |
> | `verification_key` | A key, as clause 5 states | clause 5 |
> | `adoption_marker` | A marker, with `marker_sig` | clauses 6 and 8 |
> | `adoption_walk` | An anchor or receipt that the walk of clause 8 crosses, or that clause 3 requires from `delegation` (a purge, compaction or termination receipt, or a `dispatcher_key_rotated` anchor), or that clause 6 requires, and that has no line of its own | clauses 3, 6 and 8 |
> | `compacted_block` | `tier`, `prior_anchor_hash` and `anchor_hashes` (N9-R-03) | clause 3 |
> | `dispatch_receipt` | A receipt, with `signature` | clause 9 |
> | `trust_lineage` | The lineage object (`eatp/02` B-7(j)) whose hash is the `lineage_hash` of one or more exported anchors. OPTIONAL. It needs no signature, because the signed `lineage_hash` fixes it | |
>
> Signatures and public keys on these lines and on anchor lines are written as `eatp/08` SIG-3 states, in standard base64 with padding. A lineage object names records by their hashes only. A receiver that does not hold the records reports `lineage-unchecked`.

> **N9-X-02 (Common Event Format export RECOMMENDED)**: A conformant `AuditDispatcher` SHOULD support export in ArcSight Common Event Format (CEF). The mapping from Audit Anchor fields to CEF fields is published in §7.3.

> **N9-X-03 (export self-containment)**: An exported tier T over a time range MUST include enough material to verify its own chain offline. Specifically, the export MUST include:
>
> 1. Every Audit Anchor in tier T whose timestamp falls within the range.
> 2. The hash of the immediately preceding anchor (if any) outside the range, so the verifier can validate the first in-range anchor's `previous_anchor_hash`.
> 3. The signed global anchors `G_k`, consecutive by `index`, from the last one issued before the range, if any, to the first one issued at or after its end, and every anchor of tier T up to the head that this last one commits. The verifier can then confirm that the tier head was committed. Where none has yet been issued at or after the end, the export runs to the last one issued, and carries every anchor of the range after the head it commits. The export MUST also include every anchor of tier T that stands between two exported anchors, whatever its `timestamp`. It MUST include the purge receipt for each run of anchors purged from the range, and for every other gap that the exported chain crosses. Where one of these global anchors carries `tier_heads_root`, the export MUST include its `tier_head_proof` for tier T (§5.2). This applies to every global anchor that clause 8 requires as well, for the tier whose anchor or receipt it covers. No proof exists for a global anchor issued before the tier held an anchor, or after it was terminated; none is owed, except the proofs of other entries that the end check needs for a terminated tier.
>
>    For each compacted run that overlaps the range, and for every other that the exported chain crosses, unless it has since been purged, the export MUST include the `tier_compacted` receipt and the whole block (N9-R-03). A run overlaps the range where its receipt says so; an end that is `null` there counts as overlapping. Where such a run stands before the first exported anchor, clause 2 applies to the block's `prior_anchor_hash`.
>
>    For a tier that has been terminated, the export MUST include its `tier_terminated` receipt.
>
>    Where a receipt, a global anchor or any other anchor in the export is signed with a dispatcher key that has since been replaced, the export MUST include the `dispatcher_key_rotated` anchor and the changeover anchor (N9-G-05), with its `tier_head_proof` where it commits a root. These two need not be consecutive with the rest. Where that key was stolen, and no external witness shows that the global anchors under it are older than the theft, the export MUST also include every global anchor from the last one it otherwise carries to the changeover anchor.
> 4. (At Complete level) The witness inclusion proof for each `G_k` that the export carries, whichever clause requires it. The receiver MUST check each proof against the witness's key and against the hash of that `G_k`. No proof exists for a global anchor issued before the dispatcher used a witness or during an outage under N9-G-04(c), and the proof for the latest one may not have been returned yet. The receiver MUST report each global anchor without a valid proof, and MUST treat what rests on it as proven at Conformant only.
> 5. The public verification keys of the dispatcher, of every signer of an anchor or receipt in the export, and of the signer of each marker, with any algorithm-identifier metadata required by `eatp/08-algorithm-identifier.md@v1.5`. Each key is an object with exactly `use` (`dispatcher`, `signer` or `marker`), `holder` (the `signer_delegate_id`, or the `witness_id` of a marker, or `null` where the record names none), `alg_id` and `public_key`, the raw public key. Where a holder's key changed, every key needed is included. A key in an export does not show whose it is: the receiver MUST check it against the trust lineage chain or another source it already trusts, and otherwise report the signatures that rest on it as `key-unverified`. Such a signature is not verified for any clause, and proves no position, commitment or adoption. For each key of a dispatcher, that source MUST also say when the key was replaced, if it was, and from when it could not be trusted, if it was stolen (N9-G-05). An export that leaves out a `dispatcher_key_rotated` anchor cannot reveal the change itself.
> 6. Where any anchor in the exported range — or the out-of-range predecessor required by clause 2 — is an implicit-v1 record (D2a) or a pre-registry explicit form (D2d), every **signed witnessed marker** for that principal-chain, in the `{principal, first_seen, marker_sig}` shape pinned at `eatp/08` §4.3.1. Without it the offline receiver cannot discharge the §4.3.2 detection rule and MUST report `implicit-v1-witness-failure` for that anchor rather than accepting it. Where the position of an anchor without `alg_id` is shown only by a termination receipt or a global anchor (`eatp/08` §4.1), also that record, and every anchor on the walk that reaches it from a later record.
> 7. Every anchor in an unbroken run of anchors whose `timestamp` is `unverified`, where either end of the run adjoins an anchor in the range. A run that adjoins no anchor in the range is also included where the anchor before it, if any, is earlier than the range and the anchor after it, if any, is later, because its anchors may belong to the range. Clause 2 then applies to the first anchor exported.
> 8. For each emitter with an anchor in the range that carries `record_format`, and for each emitter that has adopted and has an earlier anchor in the range, every marker of `eatp/02` B-0b, not only the earliest. B-0b says which emitter an earlier anchor belongs to. Where the range holds an anchor issued before adoption, also every anchor, rotation receipt, purge receipt and termination receipt that the walk of that clause crosses, in this tier and in `delegation`, the signed global anchors that cover the receipts, and those that commit an anchor of the walk. This clause is REQUIRED at Conformant.
> 9. For each Audit Anchor in the export that carries `record_format` and is in substrate framing, whichever clause requires the anchor, its signed `DispatchReceipt` (§3.2). Without it the receiver cannot check the anchor's position and MUST report it as `position-unproven`, unless a covering global anchor proves it (`eatp/02` B-7(b)). This clause is REQUIRED at Conformant.

**Checking the end of an export.** The end of the range is the one the receiver asked for. The `scope` line is not signed, so a receiver that asked for a range MUST NOT take a different one from it. A receiver MUST take the first global anchor issued at or after the end of the range. If the head it commits for the tier is neither an exported anchor, nor a hash listed in an accepted block, nor the hash of clause 2, the receiver MUST report `tail-incomplete` and MUST NOT treat the export as complete. The same applies where the global anchors are not consecutive, except for a changeover anchor that clause 3 adds, where the only global anchor carried for that moment is one that N9-G-05 rejects or does not count, where a `tier_head_proof` that this check needs is missing, and where the committed head was purged, even if a purge receipt accounts for it. Where the export holds no global anchor issued at or after the end of the range, the receiver MUST report `tail-open`: later anchors may be missing. For a range that ends in the present this is the normal result, and a later export settles it. Where that first global anchor commits no head for the tier, or commits a root and the export carries no proof for the tier, and a `tier_terminated` receipt with a verified signature names the tier and is not later than that global anchor, the receiver MUST take the receipt's `final_head_hash` as the committed head. Where that global anchor commits a root, this applies only if the export carries the `tier_head_proof`s of the two entries, adjacent by `leaf_index`, between which the tier would sort, or of the first or last entry where it would sort before or after all. The export MUST carry them. Two such proofs MUST state the same `tree_size`, and the last entry is the one whose `leaf_index` is one less than it. Without such a receipt, or without these proofs, the result is `tail-incomplete`. Where the tier was opened again under the same name before that global anchor was issued, the export MUST carry the proof, and this rule does not apply. An anchor dispatched after that global anchor can carry a `timestamp` inside the range. This check does not reveal its omission. A receiver that needs that assurance MUST ask for a range that runs later. The receiver MUST report as `uncommitted` every exported anchor after the last head that a verified global anchor commits, or that the check above takes from a termination receipt.

A receiver of an exported range MUST be able to verify the chain using only the exported bytes, the source against which it checks keys (clause 5) and public infrastructure. **Two distinct witnesses are in play and they sit at different conformance levels.** The **D2a/D2d adoption-marker witness** of clause 6 is REQUIRED at **Conformant** whenever the exported range carries a legacy anchor — it is what makes the dated-acceptance test discharge-able offline. The **D4 global-anchor witness** inclusion proofs of clause 4 remain a **Complete**-level requirement. The marker of clause 8 is separate from both, and is REQUIRED at **Conformant**. Verification MUST NOT require contacting the dispatcher. Conformance test V8 exercises the round-trip.

### 7.2 Streaming vs batch

JSONL export supports two modes:

- **Streaming**: `export(tier, range, format=jsonl-stream)` returns a streaming iterator. New anchors dispatched during the iterator's lifetime are appended in tier-internal index order. The stream terminates when the explicit upper bound of `range` is reached.
- **Batch**: `export(tier, range, format=jsonl-batch)` returns a complete byte buffer covering the entire range as of the call. Anchors dispatched after the call are not included.

CEF export is batch-only; streaming CEF is not specified.

### 7.3 CEF mapping table

The CEF mapping is provided as a normative crosswalk for SHOULD-conforming implementations. Implementations supporting CEF export MUST follow this mapping. The mapping table is non-exhaustive; implementations MAY include additional CEF extensions as long as the mapped fields below are populated.

| Audit Anchor field     | CEF field               | Notes                                                                                      |
| ---------------------- | ----------------------- | ------------------------------------------------------------------------------------------ |
| `transaction_id`       | `cs1` (Custom String 1) | Label `cs1Label=transaction_id`.                                                           |
| `outcome.status`       | `outcome`               | One of `Success`, `Failure`. `flagged`/`held` map to `Success` with `cs2` carrying detail. |
| `lineage_hash`         | `fileHash`              | Hex-encoded.                                                                               |
| `tier`                 | `cat`                   | The tier name.                                                                             |
| `alg_id`               | `cs3`                   | Label `cs3Label=alg_id`.                                                                   |
| `timestamp`            | `rt` (Receipt Time)     | RFC 3339 form converted to milliseconds since epoch.                                       |
| `signature`            | `cs4`                   | The signature as `eatp/08` SIG-3 writes it. Label `cs4Label=signature`.                                      |
| `previous_anchor_hash` | `cs5`                   | Hex-encoded. Label `cs5Label=previous_anchor_hash`.                                        |
| `event_payload.severity` | `cs6` | Label `cs6Label=severity`. Omitted where the value is `null`. |

On an anchor that carries `record_format`, each field is read from the place `eatp/02` B-7 gives it, and `outcome.status` maps as `eatp/02` § *Profile conventions* states.

The CEF event severity is mapped from tier:

| Tier         | CEF Severity (0–10) |
| ------------ | ------------------- |
| `safety`     | 9                   |
| `delegation` | 8                   |
| `recovery`   | 9                   |
| `posture`    | 5                   |
| `verify`     | 3                   |

Implementations MAY override severity per anchor based on `outcome.status` (e.g., a `Failure` outcome on the `verify` tier may warrant elevated severity). Override rules MUST be documented in the deployment configuration.

## 8. Conformance vectors

A conformant implementation MUST pass V1, V2, V3, V5, V6, V7, V8, V9, V10, V11, V13 at the **Conformant** level. V4, V12, and case (h) of V11, are REQUIRED at the **Complete** level only. All vectors are deterministic given fixture inputs; no vector requires a live network operation except V4 (which requires a live witness service).

### V1 — per-tier-chain-integrity

**Inputs**: A tier T containing anchors `A_T[0], A_T[1], A_T[2], A_T[3]` dispatched in sequence, with tier verification reported as `verified`. The fixture then mutates `A_T[1]` by altering one byte of its `outcome.status` field and re-serializing.
**Expected**: `verify_chain(T, full_range)` MUST return `tampered_at(1)` (or `tampered_at(2)` if the implementation reports the first detection downstream of the modification; both are acceptable as long as the tier is reported as not `verified`). The expected and computed hashes MUST be present in the report for forensic analysis.

This vector tests N9-D-01 indirectly: a record altered at the storage layer, bypassing `dispatch()`, is detected by the per-tier chain walk.

### V2 — tier-isolation

**Inputs**: A dispatcher with tiers `safety` and `verify` populated by alternating `dispatch()` calls: `safety[0], verify[0], safety[1], verify[1], safety[2], verify[2]`.
**Expected**:

1. The iterator over tier `safety` MUST return exactly `safety[0], safety[1], safety[2]` in order.
2. The iterator over tier `verify` MUST return exactly `verify[0], verify[1], verify[2]` in order.
3. `verify_chain(safety, full_range)` MUST report `verified` and the chain MUST link `safety[2].previous_anchor_hash → safety[1] → safety[0]` (no `verify`-tier anchor anywhere in the chain).
4. Symmetric assertion for `verify` tier.

This vector tests N9-T-01 and N9-T-03.

### V3 — global-anchor-mandatory-conformant

**Inputs**: A Conformant-level dispatcher with Δ = 1 minute, run for 5 minutes with at least one `dispatch()` per minute across multiple tiers. The fixture then queries the `delegation` tier for `GlobalAnchor`-typed records.
**Expected**: The fixture MUST find at least 4 (and at most 6) global anchor records. A dispatcher that fails to emit any global anchor in the 5-minute window MUST be reported as non-conforming. Each global anchor MUST commit the head of every populated tier.

This vector tests N9-G-01.

### V4 — global-anchor-survives-dispatcher-compromise (Complete only)

**Inputs**: A Complete-level dispatcher with Δ = 1 minute and a witness service. The fixture:

1. Dispatches anchors and observes the production of `G_1, G_2, G_3` with witness inclusion proofs.
2. Simulates dispatcher-key compromise: the dispatcher's signing key is rotated to a new key under attacker control, and the attacker re-issues a forged `G_2'` claiming to commit a different tier head for tier `safety`.
3. Submits `G_2'` to a verifier alongside the forged tier `safety` content.

**Expected**:

1. The verifier MUST consult the witness service and retrieve the original `G_2` inclusion proof.
2. The witness's record of `G_2` MUST NOT match `G_2'` (different digest).
3. The verifier MUST report the forgery: `G_2'` is rejected as inconsistent with the witnessed canonical `G_2`.
4. The verifier MUST identify the original `G_2` as canonical and use it to detect the tampering in tier `safety`.

This vector tests N9-G-03 and is the explicit operationalization of D4 at the Complete level. It shows that dispatcher-key compromise alone does not break the cross-tier theorem when external witnessing is present.

A Conformant-level (non-Complete) dispatcher is **not** required to pass V4. A Conformant-level dispatcher MAY pass V4 if it has been configured with witness binding voluntarily; passing V4 voluntarily does not by itself promote the dispatcher to Complete level (the full Complete-level requirements include witness availability, witness-failure recovery per N9-G-04, and the witness-key-independence requirement of N9-G-03).

### V5 — algorithm-rotation-mid-chain (cites D1)

**Inputs**: A tier T containing four anchors. `A_T[0]` and `A_T[1]` carry `alg_id = "eatp-v1"`. `A_T[2]` and `A_T[3]` carry `alg_id = "eatp-v2.ml-dsa"`. The transition from `A_T[1]` to `A_T[2]` is a mid-chain algorithm rotation.
**Expected**: `verify_chain(T)` MUST return `verified`. The verifier MUST compute `A_T[2].previous_anchor_hash` against `A_T[1]`'s hash under `eatp-v1` (parent's algorithm) AND `eatp-v1`'s canonical form (parent's canonical form). A verifier that computes the parent's hash under `eatp-v2.ml-dsa` (child's algorithm) MUST report `chain-ref-canonical-form-mismatch` per the EATP-08 error taxonomy.

This vector tests inheritance of binding D1 from `eatp/08-algorithm-identifier.md@v1.5`. It is the same D1 case that EATP-08 V3 exercises, restated against the dispatcher's chain.

### V6 — Δ-floor

**Inputs**: A dispatcher configuration with `Δ = 30 seconds` and no operational-justification override record.
**Expected**: The dispatcher initialization MUST be rejected with `delta-floor-violation`. The fixture verifies that no global anchor is produced and that no `dispatch()` succeeds before the configuration is corrected.

A second sub-case: a dispatcher configuration with `Δ = 30 seconds` AND a properly-formed `dispatcher-config-override` Audit Anchor in the `delegation` tier (reference to the justification, operator identity, duration). The dispatcher MUST initialize successfully under the override. When the override duration expires, the dispatcher MUST either (a) revert to a Δ at or above 1 minute or (b) emit a renewal override record. A dispatcher running with an expired override and Δ < 1 minute is non-conforming.

This vector tests N9-D-05.

### V7 — retention-policy

**Inputs**: A fixture-tier configured with retention = 1 day. The fixture dispatches three anchors at day 0, advances simulated time to day 2, and queries the tier.
**Expected**:

1. The three day-0 anchors MUST be either purged or compacted per the tier's compaction policy.
2. A `PurgeReceipt` (or `CompactionReceipt`) MUST exist in the `delegation` tier recording the action, the time range affected, and the final pre-purge tier head hash.
3. If purged: the original three anchors MUST NOT be retrievable; the post-purge tier MUST report `verified` against an empty range (or against the post-purge starting anchor, if any).
4. If compacted: a compacted block MUST exist that summarizes the three anchors; the block has the form of N9-R-03 and `prior_anchor_hash` `null`, because the run starts at the first anchor of the tier. `verify_chain()` over the original day-0 range MUST still report `verified`, with `compacted` for the three anchors, because the block keeps the hash of each.
5. Sealed records (in the `recovery` tier or any tier with indefinite-seal policy) MUST remain verifiable even after retention nominally expires; the seal overrides retention.

This vector tests N9-R-01, N9-R-02 and N9-R-03.

### V8 — siem-export-roundtrip

**Inputs**: A populated tier T with Conformant-level global anchors. The fixture invokes `export(T, full_range, jsonl-batch)` to obtain a byte buffer. A fresh verifier instance, with no access to the dispatcher and no shared state beyond the exported bytes and the dispatcher's public verification key, attempts to verify the export.
**Expected**:

1. The verifier MUST successfully reconstruct the per-tier chain from the exported bytes alone.
2. The verifier MUST successfully verify the global anchors covering the range using the included `G_k` records.
3. At Complete level, the verifier MUST successfully verify the witness inclusion proofs for each `G_k` against the witness service's public key.
4. The verifier MUST NOT need to contact the dispatcher.
5. A round-trip: the verifier ingests the JSONL bytes, re-exports them in the same format, and the re-exported bytes MUST match the original (modulo whitespace permitted by JSONL).

This vector tests N9-X-01 and N9-X-03.

### V9 — recovery-seal-dispatch-liveness (erratum v1.1)

**Inputs**: A dispatcher with the `recovery` tier sealed **indefinitely** per §4.1. The fixture then, against that sealed tier, (1) invokes `dispatch(anchor, tier="recovery")`, (2) invokes `rotate("recovery")`, and (3) attempts compaction of the `recovery` tier.
**Expected**:

1. `dispatch(anchor, tier="recovery")` MUST succeed for the lifetime of the seal — the anchor is enrolled into the `recovery` chain and a `DispatchReceipt` is returned (N9-S-01: the seal blocks `rotate()`/compaction, not `dispatch()`).
2. `rotate("recovery")` MUST be rejected with `tier-sealed` (§3.4).
3. Compaction of the `recovery` tier MUST be rejected (the tier is `Not compactable`, §4.1).
4. A deployment configured to restrict `dispatch()` against the indefinitely-sealed `recovery` tier MUST be reported non-conforming: N9-S-01 forbids exercising the discretionary dispatch restriction against a tier that carries a fail-closed dependent.

This vector tests N9-S-01 (the producer-side liveness guarantee) and pairs with EATP-12 V7(d) (the consumer-side assertion that the vault KEK restore is not bricked by the `recovery` seal). A liveness requirement that no vector exercises can fail unnoticed.

### V10 — what an export must reveal (erratum v1.4)

**Inputs**: A tier holding, in order, five anchors made before adoption, the adoption anchor and later anchors in both framings, with global anchors before adoption and after it. The five are: 1 native, 2 to 4 substrate, 5 native. The earlier global anchor commits anchor 2. Except in (j), the exported range ends before the last global anchor is issued. Each case alters a fresh copy:

- (a) Nothing is altered.
- (b) Anchor 3 is deleted and the unsigned link of anchor 4 changed to match.
- (c) The same is done to a native anchor and the one after it.
- (d) A substrate anchor that carries `record_format` is dispatched a second time with the same signed bytes.
- (e) Its bytes are appended to storage a second time, with a receipt in the form of N9-D-06.
- (f) A verdict and its result share a `transaction_id`, and an anchor is issued to two tiers.
- (g) The emitter adopts twice, an anchor without `record_format` stands between the two adoption anchors, and the export carries the later marker only.
- (h) The last anchor of a partial range is removed from the export.
- (i) A purged run ends with an anchor whose `timestamp` is `unverified`.
- (j) The range runs to the present. The last anchors, and every global anchor issued after them, are removed from the export.
- (k) The global anchors carry `tier_heads_root`. The export is made with its proofs, then with one hash of an `audit_path` changed, then with the proof for the last global anchor left out.
- (l) A run in the middle of the tier has been purged. The export is made with the purge receipt, then without it.
- (m) Every signature is made again under new keys, and those keys are put in the export.
- (n) The adoption anchor and everything before it are purged, and an anchor without `record_format` from the same emitter is dispatched.
- (o) Before adoption, an emitter dispatches two anchors without `record_format` whose signed bytes are the same.
- (p) Two emitters share a signing key and one has adopted in the tier. An anchor without `record_format`, signed with that key, is dispatched in the name of the other.

**Expected**: (a) The signatures and links verify, and no anchor is rejected. Anchors 1 to 4 are reported as `position-unproven`: 2, 3 and 4 because each holds a link that nothing covers, and 1 because it is reached through one. Anchor 5 and those after it are not reported. (b) The export verifies, and anchors 1, 2 and 4 are reported. A verifier that calls the chain before anchor 4 complete is non-conforming. (c) The export is rejected, by the signature or with `tampered_at`. (d) `duplicate-anchor`, the first receipt is returned and nothing is appended. (e) The later anchor is rejected with `duplicate-anchor`. (f) Both pairs are accepted. (g) The anchor between the two adoption anchors is rejected. (h) `tail-incomplete`. (i) The receipt verifies with `range_end` `null`. (j) `tail-open`. (k) The first export verifies and its head is committed; the changed proof is rejected; without the proof, `tail-incomplete`. (l) With the receipt the chain is `verified` across the gap; without it, `tampered_at`. (m) Every signature is reported as `key-unverified`, and no position, commitment or adoption is taken as proven. (n) The dispatch is refused. (o) Both are accepted, and a verifier reports the repeat. (p) The dispatch is refused.

This vector tests N9-D-06, N9-D-07, N9-X-01, N9-X-03 and `eatp/02` B-0b.

### V11 — compaction, replaced keys and ended tiers (v1.5)

**Inputs**: A tier of anchors in both framings, all with `record_format`, with global anchors through its life. Each case alters a fresh copy and exports it:

- (a) A run in the middle is compacted. The run holds the last anchor of one segment and the first of the next. A global anchor issued earlier commits an anchor in the run.
- (b) As (a), with one hash removed from the block.
- (c) As (a), without the block.
- (d) As (a), and the committed head that ends the exported range is in the run.
- (e) The dispatcher's key is replaced as N9-G-05 states, and anchors follow in each tier.
- (f) As (e). Someone holding the old key then adds an anchor of an ordinary signer with a receipt under the old key, and a global anchor under the old key that commits it.
- (g) As (e), and the source of clause 5 says that the old key was stolen before the exported range ends. The range ends before the change. The export is made with the global anchors up to the changeover anchor, then with a forged closing global anchor under the old key in place of the real one and without those that follow it.
- (h) (Complete) The key in use is stolen. The global anchor that closes the export is replaced by a forged one that carries the original's witness proof.
- (i) The tier has been terminated and its archived anchors are exported, for a range that ends after the termination. The export is made with the termination receipt, then without it, then with it and without the last archived anchor.
- (j) An anchor is dispatched just before the key is replaced, and its receipt is under the old key.
- (k) As (f), and the export leaves out the `dispatcher_key_rotated` anchor. The source of clause 5 says that the key was replaced.
- (l) As (i), and the global anchor commits a root. The export is made with the termination receipt and the two proofs that §7.1 asks for. The tier is then opened again under the same name and receives anchors. A second export leaves these anchors out, gives no proof for the tier, and carries proofs of the entries before and after it.
- (m) As (a), and the block is later purged. The export carries the purge receipt and the older compaction receipt.
- (n) One anchor has a subtype whose profile the verifier does not know.

**Expected**: (a) `verified`, with `compacted` for the run. (b) The block is rejected, and the gap is reported as `compaction-unproven`. (c) `compaction-unproven`; the range is not complete. (d) As (a), and not `tail-incomplete`. (e) `verified`, and no position is unproven. (f) The global anchor is rejected. The anchor is reported as `position-unproven`. (g) The first export verifies. In the second the closing global anchor does not count, no head is taken as committed by it, and the export is reported as `tail-incomplete`. (h) The proof does not match the hash of the forged global anchor, which is not accepted as witnessed. (i) `verified`, with the last anchor committed; then `tail-incomplete`; then `tail-incomplete`. (j) The anchor's position is proven, by the receipt and by the changeover anchor. (k) Nothing signed with the old key counts as verified, so the forged global anchor commits nothing. (l) The first export is `verified`, with the last anchor committed. In the second the two entries are not adjacent, and the result is `tail-incomplete`. (m) `verified` across the gap, with neither `compacted` nor `compaction-unproven`. (n) `verified`, with `profile-unknown` for that anchor, which is not accepted.

This vector tests N9-R-03, N9-G-05 and N9-X-03 clauses 3 to 5.

### V12 — the Foundation is not the outside witness (v1.6, Complete only)

**Inputs**: Dispatchers claiming Complete, each depositing every `G_k` after 2026-12-24. Each gives the receiver, with the export, its statement of who runs each witness. (a) The only witness is a service run by the Foundation, with its own keys. (b) A federation needs three signatures of five, and holds three, of which one is the Foundation's. (c) The witness is a service run by an unrelated organization. (d) As (a), and the deployment's configuration and a contract with the Foundation both accept the Foundation as witness. (e) As (a), for a `G_k` that the witness recorded before 2026-12-24. (f) As (c), and no statement is given.

**Expected**: (a) The proof is not counted. The receiver reports each `G_k` as without a valid proof, and what rests on it as proven at Conformant only. (b) Two signatures count, so the quorum is not met, with the same result. (c) The proof is accepted, as under v1.5. (d) As (a). (e) The proof is accepted. (f) As (a), until the statement is given.

This vector tests N9-G-06.

### V13 — signatures and lineage in an export (v1.7)

**Inputs**: An export with two anchors in native framing and one in substrate framing with its receipt, all signed with the test keys of `eatp/02`. The three carry the `lineage_hash` of the lineage vector there. The receiver holds the five unmarked records of that lineage, and trusts its Genesis Record and the test keys. (a) The export carries the `trust_lineage` line. (b) As (a), and the receiver does not hold the records. (c) As (a), and the line holds the lineage object of another chain. The receiver holds only that chain's records, and trusts its Genesis Record. (d) The `signature` of the first anchor is in hexadecimal. (e) The signature of the first anchor is over the SHA-256 digest of its signed bytes. (f) The signature of the receipt is over such a digest.

**Expected**: (a) All signatures verify, the chain is `verified` and the lineage is proven for each anchor. (b) As (a), with `lineage-unchecked` for each anchor. (c) The signatures and the chain verify, with `lineage-mismatch` for each anchor. (d) The anchor is rejected with `signature-encoding`. (e) The anchor is rejected with `signature-invalid`. (f) The receipt is rejected, and the substrate anchor is reported as `position-unproven`.

This vector tests N9-D-06, N9-X-01 and `eatp/02` B-7(i) and (j).

## 9. Cross-references

- `eatp/08-algorithm-identifier.md@v1.5` — bindings D1, D2a/b/c/d, D3 (algorithm identifier, parent's-algorithm-and-canonical-form rule, dated implicit-v1 backward compatibility, the D2d pre-registry explicit form of §4.5, field precedence) and SIG-1 to SIG-5 (what is signed, how it is checked and written).
- `eatp/02-trust-lineage-chain.md@v0.9` — Audit Anchor record content and chain semantics; this spec extends Element 5 with the dispatcher trait and the global anchor.
- `eatp/03-operations.md@v0.6` — AUDIT operation lifecycle; this spec specifies the dispatch step previously named "Submit to immutable log (witnesses)".
- `eatp/07-conformance.md@v0.11` — conformance level taxonomy.
- `eatp/05-standalone-sdk.md` — SDK surface (informative).
- `eatp/10-shamir-recovery.md@v1.4` — recovery ritual events dispatched to the `recovery` tier (downstream consumer of D4); coupled v1.1 erratum (paired `wrong-tier` strike).
- `eatp/11-posture-store.md@v1.5` — posture transitions dispatched to the `posture` tier (downstream consumer of D4).
- `pact/04-mcp-governance-enforcer.md@v1.12` — decision audit anchors dispatched via this dispatcher (downstream consumer of D4 transitively).
- `pact/05-envelope-schema.md@v1.7` — envelope evaluation outcomes dispatched as audit events.
- RFC 2119, RFC 8174 — normative keyword conventions.
- RFC 3339 — Date and Time on the Internet (timestamp format).
- RFC 8785 — JSON Canonicalization Scheme (JCS), inherited via EATP-08.
- ArcSight Common Event Format (CEF) — ArcSight CEF Implementation Standard, current revision.
- Crosby, S., Wallach, D. (2009). Efficient Data Structures for Tamper-Evident Logging — background for transparency-log-style witnesses.
- RFC 6962 — Certificate Transparency — an example construction for the witness binding contract.

## 10. Security considerations

- **Dispatcher-key custody**: The dispatcher's signing key is the cryptographic root of the Conformant-level guarantee. Its compromise reduces the cross-tier theorem to "trust the dispatcher" and is the threat model that the Complete level addresses via external witnessing. Operators running Conformant-level dispatchers SHOULD operate the signing key inside an HSM and rotate it on a documented schedule. Key rotation events MUST be logged in the `delegation` tier. N9-G-05 says what a replaced key still proves, and what to do when a key was stolen.
- **Witness-service compromise (Complete level)**: The witness service is a trust dependency at the Complete level. A compromised witness can collude with a compromised dispatcher to issue consistent forgeries. A witness run by the Foundation does not count (N9-G-06). The mitigation is witness federation: deploying multiple independent witnesses with quorum requirements. The spec does not mandate federation, but the Foundation RECOMMENDS it for high-stakes deployments (regulated financial, safety-critical, classified).
- **Δ-floor escape hatch abuse**: The operational-justification override permits Δ below 1 minute. An attacker with operator privileges could forge an override record to enable storage-flood attacks. Mitigation: the override record is itself an Audit Anchor in the `delegation` tier and is therefore visible to subsequent audit. Operators SHOULD configure alerting on `dispatcher-config-override` events with sub-minute Δ.
- **Tier-isolation as confidentiality**: Tier isolation is an integrity property, not a confidentiality property. A tier's content is not encrypted by tier membership. Operators requiring per-tier confidentiality MUST layer encryption above the dispatcher; the spec does not mandate or constrain such encryption.
- **Algorithm-rotation pressure across the dispatcher**: The dispatcher's signing key has its own `alg_id` (independent of any per-record `alg_id` carried in dispatched anchors). When the dispatcher rotates its signing algorithm, all subsequent global anchors carry the new `alg_id`, and verifiers walking the global-anchor chain apply binding D1 from `eatp/08-algorithm-identifier.md@v1.5` at the rotation boundary. This is exactly the mid-chain rotation case exercised by V5.
- **Cross-spec amendment propagation**: Per `eatp/00-suite-conformance.md` §3, this spec pins citations to `eatp/08-algorithm-identifier.md@v1.5`. An amendment to D1, D2a/b/c/d, or D3 in EATP-08 triggers an amendment-issue against this spec, which in turn triggers re-validation by downstream specs (EATP-10, EATP-11, PACT-04, PACT-05) that inherit D4 from this spec. The amendment chain is documented in Appendix A.

## 11. Appendix A — Cross-suite inheritance of D4

This spec owns binding **D4** (global anchor mandatory; Conformant-vs-Complete witness binding). The following downstream specs inherit D4 from this spec. **D4 is unchanged from v1.0 to v1.2** (the errata touch D4-adjacent lifecycle text only — N9-S-01, the tier-set authority, this appendix, and the v1.2 receipt/export surfaces of §3.1, §3.5 and §7.1 — not D4 itself), so an existing `@v1.0` D4 pin remains valid and re-validation is forced only by a future amendment that changes D4. The current citation form is `binding D4 from eatp/09-tiered-audit-dispatcher.md@v1.7`; a spec republished later SHOULD re-pin, and a spec whose only dependency is the unchanged D4 MAY remain at an earlier pin until its next revision.

**The deferral above is available only to a consumer whose dependence on this spec is D4 alone, and that predicate is a fact about the consumer, not a fact this table can be trusted to establish.** A consumer that also depends on §3.4 seal semantics, on the §4.1 tier set or its sealing policies, or on any tier-specific retention or dispatch behaviour is **not** such a consumer and MUST re-validate rather than defer — the v1.1 erratum changed exactly those surfaces. A consumer MUST determine the predicate from its own citation sites and record the verdict in its own Pin register (`eatp/00-suite-conformance.md` §3.4); the "Inherits" column below is a navigational summary maintained by this spec's editors and MUST NOT be read as the authoritative inventory of any consumer's dependence. **Corrected 2026-08-23 (v1.1.1):** the EATP-11 row previously listed only the `posture` tier, omitting the `recovery` (N3-A-04) and `safety` (N3-A-05) emissions whose seal semantics the v1.1 erratum changed; that omission granted a hold that should not have been granted. The PACT-04 and `interoperability/02` rows were incomplete in the same way, the PACT-05 pin cell was stale, and two consumers were missing from the table entirely. The "Pin" column records each consumer's pin as of this erratum. **Updated 2026-08-25 (v1.2):** every consumer re-pins `@v1.1.1` → `@v1.2` for the v1.2 erratum; none of them depends on §3.1's receipt disposition or §7.1's export contract, so all seven are suffix-only. **Updated 2026-08-25:** PACT-04 and `interoperability/02` corrected their tier names in their respective v1.1 errata and re-pinned to `@v1.1.1`; their rows and Pin cells below are updated accordingly. That update records consumers' pins and is not itself an amendment to this spec — no version identifier moves for it. **Updated 2026-12-23 (v1.3):** D4 is unchanged, but every consumer that issues Audit Anchors depends on §3.2, §4.3 or §4.4, so none is a D4-only consumer of this version and each MUST re-validate. **Updated 2026-12-23 (v1.4):** D4 is unchanged again. §3.2 and §7.1 changed, and each consumer's verdict is in its own Pin register, or in `eatp/00` §3.3. **Updated 2026-12-24 (v1.6):** D4 is amended in one respect, by N9-G-06, so the deferral above is not available for this version. Each consumer MUST re-validate and records its verdict in the same place. **Updated 2026-12-25 (v1.7):** D4 is unchanged. §3.2, §5.2 and §7.1 changed, so each consumer that issues or exports Audit Anchors MUST re-validate. The Pin column shows the state before that.

| Downstream spec                           | Inherits (navigational summary — NOT authoritative; see the paragraph above)                                                                                                                                                       | Pin (as of v1.7 amendment)                                                            |
| ----------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| EATP-00 Suite Conformance                 | N9-D-01 hoisted as N-suite-5 (dispatcher mediation); no tier-specific dependence                                                                                                                                                   | `@v1.7` (at its v1.2; N9-D-01 unchanged)                                    |
| EATP-10 Shamir Recovery                   | D4 (recovery ritual events dispatched to `recovery` tier; witness binding required at Complete); **N9-S-01** and **N9-D-02** (`unknown-tier`) per its v1.1 erratum                                                                 | `@v1.7` (re-validated at its v1.4)                           |
| EATP-12 Trust-Vault Key-Binding           | D4 (vault audit anchors dispatched to `recovery` tier; denial and dual-emit anchors to `safety` tier); **N9-S-01** ratifying the N12-AU-02a/b interlock; **N9-D-02**                                                               | `@v1.7` (re-validated at its v1.3)                           |
| EATP-11 PostureStore                      | D4 (posture transitions to `posture` tier; PostureEvidence anchored under D4); **`recovery`-tier emission (N3-A-04)** and **`safety`-tier emission (N3-A-05)**, both dependent on §3.4 seal semantics and §4.1 sealing policies    | `@v1.7` (re-validated at its v1.5 — **not** a D4-only consumer)                  |
| PACT-04 McpGovernanceEnforcer             | D4 (decision audit anchors); the **§4.1 tier set** — verdict anchors to `verify` (Auto-approved / Flagged / Held) and to `safety` (Blocked, FailAudited override, rate-limit escalation, envelope-less server, a hold for an unavailable engine or a transport failure), per its §3.3 N4-8a; results of actions held and then approved to `delegation` (N4-11) | `@v1.7` (re-validated at its v1.9) |
| PACT-05 ENVELOPE.md                       | D4 (envelope evaluation outcomes audited via this dispatcher; `force_install` override events to `safety`, install records to `delegation`)                                                                                        | `@v1.7` (re-validated at its v1.6)                                       |
| PACT-03 Knowledge Clearance               | D4; the **§4.1 tier set** — denials to `safety`, and the access decisions of N3P-B-07 to `delegation` or `verify` | `@v1.7` (its v1.0) |
| PACT-06 Governance Telemetry              | D4; a deployment-defined tier, `governance` (§4.1, N9-D-02); parameter changes to `delegation` | `@v1.7` (its v1.1) |
| PACT-07 Limits Schedule Binding           | D4; correspondence, drift and continuation records to `safety`, and reports to `delegation` | `@v1.7` (its v1.0) |
| MCP-02 Transports (`interoperability/02`) | D4 (global-anchor witness binding); the **§4.1 tier set** — transport-tagged verdict anchors to `verify` and `safety` (its §3.3)                                                                                                   | `@v1.7` (re-validated at its v1.3) |

D1 and D3 from `eatp/08-algorithm-identifier.md@v1.5` are also inherited transitively by each of these downstream specs through this spec's own use of those bindings. The transitivity is documented in EATP-08 Appendix A; it is not duplicated here, but downstream specs that cite D4 also inherit D1 and D3 by extension.

## 12. Appendix B — Compatibility shim for pre-spec deployments

An implementation from before this specification emits Audit Anchors by direct calls and has no `AuditDispatcher`. The migration path from pre-spec to Conformant-level deployment uses a compatibility shim:

1. **Wrap existing emission**: introduce an in-process `AuditDispatcher` whose `dispatch()` writes to the existing storage substrate, emits a single `default` tier (not in the reference set), and produces no global anchor. This is the **Compatible** level. Existing emission paths route through the shim; storage semantics are unchanged.
2. **Tier reclassification**: introduce the reference tier set (`safety`, `delegation`, `verify`, `posture`, `recovery`) for **new** anchors emitted post-shim. Existing anchors remain on the `default` tier; they are NOT re-tiered (re-tiering would change their hashes and break the chain).
3. **Global anchor introduction**: enable global-anchor production at the configured Δ. This promotes the deployment from **Compatible** to **Conformant**.
4. **Witness binding**: deploy the witness-binding mechanism and integrate it with the dispatcher. This promotes the deployment from **Conformant** to **Complete**.

Each step is independent. A deployment MAY remain at Compatible indefinitely; the Compatible level is not deprecated. A deployment MAY skip directly from pre-spec to Conformant if it is willing to re-anchor existing records under the new tier set; this is operationally heavy and is NOT RECOMMENDED for deployments with significant prior audit history.

The compatibility shim does NOT permit bypassing N9-D-01 (dispatcher mediation): once the shim is in place, all emission MUST flow through `dispatch()`. Direct writes to the underlying storage are non-conforming even at the Compatible level.

This appendix is informative, not normative; the migration order is recommended but not required.
