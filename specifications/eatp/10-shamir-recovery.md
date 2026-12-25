# EATP-10: Shamir 3-of-5 Recovery Ritual

**Status**: Published; v1.4 amendment (supersedes v1.3)
**Version**: 1.4
**Date**: 2026-12-23
**Supersedes**: v1.3 (2026-12-23), v1.2 (2026-08-25), v1.1.1 (2026-08-25), v1.1 (2026-06-15), v1.0 (2026-04-26)
**License**: CC BY 4.0
**Editor**: Terrene Foundation Standards Working Group

---

## 0. Conventions

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** in this document are to be interpreted as described in RFC 2119 and RFC 8174.

Conformance levels referenced by this spec follow `eatp/07-conformance.md@v0.11`: **Compatible-Legacy**, **Conformant**, **Complete**.

This specification defines a **ritual** layered on top of an external cryptographic specification. The cryptography itself is delegated upstream and is not redefined here. The boundary is drawn explicitly in §3.

## 0.1 Errata summary (v1.1)

This version is an erratum over v1.0. It corrects a conformance-vector expectation that is factually false against the reference SLIP-0039 library, adds one new normative rule (deterministic over-supply handling, N8-R-04), and strikes a phantom error-code reference. The cryptographic delegation boundary (§3) is untouched: this erratum corrects what EATP-10 _claims SLIP-0039 does_, it does not redefine SLIP-0039. Each entry below names the defect closed and the section that closes it.

| Erratum                           | Defect in v1.0                                                                                                                                                                                                                                                            | Resolution in v1.1                                                                                                                                                                                                                                       |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| E1 (V1 over-supply claim false)   | §11 V1 stated reconstruction "from any 4 or 5 of the 5 shards also succeeds (any subset of size ≥ k)." The reference library (`combine_mnemonics`) requires **exactly k** and rejects over-supply, so a conformant implementation cannot satisfy the published expectation. | §11 V1 corrected to **exactly k = 3** (the choice of which 3 is free); over-supply is routed to N8-R-04.                                                                                                                               |
| E2 (no deterministic over-supply) | EATP-10 specified the under-supply case (V2 → `insufficient-shards`) but was silent on over-supply, leaving "present 4 of 5" undefined where the wrapper rejects it.                                                                                                      | §6.3 adds **N8-R-04**: an over-supplied set MUST be **rejected** with **`too-many-shards`** (single suite-wide disposition; no trim); §11 adds producer-side vector **V9**.                                                           |
| E3 (`wrong-tier` phantom, paired) | §9.2 N8-A-01 said records dispatched to "the `info` tier" MUST be rejected with `wrong-tier`. EATP-09 defines neither an `info` tier nor a `wrong-tier` code (its only tier-recognition outcome is `unknown-tier`).                                                       | §9.2 N8-A-01 strikes the phantom reference, relocates the obligation to **targeting `tier="recovery"` at the call site**, and cites EATP-09 v1.1 (`unknown-tier`, N9-D-02; the seal-dispatch interlock N9-S-01). |

This erratum and the coupled EATP-09 v1.1 erratum must be applied together, because E3 cites EATP-09 `@v1.1`. Per §14 cross-spec citation versioning, it amends no owned binding (**D6** is untouched) and does **not** amend the SLIP-0039 delegation (§3); it forces only the paired EATP-09 v1.1 erratum and an EATP-12 citation refresh (`@v1.0` → `@v1.1`).

### 0.1.1 Errata summary (v1.1.1 — clarification)

This is a PATCH erratum over v1.1. It re-pins this spec's `eatp/08-algorithm-identifier.md` citation from `@v1.0` to `@v1.1.1` and performs the re-validation that pin was held open for. It **originates no requirement, changes no conformance vector, and adds no runtime obligation** an implementation did not already carry through the suite-level N-suite-3 claim; it sharpens a reading of §9.5 that a verifier could act on incorrectly, and corrects a factually false statement in §14. The SLIP-0039 delegation boundary (§3) and **D6** are untouched.

| Erratum                                | Defect in v1.1 | Resolution in v1.1.1 |
| -------------------------------------- | -------------- | -------------------- |
| E4 (D2d parent path unstated)          | §9.5's *"There is no implicit-v1 path for recovery records emitted by conforming implementations; recovery is a new primitive in the suite"* is true of **emission** and reads as though the D2 legacy corpus does not touch this spec at all. It does, on the **parent** side. `eatp/08` §4.5 names `RecoveryRitualRecord`s among the record types for which pre-registry records *"can be chain heads and links"* — parents, not instances — and §9.1's `previous_anchor_hash` is exactly that link. A verifier following §9.5 as written applies D1 to a legacy parent without first resolving it under `eatp/08` §5.1, and has no disposition at all for the D2d pre-registry explicit form that `eatp/08` v1.1 added. | §9.5 keeps the emission claim, extends it to the D2d form as well as the no-field form, and adds the parent-side disposition: **D2a** for a no-field parent (v1 canonical form), **D2d** for each of its two encodings (nested-object → v2 canonical form, because the parent carries an explicit `alg_id` field of any value; unsigned-`algorithm`-metadata → v1 canonical form, because no `alg_id` field is on the wire — D1 §3.4 clause 2 in both cases), and `unsupported-algorithm` for an unregistered top-level-string token, which no witness rescues. No requirement originates here: D2a/b/c/d already bind every signed-record consumer in the suite (`eatp/08` §10 Appendix A; N-suite-3). |
| E5 (§14 pin statement factually false) | §14 states that *"this spec cites EATP-08 at v1.0, EATP-09 at v1.0, and EATP-11 at v1.0."* The EATP-09 and EATP-11 halves were already false before this erratum: the file pins `eatp/09-tiered-audit-dispatcher.md` and `eatp/11-posture-store.md` at their current versions throughout, re-pinned at this spec's own v1.1 erratum, and §14 never caught up. | §14 states each pin at the version the file actually carries, and its amendment-trigger list gains **D2d**. |

Per §14 cross-spec citation versioning this erratum amends no owned binding, and forces no downstream re-citation beyond the version suffix. It also re-pins `eatp/07-conformance.md` `@v0.2` → `@v0.3`: that draft's v0.3 change is additive (a Level-2 dispatcher-mediation bullet and two Level-3 VerificationBundle bullets) and this spec cites EATP-07 only for the conformance-level taxonomy (§0), which v0.3 leaves untouched — a suffix-only re-pin.

### 0.1.2 Amendment summary (v1.2 — upstream revision pin)

v1.2 is a **MINOR amendment**, not an erratum: it originates one new normative requirement, **N8-CRY-02** (§3.4). It changes no conformance vector, no ritual step, no error code, no audit surface, and does not touch **D6**.

| Change | Gap in v1.1.1 | Resolution in v1.2 |
| --- | --- | --- |
| **A1** (upstream revision unowned) | The suite delegates its one externally-owned cryptographic dependency to SLIP-0039 and **no spec stated which SLIP-0039 revision it implements**. The delegation described a circle rather than an owner: `eatp/08` §1's E3 scope note assigns SLIP-0039 versioning to *"EATP-10 (RecoveryRitualRecord) and EATP-12 (vault backup audit envelope, N12-CRY-PIN)"*; this spec's §3.2 said only that *"SLIP-0039 amendments will follow upstream; this spec inherits"*; `eatp/12` §1 delegates *"upstream to SLIP-0039 and to the ritual layer EATP-10"* and its N12-CRY-PIN pins **parameters within** a revision without selecting one. Meanwhile every **internal** citation in the suite carries a mandatory version pin. | New **§3.4** and **N8-CRY-02** name the implemented revision, state the evidence it is identified by, and place tracking ownership on this spec — making the assignment `eatp/08` E3 already records actually true. |

**Why this is not cosmetic.** `eatp/12` N12-CRY-PIN(a) pins the **extendable-backup flag** to `true`. That parameter does not exist in every SLIP-0039 revision — it was introduced by the amendment that made the shard-encryption salt conditional on it — so N12-CRY-PIN(a) is **unstatable** against a pre-extendable revision, and a shard produced under one revision is not reconstructible under the other even when every EATP-level parameter matches. A parameter pin presupposes a revision pin; the suite had the former without the latter.

Per §14, this amendment forces a version-suffix re-pin in every citing spec. It amends **no owned binding** — **D6** (N8-PO-01…04) is untouched, so the suite-level hoist at `eatp/00-suite-conformance.md` §2.6 (N-suite-7) is unchanged and re-pins suffix-only.

### 0.1.3 Amendment summary (v1.3 — evidence for a re-earned upgrade)

A **MINOR amendment**, because it amends **D6**: N8-PO-01 gains one exception, so that a recovery never raises a posture. N8-PO-02 to N8-PO-04 are untouched. The inputs of one conformance vector change, and another gains a case.

| Change | Gap in v1.2 | Resolution in v1.3 |
| --- | --- | --- |
| **A2** (V6 supplies no basis) | N8-PO-03 sends an upgrade after recovery through EATP-11's evidence flow. EATP-11 v1.2 rejects a raise made on evidence that does not state what ends it. Vector V6 supplied evidence alone, so its second half, where the same evidence is acceptable after seven days, could not pass. | V6 supplies an `EvidenceBasis`, on evidence gathered since the reconstruction. |
| **A3** (a recovery could raise an agent) | N8-PO-01 set every dimension to SUPERVISED whatever it was before. An agent held at `Pseudo-Agent`, the lowest posture, was therefore raised by the recovery. | A dimension that reads `Pseudo-Agent` stays there (**N8-PO-01**). V5 tests it. |

**What an existing deployment must do.** Leave a dimension at `Pseudo-Agent` where it reads so before the write. Send an `EvidenceBasis` with each upgrade after recovery that is made on evidence, once its PostureStore conforms to EATP-11 v1.2. The post-recovery downgrade itself is not a raise and needs none.

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). Citing specifications: EATP-00, EATP-09, EATP-11, EATP-12 and PACT-04. EATP-00, EATP-11 and EATP-12 cite D6 and re-validate against A3. **EATP-11 is affected in substance**, and its v1.2 carries the change (N3-EP-06). EATP-00 and EATP-12 take D6 by reference to this spec. EATP-09 and PACT-04 cite text that this amendment does not change, so a suffix-only re-pin is sufficient.

### 0.1.4 Amendment summary (v1.4 — no person's name in clear)

A **MINOR amendment**. It changes the signed bytes of a `RecoveryRitualRecord`, which becomes an Audit Anchor under `record_format` `"eatp-record-1"` (`eatp/02-trust-lineage-chain.md` v0.4 B-0 to B-7). **D6** and the SLIP-0039 delegation (§3) are untouched.

| Change | Gap in v1.3 | Resolution in v1.4 |
| --- | --- | --- |
| **A4** (people named in a signed record) | §9.1 put a name, a plain hash of contact details, and the identities of the operator and witnesses inside the signature. A signed record cannot be edited, and the `recovery` tier is sealed indefinitely, so a name written there could never be withheld or removed. A plain hash of an email address can be found by hashing likely addresses. | The record numbers the people and carries a salted commitment for each (**N8-A-03**, **N8-A-04**). What opens a commitment is kept outside the record (**N8-A-06** to **N8-A-08**). |
| **A5** (nothing said the witness must be another person) | A person who ran a ritual could be recorded as its witness. | The operator and each witness are different people (**N8-A-05**). |
| **A6** (the record had no fixed layout) | §9.1 gave an example and field notes. Members that other clauses need, such as the compromise flag and the override, had no place. | §9.1 lists every member and when it is present. §9.6 adds error codes and §11 adds vector **V10**, with its bytes. |

**What an existing deployment must do.** Before the first ritual under v1.4: set up a registry of people, name a disclosure custodian and a deputy, and provide a disclosure store that does not depend on the key being protected. Emit the layout of §9.1. Records signed under an earlier version are not changed and still verify (**N8-A-09**).

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). Citing specifications requiring re-validation: EATP-00, EATP-08, EATP-09, EATP-11, EATP-12 and PACT-04.

### 0.2 Pin register

Cross-spec citations in this document whose pinned version diverges from the cited spec's current
version, with the review that put each one there. Required by `eatp/00-suite-conformance.md` §3.4.
A pin equal to its target's current version needs no
row. **`Reviewed against` is the version actually read when reaching the verdict** — a hold expires
when the cited spec moves past it, so a hold is re-earned at each amendment, never inherited.

_No divergent pin: as of v1.1.1 every cross-spec citation in this document is current. The `eatp/08-algorithm-identifier.md` `@v1.0` hold recorded here on 2026-08-23 is **discharged** — see §0.1.1 E4. Its stated ground named §8.1; the obligation the re-validation actually found is at §9.5, on the parent side._

