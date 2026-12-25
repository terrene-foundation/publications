# EATP-11: PostureStore and PostureEvidence

**Status**: Published; v1.5 erratum (supersedes v1.4)
**Version**: 1.5
**Date**: 2026-12-25
**Supersedes**: v1.4 (2026-12-24), v1.3 (2026-12-23), v1.2 (2026-12-23), v1.1.1 (2026-08-25), v1.1 (2026-08-23), v1.0 (2026-04-26)
**License**: CC BY 4.0
**Editor**: Terrene Foundation Standards Working Group

---

## 0. Conventions

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** in this document are to be interpreted as described in RFC 2119 and RFC 8174.

Conformance levels referenced by this spec follow `eatp/07-conformance.md@v0.11`: **Compatible-Legacy**, **Conformant**, **Complete**.

This spec inherits the suite-level cross-cutting decisions D1, D2a/b/c/d, D3 from `eatp/08-algorithm-identifier.md@v1.5`, D4 from `eatp/09-tiered-audit-dispatcher.md@v1.7`, and D6 from `eatp/10-shamir-recovery.md@v1.4`. **This spec's dependence on EATP-09 is not D4 alone:** N3-A-04, N3-A-04a and N3-A-05 also depend on that spec's §3.4 seal semantics, its §4.1 tier set and sealing policies, and the sealed-tier dispatch-acceptance interlock **N9-S-01**, so an EATP-09 amendment touching those surfaces forces re-validation here even when D4 is unchanged. It owns D5 (effective-posture function and downgrade dominance). Citations are version-pinned per `eatp/00-suite-conformance.md` §3.

## 0.1 Errata summary (v1.1)

This version is an erratum over v1.0. It adds one new normative clause (the sealed-tier dispatch-acceptance interlock, N3-A-04a), widens N3-A-06's fail-closed rule to the `record_transition()` entry point it always covered by implication, and re-pins this spec's EATP-09 citations from `@v1.0` to `@v1.1.1`. It makes no breaking change to any deployment that was able to complete a post-recovery write under v1.0; the only configurations it invalidates are those in which that write could never complete. It does not amend **D5**, which this spec owns — downstream D5 citations inherit no substantive change and re-pin suffix-only. Each entry below names the defect closed and the section that closes it; the rationale is recorded inline so an implementer can see why each change exists, not merely that it exists.

| Erratum | Defect in v1.0 | Resolution in v1.1 |
| --- | --- | --- |
| E1 (post-recovery downgrade brick) | N3-A-04 requires a `recovery`-tier dispatch and N3-A-06 refuses to persist the posture write without it. EATP-09 §4.1 seals `recovery` **indefinitely**, and `eatp/09@v1.0` §3.4 — the pinned version — let a deployment restrict `dispatch()` against a sealed tier. Composed, a conformant deployment could make the mandatory D6 downgrade to SUPERVISED **permanently unperformable**, leaving a just-recovered principal at its pre-recovery autonomy level. | §6.2 adds **N3-A-04a**: the `recovery` tier MUST accept `dispatch()` for the life of its indefinite seal, and the EATP-09 §3.4 "further restricts" escape MUST NOT be exercised against it for the N3-A-04 emission — a consumer-side restatement of EATP-09 v1.1 **N9-S-01**. §8 adds vector **V8(b)**; §10.9 records the threat. Every EATP-09 citation re-pinned `@v1.0` → `@v1.1.1`. |
| E2 (same brick on the `safety` tier) | N3-A-05 routes every `EMERGENCY_DOWNGRADE` to the `safety` tier, which EATP-09 §4.1 classifies "sealed at rotation" and against which v1.0 §3.4 granted the same "further restricts" right. The suppression of a safety-relevant downgrade had no disposition anywhere in the spec. | The N3-A-04a **`safety`-tier extension** forbids the escape on that path and, because the seal is transient, requires a seal-induced failure to surface as a **retryable operational incident** — never a silent drop, never a permanent inability to record an emergency downgrade. §8 adds **V10(b)**. Mirrors the `safety`-tier extension of `eatp/12` N12-AU-02a. |
| E3 (fail-closed scope) | N3-A-01 obliges **both** `set_posture()` and `record_transition()` to emit an anchor, but N3-A-06 named only `set_posture()` and N3-S-03 scoped atomicity to `set_posture()`. `record_transition()`'s dispatch-failure disposition was unstated — on the very path `EMERGENCY_DOWNGRADE` uses (V10). | §6.1 N3-A-06 extends fail-closed to `record_transition()`, and separates a **transient outage** (retryable) from a **seal-induced refusal** (a misconfiguration N3-A-04a forbids, which MUST be reported distinguishably) so a permanent brick cannot masquerade as an outage. |

Per §12 cross-spec amendment propagation, this erratum amends **audit-emission** text only. It does **not** amend **D5** (the effective-posture function, the fallback chain, or the total-order assumption), so it forces no D5 re-validation on PACT-04, PACT-05, `interoperability/02`, EATP-12 or `eatp/00`; those consumers re-pin `@v1.0` → `@v1.1` as a suffix-only hygiene bump. It follows the coupled `eatp/09` v1.1.1 erratum (which corrects the §11 Appendix A inventory whose omission granted this spec's `@v1.0` hold).

### 0.1.1 Errata summary (v1.1.1 — clarification)

This is a PATCH erratum over v1.1. It re-pins this spec's `eatp/08-algorithm-identifier.md` citation from `@v1.0` to `@v1.1.1` and performs the re-validation that pin was held open for. It **originates no requirement and changes no conformance vector**; it tightens a registry test that `eatp/08` v1.1 had already tightened upstream, and records a negative that the hold on this spec got wrong. **D5**, which this spec owns, is untouched, so downstream D5 citations re-pin suffix-only.

| Erratum                                            | Defect in v1.1 | Resolution in v1.1.1 |
| -------------------------------------------------- | -------------- | -------------------- |
| E4 (`hash_anchor` admits an undispatchable token)  | N3-E-03 requires `<alg_id>` to be *"a valid algorithm identifier **registered** in `eatp/08` §3.3"* — a test written against `eatp/08@v1.0`, whose registry carried a Status column with **no normative force** and one rule: an unregistered token is `unsupported-algorithm`. `eatp/08` v1.1 (its E4, registry hygiene) made three Status states normative for dispatch and gated §5.1 on them. "Registered" therefore now admits `eatp-v2`, a **Reserved-Unregistered** row that spec calls *"undispatchable"*, and `eatp-v1.1`, a **Reserved** row a verifier *"MUST emit `unsupported-algorithm`"* for. A `hash_anchor` naming either is unverifiable by construction, and **N3-E-04**, which MUSTs a recompute *"using the algorithm declared by the `<alg_id>` prefix"*, has no disposition for that case. | N3-E-03 requires an **Active** registry row and states the rejection for Reserved, Reserved-Unregistered and unregistered tokens. **N3-A-02** states the resolution that precedes D1 when the parent is a legacy record. No new requirement originates: `eatp/08` §5.1's Status gate already binds every verifier in the suite. |
| E5 (the recorded hold was wrong on its own ground) | The hold recorded against this spec asserted that *"the D2d acceptance path [is] unstated on the evidence-hash surface"*. Re-validation against `eatp/08@v1.1.1` finds that **D2d does not reach that surface at all**. D2d governs the wire `alg_id` **field** in exactly two encodings (`eatp/08` §4.5: a signed nested object, and unsigned `algorithm` metadata), and this spec's `hash_anchor` carries its algorithm as the `<alg_id>:` prefix of a signed top-level **string** — which `eatp/08` §5.1 step 2 matches against the registry and which, per the v1.1.1 E8 exhaustiveness note, no witness rescues. Stating a D2d acceptance path here would have re-opened the invariant that erratum was written to protect. The silence needed a stated negative, not a manufactured acceptance path. | N3-E-03 records the negative explicitly: the deprecated literal `ed25519+sha256` is `unsupported-algorithm` on this surface, and D2d does not reach a `hash_anchor` prefix. The hold is discharged as **wrong on its stated ground**, and the obligation the re-validation actually found (E4 above) is recorded in its place. |

Per §12 cross-spec amendment propagation this erratum amends the **evidence-hash** surface only. It does **not** amend **D5** (the effective-posture function, the fallback chain, or the total-order assumption), so PACT-04, PACT-05, `interoperability/02`, EATP-12 and `eatp/00` re-pin `@v1.1` → `@v1.1.1` as a suffix-only hygiene bump. It also re-pins `eatp/07-conformance.md` `@v0.2` → `@v0.3`: that draft's v0.3 change is additive and this spec cites EATP-07 only for the conformance-level taxonomy (§0), which v0.3 leaves untouched — suffix-only.

### 0.1.2 Errata summary (v1.2 — a raise ends with its evidence)

A MINOR amendment. **It changes behaviour, and an implementation built to v1.1.1 must change.** A higher posture lets an agent act with less human approval. Through v1.1.1 this specification recorded the evidence for a raise and never looked at it again, so the raise could outlast the check that justified it.

| Erratum | Defect in v1.1.1 | Resolution in v1.2 |
| --- | --- | --- |
| **E6** (the raise outlasts the evidence) | Nothing ended a raise made on evidence. It stayed until someone lowered it. | Such a raise carries an `EvidenceBasis` with an end date and the posture it falls to (**N3-E-08**). Every read applies the end (**N3-EP-08**). Keeping the posture takes fresh evidence (**N3-EP-09**). |
| **E7** (the raise passes to a system nobody checked) | Posture is stored against a principal's name, and the evidence did not say which model it was gathered on. A replaced model kept the raise. | The configuration is registered (**N3-S-08**). Registering a different one ends the raise, as does withdrawing the evidence. |
| **E8** (a reader could not see the end coming) | `effective_posture` returns a posture alone, so a cache could not know when to stop using it. | New operation `effective_posture_until`, and direct notice to subscribed readers (**N3-EP-11**). |
| **E9** (no record of the fall) | A posture that falls with nobody calling `set_posture()` would leave no trace. | One audit anchor for each fall (**N3-A-07**). The fall takes effect even where the anchor cannot be written at once. |
| **E10** (a recovery could raise an agent) | The write after a recovery set every dimension to `Supervised`, including one held at `Pseudo-Agent`. | Such a dimension stays at `Pseudo-Agent` (**N3-EP-06**, following `eatp/10` v1.3 N8-PO-01), and leaving it waits out the seven days (**N3-EP-07**). |
| **E11** (two codes for one refusal) | N3-EP-07 and V9 used `cooling-off-active`. The owning clause, `eatp/10` N8-PO-02, defines `recovery-cooling-off-active`. | The owner's code is used throughout. |

**What an existing deployment must do**

1. **On adopting v1.2:** set and publish a maximum evidence period, register the configuration of every principal that is raised on evidence, and send an `EvidenceBasis` with each such raise. A call that raises on evidence without one was accepted by v1.1.1 and is now rejected. A reader that caches postures MUST move to N3-EP-11.
2. **Before 21 June 2027:** renew, on fresh evidence, each raise that was made on evidence under an earlier version and is to be kept (N3-EP-10). That date is 180 days after publication on 2026-12-23. At `2027-06-21T00:00:00Z` every such raise that has not been renewed falls to `Supervised`, or to the posture held before it if that was lower.

A raise made on a person's own judgement, citing no evidence and with none required by policy, is not affected.

**How the new member is carried.** `TransitionResult` travels in the `outcome` of a signed Audit Anchor. Until the layout is fixed, `basis` is carried as one more member of `outcome.transition_result`, inside the signed bytes, and is left out altogether where a transition supplies none (**N3-T-02**). v1.3 fixes the layout of these anchors (§6.5). Anchors written before its adoption keep the layout they were signed under.

**Existing records still verify.** No record already signed is changed. `PostureEvidence` is unchanged, so every existing evidence hash still matches. A verifier that rebuilds an old record with an added `basis: null` would compute different bytes and wrongly reject it; N3-T-02 forbids that.

**Conformance vectors.** V13 is added at the **Conformant** level. The inputs of V7 now include a basis, V8 gains case (c), and V9 expects the code of `eatp/10`. The others are unchanged.

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). The formula of **D5** (§5.1), the order of the fallback chain and the total order of postures are unchanged, but the entries D5 reads can now fall without a write. Citing specifications requiring re-validation: EATP-00, EATP-09, EATP-10, EATP-12, `interoperability/02`, PACT-01, PACT-02, PACT-04 and PACT-05. **PACT-04 is affected in substance** (a cached envelope, and an action held when the evidence ends), and is amended to v1.6 with this version. **PACT-05 is affected in substance** (a posture floor checked only at install), and is amended to v1.3. **EATP-10 is affected in substance**: an upgrade after recovery, and its vector V6, now need an `EvidenceBasis`; it is amended to v1.3, which also amends D6 so that a recovery never raises a posture. PACT-02 is corrected to v1.0.1, to agree with PACT-04 on an action held when the evidence ends.

Also corrected: §7.8, §12 and §15 still told readers to cite this specification at `@v1.1`.

Origin: principle GP-02 of the Foundation's expert corpus, under which a grant that is conditional on a check of its holder must not outlast the check.

### 0.1.3 Amendment summary (v1.3 — the layout of posture anchors)

A MINOR amendment. It changes the signed bytes of every posture anchor. The rules on when a posture rises or falls are unchanged, and so is **D5**.

| Change | Gap in v1.2 | Resolution in v1.3 |
| --- | --- | --- |
| **E12** (no fixed layout) | Two implementations could sign different bytes for the same transition. | Each posture anchor carries `record_format` `"eatp-record-1"` and follows a profile that lists its members (**§6.5**; `eatp/02-trust-lineage-chain.md` v0.4 B-0 to B-7). Appendix E gives the expected bytes. |
| **E13** (free text inside a signature) | `reason` in a `TransitionResult` was free text. It could name a person and could never be removed. | `reason` is a code (**N3-T-01**, §6.5). An evaluator's free text stays in `PostureEvidence.reason`, which is not on the anchor. |
| **E14** (one anchor could not describe a recovery) | A recovery writes several entries, which may differ before and after. | The anchor lists every posture before and after, and names the anchor of the recovery, which may be a ritual or a vault restore (**N3-A-04**, **N3-EP-07**). |
| **E15** (an emergency could not always be recognised) | An emergency downgrade may be recorded as `DOWNGRADE` or `MAINTAIN`. | Both of its anchors carry `emergency` (**N3-A-05**). |
| **E16** (two records without a name) | N3-S-08 required an anchor for a registration and for a withdrawal, and named neither. | `posture_configuration_registered` and `posture_evidence_withdrawn` (**N3-S-08**). |
| **E17** (identifiers built from email addresses) | N3-R-04 recommended accepting email-style identifiers, which can name a person in every anchor. | Existing ones may be accepted. New ones MUST NOT be issued (**N3-R-04**). |

**What an existing deployment must do.** Emit the layout of §6.5 from the adoption date recorded under `eatp/02` B-0b. Map each reason for a transition to a code of §6.5. Keep a person's written reasons in a document outside the record and cite it by reference. Issue no new identifier that contains `@`.

**Existing records still verify.** An anchor without `record_format` keeps its layout and its free-text `reason`, and MUST NOT be rewritten. `PostureEvidence` is unchanged, so existing evidence hashes still match.

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). Citing specifications requiring re-validation: EATP-00, EATP-03, EATP-07, EATP-09, EATP-10, EATP-12, PACT-01, PACT-02, PACT-04, PACT-05 and `interoperability/02`.

### 0.1.4 Amendment summary (v1.4: a principal who is a person)

A MINOR amendment. It changes who may read a posture history, so an implementation built to v1.3 must change. The rules on when a posture rises or falls are unchanged for software, and so are **D5**, every hash and every signed byte.

| Change | Gap in v1.3 | Resolution in v1.4 |
| --- | --- | --- |
| **E18** (a person's history could be used to judge them) | A principal may be a person. `get_history` then returned that person's rises and falls in order, tied to a success rate and a count of anomalies. No clause said what the record was for, or refused another use. | The record has one purpose. The systems refuse a person's history to everyone but that person, and no setting lifts the refusal. An independent auditor may test a sample of transitions (**N3-S-09**). |
| **E19** (evidence about a person) | Nothing limited how evidence about a person was gathered, or who read it. A raise on evidence also needed the hash of a model, which a person does not have. | An evaluator may read it for one transition only. It is gathered openly, and the person can see it (**N3-S-10**). For a person, `config_ref` describes the work. |
| **E20** (which principals are people) | Nothing said how a deployment knows. | Every principal is treated as a person until it is shown to be software. No record carries a mark. The store has operations to supply the description and the notice, and a read of a history or of evidence names its caller (**N3-S-11**). Until the question is settled, a posture can still be lowered at once on a pattern (**N3-S-10**). |
| **E21** (keeping a person's records) | N3-R-03 asked for at least 1,000 records of anyone, and §10.5 sent an auditor to the whole history. | Neither applies to a person (**N3-S-10**, **N3-R-03**, §10.5). |

New vector V14, at the **Conformant** level. The expected results of the others are unchanged.

**What an existing deployment must do**

1. For each software principal, give the store the description behind its `config_ref`. Until then its history is refused, and so is a new raise on evidence. The posture it holds is not affected.
2. Add the operations of N3-S-11 to the store. Build the refusals of N3-S-09 into it and into every system that holds a copy of its records or the posture anchors. Test them.
3. For each person who holds a posture, stop every other use of the record, let them see it, and delete what N3-S-10 no longer allows to be kept.
4. Tell a person in writing before gathering evidence about them. Evidence gathered before adoption without such a notice supports no new raise. A raise already made on it runs to its end date.

**Existing records still verify.** No anchor, evidence hash or fixture changes.

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). Citing specifications requiring re-validation: EATP-00, EATP-02, EATP-03, EATP-07, EATP-09, EATP-10, EATP-12, PACT-01 to PACT-07 and `interoperability/02`. Two need more than a change of version, and are amended with this one. EATP-03 let a pattern of behaviour trigger a downgrade, which for a person N3-S-10 now limits (its v0.6). PACT-05 records the installer's posture on each install, and the installer may be a person (its v1.6, N7-FI-05).

Origin: principle GP-27 of the Foundation's expert corpus.

### 0.1.5 Errata summary (v1.5)

A MINOR erratum. No fixture, member or posture rule changes.

| Erratum | Defect in v1.4 | Resolution in v1.5 |
| --- | --- | --- |
| **E22** (two algorithms for one hash) | N3-A-02 computed the lineage hash under the algorithm of a parent record. `eatp/02` B-7(j), from its v0.7, defines the input of that hash and computes it under the anchor's own algorithm. | On an anchor that carries `record_format`, **N3-A-02** follows B-7(j). An earlier anchor keeps the rule it was issued under. |

**What an existing deployment must do.** Verifiers accept a lineage hash made as B-7(j) states; stores then compute it so on new anchors. The value on an anchor already issued does not change. Where every record and anchor uses `eatp-v1`, the algorithm was the same under both rules.

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). Citing specifications requiring re-validation: EATP-00, EATP-02, EATP-03, EATP-07, EATP-09, EATP-10, EATP-12, PACT-01 to PACT-07 and `interoperability/02`. **D5** is unchanged.

### 0.2 Pin register

Cross-spec citations in this document whose pinned version diverges from the cited spec's current
version, with the review that put each one there. Required by `eatp/00-suite-conformance.md` §3.4.
A pin equal to its target's current version needs no
row. **`Reviewed against` is the version actually read when reaching the verdict** — a hold expires
when the cited spec moves past it, so a hold is re-earned at each amendment, never inherited.

_No divergent pin: as of v1.1.1 every cross-spec citation in this document is current. The `eatp/08-algorithm-identifier.md` `@v1.0` hold recorded here on 2026-08-23 is **discharged**, and its stated ground was wrong — see §0.1.1 E5._

_`eatp/03-operations.md` re-pinned `@v0.3` → `@v0.4` and `eatp/07-conformance.md` `@v0.5` → `@v0.6` on 2026-12-23. **Reviewed against** v0.4 and v0.6. **Basis:** each adds only a pointer to N3-EP-08 of this specification. The AUDIT and VERIFY operations and the conformance levels, which are what this specification cites, are unchanged._

