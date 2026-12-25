# EATP Suite Conformance

**Status:** Published; v1.2 amendment (supersedes v1.1.1)
**Version:** 1.2
**Date:** 2026-12-24
**Supersedes:** v1.1.1 (2026-12-23), v1.1 (2026-12-23), v1.0.2 (2026-12-23), v1.0.1 (2026-08-25), v1.0 (2026-06-15)
**License:** CC BY 4.0
**Editor:** Dr. Jack Hong, Terrene Foundation

---

## 0. Conventions

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** in this document are to be interpreted as described in BCP 14 [RFC 2119] [RFC 8174] when, and only when, they appear in all capitals, as shown here.

This document defines three conformance levels, consistent with the rest of the EATP suite:

- **Compatible-Legacy** — an implementation that interoperates with the suite but relies on transitional allowances (for example, implicit-v1 record acceptance) that are scheduled for removal. Compatible-Legacy is a time-bounded sub-conformance, not an end state.
- **Conformant** — an implementation that satisfies every suite-level MUST in force at its target EATP version, with no reliance on removed transitional allowances.
- **Complete** — a Conformant implementation that additionally satisfies every suite-level SHOULD and supports the OPTIONAL sub-conformances (for example, the FailAudited Operator Override) where its deployment context calls for them.

### 0.1 What this document is

This is a **thin, normative** document. It does **not** redefine any decision. Each suite-level invariant below is **owned** by exactly one finalized spec (or, for co-owned invariants, by a named set of finalized specs). This document restates those invariants with binding force, pins the owning spec's version, and states the suite-wide policies and citation rules that hold across all EATP specifications.

Where this document and an owning spec appear to differ in phrasing, **the owning spec governs**. This document MUST NOT be read as relaxing, broadening, or otherwise re-defining any owned decision.

### 0.2 Citation form

Every normative restatement below cites its owning decision in the form:

> **binding D<n> from <spec>@<version>**

For example, _binding D1 from `eatp/08-algorithm-identifier.md@v1.5`_. The version suffix is mandatory; see §3 (Cross-spec citation-versioning rule).

### 0.3 Errata summary (v1.0.1)

v1.0.1 is a **restatement-fidelity erratum** over v1.0. It originates no requirement, registers nothing, and changes no owned decision — consistent with §1's "no requirement originates here". It corrects one place where this document's restatement bound **more narrowly than the clause it restates**, which is the one failure mode a thin restating document can produce on its own.

| Erratum | Defect in v1.0 | Resolution in v1.0.1 |
| --- | --- | --- |
| **E1** (N-suite-4 restated narrower than both co-owners) | §2.7 read _"under any unavailability, the middleware **MUST** return a `Blocked` decision."_ Both co-owning specs permit `Held` as a conformant FailClosed variant: `pact/04` **N4-23** calls it _"a conformant variant of FailClosed"_ and its §8 V7 requires a conformance test to accept either variant on the same input; `interoperability/02` §3.2 (N6) requires an interrupted call to be treated as **HELD or BLOCKED** per the configured fail-closed policy. A Held-configured enforcer therefore satisfied both owning specs and failed the suite-level restatement — and the restatement is what a conformance test suite is directed to cite. | §2.7 reads `Blocked` **or** `Held`, with `MUST NOT` auto-approve stated explicitly, and a scope note recording that this narrows nothing: the protected invariant (no silent fail-open) is unchanged, the variant is recorded in `fail_closed_variant`, and its reason code `engine_unavailable_held` remains owned by the N4-21 enumeration. |

**Why this is an erratum and not an amendment.** §0.1 already provides that "where this document and an owning spec appear to differ in phrasing, the owning spec governs", so no conformant implementation was ever obliged to follow the narrower reading. What v1.0 cost was not correctness but **decidability**: a test-suite author reading the suite-level citation target had to discover the owning clause to learn that the text in front of them was the weaker one. Consumers of this document re-pin `@v1.0` → `@v1.0.1` as a suffix-only hygiene bump; §4 (migration policy), §2.1–§2.6 and Appendix A are untouched, so no citation of those surfaces requires re-validation.

**Also carried in v1.0.1.** The EATP-10 citations in §2.6 and Appendix A are re-pinned `@v1.1.1` → `@v1.2` following EATP-10's v1.2 amendment. That re-pin is suffix-only and its basis is recorded at §3.3; it forces no re-validation of N-suite-7.

### 0.4 Errata summary (v1.0.2)

A restatement-fidelity erratum over v1.0.1. It originates no requirement.

| Erratum | Defect in v1.0.1 | Resolution in v1.0.2 |
| --- | --- | --- |
| **E2** (N-suite-7 restated without its exception) | §2.6 set every dimension to SUPERVISED after a recovery. `eatp/10` v1.3 amends N8-PO-01: a dimension that reads `Pseudo-Agent` stays there, because SUPERVISED would raise it. | §2.6 states the exception. |

Only N-suite-7 (§2.6) changes, with the upstream pins recorded at §3.3. A citation of any other section re-pins `@v1.0.1` → `@v1.0.2` suffix-only. EATP-06 and EATP-07, which keep no §0.2, cite §2.4 (N-suite-5) alone; its rule is unchanged, so their versions do not move.

### 0.5 Amendment summary (v1.1)

A MINOR amendment over v1.0.2. It follows two owning decisions that changed. It originates no requirement.

| Change | Gap in v1.0.2 | Resolution in v1.1 |
| --- | --- | --- |
| **E3** (N-suite-2 did not reach a parent whose link is outside its signature) | `eatp/08` v1.2 amends **D1** for an Audit Anchor that carries `record_format`. In substrate framing, the hash of such a parent covers its own prior link as well as its signed object. §2.2 named only the parent's algorithm and canonical form. | §2.2 states what the hash covers. |
| **E4** (N-suite-4 restated wider than its owner) | `pact/04` v1.7 amends **D7**. Where the content-hash key cannot be used, the decision is `Blocked` in every `FailureMode`. §2.7 allowed `Held` for any unavailability, and `FailAudited` where the engine was also unavailable. | §2.7 states the exception. |
| **E5** (N-suite-1 and substrate framing) | §2.1 read as if `alg_id` must be the literal first field of every record. In substrate framing it sits at `event_payload.alg_id` (`eatp/02` B-7(b)), and `eatp/08` §8 already holds that a pinned position satisfies D3 there. | §2.1 says so in its scoping note. |

N-suite-3, N-suite-5, N-suite-6, N-suite-7 and the migration policy of §4 were read against their amended owners and stand word for word. The basis for each is in §3.3.

**Amendment-issue** (per §3.2). Citing specifications requiring re-validation: EATP-06, EATP-07, PACT-01, PACT-02, PACT-04, PACT-05 and MCP-02. Of these, PACT-02 cites N-suite-4, PACT-04 and MCP-02 co-own it, and the others cite sections that do not change.

### 0.6 Errata summary (v1.1.1)

A PATCH erratum over v1.1. It originates no requirement and changes none.

| Erratum | Defect in v1.1 | Resolution in v1.1.1 |
| --- | --- | --- |
| **E6** (what a sentence refers to) | §2.7 limited the rule on the content-hash key with "This governs a first verdict". A reader could take that to exempt a confirmation from failing closed. | §2.7 names the rule it limits and points to `pact/04` N4-10. |

Only that sentence of §2.7 changes, with the upstream pins of §3.3. A citation re-pins `@v1.1` → `@v1.1.1` suffix-only.

### 0.7 Amendment summary (v1.2)

A MINOR amendment over v1.1.1. It follows an owning decision that changed, and originates no requirement.

| Change | Gap in v1.1.1 | Resolution in v1.2 |
| --- | --- | --- |
| **E7** (N-suite-3 refused every upgraded chain) | `eatp/08` v1.3 amends **D2a**. A record without `alg_id` is refused only where a v2 record comes before it, or where its position is unknown and the trust store holds a v2 record. §2.3 refused it wherever the trust store held one. It also left out that the date of the chain head must be witnessed. | §2.3 restates all three conditions. |

Only N-suite-3 (§2.3) changes, with the upstream pins of §3.3.

**Amendment-issue** (per §3.2). Citing specifications requiring re-validation: EATP-06, EATP-07, PACT-01, PACT-02, PACT-03, PACT-04, PACT-05, PACT-06, PACT-07 and MCP-02. Of these, PACT-05 and MCP-02 refer to N-suite-3. EATP-11 refers to it too, without a version.

---

## 1. Scope

This document is the home of the seven **suite-level** normative claims (N-suite-1 through N-suite-7). It states them as normative statements with binding citations, so that downstream specs and conformance test suites can cite them with binding force.

A suite-level invariant that is written down only in advisory text cannot be cited normatively: the citation points at text that binds nobody. Each invariant is therefore stated here once, against the clause that owns it. In this document, to *hoist* an invariant is to restate an owned clause at suite level in this way.

In scope:

- Normative restatement of N-suite-1 .. N-suite-7, each version-pinned to its owning decision.
- The suite-level migration policy (implicit-v1 sunset schedule).
- The suite-level cross-spec citation-versioning rule.

Out of scope:

- Re-definition of any owned decision. This document points; the owning specs define.
- New requirements. No requirement originates here; every MUST below is a restatement of an owned MUST.

---

## 2. Suite-level normative invariants (N-suite-1 .. N-suite-7)

Each invariant is stated once, normatively, with its owning citation. The owning spec is authoritative for the full normative text, worked examples, and conformance vectors; this document carries the binding restatement and the suite-wide cross-reference.

**Ordering note.** The invariants are presented **grouped by owning spec**, not in N-suite numeric order: the three EATP-08-owned claims (N-suite-1, -2, -3) are clustered first (§2.1–§2.3), then the single-owner claims from EATP-09/11/10 (N-suite-5, -6, -7; §2.4–§2.6), then the co-owned N-suite-4 (§2.7). Appendix A lists the same invariants in strict numeric order; the two orderings are equivalent and differ only in presentation.