_`eatp/11-posture-store.md` re-pinned `@v1.1.1` → `@v1.2` and `eatp/07-conformance.md` `@v0.5` → `@v0.6` on 2026-12-23. **Reviewed against** v1.2 and v0.6. **Basis for `eatp/11`:** the post-recovery write and the cooling-off rule (N3-EP-06, N3-EP-07, V8, V9) are unchanged. An upgrade on evidence now needs an `EvidenceBasis`, which **affects vector V6**; §0.1.3 is the re-validation. **Basis for `eatp/07`:** it adds a pointer only._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.3` → `@v0.4` on 2026-12-23. **Reviewed against** v0.4, which fixes the signed layout of an Audit Anchor in Element 5 (B-0 to B-7) and closes its signed members to unlisted ones. **Basis:** Element 1, which a fresh Genesis Record follows (N8-R-03), is unchanged. Element 5 is **affected**: §9.1 is written to B-7, and N8-A-09 keeps earlier records on their old layout._

_`eatp/08-algorithm-identifier.md` re-pinned `@v1.1.1` → `@v1.2` on 2026-12-23. **Reviewed against** v1.2, which amends D1 (§3.4: an anchor carrying `record_format` is hashed as `eatp/02` B-7(b-bis) states) and exempts anchors already in a chain from re-signing (§7.3). **Basis:** D1 is **affected**: §9.5 says that a parent carrying `record_format` is hashed as B-7(b-bis) states. D2a to D2d and D3 are unchanged, and so are §1 (E3), which gives SLIP-0039 versioning to this spec, and the §3.3 registry row cited in §13._

_`eatp/09-tiered-audit-dispatcher.md` re-pinned `@v1.2` → `@v1.3` on 2026-12-23. **Reviewed against** v1.3, which adds the kept `DispatchReceipt` and the signed-tier check (§3.2), `prior_anchor_hash` on a purge (§4.3), profiles (§4.4), the Merkle construction (§5.2) and clauses 7 to 9 of N9-X-03. **Basis:** D4 (§9.3), the `recovery` tier and N9-S-01, on which N8-A-01 relies, are unchanged. The dispatcher now keeps a receipt for a record in substrate framing. The ritual asks nothing new of its operator for that._

_`eatp/11-posture-store.md` re-pinned `@v1.2` → `@v1.3` on 2026-12-23. **Reviewed against** v1.3, which gives the posture anchors a fixed layout (§6.5), makes `reason` a code (N3-T-01) and forbids new identifiers that contain `@` (N3-R-04). **Basis:** N3-EP-06, N3-E-08, the postures of §3.3 and N3-A-04a are unchanged. N3-EP-07 now also counts a vault restore; the ritual case is unchanged. V8 and V9 of that spec now also state the content of their anchors. V6 here names the subtype `posture_transition_rejected` to match V9._

_`eatp/07-conformance.md` re-pinned `@v0.6` → `@v0.7` on 2026-12-23. **Reviewed against** v0.7, which excludes an Audit Anchor already in a chain from automatic re-signing and names all nine clauses of N9-X-03. **Basis:** this spec cites it for the names of the conformance levels, which are unchanged._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.4` → `@v0.5` on 2026-12-23. **Reviewed against** v0.5, which bars an old-form anchor from a tier that has ever accepted its emitter's adoption anchor, says whose an earlier anchor is, has every adoption marker exported, and says which positions a verifier reports as `position-unproven` (B-0b). **Basis:** Element 1 (N8-R-03) and the layout of B-7, to which §9.1 is written, are unchanged. A ritual record from before adoption stays valid under N8-A-09; a verifier may now report its position as `position-unproven`._

_`eatp/09-tiered-audit-dispatcher.md` re-pinned `@v1.3` → `@v1.4` on 2026-12-23. **Reviewed against** v1.4, which fixes the signed form of a `DispatchReceipt` (N9-D-06), refuses a second dispatch of the same signed anchor where it carries `record_format` (N9-D-07), allows a `null` range on `tier_compacted` and `tier_purged` (§4.4), and extends N9-X-01 and N9-X-03 (keys, markers, purge receipts, head proofs, evidence lines and the end of an export). **Basis:** D4 (§9.3), the `recovery` tier and N9-S-01 are unchanged. The second anchor to `safety` (N8-A-02, N8-PO-04) carries its own `tier`, so its signed bytes differ and N9-D-07 does not refuse it._

_`eatp/07-conformance.md` re-pinned `@v0.7` → `@v0.8` on 2026-12-23. **Reviewed against** v0.8, which extends the Level-2 and Level-3 export bullets to match N9-X-03. **Basis:** this spec cites it for the names of the conformance levels, which are unchanged._

_`eatp/12-trust-vault-key-binding.md` re-pinned `@v1.2` → `@v1.3` on 2026-12-24. **Reviewed against** v1.3, which adds six denial subtypes (N12-AU-03), says what a denial names (§4.5.1), keeps the first refusal of each kind beside `vault_denial_summary` (N12-AU-01), and lets a bound of that summary's window be `null` (N12-AU-04). **Basis:** §9.1 cites N12-CB-04(a) for the commitment algorithm recorded with a backup. That clause is unchanged._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.5` → `@v0.6` on 2026-12-24. **Reviewed against** v0.6, which lists `pact/03`, `pact/06`, `pact/07` and the new versions of `eatp/09` and `pact/04` in the table after B-0, points to the new profiles, lets type `c` commit to another value where a profile says so, and amends B-0b for compacted runs and for emitters whose anchors one dispatcher key signs. **Basis:** Element 1 (N8-R-03) and the layout of B-7, to which §9.1 is written, are unchanged. Type `c` still covers what `recovery_ritual` commits to._

_`eatp/09-tiered-audit-dispatcher.md` re-pinned `@v1.4` → `@v1.5` on 2026-12-24. **Reviewed against** v1.5, which names under `delegation` in §4.1 the access decisions that `pact/03` N3P-B-07 sends there, and excepts them from `verify`. v1.5 also fixes the compacted block (N9-R-03), says what a replaced dispatcher key still proves (N9-G-05), and extends clauses 3 to 5 of N9-X-03. **Basis:** D4 (§9.3), the `recovery` tier and N9-S-01 are unchanged. `recovery` is not compactable. At Complete, clause 4 now asks for the witness proof of every global anchor that an export carries, which §9.3 does not restate. After a stolen dispatcher key, the position of a ritual record rests on the changeover anchor or a new receipt._

_`eatp/08-algorithm-identifier.md` re-pinned `@v1.2` → `@v1.3` on 2026-12-24. **Reviewed against** v1.3, which accepts an implicit-v1 record at the start of a chain that has since moved to `alg_id` (D2a, §4.1 condition 3), and says how "previously" is judged in D2b and D2d. **Basis:** D1, D2c and D3 are unchanged. This spec applies D2a, D2b and D2d by reference and restates none of their conditions, so a ritual record whose parent is a legacy record (§9.5) is now accepted where the old text, read literally, refused the parent. The rule that every record issued after adoption carries `alg_id` is unchanged._

_`eatp/07-conformance.md` re-pinned `@v0.8` → `@v0.9` on 2026-12-24. **Reviewed against** v0.9, which extends the Level-2 and Level-3 export bullets to match N9-X-03. **Basis:** this spec cites it for the names of the conformance levels, which are unchanged._

_`eatp/08-algorithm-identifier.md` re-pinned `@v1.3` → `@v1.4` on 2026-12-24. **Reviewed against** v1.4, which does not count a witness run by the Foundation for an adoption or first-v2 marker (D2c, §4.3). **Basis:** D1, D3 and the scope note of §1 (E3) are unchanged. §9.5 accepts a legacy parent only on a head date witnessed under §4.3 there, so a parent whose only marker comes from a Foundation witness is now refused. §9.5 takes that condition by reference and needs no edit._

_`eatp/09-tiered-audit-dispatcher.md` re-pinned `@v1.5` → `@v1.6` on 2026-12-24. **Reviewed against** v1.6, which does not count a witness run by the Foundation as the external witness, and has a Complete dispatcher say who runs each witness (N9-G-06). **Basis:** the `recovery` tier, N9-S-01 and N9-D-02 are unchanged. D4 is **changed** in which witness counts at Complete. §9.3 requires an external witness, names none and adds nothing to D4, so it stands._

_`eatp/11-posture-store.md` re-pinned `@v1.3` → `@v1.4` on 2026-12-24. **Reviewed against** v1.4, which refuses a person's posture history to others (N3-S-09), limits evidence about a person (N3-S-10) and treats a principal as a person until it is shown to be software (N3-S-11). **Basis:** §3.3, N3-E-08, V8, V9 and the members of §6.5 are unchanged. The downgrade of N8-PO-01 stands for a person, because N3-S-10 leaves a recovery as it is for software. N8-PO-03 sends a later upgrade through the evidence flow there, which **now** also needs a notice where the principal is a person or is not shown to be software. V6 is read with a principal shown to be software, as V9 there is._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.6` → `@v0.7` on 2026-12-25. **Reviewed against** v0.7, which says how an anchor's signature is made and written (B-7(i)) and what `lineage_hash` covers (B-7(j)), and closes the signed members of Genesis, Delegation, Constraint Envelope and Capability Attestation records that carry its new format marker (LR-1 to LR-7). **Basis:** the layout of B-7, to which §9.1 is written, is unchanged, and the signature of a ritual record now has one stated form. N8-R-03 is **affected** where it produces a fresh Genesis Record: that record starts a new chain, and the authority issues the live records below it again (LR-7). Where the ritual recovers the same key, nothing is issued again. N8-R-03 says neither, and does not conflict with either._

_`eatp/07-conformance.md` re-pinned `@v0.9` → `@v0.10` on 2026-12-25. **Reviewed against** v0.10, which names SIG-1 to SIG-5 of `eatp/08`, and B-7(j) and the format marker of `eatp/02`, at Levels 1 and 2. **Basis:** this spec cites it for the names of the conformance levels, which are unchanged._

_`eatp/08-algorithm-identifier.md` re-pinned `@v1.4` → `@v1.5` on 2026-12-25. **Reviewed against** v1.5, which says what an Ed25519 signature covers, how it is checked and how it is written (§3.5, SIG-1 to SIG-5), adds three error codes and vectors V10 to V12, and has D2a read the date of a Genesis Record from `created`. **Basis:** D1, D2b to D2d, D3 and the scope note of §1 (E3) are unchanged. §9.1 signs a ritual record under D1 and D3, and SIG-1 to SIG-3 now say how that signature is made and written. The new source for the date of a Genesis Record reaches §9.5 only where a legacy parent chains to one, by reference._

_`eatp/09-tiered-audit-dispatcher.md` re-pinned `@v1.6` → `@v1.7` on 2026-12-25. **Reviewed against** v1.7, which applies the signature rules of `eatp/08` §3.5 to receipts and global anchors (§3.2, §5.2), lets an export carry the lineage object (N9-X-01) and adds V13. **Basis:** the `recovery` tier, N9-S-01, N9-D-02, D4 and clauses 1 to 9 of N9-X-03 are unchanged._

_`eatp/11-posture-store.md` re-pinned `@v1.4` → `@v1.5` on 2026-12-25. **Reviewed against** v1.5, which has N3-A-02 take the lineage hash of an anchor that carries `record_format` from `eatp/02` B-7(j). **Basis:** §3.3, N3-E-08, V8, V9 and the members of §6.5 are unchanged. The lineage hash of the downgrade anchor follows `eatp/02` B-7(j), and no clause here computes it._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.7` → `@v0.8` on 2026-12-25. **Reviewed against** v0.8, which fixes the form in which a party proves that it holds a key (KP-1 to KP-6), has a delegator obtain that proof before it names a new key in a marked delegation (KP-5), lets `delegate_key` name the key of an agent that signs only such proofs, and says who may issue a Capability Attestation for an agent (LR-7, *Who may attest*). **Basis:** Element 1 and the layout of B-7 are unchanged. N8-R-03 is **affected** where it produces a fresh Genesis Record, because the marked delegations below it are issued again (LR-7) and KP-5 now governs the proof of the keys they name. Where the authority has once accepted proof of the same key for the same delegate, it needs no new one, unless it has reason to believe that this key is lost or stolen. Attestations issued again come from a party above the agent (LR-7)._

_`eatp/07-conformance.md` re-pinned `@v0.10` → `@v0.11` on 2026-12-25. **Reviewed against** v0.11, which has Level 1 make and check possession proofs as `eatp/02` KP-1 to KP-5 state, and has Levels 1 and 2 apply *Who may attest* of its LR-7. **Basis:** this spec cites it for the names of the conformance levels, which are unchanged._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.8` → `@v0.9` on 2026-12-25. **Reviewed against** v0.9, which lists the profile of `caller_refusals` and the new versions of `eatp/06`, `pact/04` and `interoperability/02` in the table after B-0 and under *Profiles*. **Basis:** Element 1, LR-7, KP-5 and the layout of B-7 are unchanged._