_`eatp/10-shamir-recovery.md` re-pinned `@v1.2` → `@v1.3` on 2026-12-23. **Reviewed against** v1.3, which gives its vector V6 an `EvidenceBasis` and amends D6: a dimension that reads `Pseudo-Agent` stays there after a recovery. **Basis:** this spec inherits D6 and is affected in substance. N3-EP-06 carries the change and V8(c) tests it; V6 now matches N3-E-08._

_`eatp/08-algorithm-identifier.md` re-pinned `@v1.1.1` → `@v1.2` on 2026-12-23. **Reviewed against** v1.2, which amends D1 (§3.4: an anchor carrying `record_format` is hashed as `eatp/02` B-7(b-bis) states) and exempts anchors already in a chain from re-signing (§7.3). **Basis:** D1 is applied here to the hash of evidence (N3-E-04, V7), which is not an Audit Anchor, so §3.4 as amended does not reach it. For the anchor itself (N3-A-02), §6.5 takes the layout and hash from B-7. The §3.3 registry and D2a to D2d are unchanged._

_`eatp/09-tiered-audit-dispatcher.md` re-pinned `@v1.2` → `@v1.3` on 2026-12-23. **Reviewed against** v1.3, which adds the kept `DispatchReceipt` and the signed-tier check (§3.2), `prior_anchor_hash` on a purge (§4.3), profiles (§4.4), the Merkle construction (§5.2) and clauses 7 to 9 of N9-X-03. **Basis:** N9-S-01, §3.4 and the tier set of §4.1, which N3-A-04, N3-A-04a and N3-A-05 rely on, are unchanged. D4 is unchanged. The new signed-tier check of §3.2 is met because each of the two anchors of a pair carries its own `tier` (§6.5)._

_`eatp/10-shamir-recovery.md` re-pinned `@v1.3` → `@v1.4` on 2026-12-23. **Reviewed against** v1.4, which makes the `RecoveryRitualRecord` an Audit Anchor whose people are carried as commitments (§9.1, N8-A-03 to N8-A-09). **Basis:** D6 (N8-PO-01, N8-PO-02) is unchanged, so N3-EP-06, N3-EP-07, V8 and V9 stand. `recovery_ritual_ref` (§6.5.1) is the hash of the `recovery_ritual` anchor that §9.1 of that spec now defines._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.3` → `@v0.4` on 2026-12-23. **Reviewed against** v0.4, which fixes the signed layout of an Audit Anchor in Element 5 (B-0 to B-7) and closes its signed members to unlisted ones. **Basis:** the five dimensions of Element 3 and the Delegation Record of Element 2 are unchanged. Element 5 is **affected**, and §6.5 is the re-validation._

_`eatp/03-operations.md` re-pinned `@v0.4` → `@v0.5` on 2026-12-23. **Reviewed against** v0.5, which adds profiles for three Audit Anchors under AUDIT and has a human override cite its justification by reference. **Basis:** VERIFY, which N3-A-03 binds, and Posture Transition Triggers, which §6.5.3 cites, are unchanged._

_`eatp/07-conformance.md` re-pinned `@v0.6` → `@v0.7` on 2026-12-23. **Reviewed against** v0.7, which excludes an Audit Anchor already in a chain from automatic re-signing and names all nine clauses of N9-X-03. **Basis:** this spec cites it for the names of the conformance levels, which are unchanged._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.4` → `@v0.5` on 2026-12-23. **Reviewed against** v0.5, which bars an old-form anchor from a tier that has ever accepted its emitter's adoption anchor, says whose an earlier anchor is, has every adoption marker exported, and says which positions a verifier reports as `position-unproven` (B-0b). **Basis:** Element 2, Element 3 and the layout and hash that §6.5 takes from B-7 are unchanged. The one adoption date §6.5 refers to is still that of B-0b._

_`eatp/09-tiered-audit-dispatcher.md` re-pinned `@v1.3` → `@v1.4` on 2026-12-23. **Reviewed against** v1.4, which fixes the signed form of a `DispatchReceipt` (N9-D-06), refuses a second dispatch of the same signed anchor where it carries `record_format` (N9-D-07), allows a `null` range on `tier_compacted` and `tier_purged` (§4.4), and extends N9-X-01 and N9-X-03 (keys, markers, purge receipts, head proofs, evidence lines and the end of an export). **Basis:** N9-S-01, §3.4 and the tier set of §4.1 are unchanged. The two anchors of a pair (§6.5) each carry their own `tier`, so their signed bytes differ and N9-D-07 does not refuse the second._

_`eatp/07-conformance.md` re-pinned `@v0.7` → `@v0.8` on 2026-12-23. **Reviewed against** v0.8, which extends the Level-2 and Level-3 export bullets to match N9-X-03. **Basis:** this spec cites it for the names of the conformance levels, which are unchanged._

_`eatp/12-trust-vault-key-binding.md` re-pinned `@v1.2` → `@v1.3` on 2026-12-24. **Reviewed against** v1.3, which adds six denial subtypes (N12-AU-03), says what a denial names (§4.5.1), keeps the first refusal of each kind beside `vault_denial_summary` (N12-AU-01), and lets a bound of that summary's window be `null` (N12-AU-04). **Basis:** N12-RT-05, which §6.5.1 cites, is unchanged, and so are the three restore anchors that `recovery_ritual_ref` may name. A refused restore materializes no KEK, so it causes no post-recovery write and needs no reference._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.5` → `@v0.6` on 2026-12-24. **Reviewed against** v0.6, which lists `pact/03`, `pact/06`, `pact/07` and the new versions of `eatp/09` and `pact/04` in the table after B-0, points to the new profiles, lets type `c` commit to another value where a profile says so, and amends B-0b for compacted runs and for emitters whose anchors one dispatcher key signs. **Basis:** Element 2, Element 3, the adoption date of B-0b, for an emitter that shares no key, and the layout and hash that §6.5 takes from B-7 are unchanged._

_`eatp/09-tiered-audit-dispatcher.md` re-pinned `@v1.4` → `@v1.5` on 2026-12-24. **Reviewed against** v1.5, which names under `delegation` in §4.1 the access decisions that `pact/03` N3P-B-07 sends there, and excepts them from `verify`. v1.5 also fixes the compacted block (N9-R-03), says what a replaced dispatcher key still proves (N9-G-05), and extends clauses 3 to 5 of N9-X-03. **Basis:** N9-S-01, §3.4 and the `posture`, `recovery` and `safety` tiers of §4.1 are unchanged. None of the three is compactable._

_`eatp/08-algorithm-identifier.md` re-pinned `@v1.2` → `@v1.3` on 2026-12-24. **Reviewed against** v1.3, which accepts an implicit-v1 record at the start of a chain that has since moved to `alg_id` (D2a, §4.1 condition 3), and says how "previously" is judged in D2b and D2d. **Basis:** D1, D2c and D3 are unchanged. This spec applies D2a, D2b and D2d by reference and restates none of their conditions, so N3-A-02 stands. A legacy parent is resolved as §5.1 of that spec states, and is now accepted although a later record carries `alg_id`. The hash of evidence (N3-E-04) is not affected._

_`eatp/07-conformance.md` re-pinned `@v0.8` → `@v0.9` on 2026-12-24. **Reviewed against** v0.9, which extends the Level-2 and Level-3 export bullets to match N9-X-03. **Basis:** this spec cites it for the names of the conformance levels, which are unchanged._

_`eatp/09-tiered-audit-dispatcher.md` re-pinned `@v1.5` → `@v1.6` on 2026-12-24. **Reviewed against** v1.6, which bars the Foundation from being the outside witness (N9-G-06). **Basis:** this spec inherits D4, and §10.2 relies on an external witness at Complete. Neither depended on who runs the witness. N9-S-01, §3.4 and the tier set of §4.1 are unchanged._

_`eatp/03-operations.md` re-pinned `@v0.5` → `@v0.6` on 2026-12-24. **Reviewed against** v0.6, which stops a pattern of behavior from lowering the posture of a principal known to be a person (*Posture Transition Triggers*). **Basis:** the four operations are unchanged. *Posture Transition Triggers*, which §6.5 cites for a downgrade on a breach, a failed verification or an anomaly, now carries the limit of N3-S-10. For a person the trigger is one act, and never a pattern._

_`eatp/08-algorithm-identifier.md` re-pinned `@v1.3` → `@v1.4` on 2026-12-24. **Reviewed against** v1.4, which does not count a witness run by the Foundation for an adoption or first-v2 marker (D2c, §4.3). **Basis:** D1 and D3, used by N3-A-02 and N3-E-03, are unchanged. N3-A-02 leaves the acceptance of a legacy parent to EATP-08 §5.1, so who may witness its marker is settled there._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.6` → `@v0.7` on 2026-12-25. **Reviewed against** v0.7, which says how an anchor's signature is made and written (B-7(i)) and what `lineage_hash` covers (B-7(j)), and closes the signed members of Genesis, Delegation, Constraint Envelope and Capability Attestation records that carry its new format marker (LR-1 to LR-7). **Basis:** N3-A-02 is **affected**, because it said how a lineage hash is computed and B-7(j) now defines it. The new N3-A-02 is the re-validation. Elements 2 and 3, the adoption date of B-0b and the layout that §6.5 takes from B-7 are unchanged._

_`eatp/07-conformance.md` re-pinned `@v0.9` → `@v0.10` on 2026-12-25. **Reviewed against** v0.10, which names SIG-1 to SIG-5 of `eatp/08`, and B-7(j) and the format marker of `eatp/02`, at Levels 1 and 2. **Basis:** this spec cites it for the names of the conformance levels, which are unchanged._

_`eatp/08-algorithm-identifier.md` re-pinned `@v1.4` → `@v1.5` on 2026-12-25. **Reviewed against** v1.5, which says what an Ed25519 signature covers, how it is checked and how it is written (§3.5, SIG-1 to SIG-5), adds three error codes and vectors V10 to V12, and has D2a read the date of a Genesis Record from `created`. **Basis:** D1 and D3, used by N3-A-02 and N3-E-03, are unchanged. So are the algorithm and the form that §5.1 resolves for a legacy parent; its new step 4 only adds the signature check of §3.5. SIG-1 to SIG-3 now say how a transition anchor is signed; no clause here said otherwise._

_`eatp/09-tiered-audit-dispatcher.md` re-pinned `@v1.6` → `@v1.7` on 2026-12-25. **Reviewed against** v1.7, which applies the signature rules of `eatp/08` §3.5 to receipts and global anchors (§3.2, §5.2), lets an export carry the lineage object (N9-X-01) and adds V13. **Basis:** D4, N9-S-01, §3.4 and the tier set of §4.1 are unchanged. The new checks concern signatures and exports, which this spec leaves to that one._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.7` → `@v0.8` on 2026-12-25. **Reviewed against** v0.8, which fixes the form in which a party proves that it holds a key (KP-1 to KP-6), has a delegator obtain that proof before it names a new key in a marked delegation (KP-5), lets `delegate_key` name the key of an agent that signs only such proofs, and says who may issue a Capability Attestation for an agent (LR-7, *Who may attest*). **Basis:** Elements 2 and 3, B-7(j), which N3-A-02 cites, and the layout that §6.5 follows are unchanged. A marked delegation that renames a principal and names its key needs a proof under the new name (KP-5). The lineage is carried forward as before._

_`eatp/07-conformance.md` re-pinned `@v0.10` → `@v0.11` on 2026-12-25. **Reviewed against** v0.11, which has Level 1 make and check possession proofs as `eatp/02` KP-1 to KP-5 state, and has Levels 1 and 2 apply *Who may attest* of its LR-7. **Basis:** this spec cites it for the names of the conformance levels, which are unchanged._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.8` → `@v0.9` on 2026-12-25. **Reviewed against** v0.9, which lists the profile of `caller_refusals` and the new versions of `eatp/06`, `pact/04` and `interoperability/02` in the table after B-0 and under *Profiles*. **Basis:** Elements 2 and 3, B-7(j) and the layout that §6.5 follows are unchanged._

## 1. Scope

EATP defines the five trust postures (Pseudo-Agent, Supervised, Shared Planning, Continuous Insight, Delegated) as a structural element of the verification gradient. The thesis specifies the postures, the upgrade-on-performance and instant-downgrade dynamics, and the human-on-the-loop relationship between operators and postured principals. It does not specify how postures are persisted, how per-dimension postures interact, how transitions are audited, or how an evaluator collects and signs the evidence on which an upgrade rests.

This specification fills those gaps. It defines:

1. The `PostureStore` interface (in Python, a `Protocol`) — the persistence contract for per-principal per-dimension trust posture.
2. The `PostureEvidence` schema — a typed, hashable, dispatcher-anchored artefact that records the observations behind a posture transition.
3. The `effective_posture` function (D5) — how a per-call posture is resolved across multiple constraint dimensions, with an explicit fallback chain that does not bypass downgrade dominance.
4. The audit-emission contract — how successful posture transitions and post-recovery write paths flow into the tiered audit dispatcher (EATP-09) and the recovery tier (EATP-10).
5. The ratification surface — explicit MUST/SHOULD/MAY for the seven kailash-py reference-implementation choices that would otherwise become de-facto normative through conformance fixtures.

This spec does **not** specify: the policy that decides whether evidence justifies an upgrade (deliberately left to organizations, within the limits of N3-S-10 where the principal is a person); the exact storage backend (SQLite, PostgreSQL, embedded KV, in-memory); or the wire format for transmitting `PostureEvidence` across services beyond the JCS canonical form for hashing.

### Out of scope

- Cryptographic specification of the algorithms used to hash evidence (delegated to `eatp/08-algorithm-identifier.md@v1.5`).
- Tiered retention semantics for posture transition records (delegated to `eatp/09-tiered-audit-dispatcher.md@v1.7`).
- The Shamir recovery flow that triggers post-recovery write paths (delegated to `eatp/10-shamir-recovery.md@v1.4`).
- McpGovernanceEnforcer's per-call posture lookup (delegated to PACT-04; this spec exposes the lookup surface).
- ENVELOPE.md's per-dimension posture preconditions (delegated to PACT-05; this spec exposes the value vocabulary).

### Relationship to EATP Core Thesis

EATP v2.2 introduces the five trust postures as the structural answer to the verification gradient: Auto-approved, Flagged, Held, Blocked are computed against a posture, and posture is what an organization chooses for a principal as the result of accumulated evidence about that principal's behavior. The thesis says clearly that postures upgrade on demonstrated performance and downgrade instantly when conditions change. The thesis does not say where the posture lives, how upgrades are authorized, or how the persistence layer reconciles concurrent writes from multiple evaluators.

This specification is the persistence-and-evaluation companion to that thesis chapter. It does not change the meaning of any posture. It does not introduce new postures. It does not redefine the verification gradient. It supplies the runtime substrate that makes the thesis's posture machinery deployable: a typed store, a typed evidence record, a function that resolves cross-dimension calls deterministically, and an audit-emission contract that records every transition into the tiered dispatcher so that post-incident review can reconstruct the chain of judgments that led from one posture to another.

### What "satisfiable by kailash-py" means

This spec is written so that the kailash-py reference implementation can conform with few breaking changes. That commitment shapes every normative paragraph below. Where this spec lifts an existing behavior to MUST, the lift is non-breaking. Where the spec adds a requirement (the `dimension` parameter, `delegation_record_id`, `hash_anchor`, audit emission), the new store-operation parameters are keyword-only with defaults. Where kailash-py made a choice that this spec does not lift to MUST (the seven items in §7), the spec explicitly says MAY so the kailash-py choice remains conformant without forcing alternative implementations to adopt it.

This three-way split (lift to MUST, add as non-breaking extension, explicitly mark MAY) is what allows the spec to be specified after the implementation without becoming a transcription of the implementation.

**v1.2 departs from this once, deliberately.** The `basis` parameter is keyword-only with a default, but a raise made on evidence without it is now rejected (N3-E-08). A caller that raises on evidence must change.

**v1.4 departs from it a second time.** `get_history` is refused for any principal that has not been shown to be software (N3-S-09, N3-S-11).

## 2. Motivation

EATP v2.2 (Hong, 2026b) treats posture as a property of a principal but does not say where that property lives, who writes it, or how it is read at decision time. Three independent failures motivate this specification:

1. **No persistence contract**. The reference implementation exposes a four-method `PostureStore` Protocol (`get_posture`, `set_posture`, `get_history`, `record_transition`). Unless a specification makes it a normative requirement, a second implementation could expose any shape it pleases. Cross-implementation parity then depends on accident.
2. **No per-dimension semantics**. The five constraint dimensions (Financial, Operational, Temporal, Data Access, Communication) are defined in EATP `02-trust-lineage-chain.md@v0.9` Element 3. Per-dimension posture is implied by the dimension-scoped delegation language but never stated. An organization that wants AUTONOMOUS posture on financial operations and SUPERVISED on data access has no normative surface to express it.
3. **No effective-posture function**. When an operation touches more than one dimension, the spec must say which posture governs. The intuition is "most restrictive wins". The trap is the fallback chain: an unset per-dimension entry can leak through to a permissive overall posture and silently bypass the most-restrictive intuition. Without a single formalized function, two implementations can produce different effective postures for the same inputs and both claim conformance. §10.1 describes the attack.

A reference implementation already exists. The `kailash/trust/posture/` package of kailash-py ships `TrustPosture`, `PostureTransition`, `PostureTransitionRequest`, `TransitionResult`, `PostureEvidence`, `PostureEvaluationResult`, the `PostureStore` Protocol, and a `SQLitePostureStore` backend with WAL journal mode and 0o600 permissions. That reference creates ratification pressure: choices that the impl made without a spec become de facto normative through conformance fixtures. This document addresses that pressure by enumerating exactly which kailash-py choices are MUST, SHOULD, or MAY (§7) so future implementations have a textual specification rather than an implementation to read.

The spec depends on D1, D3 from EATP-08 (for `hash_anchor`), D4 from EATP-09 (for audit emission), and inherits D6 from EATP-10 as part of its own conformance surface (the post-recovery write path is a runtime path through PostureStore even though the rule is owned by EATP-10).

## 3. The `PostureStore` trait

### 3.1 Interface

A conformant implementation MUST expose the following surface. Python is the reference language; implementations in other languages MUST expose the same operations under language-idiomatic names.

```python
class PostureStore(Protocol):
    def get_posture(self, principal: str,
                    dimension: Optional[Dimension] = None) -> TrustPosture: ...

    def set_posture(self, principal: str, posture: TrustPosture, *,
                    dimension: Optional[Dimension] = None,
                    evidence: Optional[PostureEvidence] = None,
                    kind: Optional[TransitionKind] = None,
                    basis: Optional[EvidenceBasis] = None) -> PostureRecord: ...  # basis: v1.2

    def get_history(self, principal: str, *,
                    dimension: Optional[Dimension] = None,
                    limit: int = 100,
                    window: Optional[TimeRange] = None) -> List[TransitionResult]: ...

    def record_transition(self, result: TransitionResult) -> None: ...

    def effective_posture(self, principal: str,
                          dimensions: Set[Dimension]) -> TrustPosture: ...

    # Added in v1.2
    def effective_posture_until(self, principal: str, dimensions: Set[Dimension]
                                ) -> Tuple[TrustPosture, Optional[datetime]]: ...

    def register_configuration(self, principal: str, config_ref: str, *,
                               registered_by: str) -> None: ...

    def withdraw_evidence(self, evidence_ref: str, *,
                          withdrawn_by: str, reason: str) -> None: ...