### 2.1 N-suite-1 — Wire-format precedence: `alg_id` is the first field

In the canonical encoding of any signed record that carries an `alg_id` field, the `alg_id` field **MUST** be the first field. This positioning is normative, not incidental.

> **Owned by:** _binding D3 from `eatp/08-algorithm-identifier.md@v1.5`_ — §3.2 (Canonical-form precedence).

**Suite scoping note.** The "first field" rule applies to the canonical encoding of records that **carry** `alg_id`. Records produced **before** an implementation's adoption date legitimately lack the field (implicit-v1; see §2.3 and §4) and are governed by the backward-compatibility rules rather than by this precedence rule. D3 holds for as long as `alg_id` is the chosen field name; a future field rename does not silently inherit the precedence guarantee.

An Audit Anchor signed in substrate framing (`eatp/02-trust-lineage-chain.md@v0.9` B-7(b)) carries `alg_id` at `event_payload.alg_id`. It satisfies D3 by that pinned position and not by the literal first field, as `eatp/08` §8 states.

### 2.2 N-suite-2 — Parent's algorithm and canonical form

When a record `R` references a parent `P` by hash, the parent's hash **MUST** be computed under (1) the parent's `alg_id`, NOT `R`'s, and (2) the parent's canonical form, NOT `R`'s. Where `P` is an Audit Anchor that carries `record_format`, the hash **MUST** cover what `eatp/02-trust-lineage-chain.md@v0.9` B-7(b-bis) states: in native framing the signed bytes, and in substrate framing the anchor's own prior link as well as its signed object. This rule applies to every chained-hash field (by convention: `chain_ref`, `previous_anchor_hash`, `prior_state_hash`).