## 1. Scope

EATP authority chains terminate at a Genesis Record (`eatp/02-trust-lineage-chain.md@v0.9` (Element 1, Genesis Record)). When the human authority that signed a Genesis Record loses access to its signing key, the chain has no in-protocol recovery path. The EATP Core Thesis (Hong, 2026b) names this as a known limitation: _"Compromised Genesis Authority. If the root human is compromised, the entire chain inherits that compromise."_ Without a specified recovery procedure, the only response is a fresh Genesis Record and the discontinuity of the audit chain.

This specification defines the **Shamir Recovery Ritual**: the human, organizational, and audit procedure by which an EATP authority's signing-key material is split into k-of-n shards at provisioning time, distributed to named shard-holders, reconstituted from any k shards when needed, and rotated as shard-holders change. The cryptographic construction is delegated to **SLIP-0039** (Trezor Foundation, "Shamir's Secret-Sharing for Mnemonic Codes"). This spec specifies the ritual that wraps SLIP-0039 with EATP-signed audit, posture interaction, and operational guidance.

This specification depends on `eatp/08-algorithm-identifier.md@v1.5` for ritual-record signing, `eatp/09-tiered-audit-dispatcher.md@v1.7` for ritual-record dispatch to the high-retention `recovery` tier, and `eatp/11-posture-store.md@v1.5` for post-recovery posture downgrade and the seven-day cooling-off interval.

### Out of scope

- The cryptographic specification of Shamir Secret Sharing itself. SLIP-0039 is the upstream normative reference. This spec MUST NOT redefine the bit-level construction, the wordlist, the integrity check, the group/threshold parameter semantics, or the master-secret reconstruction algorithm.
- Hardware-wallet device protocols. The spec uses SLIP-0039 specifically because it is hardware-wallet compatible (Trezor and other SLIP-0039-conformant devices), but mandating a specific device is excluded.
- Shard-holder identity verification at reconstruction (whether a holder is verified by passport, video call, or in-person meeting). This is deployment policy.
- Multi-group SLIP-0039 provisioning (Mode B). Mode B is **deferred to a future amendment** of this specification (see §4.3).

## 2. Motivation

A deployment needs an EATP-conformant recovery primitive. Three independent failures motivate this spec:

1. **Honest limitation in the thesis**. The EATP Core Thesis names compromised Genesis Authority as unaddressed. Without a recovery primitive, every deployment that suffers a key-loss event must restart its chain.
2. **Trust Vault expectation**. CARE deployments that store Trust Plane key material in a hardware-backed vault need a recovery procedure that does not require the original key to participate. Recovery is the use case where the original key is precisely what is missing.
3. **Audit-chain continuity**. A recovery without an audit record is an undocumented chain reset. EATP's whole accountability story collapses if recovery events are off-protocol.

The cryptographic construction for split-key recovery is a solved problem (Shamir, 1979; SLIP-0039). The unsolved problem at the EATP layer is the **organizational ritual** around it: who runs the ritual, when, with what witnesses, with what audit trail, with what posture consequences, and with what rotation flow as shard-holders change.

This spec fills the organizational gap. It does not invent cryptography.

## 3. Cryptographic delegation to SLIP-0039

### 3.1 What this spec normatively requires from SLIP-0039

A conformant implementation MUST use SLIP-0039 for:

- The cryptographic construction of shards from a master secret.
- The wordlist (1024 English words, three-letter prefix uniqueness).
- The MAC and integrity check inside each shard.
- The threshold parameter semantics (k-of-n reconstruction).
- The master-secret reconstruction algorithm.

> **N8-CRY-01 (no cryptographic deviation)**: Implementations conforming to this spec MUST NOT produce shards that deviate from SLIP-0039. Cryptographic correctness is delegated to SLIP-0039; this spec adds organizational, audit, and ritual layers only.

### 3.2 What is out of scope

- The bit-level encoding of shards. SLIP-0039 governs.
- The cryptographic security analysis of Shamir Secret Sharing. Out of scope; the upstream literature governs.
- Post-quantum migration of the secret-sharing primitive itself. SLIP-0039 amendments will follow upstream; this spec inherits. **(v1.2)** "Inherits" is not "tracks nobody": which revision is inherited, and who dispositions the next one, is stated normatively at **§3.4 (N8-CRY-02)**.
- Hardware-wallet device protocols. SLIP-0039 compatibility implies device interop is feasible; specifying it is out of scope.

### 3.3 What this spec adds on top of SLIP-0039

- **Threshold defaults and configurable range** (§4).
- **Paper-shard format** with normative properties (§5).
- **Ritual UX** for generation, verification, and reconstruction (§6).
- **Shard-holder rotation** procedure (§7).
- **Post-recovery semantics** including posture downgrade and a 7-day cooling-off interval (§8) — **this is D6**.
- **Audit integration** through the TieredAuditDispatcher's `recovery` tier (§9).
- **Social-graph exposure caveat** with non-normative mitigation guidance (§10).

The boundary is clean: SLIP-0039 produces shards; this spec produces an EATP-signed `RecoveryRitualRecord` that wraps the SLIP-0039 generation event with `alg_id`, commitments to the identities of the operator, the witnesses and the holders, evidence references, and audit-tier dispatch. A SLIP-0039 implementation alone does not satisfy this spec; a SLIP-0039 implementation plus the ritual procedure does.

### 3.4 Which SLIP-0039 revision, and who tracks it (v1.2)

Delegating a dependency is not the same as pinning it. §3.1 and §3.2 delegate the cryptography upstream and say amendments "will follow upstream; this spec inherits" — which names no revision and assigns the tracking to nobody. `eatp/08-algorithm-identifier.md@v1.5` §1 (E3) already assigns SLIP-0039 versioning to **this spec and EATP-12**, and `eatp/12-trust-vault-key-binding.md` §3.3 (N12-CRY-PIN) pins the **parameters emitted within** a revision without selecting the revision. This section closes that gap on this spec's side and makes the EATP-08 assignment true.

**SLIP-0039 carries no version number.** It is a living document maintained in `satoshilabs/slips` (`slip-0039.md`, "Shamir's Secret-Sharing for Mnemonic Codes", SatoshiLabs / Trezor); it is revised in place and identified by content and by the reference implementations that realize it, not by a `MAJOR.MINOR` label. A pin to SLIP-0039 must therefore name the **revision-distinguishing feature** and the **reference realization**, which is what N8-CRY-02 does.

> **N8-CRY-02 (upstream revision pin and tracking ownership)**: A conformant implementation MUST implement the SLIP-0039 revision that includes the **extendable-backup-flag** amendment — the revision in which the shard-encryption salt is conditional on an `extendable` bit carried in the share's identifier parameters. An implementation of a pre-extendable revision is **non-conforming**, at every conformance level, because it cannot express the `extendable = true` parameter that `eatp/12-trust-vault-key-binding.md` N12-CRY-PIN(a) requires a conformant binding to emit and record. The revision (or the version of the reference library realizing it) MUST be recorded wherever the deployment records its N12-CRY-PIN parameters, so a cross-SDK or cross-time reconstruction can distinguish a **parameter** mismatch from a **revision** mismatch. **This specification is the suite's owner for tracking SLIP-0039 revisions**: a future upstream amendment that changes shard construction, the wordlist, the MAC, the identifier parameters, or reconstruction is dispositioned by an amendment to this section, and EATP-12 inherits that disposition rather than making its own.

**Basis for the pin, and how to re-derive it.** The reference realization is the Python `shamir-mnemonic` library, which the package `kailash` on PyPI requires as `shamir-mnemonic>=0.3` (its optional extra `shamir`), read here at **0.3.0** (PyPI sdist `shamir_mnemonic-0.3.0.tar.gz`, published 2024-05-16). That release implements the extendable amendment: `shamir_mnemonic/cipher.py` derives the KDF salt through `_get_salt(identifier, extendable)`, branching on the flag, and `shamir_mnemonic/shamir.py` carries `extendable` through share generation. Because the flag changes the salt, it is **wire-affecting** — mixing an `extendable=True` share with an `extendable=False` share raises *"The identifier parameters don't match"*, the condition `eatp/12` §4.6 maps to `parameter-mismatch`. Checked 2026-12-24 against the published metadata of `kailash` 2.65.0 and the `shamir_mnemonic` 0.3.0 sources; a later reader should expect a newer library version and MUST confirm the extendable amendment is still present rather than assume this bound is a ceiling.

**What this does not do.** N8-CRY-02 does not redefine any SLIP-0039 construction, does not fork the upstream document, and does not freeze the suite at library version 0.3.0 — any revision containing the extendable amendment satisfies it. The §3.1 and §3.2 delegation boundary is unchanged; what changes is that the delegation now terminates at a named revision with a named owner instead of looping.

## 4. Threshold and group structure

### 4.1 Default threshold

> **N8-T-01 (default threshold)**: The default Shamir threshold for EATP recovery rituals is **3-of-5**. Implementations MUST present 3-of-5 as the default in any UI; users MUST consent to the threshold before shard generation.

Three of five strikes a defensible balance between resilience (any two shards may be lost or destroyed without preventing recovery) and the cost of compromise (three shards must be combined to exfiltrate the master secret). For most enterprise deployments, this is the right default.

### 4.2 Configurable threshold range

> **N8-T-02 (threshold range)**: Configurable thresholds MUST satisfy 2 ≤ k ≤ n ≤ 9. Implementations MAY restrict the range further but MUST NOT permit k = 1 (no resilience against any single compromise) or n = 1 (no sharding at all).

> **N8-T-03 (threshold ratio recommendation)**: Implementations SHOULD enforce k ≥ ⌈n/2⌉ + 1 as a strict-majority recommendation. A threshold below strict majority means a minority of holders can collude to recover; this is a deployment-policy choice but the default UX SHOULD discourage it.

The threshold is bound to the shard set at provisioning time. Changing the threshold post-provisioning requires regenerating the entire shard set, which is a rotation operation per §7.

### 4.3 Mode A (single-group) vs Mode B (multi-group)

SLIP-0039 supports two structural modes:

- **Mode A — single-group sharding**. All n shards are members of one group with threshold k. Reconstruction requires any k of the n shards. This is conceptually simpler and matches Trezor's default UX. Rotation of one shard requires regenerating all n shards (§7).
- **Mode B — multi-group sharding**. Shards are organized into groups, each group has its own internal threshold, and a group threshold operates across groups. With careful group design (one holder per group), Mode B permits regeneration of one holder's shard without invalidating any other holder's shard.

> **N8-M-01 (Mode A is normative)**: Conformant implementations MUST support Mode A as the default and MUST NOT require Mode B for any normative claim in this specification.

> **N8-M-02 (Mode B deferred)**: Mode B (multi-group sharding for granular rotation) is **deferred to a future amendment** of this specification. The deferral applies regardless of whether the underlying SLIP-0039 implementation supports multi-group provisioning. An implementation MAY expose multi-group provisioning to operators as an experimental feature, but MUST NOT claim conformance to this specification's rotation requirements (§7) on the basis of multi-group support alone. The future amendment that lifts the deferral MUST specify the group-structure mapping, the rotation procedure under multi-group, and the audit-record extensions; lifting the deferral is a breaking amendment to this spec.

The rationale for deferral: a partial Mode B specification would leave the group-structure mapping undefined, so two implementations both claiming Mode B support could be entirely incompatible. Specifying it correctly requires separate analysis.

## 5. Paper-shard format

The paper card is the canonical physical artefact for a shard. Because this spec is the ritual layer, paper format is normative; cryptographic encoding (the shard contents themselves) is delegated to SLIP-0039.

### 5.1 SLIP-0039 wordlist for interop

> **N8-P-01 (SLIP-0039 wordlist)**: Paper-shard format MUST encode shard contents in the SLIP-0039 wordlist (1024 English words, three-letter prefix uniqueness). This is the wordlist defined by SLIP-0039 and used by Trezor hardware wallets. Encoding shards in any other wordlist (including BIP-39) is non-conforming.

The interop benefit is concrete: shards generated under this ritual can be reconstructed using any SLIP-0039-conformant hardware wallet, software tool, or future EATP implementation. Wordlist drift would foreclose this.

### 5.2 Printed-card layout

The paper card MUST contain the following fields, in a layout legible to a holder unfamiliar with cryptography:

- **Title**: "Terrene EATP Recovery Shard".
- **Index and total**: "Shard m of n".
- **Threshold**: "(threshold: k)".
- **Group identifier**: a hex string identifying the SLIP-0039 group; for Mode A this is a single fixed identifier per ritual.
- **Generation timestamp**: ISO-8601 UTC.
- **Ritual ID**: an opaque identifier of the form `rrx-YYYY-MMDD-NNN` (no normative format beyond uniqueness within a deployment).
- **Shard words**: the SLIP-0039 word sequence for this shard. Word count is determined by SLIP-0039 (typically 20 or 33 words depending on master-secret length).
- **Verification word**: a single SLIP-0039 word derived deterministically from the shard's MAC, used during the read-back step (§6.1) to detect printer errors.
- **Holder name**: the human-readable identifier of the shard-holder.
- **Holder ack signature line**: a physical line for the holder to sign on receipt, indicating they have inspected the card and understand the social-graph disclosure (§10).
- **Operator signature line**: a physical line for the ritual operator to sign, attesting that the card was produced under this ritual.
- **Disclosure footer**: "DO NOT scan, photograph, or transmit electronically".

### 5.3 Machine-readable encodings forbidden

> **N8-P-02 (no machine-readable shard encoding)**: Paper-shard format MUST NOT include machine-readable encodings (QR codes, barcodes, OCR-targeted fonts, or any scannable encoding) of the shard words. This is deliberate: a stolen card with a QR code is a faster path to attack than a stolen card with words. The verification word MAY be machine-readable; the shard words MUST NOT be.

The threat model: a recovered card is a serious incident; a recovered card that an attacker can scan and feed directly into automation is worse. The seconds-to-hours that manual transcription requires is itself a defensive layer.

### 5.4 Physical durability

> **N8-P-03 (durable medium)**: Paper-shard cards SHOULD be printed on archival-quality medium. Recommended: acid-free paper, ≥ 60 g/m², with non-fading ink. Implementations MAY substitute equivalent durable media (engraved metal plates, laminated card stock) provided the substituted medium meets or exceeds paper's expected legibility lifetime under reasonable storage conditions.

Durability is RECOMMENDED, not REQUIRED, because operationally the right durability depends on the storage environment (climate-controlled vault vs home safe vs safe-deposit box). The spec sets a floor and allows operators to exceed it.

## 6. Ritual UX

The ritual is the human sequence that surrounds the cryptographic operations. It MUST be specified normatively because the security of the recovery primitive depends on procedural integrity, not just SLIP-0039 correctness.

### 6.1 Generation flow

The generation ritual produces (a) the SLIP-0039 shards and (b) an EATP-signed `RecoveryRitualRecord` of kind `generation`. The record is what makes the event auditable; the shards are what SLIP-0039 produces.

The required sequence:

1. **Authentication**. Operator authenticates as the authority holder. Authentication MUST satisfy the deployment's existing operator authentication policy.
2. **Threshold consent**. UI presents the threshold default (3-of-5) for explicit operator consent. Operator MAY override within the configurable range per N8-T-02 / N8-T-03.
3. **Shard-holder list**. UI lists shard-holders by name and role; operator confirms each holder's identity is correct.
4. **Backup attestation**. UI requires the operator to explicitly attest "I have offline backup of the operator's authority key independent of this ritual". This is a procedural cross-check; the spec does not mandate the form of the backup.

   **Before step 5: identity commitments**. The emitter makes the commitments of §9.1, completes every check that can refuse signing, and confirms that the disclosures are stored (N8-A-06).

5. **In-process generation**. SLIP-0039 generation runs in-process on the operator's trusted machine. The master secret and intermediate shard contents MUST NOT be transmitted over any network during generation.
6. **Card formatting**. Shards are formatted onto paper cards per §5.
7. **Operator initialing**. Operator initials each card in real time; the UI displays the verification word for each shard.
8. **Read-back**. Operator reads each card back into the UI shard-by-shard. The UI verifies the read-back against the generated shard contents and against the verification word. Discrepancies abort the ritual.
9. **Record signing**. Once read-back completes, the `RecoveryRitualRecord` (kind = `generation`) is signed under the deployment's current `alg_id` (per `eatp/08-algorithm-identifier.md@v1.5`) and dispatched to the `recovery` tier (per `eatp/09-tiered-audit-dispatcher.md@v1.7`).
10. **Distribution**. Cards are sealed in tamper-evident envelopes for distribution to holders. Operator records each holder's acknowledgement signature on receipt; this acknowledgement is captured separately from the audit record (paper trail).

> **N8-U-01 (read-back required)**: Step 8 (read-back) is REQUIRED. Skipping read-back is non-conforming. The read-back catches printer errors, smudges, and font-rendering problems that would silently corrupt a shard. A corrupted shard's failure mode is delayed (it surfaces only at reconstruction, perhaps years later), so detecting it at generation time is the only practical mitigation.

> **N8-U-02 (no shard transmission)**: Implementations MUST NOT transmit shard contents over any network during generation. Shards are produced in a local trusted process and printed locally. Network exposure of shard contents during generation is a non-conformance event of severity HIGH (see §9).

### 6.2 Shard distribution guidance

Distribution is partially out-of-band by necessity; the spec sets minimum requirements without mandating specific procedures.

> **N8-U-03 (tamper-evident transport)**: Cards distributed to holders MUST be transported in tamper-evident packaging. Operators SHOULD use a chain-of-custody log; this log is not part of the EATP audit record but SHOULD be retained per the deployment's operational policy.

> **N8-U-04 (no co-located storage)**: Operators SHOULD NOT distribute multiple shards to the same physical location, the same custodian, or the same legal entity. Co-located shards reduce the effective threshold against the co-location attacker.

### 6.3 Reconstruction flow

The reconstruction ritual produces a new active signing capability and a `RecoveryRitualRecord` of kind `reconstruction`. The pre-recovery key is presumed lost or compromised; the reconstruction does not require it to participate.

The required sequence:

1. **Recovery requester identification**. Operator identifies as the recovery requester. The deployment's existing recovery-requester verification policy applies; this spec does not mandate the form (passport, video call, in-person meeting).
2. **Outstanding holder list**. UI lists outstanding shard-holders from the disclosures of the latest valid `generation` record, each checked against its commitment (N8-A-04). Where that record predates v1.4, the UI lists them from the record. Where the disclosures cannot be reached, holders are identified from their cards.
3. **Shard collection**. Operator collects k shards from holders. Collection is out-of-band (in-person handoff, paper transport, sealed-envelope mail). The spec does not mandate a hard time bound on this step (per §11 open question 5; reasonable practice is < 7 days).
4. **Shard input**. UI accepts shard input one at a time, in any order.
5. **MAC verification (per shard)**. For each shard, the UI verifies the SLIP-0039 internal MAC. A failed MAC indicates either a transcription error or a forged shard; the UI reports which.
6. **Commitment verification (per shard)**. For each shard, the UI verifies the shard against the `shard_commitments` array recorded in the latest valid `RecoveryRitualRecord` for the authority. A shard with a valid SLIP-0039 MAC but no matching commitment is a foreign shard and MUST be rejected.

   **Before step 7: identity commitments**. The emitter makes the commitments of §9.1, completes every check that can refuse signing, and confirms that the disclosures are stored or, where they cannot be confirmed in two places, written to local copies (N8-A-06).

7. **Reconstruction**. Once k commitment-matching shards are collected, SLIP-0039 reconstruction runs in-process. The master secret is materialized only inside a trusted module (hardware security module, secure enclave, or equivalent local trusted process).
8. **No plaintext display**. The reconstructed master secret MUST NOT be displayed to the operator in plaintext. Reconstruction either re-establishes the authority's signing key inside a hardware module, or it is consumed directly by the next ritual step (e.g., a fresh Genesis Record signing operation).
9. **Record signing**. The `RecoveryRitualRecord` (kind = `reconstruction`) is signed and dispatched to the `recovery` tier. If the recovery was triggered by suspected compromise, the record is dual-emitted to the `safety` tier (per §9).
10. **Posture downgrade**. The principal's effective posture (per `eatp/11-posture-store.md@v1.5`) is downgraded to SUPERVISED across all five dimensions (a dimension that reads `Pseudo-Agent` stays there), and the 7-day cooling-off timer starts. This is **D6** and is specified normatively in §8.

> **N8-R-01 (commitment check)**: Reconstruction MUST verify each input shard against the `shard_commitments` recorded in the latest valid `RecoveryRitualRecord` for the authority. A shard not matching any commitment MUST be rejected with the error code `unknown-shard`. This protects against an attacker presenting a foreign-but-valid SLIP-0039 shard manufactured under a different ritual.

> **N8-R-04 (deterministic over-supply handling)**: The reference SLIP-0039 library requires **exactly k** shards and rejects over-supply (and mixed-identifier sets). A conformant reconstruction presented with **more than k** valid, commitment-matching shards MUST **reject** the over-supplied set with the error code **`too-many-shards`** (fail-closed; the operator re-submits exactly k). An implementation MUST NOT pass an over-supplied set straight to the wrapper and report the wrapper's raw rejection as a generic cryptographic error, and MUST NOT silently pick (deterministically or otherwise) k of the presented shards. `too-many-shards` is the symmetric partner of the existing `insufficient-shards` (V2). Reject is the single suite-wide disposition: it matches the reference library's native exactly-k behavior, removes cross-SDK interop ambiguity (two conformant SDKs given the same over-supplied set return the identical outcome), and is the loudest fail-closed posture for what is operator error or tampering. This mirrors EATP-12 N12-FT-02 (`@v1.1`), which makes the same reject-only choice on the vault surface, so the suite is uniform (`too-many-shards` end to end).

> **N8-R-02 (no plaintext display)**: The reconstructed master secret MUST NOT be returned to the operator's UI in plaintext. Implementations MUST expose only an opaque key handle or commit the key directly into a hardware module, secure enclave, or fresh signing operation. Returning the master secret in plaintext is non-conforming regardless of whether the operator immediately re-imports it elsewhere.

> **N8-R-03 (recovery-as-fresh-genesis)**: Implementations MAY structure reconstruction such that the recovered key signs a fresh Genesis Record as its first post-recovery operation. This is RECOMMENDED for deployments that treat recovery as a chain-restart event. Implementations MAY alternatively re-establish the recovered key as the active signing key for the existing chain; this is permitted because SLIP-0039 reconstructs the same master secret that was originally sharded.

## 7. Shard-holder rotation

Shard-holders change. Holders leave roles, become unreachable, are no longer trusted, or lose their card. The ritual MUST support replacement of one or more shard-holders without invalidating the entire authority chain.

### 7.1 Mode A rotation: full re-shard

Under Mode A (the only normative mode per N8-M-01), rotating a shard-holder requires regenerating the entire shard set from the same master secret. The procedure:

1. **Reconstruct first**. The principal first executes the reconstruction ritual (§6.3) to materialize the master secret in a trusted module. Reconstruction emits a `RecoveryRitualRecord` of kind `reconstruction`.
2. **Re-shard**. With the master secret available, the principal executes the generation ritual (§6.1) with the new shard-holder list. Re-shard emits a `RecoveryRitualRecord` of kind `generation` with a new `shard_commitments` array.
3. **Old shards invalidated**. The new `shard_commitments` array supersedes the previous one for reconstruction purposes. Old shards still satisfy SLIP-0039 cryptographic checks but MUST be rejected by the commitment check (N8-R-01).
4. **Old card retrieval**. Operator SHOULD physically retrieve and destroy old cards, but the spec does not require this; the commitment check is the cryptographic guarantee, not the physical retrieval.

> **N8-RT-01 (rotation = reconstruct + re-shard)**: Mode A rotation MUST be implemented as the sequence (reconstruction ritual, generation ritual). Both rituals MUST emit their respective `RecoveryRitualRecord`s. The two records together constitute the rotation event.

> **N8-RT-02 (rotation does not invalidate unrotated shards in same generation)**: Within a single generation ritual, all n shards are issued together and are valid together. "Rotation invalidates unrotated shards" is a Mode A consequence (the old generation is fully superseded), not a per-shard property. A future Mode B amendment (§4.3) MAY introduce per-shard rotation; this is one of the motivations for that future work.

### 7.2 Lost-shard response

A shard reported lost while reconstruction is not yet needed reduces the effective safety margin (effectively k of n becomes k of n−1 in the worst case). The recommended response is immediate Mode A rotation while the principal still controls the master secret.

> **N8-RT-03 (lost-shard rotation)**: Implementations SHOULD prompt for Mode A rotation when a holder reports a lost or destroyed shard. Operators MAY defer rotation if the safety margin remains acceptable for the deployment's threat model, but the spec's RECOMMENDED posture is to rotate.