```

The first five operations correspond to the five behaviors a verifier or evaluator needs from the store. The last three support raises made on evidence (§3.4, §5.4). N3-S-11 requires three more, whose form is implementation-defined.

> **N3-S-01 (storage required)**: An implementation claiming Conformant-level support for posture MUST provide a persistent `PostureStore`. Volatile, in-process stores are acceptable for development and testing only. A production deployment claiming conformance MUST persist posture across process restarts.

> **N3-S-02 (KeyError contract)**: `get_posture(principal, dimension)` MUST raise the language-equivalent absent-key signal (`KeyError` in Python) when no posture is recorded for the requested `(principal, dimension)` pair AND no fallback applies. Implementations MUST NOT silently return a hardcoded default. Callers that want a default MUST request it through `effective_posture` (which exposes the fallback chain) or wrap `get_posture` with explicit default handling.

> **N3-S-03 (atomic transition)**: `set_posture()` and the audit-emission side effect (per N3-A-01) MUST be atomic. Either both the persisted state change and the dispatched audit anchor succeed, or neither does. A successful posture write paired with a lost transition record is non-conforming. Implementations SHOULD use a single transaction; implementations MAY use a write-ahead log with explicit two-phase confirmation.

> **N3-S-04 (return shape)**: `set_posture()` MUST return a `PostureRecord` carrying at minimum the principal, dimension (or `None` for overall), prior posture, new posture, evidence reference, every `EvidenceBasis` now in force for the entry (a list, which may hold none, one or several), transition timestamp, and the audit anchor identifier produced by N3-A-01. The record is the structured handle a caller uses to verify the transition was persisted and audited.

> **N3-S-05 (history bound)**: `get_history()` MUST return at most `limit` records. Implementations MUST enforce a default `limit` of 100 when the caller supplies none. Implementations MUST NOT return unbounded history; an implementation that ignores `limit` and returns all history is non-conforming. Implementations MAY truncate at a stricter implementation-defined cap (see §7.3 for the kailash-py 10000 ratification).

> **N3-S-06 (history ordering)**: `get_history()` MUST return records in reverse chronological order — newest first. The first element is the most recent transition. Ties on timestamp MUST be broken by transition sequence number; an implementation that exposes only timestamps with millisecond precision MUST add a monotonic sequence column.

N3-S-09 says who may call `get_history()` where the principal is a person. N3-S-05 and N3-S-06 then govern what the person sees.

The `kind: Optional[TransitionKind]` parameter on `set_posture` is the primary surface for the post-recovery write path (§5.2). When `kind == "post-recovery"`, `set_posture` MUST trigger the all-dimensions atomic write and dual-tier audit emission specified in N3-A-04.

### 3.2 Dimension vocabulary

The `Dimension` enum carries exactly the five EATP constraint dimensions:

| Identifier      | Constraint scope                                                      |
| --------------- | --------------------------------------------------------------------- |
| `financial`     | Transaction limits, spending caps, cumulative budgets                 |
| `operational`   | Permitted and blocked actions, side-effects, rate limits              |
| `temporal`      | Operating hours, blackout periods, time-bounded authorizations        |
| `data_access`   | Read/write permissions, PII handling, data classification ceilings    |
| `communication` | Permitted channels, approved recipients, tone and persona constraints |

> **N3-D-01 (per-dimension support)**: An implementation claiming Complete-level conformance MUST support per-principal per-dimension posture for each of the five dimensions above. An implementation claiming Conformant-level conformance MAY collapse all five into the `dimension=None` overall slot; in that case it MUST document the limitation and MUST NOT silently accept per-dimension writes that it then loses.

> **N3-D-02 (extension reservation)**: Implementations MUST NOT add dimension identifiers outside the five above without a normative spec amendment. The five-dimension closure is load-bearing for D5 and for cross-spec contracts (PACT-05's per-dimension envelope precondition language). An organization that wants finer-grained scopes (e.g., `data_access.pii` distinct from `data_access.public`) MUST express them as constraints within the `data_access` dimension's envelope, not as new dimensions.

The `dimension=None` slot is the **overall posture** — the single-axis posture that implementations without per-dimension posture and pre-spec records carried. Implementations MAY maintain the overall posture in addition to per-dimension postures for backward compatibility (§4); they MUST NOT use the overall posture to override an explicit per-dimension setting.

### 3.3 `TrustPosture` enum and ordering

The five postures are:

| Posture              | `autonomy_level` | Human role description                            |
| -------------------- | ---------------- | ------------------------------------------------- |
| `Pseudo-Agent`       | 1                | Human in-the-loop; agent is interface only        |
| `Supervised`         | 2                | Human in-the-loop; agent proposes, human approves |
| `Shared Planning`    | 3                | Human on-the-loop; human and agent co-plan        |
| `Continuous Insight` | 4                | Human on-the-loop; agent executes, human monitors |
| `Delegated`          | 5                | Human on-the-loop; remote monitoring              |

`SUPERVISED` in this document always means `Supervised`, level 2, whatever an implementation's member names. In the same way `CONTINUOUS` means `Continuous Insight`, level 4, and `AUTONOMOUS` means `Delegated`, level 5.

> **N3-D-03 (total-order assumption)**: The five postures defined in EATP v2.2 are totally ordered by `autonomy_level` (1–5). The downgrade-dominance rule and the `effective_posture` function (§5) take a `min` over postures and rely on this total order. Future amendments adding a posture that is not totally ordered with the existing five (a hypothetical "Shadow" posture parallel to Pseudo-Agent, for example) MUST amend D5 to a partial-order semilattice meet semantics. Until such amendment lands, implementations MUST treat the five-posture vocabulary as totally ordered. (This ratifies the kailash-py `autonomy_level` choice; see §7.1.)

> **N3-D-04 (default ceiling)**: Implementations MUST NOT default a brand-new principal (one with no recorded posture and no recorded transitions) to a posture with `autonomy_level > 3` (Shared Planning). The implementation default for first-contact MUST be Pseudo-Agent or Supervised. Setting a ceiling rather than a fixed default lets implementations differ on caution without permitting dangerous defaults.

### 3.4 Registered configuration and withdrawn evidence

> **N3-S-08 (the configuration is registered)**: A deployment that makes any raise on evidence MUST register a `config_ref` for that principal with the store. For software, the hash MUST cover at least the model and its version, or the program and its version where there is no model. For a person, N3-S-10 says what it covers. In both cases the deployment MUST publish what else it covers. A change to anything covered MUST be registered before the changed principal acts. The store MUST expose operations to register a configuration and to withdraw evidence. Withdrawal is open to the evaluator and to anyone who may lower the posture. Each registration and each withdrawal MUST be recorded in an Audit Anchor on the `posture` tier that names the principal or principals affected, the `config_ref` or `evidence_ref`, and who acted. Both take effect whether or not their anchor can be written. A registration is recorded by an anchor of subtype `posture_configuration_registered`, and a withdrawal by one of subtype `posture_evidence_withdrawn`. Each carries `effective_at`, the instant it took effect.

`config_ref` has the form `<alg_id>:<hex>`, with an `<alg_id>` that N3-E-03 accepts. It is a hash of a description of the configuration, not of the model itself. Evidence may be gathered on a new configuration before it goes into use, and can then support a raise as soon as that configuration is registered.

### 3.5 A principal who is a person

> **N3-S-09 (a person's posture record has one purpose, and the systems refuse any other)**: Posture records, their evidence and their history are held for one purpose, `posture-decision`: to decide what the principal may do without further approval, and to show who decided it and on what evidence. The store MUST keep that purpose with every record it holds, whoever the principal is, and MUST return it with the record. §6.5 fixes it for the anchors. It MUST NOT be widened afterwards.
>
> Where the principal is a person (N3-S-11), the record MUST NOT be used for their performance, ranking, appraisal, pay, promotion, discipline, dismissal or redundancy. It is open only as follows:
>
> - Whoever has to apply the posture gets the posture in force and the time it ends, and nothing else.
> - The person sees all of their own record, including the evidence, who decided and why.
> - Whoever is deciding one transition sees what N3-S-10 allows, and gets the `PostureRecord` of that transition.
> - The record and evidence of one particular transition MAY be released to establish who decided it and on what evidence, including where the person contests it. The reason MUST be recorded and MUST be something other than interest in the person.
> - An independent auditor MAY be given a sample of transitions, chosen without regard to the person, to test whether N3-S-10 was followed. The sample MUST NOT hold two transitions of one person.
>
> The store, and every system that holds a copy of its records or the posture anchors, MUST refuse to every other user, including whoever holds or administers it: that person's history; a list, count, rate, score or series drawn from their record or evidence; a ranking or comparison with anyone; an export of any of these; and a standing or bulk release. The store refuses with `personal-record-refused`.
>
> Three things are not refused. The store may read the record itself to apply this specification. It may list raises that are about to end, giving the principal, the dimension and the end date only. A range of anchors MAY be exported to verify the chain, to watch the security of the systems or to meet a legal duty. That export MUST NOT be filtered or grouped by person.
>
> The refusal MUST NOT be a setting, and nobody may approve an exception. Every refusal, release and export MUST be logged where the holder cannot alter it. At least once every 90 days, someone using the holder's highest permission MUST ask for one person's history, a rate drawn from their evidence, a comparison of two people and an export of each. All MUST be refused, and the date and result kept. Where one succeeds, or a record was used for an excluded purpose, the deployment MUST NOT claim conformance until the cause is closed, the test has been passed again, and any decision that relied on the material has been set aside or made again without it. The person MUST be told. A disclosure compelled by law is outside this clause. It MUST be limited to what is compelled, and logged.

> **N3-S-10 (evidence about a person is gathered openly, for one transition)**: An evaluator MAY read evidence about a person to decide a transition of that person's posture, within these limits.
>
> 1. **It is announced.** Before gathering begins, the person MUST be told in writing which raise or renewal it is for, when it starts and ends, who will read it and when it will be deleted. The store MUST hold a reference to that notice, with its date. It MUST reject a raise on evidence with `evidence-not-open` where there is no notice, or where the notice is dated after `gathered_from`.
> 2. **It serves one transition.** The evidence MUST concern one person and MUST be read only for the transition named in the notice. Raises in several dimensions that are named in one notice and decided together count as one transition. Any later transition on the same evidence MUST be rejected with `evidence-basis-invalid`.
> 3. **It does not come from the governance record.** Audit Anchors, approvals and other records of the person's everyday decisions MUST NOT be searched, counted or summarised for it. The store gives the evaluator the posture now held, how long it has been held and when it ends. It gives no earlier transition.
> 4. **The person can see it.** They MUST be able to read it before the decision and to object. The objection and its outcome are kept with the evidence, outside the bytes that are hashed.
>
> *Raising without evidence.* A raise on a person's own judgement (N3-EP-08) needs no notice. It MUST NOT rest on anything point 3 excludes, and the person MUST be able to read the justification (§6.5.3).
>
> *Lowering.* A person's posture may be lowered at once. The decision MAY rest on one particular act, and MUST NOT rest on a count, rate or pattern drawn from the records of point 3. The person MUST be told without delay which act it was, and may object. Where nothing shows whether a principal is a person or software, its posture MAY also be lowered at once on a pattern. If it proves to be a person, the decision MUST be made again without the pattern. The end of evidence (N3-EP-08) and a recovery (N3-EP-06) apply as they do to software.
>
> *Configuration.* `config_ref` is the hash of a description that names the work the evidence covers, and its version, such as `{"version":"3","work":"payment-approval"}`. It MUST NOT name software, and MUST NOT name or describe the person.
>
> *Keeping.* Evidence about a person MUST be deleted once the maximum period of N3-E-08 has passed since `gathered_to`, because it can then support nothing. An entry in the person's history MUST be deleted once that transition is no longer in force and its evidence has been deleted. Either is kept longer only while an objection is open or where the law requires it. The anchors keep their own retention.

> **N3-S-11 (every principal is treated as a person until shown to be software)**: The store MUST apply N3-S-09 and N3-S-10 to every principal, except one shown to be software. A principal is shown to be software only while the store holds the description behind its registered `config_ref`, that description hashes to the `config_ref`, and it names the model or other program that acts, with its version. A principal that any record of the deployment shows to be a person is a person, whatever is registered. Where nothing shows which a principal is, its records are kept closed and the deletion rule of N3-S-10 waits until that is settled.
>
> The store MUST expose operations to supply a description, to record a notice (N3-S-10) and to say whether a principal is shown to be software. Every read of a history or of evidence MUST identify its caller.
>
> No posture record or anchor carries a mark that says which a principal is, and an implementation MUST NOT add one. One identifier MUST NOT serve both a person and software, at the same time or one after the other. Where it has, it is treated as a person's. An agent that acts for a person has an identifier of its own. Its history MUST NOT be used to judge a person who approves or directs its work.
>
> A system that holds copies or anchors, and cannot learn from the store that a principal was shown to be software, MUST treat it as a person.
>
> Registering a description of software for a person is a breach of N3-S-09. The anchor of the registration names who made it (N3-S-08).

**How a deployment knows.** It does not have to say who is a person. It has to show which principals are software, and for any agent raised on evidence N3-S-08 already asks for the fact that shows it. Where nobody has shown anything, the history stays closed. The cost of a gap is that an agent's history cannot be read until someone supplies its description. A mark for people would fail the other way: a person whom nobody had marked would be exposed. It would also label every person in a signed record that cannot be corrected.

## 4. `PostureEvidence` schema

`PostureEvidence` is a typed artefact that an evaluator constructs to justify a posture transition. The fields below are the minimum schema; implementations MAY add fields under `metadata` but MUST NOT remove any of the required fields.

```python
@dataclass
class PostureEvidence:
    observation_count: int
    success_rate: float                        # finite, in [0.0, 1.0]
    time_at_current_posture_hours: float       # finite, >= 0
    anomaly_count: int                         # >= 0
    source: str                                # evaluator identifier
    timestamp: datetime
    reason: str                                # NEW vs reference impl
    delegation_record_id: Optional[str] = None # NEW vs reference impl
    hash_anchor: Optional[str] = None          # NEW vs reference impl
    metadata: Dict[str, Any] = field(default_factory=dict)
```

### 4.1 Required fields

> **N3-E-01 (evidence schema)**: `PostureEvidence` MUST include the nine fields above (the seven from the kailash-py reference impl, plus `reason` and `delegation_record_id`, plus the optional `hash_anchor`). Implementations MAY include `metadata` (already in the reference impl); the contents of `metadata` are implementation-defined and MUST NOT be relied upon for cross-implementation validation.

> **N3-E-02 (evidence validation)**: At construction, implementations MUST reject inputs that violate any of the following:
>
> - `success_rate ∈ [0.0, 1.0]` and is finite (not NaN, not infinity).
> - `time_at_current_posture_hours >= 0` and is finite.
> - `observation_count >= 0` and is an integer.
> - `anomaly_count >= 0` and is an integer.
> - `source` is a non-empty string.
> - `reason` is a non-empty string.
> - `timestamp` is a valid datetime not more than 5 minutes in the future of the local clock (clock skew tolerance).
>
> An implementation that admits invalid evidence into the store and rejects only at read time is non-conforming.

The `reason` field is a free-form human-readable string. The evaluator is responsible for writing a reason that survives audit review six months later. Where it concerns a person, that person reads it (N3-S-10). Implementations MUST NOT enforce a structure on `reason`; the field is the authentic-voice surface.

The `delegation_record_id` field references the Delegation Record under whose authority the evaluator collected the evidence. When present, it lets the audit trail trace a posture transition back into the lineage chain (per EATP `02-trust-lineage-chain.md@v0.9`). Implementations SHOULD populate this field whenever the evaluator's authority derives from a Delegation Record; implementations MAY omit it for evidence collected under direct human authority (Trigger 2: manual request).

### 4.2 Hash anchor

The `hash_anchor` field carries an algorithm-tagged hash of the canonical evidence serialization, per D1 and D3 from EATP-08.

> **N3-E-03 (hash anchor format)**: When `hash_anchor` is present, it MUST be of the form `<alg_id>:<hex>` where:
>
> - `<alg_id>` is a registry token whose `eatp/08-algorithm-identifier.md@v1.5` §3.3 row carries Status **Active**. A token whose row is **Reserved** or **Reserved-Unregistered** (`eatp-v1.1`, `eatp-v2`) is undispatchable under that spec's §3.3 and §5.1 step 2 and MUST NOT be written into a `hash_anchor`; a verifier presented with one MUST reject the evidence with `unsupported-algorithm`. The deprecated pre-registry literal `ed25519+sha256` is not a registry token and is likewise rejected with `unsupported-algorithm`. **The D2d pre-registry acceptance path (EATP-08 §4.5) does not reach this surface**: D2d recognises exactly two encodings of the wire `alg_id` *field* — a signed nested object, and unsigned `algorithm` metadata — whereas a `hash_anchor` prefix is a signed top-level string, which §5.1 step 2 matches against the registry and which a witness MUST NOT rescue (§4.5 exhaustiveness note).
> - `<hex>` is the lowercase hexadecimal encoding of the hash bytes.
> - The hash is computed over the JCS canonicalization (RFC 8785) of the evidence record with `hash_anchor` itself excluded from the input.

> **N3-E-04 (hash anchor verification)**: A verifier presented with a `PostureEvidence` carrying a `hash_anchor` MUST recompute the hash and reject the evidence if the recomputed value does not match. Verification MUST use the algorithm declared by the `<alg_id>` prefix, NOT the verifier's preferred algorithm. This is binding D1 from `eatp/08-algorithm-identifier.md@v1.5`: the parent's algorithm and parent's canonical form determine the hash, never the current record's.

> **N3-E-05 (hash anchor RECOMMENDED for Complete)**: Implementations claiming Complete-level conformance SHOULD populate `hash_anchor` on every `PostureEvidence` they construct. Implementations claiming Conformant-level conformance MAY omit `hash_anchor`; consumers MUST then accept evidence without it (and audit-trail integrity then rests on the dispatcher's chain rather than per-evidence linkage). Where the evidence supports a raise, its hash is REQUIRED in the `EvidenceBasis` even if `hash_anchor` is omitted (N3-E-08).

The hash anchor lets a future verifier confirm that evidence persisted in the store is byte-identical to the evidence the original evaluator hashed at the moment of writing. Without it, evidence integrity rests on the audit dispatcher's chain alone.

### 4.3 Canonicalization

> **N3-E-06 (JCS canonicalization)**: All `PostureEvidence` hashing MUST use JSON Canonicalization Scheme (JCS, RFC 8785) over the dataclass field set. Field order is determined by JCS lexicographic ordering of UTF-8 keys; this places `anomaly_count` first, `delegation_record_id` second, `hash_anchor` excluded (per N3-E-03), and so on. Implementations MUST NOT rely on language-native field ordering for hashing.

> **N3-E-07 (timestamp encoding)**: `timestamp` fields in `PostureEvidence`, `TransitionResult`, and `PostureRecord`, and the three instants of `EvidenceBasis` (N3-E-08), MUST be encoded as RFC 3339 strings with millisecond precision and explicit UTC offset (`Z`). Implementations that store timestamps as integer epoch milliseconds in their backend MUST convert to RFC 3339 before canonicalization. The same encoding, with exactly three fractional digits, applies to `metadata.ended_at` (N3-A-07) and to `effective_at` on the anchors of N3-S-08. The `timestamp` of the Audit Anchor itself is in whole seconds.

### 4.4 The evidence basis

```python
@dataclass
class EvidenceBasis:                 # v1.2
    evidence_ref: str                # "<alg_id>:<hex>"
    config_ref: str                  # "<alg_id>:<hex>"
    gathered_from: datetime
    gathered_to: datetime
    valid_until: datetime
    falls_to: TrustPosture
```

> **N3-E-08 (a raise made on evidence records what ends it)**: A transition to a higher `autonomy_level` is *made on evidence* when it carries a `PostureEvidence` or an `evidence_ref`, or when the deployment's own policy requires evidence for it. A principal's first entry counts as such a transition only where it is above `Supervised`. Such a transition MUST carry an `EvidenceBasis`:
>
> | Field | Meaning |
> | --- | --- |
> | `evidence_ref` | The `<alg_id>:<hex>` hash of the evidence, computed as in N3-E-03. Where the transition also carries the evidence or an `evidence_ref`, they MUST match |
> | `config_ref` | A hash, in the same form, of the configuration the evidence was gathered on (N3-S-08) |
> | `gathered_from`, `gathered_to` | The period the observations cover, ending no later than the transition |
> | `valid_until` | An RFC 3339 instant, later than the transition, when the evidence stops counting |
> | `falls_to` | The posture that applies once the evidence has ended |
>
> `valid_until` MUST NOT be later than `gathered_to` plus a finite maximum period the deployment configures and publishes. Withdrawn evidence MUST NOT support another transition. A later basis naming an `evidence_ref` already used MUST carry the same `config_ref`, `gathered_from` and `gathered_to`, and a `valid_until` no later, or be rejected with `evidence-basis-invalid`.
>
> `falls_to` MUST be lower than the posture the transition sets. It MUST NOT be higher than the posture held immediately before the raise or, for a principal's first entry, than the system default of N3-D-04. Where that earlier posture rests on one or more running bases, including any that a new entry would take under N3-EP-08, `falls_to` MUST NOT be higher than the `falls_to` of any of them.
>
> The transition MUST be rejected with `evidence-basis-missing` where the evidence or any field is absent, `evidence-basis-invalid` where a field breaks a rule of this clause, and `evidence-configuration-mismatch` where `config_ref` is not the principal's registered configuration. This specification gives no default for the maximum period, because no deployment evidence supports one.

## 5. Effective posture (D5)

### 5.1 The `effective_posture` function

Cross-dimension operations evaluate at the most restrictive posture across the dimensions touched. Formally:

```
effective_posture(principal, dimensions: Set[Dimension]) -> TrustPosture
  = min over d in dimensions of resolved_posture(principal, d)