> **Owned by:** _binding D1 from `eatp/08-algorithm-identifier.md@v1.5`_ — §3.4 (Parent's-algorithm-and-canonical-form rule), with worked example at §3.4.1 and conformance vector V3.

**Suite scoping note.** Two implementations that disagree on the parent's canonical form produce different chain hashes for identical inputs; stating both the parent's algorithm AND its canonical form is what makes cross-implementation chain verification deterministic.

### 2.3 N-suite-3 — Dated implicit-v1 acceptance, bounded by adoption date and signed-witness markers

A record without an `alg_id` field **MAY** be accepted as `eatp-v1` only if **ALL** of:

1. the record's chain head is dated before the adoption date, **AND**
2. that date is independently witnessed, **AND**
3. no v2 record from this principal-chain comes before the record in the hash chain. `eatp/08` §4.1 says how the position is shown, also in a chain that ended before the upgrade. Where the record's position is unknown, the verifier's trust store must contain no v2 record from this principal-chain.

The adoption-date marker and the first-v2 marker consulted by this rule **MUST** be signed by the verifier or by an external witness. A locally-remembered marker is **NOT** sufficient evidence, because an attacker who tampers with the local store could forge first-contact.

> **Owned by:** _binding D2a from `eatp/08-algorithm-identifier.md@v1.5`_ — §4.1 (dated acceptance); _binding D2b from `eatp/08-algorithm-identifier.md@v1.5`_ — §4.2 (mandatory post-adoption emission); _binding D2c from `eatp/08-algorithm-identifier.md@v1.5`_ — §4.3 (witnessed adoption marker); _binding D2d from `eatp/08-algorithm-identifier.md@v1.5`_ — §4.5 (pre-registry explicit form).

**Suite scoping note.** This invariant combines the adoption-date bound (D2a) and the witnessed-marker bound (D2c), and is reinforced by the monotonic-upgrade rule (D2b) under which a verifier MUST NOT accept an implicit-v1 record that comes after a v2 record from the same principal-chain. An older implicit-v1 record at the start of a chain that has since moved to `alg_id` stays acceptable.

**D2d scoping note (added at the EATP-08 v1.1 re-pin).** The legacy corpus this invariant bounds is **two** populations, not one. (1) The **no-field implicit-v1** record (no `alg_id` at all), rescued by D2a/D2b/D2c above. (2) The **pre-registry explicit form** (D2d, EATP-08 §4.5): a record carrying the deprecated literal `ed25519+sha256` in **either** the signed nested-object `alg_id` encoding **or** the unsigned-`algorithm`-metadata encoding. These two D2d encodings are **exhaustive**: a bare top-level `alg_id` string whose value is `ed25519+sha256` is **NOT** a D2d form and **MUST** be rejected with `unsupported-algorithm` (the EATP-08 v1.1.1 erratum clarification). D2d reuses the same witnessed-and-dated machinery (D2a/D2c) and the same §7.2 sunset as the no-field population, and adds the errors `pre-registry-form-after-sunset` and `alg-id-shape-mismatch`. At the suite level, the migration policy of §4 sunsets **both** populations jointly; a verifier MUST apply the N-suite-3 adoption-date and signed-witness bounds to a D2d record exactly as it does to a no-field implicit-v1 record.

### 2.4 N-suite-5 — Audit-anchor dispatch mediation

Every Audit Anchor created by an EATP-conformant implementation **MUST** be enrolled into a chain via an `AuditDispatcher.dispatch()` call. Direct writes to the underlying storage that bypass `dispatch()` **MUST NOT** be considered conformant.

> **Owned by:** _binding N9-D-01 from `eatp/09-tiered-audit-dispatcher.md@v1.7`_ — §3.2 (dispatcher mediation).

**Suite scoping note (deliberate narrowing).** It would be possible to state N-suite-5 as "every state-changing operation emits an audit anchor _via the dispatcher_." That wording fuses two distinct rules with two distinct owners, and the universal-quantifier half ("every state-changing operation emits an audit anchor") is **NOT** owned by `eatp/09-tiered-audit-dispatcher.md`. That spec's scope (§1) explicitly defers the **lifecycle question** — which operations create anchors — to `eatp/03-operations.md@v0.6` (the AUDIT operation), and confines itself to **how** anchors that already exist are dispatched into chains.

Accordingly, the normative restatement here is scoped to the mediation rule that `eatp/09` actually owns: _every Audit Anchor that is created_ MUST be emitted via the dispatcher. The complementary lifecycle invariant — that every state-changing operation creates an Audit Anchor — is owned upstream by `eatp/03-operations.md@v0.6` (AUDIT) and is NOT restated under this citation; the suite deliberately does not hoist a lifecycle invariant at this version (a future revision MAY add a separate suite-level invariant pinned to `eatp/03-operations.md@v0.6` if the lifecycle half is to be cited normatively at the suite level). Note also that the global-anchor witness binding (D4, `eatp/09` §5.4, requirements N9-G-01..04) concerns cross-tier tamper-evidence over tier heads and is NOT the grounding for this dispatch-mediation invariant.

### 2.5 N-suite-6 — Posture downgrade dominance via `effective_posture`

Every cross-dimension posture evaluation **MUST** use the formally defined `effective_posture` function:

> `effective_posture(principal, dimensions: Set[Dimension]) -> TrustPosture = min` over `d in dimensions` of `resolved_posture(principal, d)`

`min` is well-defined because the five trust postures are **totally ordered** by `autonomy_level` (1–5). An implementation MUST expose this operation, and its returned posture MUST equal the result of the formula. VERIFY operations MUST consult `effective_posture(principal, dimensions)`, which is what makes the use of the function universal across the suite and not local to its defining section.

> **Owned by:** _binding D5 from `eatp/11-posture-store.md@v1.5`_ — §5.1 (effective-posture function and downgrade dominance), with supporting requirements N3-EP-01 and N3-EP-02 (§5.1, mandatory exposure and equality), N3-D-03 (§3.3, total order on `autonomy_level` 1–5), and N3-R-01 (§7.1, total order ratified as MUST). Consumer-side universality is enforced by N3-A-03 (VERIFY MUST consult `effective_posture`).

**Suite scoping note.** `resolved_posture` is the per-dimension resolution function whose fallback chain is defined at `eatp/11` §5.2 (N3-EP-04/05). The downgrade-dominance property — that the most restrictive dimension governs — follows directly from taking the `min` over a total order.

### 2.6 N-suite-7 — Recovery downgrade with cooling-off

Immediately after a successful key reconstruction, the recovered principal's effective posture **MUST** be set to **SUPERVISED** in each of the five constraint dimensions (financial, operational, temporal, data access, communication), except that a dimension that reads `Pseudo-Agent` stays there. A minimum **7-day** cooling-off interval **MUST** elapse between a successful reconstruction and any posture upgrade for the recovered principal.

> **Owned by:** _binding D6 from `eatp/10-shamir-recovery.md@v1.4`_ — §8 (Post-recovery semantics), specifically §8.1 (N8-PO-01, post-recovery downgrade to SUPERVISED across the five dimensions) and §8.2 (N8-PO-02, 7-day cooling-off interval).

**Suite scoping note.** The 7-day interval is a floor, not a ceiling — deployments MAY require longer windows. Per the owning spec, upgrade attempts during the window are rejected with error code `recovery-cooling-off-active`, and the timer resets on every reconstruction event. The two further D6 sub-requirements (N8-PO-03, re-earned upgrades do not auto-restore pre-recovery posture; N8-PO-04, override audit) complete D6 but are outside this invariant's scope.

### 2.7 N-suite-4 — Fail-closed default; FailAudited is a sub-conformance

Every governance-enforcement primitive **MUST** fail closed on unavailability. The default `FailureMode` for a conformant enforcer is `FailClosed`: under any unavailability, the middleware **MUST** return a `Blocked` **or** `Held` decision and **MUST NOT** auto-approve. One cause admits no variant: where the content-hash key of `pact/04` §3.4 cannot be used, the decision **MUST** be `Blocked` in every `FailureMode`, even where the engine is also unavailable (N4-21). The content-hash key rule governs a first verdict. It does not apply to the re-hold or confirmation of an action already held, which still fail closed (`pact/04` N4-10). Principal resolution fails closed **regardless** of configured `FailureMode`, and no silent fail-open is permitted under any configuration.

`FailAudited` is an OPTIONAL sub-conformance — the **"FailAudited Operator Override"** — that an implementation **MAY** support but **MUST NOT** make the default. When enabled it carries three mandatory attributes:

1. **HIGH-severity audit** — the verdict audit anchor MUST be emitted at severity HIGH;
2. **Rate-limited** — auto-approvals MUST be rate-limited per principal (default: 10 events per hour per principal), with automatic escalation to `held` once the rate limit fires;
3. **Operator opt-in** — explicit, signed, operator-level opt-in per deployment; it is never on by default.

Auto-approval on transport failure — even with a high-severity audit anchor — is non-conforming at the **Conformant** level; it is permitted only under the named FailAudited Operator Override sub-conformance.

> **Co-owned by:** _binding D7 from `pact/04-mcp-governance-enforcer.md@v1.12`_ — §6 (Failure modes), specifically §6.1 (N4-21 FailClosed default and the content-hash key rule, N4-22 no silent fail-open) and §6.2 (N4-24..N4-29: FailAudited non-default, HIGH-severity audit, rate-limit, signed operator-override marker); **and** _binding D7 from `interoperability/02-mcp-transports.md@v1.6`_ — §3.2 (N6, transport-failure auto-approval non-conforming at Conformant) and §3.3 (D7 inheritance). Principal-resolution fail-closed regardless of `FailureMode` is N4-2; the no-silent-fail-open guarantee is N4-22.

**Normative-home note.** **This document is the normative suite-level home of the D7 fail-closed claim.** PACT-04 and interoperability-02 are its normative co-owners, each at its own surface: the enforcer and the transport. A downstream spec or test suite citing the suite-level D7 invariant MUST cite this §2.7 (and the co-owning specs it pins).

**Suite scoping note.** D7 is **co-owned** by `pact/04` and `interoperability/02`; the co-ownership is recorded in `pact/04` Appendix A and in `interoperability/02` §3.3. The FailAudited carve-out applies only at the engine-availability layer; it never applies at principal resolution, or where the content-hash key cannot be used, so the word "every" in this invariant is strengthened, not weakened, by the carve-out.

**Held-variant scope note (v1.0.1 erratum — E1).** The `Blocked` **or** `Held` disjunction above is not a widening of D7; it is what both co-owning specs already require, and the prior `Blocked`-only wording restated D7 **more narrowly than either owner**. `pact/04` **N4-23** states that an implementation MAY configure FailClosed to return `Held` rather than `Blocked` for engine unavailability, that this **is a conformant variant of FailClosed**, and that the choice is a per-deployment policy decision; its §8 V7 vector requires a conformance test to **accept either variant on the same input**. `interoperability/02` §3.2 (N6) likewise requires an interrupted call to be treated as **HELD or BLOCKED** per the deployment's configured fail-closed policy. Under the prior wording a deployment doing exactly what `pact/04` blesses failed this suite-level restatement, which is the citation target a conformance suite is directed to use — §0.1's "the owning spec governs" resolved the conflict in principle but left a test-suite author with two texts to reconcile. The invariant the clause exists to protect is unchanged and is now stated explicitly: **no auto-approval**, in either variant. The disjunction does not reach an unusable content-hash key, which N4-21 fixes as `Blocked` (v1.1, E4). The variant selected is recorded in the audit anchor's `fail_closed_variant` field (`pact/04` §8 V7) and its reason code is `engine_unavailable_held`, owned by the N4-21 enumeration.

---

## 3. Cross-spec citation-versioning rule

This rule is normative across the entire EATP suite.

### 3.1 Citations pin the owning spec's version

Any normative citation of an owned decision — whether from this document, from another suite spec, or from a conformance test suite — **MUST** pin the owning spec's version, in the form:

> _binding D1 from `eatp/08-algorithm-identifier.md@v1.5`_

A citation that omits the version (for example, _binding D1 from `eatp/08-algorithm-identifier.md`_) is **non-conformant** and MUST be treated as unresolved.

### 3.2 Amendments do not silently re-bind downstream

When an owning decision is amended in a new version of its owning spec, the amendment **MUST NOT** silently re-bind downstream citations that pin the prior version. A downstream citation of `@v1.0` continues to bind to the `v1.0` text until the citing spec is itself re-validated and re-pinned.

To make re-validation explicit and auditable, an amendment to any owned decision **MUST** emit a follow-up **amendment-issue** that lists every spec citing that decision, so each citing spec can be re-validated against the amended text and either re-pinned to the new version or explicitly held at the prior version with recorded justification.

**Rationale.** Silent re-binding would let an upstream amendment retroactively change the meaning of a downstream MUST without the downstream author's review — the cross-spec analogue of the local-marker tampering risk that N-suite-3 guards against. Version-pinning plus a mandatory amendment-issue keeps every binding traceable and every change reviewed.

### 3.3 Re-validation record for this document

This document is itself a citing artefact and obeys its own §3.2 rule. Its upstream pins were re-validated as follows.

- **EATP-08 `@v1.0` → `@v1.1.1` (applied).** EATP-08 was amended to v1.1 (which added **D2d**, the pre-registry explicit form, §4.5) and then to v1.1.1 (a documentation-grade erratum that sharpened the D2d bare-literal reading). EATP-08 §8's amendment-issue names this document's class of citing artefact and requires a re-pin. N-suite-3 and the §4 migration policy now acknowledge the D2d population (§2.3 D2d scoping note, §4), which the prior `@v1.0` pin omitted. **Basis:** v1.1 amends D1's encoding surface (§3.1), adds D2d (§4.5), pins D2c's marker schema (§4.3) and pins `adoption_date` (§7.1). The anchors this document hoists are unchanged: D1's parent's-algorithm rule at §3.4 (distinct from the §3.1 encoding surface), D2a/D2b at §4.1/§4.2, D3's canonical-form precedence at §3.2, and the §7.2 transition table. The sections that did change are either not hoisted here or are hoisted only through the D2d acknowledgement.
- **EATP-09 / EATP-10 `@v1.0` → `@v1.1` (applied; suffix-only re-pin).** Both specs were amended by the coupled v1.1 errata (EATP-09 v1.1 added N9-S-01 and the authoritative tier set / `wrong-tier` retirement; EATP-10 v1.1 corrected V1 to exactly-k, added the reject-only over-supply rule N8-R-04, and struck the N8-A-01 phantom). Each erratum amends a requirement this document does **not** hoist: N-suite-5 hoists **N9-D-01** (dispatcher mediation), not N9-S-01 or the tier set; N-suite-7 hoists **D6 / N8-PO-01/02** (post-recovery), not N8-R-04 or N8-A-01. The hoisted claims are therefore **unchanged** across v1.0 → v1.1. Both citations are re-pinned here to `@v1.1` as a **suffix-only hygiene bump** with no anchor re-validation forced (the N9-D-01 and D6 text did not change).
- **EATP-09 `@v1.1` → `@v1.1.1` and EATP-11 `@v1.0` → `@v1.1` (applied; suffix-only re-pins).** EATP-09 v1.1.1 corrects its §11 Appendix A inventory and record; EATP-11 v1.1 adds the N3-A-04a sealed-tier dispatch-acceptance interlock, widens N3-A-06 to `record_transition()`, and adds conformance sub-cases V8(b)/V10(b). This document hoists **N9-D-01** from EATP-09 (N-suite-5) and **D5** from EATP-11 (N-suite-6); neither erratum amends either — EATP-09's touches an appendix, EATP-11's touches §6 audit emission and no D5 surface. Both citations are re-pinned as suffix-only hygiene bumps with no anchor re-validation forced.
- **PACT-04 `@v1.0.2` → `@v1.1` and MCP-02 `@v1.0` → `@v1.1` (applied; suffix-only re-pins).** Both specs were amended by paired v1.1 errata correcting a tier name they dispatched to that `eatp/09` §4.1 has never defined (`verification` in PACT-04 §8 V2 and §11; `decision` in MCP-02 §3.3), which `eatp/09` v1.1 turned from a harmless misnomer into an `unknown-tier` rejection (N9-D-02). PACT-04's erratum additionally added a Tier column and N4-8a to its §3.3 outcome-branching table, repaired two dangling cross-references, and corrected a false attribution of its priority vocabulary. This document hoists **D7** from both specs (N-suite-4: fail-closed default, FailAudited as sub-conformance). Neither erratum touches D7 — PACT-04 §6 (N4-21 … N4-29) and MCP-02 §3.2 (N6) are unchanged — so the hoisted claim is unchanged and both citations are re-pinned as suffix-only hygiene bumps with no anchor re-validation forced.
- **EATP-10 `@v1.1.1` → `@v1.2` (applied; suffix-only re-pin).** EATP-10 v1.2 is a MINOR amendment adding **N8-CRY-02** (§3.4): it pins the upstream SLIP-0039 revision the suite implements — the revision carrying the extendable-backup-flag amendment — and places tracking ownership on EATP-10, because `eatp/08` and `eatp/12` each delegated it elsewhere. This document hoists **D6 / N8-PO-01/02** from EATP-10 (N-suite-7, post-recovery downgrade and cooling-off). **Basis for the verdict, not merely the verdict:** N8-CRY-02 sits in §3 (cryptographic delegation) and constrains which upstream revision is conformant; §8 (post-recovery semantics), where D6 lives, is not edited by the amendment, and EATP-10's own §0.1.2 records that D6 is untouched and that no conformance vector changes. The hoisted claim is therefore unchanged and this citation is re-pinned as a suffix-only hygiene bump with no anchor re-validation forced. Checked against EATP-10 v1.2 §0.1.2, §3.4 and §8 on 2026-08-25.
- **PACT-04 `@v1.2` → `@v1.3` and EATP-03 `@v0.2` → `@v0.3` (applied 2026-12-23; suffix-only re-pins).** PACT-04 v1.3 requires every hold to end, fixes the resolution outcomes, and adds `gradient_owner` and a vacancy eviction event. This document hoists **D7** from it (N-suite-4). **Basis:** the text of §6, N4-21 to N4-29, is unchanged. The new N4-36 limits what happens to an action already held under N4-27 and permits no approval, so the hoisted escalation to `held` stands. EATP-03 v0.3 withdraws approval by timeout. This document refers to EATP-03 only for the AUDIT lifecycle, which v0.3 does not edit. The other citing specs were re-read on the same date: EATP-02 (temporal bounds, verification levels, cascade revocation), EATP-07, EATP-09 and EATP-11 (AUDIT and VERIFY), EATP-13 (VERIFY depth) and MCP-02 (paired spec; its N6 already allows only HELD or BLOCKED on transport failure). None cites the amended text, so their versions do not move. For the paired-spec rule: MCP-02 needs no edit, because its N6 permits only HELD or BLOCKED and so approves nothing. A call its server holds under the server's own hold-policy is not bounded by PACT-04 §3.8; where EATP applies it is bounded by EATP-03's HELD Timeout rule.
- **PACT-04 `@v1.3` → `@v1.4` (applied 2026-12-23; suffix-only re-pin).** v1.4 re-holds an approved action whose emergency bypass has expired (N4-10) and requires the acting principal on every verdict anchor (N4-30). This document hoists **D7** from it. **Basis:** N4-21 to N4-29, the clauses D7 rests on, are unchanged. The two changes are to N4-10 (§3.5) and N4-30 (§6.3). EATP-09 cites PACT-04 for tier assignment, which v1.4 does not change. MCP-02 is the paired specification; v1.4 changes no transport behaviour.
- **PACT-04 `@v1.4` → `@v1.5` (applied 2026-12-23; suffix-only re-pin).** v1.5 is released with PACT-01 and PACT-02. It records a `BOD` decision by its resolution (N4-13a), requires a stable identifier beside each role address (N4-30, N4-37), says that role reassignment includes a move of any ancestor (N4-19), re-holds an action whose emergency bypass was revoked (N4-10), and evicts a cached envelope when the bypass that widened it ends (N4-19). This document hoists **D7** from it. **Basis:** read against v1.5, the text of N4-21 to N4-29 and of N4-2 is unchanged, and no change permits an approval that v1.4 refused. The verdicts for EATP-09 and MCP-02 are in their own §0.2.
- **EATP-07 `@v0.4` → `@v0.5` (applied 2026-12-23; suffix-only re-pin).** v0.5 requires a conformance declaration to carry results another party can repeat. **Basis:** no level, and no requirement of a level, changes. Every citing specification refers to EATP-07 for the names or requirements of the levels, not for the form of a declaration.
- **EATP-11 `@v1.1.1` → `@v1.2` (applied 2026-12-23).** v1.2 ends a raise in posture made on evidence when the evidence ends. This document hoists **D5** from it (N-suite-6). **Basis:** read against v1.2, the formula of §5.1, the order of the fallback chain (N3-EP-04, N3-EP-05), the total order (N3-D-03) and N3-A-03 are unchanged, so the restatement in §2.5 stands word for word. What changes is an input: `resolved_posture` can now return a lower posture than the one last written, with no write. That can only lower the minimum. Three specifications are affected in substance: **PACT-04**, amended to v1.6; **PACT-05**, amended to v1.3; and **EATP-10**, whose upgrades after recovery need an `EvidenceBasis`, amended to v1.3. The post-recovery downgrade hoisted from EATP-10 as N-suite-7 is not a raise made on evidence; its own change is in the EATP-10 entry below. EATP-09, EATP-12, MCP-02 and PACT-01 re-pin without change, each on the basis in its own §0.2. PACT-02 is corrected to v1.0.1 to agree with PACT-04 v1.6.
- **PACT-04 `@v1.5` → `@v1.6` (applied 2026-12-23; suffix-only re-pin).** v1.6 stops serving a cached envelope once the evidence behind a posture it depends on has ended (N4-19, N4-20), and re-holds an approved action when that evidence has ended or its skill's binding is suspended (N4-10). This document hoists **D7** from it. **Basis:** the text of N4-21 to N4-29 and of N4-2 is unchanged, and no change permits an approval that v1.5 refused.
- **EATP-03 `@v0.3` → `@v0.4` and EATP-07 `@v0.5` → `@v0.6` (applied 2026-12-23; suffix-only re-pins).** Each adds a pointer to EATP-11 N3-EP-08. **Basis:** this document refers to EATP-03 only for the AUDIT lifecycle, which is unchanged. The citing specifications that keep no §0.2 were read on the same date: EATP-02 cites EATP-03's temporal bounds, verification levels and cascade revocation, and EATP-07's Conformant level; EATP-06 cites EATP-07's Complete level for the export bundle; EATP-08 cites the names of the levels. None of that text changes.
- **EATP-10 `@v1.2` → `@v1.3` (applied 2026-12-23).** v1.3 gives vector V6 an `EvidenceBasis`, which EATP-11 v1.2 requires, and amends **N8-PO-01**: a dimension that reads `Pseudo-Agent` before a recovery stays there. This document hoists **D6 / N8-PO-01/02** from it (N-suite-7). **Basis:** N8-PO-02 is unchanged, and V6 still rejects any upgrade inside the seven days. N8-PO-01 is changed by that one exception. §2.6 now states the exception (v1.0.2, E2).
- **EATP-08 `@v1.1.1` → `@v1.2` (applied 2026-12-23; E3 and E5).** v1.2 amends **D1** at §3.4 and excludes an Audit Anchor already in a chain from the re-signing advice of §7.3. **N-suite-2 is affected** and §2.2 now states the rule for such a parent. **Basis for the rest:** read against v1.2, §3.2 (D3), §4.1 to §4.5 (D2a to D2d) and §7.1 and §7.2 (adoption date and transition table) are unchanged, so §2.3 and §4 stand. §4 restates no re-signing advice.
- **EATP-09 `@v1.2` → `@v1.3` (applied 2026-12-23; suffix-only re-pin).** v1.3 has the dispatcher keep each `DispatchReceipt` with its anchor and refuse a mismatched `tier` (§3.2), adds profiles (§4.4), and extends the purge rule (§4.3) and the export rule (N9-X-03). This document hoists **N9-D-01**. **Basis:** the text of N9-D-01 is unchanged. The new checks bind the dispatcher once `dispatch()` is called; none is a second route into a chain. §1 of that specification still leaves the lifecycle question to EATP-03, which is what §2.4 relies on.
- **EATP-10 `@v1.3` → `@v1.4` (applied 2026-12-23; suffix-only re-pin).** v1.4 fixes the layout of the ritual record and carries people as commitments (§9.1, N8-A-03 to N8-A-09). This document hoists **D6** as N8-PO-01 and N8-PO-02. **Basis:** §8.1 and §8.2 are unchanged. §8.4 gains one sentence, which says where the authorization of an override is recorded (N8-PO-04), and §2.6 leaves that requirement out of scope.
- **EATP-11 `@v1.2` → `@v1.3` (applied 2026-12-23; suffix-only re-pin).** v1.3 fixes the layout of the posture anchors (§6.5) and makes `reason` a code. This document hoists **D5**. **Basis:** §5.1 (N3-EP-01, N3-EP-02), the fallback chain (N3-EP-04, N3-EP-05), N3-D-03, N3-R-01 and N3-A-03 are unchanged. The other anchor clauses (N3-A-01, N3-A-02, N3-A-04 to N3-A-07) are not hoisted.
- **PACT-04 `@v1.6` → `@v1.7` (applied 2026-12-23; E4).** v1.7 adds `content_hash_key_unavailable` to N4-21, and has an escalation under N4-27 recorded on the verdict anchor itself. **N-suite-4 is affected** by the first, and §2.7 now states it. **Basis for the rest:** N4-2, N4-22, N4-24, N4-26 and N4-29 are unchanged in what they permit. N4-27 still escalates to `Held` at severity HIGH in the `safety` tier; only its separate anchor is gone, and §2.7 never required one. N4-28 still escalates to `Held`, and now fixes the reason (`fail_audited_escalated_to_held`), tier and severity of each action so held, which are those of N4-27. N4-10 bars N4-23, N4-25, N4-27 and N4-28 for the confirmation of a re-Held action: where it cannot be evaluated, it is refused with the N4-21 code and the hold stays open. That removes an auto-approval and permits none, so the default, the three `FailAudited` attributes and the bar on auto-approval in §2.7 stand as written.
- **MCP-02 `@v1.2` → `@v1.3` (applied 2026-12-23; suffix-only re-pin).** v1.3 changes N4 (where the transport tag and `alg_id` sit) and the `safety` routing of a hold after a transport failure (§3.3). This document hoists **D7** from its §3.2 N6 and §3.3. **Basis:** N6 is unchanged, and the D7 entry of §3.3 is unchanged. The content-hash key rule is the middleware's; N6 concerns an interrupted call, which it still allows only as HELD or BLOCKED.
- **EATP-03 `@v0.4` → `@v0.5` (applied 2026-12-23; suffix-only re-pin).** v0.5 adds profiles for `verify_outcome`, `verify_override` and `delegation_revoked` under AUDIT. **Basis:** §2.4 cites EATP-03 only as the owner of the lifecycle question. v0.5 answers more of that question and moves none of it here.
- **EATP-02 `@v0.4` (new citation).** §2.1, §2.2 and §6 cite B-7(b) and B-7(b-bis), because `eatp/08` §3.4 defers to them. Read at v0.4.
- **Citing specifications that keep no §0.2 (read 2026-12-23; re-pinned).**
  - **EATP-02** cites EATP-03 v0.5 for Verification Levels, the temporal bounds of Constraint Types and Cascade Revocation: unchanged, although Cascade Revocation now has an anchor profile elsewhere in the document. It cites EATP-06 v0.4 for the bare exports and SD-JWT, unchanged, and for the VerificationBundle as the one export that ships the chain, which the new members do not alter. It cites EATP-07 v0.7 for the FULL level and the narrowing rule at Level 2, unchanged. Its citation of D1 in the issuance precondition had no version and is now pinned to EATP-08 v1.2.
  - **EATP-03** cites EATP-02 v0.4 for Issuance Preconditions, unchanged, and for Section 6. In Section 6 the reasoning-trace model and `REASONING_REQUIRED` are unchanged; the shortcut to JCS and the re-signing note are narrowed for Audit Anchors, and EATP-03 § *Migration* already says the same. It cites EATP-11 v1.3 for N3-EP-08, unchanged.
  - **EATP-04** (informative) cites EATP-02 Section 6 once, for the schema of a reasoning trace, which is unchanged.
  - **EATP-05** (informative) cites the same parts of EATP-02 Section 6, and SD-JWT disclosure in EATP-06, which is unchanged. Its wire-format table already points to Element 5 for the new layout.
  - **EATP-07** is affected in substance. N9-X-03 has three more clauses and `eatp/02` B-4a forbids rewriting an anchor in a chain; v0.7 is the re-validation. Its other citations (EATP-02 Issuance Preconditions, N9-D-01, N9-D-02, N9-G-03, N3-EP-08, N6-VB-02, 03, 05 and 08) still say what it takes from them.
  - **EATP-08** cites EATP-02 v0.4 for the `timestamp` of Elements 1 and 5, which D2a and D2d compare. Those rules reach only records with no registry `alg_id`, and B-7(e) leaves the layout of such records alone. It cites EATP-07 v0.7 for the names of the levels, unchanged.
- **EATP-07 `@v0.6` → `@v0.7`, elsewhere in the suite.** EATP-06 cites the Level 3 heading, PACT-04 the Strict and Shadow modes, and EATP-09 to EATP-13, PACT-01, PACT-02, PACT-05 and MCP-02 the names of the levels. v0.7 changes the export bullets and one SHOULD, and none of that text.
- **EATP-02 `@v0.4` → `@v0.5` (applied 2026-12-23; suffix-only re-pin).** v0.5 amends B-0b: which anchors may follow an adoption anchor, whose an earlier anchor is, which markers are exported, and which positions a verifier reports as `position-unproven`. **Basis:** §2.1, §2.2 and §6 cite where `alg_id` sits and what a hash covers (B-7(b), B-7(b-bis)). Both are unchanged.
- **EATP-09 `@v1.3` → `@v1.4` (applied 2026-12-23; suffix-only re-pin).** v1.4 fixes the signed form of a `DispatchReceipt` (N9-D-06), refuses a second dispatch of the same signed anchor where it carries `record_format` (N9-D-07), and extends N9-X-01 and N9-X-03. This document hoists **N9-D-01**. **Basis:** the text of N9-D-01 is unchanged. N9-D-07 binds the dispatcher once `dispatch()` is called and opens no second route into a chain.
- **PACT-04 `@v1.7` → `@v1.7.1` (applied 2026-12-23; E6).** v1.7.1 rewords one sentence of N4-21, and §2.7 here makes the same correction. This document hoists **D7**. **Basis:** no decision that N4-2, N4-10 or N4-21 to N4-29 permits or refuses is changed.
- **Citing specifications that keep no §0.2 (read again 2026-12-23; re-pinned to EATP-02 v0.5, EATP-06 v0.5, EATP-07 v0.8, EATP-09 v1.4 and PACT-04 v1.7.1).** The entries above for the same documents record the earlier reading. **Basis:**
  - **EATP-02** cites EATP-06 for the bare exports, SD-JWT and the VerificationBundle as the one export that ships the chain; EATP-07 for the FULL level and the narrowing rule; and EATP-09 and PACT-04 in the table after B-0. The first two are unchanged. The table now names both versions of each document, because the signed members differ only in the `null` ranges it states.
  - **EATP-03** cites EATP-02 for Issuance Preconditions, Section 6 and B-7(c), and EATP-09 and PACT-04 for the terms its profiles use. None of that changes.
  - **EATP-04** and **EATP-05** (informative) cite EATP-02 Section 6 and Element 5, and SD-JWT disclosure in EATP-06. None of that changes.
  - **EATP-07** is **affected in substance** by N9-X-03 and by the new `verification_keys` of the bundle; v0.8 is the re-validation.
  - **EATP-08** cites EATP-02 for the `timestamp` of Elements 1 and 5, B-4a and B-7(b-bis), and EATP-07 for the names of the levels. None of that changes.
- **EATP-12 `@v1.2` → `@v1.3` and PACT-05 `@v1.4` → `@v1.5`, in EATP-02 (applied 2026-12-24).** This document cites neither. EATP-02 keeps no §0.2 and cites both in the table after B-0. **Basis:** EATP-12 v1.3 adds six denial subtypes (N12-AU-03) and allows a `null` bound in a denial summary (N12-AU-04). PACT-05 v1.5 adds a conditional member and error codes to one profile (§6.6.1, N7-V-07). Each describes a case that no earlier record could describe, and no record already issued changes, so B-0 keeps `eatp-record-1`. The table names both versions of each, and the text before it states the differences. The other citing specifications record their reading in their own §0.2.
- **EATP-02 `@v0.5` → `@v0.6` (applied 2026-12-24; suffix-only re-pin).** v0.6 lists PACT-03, PACT-06 and PACT-07 and the new versions of EATP-09 and PACT-04 in the table after B-0, and widens the note on type `c`. It amends B-0b for compacted runs and for emitters whose anchors one dispatcher key signs. **Basis:** §2.1, §2.2 and §6 cite where `alg_id` sits and what a hash covers (B-7(b), B-7(b-bis)). Both are unchanged.
- **EATP-09 `@v1.4` → `@v1.5` (applied 2026-12-24; suffix-only re-pin).** v1.5 names in §4.1 the access decisions that PACT-03 sends to `delegation`, fixes the compacted block (N9-R-03), says what a replaced dispatcher key still proves (N9-G-05), and extends clauses 3 to 5 of N9-X-03. This document hoists **N9-D-01**. **Basis:** the text of N9-D-01 is unchanged. The new clauses bind what happens to anchors already dispatched.
- **EATP-08 `@v1.2` → `@v1.3` (applied 2026-12-24; E7).** v1.3 amends **D2a** at §4.1. **N-suite-3 is affected**, and §2.3 now restates it. **Basis for the rest:** read against v1.3, §3.2 (D3), §3.4 (D1), §4.3 (D2c), §7.1 and §7.2 are unchanged. §4.2 (D2b) and §4.5 (D2d) say how "previously" is judged and keep their rules, so §2.1, §2.2, the D2d note of §2.3 and §4 stand.
- **PACT-04 `@v1.7.1` → `@v1.8` (applied 2026-12-24; suffix-only re-pin).** v1.8 adds N4-43, on the blocks that PACT-07 requires, and says that the list of N4-21 covers unavailability only. This document hoists **D7**. **Basis:** the causes N4-21 lists, and what N4-2 and N4-21 to N4-29 permit, are unchanged. N4-43 is not a case of unavailability. It adds a block that no `FailureMode` lifts, so N-suite-4 stands.
- **Citing specifications that keep no §0.2 (read again 2026-12-24; re-pinned to EATP-00 v1.2, EATP-02 v0.6, EATP-06 v0.6, EATP-07 v0.9, EATP-08 v1.3, EATP-09 v1.5 and PACT-04 v1.8).** **Basis:**
  - **EATP-02** cites EATP-06, EATP-08, EATP-09 and PACT-04 in the table after B-0, which names each version; the text before it states how the signed members differ. B-0b also relies on N9-R-03, and is the re-validation. Elsewhere EATP-02 cites EATP-06 for the bare exports, SD-JWT and the VerificationBundle as the export that ships the chain, EATP-07 for the FULL level and the narrowing rule, and EATP-08 for D1. None of that changes.
  - **EATP-03** cites EATP-02 for Issuance Preconditions, Section 6 and B-7(c), and EATP-09 and PACT-04 for the terms its profiles use. None of that changes.
  - **EATP-04** and **EATP-05** (informative) cite EATP-02 Section 6 and Element 5. The changes to the B-0 table, to B-0b and to type `c` do not touch what they cite. EATP-05 cites SD-JWT disclosure in EATP-06, which is unchanged.
  - **EATP-07** cites EATP-00 for N-suite-5, EATP-02 for Issuance Preconditions and B-4a, EATP-08 for the algorithm metadata and the marker of §4.3, and EATP-09 for N9-D-01, N9-D-02 and N9-G-03. None of that changes. It is **affected in substance** by N9-X-03 and by the new `compacted_blocks` of EATP-06; v0.9 is the re-validation.
  - **EATP-08** cites EATP-02 for the `timestamp` of Elements 1 and 5, B-4a and B-7(b-bis), and EATP-07 for the names of the levels. None of that changes.
- **EATP-08 `@v1.3` → `@v1.4` (applied 2026-12-24; suffix-only re-pin).** v1.4 amends **D2c** at §4.3: a witness run by the Foundation does not count for an adoption or first-v2 marker, by reference to EATP-09 N9-G-06. This document hoists **D2c** in N-suite-3. **Basis:** §2.3 requires a marker signed "by the verifier or by an external witness", and §4.3 still says exactly that. Who counts as external is the owner's to define (§0.1), so §2.3 stands word for word and binds more narrowly. §3.2 (D3), §3.4 (D1), §4.1, §4.2, §4.5, §7.1 and §7.2 are unchanged.
- **EATP-09 `@v1.5` → `@v1.6` (applied 2026-12-24; suffix-only re-pin).** v1.6 amends **D4** in one respect: the Foundation cannot be the external witness (N9-G-06). This document hoists **N9-D-01**, and not D4. **Basis:** the text of N9-D-01 is unchanged.
- **EATP-11 `@v1.3` → `@v1.4` (applied 2026-12-24; suffix-only re-pin).** v1.4 adds N3-S-09 to N3-S-11, on a principal who is a person. This document hoists **D5**. **Basis:** §5.1 (N3-EP-01, N3-EP-02), N3-D-03, N3-R-01 and N3-A-03 are unchanged. The new clauses limit who reads a history and what may move a posture. The function that combines the postures in force is the same for everyone.
- **PACT-04 `@v1.8` → `@v1.9` (applied 2026-12-24; suffix-only re-pin).** v1.9 limits N4-25: an action whose forced install has expired and cannot be reconciled is `Blocked` in every `FailureMode`. It also widens an eviction event of N4-19. This document hoists **D7**. **Basis:** N4-2, N4-21, N4-22, N4-24 and N4-26 to N4-29 are unchanged. The change to N4-25 removes an approval and permits none, so the default, the three `FailAudited` attributes and the bar on auto-approval in §2.7 stand. §2.7 names the content-hash key as the one cause of unavailability with no variant. The new case is not a cause of unavailability but an authority that has ended, as a block under N4-43 is.
- **EATP-03 `@v0.5` → `@v0.6` (applied 2026-12-24; suffix-only re-pin).** v0.6 stops a pattern of behavior from lowering the posture of a principal known to be a person. **Basis:** §2.4 cites EATP-03 only as the owner of the AUDIT lifecycle, which is unchanged.
- **Citing specifications that keep no §0.2 (read again 2026-12-24; re-pinned to EATP-03 v0.6, EATP-08 v1.4, EATP-09 v1.6, EATP-11 v1.4, PACT-01 v1.2, PACT-02 v1.2, PACT-04 v1.9, PACT-05 v1.6 and PACT-06 v1.1).** **Basis:**
  - **EATP-02** lists all nine in the table after B-0, which names each version. None changes a subtype, a signed member or its form, so B-0 keeps `eatp-record-1`, and its version does not move. EATP-11 v1.4 states the purpose of a posture anchor in the profile and not on the anchor, and the text before the table now says that versions may differ in rules on the use of a record. A marker under B-0b is signed as EATP-08 §4.3 requires, so one that rests only on a Foundation witness is now reported as `format-adoption-unproven`. Elsewhere EATP-02 cites EATP-03 for the temporal bounds, the Verification Levels and Cascade Revocation, and EATP-08 for D1. None of that changes.
  - **EATP-03** cites EATP-09 and PACT-04 for the terms its profiles use, which are unchanged. It is **affected in substance** by EATP-11 N3-S-10; v0.6 is the re-validation.
  - **EATP-07** cites EATP-03 in its list of references only, and EATP-11 for N3-EP-08, which is unchanged. It cites EATP-08 for the algorithm metadata and the marker of §4.3, and EATP-09 for N9-D-01, N9-D-02, N9-G-03 and N9-X-03. Those requirements read as before. The witness proof it asks for at Level 3, and a marker at Level 2, can no longer rest on a Foundation witness.
  - **EATP-08** cites EATP-09 for the first time, for N9-G-06. Read at v1.6.
- **EATP-08 `@v1.4` → `@v1.5` (applied 2026-12-25; suffix-only re-pin).** v1.5 says what an Ed25519 signature covers, how it is checked and how it is written (§3.5, SIG-1 to SIG-5). This document hoists **D1**, **D2a** to **D2d** and **D3**. **Basis:** §3.2 (D3), §4.2, §4.5, §7.1 and §7.2 are unchanged. §4.3 (D2c) is unchanged, except that §4.3.2 takes the date of a chain head as §4.1 reads it. §3.4.1 is reworded so that a hash is not mistaken for the signed message, and the rule of §3.4 (D1) stands. §4.1 (D2a) now reads the date of a Genesis Record from `created`, which is where the record carries it. §2.3 speaks of a dated record and names no member, so it stands. §7.3, which this document does not hoist, no longer has a marked record signed again.
- **EATP-02 `@v0.6` → `@v0.7` (applied 2026-12-25; suffix-only re-pin).** v0.7 fixes the signature of an anchor (B-7(i)) and the input of `lineage_hash` (B-7(j)), and closes the signed members of four kinds of lineage record that carry a new marker (LR-1 to LR-7). **Basis:** §2.1, §2.2 and §6 cite where `alg_id` sits and what a hash covers (B-7(b), B-7(b-bis)). Both are unchanged.
- **EATP-09 `@v1.6` → `@v1.7` (applied 2026-12-25; suffix-only re-pin).** v1.7 applies the signature rules of EATP-08 to receipts and global anchors, and lets an export carry the lineage object. This document hoists **N9-D-01**. **Basis:** the text of N9-D-01 is unchanged.
- **EATP-11 `@v1.4` → `@v1.5` (applied 2026-12-25; suffix-only re-pin).** v1.5 has N3-A-02 take the lineage hash from EATP-02 B-7(j). This document hoists **D5**. **Basis:** §5.1 (N3-EP-01, N3-EP-02), N3-D-03, N3-R-01 and N3-A-03 are unchanged.
- **Citing specifications that keep no §0.2 (read again 2026-12-25; re-pinned to EATP-02 v0.7, EATP-06 v0.7, EATP-07 v0.10, EATP-08 v1.5, EATP-09 v1.7, EATP-11 v1.5 and EATP-13 v1.2).** **Basis:**
  - **EATP-02** is **affected in substance** by SIG-1 to SIG-5 of EATP-08, and B-7(i) is the re-validation. It names each new version in the table after B-0. None changes a subtype or a signed member of an anchor, so B-0 keeps `eatp-record-1`. Elsewhere it cites EATP-06 for the bare exports, SD-JWT and the VerificationBundle as the export that ships the chain, and EATP-07 for the FULL level and the narrowing rule. None of that changes.
  - **EATP-03** cites EATP-02 for Issuance Preconditions, Section 6 and B-7(c), EATP-09 for the terms its profiles use, and EATP-11 for N3-EP-08 and N3-S-10. None of that changes. Its rule that an anchor already in a chain is not signed again holds for v0.7 as it did for v0.6.
  - **EATP-05** (informative) cites EATP-02 Section 6 and Element 5, and SD-JWT disclosure in EATP-06. Neither citation is affected by the new clauses, which add to Element 5 and change none of its members.
  - **EATP-07** is **affected in substance** by SIG-1 to SIG-5, B-7(j) and LR-1 to LR-7, and v0.10 is the re-validation. It cites EATP-06 for N6-VB-01 to N6-VB-08, which read as before, and EATP-11 for N3-EP-08, which is unchanged.
  - **EATP-08** cites EATP-02 for the `timestamp` of Element 5, B-4a and B-7(b-bis), which are unchanged, and for the `created` of Element 1, which §4.1 now follows. It cites EATP-07 for the names of the levels and EATP-09 for N9-G-06. Neither changes.
- **PACT-04 `@v1.9` → `@v1.10` (applied 2026-12-25; suffix-only re-pin).** v1.10 defines invalidation events as the list in item 2 of N4-19 and cites version 1.1 of the hook contract. This document hoists **D7**. **Basis:** §6 (N4-21, N4-22, N4-24 to N4-29) and N4-2 are unchanged.
- **MCP-02 `@v1.3` → `@v1.4` (applied 2026-12-25; suffix-only re-pin).** v1.4 adds N7: a server on Streamable HTTP or legacy SSE requires a Capability Attestation, and proof of possession, when a connection opens. This document hoists **D7**. **Basis:** N6 (§3.2) and the inheritance of D7 (§3.3) are unchanged. N7 refuses a connection before any call exists, so it is no failure of the engine and D7 does not reach it.
- **Citing specifications that keep no §0.2 (read again 2026-12-25; re-pinned to EATP-06 v0.8, PACT-04 v1.10, PACT-05 v1.7 and MCP-02 v1.4).** **Basis:**
  - **EATP-02** is **affected in substance** twice. By EATP-06 v0.8: a W3C trust chain credential now ships the chain, as § *Issuance Preconditions* there says, and a W3C capability credential does not. By PACT-05 v1.7: a tool that issues a marked Delegation Record or Capability Attestation refuses a limit name in `constraints` that the schema does not define (N7-S-04). No clause of EATP-02 changes for that, because LR-3 and N02-REC-11 say what a reader does with such a record, and a record already issued stays valid. The table after B-0 names the new versions. PACT-05 adds one value of `error_code`, which the list before that table names. No other subtype or signed member changes, so B-0 keeps `eatp-record-1`. SD-JWT disclosure is unchanged.
  - **EATP-03** cites PACT-04 for the terms that its profiles use, and for §3.8, §6.3 and B-8. All are unchanged.
  - **EATP-05** (informative) cites EATP-06 for SD-JWT disclosure, which is unchanged.
  - **EATP-07** is **affected in substance** where an implementation counts W3C Verifiable Credentials, DID or UCAN among the export formats of Level 3. A credential is then made and checked as N6-VC-01 to N6-VC-07 state, and an identifier in a `did:eatp` is written as N6-DID-01 states. The rule that at least two of six formats are supported is unchanged, and so are N6-VB-01 to N6-VB-08.
- **EATP-02 `@v0.7` → `@v0.8` (applied 2026-12-25; suffix-only re-pin).** v0.8 fixes the form in which a party proves that it holds a key (KP-1 to KP-6), and says who may attest (LR-7). **Basis:** §2.1, §2.2 and §6 cite where `alg_id` sits and what a hash covers (B-7(b), B-7(b-bis)). Both are unchanged.
- **MCP-02 `@v1.4` → `@v1.5` (applied 2026-12-25; suffix-only re-pin).** v1.5 fixes how a caller proves itself on every request, and which attestations and agents a server accepts (N7). This document hoists **D7**. **Basis:** N6 (§3.2) and the inheritance of D7 (§3.3) are unchanged. A server whose store of used proofs cannot be reached refuses the caller, which agrees with D7.
- **Citing specifications that keep no §0.2 (read again 2026-12-25; re-pinned to EATP-02 v0.8, EATP-06 v0.9, EATP-07 v0.11 and MCP-02 v1.5).** **Basis:**
  - **EATP-02** cites EATP-07 for the FULL level and the narrowing rule, which are unchanged. MCP-02 v1.5 applies its KP-1 to KP-6. EATP-06 v0.9 applies its LR-7 to credentials, and still severs or ships the chain as § *Issuance Preconditions* there says. SD-JWT disclosure is unchanged. The table after B-0 names the new versions. It changes no anchor, so B-0 keeps `eatp-record-1`.
  - **EATP-03** is **affected in substance** in Operation 2, DELEGATE: where the Delegation Record is marked and names a key that the delegator has no proof of, the delegator obtains that proof between drawing up the record and signing it (KP-5). The steps are otherwise as they were. Issuance Preconditions now also refuse an attestation from the agent itself or from below it. In Operation 1, ESTABLISH, the authority issues the initial attestations, so the rule is met. Conditions (a) to (c), Section 6, B-4a, B-7(c) and B-7(e) are unchanged.
  - **EATP-05** (informative) cites EATP-02 Section 6, Element 5 and the lists of fields. The new clauses change none of them. It cites EATP-06 for SD-JWT, which is unchanged.
  - **EATP-07** is **affected in substance** by KP-1 to KP-5 and by LR-7, *Who may attest*, and v0.11 is the re-validation. It cites EATP-06 for N6-VB-02, 03, 05 and 08, which are unchanged.
  - **EATP-08** cites EATP-02 for the `created` of Element 1, the `timestamp` of Element 5, B-4a, B-7(b-bis), LR-1 and the signature vectors, which are unchanged. KP-1 applies SIG-1 to SIG-3 in full to a possession proof, which the list of SIG-4 does not name. The owning specification may ask for more than SIG-4 recommends, so SIG-4 stands. It cites EATP-07 for the names of the levels, which are unchanged.
- **PACT-04 `@v1.10` → `@v1.11` (applied 2026-12-25; suffix-only re-pin).** v1.11 evaluates more of a call (N4-3, §4.2), checks a kept result again (N4-14), and records an approval only after the transport has answered (N4-10). This document hoists **D7**. **Basis:** §6 (N4-21, N4-22, N4-24 to N4-29) and N4-2 are unchanged. Where the transport does not answer, no approval is recorded, which agrees with D7.
- **MCP-02 `@v1.5` → `@v1.6` (applied 2026-12-25; re-validated).** v1.6 reads MCP at revision 2026-07-28. This document hoists **D7**, and N6 (§3.2) is **changed**: it says when a call counts as interrupted, and that its tool is then not started, even after an approval. **Basis:** §2.7 states that a failure never approves a call. v1.6 is stricter and takes nothing from that. The inheritance of D7 (§3.3) is unchanged.
- **EATP-02 `@v0.8` → `@v0.9` (applied 2026-12-25; suffix-only re-pin).** v0.9 lists one new profile and the new versions in its table. **Basis:** B-7(b) and B-7(b-bis) are unchanged.
- **Citing specifications that keep no §0.2 (read again 2026-12-25; re-pinned to EATP-02 v0.9, EATP-06 v0.10, PACT-03 v1.1, PACT-04 v1.11 and MCP-02 v1.6).** **Basis:**
  - **EATP-02** is **affected in substance** by the profile of MCP-02 N9 and the value `input_required` of PACT-04, and v0.9 is the re-validation. EATP-06 v0.10 still ships the chain in a VerificationBundle, now in one form. SD-JWT disclosure is unchanged. PACT-03 v1.1 changes no subtype and no signed member.
  - **EATP-03** cites EATP-02 for Section 6, B-4a, B-7(c), B-7(e) and the issuance preconditions, and PACT-04 for the terms of its profiles, §3.8, §6.3 and B-8. All are unchanged, except that `pact_tool_result` in §6.3 has one more value, which no profile there uses.
  - **EATP-05** (informative) cites EATP-02 for Section 6, Element 5 and the lists of fields, and EATP-06 for SD-JWT disclosure. All are unchanged.
  - **EATP-07** is **affected in substance** at Level 3. A bundle built to EATP-06 v0.10 carries `chain` in the form of N6-VB-10. Level 3 asks for a bundle as that document defines it, so its text does not change. N6-VB-02, 03, 05 and 08 are unchanged. A bundle already delivered stays as valid as it was.
  - **EATP-08** cites EATP-02 for the `created` of Element 1, the `timestamp` of Element 5, B-4a, B-7(b-bis), LR-1 and the signature vectors, and EATP-06 for N6-VB-09. All are unchanged. A `caller_refusals` anchor carries `record_format`, so SIG-1 to SIG-3 apply to it in full (SIG-4). The records in the `chain` of a bundle keep their signatures, and none is made again.
- **PACT-04 `@v1.11` → `@v1.12` (applied 2026-12-25; suffix-only re-pin).** v1.12 lets a deployment limit the open holds of each agent (N4-44). This document hoists **D7**. **Basis:** §6 (N4-21, N4-22, N4-24 to N4-29) and N4-2 are unchanged, except that at the limit a hold under N4-23, N4-27 or N4-28 becomes `Blocked`. D7 allows either, and never an approval.
- **Citing specifications that keep no §0.2 (read again 2026-12-25; re-pinned to PACT-04 v1.12).** **Basis:**
  - **EATP-02** lists PACT-04 v1.12 and PACT-06 v1.2, and keeps its version. The refusal of N4-44 has the members that the profile of `pact_verdict` already has. PACT-06 v1.2 changes what is counted, and no signed member.
  - **EATP-03** cites PACT-04 for the terms of its profiles, §3.8, §6.3 and B-8. The deadlines of §3.8 and B-8 are unchanged, and the new value of `reason.code` is used by no profile there.
- **EATP-01 … EATP-07 — first version identifiers assigned (applied).** Until 2026-08-22 these seven documents carried no version header, so §3.1 could not be satisfied for a citation of them. They are separated by kind. **EATP-01, EATP-04 and EATP-05 are Informative.** They own no normative decision, so §3.1 does not reach citations of them and none is pinned. **EATP-02 `@v0.3`, EATP-03 `@v0.2`, EATP-06 `@v0.1` and EATP-07 `@v0.2` were the first numbered versions of four Working Drafts**, and every normative citation of them across the suite is pinned. The minor numbers count the substantive amendments each document had received, as its §0.1 records.

  **What the labels mean.** The Foundation's development process reserves `1.0` for a Published Standard, which requires a publication vote, at least two independent implementations and a 60-day period of implementation experience. None of that has occurred for EATP-01 to EATP-07. This document and EATP-08 … EATP-13 are labelled Published v1.x and depend normatively on Working Drafts. Whether those labels meet the same test is a suite-level question that **remains open**. The committee that would hold the publication vote is not yet constituted, so the test cannot yet be run. It will be taken up when that committee is constituted. Until then a reader should weigh the suite's maturity with this in mind.

---

### 3.4 The Pin register — the required form of the §3.2 record

§3.2 requires that a citing spec be _"either re-pinned to the new version or explicitly held at the
prior version with recorded justification."_ This subsection fixes the **form** that record takes, so
the requirement is checkable rather than merely stated.

Every spec that carries a cross-spec citation MUST, whenever one of its pins diverges from the cited
spec's current version, carry a **Pin register**:

```markdown
### 0.2 Pin register

| Cited spec                        | Pinned  | Reviewed against | Verdict                                 | Date       |
| --------------------------------- | ------- | ---------------- | --------------------------------------- | ---------- |
| `eatp/08-algorithm-identifier.md` | `@v1.0` | v1.1.1           | held — D1/D3 substance unchanged (§0.1) | 2026-08-23 |
```

A pin equal to the cited spec's current version needs **no** row: currency is self-evident. Only a
divergence requires a recorded decision, which keeps every row load-bearing.

**The `Reviewed against` column is normative and is not a restatement of `Pinned`.** It records the
version of the cited spec that the reviewer actually read when reaching the verdict. A hold at
`@v1.0` reviewed against v1.1.1 **expires the moment the cited spec publishes v1.2**, because the
review no longer covers what changed. A hold MUST NOT be recorded once and inherited across
subsequent amendments; it is **re-earned at each one**.

**Why this form.** §3.2's obligation as originally written pointed at the amending author, who must
enumerate every consumer of the decision they are amending — a set that is invisible from the
amendment site. That is not an obligation diligence can discharge: even an erratum made only to re-pin
citations can correct one and leave others stale. The Pin register moves the
record to the **consumer**, who can see exactly what they cite, and makes divergence mechanically
detectable rather than dependent on the amender having gone looking.

**How to check it.** Two conditions are faults, and both can be found mechanically: a pin that diverges
from the cited spec's current version with no register row, and a register row whose
`Reviewed against` version the cited spec has since moved past.

## 4. Suite-level migration policy (implicit-v1 sunset)

The suite operates a single, suite-wide sunset schedule for the legacy corpus. Per the D2d scoping note of §2.3, that corpus is **two** populations: **no-field implicit-v1** records (no `alg_id` field) and **pre-registry explicit-form** records (the deprecated `ed25519+sha256` literal in nested-object or unsigned-metadata encoding, D2d). The schedule sunsets both jointly. The policy below is restated here for suite-level visibility; it is enforced through bindings D2a/D2b/D2c (no-field population) and D2d (pre-registry population).

> **Owned by:** the migration schedule lives in _`eatp/08-algorithm-identifier.md@v1.5`_ §7 (Migration policy) — the conformance-level transition table at §7.2 and the adoption-date binding at §7.1 — enforced through _bindings D2a/D2b/D2c/D2d from `eatp/08-algorithm-identifier.md@v1.5`_ (§4, with D2d at §4.5).

### 4.1 Schedule

| Milestone                                      | Target                    | Effect                                                                                                                                                        |
| ---------------------------------------------- | ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Baseline                                       | EATP v2.2                 | Ed25519 + SHA-256 hard-coded (`eatp/08` §1).                                                                                                                  |
| Conformant accepts dated/witnessed implicit-v1 | through 2028-Q3           | A **Conformant** implementation accepts a dated, witnessed implicit-v1 record per N-suite-3 (D2a + D2c), bounded by adoption date and signed-witness markers. |
| `alg_id` required at Conformant                | 2028-Q4 (target: EATP v3) | **Conformant** requires `alg_id` on every record. Implicit-v1 is permitted only at the **Compatible-Legacy** sub-conformance.                                 |
| Compatible-Legacy removed                      | 2030 (target)             | **Compatible-Legacy** is removed from the registry. All conforming implementations require `alg_id`.                                                          |

### 4.2 Reading the schedule

- Until **2028-Q3**, accepting a dated, witnessed implicit-v1 record is consistent with **Conformant** (subject to the N-suite-3 bounds).
- From **2028-Q4 / EATP v3**, an implementation that still accepts implicit-v1 is at most **Compatible-Legacy**, not **Conformant**.
- From **2030**, **Compatible-Legacy** is removed; implicit-v1 acceptance is non-conformant at every level.

The schedule values above are restated verbatim from the `eatp/08` §7.2 transition table; where this restatement and the owning table differ, the owning table governs. Throughout §4.1 and §4.2, "implicit-v1" denotes the full legacy corpus the schedule sunsets — both the no-field population (D2a/b/c) and the pre-registry explicit-form population (D2d) — per the §2.3 D2d scoping note; the milestone dates and conformance-level transitions apply identically to both.

---

## 5. Conformance

An implementation's suite-level conformance is determined by the conjunction of:

1. **Per-invariant conformance** — satisfying each of N-suite-1 .. N-suite-7 as restated in §2, at the level required by its target EATP version (see the migration schedule, §4).
2. **Citation conformance** — every normative citation it issues pins the owning spec's version per §3.1, and any amendment it owns emits the §3.2 amendment-issue.
3. **Migration conformance** — its implicit-v1 posture matches the milestone in force per §4.

| Level                 | Suite-level requirement                                                                                                                                                                         |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Compatible-Legacy** | Satisfies the suite invariants except where a transitional allowance (implicit-v1, per §4) applies, and only while that allowance remains in the schedule. Time-bounded; removed at 2030.       |
| **Conformant**        | Satisfies every suite-level MUST in §2, §3, and §4 in force at the implementation's target EATP version, with no reliance on a removed transitional allowance.                                  |
| **Complete**          | Conformant, and additionally supports the OPTIONAL sub-conformances where the deployment calls for them — notably the FailAudited Operator Override (§2.7) with all three mandatory attributes. |

Because this is a thin document, an implementation does not conform to _this_ document independently of the owning specs: satisfying a suite invariant means satisfying the owning decision it cites. This document binds the citation, not the definition.

---

## 6. References

### Normative — owning specs

- `eatp/08-algorithm-identifier.md@v1.5` — bindings D1 (§3.4), D2a/D2b/D2c (§4.1/§4.2/§4.3), D2d (§4.5, pre-registry explicit form), D3 (§3.2); migration policy §7 (§7.1 adoption-date binding, §7.2 transition table). Re-pinned from `@v1.0` per the EATP-08 §8 amendment-issue (v1.1 added D2d; v1.1.1 sharpened its bare-literal reading), then to `@v1.2`, which amends D1; see §3.3.
- `eatp/09-tiered-audit-dispatcher.md@v1.7` — binding N9-D-01 (§3.2, dispatcher mediation). Re-pinned `@v1.0` → `@v1.1` after the EATP-09 v1.1 erratum landed, then `@v1.1` → `@v1.1.1` after the v1.1.1 erratum; neither amends N9-D-01 (v1.1 amends N9-S-01 / the tier set, v1.1.1 corrects §11 Appendix A), so the N-suite-5 claim is unchanged (suffix-only re-pins, §3.3). v1.3 to v1.7 leave N9-D-01 unchanged as well.
- `eatp/10-shamir-recovery.md@v1.4` — binding D6 (§8; §8.1 N8-PO-01, §8.2 N8-PO-02). Re-pinned `@v1.0` → `@v1.1` after the EATP-10 v1.1 erratum landed; the erratum amends N8-R-04 over-supply / N8-A-01, NOT D6, so the N-suite-7 claim is unchanged (suffix-only re-pin, §3.3).
- `eatp/11-posture-store.md@v1.5` — binding D5 (§5.1; N3-EP-01, N3-EP-02, N3-D-03, N3-R-01; consumer-side N3-A-03). Re-pinned `@v1.0` → `@v1.1` after the EATP-11 v1.1 erratum landed; the erratum adds the N3-A-04a sealed-tier interlock and widens N3-A-06, NOT D5, so the N-suite-6 claim is unchanged (suffix-only re-pin, §3.3).
- `pact/04-mcp-governance-enforcer.md@v1.12` — binding D7 co-owned (§6; N4-21, N4-22, N4-24..N4-29, N4-2). Re-pinned `@v1.0` → `@v1.0.2` (suffix-only). v1.0.1 was a documentation-grade re-pin erratum; v1.0.2 closed E1 (the FailClosed reason-code contradiction) and E2 (the dual-specified `held_resolved` field set). **E1 does amend N4-21**, an anchor this document cites at §2.7 — it adds `engine_unavailable_held` to N4-21's closed enumeration and makes N4-21 the sole owner of the set — but the N-suite-4 restatement hoists the FailClosed default and the three FailAudited attributes, **not** the reason-code enumeration, so the hoisted claim is unchanged. E2 amends §3.6 (N4-10/N4-13/new N4-13a), outside §6. This is the disposition PACT-04's own v1.0.2 amendment-issue prescribes for its citing specs. Re-pinned again `@v1.0.2` → `@v1.1` after PACT-04's v1.1 erratum, which touches §3.3, §6.3, §8 V2, §10.1 and §11 and no D7 surface; see §3.3. **v1.7 amends D7** at N4-21, and §2.7 follows it (E4).
- `interoperability/02-mcp-transports.md@v1.6` — binding D7 co-owned (§3.2 N6, §3.3 inheritance). Re-pinned `@v1.0` → `@v1.1` after MCP-02's v1.1 erratum, which corrects the §3.3 tier name and no D7 surface; see §3.3.
- `eatp/03-operations.md@v0.6` — AUDIT operation lifecycle (referenced by §2.4 for the audit-emission question of which operations create anchors; the citation is version-pinned, but **no suite-level invariant is hoisted onto it** — see §2.4's scoping note).
- `eatp/02-trust-lineage-chain.md@v0.9` — Element 5, B-7(b) and B-7(b-bis): the two framings of an Audit Anchor and what its hash covers. `eatp/08` §3.4 defers to it; no suite-level invariant is owned there.

### Standards

- [RFC 2119] Bradner, S., "Key words for use in RFCs to Indicate Requirement Levels", BCP 14, RFC 2119, March 1997.
- [RFC 8174] Leiba, B., "Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words", BCP 14, RFC 8174, May 2017.

---

## Appendix A — Invariant-to-owner map

| Invariant        | Title                                                                       | Owning citation                                                                                                         | Anchor                           |
| ---------------- | --------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | -------------------------------- |
| N-suite-1        | `alg_id` first in canonical form                                            | binding D3 from `eatp/08-algorithm-identifier.md@v1.5`                                                                | §3.2                             |
| N-suite-2        | Parent's algorithm AND canonical form                                       | binding D1 from `eatp/08-algorithm-identifier.md@v1.5`                                                                | §3.4 (+§3.4.1, V3)               |
| N-suite-3        | Dated, witnessed implicit-v1 acceptance (no-field + D2d pre-registry forms) | bindings D2a/D2b/D2c/D2d from `eatp/08-algorithm-identifier.md@v1.5`                                                  | §4.1 / §4.2 / §4.3 / §4.5        |
| N-suite-4        | Fail-closed default; FailAudited sub-conformance                            | binding D7 from `pact/04-mcp-governance-enforcer.md@v1.12` + `interoperability/02-mcp-transports.md@v1.6` (co-owned)     | pact/04 §6; interop/02 §3.2–§3.3 |
| N-suite-5        | Audit-anchor dispatch mediation                                             | binding N9-D-01 from `eatp/09-tiered-audit-dispatcher.md@v1.7`                                                        | §3.2                             |
| N-suite-6        | `effective_posture` downgrade dominance                                     | binding D5 from `eatp/11-posture-store.md@v1.5`                                                                         | §5.1 (+§5.2, §3.3, §7.1)         |
| N-suite-7        | Recovery downgrade with cooling-off                                         | binding D6 from `eatp/10-shamir-recovery.md@v1.4`                                                                       | §8.1 / §8.2                      |
| Migration policy | Legacy-corpus sunset schedule (no-field + D2d)                              | bindings D2a/D2b/D2c/D2d from `eatp/08-algorithm-identifier.md@v1.5`; schedule at §7.2, adoption-date binding at §7.1 | §7                               |

## Appendix B — Decision labels (informative)

The suite's specifications refer to eight shared decisions by the labels D1 to D8. Each is owned by the clause named here, which holds its text.

| Label | Subject | Owner |
| --- | --- | --- |
| D1 | A parent's hash is computed under the parent's algorithm and canonical form | `eatp/08` §3.4 |
| D2a, D2b, D2c, D2d | Acceptance of records signed before `alg_id` was adopted | `eatp/08` §4.1, §4.2, §4.3, §4.5 |
| D3 | `alg_id` comes first in the canonical form | `eatp/08` §3.2 |
| D4 | The global anchor, and its external witness at Complete | `eatp/09` §5 |
| D5 | Effective posture across dimensions | `eatp/11` §5.1 |
| D6 | Posture and cooling-off after a recovery | `eatp/10` §8 |
| D7 | Fail closed under unavailability | `pact/04` §6 and `interoperability/02` §3.2 and §3.3 |
| D8 | A forced install stays within the ancestor envelopes | `pact/05` §7 |

---

_This document is released by the Terrene Foundation under CC BY 4.0. It is a thin normative artefact: it binds citations to owned decisions and states suite-wide invariants and policies; it does not re-define any decision. PACT is a ratified Foundation standard._