### 7.3 Rotation audit

> **N8-RT-04 (rotation audit pair)**: Every Mode A rotation MUST emit two `RecoveryRitualRecord`s: one of kind `reconstruction` and one of kind `generation`, in that order. Both records MUST appear in the `recovery` tier (per §9). The reconstruction record references the previous `shard_commitments`; the generation record establishes the new `shard_commitments`. Verifiers reading the audit log MUST be able to reconstruct the rotation history by walking these record pairs in chain-order.

The rotation audit is what turns "the operator changed shard-holders" into a verifiable trust-chain event. Without it, a rotation looks identical to a recovery-from-compromise, which has different operational implications.

## 8. Post-recovery semantics — D6

This section specifies **D6** (post-recovery posture and cooling-off), which is owned by this spec and inherited by `eatp/11-posture-store.md@v1.5`.

A successfully reconstructed authority is structurally compromised in expectation. The recovery happened because the original key was lost, the original holder was incapacitated, or the original key was compromised. A successful reconstruction restores cryptographic capability but does not restore the operational trust that was disrupted by whatever made recovery necessary.

### 8.1 Forced SUPERVISED across all five dimensions

> **N8-PO-01 (post-recovery posture downgrade — D6 part 1)**: Immediately after a successful reconstruction (§6.3 step 10), the principal's effective posture (per `eatp/11-posture-store.md@v1.5` §3.3) MUST be set to **SUPERVISED** across all five constraint dimensions: **financial, operational, temporal, data access, communication**. This downgrade applies regardless of pre-recovery posture, with one exception. A dimension that reads `Pseudo-Agent` stays there, because SUPERVISED would raise it. The downgrade is not a recommendation; it is a normative consequence of reconstruction.

The five dimensions correspond to the EATP constraint envelope (Hong, 2026b). Forcing SUPERVISED on all five is broader than forcing it on a subset, because subsets create gaps that an attacker who induced the recovery can exploit.

The PostureStore write path that implements this downgrade is `set_posture(supervised)` tagged with `kind=post-recovery`, applied atomically across all five dimensions. The cross-spec conformance vector V8 in `eatp/11-posture-store.md@v1.5` tests this write path; this spec's V5 (§11) tests the same write path from the recovery-side. EATP-11 v1.1 N3-A-04a states the sealed-tier interlock that keeps this write path performable against an indefinitely-sealed `recovery` tier; its V8(b) exercises it, and this spec's V5 inherits that guarantee.

### 8.2 Seven-day cooling-off interval

> **N8-PO-02 (cooling-off interval — D6 part 2)**: A minimum **7-day cooling-off interval** MUST elapse between a successful reconstruction and any posture upgrade for the recovered principal. During the cooling-off interval, posture upgrade attempts MUST be rejected by the PostureStore with the error code `recovery-cooling-off-active`. The cooling-off interval is per-principal and is reset by every reconstruction event for that principal.

The 7-day window is chosen for three reasons:

- **Behavior observation**. Seven days is enough to observe the principal's behavior at SUPERVISED across realistic enterprise workflows (work-week cadence, weekly reporting cycles, weekend dormancy patterns).
- **Recovery-as-attack detection**. An attacker who induced the recovery to gain elevated posture has 7 days at SUPERVISED before any upgrade is even proposed; this gives detective controls (anomaly detection, drift monitors) a useful window to flag the pattern.
- **Consistency with EATP posture-evidence collection windows**. PostureStore evidence-collection assumes time-at-current-posture as a feature; 7 days is the minimum window over which evidence is statistically meaningful for an upgrade decision.

The cooling-off interval is a **floor**, not a ceiling. Deployments MAY require longer windows. Implementations MAY surface deployment-policy windows as additional configuration, provided they cannot reduce the floor below 7 days.

### 8.3 Re-earned upgrades follow the EATP-11 evidence flow

> **N8-PO-03 (re-earned upgrades — D6 part 3)**: After the cooling-off interval elapses, posture upgrades follow the normal evidence-based flow specified in `eatp/11-posture-store.md@v1.5`. The pre-recovery posture is **not** restored automatically. Each dimension is upgraded independently as evidence accumulates, per the PostureStore's per-dimension evidence model.

This is the operational consequence of D6: recovery does not "undo" itself with the passage of time. The principal must demonstrate trust under SUPERVISED before any dimension is upgraded, and the demonstration follows the same evidence path that any SUPERVISED principal walks. Recovery puts the principal back at the start of the trust-earning sequence with the cooling-off interval as the minimum starting time.

### 8.4 Override semantics (operator authorization)

In rare circumstances (a recovery executed for a verifiably non-compromise reason, such as a planned key-rotation drill or a hardware failure with no security implication), an operator MAY want to bypass the post-recovery downgrade. This is permitted only with explicit authorization recorded in the `RecoveryRitualRecord`.

> **N8-PO-04 (override audit)**: An operator MAY override the post-recovery posture downgrade only by supplying explicit override authorization in the `RecoveryRitualRecord`. The override MUST be dual-emitted to the `safety` tier in addition to the `recovery` tier (per §9). The override MUST NOT shorten the cooling-off interval; an override may restore pre-recovery posture immediately but the cooling-off interval still applies to subsequent upgrades.

The authorization is the `posture_override` member of §9.1.

The override is a deliberately narrow escape hatch. It exists because some recovery events are operationally benign and a deployment may legitimately accept the residual risk. It does not exist as a routine path; the audit trail makes the override visible to safety reviewers.

## 9. Audit integration

This section specifies how recovery events integrate with the TieredAuditDispatcher specified in `eatp/09-tiered-audit-dispatcher.md@v1.7`. It inherits **D4** (global anchor mandatory, witness binding by conformance level) from EATP-09.

### 9.1 RecoveryRitualRecord schema

A `RecoveryRitualRecord` is an Audit Anchor of subtype `recovery_ritual`, signed under the deployment's current `alg_id` per `binding D1, D3 from eatp/08-algorithm-identifier.md@v1.5`. It may use either framing of `eatp/02-trust-lineage-chain.md@v0.9` B-7. Its `event_payload` carries the common members of every anchor under `record_format` `"eatp-record-1"` (`eatp/02` B-7(c)), and the members below. This section is the profile of that subtype.

| Member | Type | Content |
| --- | --- | --- |
| `ritual_id` | string | An opaque identifier, unique within the deployment |
| `kind` | string | `generation` or `reconstruction`. Under Mode A a rotation is recorded as a pair of records (§7.3) |
| `authority_id` | string | The authority whose key is protected |
| `threshold` | object | `k` and `n`, integers |
| `shard_commitments` | array of hashes | One per shard, in shard order: the SHA-256 of the shard ciphertext. On a `reconstruction`, the commitments the shards were checked against |
| `people` | array of objects | One entry for each person who took part, in order of `person`. See below |
| `operator` | integer | The `person` number of the operator |
| `ritual_witnesses` | array of integers | The `person` numbers of those who watched the ritual, ascending. Empty, never absent, where there were none. They are not the anchor's own `witnesses`, which are parties that verify the record |
| `shard_holders` | array of integers | Length `n`. Entry *i* is the `person` number of the holder of shard *i*. A number that appears twice means one person holds two shards (N8-U-04) |
| `evidence` | array of objects | `type` and `ref`, naming the policy or runbook that authorized the ritual |

Three members are conditional, each present only in the case stated: `suspected_compromise` (boolean, on every `reconstruction`, N8-A-02), `posture_override` (object: `authorised_by`, a `person` number, and `justification`, a string; only where an operator overrides the downgrade, N8-PO-04) and `kek_commitment_alg` (string, only where the secret is a vault KEK, `eatp/12-trust-vault-key-binding.md@v1.3` N12-CB-04(a)). Any other member MUST be rejected.

`justification` MUST be a reference to a document held outside the record, in the form of `evidence.ref`, and MUST NOT be prose. A reference is written as `eatp/02`, *Profile conventions*, states. A sentence explaining an override can easily name someone, and no test finds every name. The deployment MUST keep that document for as long as the record.

Each entry of `people` has exactly four members, all always present:

| Member | Type | Content |
| --- | --- | --- |
| `person` | integer | Numbers run from 1 without gaps, in order of first appearance in `operator`, then `ritual_witnesses`, then `shard_holders`, then `posture_override.authorised_by`. A number has meaning only inside its own record |
| `person_id_sd` | commitment | To the person's identifier in the deployment's registry of people (N8-A-05) |
| `name_sd` | commitment | To the name by which the person can be identified |
| `contact_sd` | commitment or `null` | To the holder's contact details. Not `null` where the person is in `shard_holders`; `null` otherwise |

The one exception to these rules on `null` is in N8-A-08.

**Tier, severity and outcome.** The anchor goes to the `recovery` tier (N8-A-01). Where `suspected_compromise` is `true` (N8-A-02) or `posture_override` is present (N8-PO-04), a second anchor goes to the `safety` tier. The two differ only in `tier` and in the members that identify or place an anchor. `severity` and `verification_level` are `null`. `outcome` has exactly two members: `status`, which is `completed`, and `result`, which is the value of `kind`.

`previous_anchor_hash` chains the record to the previous anchor in the recovery tier (`binding D1 from eatp/08-algorithm-identifier.md@v1.5`). Where that parent is a legacy record, §9.5 states the resolution that precedes the hash.

> **N8-A-03 (no person is identified in clear)**: No signed member of a `RecoveryRitualRecord` may contain a person's name, email address, telephone number or other contact detail, or a hash of any of these other than a commitment under N8-A-04. This covers identifiers, `evidence` and any free text. An identifier MUST NOT be built from a name or contact detail. An emitter MUST refuse to sign, with `identity-in-clear`, a record that contains `name_hint` or `contact_hash`, a string in `operator`, `ritual_witnesses`, `shard_holders` or `posture_override.authorised_by`, or an `@` in any identifier. That test catches the common forms and not every name; the obligation covers all of them.
>
> There is one exception. A principal identifier that existed before the ritual and contains `@` MUST be reported with `identity-in-clear` and MUST NOT stop the ritual, whether it stands in `principal_ref`, `signer_delegate_id` or `authority_id`. Refusing it would leave its owner unable to back up or recover a key. The exception does not cover an identifier made for the ritual, or any member that names a person who took part.

> **N8-A-04 (how a commitment is made and opened)**: To make one:
>
> 1. Generate a salt. The salt is at least 128 bits from a secure random generator, encoded in unpadded base64url and never reused.
> 2. Form the array `[salt, claim, value]`, three strings. `claim` is the member's name without `_sd`: `person_id`, `name` or `contact`.
> 3. The disclosure is the unpadded base64url encoding of the JCS bytes of `[salt, claim, value]`. The commitment hashes its ASCII bytes under the record's `alg_id`.
>
> The digest is written in the suite's form, under `eatp-v1` `sha256:` and 64 lowercase hexadecimal digits. RFC 9901 §4.2.1 and §4.2.3 encode and hash in the same way, but write the digest in base64url.
>
> Both anchors of one dual-emitted ritual carry the same commitments. That is one set of commitments issued twice, not a salt used twice.
>
> To open one, a verifier is given the disclosure, the `person` number and the member. It MUST hash the disclosure exactly as received, without decoding and re-encoding it, and compare the result with the signed commitment at that place. It MUST then decode the disclosure and check that it is an array of three strings whose second is the expected claim. If any check fails, the disclosure MUST be rejected with `disclosure-mismatch` and its content MUST NOT be relied on. Two equal commitments in one record MUST be reported as `commitment-reused`.
>
> The salt MUST NOT appear in the record, or in any log, export or message that carries the record without the matching disclosure.

> **N8-A-05 (the operator and each witness are different people)**: The operator MUST NOT be a witness, and no witness may be counted twice. A holder MAY be a witness. The deployment MUST keep a registry of people that gives each natural person one identifier, never reassigns it, and does not build it from a name or contact detail. Before signing, the emitter MUST resolve every participant to that registry, MUST take the operator's identifier from the authentication of §6.1 step 1 or §6.3 step 1 and not from typed input, and MUST give one number to each identifier. It MUST refuse to sign, with `person-not-distinct`, where the operator is also a witness, a witness is repeated, or one identifier has two numbers.
>
> A verifier checks this at one of two strengths and MUST say which:
>
> - **asserted**, from the record alone: `operator` is not in `ritual_witnesses`, and `ritual_witnesses` has no duplicates. The signer has stated that these are different people.
> - **confirmed**, by opening `person_id_sd` for every entry of `people`: the identifiers all differ. No name is opened.
>
> A failure at either strength MUST be reported as `person-not-distinct`. Commitments that differ MUST NOT be taken as evidence that the people differ, because one person's commitments differ whenever the salts do. Confirmed means the registry identifiers differ. It does not prove that the registry lists each person once.