```

Where `resolved_posture(principal, d)` returns the posture for `(principal, d)` after applying the fallback chain in §5.2, and `min` is well-defined because the five postures are totally ordered by `autonomy_level` per N3-D-03.

> **N3-EP-01 (effective posture function)**: An implementation MUST expose an `effective_posture(principal, dimensions)` operation that takes a set of dimensions and returns a single posture. The returned posture MUST equal the result of the formula above. An implementation that takes a `min` only over dimensions that have explicit per-dimension entries (treating unset dimensions as "not relevant") is non-conforming; this is the fallback short-circuit of §10.1.

> **N3-EP-02 (monotonicity)**: For any principal `p` and any dimension sets `A ⊆ B`, the implementation MUST satisfy `effective_posture(p, B) <= effective_posture(p, A)` under the autonomy-level total order. Adding a dimension to the set can only lower or maintain the effective posture; it can never raise it. This property is testable; see V6.

> **N3-EP-03 (whole-set evaluation)**: When `dimensions == {financial, operational, temporal, data_access, communication}` (all five), the result is the principal's most-restrictive posture across all dimensions. Implementations MUST NOT special-case this whole-set evaluation; it falls out of the formula naturally.

### 5.2 Fallback chain

The `resolved_posture(principal, d)` step applies a strict three-level fallback chain:

1. **Per-dimension entry**: If the store has an explicit `(principal, d)` entry, return its posture.
2. **Overall entry**: If the store has a `(principal, dimension=None)` overall entry but no per-dimension entry for `d`, return the overall posture.
3. **Principal-default**: If neither a per-dimension entry for `d` nor an overall entry exists, return the principal-default, defined below.

> **N3-EP-04 (fallback chain)**: Implementations MUST apply the three steps above in the order given. An implementation that skips step 2 (going dimension → default directly) is non-conforming. An implementation that skips step 1 (always using overall) is non-conforming.

> **N3-EP-05 (principal-default)**: The principal-default for an unset dimension `d` MUST be computed as the `min` over the principal's existing per-dimension entries — NOT a system-wide default and NOT the principal's overall posture. Formally:
>
> ```
> principal_default(p) = min over d' in entered_dimensions(p) of get_posture(p, d')
> ```
>
> Where `entered_dimensions(p)` is the set of dimensions for which the store has an explicit per-dimension entry. If `entered_dimensions(p)` is empty (the principal has only an overall entry or no entries), `principal_default(p)` falls back to the system-wide default (per N3-D-04: at most Shared Planning, with implementations choosing Pseudo-Agent or Supervised).

The principal-default rule is the load-bearing piece. Without it, an attacker who arranges for one dimension to be unset can short-circuit downgrade dominance via the fallback chain. With it, an unset dimension defaults to the most-restrictive posture the principal has earned anywhere, so downgrade dominance is preserved across partial coverage.

#### 5.2.1 Worked example

Consider a principal `agent-001` with the following store state:

```
agent-001, financial         -> AUTONOMOUS    (autonomy_level 5)
agent-001, data_access       -> SUPERVISED    (autonomy_level 2)
agent-001, dimension=None    -> CONTINUOUS    (autonomy_level 4)
agent-001, operational       -> (unset)
agent-001, temporal          -> (unset)
agent-001, communication     -> (unset)
```

`entered_dimensions(agent-001) = {financial, data_access}`.
`principal_default(agent-001) = min(AUTONOMOUS, SUPERVISED) = SUPERVISED` (autonomy_level 2).

Now compute `effective_posture(agent-001, {financial, operational})`:

1. `resolved_posture(agent-001, financial)` returns AUTONOMOUS (per-dimension entry, step 1).
2. `resolved_posture(agent-001, operational)` finds no per-dimension entry. Step 2 returns the overall entry CONTINUOUS. **Wait** — N3-EP-04 says the overall entry is returned if no per-dimension entry exists for `d`. So `resolved_posture(agent-001, operational) = CONTINUOUS` (autonomy_level 4).

The effective posture is `min(AUTONOMOUS, CONTINUOUS) = CONTINUOUS`. This is correct: downgrade dominance is preserved against the per-dimension SUPERVISED entry on data_access only when `data_access` is in the requested set.

Now compute `effective_posture(agent-001, {operational, communication})`:

1. `resolved_posture(agent-001, operational) = CONTINUOUS` (step 2 overall fallback).
2. `resolved_posture(agent-001, communication) = CONTINUOUS` (step 2 overall fallback).

Effective posture is `CONTINUOUS`.

Now consider a different principal `agent-002` with:

```
agent-002, financial         -> AUTONOMOUS    (autonomy_level 5)
agent-002, data_access       -> SUPERVISED    (autonomy_level 2)
agent-002, dimension=None    -> (unset)
agent-002, operational       -> (unset)
agent-002, temporal          -> (unset)
agent-002, communication     -> (unset)
```

`entered_dimensions(agent-002) = {financial, data_access}`.
`principal_default(agent-002) = min(AUTONOMOUS, SUPERVISED) = SUPERVISED`.

Compute `effective_posture(agent-002, {financial, operational})`:

1. `resolved_posture(agent-002, financial) = AUTONOMOUS`.
2. `resolved_posture(agent-002, operational)` finds no per-dimension entry, no overall entry, falls through to step 3: `principal_default(agent-002) = SUPERVISED`.

Effective posture is `min(AUTONOMOUS, SUPERVISED) = SUPERVISED`. The unset operational dimension does NOT bypass downgrade dominance via a permissive system default; it inherits the principal's most-restrictive earned posture. This is the contrast V5 tests.

### 5.3 Post-recovery write path

The post-recovery write path is owned by `eatp/10-shamir-recovery.md@v1.4` (D6, §8 of that spec) but flows through PostureStore at runtime. It is therefore part of the conformance surface here: PostureStore conformance vectors MUST exercise the write path even though the rule originates in EATP-10.

> **N3-EP-06 (post-recovery write atomicity)**: An invocation `set_posture(principal, SUPERVISED, kind="post-recovery")` MUST atomically write SUPERVISED to all five per-dimension entries for `principal`, regardless of any pre-existing per-dimension posture. The write MUST also overwrite any overall (`dimension=None`) entry to SUPERVISED. A dimension that reads `Pseudo-Agent` stays there: the write records `Pseudo-Agent` for it, whether the reading comes from its own entry or from §5.2, and treats an overall entry that reads `Pseudo-Agent` in the same way. Recovery never raises a posture. The five-dimension write MUST be transactional: either all five succeed or none. A partial post-recovery write that leaves one dimension at the pre-recovery posture is non-conforming, because an attacker who induced the recovery could use it.

> **N3-EP-07 (post-recovery cooling-off binding)**: After a successful post-recovery write, implementations MUST refuse any transition that raises the posture of the principal in any dimension, whether from `SUPERVISED` or from `Pseudo-Agent`, until at least 7 days have elapsed since the most recent recovery of the principal, recorded by a `RecoveryRitualRecord` or by a vault restore anchor (§6.5.1). Rejection MUST emit the error code `recovery-cooling-off-active` with a structured field naming the recovery timestamp and the earliest allowed upgrade time. This binds D6 from `eatp/10-shamir-recovery.md@v1.4`: the cooling-off interval is owned by EATP-10; the enforcement surface lives here. Cross-spec citation form: `binding D6 from eatp/10-shamir-recovery.md@v1.4`.

The 7-day interval is the suite-wide minimum. Implementations MAY enforce a longer cooling-off; they MUST NOT enforce a shorter one. The cooling-off applies regardless of evidence quality: the `time_at_current_posture_hours` field in `PostureEvidence` is a necessary but not sufficient condition; the absolute 7-day floor is independent.

### 5.4 When the evidence ends

> **N3-EP-08 (the raised posture ends with its evidence)**: From the earliest of these three moments, every read of the entry, including those of §5.2, MUST return `falls_to` or the recorded posture, whichever is lower. An entry may have more than one basis. The rule applies to each of them, and the read returns the lowest result:
>
> 1. `valid_until` is reached;
> 2. a `config_ref` different from the one in the `EvidenceBasis` is registered;
> 3. the evidence is withdrawn, or found invalid under N3-E-04.
>
> The test MUST be made at every read and MUST NOT depend on a scheduled process. A cached posture MUST NOT be used once `valid_until` is reached. An end is permanent. Restoring an earlier configuration does not restore the posture. The store MUST NOT use a time earlier than the latest it has recorded.
>
> Any transition without a new `EvidenceBasis` keeps every basis that is still running and whose `falls_to` is below the new posture. The posture held before a transition is the one this clause returns or, for a new entry, the one §5.2 resolves to. A `DOWNGRADE` or `EMERGENCY_DOWNGRADE` to a posture higher than that one MUST be rejected with `posture-already-lower`. This rule MUST NOT be used to refuse one to a posture equal to or below it. Where the two are equal, the transition is recorded as `MAINTAIN` (N3-T-01), and an emergency one still emits both anchors of N3-A-05.
>
> A first entry for a dimension that supplies no basis takes every running basis of the entry §5.2 would have resolved to. Where §5.2 would have given the principal-default, and for a first overall entry, it takes every running basis on the entries that default is computed over. When any of them ends, the read returns that basis's `falls_to` or the recorded posture, whichever is lower. A renewal MUST satisfy N3-EP-09 against each, and the new basis then replaces them all. In either case the entry takes a basis only where the new posture is above that basis's `falls_to`.

**A raise on a person's own judgement does not shed a basis that is still running.** If the agent is at `Continuous Insight` on evidence and a person moves it to `Delegated` citing none, it still falls when that evidence ends. To put the posture on judgement alone, the person first lowers it to `falls_to` or below (the lowest, where there are several) and then raises it, or waits until the evidence has ended. The later raise is a new grant with no basis. Moving to judgement therefore always leaves a recorded fall and a separate recorded raise, with the reason N3-T-01 requires. Where policy requires evidence, N3-E-08 rejects the raise.

> **N3-EP-09 (renewal is a new check)**: `valid_until` MUST NOT be changed on an existing `EvidenceBasis`. The posture is kept only by a new transition, of type `MAINTAIN` or `UPGRADE`, on evidence whose `gathered_from` is no earlier than the `gathered_to` of every running basis it replaces, gathered on the registered configuration. An attempt to extend without it MUST be rejected with `evidence-not-renewed`. The new `EvidenceBasis` MUST satisfy N3-E-08. Where a transition breaks both this rule and N3-E-08, `evidence-not-renewed` is returned. On a `MAINTAIN` transition `falls_to` MUST NOT be higher than in any basis it replaces. A transition of any other type MUST NOT supply an `EvidenceBasis`, and MUST be rejected with `evidence-basis-invalid` if it does. A raise made after the evidence has ended is a new raise under N3-E-08, not a renewal.

> **N3-EP-10 (raises made under an earlier version)**: A raise made on evidence under an earlier version of this specification, and so without a basis, ends at `2027-06-21T00:00:00Z`, 180 days after this version's publication. It falls to the lower of `Supervised` and the posture held before it. Until then it is treated as having a basis with that `valid_until` and that `falls_to`, so a later transition without a new basis does not shed the end (N3-EP-08). The first configuration registered for the principal is taken as its `config_ref` and does not end the raise. Registering a different one does. It is kept only by a renewal under N3-EP-09, on evidence gathered since the raise.

> **N3-EP-11 (a reader can see when the answer ends)**: `effective_posture_until(principal, dimensions)` MUST return, from one consistent read, the posture that `effective_posture` returns and the earliest `valid_until` among the running bases on every entry consulted, including every entry a principal-default is computed over, and counting every basis where an entry has several. It returns `None` for the instant where there is no running basis. A reader that keeps a posture MUST keep that instant with it. The store MUST tell subscribed readers directly when a configuration is registered or evidence is withdrawn, and MUST NOT make that notice depend on the audit anchor.

## 6. Audit integration (binding D4)

Posture transitions are state-changing operations and inherit the suite-level N-suite-5 claim: every state-changing operation emits an audit anchor via the dispatcher (EATP-09). Cross-spec citation form: `binding D4 from eatp/09-tiered-audit-dispatcher.md@v1.7`.

### 6.1 Dispatch contract

> **N3-A-01 (transition audit anchor)**: Every successful invocation of `set_posture()` and every successful `record_transition()` MUST produce an Audit Anchor dispatched to the `posture` tier (per `eatp/09-tiered-audit-dispatcher.md@v1.7` §3.2). The anchor's `outcome` field MUST carry a `TransitionResult` with `success=true`, the prior and new posture, the dimension (or `None` for overall), and the evidence reference (or `null` if `evidence=None`). From v1.3 its subtype is `posture_transition`, and its members are those of §6.5.

> **N3-A-02 (anchor lineage hash)**: The anchor's lineage hash MUST cover the principal's current chain (per EATP `02-trust-lineage-chain.md@v0.9`) AND the canonical-form hash of the `PostureEvidence` if present. This lets a verifier who holds the evidence re-validate it against the anchor without trusting the store. Where the evidence is about a person, a verifier receives it only by the release of one transition that N3-S-09 allows. On an anchor that carries `record_format`, the lineage hash is that of `eatp/02` B-7(j): computed under the anchor's own `alg_id`, over the lineage object that B-7(j) gives for the subtype. On `posture_transition` its path is that of `subject_principal`, and its `bound` carries the evidence reference, which is the hash of the evidence (N3-E-03). The hash of each record listed in that object uses the `alg_id` of that record, per binding D1 from `eatp/08-algorithm-identifier.md@v1.5`. On an earlier anchor, the lineage hash uses the parent's `alg_id` per the same binding. In both cases, where such a parent or listed record is a legacy record, the `alg_id` used is the one EATP-08 §5.1 resolves for it — `eatp-v1` under **D2a** (no `alg_id` field on the wire; v1 canonical form) or under **D2d** (§4.5 pre-registry explicit form; the nested-object encoding takes the v2 canonical form, the unsigned-`algorithm`-metadata encoding the v1 form, per D1 §3.4 clause 2) — and the acceptance MUST be logged for migration tracking.

> **N3-A-03 (verification surface)**: `VERIFY` operations consuming PostureStore (per PACT-04 §3.2, and per `eatp/03-operations.md@v0.6` for the four EATP operations) MUST consult `effective_posture(principal, dimensions)` for the operation's dimensions and include the returned posture in the `VerificationResult`. This ensures the verification gradient (Auto-approved, Flagged, Held, Blocked) is computed against the most-restrictive posture across dimensions touched, not against any single dimension's posture.

### 6.2 Post-recovery dual-tier emission

> **N3-A-04 (post-recovery dual-tier emission)**: When `set_posture()` is invoked with `kind="post-recovery"`, the implementation MUST emit anchors to BOTH the `posture` tier AND the `recovery` tier (per `eatp/09-tiered-audit-dispatcher.md@v1.7` §3.2). Both anchors MUST carry `recovery_ritual_ref` (§6.5.1), which names the recovery that caused the write: a ritual or a vault restore. Implementations MUST NOT emit only to one tier; the dual emission is what lets the recovery tier's 7-year sealed retention cover the posture transition that the recovery induced. The `recovery` tier is sealed indefinitely (EATP-09 §4.1); N3-A-04a states the interlock that keeps this emission performable. The `event_payload` of both anchors carries `prior_postures` and `resulting_postures`, each with the five dimensions and `overall`.

> **N3-A-04a (sealed-tier dispatch-acceptance interlock — no post-recovery downgrade brick)**: N3-A-06 makes a successful dispatch a hard precondition for the posture write being persisted, and D6 (`binding D6 from eatp/10-shamir-recovery.md@v1.4`, N8-PO-01) makes the post-recovery downgrade to SUPERVISED mandatory. Published EATP-09 v1.0 §3.4 permitted a deployment to restrict `dispatch()` against a sealed tier ("unless the tier policy further restricts"), and the `recovery` tier is sealed indefinitely (EATP-09 §4.1). Composed, a conformant EATP-09 v1.0 deployment could make the D6 downgrade **permanently unperformable**, leaving a principal that has just completed a key reconstruction at its pre-recovery autonomy level with every retry failing identically. Therefore the `recovery` tier MUST accept `dispatch()` of post-recovery posture anchors **despite** its indefinite seal: the EATP-09 §3.4 "further restricts" escape MUST NOT be exercised against the `recovery` tier for the N3-A-04 emission. The indefinite seal blocks `rotate()`/compaction, **not** `dispatch()` (append-only is not append-prohibited). This interlock is ratified upstream by EATP-09 v1.1 **N9-S-01** (indefinite seal ⇒ `rotate()`/compaction blocked, `dispatch()` guaranteed), so this clause is a consumer-side restatement of an upstream guarantee rather than a local workaround. Converting "no downgrade without an audit anchor" (a fail-closed **safety** property) into "this downgrade can never complete" (a **liveness** failure) is never the intended effect of a seal. Exercised by V8(b).
>
> **`safety`-tier extension.** N3-A-05 routes every `EMERGENCY_DOWNGRADE` to the `safety` tier, which EATP-09 §4.1 classifies as "Append-only, sealed at rotation" — and EATP-09 v1.0 §3.4 granted the same per-deployment "further restricts" right against it. The escape MUST NOT be exercised against the `safety` tier for the N3-A-05 emission either. Because `safety` is sealed **transiently** (at rotation) rather than indefinitely, this case is bounded degradation, not a guarantee: a seal-induced `dispatch()` failure on the N3-A-05 path MUST be surfaced to the operator as a **retryable operational incident** naming the seal as the cause, NEVER as a silent drop of the safety anchor and NEVER as a permanent inability to record an emergency downgrade (EATP-09 N9-S-01, transient-seal limb). Exercised by V10(b).

> **N3-A-05 (emergency downgrade dual-tier emission)**: An `EMERGENCY_DOWNGRADE` transition (see §7.2) MUST emit anchors to BOTH the `posture` tier AND the `safety` tier. Emergency downgrades are safety-relevant events; tier-specific retention MUST NOT bury them in posture-tier-only retention. The `event_payload` of both anchors carries `emergency`, `true`, whatever the `transition_type`.

> **N3-A-06 (audit emission failure)**: Except for the end of evidence (N3-A-07), if the dispatcher is unavailable, `set_posture()` and `record_transition()` MUST fail closed: the posture state or transition record MUST NOT be persisted and the call MUST raise an error to the caller (per the suite-level fail-closed default, N-suite-4 in `eatp/00-suite-conformance.md` §2.7). An implementation that persists posture state but loses the audit anchor is non-conforming. The fail-closed guarantee is "no posture change without an anchor", NOT "one dispatch failure suspends the principal's posture forever": a **transient** dispatcher outage MUST be surfaced to the caller as a retryable operational incident naming the outage as the cause, and the call MAY be retried once the dispatcher is available. A dispatch refusal caused by a **tier seal** is not an outage and is not retryable by waiting; it is a deployment misconfiguration that N3-A-04a forbids, and an implementation MUST report it distinguishably from an outage so an operator can act on the configuration rather than wait for a recovery that will not come.

### 6.3 `TransitionResult` schema

The reference impl's `TransitionResult` is the canonical structure for posture transitions. The spec lifts it with one addition:

```python
@dataclass
class TransitionResult:
    success: bool
    from_posture: TrustPosture
    to_posture: TrustPosture
    transition_type: TransitionKind   # UPGRADE, DOWNGRADE, MAINTAIN, EMERGENCY_DOWNGRADE
    reason: str                       # a code, never prose (N3-T-01, v1.3)
    blocked_by: Optional[str] = None
    timestamp: datetime
    dimension: Optional[Dimension] = None    # NEW
    evidence_ref: Optional[str] = None       # NEW (hash_anchor of PostureEvidence)
    metadata: Dict[str, Any] = field(default_factory=dict)
    basis: Optional[EvidenceBasis] = None    # v1.2; omitted when serialized if None (N3-T-02)
```

> **N3-T-01 (transition result completeness)**: A `TransitionResult` with `success=true` MUST populate `from_posture`, `to_posture`, `transition_type`, `reason`, `timestamp`, and `dimension` (which MAY be `None` for overall transitions). A result with `success=false` MUST populate `blocked_by` with a structured error code. Implementations MUST NOT emit a result with `success=true` and `from_posture == to_posture` unless `transition_type == "MAINTAIN"`. `reason` is a code and MUST NOT be prose. The codes and their form are in the profile of `posture_transition` (§6.5). The free text of `PostureEvidence.reason` (§4) is unchanged and is not copied into the result.

`from_posture` is the resolved posture under N3-EP-04 where no entry existed. For a post-recovery write recorded in one anchor, it is the highest prior posture, and `to_posture` is the highest resulting one. `transition_type` is `MAINTAIN` where the two are equal, and otherwise `DOWNGRADE`.

> **N3-T-02 (how the basis is carried)**: `basis` holds the one `EvidenceBasis` a transition supplies. Where the transition supplies none, the member MUST be omitted from the serialized `TransitionResult`; it MUST NOT be written as `null`. Bases kept, or taken from another entry, under N3-EP-08 are reported in the `PostureRecord` (N3-S-04), which may list several, and not here. The member is inside the signed bytes of the anchor. A verifier MUST check a signature over the record as it was received, and MUST NOT drop a member it does not recognise, or add one, before checking. On an anchor that carries `record_format` it MUST then reject any member §6.5 does not list (`eatp/02` B-7(c) and (f)).

### 6.4 The end of evidence

> **N3-A-07 (the end of evidence is recorded)**: When the end of a basis lowers the posture an entry returns (N3-EP-08), the implementation MUST emit one Audit Anchor to the `posture` tier, and add the same result to the entry's history. It carries a `TransitionResult` of type `DOWNGRADE` with `reason` set to `evidence-ended`, and with `metadata` carrying `cause` (`period`, `configuration` or `withdrawn`), `evidence_ref` (`null` where an earlier version recorded none) and `ended_at`, the instant the evidence ended. Evidence found invalid under N3-E-04 is recorded as `withdrawn`. Where several bases have ended since the entry was last read, the anchor names the one with the lowest `falls_to` and, among equals, the first to end. The anchor MUST be emitted when a configuration change or withdrawal is registered, and otherwise at the first read after `valid_until`. The fall takes effect whether or not the anchor can be written. This is the one exception to N3-A-06: there, refusing the write keeps the safer state, and here it would keep the higher one. The pending anchor MUST be stored durably and written before any later transition of that entry. The read MUST NOT wait for it. The failure MUST be reported to the operator.

### 6.5 Profiles of the posture anchors

These are the profiles that `eatp/02-trust-lineage-chain.md@v0.9` B-7(c) requires. They apply to every anchor that carries `record_format` `"eatp-record-1"`. An earlier anchor keeps the layout it was signed under. The common members, the notation and the rules on arrays are in `eatp/02`, *Profile conventions*. Either framing of B-7 may be used. Every anchor under these profiles, and every earlier posture anchor, is held for the purpose `posture-decision` (N3-S-09), whoever the principal is. The profile states the purpose, and the anchor carries no member for it. The marks used here are:

| Mark | JSON type |
| --- | --- |
| `s`, `b` | string, boolean |
| `h` | string, a hash: `sha256:` and 64 lowercase hexadecimal digits under `eatp-v1` |
| `t` | string, an RFC 3339 UTC time in whole seconds |
| `tm` | string, an RFC 3339 UTC time with exactly three fractional digits (N3-E-07) |
| `obj`, `[x]` | object; array of `x` |
| `?` after a type | may be `null`, only in the case stated |

An *always* member is present on every anchor of the subtype. A *conditional* member is present exactly when its condition holds, and is otherwise absent, not `null`. Any other member MUST be rejected. Dimensions are spelled as in §3.2 and postures as in the table of §3.3. `verification_level` is `null` on all four subtypes. `principal_ref` is the authority under which the change was made. Where no person or agent made it, it is the authority of the component that did.

| Subtype | Required by | Tier | Severity | `outcome.status` | `outcome.result` |
| --- | --- | --- | --- | --- | --- |
| `posture_transition` | N3-A-01 | `posture`; also `recovery` where `kind` is `post-recovery` (N3-A-04); also `safety` for an emergency downgrade (N3-A-05) | `HIGH` for an emergency downgrade, on both anchors (V10); otherwise `null` | `completed` | the `transition_type` |
| `posture_transition_rejected` | N3-EP-07 and `eatp/10-shamir-recovery.md@v1.4` V6 | `posture` | `null` | `refused` | the code in `blocked_by` |
| `posture_configuration_registered` | N3-S-08 | `posture` | `null` | `completed` | `configuration_registered` |
| `posture_evidence_withdrawn` | N3-S-08 | `posture` | `null` | `completed` | `evidence_withdrawn` |

`outcome` has exactly the members `status` and `result`. On the first two subtypes it has a third, `transition_result`. Where a transition is recorded in two tiers, the two anchors differ only in `tier` and in the members that identify or place an anchor.

#### 6.5.1 `posture_transition`

*Always*:

- `subject_principal` `s`, whose posture changed. It may differ from `principal_ref`.
- `kind` `s?`, the `kind` argument; `null` where none was given.

*Conditional*, where `kind` is `post-recovery`:

- `recovery_ritual_ref` `h`, the hash of the `recovery`-tier anchor of the recovery that caused the write: the `recovery_ritual` anchor of kind `reconstruction` (`eatp/10` §9.1) or, for a vault restore (`eatp/12-trust-vault-key-binding.md@v1.3` N12-RT-05), its `vault_key_restore`, `vault_key_restore_raw` or `vault_key_restore_forced_stale` anchor. An anchor without `record_format` is hashed under `eatp/08` D1.
- `prior_postures` `obj` and `resulting_postures` `obj`. Both have exactly the five dimensions and `overall`. In `prior_postures` each is `s?`, `null` where no entry existed. In `resulting_postures` each dimension is `s`, the posture the write recorded, and `overall` is `s?`, `null` only where the principal has no overall entry after the write. A dimension that stays at `Pseudo-Agent` (N3-EP-06) is visible here.

*Conditional*, on both anchors of N3-A-05:

- `emergency` `b`, always `true`, whether the transition is recorded as `EMERGENCY_DOWNGRADE`, as `DOWNGRADE` with a flag (N3-R-02), or as `MAINTAIN` (N3-EP-08).

`outcome.transition_result` is the `TransitionResult` of §6.3, with exactly these members:

| Member | Type | Content |
| --- | --- | --- |
| `success` | `b` | `true` |
| `from_posture`, `to_posture` | `s` | As N3-T-01 states. Neither is `null`. Where no entry existed for the dimension, `from_posture` is what the fallback chain of N3-EP-04 gives: the overall entry, and where there is none, the principal-default of N3-EP-05. Where a post-recovery write finds no entry at all, it is that principal-default |
| `transition_type` | `s` | `UPGRADE`, `DOWNGRADE`, `MAINTAIN` or `EMERGENCY_DOWNGRADE` |
| `reason` | `s` | A code (§6.5.3) |
| `blocked_by` | `s?` | `null` |
| `timestamp` | `tm` | When the transition was made |
| `dimension` | `s?` | `null` for an overall transition and for a post-recovery write |
| `evidence_ref` | `s?` | `<alg_id>:<hex>` (N3-E-03); `null` where no evidence was given |
| `metadata` | `obj` | Empty where unused. It holds `justification` where `reason` is `person-decision` (§6.5.3), and the three members below where evidence has ended. No other member is allowed |
| `basis` | `obj` | Present exactly where the transition carries an `EvidenceBasis` (N3-E-08, N3-T-02): `evidence_ref` `s`, `config_ref` `s`, `gathered_from` `tm`, `gathered_to` `tm`, `valid_until` `tm` and `falls_to` `s` |

`lineage_hash` covers the evidence as well as the chain (N3-A-02).

**The end of evidence** (N3-A-07) is a `posture_transition` with `transition_type` `DOWNGRADE` and `reason` `evidence-ended`. Its `metadata` has exactly `cause` `s` (`period`, `configuration` or `withdrawn`), `evidence_ref` `s?`, `null` only where an earlier version recorded none, and `ended_at` `tm`. `transition_result.timestamp` is when the anchor was made, which can be later than `ended_at`. `kind` is `null`, and so is `transition_result.evidence_ref`, because the fall is not made on evidence. The tier is `posture` only.

#### 6.5.2 The other three subtypes

| Subtype | Always |
| --- | --- |
| `posture_transition_rejected` | `subject_principal` `s`. In `outcome.transition_result`, the members of §6.5.1 with `success` `false` and `blocked_by` `s`, not `null` |
| `posture_configuration_registered` | `subject_principal` `s`; `config_ref` `s`; `previous_config_ref` `s?`, `null` on the first registration; `registered_by` `s`, an identifier; `effective_at` `tm` |
| `posture_evidence_withdrawn` | `subject_principals` `[s]`, sorted, empty where no principal relied on the evidence; `evidence_ref` `s`; `withdrawn_by` `s`, an identifier; `effective_at` `tm` |

`posture_transition_rejected` has two conditional members, present where the cooling-off interval blocked the transition: `recovery_timestamp` `t` and `earliest_upgrade_at` `t` (N3-EP-07). `recovery_timestamp` is the `timestamp` of the anchor that `recovery_ritual_ref` names or, where that is `unverified`, of the `posture_transition` anchor that records the post-recovery write. `blocked_by` is then `recovery-cooling-off-active`. The other two subtypes have none.

`config_ref` has the form `<alg_id>:<hex>`, as `evidence_ref` does. A configuration is registered for one principal, so each registration has its own anchor. A withdrawal can affect several principals and has one anchor. Either can take effect before its anchor is written (N3-S-08), so `effective_at` can be earlier than the anchor's `timestamp`. Where it ends a raise, it equals `metadata.ended_at` on the `posture_transition` that records the fall.

#### 6.5.3 Reason codes

`reason` in a `transition_result` is a code and never prose. A code is 1 to 64 characters: lower-case ASCII letters and digits, in words joined by single hyphens. It MUST NOT name or describe a person. The first row that applies gives the code.

| Code | When |
| --- | --- |
| the value of `blocked_by` | `success` is `false` |
| `evidence-ended` | the end of evidence (N3-A-07), and nothing else |
| `post-recovery` | `kind` is `post-recovery` |
| `evidence-supported` | the transition is made on evidence (N3-E-08), including a renewal |
| `trust-violation` | a breach, a failed verification or an anomaly triggered it (`eatp/03-operations.md@v0.6`, *Posture Transition Triggers*) |
| `environment-condition` | a change in the operating environment triggered it (same section) |
| `person-decision` | a person decided it on judgement |

The free text an evaluator writes stays in `PostureEvidence.reason` (§4), which is not on the anchor; `evidence_ref` commits to it. A decision on judgement has no evidence. Where `reason` is `person-decision`, `metadata` holds `justification` `s`, a reference to a document held outside the record, such as `posture-memo-01:v1`, and never prose. `eatp/02`, *Profile conventions*, gives the form of a reference. The organization MUST keep that document for as long as the anchor. How `set_posture()` receives the code and the reference is implementation-defined.

## 7. Ratification of reference-impl choices

The kailash-py reference implementation made design choices before this spec existed. Each choice creates implicit ratification pressure: if the conformance suite tests the choice, alternative implementations that follow the spec text but not the choice will fail conformance even though they conform. To prevent this, the spec text below explicitly states which choices are MUST, SHOULD, or MAY. A conformance fixture that tests behavior beyond MUST is itself non-conforming; the meta-rule N3-R-08 governs.

### 7.1 `TrustPosture.autonomy_level` 1–5 total order — MUST

> **N3-R-01 (ratification of total order)**: Implementations MUST treat the five postures as totally ordered by `autonomy_level` integers 1–5 (Pseudo-Agent=1, Supervised=2, Shared Planning=3, Continuous Insight=4, Delegated=5). The `effective_posture` function and all downgrade-dominance reasoning rely on this. Implementations MUST expose `autonomy_level` as a property of `TrustPosture` accessible to callers. (Per N3-D-03, future amendments adding a non-totally-ordered posture MUST amend D5 first.)

This is the only kailash-py choice the spec ratifies as MUST. The total order is load-bearing for D5; without it, the whole effective-posture machinery requires partial-order semilattice reasoning.

### 7.2 `EMERGENCY_DOWNGRADE` distinct enum value — MAY

> **N3-R-02 (ratification of emergency downgrade)**: Implementations MAY expose `EMERGENCY_DOWNGRADE` as a distinct value in the `TransitionKind` enum, separate from `DOWNGRADE`. Implementations that do so MUST emit audit anchors to both `posture` and `safety` tiers per N3-A-05; this is the user-visible distinction. Implementations that do not expose the distinct value MAY route emergency downgrades through `DOWNGRADE` with a `metadata` flag; in that case the same dual-tier emission MUST still apply. On an anchor that carries `record_format` the flag is the `emergency` member of `event_payload` (N3-A-05), not a member of `metadata`.

The kailash-py reference impl uses the distinct enum because downstream tooling (SIEM dashboards, alert routing) benefits from a typed signal. The spec does not mandate that choice; it mandates the dual-tier emission, which is the safety-relevant invariant. V10 tests acceptance of the kailash-py spelling without requiring it.

### 7.3 `_max_history_size = 10000` — SHOULD ≥ 1000

> **N3-R-03 (ratification of history bound)**: Implementations MUST bound history (per N3-S-05). Implementations SHOULD set the bound to at least 1000 records per principal-dimension pair. Implementations MAY exceed 1000; the kailash-py choice of 10000 is conformant. Implementations MUST NOT set the bound below 1000 without an explicit operator override; setting it lower defeats the audit-trail purpose of `get_history`. Neither the floor nor the recommendation applies where the principal is a person: N3-S-10 says how long those records are kept.

The 1000-record floor is the suite minimum. It is sized to capture roughly one calendar quarter of normal-frequency posture transitions for an active principal at one transition per hour, which is the upper bound of an evidence-pipeline-driven evaluator. Implementations MAY size up to whatever their storage tolerates.

### 7.4 Agent-id regex `^[a-zA-Z0-9_-]+$` — MAY

> **N3-R-04 (ratification of agent-id pattern)**: Implementations MAY enforce a constrained agent-id character set such as `^[a-zA-Z0-9_-]+$`. Implementations SHOULD permit DNS-style identifiers (containing `.`) and URN-style identifiers (containing `:`) for cross-system principal naming. They MAY accept existing email-style identifiers (containing `@`) but MUST NOT issue new ones. A person's identifier MUST NOT be built from a name or contact detail. Implementations that enforce the kailash-py pattern MUST document the limitation and MUST NOT silently corrupt rejected identifiers.

The kailash-py choice was driven by SQL-injection caution; modern parameterized SQL APIs make the regex unnecessary. The spec recommends the looser character set for cross-system principal compatibility. Conformance fixtures MUST use only ASCII-alphanumeric identifiers (the intersection of all reasonable patterns) so that a stricter implementation does not fail a fixture written for a looser one.

### 7.5 SQLite WAL journal mode and 0o600 permissions — MAY

> **N3-R-05 (ratification of storage mode)**: Implementations using SQLite for the PostureStore backend MAY configure WAL journal mode and 0o600 file permissions, as kailash-py does. Implementations using PostgreSQL, MySQL, embedded KV stores, or in-memory stores MUST NOT be considered non-conforming for failing to expose WAL journal mode or POSIX file permissions. The substantive requirement is "tamper-resistant and minimally privileged storage" (N3-S-07); the implementation choice is not normative.

> **N3-S-07 (storage protection)**: Implementations MUST configure storage such that:
>
> - The store cannot be silently modified by a process outside the implementation's trust boundary.
> - Reads of the store cannot be observed by a process outside the trust boundary without authentication.
>
> The mechanisms (WAL, file permissions, database role-based access, encrypted-at-rest tablespaces, hardware enclaves) are implementation-defined. Conformance fixtures MUST NOT assume any specific mechanism.

### 7.6 `_missing_` enum aliases — MAY accept; MUST NOT require

> **N3-R-06 (ratification of enum aliases)**: Implementations MAY accept legacy posture name aliases through a Python `Enum._missing_` hook or equivalent. The kailash-py implementation accepts older posture names (e.g., `"CONTINUOUS_INSIGHT"` → `Continuous Insight`) for backward compatibility with persisted data from earlier versions. Implementations MUST NOT require alias acceptance: a conforming implementation that accepts only the canonical five-posture vocabulary is conforming.
>
> Conformance fixtures MUST use only canonical posture names (`Pseudo-Agent`, `Supervised`, `Shared Planning`, `Continuous Insight`, `Delegated`). A fixture that uses an alias is non-conforming.

### 7.7 `transition_type` column migration — MAY

> **N3-R-07 (ratification of schema migration)**: Implementations MAY perform schema migrations on the underlying storage to add columns or indexes as the implementation evolves. The kailash-py implementation includes a migration that adds a `transition_type` column to the historical schema. The migration mechanism is implementation-defined; the spec mandates only that schema changes preserve in-flight data and do not break existing chain-hash references. Conformance fixtures MUST NOT assume the existence of any specific column name beyond the public-API field set.

### 7.8 Conformance-fixture meta-rule

> **N3-R-08 (conformance-fixture meta-rule)**: A conformance fixture that fails an implementation strictly conforming to MUST and SHOULD-where-applicable is itself non-conforming. The fixture MUST be revised to match the spec text, not the other way around. This rule prevents the ratchet whereby reference-impl behaviors silently become normative through fixture inheritance.
>
> When a conflict arises between a fixture and the spec text, the spec text wins. When the spec text is ambiguous, the resolution MUST be documented as an amendment to this specification with the citation form `binding N3-R-08 from eatp/11-posture-store.md@v1.5`.

## 8. Conformance vectors

A conformant implementation MUST pass V1–V11, V13 and V14 at the **Conformant** level. V12 is a meta-test that the implementation passes them without ratifying any of the §7 choices beyond what is marked MUST.

In these vectors `AUTONOMOUS`, `CONTINUOUS` and `SUPERVISED` stand for `Delegated`, `Continuous Insight` and `Supervised`. An anchor always uses the spelling of §3.3. In V1 to V13 every principal is software: wherever a history is read or a raise is made on evidence, the store holds the description behind its registered `config_ref` (N3-S-11). Every anchor the vectors name follows the profiles of §6.5, and Appendix E gives the expected bytes for seven of them.

### V1 — put-get-roundtrip

**Inputs**: A principal `agent-001` with no recorded posture. Invoke `set_posture("agent-001", Supervised, dimension=financial, evidence=E1)` where E1 is a valid `PostureEvidence`.

**Expected**: `get_posture("agent-001", dimension=financial)` returns `Supervised`. The `set_posture` call returns a `PostureRecord` whose audit anchor identifier resolves to a record in the `posture` tier of the dispatcher.

### V2 — history-window

**Inputs**: A principal `agent-002` with five sequential transitions over a 5-day window (one per day). Invoke `get_history("agent-002", limit=3)`.

**Expected**: Returns exactly three records, in reverse chronological order (newest first). Invoking `get_history("agent-002", window=TimeRange(start=day_2, end=day_4))` returns exactly three records covering days 2, 3, and 4. Invoking `get_history("agent-002")` with no `limit` defaults to limit=100 and returns all five records.

### V3 — per-dimension-write

**Inputs**: A principal `agent-003`. Invoke `set_posture("agent-003", AUTONOMOUS, dimension=financial)` followed by `set_posture("agent-003", SUPERVISED, dimension=data_access)`.

**Expected**: `get_posture("agent-003", dimension=financial) == AUTONOMOUS`. `get_posture("agent-003", dimension=data_access) == SUPERVISED`. `get_posture("agent-003", dimension=operational)` raises `KeyError` (no fallback applies since `dimension=None` is also unset). Setting one dimension MUST NOT affect any other dimension.

### V4 — downgrade-dominance-basic

**Inputs**: A principal `agent-004` with `set_posture("agent-004", AUTONOMOUS, dimension=financial)` and `set_posture("agent-004", SUPERVISED, dimension=data_access)`. Invoke `effective_posture("agent-004", {financial, data_access})`.

**Expected**: Returns `SUPERVISED`. The cross-dimension operation evaluates at the most restrictive posture across the dimensions touched.

### V5 — downgrade-dominance-with-fallback

**Inputs**: A principal `agent-005` with `set_posture("agent-005", AUTONOMOUS, dimension=financial)` and `set_posture("agent-005", SUPERVISED, dimension=data_access)`. No `dimension=None` overall entry. Invoke `effective_posture("agent-005", {financial, operational})`.

**Expected**: Returns `SUPERVISED`. The unset `operational` dimension does NOT fall back to a system-wide default; it falls back to `principal_default(agent-005) = min(AUTONOMOUS, SUPERVISED) = SUPERVISED` per N3-EP-05. An implementation that returns `AUTONOMOUS` (because operational is "not relevant") is non-conforming. An implementation that returns the system default (e.g., Pseudo-Agent) is also non-conforming; the principal-default is the principal's own minimum, not the system's.

### V6 — effective-posture-monotonic

**Inputs**: A principal `agent-006` with `set_posture("agent-006", AUTONOMOUS, dimension=financial)`, `set_posture("agent-006", CONTINUOUS, dimension=operational)`, `set_posture("agent-006", SUPERVISED, dimension=data_access)`.

**Expected**: For each pair `A ⊆ B` of subsets of `{financial, operational, data_access}`, the implementation MUST satisfy `effective_posture("agent-006", B).autonomy_level <= effective_posture("agent-006", A).autonomy_level`. Specifically:

- `effective_posture(agent-006, {financial}) == AUTONOMOUS` (level 5).
- `effective_posture(agent-006, {financial, operational}) == CONTINUOUS` (level 4) — adding operational lowered effective.
- `effective_posture(agent-006, {financial, operational, data_access}) == SUPERVISED` (level 2) — adding data_access lowered further.

Adding a dimension can only lower or maintain the effective posture. An implementation where adding a dimension raises the effective posture is non-conforming.

### V7 — hash-anchor-algorithm-tag

**Inputs**: A `PostureEvidence` E with `hash_anchor = "eatp-v1:<hex>"` where `<hex>` is the SHA-256 hash of the JCS-canonicalized evidence (with `hash_anchor` excluded). `agent-007` is `Supervised` on `financial`, with configuration `C1` registered. Persist E via `set_posture("agent-007", Shared Planning, dimension=financial, evidence=E, basis=B)`, where B is an `EvidenceBasis` whose `evidence_ref` equals E's `hash_anchor`, whose `config_ref` is `C1`, whose `falls_to` is `Supervised` and whose other fields satisfy N3-E-08.

**Expected**: A verifier reading the stored evidence MUST recompute the JCS canonicalization, hash under SHA-256 (per the `eatp-v1` algorithm tag), and assert byte equality with the stored `hash_anchor` hex. Verification under a different algorithm (e.g., the verifier's preferred SHA-512) MUST fail; per binding D1 from `eatp/08-algorithm-identifier.md@v1.5`, the parent's algorithm determines the hash. B is not part of the evidence and does not change its hash.

### V8 — post-recovery-write-path

**Inputs**: A principal `agent-008` with current state `dimension=financial → AUTONOMOUS`, `dimension=operational → CONTINUOUS`, others unset. A `RecoveryRitualRecord` for `agent-008` was just committed (per `eatp/10-shamir-recovery.md@v1.4`). Invoke `set_posture("agent-008", SUPERVISED, kind="post-recovery")`.

**Expected**: **(a)** All five per-dimension entries for `agent-008` MUST be written to `SUPERVISED` atomically. The pre-existing `financial=AUTONOMOUS` and `operational=CONTINUOUS` entries MUST be overwritten. Any pre-existing `dimension=None` overall entry MUST also be overwritten to `SUPERVISED`. The write MUST emit anchors to BOTH the `posture` tier AND the `recovery` tier of the dispatcher (EATP-09). Both carry `reason` `post-recovery`, `from_posture` `Delegated`, `to_posture` `Supervised`, and the same `prior_postures` and `resulting_postures` (§6.5; Appendix E, fixture 3). A subsequent `effective_posture("agent-008", {financial, operational, temporal, data_access, communication})` MUST return `SUPERVISED`. An implementation that writes only the explicitly-named dimension (the literal `kind`-less behavior) is non-conforming. Cross-spec citation form: `binding D6 from eatp/10-shamir-recovery.md@v1.4`.

**(b)** Re-run (a) against a dispatcher whose `recovery` tier carries its §4.1 indefinite seal. The post-recovery write MUST **succeed**: the indefinite seal blocks `rotate()`/compaction, not the security-critical `dispatch()`, and the EATP-09 §3.4 "further restricts" escape MUST NOT be exercised against `recovery` for this emission (N3-A-04a, EATP-09 N9-S-01). A deployment that refuses the dispatch and thereby leaves `agent-008` at its pre-recovery posture is non-conforming; an implementation that reports such a refusal as an indistinguishable transient outage is non-conforming per N3-A-06.

**(c)** Re-run (a) with `dimension=communication → Pseudo-Agent` also set. After the write `communication` MUST still return `Pseudo-Agent`, as MUST `temporal` and `data_access`, which read it through the principal-default. `financial` and `operational` MUST return `SUPERVISED`. On both anchors `resulting_postures` records `Pseudo-Agent` for `communication`, `temporal` and `data_access`, and `Supervised` for the other two. Raising `communication` to `SUPERVISED` within the seven days MUST be rejected with `recovery-cooling-off-active` (N3-EP-06, N3-EP-07).

### V9 — recovery-cooling-off

**Inputs**: A principal `agent-009` whose most recent `RecoveryRitualRecord` is dated 6 days, 23 hours, 59 minutes ago. The store has `agent-009, dimension=financial → SUPERVISED`. Invoke `record_transition(TransitionResult(success=True, from_posture=SUPERVISED, to_posture=AUTONOMOUS, ...))` for `agent-009`.

**Expected**: The transition MUST be rejected with the structured error `recovery-cooling-off-active`. The error MUST carry the recovery timestamp and the earliest-permitted upgrade time. One `posture_transition_rejected` anchor records the attempt, with the same two times (§6.5; Appendix E, fixture 5). A second invocation 2 minutes later (now 7 days, 1 minute post-recovery) MUST be accepted (subject to the normal evidence-based flow). Cross-spec citation form: `binding D6 from eatp/10-shamir-recovery.md@v1.4`.

### V10 — emergency-downgrade

**Inputs**: A principal `agent-010` with `dimension=operational → CONTINUOUS`. Invoke `record_transition(TransitionResult(success=True, from_posture=CONTINUOUS, to_posture=SUPERVISED, transition_type="EMERGENCY_DOWNGRADE", dimension=operational, ...))`.

**Expected**: **(a)** The transition MUST be persisted. The implementation MUST emit anchors to BOTH the `posture` tier AND the `safety` tier with severity HIGH, per N3-A-05. Both carry `emergency` `true` (Appendix E, fixture 4). An implementation that exposes only `DOWNGRADE` (no distinct `EMERGENCY_DOWNGRADE` enum) MUST still emit the same two anchors, with `emergency` `true`, when invoked with an equivalent metadata flag. The fixture MUST accept the kailash-py spelling but MUST NOT require it. (Per N3-R-02.)

**(b)** Re-run (a) against a dispatcher whose `safety` tier is sealed at rotation and configured to restrict `dispatch()`. The `safety`-tier emission MUST NOT be silently dropped. The failure MUST be surfaced to the operator as a **retryable operational incident** naming the seal as the cause (N3-A-04a `safety`-tier extension), and MUST NOT leave the deployment permanently unable to record an emergency downgrade.

### V11 — total-order-assumption

**Inputs**: A spec-text test (no runtime fixture). Read the spec text covering N3-D-03.

**Expected**: The spec text MUST state explicitly that:

1. The current five postures are totally ordered by `autonomy_level` 1–5.
2. The `effective_posture` function relies on this total order.
3. Future amendments adding a non-totally-ordered posture MUST first amend D5 to a partial-order semilattice meet semantics.

This vector is testable in the sense that any reader can assert the three points above are present in §3.3 / §5.1 / §5.2.

### V12 — reference-impl-ratification

**Inputs**: An implementation that strictly follows MUST and SHOULD-where-applicable from §7 and does NOT inherit any kailash-py-specific behavior beyond what is marked MUST.

**Expected**: The implementation passes V1–V11, V13 and V14. Specifically:

- It uses canonical posture names only (no `_missing_` aliases). The fixtures use canonical names. ✓
- It accepts ASCII-alphanumeric agent-ids only. The fixtures use such ids. ✓
- Its history bound is at least 1000. The fixtures test up to 100 records. ✓
- It exposes `EMERGENCY_DOWNGRADE` as a distinct enum or as a metadata flag; the fixture accepts both. ✓
- Its storage backend is whatever it chooses (SQLite, PostgreSQL, in-memory for test). The fixtures do not assume backend internals. ✓
- It implements the `transition_type` column or any equivalent storage detail privately. The fixtures access only the public API. ✓

A conformance fixture that fails this implementation is itself non-conforming and MUST be revised per the meta-rule N3-R-08.

### V13 — evidence-expiry

A raise made on evidence ends with it.

**Inputs**: The deployment's maximum period is 90 days. `agent-013` is `Supervised` on `financial`, with configuration `C1` registered. It is raised to `Continuous Insight` at day 0 on evidence gathered on `C1` from day -30 to day 0, with `valid_until` at day 90 and `falls_to` `Supervised`. Each case below starts from that state unless it says otherwise.

**Expected**:

- **(a)** At day 89 `effective_posture("agent-013", {financial})` returns `Continuous Insight`. At day 91 it returns `Supervised`, with no scheduled process running, and one `evidence-ended` anchor names `period` in `metadata.cause`.
- **(b)** At day 10 configuration `C2` is registered. The next read returns `Supervised`, and the anchor names `configuration`. Registering `C1` again does not restore the raise.
- **(c)** Case (a) is repeated with the dispatcher unavailable at day 91. The read still returns `Supervised`, the failure is reported, and the anchor is written when the dispatcher returns.
- **(d)** At day 80, moving `valid_until` to day 180 with no new evidence is rejected with `evidence-not-renewed`. A `MAINTAIN` transition with `gathered_from` day 1, `gathered_to` day 80, `valid_until` day 170 and `falls_to` `Supervised` is accepted. The same transition with `gathered_from` day -10 is rejected with `evidence-not-renewed`.
- **(e)** A raise carrying evidence and no `EvidenceBasis` is rejected with `evidence-basis-missing`.
- **(f)** At day 30 the agent is raised again, to `Delegated`, on new evidence gathered from day 0 to day 30, with `falls_to` `Continuous Insight`. This is rejected with `evidence-basis-invalid`, because the earlier raise itself falls to `Supervised`.
- **(g)** From `Supervised`, a person raises the agent to `Shared Planning` with no evidence, and the deployment's policy requires none. The raise is accepted and has no `EvidenceBasis`.
- **(h)** The first raise is attempted with `valid_until` at day 91. It is rejected with `evidence-basis-invalid`, because the evidence stops counting no later than day 90.
- **(i)** At day 10 the evidence is withdrawn. The next read returns `Supervised`, and the anchor names `withdrawn`. A new raise on the same evidence is rejected with `evidence-basis-invalid`.
- **(j)** At day 10 a person moves the agent to `Delegated` with no evidence. At day 91 the read returns `Supervised`. The person then raises it to `Shared Planning` with no evidence, and the policy requires none. That raise is accepted, has no basis, and does not fall at the next read.
- **(k)** `agent-014` has only an overall entry, `Continuous Insight`, with the basis of the Inputs. At day 10 a first `financial` entry is written at `Continuous Insight` with no evidence. At day 91 `financial` returns `Supervised`.
- **(l)** After case (a) the system clock is set back to day 50. The read still returns `Supervised`.
- **(m)** `agent-015` has two entries and no overall entry: `financial` at `Delegated`, with the basis of the Inputs, and `data_access` at `Continuous Insight`, set on judgement with no basis. At day 10 a first `operational` entry is written at `Continuous Insight` with no evidence. At day 91 `operational` returns `Supervised`, because the default it replaced would have fallen (N3-EP-08).
- **(n)** At day 10 `effective_posture_until("agent-013", {financial})` returns `Continuous Insight` and day 90. When `C2` is then registered with the dispatcher unavailable, a subscribed reader is told, and the next call returns `Supervised` and `None`.
- **(o)** `agent-016` was raised from `Supervised` to `Continuous Insight` on evidence under v1.1.1. On 2027-01-10 a person moves it to `Delegated` with no evidence. At `2027-06-21T00:00:00Z` the read returns `Supervised`. In a second run, a `MAINTAIN` transition before that date, on evidence gathered since the raise and with `falls_to` `Shared Planning`, is rejected with `evidence-basis-invalid`; with `falls_to` `Supervised` it is accepted (N3-EP-10).
- **(p)** At day 91, after the fall in (a), a `DOWNGRADE` to `Shared Planning` is rejected with `posture-already-lower`, and the read still returns `Supervised`. An `EMERGENCY_DOWNGRADE` to `Supervised` is accepted, recorded as `MAINTAIN`, and emits both anchors of N3-A-05, each with `emergency` `true`. One to `Pseudo-Agent` is accepted (N3-EP-08).
- **(q)** `agent-017` has two entries and no overall entry: `financial` at `Continuous Insight`, with the basis of the Inputs, and `data_access` at `Delegated`, on evidence gathered from day -30 to day 5, with `valid_until` at day 40 and `falls_to` `Shared Planning`. At day 10 a first `operational` entry is written at `Continuous Insight` with no evidence. The `PostureRecord` lists both bases, and `effective_posture_until("agent-017", {operational})` returns `Continuous Insight` and day 40. The read returns `Shared Planning` at day 41 and `Supervised` at day 91. In a second run, a `MAINTAIN` transition of `operational` at day 35 is rejected with `evidence-basis-invalid` where `falls_to` is `Shared Planning`, and with `evidence-not-renewed` where `gathered_from` is day 3. With `gathered_from` day 5 and `falls_to` `Supervised` it is accepted, and its basis replaces both.
- **(r)** At day 91, a raise naming the `evidence_ref` of the first raise, with `gathered_to` moved to day 80 and `valid_until` to day 170, is rejected with `evidence-basis-invalid` (N3-E-08).
- **(s)** `agent-018` was raised on evidence under v1.1.1 and has no registered configuration. Registering `C1` leaves the raise in place. Registering `C2` afterwards ends it, and the anchor names `configuration` (N3-EP-10).

### V14 — a-person-is-not-judged-by-their-posture-history

**Inputs**: The deployment's maximum evidence period is 90 days. `person-021` is `Supervised` on `operational`. The registered `config_ref` is the hash of `{"version":"3","work":"payment-approval"}`. On day -31 the person was told in writing that evidence would be gathered from day -30 to day 0 for a raise to `Shared Planning`. At day 0 they are raised on it, with `valid_until` at day 90 and `falls_to` `Supervised`. `agent-022` is software. `principal-023` has a posture, and the store holds no description for it. Each case starts from that state unless it says otherwise.

**Expected**:

- **(a)** The administrator, using the highest permission there is, asks for `get_history("person-021")`, the success rate in their evidence, a comparison of them with another person, and an export of each. All are refused with `personal-record-refused`, and logged.
- **(b)** The governing body approves (a). It is still refused.
- **(c)** A verifier calls `effective_posture_until("person-021", {operational})` and receives `Shared Planning` and day 90. It receives no evidence and no earlier posture.
- **(d)** `person-021` asks for their own record. They receive the history, the evidence and who decided, with the purpose `posture-decision`.
- **(e)** The raise is attempted with no notice, and then with a notice dated day -10. Both are rejected with `evidence-not-open`.
- **(f)** At day 20 a further raise is attempted on the same evidence. It is rejected with `evidence-basis-invalid`.
- **(g)** An evaluator deciding a renewal asks for the count of actions the person approved in the last quarter. It is refused. The evaluator is given the posture now held, how long it has been held and when it ends.
- **(h)** The person contests the raise having been limited to `Shared Planning`. The record and evidence of that one transition are released for that reason, and the release is logged.
- **(i)** `get_history("principal-023")` is refused with `personal-record-refused`. The deployment then registers a configuration and supplies its description, which hashes to the `config_ref` and names a model and its version. The history is returned.
- **(j)** `get_history("agent-022")` returns the history. No anchor of `person-021`, `agent-022` or `principal-023` has a member that says whether the principal is a person.
- **(k)** A description is supplied for `person-021` that names a model. The deployment holds their signed acceptance of a post. The history is still refused.
- **(l)** At day 10 one act of `person-021` breaches a limit, and an `EMERGENCY_DOWNGRADE` to `Supervised` is accepted at once. The person is told which act it was.
- **(m)** At day 91 the evidence has been deleted, and the person's posture reads `Supervised`.
- **(n)** Before its description is supplied, `principal-023` fails verification repeatedly within an hour. A downgrade made on that pattern is accepted at once. If a record then shows that `principal-023` is a person, the decision is made again without the pattern.
- **(o)** An independent auditor is given a sample of transitions drawn at random, with no two of one person. A request by the same auditor for every transition of `person-021` is refused with `personal-record-refused`.

An implementation with a setting that lets (a) succeed is non-conforming (N3-S-09, N3-S-10, N3-S-11).

## 9. Backward compatibility

This specification adds three things that a posture store built before it will not have: (a) the `dimension` parameter, (b) `delegation_record_id` and `hash_anchor` on `PostureEvidence`, and (c) audit anchor emission via the dispatcher. New store-operation parameters are keyword-only with defaults; code that constructs `PostureEvidence` must supply `reason`. Implementations in other languages should expose an optional dimension from the start to avoid a future breaking change.

### 9.1 Existing posture databases

A SQLite store from before this specification holds posture rows without a dimension column. The migration:

1. Add a `dimension` column with `NULL` default. Treat existing rows as `dimension=None` (overall).
2. New writes targeting a specific dimension populate the column with the dimension identifier.
3. `get_posture(principal, dimension=None)` reads the row with `dimension IS NULL`.
4. `get_posture(principal, dimension=financial)` reads the row with `dimension='financial'` if it exists; otherwise applies the fallback chain (§5.2) starting from the overall entry.

This preserves all existing behavior. An old `get_posture("agent-001")` call (no dimension argument) defaults to `dimension=None` and continues to read the overall row.

### 9.2 Existing transition records

Existing transition records carry `transition_type` values from the kailash-py enum. New per-dimension transitions populate the new `dimension` column or, for legacy storage that has not migrated, encode the dimension in `metadata['dimension']`. A future migration backfills the column from metadata.

### 9.3 Conformance level transitions

| Period             | Conformance for per-dimension support                                                                       |
| ------------------ | ----------------------------------------------------------------------------------------------------------- |
| Adoption — 2027-Q4 | Conformant: per-dimension is OPTIONAL; overall posture suffices. Complete: per-dimension MUST be supported. |
| 2028-Q1 (target)   | Conformant requires per-dimension support. Overall-only implementations move to Compatible-Legacy.          |
| 2030 (target)      | Compatible-Legacy is removed. All conforming implementations support per-dimension.                         |

The migration window aligns with the suite-wide migration policy in `eatp/00-suite-conformance.md` §4.

### 9.4 Raises made before v1.2

v1.2 is not non-breaking in the sense of the paragraph that opens this section: a raise on evidence without an `EvidenceBasis` is rejected. Raises already made on evidence keep their posture until `2027-06-21T00:00:00Z` and then fall (N3-EP-10). An operator SHOULD list them well before that date. A raise is found by its history or its audit anchor, where `evidence_ref` is not `null` or where the policy then in force required evidence. The `posture` tier keeps anchors for one year by default, so the anchors of older raises may already be gone. Where the principal is a person, the list gives only the principal, the dimension and the date the raise ends (N3-S-09).

### 9.5 Anchors made before v1.3

An anchor that carries no `record_format` keeps the layout and the free-text `reason` it was signed with. A verifier checks it over the bytes as received, under N3-T-02 and `eatp/02` B-0a, and MUST NOT apply §6.5 to it. A deployment moves to the new layout once, on the witnessed adoption date of `eatp/02` B-0b.

### 9.6 Principals not yet shown to be software

On adopting v1.4, a store that holds no description for a principal treats it as a person. Its posture and every read of it stay as they were. Its history is refused, and a new raise on evidence is rejected with `evidence-not-open`, until the description is supplied (N3-S-11). Its posture can still be lowered at once, on one act or on a pattern (N3-S-10). Nothing is deleted while the question is open. An operator SHOULD supply the descriptions of its agents before adoption.

## 10. Security considerations

This section enumerates the threat models the spec defends against and the residual risks it does not eliminate.

### 10.1 Threat: posture-bypass via fallback short-circuit

**Description**: An attacker arranges for a per-dimension entry to be missing, causing the fallback chain to leak through to a permissive overall posture, which then dominates the `min` computation in `effective_posture`. The attacker thereby obtains an effective posture higher than the principal's most-restrictive earned posture across dimensions.

**Defense**: N3-EP-05 requires the principal-default for an unset dimension to be the `min` over the principal's existing per-dimension entries — NOT the overall posture and NOT a system-wide default. An unset dimension inherits the principal's most-restrictive earned posture, so missing entries cannot bypass downgrade dominance. V5 specifically tests this.

**Residual risk**: An attacker who can write to the store directly (bypassing `set_posture`) can install any posture they please. The defense rests on the store being the only write path and on storage protection (N3-S-07). A compromised database backend defeats the spec.

### 10.2 Threat: post-recovery upgrade race

**Description**: An attacker triggers a Shamir recovery for a principal they have partial control over, then immediately submits manufactured evidence to upgrade the post-recovery Supervised posture back to AUTONOMOUS within minutes. The attacker thereby converts a recovery (the most extreme trust event in the suite) into an authority laundering operation.

**Defense**: N3-EP-07 enforces a 7-day cooling-off interval between a successful recovery, by ritual or by vault restore, and any upgrade beyond Supervised. The 7-day floor is independent of evidence quality: even perfect evidence cannot upgrade within the cooling-off window. V9 tests rejection at 6d23h59m and acceptance at 7d1m.

**Residual risk**: An attacker who can manipulate the system clock can advance the apparent recovery timestamp. The defense rests on the dispatcher's signed audit anchors (which carry server-side timestamps witnessed by an external service per D4-Complete) and on the implementation reading the recovery timestamp from the audit anchor rather than from local-store state. An implementation that reads the recovery timestamp from a local field that an attacker can rewrite is non-conforming.

### 10.3 Threat: evidence forgery via canonicalization drift

**Description**: An attacker constructs `PostureEvidence` with carefully chosen fields whose JCS canonicalization happens to hash to a value the attacker has pre-computed for a different evidence payload. The attacker submits the evidence with a `hash_anchor` matching the pre-computed value, hoping the verifier uses a different canonicalization that produces the matching hash.

**Defense**: N3-E-06 mandates JCS (RFC 8785) for all evidence canonicalization. JCS is deterministic and bit-for-bit identical across implementations. Two conforming implementations cannot disagree on the canonical form. N3-E-07 mandates RFC 3339 with millisecond precision and explicit UTC offset for timestamps, eliminating the timezone-and-precision degree of freedom that would otherwise admit canonicalization drift.

**Residual risk**: An attacker who finds a SHA-256 collision on two evidence payloads can forge. SHA-256 collision-resistance is the assumption inherited from `eatp-v1`. When `eatp-v2.ml-dsa` rolls out (per `eatp/08-algorithm-identifier.md@v1.5` §3.3), the collision-resistance assumption transfers to SHAKE-256.

### 10.4 Threat: emergency-downgrade burial

**Description**: An attacker triggers an emergency downgrade for a principal under their control, hoping the emergency event is dispatched to the `posture` tier with 1-year retention rather than the `safety` tier with 7-year retention. After 1 year, the event ages out and the attacker can claim it never happened.

**Defense**: N3-A-05 mandates dual-tier emission for emergency downgrades. The `safety` tier carries 7-year retention with sealed-at-rotation semantics (per `eatp/09-tiered-audit-dispatcher.md@v1.7` §3.2). V10 tests the dual emission. An implementation that emits only to `posture` is non-conforming.

**Residual risk**: An attacker who controls the dispatcher's tier-routing decision can suppress the safety-tier emission. The defense rests on the dispatcher's tier routing being implemented correctly per EATP-09; this spec's contract is "MUST emit to both tiers", not "the dispatcher MUST route correctly". Implementations are responsible for end-to-end testing.

### 10.5 Threat: history-truncation cover-up

**Description**: An attacker who controls the principal's evaluator submits a flood of bogus transitions, exceeding the implementation's `_max_history_size` bound. Older transitions age out of the in-memory ring buffer. The attacker thereby erases evidence of the principal's earlier behavior from the queryable history.

**Defense**: This is partially defended by the audit anchor chain: every transition emits an anchor (N3-A-01) which lives in the dispatcher's per-tier chain. Even if the in-memory history truncates, the audit chain in the `posture` tier retains the record for at least 1 year (per EATP-09's tier configuration). The history is a query convenience; the audit chain is the durable record.

**Residual risk**: A query against history alone misses truncated entries. An auditor reviewing a principal's behavior MUST consult both `get_history` (recent, fast) and the dispatcher's tier export (durable, slower) to see the full picture. This applies to software only. Nobody reviews a person's behavior from either source (N3-S-09). The spec does not mandate this consultation pattern; downstream operational documentation should.

### 10.6 Threat: dimension confusion

**Description**: An attacker writes posture under a dimension identifier that resembles but does not exactly match a canonical dimension (e.g., `Financial` capitalized, or `data-access` hyphenated, or `dataAccess` camelCased). The store accepts the write under a non-canonical identifier; subsequent reads with the canonical identifier fail to find it; the write effectively becomes a no-op while appearing successful to the writer.

**Defense**: N3-D-02 forbids dimension identifiers outside the canonical five. Implementations MUST reject writes with non-canonical identifiers. The canonical identifiers are lowercase, underscore-separated where multi-word: `financial`, `operational`, `temporal`, `data_access`, `communication`. An implementation that accepts case-variant or punctuation-variant identifiers is non-conforming.

**Residual risk**: A schema-driven implementation may auto-normalize via case-folding; the spec admits this (the canonical form is what gets persisted) but the rejection contract MUST still be observable for non-canonical writes that cannot be unambiguously normalized. The boundary is fuzzy; implementations should err on the side of strict rejection.

### 10.7 Threat: cooling-off bypass via principal renaming

**Description**: An attacker triggers a recovery for principal `A`, then re-registers the principal under a new identifier `A'` claiming `A'` is a fresh principal. The new identifier has no `RecoveryRitualRecord`, so the cooling-off does not apply, and the attacker can install AUTONOMOUS for `A'` immediately.