> **N8-A-06 (what is kept, where, and for how long)**: Disclosures MUST be held outside the signed record and outside the audit tiers, encrypted, with access limited to the disclosure custodian and those the custodian authorizes. The deployment MUST name a custodian role and a deputy, held by different people, and at least one of them MUST NOT be the operator of the ritual. Before signing, the emitter MUST confirm that every disclosure is stored in at least two separate places, and otherwise refuse with `disclosure-not-stored`. A reconstruction is treated differently, as stated below.
>
> **The store MUST remain readable when the key this ritual protects is lost.** The registry of people (N8-A-05) MUST be readable without that key and without the store. Disclosures MUST NOT be encrypted under that key, or be reachable only through a system that depends on it. They are needed to find the holders at exactly that moment.
>
> **When the checks run.** On a `generation`, every check that can refuse signing MUST finish before §6.1 step 5, so a refusal leaves no shards behind. On a reconstruction, every check that can refuse signing MUST finish before step 7. If, on a reconstruction, disclosures cannot be confirmed in two places for any reason, the emitter MUST write the new disclosures to two encrypted local copies, sign, and transfer them when the store can take them. It MUST NOT refuse to sign for that reason, even where the custodian or the deputy can be reached. Holders not identified by then are recorded under N8-A-08. The local copies MUST be encrypted under a key that does not depend on the one being recovered, and MUST be deleted once the transfer is confirmed.
>
> **Nothing in this section may leave a rebuilt key without a record.** From step 7 of a reconstruction, no failure to store, copy, transfer or check a disclosure may prevent the record from being signed and dispatched. If a local copy cannot be written, before or after step 7, the emitter MUST keep whatever copies it can, continue, and report `disclosure-not-stored` to the operator and, when reachable, the custodian. If none survives, N8-A-08 applies. An override whose authorizer is not resolved before step 7 is not recorded, and the downgrade of N8-PO-01 stands.
>
> Disclosures MUST be kept while the generation is current. After a later `generation` record supersedes it, they MUST be kept for a period the deployment sets and publishes, not less than 7 years, unless the law that applies requires earlier deletion. They MAY then be destroyed.

> **N8-A-07 (who may open them)**: Only the custodian may release a disclosure, and only for: running a reconstruction or rotation; confirming N8-A-05, for which only `person_id` disclosures may be released; a named audit, investigation or legal requirement; or a request by the person it concerns, for that person's own entry. The custodian MUST release only the entries and members the purpose needs. Except where the emitter is running the ritual, each release MUST be logged with the requester's identifier, the hash of the record, the entries and members released, the purpose and the date. The log is held with the disclosures and MUST NOT contain a name.
>
> An export MUST NOT include a disclosure unless one was released for that export. A verifier without a disclosure MUST report that person as `withheld`. This is not an error and MUST NOT change the result for the signature or the chain.

> **N8-A-08 (loss and removal)**: A lost or destroyed disclosure cannot be recreated. The record still verifies, and the shards still reconstruct the key, because neither uses a disclosure. What is lost is the proof of who that person was. The custodian MUST answer a request for it with `disclosure-unavailable`, and MUST NOT offer a new disclosure or a later statement as an opening of the commitment. Other evidence, such as a signed paper card, MAY be offered as what it is.
>
> Where the disclosures of a current generation are lost, the deployment MUST start a rotation (§7.1) while the holders can still be found. On a `reconstruction`, a holder whose identity the emitter cannot establish before step 7 has `null` in all three commitments. A verifier MUST report that person as `unidentified`, and MUST NOT report N8-A-05 as confirmed. `null` in `person_id_sd` or `name_sd` is not allowed for the operator, for a witness, for the authorizer of an override, or on a `generation`.
>
> To remove one person's details after N8-A-06 permits it, the deployment destroys every copy of that person's disclosures, backups included. The record is not touched.

> **N8-A-09 (records signed before v1.4)**: A record signed under an earlier version keeps its bytes and its layout, and verifies as it did then. It MUST NOT be rewritten, re-signed or masked in storage. A verifier MUST NOT infer the version from which members are present; the rule for a record without `record_format` is `eatp/02` B-0a. A tool that displays such a record SHOULD hide `name_hint`, `operator`, `witnesses` and `contact_hash` from a reader with no need for them. An export either contains the whole record or omits it. An export that omits one MUST say so, and does not satisfy N9-X-03 of `eatp/09-tiered-audit-dispatcher.md@v1.7` for that range.
>
> A later reconstruction may check shards against an earlier record. The digests are compared as values, whether or not they carry a `sha256:` prefix. The emitter takes the people from the earlier record, resolves them to the registry, and makes new commitments for the new record.

An example is vector V10 (§11).

### 9.2 Dispatch to the recovery tier

> **N8-A-01 (recovery tier dispatch)**: Every `RecoveryRitualRecord` MUST be dispatched to the `recovery` tier of the TieredAuditDispatcher per `eatp/09-tiered-audit-dispatcher.md@v1.7`. The recovery tier is configured for high-importance, long-retention, append-only, sealed storage; per EATP-09 N9-S-01 the indefinite seal blocks `rotate()`/compaction but **not** `dispatch()`, so recovery anchors remain dispatchable for the life of the seal. The correct-tier obligation is satisfied by **targeting `tier="recovery"` at the call site**; EATP-09 defines no `info` tier and no `wrong-tier` code, and a record presenting an unrecognized tier name is rejected by the dispatcher with **`unknown-tier`** (EATP-09 N9-D-02). A conformant ritual MUST NOT rely on a `wrong-tier` outcome.

The recovery tier's retention is intentionally indefinite. A recovery event from 2027 may be relevant to an investigation in 2037; the audit trail must preserve it.

### 9.3 Global anchor inheritance

Per **D4** (`binding D4 from eatp/09-tiered-audit-dispatcher.md@v1.7`), recovery records contribute to the global anchor at the dispatcher's configured interval. At Conformant level, the dispatcher's signature on the global anchor is sufficient. At Complete level, external witness binding is REQUIRED. This spec adds no further requirements on top of EATP-09's D4.

### 9.4 Dual-emit on suspected compromise

> **N8-A-02 (compromise dual-emit)**: A `RecoveryRitualRecord` of kind `reconstruction` flagged as `suspected_compromise=true` MUST be dual-emitted to both the `recovery` tier and the `safety` tier. The `safety` tier dispatch triggers the deployment's incident-response surface (pager, on-call, security operations) per the deployment's existing safety-tier policy. The dual emit is an in-protocol guarantee, not a deployment recommendation.

This is the ritual-level analogue of the override audit in §8.4: events that touch operational safety leave a trail in the safety tier, not just the recovery tier.

### 9.5 Inherited algorithm rules