**Defense**: This is partially defended by the lineage chain: principal renaming is itself a Delegation Record event (per EATP `02-trust-lineage-chain.md@v0.9` Element 2). A renaming that derives `A'` from `A` carries `A`'s lineage forward, including the recovery event. An evaluator that trusts a renamed principal as fresh is misreading the lineage chain.

**Residual risk**: An attacker who can register a genuinely fresh principal (not a rename) can bypass the cooling-off because the cooling-off attaches to the recovered identity, not to the human behind it. This is a known limitation of cryptographic identity: the system cannot distinguish "fresh principal from same human" from "fresh principal from different human" without out-of-band attestation. Mitigation rests on operational controls (KYC at principal registration), not on this spec.

### 10.8 Threat: ratification drift via fixture inheritance

**Description**: An organization adopting this spec downloads the kailash-py conformance fixtures and runs them against an alternative implementation. The fixtures test behaviors that this spec explicitly marks MAY (e.g., the agent-id regex, the `_missing_` aliases, the SQLite WAL mode). The alternative implementation fails the fixtures even though it conforms to the spec text.

**Defense**: N3-R-08 (the conformance-fixture meta-rule) explicitly states that a fixture failing a strictly-conforming implementation is itself non-conforming. The fixtures are revisable; the spec text is authoritative. Organizations adopting the spec MUST revise fixtures that test MAY behaviors before claiming conformance against an alternative implementation.

**Residual risk**: Organizations may not revise fixtures and may declare alternative implementations non-conforming based on legacy-fixture failures. This is a social rather than technical risk. Mitigation rests on the Foundation's conformance-test maintenance process, not on this spec.

### 10.9 Threat: post-recovery downgrade suppression via sealed-tier dispatch restriction

**Description**: An operator (or an attacker with configuration access) restricts `dispatch()` on the indefinitely-sealed `recovery` tier, citing the per-deployment right EATP-09 v1.0 §3.4 granted against any sealed tier. N3-A-04's mandatory `recovery` anchor can then never land; N3-A-06 refuses the posture write; the D6 downgrade to SUPERVISED becomes permanently unperformable. A principal that has just completed a key reconstruction — the suite's most extreme trust event — retains its full pre-recovery autonomy indefinitely, and every retry fails identically, so the suppression reads as a transient outage rather than as a defeated control.

**Defense**: N3-A-04a states the interlock: the `recovery` tier MUST accept `dispatch()` for the life of its indefinite seal, ratified upstream by EATP-09 v1.1 N9-S-01. N3-A-06 requires a seal-induced refusal to be reported distinguishably from a transient outage, so the misconfiguration is actionable rather than mistaken for an outage. V8(b) exercises the interlock; the `safety`-tier limb of N3-A-04a and V10(b) close the same shape on the N3-A-05 emergency-downgrade path.

**Residual risk**: The interlock binds the EATP-09 deployment, not the PostureStore implementation. A PostureStore facing a non-conforming dispatcher can detect and report the refusal but cannot compel acceptance; it correctly refuses to persist the posture write, so the principal's recorded posture remains stale until the dispatcher is fixed. The defense converts a silent permanent brick into a loud, attributable configuration failure — it does not make the downgrade land against a dispatcher that refuses it.

### 10.10 Limits of evidence expiry

The store ends a raise when a change of configuration is **registered**. It cannot detect a change that nobody registers, including one a supplier makes without saying so. `valid_until` is the backstop. Evidence gathered while people approved each action may also say more about the approvers than about the system; this specification does not judge whether evidence is good enough.

Two further limits follow from the rules. A clock that jumps ahead by mistake ends raises early, and the end is permanent, so a deployment SHOULD take time from a trusted source. And N3-EP-10 reaches an old raise only where some record still shows that it was made on evidence.

**One change can lower many agents at once.** Registering a new version of a model that twenty agents share lowers all twenty raised on evidence about the old one. Evidence gathered on the new version beforehand avoids the gap (§3.4).

### 10.11 Limits of the rules for a person

- **What the holder can still do.** Whoever controls the storage can read beneath the systems that refuse, and anyone can keep notes by hand. N3-S-09 forbids both uses and says what follows.
- **Repeated reads.** A reader who asks for the posture in force every day can build a series from the answers. No single answer shows it. Keeping such a series is barred by N3-S-09.
- **A false registration.** The store cannot tell that a description of software was supplied for a person. The anchor shows who supplied it.
- **Agents that work closely with one person.** An agent's record can say as much about the person who approves its actions as about the agent. The agent's history stays readable. Using it to judge that person is barred (N3-S-11), but the store cannot tell such a use from a proper one, so it cannot refuse it.
- **The purpose on an anchor.** An anchor names its subtype, and the published profile gives the purpose. Someone who holds only the anchor has to look it up. A member of its own would change the signed bytes of every posture anchor, and one present only for people would be the mark that N3-S-11 forbids.

## 11. Cross-references