Per **D1** (parent's-algorithm-and-canonical-form rule, `binding D1 from eatp/08-algorithm-identifier.md@v1.5`), the `previous_anchor_hash` field MUST be computed under the previous anchor's `alg_id` and canonical form. Per **D2a/b/c/d** (`binding D2a/b/c/d from eatp/08-algorithm-identifier.md@v1.5`), every `RecoveryRitualRecord` emitted post-adoption MUST carry `alg_id` as a top-level JSON string registry token (EATP-08 §3.1).

For a record in the layout of §9.1, two of these rules take the form `eatp/02` B-7 gives them. In substrate framing `alg_id` is carried as `event_payload.alg_id`. A parent that carries `record_format` is hashed as B-7(b-bis) states.

**No `RecoveryRitualRecord` is ever emitted in a legacy form.** The ritual is a new primitive in the suite: neither the implicit-v1 (no-field) form nor the D2d pre-registry explicit form is a conformant emission at any conformance level, and D2d confers no licence to emit one (EATP-08 §4.5).

**The legacy corpus reaches this spec on the parent side, not the emission side.** EATP-08 §4.5 names `RecoveryRitualRecord`s among the record types for which pre-registry-form records "can be chain heads and links": the `previous_anchor_hash` of §9.1 may reference an anchor already in the `recovery` tier that predates the registry. A verifier MUST resolve such a parent under EATP-08 §5.1 **before** applying D1 to the hash:

- a parent with **no** `alg_id` field is accepted as `eatp-v1` only under **D2a** (EATP-08 §4.1: chain head dated before the pinned `adoption_date` of §7.1, and that head date witnessed under §4.3), and its hash is computed under the **v1 canonical form**, with `alg_id` excluded (D1, §3.4 clause 2);
- a parent in a **D2d pre-registry explicit form** is accepted as `eatp-v1` only under EATP-08 §4.5, on the same dated-and-witnessed constraints, with no prior registry-form record in the principal-chain, and before the §7.2 sunset. Its canonical form follows D1 §3.4 clause 2 on the wire facts: the **nested-object** encoding carries an explicit `alg_id` field (any value), so the **v2** canonical form applies; the **unsigned-`algorithm`-metadata** encoding carries no `alg_id` field on the wire, so the **v1** canonical form applies;
- a parent whose `alg_id` is a top-level string that is not a registry token — including the deprecated literal `ed25519+sha256` — MUST be rejected with `unsupported-algorithm`, and a witness MUST NOT rescue it (EATP-08 §4.5 exhaustiveness note).

Every D2a or D2d acceptance MUST be logged for migration tracking (EATP-08 §4.1, §4.5). A canonical form misapplied to a legacy parent surfaces as `chain-ref-canonical-form-mismatch`, not as a signature failure.

### 9.6 Error codes for identities

These codes apply only to records carrying `record_format`.

| Code | Raised by | When |
| --- | --- | --- |
| `identity-in-clear` | Emitter, verifier | A signed member identifies a person in clear. For an existing principal identifier it is a report and does not refuse signing (N8-A-03) |
| `person-not-distinct` | Emitter, verifier | The operator is a witness, a witness is repeated, or one registry identifier has two numbers (N8-A-05) |
| `commitment-reused` | Emitter, verifier | Two commitments in one record are equal (N8-A-04) |
| `disclosure-not-stored` | Emitter | A disclosure is not confirmed in two separate places (N8-A-06). It refuses signing on a `generation`. On a reconstruction it is a report |
| `disclosure-mismatch` | Verifier | A disclosure does not match the commitment, the form or the claim (N8-A-04) |
| `disclosure-unavailable` | Custodian | The disclosure was lost or destroyed (N8-A-08) |

An emitter that raises a code MUST NOT sign, except where the table says it is a report. A verifier that raises one of the first three MUST report the record as non-conforming, except for an `@` in `principal_ref`, `signer_delegate_id` or `authority_id`, which it only reports, and the signature result separately. The record keeps its place in the chain.

## 10. Social-graph exposure caveat

A shard-holder, by virtue of holding a shard, learns that the principal runs Terrene Foundation EATP. This is a real privacy leak. It is documented here, with non-normative mitigation guidance, but it is not closed; closing it is not within the scope of an organizational ritual.

### 10.1 The leak

The set of named shard-holders for a principal is a subset of the principal's trusted network. An adversary who can enumerate shard-holders learns:

- That the principal runs EATP-conformant infrastructure.
- The identities of trusted insiders (the holders themselves).
- The threshold (and therefore the number of holders the adversary needs to compromise).

The leak is partial; it does not expose the master secret or the shards directly. But the leak is real and is structurally inherent to "humans hold shards on paper" — the only way to fully close it would be to use anonymous holders, which defeats the operational purpose (operators must locate holders to run a reconstruction).

### 10.2 Partial mitigations

The spec captures three partial mitigations. The first is normative (N8-A-03 to N8-A-08). The other two are operational guidance.

- **Commitments instead of names and contact details**. The `RecoveryRitualRecord` (§9.1) holds a salted commitment to each person's name, registry identifier and contact details. A leak of the audit record alone does not expose them. The disclosures that open them are held separately (N8-A-06).
- **Paper-card identification**. The paper card identifies the holder by name (so the operator can locate them) but identifies the principal only by `ritual_id`. A stolen paper card alone does not expose the principal's identity beyond the ritual ID; the linkage requires access to the audit record.
- **Holder disclosure**. Shard generation rituals SHOULD present a written disclosure to each holder describing the social-graph exposure they accept. Captured as the holder's acknowledgement signature on the paper card (§5.2) or equivalent.

### 10.3 Honest residual

> **N8-SG-01 (residual exposure documented)**: Implementations SHOULD document the social-graph exposure in their operator-facing recovery ritual UX. The spec's normative guarantee is that the audit record identifies people only by commitment and the paper card uses `ritual_id`; the spec does NOT guarantee that an adversary observing shard-holder communications, holder behavior, or operational metadata cannot infer the principal-uses-EATP fact. This residual exposure is structural and is acknowledged as a limitation.

This is consistent with the EATP Core Thesis's habit of naming honest limitations rather than disclaiming them. The Foundation publishes the limit; deployment-level mitigations are downstream of the spec.

## 11. Conformance vectors

A conformant implementation MUST pass all ten vectors at the **Conformant** level. Vectors V5 and V6 jointly test D6 and cross-reference the corresponding PostureStore vectors in `eatp/11-posture-store.md@v1.5`.

### V1 — generate-3of5

**Inputs**: A generation ritual invocation with no threshold parameters supplied.
**Expected**: The ritual proceeds with default threshold k=3, n=5. Five shards are emitted, each in SLIP-0039 wordlist format. A `RecoveryRitualRecord` of kind `generation` is emitted to the `recovery` tier with `shard_commitments` of length 5. Reconstruction from **exactly k = 3** of the 5 shards succeeds and recovers the original master secret, and the choice of _which_ 3 of the 5 is free (any 3-subset reconstructs the same master secret). Reconstruction MUST be attempted with **exactly k** shards: supplying **more than k** (4 or 5) is **over-supply** and is governed by N8-R-04 (§6.3) — the implementation MUST NOT assume over-supply "also succeeds." Supplying **fewer than k** is under-supply and fails per V2 (`insufficient-shards`).

### V2 — reconstruct-with-k-1

**Inputs**: A reconstruction ritual invocation supplied with k−1 = 2 valid shards from a (k=3, n=5) generation.
**Expected**: The reconstruction MUST fail. The failure SHOULD report `insufficient-shards` rather than a generic cryptographic error. No `RecoveryRitualRecord` of kind `reconstruction` is emitted (the ritual aborted before completion). The principal's posture is unchanged.

### V3 — reconstruct-with-wrong-shards

**Inputs**: A reconstruction ritual invocation supplied with k=3 shards, where one or more shards are SLIP-0039-valid but originate from a different ritual generation (different `shard_commitments` array).
**Expected**: The reconstruction MUST fail at the commitment check (N8-R-01). Specifically, each foreign shard MUST be rejected with the error code `unknown-shard`. Reconstruction does not proceed to the SLIP-0039 reconstruction step. No master secret is materialized. No `RecoveryRitualRecord` of kind `reconstruction` is emitted.

### V4 — shard-holder-rotation

**Inputs**: A (k=3, n=5) generation; one shard-holder is rotated via Mode A (reconstruct + re-shard with new holder list).
**Expected**: After rotation, two `RecoveryRitualRecord`s appear in the `recovery` tier in chain-order: first kind `reconstruction`, then kind `generation`. The new generation record's `shard_commitments` differs from the prior generation's `shard_commitments`. Reconstruction using the new shard set succeeds. Reconstruction attempt using the old shard set MUST fail at the commitment check, even though the old shards are still SLIP-0039-valid. The unrotated shards from the new generation reconstruct correctly together; this is trivially true within a single generation per N8-RT-02.

### V5 — post-recovery-supervised (D6 part 1)

**Inputs**: A successful reconstruction ritual completes for a principal that had AUTONOMOUS posture on all five dimensions immediately before reconstruction.
**Expected**: Immediately after reconstruction (within the atomic write window), the principal's posture is SUPERVISED on all five dimensions: financial, operational, temporal, data access, communication. The PostureStore reflects this state. The cross-spec conformance vector V8 in `eatp/11-posture-store.md@v1.5` (`post-recovery-write-path`) tests the same write from the PostureStore side. This spec's V5 and EATP-11's V8 MUST agree on the observable state. In a second run, `communication` is at `Pseudo-Agent` immediately before reconstruction. It is still at `Pseudo-Agent` afterwards, and the other four dimensions are SUPERVISED (N8-PO-01).

**Cross-reference**: `eatp/11-posture-store.md@v1.5 V8 (post-recovery-write-path)`.

### V6 — post-recovery-cooling-off (D6 part 2)

**Inputs**: A successful reconstruction ritual completes at time T. At time T + 6 days (less than 7 days), an operator attempts to upgrade the principal's posture on any dimension from SUPERVISED to a higher posture, supplying valid evidence gathered since the reconstruction, with an `EvidenceBasis` that satisfies `eatp/11-posture-store.md@v1.5` N3-E-08.
**Expected**: The upgrade attempt MUST be rejected with the error code `recovery-cooling-off-active`. The PostureStore MUST emit an audit anchor recording the rejected attempt, of subtype `posture_transition_rejected` (`eatp/11-posture-store.md@v1.5` §6.5). The principal's posture remains SUPERVISED. At time T + 7 days + ε, the same evidence MUST be acceptable for an upgrade decision (the cooling-off floor has elapsed) while its configuration is still registered and its `valid_until` has not been reached, subject to the PostureStore's normal evidence flow. The cross-spec conformance vector V9 in `eatp/11-posture-store.md@v1.5` (`recovery-cooling-off`) tests the same rejection from the PostureStore side.

**Cross-reference**: `eatp/11-posture-store.md@v1.5 V9 (recovery-cooling-off)`.

### V7 — recovery-audit-anchor

**Inputs**: A generation ritual followed by a reconstruction ritual, each emitting a `RecoveryRitualRecord`.
**Expected**: Both records appear in the `recovery` tier (per N8-A-01). Both records carry `alg_id` (per `binding D2b from eatp/08-algorithm-identifier.md@v1.5`). The reconstruction record's `previous_anchor_hash` is computed under the generation record's `alg_id` and canonical form (per `binding D1 from eatp/08-algorithm-identifier.md@v1.5`). Both records are included in the dispatcher's next global anchor (per `binding D4 from eatp/09-tiered-audit-dispatcher.md@v1.7`). Implementations claiming Complete-level conformance MUST additionally emit external witness binding for the global anchor.

### V8 — trezor-wordlist-roundtrip

**Inputs**: A generation ritual emits paper-formatted shards using SLIP-0039 wordlist encoding.
**Expected**: A SLIP-0039-conformant external tool (a Trezor hardware wallet, a SLIP-0039 reference implementation, or an independent SLIP-0039 software library) parses the shard words and reconstructs the master secret from any k of n shards. The reconstructed master secret MUST byte-equal the master secret originally generated. The round-trip is the operational guarantee that this spec's paper format is interoperable with the broader SLIP-0039 ecosystem (per N8-P-01).

### V9 — reconstruct-with-over-supply (erratum v1.1)

**Inputs**: A reconstruction ritual invocation against a (k=3, n=5) generation, supplied with (a) k+1 = 4 and (b) k+2 = 5 valid, commitment-matching shards.
**Expected**: Both sub-cases MUST be **rejected** with the error code **`too-many-shards`** (N8-R-04) — the single suite-wide disposition; there is no trim branch and over-supply MUST NOT be assumed to "just succeed." No `RecoveryRitualRecord` of kind `reconstruction` is emitted (the ritual aborted before completion). The implementation MUST NOT report the wrapper's raw rejection as a generic cryptographic error and MUST NOT silently pick k of the presented shards. This vector is symmetric with V2 (`reconstruct-with-k-1`), so under- and over-supply are both independently exercised, and it pairs with EATP-12 V5(g)/(h) on the vault surface.

### V10 — people-are-committed-not-named

**Inputs**: A (k=3, n=5) generation run by person 1, witnessed by person 2, with persons 3 to 7 as holders. The signed record, in native framing and before the signature is attached, is:

```json
{
  "alg_id": "eatp-v1",
  "type": "audit_anchor",
  "transaction_id": "txn-2027-02-01-00001",
  "lineage_hash": "sha256:3333333333333333333333333333333333333333333333333333333333333333",
  "outcome": {
    "status": "completed",
    "result": "generation"
  },
  "timestamp": "2027-02-01T09:00:00Z",
  "log_ref": "audit-log://example.org/2027/02/01/00001",
  "witnesses": [],
  "reasoning_trace_hash": null,
  "previous_anchor_hash": "sha256:4444444444444444444444444444444444444444444444444444444444444444",
  "signer_delegate_id": "delegate:example-signer-00",
  "event_payload": {
    "record_format": "eatp-record-1",
    "principal_ref": "genesis:example-00",
    "subtype": "recovery_ritual",
    "severity": null,
    "verification_level": null,
    "tier": "recovery",
    "ritual_id": "rrx-2027-0201-001",
    "kind": "generation",
    "authority_id": "org-example",
    "threshold": {
      "k": 3,
      "n": 5
    },
    "shard_commitments": [
      "sha256:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
      "sha256:bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb",
      "sha256:cccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccc",
      "sha256:dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd",
      "sha256:eeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeee"
    ],
    "people": [
      { "person": 1,
        "person_id_sd": "sha256:a4b9c1cdc098c0c1b0d1c06d6f5bfb58f894dd51aa6ff5b5983f18a30cc86e45",
        "name_sd": "sha256:5b23291e64c5e5a092a70bfced2b1a9b611db6d2e5dd2247cb59cec91f7dd767",
        "contact_sd": null },
      { "person": 2,
        "person_id_sd": "sha256:c1413de7ae312820b424c2cb789850a8d3e8336719183d1b221d2c23c86a1acd",
        "name_sd": "sha256:0adda1f56a312d43b0cd0365597fdb1215b79876fa5071d93e4bfddc7e25d763",
        "contact_sd": null },
      { "person": 3,
        "person_id_sd": "sha256:a1d8525d44e451489bd7cfd7073c3150228aeb758b35dde1bb00436b5753d941",
        "name_sd": "sha256:a3b3a8bda5c7303e95a6e70c940e53d56b54f308135b4eed6c85c3a00293863a",
        "contact_sd": "sha256:ab96b5a5cb15d4c670fe72fba65f3a315522e628283a8d558e9db51c16490148" },
      { "person": 4,
        "person_id_sd": "sha256:66b7f34dc654218e8387c1abc3623e500ad5343ecff938a14cdce070e0ddd58b",
        "name_sd": "sha256:cf38740ff0ba9c5051cbf2bd21184ee88325713985c9d9c7e354f70b2e204cab",
        "contact_sd": "sha256:805479706c5b0c5b9c343374241f3173f838e002f2d739d489ba7028e788ae25" },
      { "person": 5,
        "person_id_sd": "sha256:5c7807ba07350d19eb3acc913124b20b1fdcc408911770c9ade170694d5dd564",
        "name_sd": "sha256:5916b64c174695163382788c6658715c8c59cdbc1a584cafcf82762ec5c6d59d",
        "contact_sd": "sha256:2a70ffb8136a9a4c76a670f307b6edc59b2fe99399379f73ecdb4e6ce052c870" },
      { "person": 6,
        "person_id_sd": "sha256:207ae44a3ec4eb15bfe42401fdb58ef9cb8a3caf53096054784dab858e13e320",
        "name_sd": "sha256:4fa8df260e26329abe5d7ff97181f4ef23a4fb49e7fae5a54294ba662d1e6ae0",
        "contact_sd": "sha256:6c6130bf0637a08c52094af3b98618457d64e59e222b249fedb852c0623b5f94" },
      { "person": 7,
        "person_id_sd": "sha256:da7a1f0cf1f534f54ecf00909a28a980f45e48b9acfcb12f537d331b7bf2e775",
        "name_sd": "sha256:a7976f1c7a4f0fe0364305143ecc8e59b3a134229b7bfe4cc87afcb9f3020cdc",
        "contact_sd": "sha256:a092d669dca67768239214f1797801263f02d960ad9aedadd527f0cf763cc050" }
    ],
    "shard_holders": [3, 4, 5, 6, 7],
    "operator": 1,
    "ritual_witnesses": [2],
    "evidence": [
      {
        "type": "policy",
        "ref": "policy-recovery-01:v1"
      }
    ]
  }
}
```

The 19 disclosures are numbered in the order of `people`, and within each entry `person_id`, `name`, `contact`, skipping `null`. The salt of disclosure *j* is 16 bytes, each of value *j*. **These salts are for this vector only; a real salt is random.** The values for person *p* are `registry:example-0p`, `Example Person p` and `example contact p`, except that person 3 is `Exämple Person 3`, with `ä` as the single code point U+00E4. Each array is serialized without whitespace and with `ä` unescaped. Three of the 19 in full:

| *j* | Person | Claim | Value | Disclosure | Commitment |
| --- | --- | --- | --- | --- | --- |
| 1 | 1 | `person_id` | `registry:example-01` | `WyJBUUVCQVFFQkFRRUJBUUVCQVFFQkFRIiwicGVyc29uX2lkIiwicmVnaXN0cnk6ZXhhbXBsZS0wMSJd` | `sha256:a4b9c1cdc098c0c1b0d1c06d6f5bfb58f894dd51aa6ff5b5983f18a30cc86e45` |
| 3 | 2 | `person_id` | `registry:example-02` | `WyJBd01EQXdNREF3TURBd01EQXdNREF3IiwicGVyc29uX2lkIiwicmVnaXN0cnk6ZXhhbXBsZS0wMiJd` | `sha256:c1413de7ae312820b424c2cb789850a8d3e8336719183d1b221d2c23c86a1acd` |
| 6 | 3 | `name` | `Exämple Person 3` | `WyJCZ1lHQmdZR0JnWUdCZ1lHQmdZR0JnIiwibmFtZSIsIkV4w6RtcGxlIFBlcnNvbiAzIl0` | `sha256:a3b3a8bda5c7303e95a6e70c940e53d56b54f308135b4eed6c85c3a00293863a` |

**Expected**:

- (a) The JCS form of the record is **3087 bytes**, with SHA-256 `5850a09e2e086bf753113604757e948c0712a4ba308658570dcb6475ff931f08`, which is also the anchor's hash. All 19 commitments are reproduced.
- (b) With no disclosure supplied, the signature and chain verify, every person is reported as `withheld`, and N8-A-05 is reported as **asserted**.
- (c) With the seven `person_id` disclosures and no others, N8-A-05 is reported as **confirmed**. No name is revealed.
- (d) Disclosure 6 opens `name_sd` of person 3. Offered for person 4, or with any character changed, it is rejected with `disclosure-mismatch`.
- (e) Each of these is refused before signing: `operator` 1 with `ritual_witnesses` `[1]`, and `ritual_witnesses` `[2, 2]`, both with `person-not-distinct`; `operator` `"operator@example.org"`, with `identity-in-clear`; person 2 given person 1's `name_sd`, with `commitment-reused`; and, on this generation, one disclosure stored in only one place, with `disclosure-not-stored`.
- (f) A variant in which persons 1 and 2 are both committed to `registry:example-01`, with different salts, passes as **asserted** and fails with `person-not-distinct` when the `person_id` disclosures are opened.
- (g) After every copy of person 3's disclosures is destroyed, (a) and (b) are unchanged, any 3 of the 5 shards still reconstruct the key, and a request for person 3's name returns `disclosure-unavailable`.
- (h) A record signed under v1.2, with `name_hint`, `operator` and `witnesses` as strings, still verifies over its original bytes.
- (i) A reconstruction of this generation is run while the store, custodian and deputy are unreachable, and only the holders of shards 1 to 3 can be identified, from their cards. Checks finish before step 7. The record is signed, persons 6 and 7 have `null` in all three commitments and are reported as `unidentified`, and two encrypted local copies are transferred when service returns. If both local copies fail, the record is still signed and dispatched, and `disclosure-not-stored` is reported. A second run, in which only the store is down and the deputy answers, is signed in the same way.
- (j) The same reconstruction with an override authorized by someone not yet listed gives that person number 8, and `justification` `"override-memo-01:v1"`. A `justification` in prose is non-conforming (N8-A-03).
- (k) A reconstruction for an authority whose existing `principal_ref` is `delegate:ops@example.org` is signed, and `identity-in-clear` is reported. The same value in `operator` is refused.

## 12. Cross-references

- SLIP-0039 (Trezor Foundation, "Shamir's Secret-Sharing for Mnemonic Codes") — upstream cryptographic specification this spec layers a ritual upon. Cite the version current at draft time.
- [EATP Core Thesis](https://github.com/terrene-foundation/publications/blob/main/EATP-Core-Thesis.md) (Hong, 2026b) — names "Compromised Genesis Authority" as an honest limitation; this spec is the recovery primitive that addresses it.
- `eatp/02-trust-lineage-chain.md@v0.9` — Genesis Record specification (Element 1). Recovery rituals may produce a fresh Genesis Record per N8-R-03.
- `eatp/02-trust-lineage-chain.md@v0.9` — chain semantics inherited via `previous_anchor_hash`.
- `eatp/07-conformance.md@v0.11` — conformance level taxonomy.
- `eatp/08-algorithm-identifier.md@v1.5` — `binding D1, D2a/b/c/d, D3 from eatp/08-algorithm-identifier.md@v1.5`. RecoveryRitualRecord signing inherits algorithm-id versioning; D2d (§4.5) governs a pre-registry-form chained parent per §9.5.
- `eatp/09-tiered-audit-dispatcher.md@v1.7` — `binding D4 from eatp/09-tiered-audit-dispatcher.md@v1.7`. Recovery tier dispatch and global anchor inheritance.
- `eatp/11-posture-store.md@v1.5` — D6 inheritor. V5 of this spec cross-references EATP-11 V8 (`post-recovery-write-path`); V6 of this spec cross-references EATP-11 V9 (`recovery-cooling-off`).
- RFC 2119, RFC 8174 — normative keyword conventions.
- RFC 8785 — JSON Canonicalization Scheme (JCS), used for the `RecoveryRitualRecord` signed-payload canonical form per inherited D3.
- RFC 9901 — *Selective Disclosure for JSON Web Tokens*, November 2025. The commitments of N8-A-04 encode and hash as it does, and write the digest differently.
- Shamir, A. (1979). "How to share a secret." _Communications of the ACM_, 22(11): 612–613 — historical origin of the secret-sharing scheme that SLIP-0039 implements.

## 13. Migration and compatibility

There are no deployed Foundation-level Shamir rituals at the time of this spec's adoption. Backward-compatibility surfaces are minimal:

- **Existing key material**: deployments that have not yet sharded their authority keys MAY adopt the spec from a fresh generation ritual. No migration of existing shards is required.
- **External SLIP-0039 holders**: principals who already hold SLIP-0039 shards under custom schemes MAY continue to use them. The Foundation's spec adds the `RecoveryRitualRecord` wrapper but does not invalidate existing SLIP-0039 cryptography. A principal migrating from a custom scheme into this spec MUST execute a generation ritual under this spec to establish the audit anchor; the cryptographic shards MAY remain bit-identical.
- **Records signed before v1.4**: they keep their bytes, their layout and any names they contain (N8-A-09). They remain the source of holders and `shard_commitments` for a reconstruction until a new `generation` record supersedes them.
- **Hardware wallets**: Trezor and other SLIP-0039-compatible devices MAY hold or reconstruct shards generated under this spec. The spec deliberately uses SLIP-0039 for this interop (N8-P-01).

The forward-compatibility consideration: when EATP rotates the primary signature algorithm (e.g., to `eatp-v2.ml-dsa` per `eatp/08-algorithm-identifier.md@v1.5` §3.3), historical `RecoveryRitualRecord`s signed under earlier `alg_id`s remain verifiable via the parent's-algorithm-and-canonical-form rule (D1). SLIP-0039 itself is independent of EATP's algorithm rotation; a SLIP-0039 amendment to a post-quantum-secure construction would be inherited automatically once SLIP-0039 publishes it.

## 14. Security considerations

- **Compromised operator**. The generation ritual depends on the operator's machine being trusted. An operator running the ritual on a compromised machine exposes the master secret during step 5 of §6.1. This spec does not mitigate operator-machine compromise; deployments SHOULD use dedicated, network-isolated, attested hardware for the ritual.
- **Compromised holder set**. The threshold k is the number of holders that must collude (or be compromised in concert) to recover the master secret. A k-of-n scheme tolerates k−1 compromised holders. Deployments SHOULD distribute shards across organizational, geographic, and trust boundaries to limit collusion risk.
- **Lost holder set**. The deployment tolerates n−k lost shards. Above this threshold, the master secret is unrecoverable. Lost-shard rotation (§7.2) is the primary mitigation.
- **Foreign-shard injection**. An attacker presenting an SLIP-0039-valid shard from a different ritual is rejected at the commitment check (N8-R-01). This relies on the integrity of the `RecoveryRitualRecord` chain; if an attacker can rewrite the record chain, the commitment check is bypassed. The recovery tier's append-only sealed storage and the global anchor (D4) close this.
- **Timing of cooling-off**. The 7-day cooling-off interval is wall-clock time. An attacker who controls the local clock can attempt to fast-forward time. Implementations MUST source cooling-off-interval timestamps from the same trust-anchor that signs the `RecoveryRitualRecord`'s `timestamp` field; clock drift attacks at the verifier side fail because the cooling-off check uses the verifier's authoritative time, not the requesting client's.
- **Override abuse**. The override (§8.4) is auditable but not bounded by frequency. Deployments SHOULD monitor override rates as an indicator of policy drift.
- **Social-graph exposure**. Documented in §10. Residual.
- **Disclosure store (v1.4)**. All the names are now in one place. A stolen store, or a custodian who cooperates with the wrong person, exposes them, and a disclosure once released cannot be recalled. If every copy is lost, the proof of who took part is lost with it, and holders are harder to find in an emergency. A commitment proves what was written and not that it was true: an operator who registers one person twice passes every check here. Time, organization, policy reference and the number of people stay visible, and in a small organization that may be enough to guess. Where the same ceremony also produces an EATP-12 anchor, the shared `shard_commitments` join the two records, and that anchor lists the holders' registry identifiers in clear. An existing principal identifier that contains `@` is reported and stays in the record (N8-A-03). Paper cards still show names. Whether a commitment or a registry identifier is personal data depends on the law that applies.
- **Upstream revision mismatch (v1.2)**. SLIP-0039 is the one cryptographic dependency the suite does not own, and the extendable-backup flag is wire-affecting: a shard set produced under a pre-extendable revision does not reconstruct under a post-extendable one, and the failure surfaces as an identifier-parameter error rather than as anything naming a revision. **N8-CRY-02 (§3.4)** pins the revision and requires it to be recorded alongside the N12-CRY-PIN parameters so a revision mismatch is distinguishable from a parameter mismatch. Unrecorded, the two are indistinguishable at exactly the moment recovery is being attempted.
- **Cross-spec citation versioning**. Per `eatp/00-suite-conformance.md` §3, this spec cites EATP-08, EATP-09 and EATP-11 at the versions pinned in §0. Amendments to D1, D2a/b/c/d, D3 (in EATP-08), D4 (in EATP-09), or D6 (in this spec) MUST emit a follow-up amendment-issue listing every citing spec for re-validation. **(v1.2)** The same obligation attaches to **§3.4 / N8-CRY-02**: a change to the pinned upstream SLIP-0039 revision is dispositioned by amending §3.4 and emits the same follow-up amendment-issue, because EATP-12's parameter pin (N12-CRY-PIN) is stated relative to the revision this spec selects.

## 15. Appendix A — Cross-suite inheritance

The following relationships hold:

| Decision                                   | Owned by  | Inherited by this spec  | Citation                                                                  |
| ------------------------------------------ | --------- | ----------------------- | ------------------------------------------------------------------------- |
| D1 — parent's algorithm and canonical form | EATP-08  | Yes (§9.5)              | `binding D1 from eatp/08-algorithm-identifier.md@v1.5`                  |
| D2a/b/c/d — dated implicit-v1 and pre-registry explicit form, witnessed | EATP-08  | Yes (§9.5) | `binding D2a/b/c/d from eatp/08-algorithm-identifier.md@v1.5`          |
| D3 — `alg_id` first under JCS              | EATP-08  | Yes (§9.1)              | `binding D3 from eatp/08-algorithm-identifier.md@v1.5`                  |
| D4 — global anchor; witness by conformance | EATP-09  | Yes (§9.3)              | `binding D4 from eatp/09-tiered-audit-dispatcher.md@v1.7`                 |
| D6 — post-recovery posture + 7-day cooling | this spec | Owned (§8); cited by EATP-11 | this spec, §8 (cite as `binding D6 from eatp/10-shamir-recovery.md@v1.4`) |

**D6 is unchanged from v1.0 to v1.1** (the v1.1 erratum touches V1, N8-R-04, and the N8-A-01 `wrong-tier` strike only — not D6). The current citation form is `binding D6 from eatp/10-shamir-recovery.md@v1.4`. The "Pin" column records each consumer's pin as of v1.4. **v1.3 amends D6** (§0.1.3, A3), so a consumer that relies on N8-PO-01 re-validates against v1.3. v1.4 leaves D6 unchanged.

| Downstream spec      | Inherits | Pin (as of v1.4)                                                                                      |
| -------------------- | -------- | ------------------------------------------------------------------------------------------------------------- |
| EATP-11 PostureStore | D6       | `@v1.4` (re-pinned at its v1.3; D6 unchanged by v1.4) |