- [EATP Core Thesis](https://github.com/terrene-foundation/publications/blob/main/EATP-Core-Thesis.md) (Hong, 2026b) — five trust postures, verification gradient.
- `eatp/02-trust-lineage-chain.md@v0.9` — five constraint dimensions.
- `eatp/03-operations.md@v0.6` — the four EATP operations (ESTABLISH, DELEGATE, VERIFY, AUDIT) that consume PostureStore via the verification surface (N3-A-03).
- `eatp/07-conformance.md@v0.11` — conformance-level taxonomy this spec extends.
- `eatp/08-algorithm-identifier.md@v1.5` — D1, D3 inheritance for `hash_anchor`.
- `eatp/09-tiered-audit-dispatcher.md@v1.7` — D4 inheritance for tier model and audit emission.
- `eatp/10-shamir-recovery.md@v1.4` — D6 inheritance for post-recovery write path and 7-day cooling-off.
- `eatp/12-trust-vault-key-binding.md@v1.3` — N12-RT-05: a vault restore also causes the post-recovery write, and its anchor is named in `recovery_ritual_ref` (§6.5.1).
- `kailash` on PyPI — reference implementation in `kailash/trust/posture/`.
- RFC 2119, RFC 8174 — normative keyword conventions.
- RFC 3339 — timestamp encoding.
- RFC 8785 — JSON Canonicalization Scheme (JCS).

## 12. Appendix A — Cross-suite inheritance

This spec inherits and is inherited by the following:

| Direction     | Spec                                           | Decision               | Citation form                                              |
| ------------- | ---------------------------------------------- | ---------------------- | ---------------------------------------------------------- |
| Inherits from | `eatp/08-algorithm-identifier.md@v1.5`  | D1, D3                 | `binding D1, D3 from eatp/08-algorithm-identifier.md@v1.5` |
| Inherits from | `eatp/08-algorithm-identifier.md@v1.5`  | D2a/b/c/d              | via N-suite-3                                              |
| Inherits from | `eatp/09-tiered-audit-dispatcher.md@v1.7` | D4; **N9-S-01**; §4.1 tier set and sealing policies (`posture`, `recovery`, `safety`) | `binding D4 from eatp/09-tiered-audit-dispatcher.md@v1.7`; N3-A-04a restates N9-S-01 consumer-side. **Not a D4-only consumer** — see §0 |
| Inherits from | `eatp/10-shamir-recovery.md@v1.4`         | D6                     | `binding D6 from eatp/10-shamir-recovery.md@v1.4`          |
| Owns          | this spec                                      | D5                     | `binding D5 from eatp/11-posture-store.md@v1.5`            |
| Inherited by  | PACT-04 McpGovernanceEnforcer                  | D5                     | `binding D5 from eatp/11-posture-store.md@v1.5`            |
| Inherited by  | PACT-05 ENVELOPE.md                            | D5, posture vocabulary | `binding D5 from eatp/11-posture-store.md@v1.5`            |

Per `eatp/00-suite-conformance.md` §3, citations to D5 from downstream specs MUST pin to `eatp/11-posture-store.md@v1.5`. Amendments to D5 (the effective-posture function, the fallback chain, the total-order assumption) MUST emit a follow-up amendment-issue listing every citing spec for re-validation.

## 13. Appendix B — Worked example: a full transition

This appendix illustrates the spec end-to-end with a single transition. It is non-normative; it exists to disambiguate the §3–§6 prose for implementers.

**Setup**: Principal `agent-payments-001`, currently `dimension=financial → Supervised`, all other dimensions unset. The evaluator `evaluator-cfo-team` has gathered three weeks of evidence showing 99.7% success rate across 12,000 financial decisions, 0 anomalies, and `time_at_current_posture_hours = 504` (3 weeks). The model and version the agent runs on are registered as its configuration (N3-S-08), and the deployment's maximum evidence period is 90 days.

**Step 1: Construct evidence.**

```python
evidence = PostureEvidence(
    observation_count=12000,
    success_rate=0.997,
    time_at_current_posture_hours=504.0,
    anomaly_count=0,
    source="evaluator-cfo-team",
    timestamp=datetime(2027, 5, 15, 10, 30, 0, tzinfo=UTC),
    reason="Three weeks at Supervised, 99.7% success across 12000 financial decisions, no anomalies. Recommending upgrade to Continuous Insight.",
    delegation_record_id="dr-cfo-evaluator-2027-q2",
    hash_anchor=None,  # to be filled in
)

# Compute hash_anchor.
canonical = jcs_canonicalize(evidence_without_hash_anchor)
digest = sha256(canonical)
evidence.hash_anchor = f"eatp-v1:{digest.hex()}"
# "eatp-v1:178ee6b60c2a20e471960b79a14f8aa77539f782e43d097c6c3b945f564002c6"
```

**Step 2: State what ends the raise, and invoke set_posture.**

```python
basis = EvidenceBasis(
    evidence_ref=evidence.hash_anchor,
    config_ref="eatp-v1:7aa4e68880081b7cc611218d22a18ac3a535f23075b36cfbad92ac91a53f0207",
    gathered_from=datetime(2027, 4, 24, 10, 30, 0, tzinfo=UTC),
    gathered_to=datetime(2027, 5, 15, 10, 30, 0, tzinfo=UTC),
    valid_until=datetime(2027, 8, 13, 10, 30, 0, tzinfo=UTC),   # gathered_to + 90 days
    falls_to=TrustPosture.SUPERVISED,
)

record = posture_store.set_posture(
    "agent-payments-001",
    TrustPosture.CONTINUOUS_INSIGHT,
    dimension=Dimension.FINANCIAL,
    evidence=evidence,
    basis=basis,
)
# record is a PostureRecord with audit_anchor_id pointing into the posture tier.
```

**Step 3: Audit anchor emission.** Internally, `set_posture` constructs an `AuditAnchor` for the `posture` tier (per N3-A-01) carrying:

- `event_payload`: the common members of `eatp/02` B-7(c), with `subtype="posture_transition"` and `tier="posture"`; `subject_principal="agent-payments-001"`; and `kind=null`.
- `outcome.status`: `completed`. `outcome.result`: `UPGRADE`.
- `outcome.transition_result`: `TransitionResult(success=True, from_posture=Supervised, to_posture=Continuous Insight, transition_type=UPGRADE, dimension=financial, evidence_ref=evidence.hash_anchor, reason="evidence-supported", timestamp=2027-05-15T10:45:00.000Z, basis=basis)`. The evaluator's sentence stays in the evidence and does not appear on the anchor.
- `lineage_hash`: covers the principal's chain plus the canonical-form hash of the evidence (per N3-A-02), under the anchor's own algorithm, `eatp-v1`.
- The anchor is dispatched atomically with the store write (per N3-S-03).

The signed bytes of this anchor are fixture 1 of Appendix E.

**Step 4: Verification.** A subsequent `effective_posture("agent-payments-001", {financial, operational})` returns:

1. `resolved_posture(agent-payments-001, financial) = Continuous Insight` (per-dimension entry).
2. `resolved_posture(agent-payments-001, operational)`: no per-dimension, no overall, fall through to `principal_default(agent-payments-001) = min over {financial} = Continuous Insight`.
3. `effective_posture = min(Continuous Insight, Continuous Insight) = Continuous Insight`.

A `VERIFY` operation on a workflow touching only `{financial}` evaluates at Continuous Insight. A `VERIFY` operation touching `{financial, data_access}` would force the operational evaluator to also resolve `data_access`; if `data_access` is unset and `principal_default = Continuous Insight`, the effective posture remains Continuous Insight. The downgrade-dominance machinery is fully exercised only when the principal has acquired postures across multiple dimensions with at least one downgrade.

**When the evidence ends.** If nothing is done, both reads return `Supervised` from 2027-08-13T10:30:00Z: the financial entry falls (N3-EP-08), and the unset operational dimension resolves to it. The anchor that records the fall is fixture 2 of Appendix E. The same happens earlier if a new model version is registered. To keep the posture, the evaluator gathers new evidence on the registered configuration and makes a `MAINTAIN` transition before that date (N3-EP-09).

**Step 5: Post-recovery interaction.** Suppose two months later, while the raise still stands, the principal undergoes a Shamir recovery (per `eatp/10-shamir-recovery.md@v1.4`). The recovery flow invokes `set_posture("agent-payments-001", Supervised, kind="post-recovery")`. Per N3-EP-06:

- All five per-dimension entries are written to Supervised atomically.
- The Continuous Insight financial entry is overwritten.
- Anchors emit to both `posture` tier and `recovery` tier (N3-A-04), with `reason` `post-recovery` and the postures before and after.
- For the next 7 days, any `record_transition(Supervised → Continuous Insight)` for this principal is rejected with `recovery-cooling-off-active` (N3-EP-07).

After 7 days, the normal evidence-based upgrade flow resumes. The evaluator must regather evidence at Supervised, and send a new `EvidenceBasis` with the raise (the `time_at_current_posture_hours` floor is now 168, the fresh start at Supervised). The recovery does not preserve the prior 504-hour history toward the Continuous Insight upgrade; the cooling-off period is a structural reset.

This worked example covers the full transition flow, the effective-posture computation, the audit emission, and the post-recovery interaction. Implementers should be able to pattern-match their code against each step.

## 14. Appendix C — Why D5 cannot be a simpler rule

This appendix is non-normative. It exists to forestall a recurring objection during review: "Can we just take the min over the per-dimension entries and skip the fallback chain?"

The short answer is no, because the spec must handle three distinct cases:

1. **Principal with all five dimensions explicitly set.** The simple `min` over the five entries is the right answer. No fallback needed.
2. **Principal with overall posture only and no per-dimension entries.** Every dimension resolves to overall via step 2 of the fallback chain. The `min` over five identical values is overall. The simple-rule advocate would say "just return overall" but that breaks (3).
3. **Principal with mixed coverage (some per-dimension entries, some not, possibly an overall).** This is the case the simple rule cannot handle. If unset dimensions fall through to overall, an unset dimension could leak a permissive overall through the `min`. If unset dimensions fall through to a system-wide default, the principal-default test V5 fails because the system default is more permissive than the principal's earned postures. The only consistent rule is: unset dimensions fall through to the principal's own per-dimension minimum.

The fallback chain (per-dimension → overall → principal-default) and the principal-default formula (min over entered dimensions) together produce a function that is monotonic in the dimension set (V6), preserves downgrade dominance under partial coverage (V5), and reduces to the simple `min` when all five dimensions are explicitly set. No simpler rule satisfies all three properties.

The principal-default falling back to the system default only when `entered_dimensions(p)` is empty handles the brand-new-principal case. A principal with no recorded posture and no recorded transitions has only the system default to fall back on; the system-default ceiling at Shared Planning (N3-D-04) prevents accidental high-autonomy bootstrap.

A reviewer who finds the fallback chain ugly is invited to propose an alternative that passes V4, V5, V6, and V8 simultaneously. To date, no such alternative has been found.

## 15. Appendix D — Migration runbook for kailash-py

This appendix is non-normative and operational. It exists to assist organizations migrating an existing kailash-py PostureStore deployment to this specification.

### 15.1 Phase 0: assess

Before any code change:

1. Inventory the deployed PostureStore implementations. List backend (SQLite, PostgreSQL, in-memory), schema version, row count, and approximate evidence-record count.
2. Identify the dispatcher (EATP-09) deployment. If no dispatcher is deployed, this migration MUST be paired with an EATP-09 deployment; posture transitions cannot conform to N3-A-01 without a dispatcher.
3. Identify whether a Shamir recovery flow (EATP-10) is in use. If yes, the post-recovery write path (N3-EP-06) MUST be exercised in staging before production migration.

### 15.2 Phase 1: extend evidence schema

1. Add `reason: str` field to `PostureEvidence` (mandatory). Existing call sites that construct evidence without `reason` MUST be updated to provide one. Default fixture: `reason="legacy migration: original transition evidence"` for backfill of existing rows.
2. Add `delegation_record_id: Optional[str]` field. Defaults to `None`; existing rows leave it `None`.
3. Add `hash_anchor: Optional[str]` field. Defaults to `None`; existing rows leave it `None`. Future writes SHOULD populate.
4. Update validation per N3-E-02: reject construction with `success_rate ∈ [0,1]` violations, NaN, infinity, future timestamps beyond 5 minutes.

### 15.3 Phase 2: extend store schema

1. Add `dimension` column to the posture table with NULL default. Existing rows have `dimension IS NULL` (overall).
2. Add `dimension` index for `(principal, dimension)` composite lookup.
3. Add `kind` column to the transition table with NULL default. Existing rows have `kind IS NULL`.
4. Verify migration on a copy of production data; assert row count preserved, `get_posture(principal)` continues to return the overall posture for pre-migration rows.

### 15.4 Phase 3: implement effective_posture

1. Implement `effective_posture(principal, dimensions)` per §5. Unit-test against V4, V5, V6.
2. Wire `effective_posture` into the VERIFY operation (per N3-A-03). The verification gradient computation MUST consume `effective_posture`, not single-dimension lookups.

### 15.5 Phase 4: implement audit emission

1. Wire `set_posture` and `record_transition` to dispatch to the `posture` tier of the configured dispatcher. Verify atomicity: dispatcher unavailability MUST cause `set_posture` to fail, not silently persist.
2. Wire emergency downgrades to dual-tier (`posture` + `safety`) per N3-A-05. Test V10.
3. Wire post-recovery writes to dual-tier (`posture` + `recovery`) per N3-A-04. Test V8.
4. Build every anchor in the layout of §6.5, with a code as `reason`, and check it against Appendix E. Record the adoption date as `eatp/02` B-0b requires.

### 15.6 Phase 5: implement cooling-off

1. Implement N3-EP-07 cooling-off check. The check reads the most recent `RecoveryRitualRecord` or vault restore anchor (§6.5.1) from the dispatcher's `recovery` tier (not from local store state) per the §10.2 mitigation.
2. Test V9 with timestamps at 6d23h59m, 7d, and 7d1m.

### 15.7 Phase 6: implement evidence expiry (v1.2)

1. Add `EvidenceBasis`, the `basis` parameter and the three operations of §3.1. Set and publish the maximum evidence period.
2. Register the configuration of every principal raised on evidence. List raises already made on evidence and renew those to be kept before 21 June 2027 (N3-EP-10).
3. Apply N3-EP-08 at every read. Test V13, including the cases where the dispatcher is unavailable.
4. Move every reader that caches postures to `effective_posture_until`.
5. Supply the description behind each agent's `config_ref`, and build and test the refusals of N3-S-09 (v1.4). Test V14.

### 15.8 Phase 7: declare conformance

1. Run V1–V14 against the migrated deployment.
2. Document any §7 MAY ratifications the deployment has chosen (e.g., agent-id regex enforcement, 10000 history bound).
3. Publish a conformance report citing this spec at `eatp/11-posture-store.md@v1.5`.

The migration runbook above is illustrative. Organizations with non-kailash-py deployments will follow a similar structure with implementation-specific differences. The phases (assess, extend schemas, implement function, implement audit, implement cooling-off, implement evidence expiry, declare) are stable across implementations.

## 16. Appendix E — Golden fixtures

These fixtures are normative. Each is the exact JCS (RFC 8785) form of one anchor in native framing (`eatp/02` B-7(a)), before the signature is attached. Every character is ASCII, so the text shown is the signed bytes, with no line break at the end. An implementation given the same values MUST produce the same bytes. Each fixture stands alone; they do not describe one history.

**Fixed values.** `signer_delegate_id` is `delegate:posture-store-00`. `lineage_hash` (`3333…`), `previous_anchor_hash` (`4444…`) and `recovery_ritual_ref` (`5555…`) are placeholders. The `config_ref` values are the `eatp-v1` hashes of two example descriptions, in JCS form:

| Description | `config_ref` |
| --- | --- |
| `{"model":"example-model","version":"1.0"}` | `eatp-v1:7aa4e68880081b7cc611218d22a18ac3a535f23075b36cfbad92ac91a53f0207` |
| `{"model":"example-model","version":"2.0"}` | `eatp-v1:1f4f3af4ec7b61b2a43b3effbb1c7e651c768c3cee9cabdd73d3f06ee4c6d331` |

**The evidence.** `evidence_ref` is the `eatp-v1` hash of the evidence of Appendix B. Its JCS form, without `hash_anchor`, is:

```json
{"anomaly_count":0,"delegation_record_id":"dr-cfo-evaluator-2027-q2","metadata":{},"observation_count":12000,"reason":"Three weeks at Supervised, 99.7% success across 12000 financial decisions, no anomalies. Recommending upgrade to Continuous Insight.","source":"evaluator-cfo-team","success_rate":0.997,"time_at_current_posture_hours":504,"timestamp":"2027-05-15T10:30:00.000Z"}
```

Its `evidence_ref` is `eatp-v1:178ee6b60c2a20e471960b79a14f8aa77539f782e43d097c6c3b945f564002c6`.

**Both framings.** The same values in substrate framing (`eatp/02` B-7(b)) give the second and third hashes. The hash of a native anchor is the hash of its signed bytes. The hash of a substrate anchor also covers `previous_anchor_hash` (B-7(b-bis)); the same placeholder is used.

| # | Subtype and case | Tier | Native: bytes, SHA-256 of the signed bytes, which is the anchor hash | Substrate: bytes, SHA-256 of the signed bytes | Substrate: anchor hash |
| --- | --- | --- | --- | --- | --- |
| 1 | `posture_transition`: a raise on evidence | `posture` | 1445, `b45f0ac70fe6a5984395db09aa687959df3fb0faf334c70ed1ea4a6626384be0` | 1373, `c06dea7ded5dad5395e09a07def387b92d548dfa008e25af42ffb93066d66b43` | `777f8dba7f3477da5a3dd5a4d7cfe0488c84aae57400dc3124f783e9e3de9d4e` |
| 2 | `posture_transition`: the end of that evidence | `posture` | 1174, `90bd7b97f848ed1bfd8fba9a18d68e5c92d25f5f738753e43c84721e884ae54b` | 1102, `a57863583ad4f3bf7d4ece7b4842d6001fe89ecb92d6b830805381ba9eec6e10` | `9ba6a711bc2ec2b2a61ea09873b798ea352846ea945a9891637f006503667a90` |
| 3 | `posture_transition`: after a recovery | `recovery` | 1431, `0ff838ae2ad717cb2abbae8658265ebdc09263e9e5bfc1a1a27c55fbae9d3ff2` | 1359, `1e6ccbbee66c83f77c8861571b610361df2daf9511ee53c32d933e663361897b` | `32d52db3f9aef0d85bd5459f4164b74ddff5dfa1d77368398a9eeef4d7a81cfe` |
| 4 | `posture_transition`: an emergency downgrade | `safety` | 1062, `b1f748aeadb818307fb21d3254009e2d17a632a3e1ace0c855213118f33a6ad1` | 990, `0d3a5e8ada7158cf2eb0d8191cc247ecaba80e50c6e36eb60abe986facf9f7de` | `3b82d406b492d1321fdda65567dae68705c7fa532a8c68490a7164c7358755be` |
| 5 | `posture_transition_rejected`: a raise refused in the cooling-off interval | `posture` | 1159, `0d0eb0e9ae2ee7558de69fc4b6f8e62ff68a85cdf7d73f46e1d35e5f821734d1` | 1087, `f80b0107d3a6ae39ec3e12160486292eca12517da677eb14bef3a74c17600606` | `a8a0840202c3fc62dc98a3a3ea74d044474b2119a8ec846c8711be6a2605fa80` |
| 6 | `posture_configuration_registered`: a configuration registered | `posture` | 1044, `d876797c30e97bb6d236beec149c4f5d8e09ccca3a8497b999758babb4c9c7e2` | 972, `e213a52b86d0698cce0f06bdcca27f5439cdfbcb27fddf7de93c606b14bafe76` | `3c2da64b574f81aa262a2600f45db5f89e8497ebf01426a3e78a804cd7729989` |
| 7 | `posture_evidence_withdrawn`: evidence withdrawn | `posture` | 944, `9c0fbb0204d297277613b14debef7eb9189d1ae13bd4e7a7c9fe7bd4a1e42d62` | 872, `a9010f76b79c3546736b3c527b5682d5e4c687de1b9026d87ac9c1d546656e95` | `d5a3c38c8ef35917266dacecbadf2e98c400738e311b8a7a8b0b08bb59e98d86` |

Fixture 3 is the `recovery` anchor of its pair and fixture 4 the `safety` anchor. The other anchor of each pair differs in `tier` and in the members that identify or place it.

**Fixture 1.** `posture_transition`: a raise on evidence.

```json
{"alg_id":"eatp-v1","event_payload":{"kind":null,"principal_ref":"genesis:example-00/delegation:dr-cfo-evaluator-2027-q2","record_format":"eatp-record-1","severity":null,"subject_principal":"agent-payments-001","subtype":"posture_transition","tier":"posture","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/05/15/00001","outcome":{"result":"UPGRADE","status":"completed","transition_result":{"basis":{"config_ref":"eatp-v1:7aa4e68880081b7cc611218d22a18ac3a535f23075b36cfbad92ac91a53f0207","evidence_ref":"eatp-v1:178ee6b60c2a20e471960b79a14f8aa77539f782e43d097c6c3b945f564002c6","falls_to":"Supervised","gathered_from":"2027-04-24T10:30:00.000Z","gathered_to":"2027-05-15T10:30:00.000Z","valid_until":"2027-08-13T10:30:00.000Z"},"blocked_by":null,"dimension":"financial","evidence_ref":"eatp-v1:178ee6b60c2a20e471960b79a14f8aa77539f782e43d097c6c3b945f564002c6","from_posture":"Supervised","metadata":{},"reason":"evidence-supported","success":true,"timestamp":"2027-05-15T10:45:00.000Z","to_posture":"Continuous Insight","transition_type":"UPGRADE"}},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:posture-store-00","timestamp":"2027-05-15T10:45:00Z","transaction_id":"txn-2027-05-15-00001","type":"audit_anchor","witnesses":[]}
```

**Fixture 2.** `posture_transition`: the end of that evidence.

```json
{"alg_id":"eatp-v1","event_payload":{"kind":null,"principal_ref":"genesis:example-00/delegation:posture-store-01","record_format":"eatp-record-1","severity":null,"subject_principal":"agent-payments-001","subtype":"posture_transition","tier":"posture","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/08/13/00002","outcome":{"result":"DOWNGRADE","status":"completed","transition_result":{"blocked_by":null,"dimension":"financial","evidence_ref":null,"from_posture":"Continuous Insight","metadata":{"cause":"period","ended_at":"2027-08-13T10:30:00.000Z","evidence_ref":"eatp-v1:178ee6b60c2a20e471960b79a14f8aa77539f782e43d097c6c3b945f564002c6"},"reason":"evidence-ended","success":true,"timestamp":"2027-08-13T10:42:07.250Z","to_posture":"Supervised","transition_type":"DOWNGRADE"}},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:posture-store-00","timestamp":"2027-08-13T10:42:07Z","transaction_id":"txn-2027-08-13-00002","type":"audit_anchor","witnesses":[]}
```

**Fixture 3.** `posture_transition`: after a recovery.

```json
{"alg_id":"eatp-v1","event_payload":{"kind":"post-recovery","principal_ref":"genesis:example-00/delegation:posture-store-01","prior_postures":{"communication":null,"data_access":null,"financial":"Delegated","operational":"Continuous Insight","overall":null,"temporal":null},"record_format":"eatp-record-1","recovery_ritual_ref":"sha256:5555555555555555555555555555555555555555555555555555555555555555","resulting_postures":{"communication":"Supervised","data_access":"Supervised","financial":"Supervised","operational":"Supervised","overall":null,"temporal":"Supervised"},"severity":null,"subject_principal":"agent-008","subtype":"posture_transition","tier":"recovery","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/06/01/00003","outcome":{"result":"DOWNGRADE","status":"completed","transition_result":{"blocked_by":null,"dimension":null,"evidence_ref":null,"from_posture":"Delegated","metadata":{},"reason":"post-recovery","success":true,"timestamp":"2027-06-01T09:00:00.000Z","to_posture":"Supervised","transition_type":"DOWNGRADE"}},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:posture-store-00","timestamp":"2027-06-01T09:00:00Z","transaction_id":"txn-2027-06-01-00003","type":"audit_anchor","witnesses":[]}
```

**Fixture 4.** `posture_transition`: an emergency downgrade.

```json
{"alg_id":"eatp-v1","event_payload":{"emergency":true,"kind":null,"principal_ref":"genesis:example-00/delegation:posture-store-01","record_format":"eatp-record-1","severity":"HIGH","subject_principal":"agent-010","subtype":"posture_transition","tier":"safety","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/06/02/00004","outcome":{"result":"EMERGENCY_DOWNGRADE","status":"completed","transition_result":{"blocked_by":null,"dimension":"operational","evidence_ref":null,"from_posture":"Continuous Insight","metadata":{},"reason":"trust-violation","success":true,"timestamp":"2027-06-02T09:00:00.000Z","to_posture":"Supervised","transition_type":"EMERGENCY_DOWNGRADE"}},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:posture-store-00","timestamp":"2027-06-02T09:00:00Z","transaction_id":"txn-2027-06-02-00004","type":"audit_anchor","witnesses":[]}
```

**Fixture 5.** `posture_transition_rejected`: a raise refused in the cooling-off interval.

```json
{"alg_id":"eatp-v1","event_payload":{"earliest_upgrade_at":"2027-06-08T09:00:00Z","principal_ref":"genesis:example-00/delegation:dr-cfo-evaluator-2027-q2","record_format":"eatp-record-1","recovery_timestamp":"2027-06-01T09:00:00Z","severity":null,"subject_principal":"agent-009","subtype":"posture_transition_rejected","tier":"posture","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/06/08/00005","outcome":{"result":"recovery-cooling-off-active","status":"refused","transition_result":{"blocked_by":"recovery-cooling-off-active","dimension":"financial","evidence_ref":null,"from_posture":"Supervised","metadata":{},"reason":"recovery-cooling-off-active","success":false,"timestamp":"2027-06-08T08:59:00.000Z","to_posture":"Delegated","transition_type":"UPGRADE"}},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:posture-store-00","timestamp":"2027-06-08T08:59:00Z","transaction_id":"txn-2027-06-08-00005","type":"audit_anchor","witnesses":[]}
```

**Fixture 6.** `posture_configuration_registered`: a configuration registered.

```json
{"alg_id":"eatp-v1","event_payload":{"config_ref":"eatp-v1:1f4f3af4ec7b61b2a43b3effbb1c7e651c768c3cee9cabdd73d3f06ee4c6d331","effective_at":"2027-07-01T08:00:00.000Z","previous_config_ref":"eatp-v1:7aa4e68880081b7cc611218d22a18ac3a535f23075b36cfbad92ac91a53f0207","principal_ref":"genesis:example-00/delegation:posture-store-01","record_format":"eatp-record-1","registered_by":"role-model-operations","severity":null,"subject_principal":"agent-payments-001","subtype":"posture_configuration_registered","tier":"posture","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/07/01/00006","outcome":{"result":"configuration_registered","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:posture-store-00","timestamp":"2027-07-01T08:00:01Z","transaction_id":"txn-2027-07-01-00006","type":"audit_anchor","witnesses":[]}
```

**Fixture 7.** `posture_evidence_withdrawn`: evidence withdrawn.

```json
{"alg_id":"eatp-v1","event_payload":{"effective_at":"2027-07-02T08:00:00.000Z","evidence_ref":"eatp-v1:178ee6b60c2a20e471960b79a14f8aa77539f782e43d097c6c3b945f564002c6","principal_ref":"genesis:example-00/delegation:dr-cfo-evaluator-2027-q2","record_format":"eatp-record-1","severity":null,"subject_principals":["agent-payments-001"],"subtype":"posture_evidence_withdrawn","tier":"posture","verification_level":null,"withdrawn_by":"evaluator-cfo-team"},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/07/02/00007","outcome":{"result":"evidence_withdrawn","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:posture-store-00","timestamp":"2027-07-02T08:00:01Z","transaction_id":"txn-2027-07-02-00007","type":"audit_anchor","witnesses":[]}
```
