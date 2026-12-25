# PACT-05: ENVELOPE.md Schema and Permission-to-PACT-Dimension Mapping

**Status**: Published; v1.7 amendment (supersedes v1.6)
**Version**: 1.7
**Date**: 2026-12-25
**License**: CC BY 4.0
**Editor**: Terrene Foundation Standards Working Group

---

## 0. Conventions

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** in this document are to be interpreted as described in RFC 2119 and RFC 8174.

Conformance levels referenced by this spec follow `eatp/07-conformance.md@v0.11` and the suite-level conformance taxonomy defined in `eatp/00-suite-conformance.md@v1.2` §5: **Compatible-Legacy**, **Conformant**, **Complete**.

This spec inherits the suite-level cross-cutting decisions D1, D3 from `eatp/08-algorithm-identifier.md@v1.5` (algorithm identifier on every signed envelope record), D2a/b/c/d from the same spec (implicit-v1 **and pre-registry explicit-form** backward compatibility for envelope attestations and their chained parents), D4 from `eatp/09-tiered-audit-dispatcher.md@v1.7` (audit emission for install events), and D5 from `eatp/11-posture-store.md@v1.5` (effective posture function for install-time posture gating). It owns D8 (`force_install` ⊆ ancestor envelope chain) and the C1 classification-ordering reconciliation. Citations are version-pinned per `eatp/00-suite-conformance.md@v1.2` §3.

## 0.1 Errata summary (v1.1)

This version is an erratum over the Published v1.0, correcting two blocker-class defects and two minors. Each entry names the defect closed and the section that closes it. The defects were present in the Published v1.0 copy, so this is an erratum against a published standard, not a draft fix.

| Erratum | Defect in v1.0                                                                                                                                                                                                                                                                        | Resolution in v1.1                                                                                                                                                                                                                                                                                         |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| B1      | §3.6 authoring field names, units, and the `pii_handling` enum do **not** validate against the canonical `constraint-envelope.schema.json`; an implementer following §3.6 emits non-schema-conformant JSON, so V1 (JCS fixture) and V9 (round-trip to a schema instance) cannot hold. | §3.6.1–3.6.5 align every dimension block to the canonical `$defs` verbatim (renames, the minutes→seconds unit change, the `operating_hours`/`rate_limit` reshape, and the `pii_handling` enum remap `deny→none`/`redact→anonymized`/`allow→full_access`). §6.1 stage 3 and V1/V9 now hold directly. (B1.)  |
| B2      | §4.2 classification reconciliation rested on a JSON-`enum` "schema ordering" that is not normative, and remapped wire `restricted` to mean `C3=SECRET` — a new case of a name that misleads, worse than the ordering drift it set out to fix.                                                            | §4.2 redesigned **name-honest + ordinal-only** (B2-i): `C0→public`, `C1→restricted`, `C2→confidential`, `C4→top_secret`, with `C3=SECRET → internal` (the orphan slot; lossless bijection). Engine comparison MUST use the PACT-canonical ordinal only (N7-C-02). §4.3 honest-limitations rewritten. (B2.) |
| C-1     | `content_classification` schema enum has no `top_secret`; `content_classification: C4` had no wire target.                                                                                                                                                                            | N7-C-04 caps `content_classification` at C3 (`content-classification-exceeds-channel-ceiling` at compile). (C-1.)                                                                                                                                                                                          |
| I-1     | Appendix A never showed the compiled wire JSON, so the C3→`internal` compile step was asserted, not demonstrated.                                                                                                                                                                     | §12 Appendix A appends the compiled `constraint-envelope.schema.json` instance end to end. (I-1.)                                                                                                                                                                                                          |

**Wire-semantic break (B2).** Under v1.0, wire `internal` meant `C1` and wire `restricted` meant `C3`; under v1.1 the mapping is name-honest (wire `restricted` = `C1`, wire `internal` = `C3`). A v1.0 record's classification token is silently re-read under v1.1, so SDK consumers MUST re-emit, not reinterpret in place — see the §9.1 migration note. Released as **MINOR** (not MAJOR) because v1.0's B1 field breakage means no fully schema-valid v1.0 envelope could exist, and the v1.0 mapping was itself the defect. **Downstream coupling:** PACT-04 cites `binding D8, §4, §5 from pact/05-envelope-schema.md@v1.0`; B2 changes the §4 reconciliation it inherits, so PACT-04 is re-pinned to `@v1.1` and re-validated in the same correction. SDK consumers take the wire-format (B1) and classification-token (B2) changes.

**Co-landing schema alignment.** In the same release, `Communication.allowed_recipient_hosts` was promoted from a PACT-05 reverse-DNS extension into the **canonical** `constraint-envelope.schema.json` at schema **v1.1** (the egress host allowlist). PACT-05 is updated to treat it as a first-class Communication field (N7-Y-03, §3.6.5; §5.1 mapping; the §12 Appendix A compiled instance) and adds the fail-closed runtime rule the schema cannot express (absent allowlist + network capability ⇒ `external_communication_requires_approval` MUST be true). A broken schema-path citation is corrected to `interoperability/schemas/constraint-envelope.schema.json@v1.1`.

### 0.1.1 Errata summary (v1.2)

**If you built to vector V3 as printed in v1.0 or v1.1, recheck the direction of your comparison.** V3 said that the higher ordinal is the more restrictive ceiling. That was wrong. `max_classification` is a ceiling on what may be read, so the **lower** ordinal is the more restrictive ceiling: `C1` permits less than `C2`. The higher ordinal marks the more sensitive content, not the tighter limit. An implementation with the direction reversed picks the wider of two ceilings when it intersects envelopes, and so grants access that one of them denies.

| Erratum | Defect in v1.1 | Resolution in v1.2 |
| ------- | -------------- | ------------------ |
| **B3** (direction of ceiling comparison) | V3 required `C2` to be returned as more restrictive than `C1`, and `C3` as more restrictive than `C2`. §2 and the introduction to §4 described the comparison the same way round. §4.2 Property 2 and N7-C-02 required a comparison without saying which direction wins. V4 and V6 already treated the lower ordinal as the tighter ceiling, as does PACT Core Thesis §5.3, so the specification contradicted itself. | §2, §4, §4.2 Property 2, N7-C-02 and V3 state that the lower ordinal is the more restrictive ceiling and the higher ordinal is the more sensitive content. **V3's expected result changes.** |
| **B4** (a second widening primitive) | §2 and §10.2 called `force_install` the only widening primitive. PACT Core Thesis §9 defines a second, emergency bypass. | Both passages say that `force_install` is one of two. The rules that bound `force_install` (§7) are unchanged. |
| **B5** (which Role installed) | N7-FI-03 recorded the installer by address only. An address changes when the structure is reorganised, so an older record could point to the wrong Role. `pact/01-accountability-grammar.md@v1.2` N1-A-05 requires every record that names a node to carry its stable identifier as well. | N7-FI-03 requires the installer Role's stable identifier beside the address, the §6.2 report shape has a field for it, and **V7 checks for it**. |
| **B6** (the 60× note) | §9.1 said that writing a minute value into a seconds field always under-constrains. That is true of a cooldown. A maximum duration becomes 60 times too short, which over-constrains. | §9.1 states both. The conversion is still required. |

**What does not change.** The ordinals, the §4.2 mapping to wire tokens, the canonical schema, the §5 mapping table and D8 are as in v1.1. No stored envelope needs to be re-emitted because of this erratum. `force_install` anchors gain one field; anchors already written are not rewritten. Vector numbers are unchanged. The expected results of V3 and V7 differ, and no others.

Released as **MINOR** because an implementation that passed V3 as printed now fails it, and because `force_install` anchors need a new field.

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). Previously published specifications that cite this one, each re-read against v1.2 on 2026-12-23:

- `pact/04-mcp-governance-enforcer.md` inherits D8, §4 and §5. Its own check, `request.classification ≤ envelope.max_classification`, already has the right direction, so its text does not change. It enforces whatever ceiling composition produces, so a deployment whose composition was reversed enforced too wide a ceiling there too.
- `interoperability/02-mcp-transports.md` cites the transitive composition of `mcp:<server-name>`. It compares no classifications. Re-pin only.
- `eatp/09-tiered-audit-dispatcher.md` cites this specification as a source of audit events. No event, tier or severity changes; one event's body gains a field, which the dispatcher does not read. Re-pin only.

Origin: found while preparing PACT-01 (`01-accountability-grammar.md`) and PACT-02 (`02-operating-envelope.md`), published with this version. The V3 error can be seen by comparing V3 with V4 in v1.1, and with PACT Core Thesis §5.3, where `min(CONFIDENTIAL, RESTRICTED) = RESTRICTED`.

### 0.1.2 Errata summary (v1.3)

| Erratum | Defect in v1.2 | Resolution in v1.3 |
| ------- | -------------- | ------------------ |
| **B7** (a posture floor checked once) | **N7-V-04** checked the installer's posture only at install. A skill that requires `Continuous Insight` stayed usable after the installer fell to `Supervised`, so the grant outlasted the check it was conditional on. EATP-11 v1.2 makes such falls routine, because a raise made on evidence now ends with the evidence. | New **N7-V-04a**: the floor applies at every execution. While the posture is below it, the binding is suspended and grants nothing. New vector **V11**. |
| **B8** (a broken reference) | The `network:*` row of §5.1 cited `N7-N-01`, which was never defined. | The row states the rule in words, as the `/etc/` row does. The rule does not change. |

**What an existing deployment must do.** Apply N7-V-04a on adopting v1.3, to every binding whose envelope declares `requires_posture`, including those already installed. Nothing needs to be reinstalled. An envelope that declares no floor is not affected.

Released as **MINOR** because an implementation that passed v1.2 must now check the floor at execution. V1 to V10 are unchanged.

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). Citing specs requiring re-validation: `pact/04-mcp-governance-enforcer.md`, `pact/01-accountability-grammar.md`, `pact/02-operating-envelope.md`, `interoperability/02-mcp-transports.md` and `eatp/09-tiered-audit-dispatcher.md`. D8, the §4.2 table and the rules of §5 are unchanged. No audit event is added.

### 0.1.3 Amendment summary (v1.4)

Released with the Audit Anchor layout `eatp-record-1` of `eatp/02-trust-lineage-chain.md` v0.4.

| Change | Gap in v1.3 | Resolution in v1.4 |
| ------- | -------------- | ------------------ |
| **C1** (profiles and names) | §6.6 named the anchors and fixed neither their members nor a prefix for their names. | §6.6.1 gives a profile for each, §6.6.2 a fixture, and each takes its `pact_` name on an anchor that carries `record_format`. |
| **C2** (one record for each call) | **N7-T-03** and **V5** asked for a separate anchor on each call to an MCP server without an envelope, beside the verdict anchor of PACT-04. | The verdict anchor is the record, with reason `mcp_call_without_server_envelope` at severity HIGH. |
| **C3** (the acknowledgement) | **N7-FI-03** recorded the phrase the installer typed. Typed text inside a signature can name a person and can never be removed. | A fixed marker is recorded in its place. The confirmation screen does not change. |
| **C4** (members the report lacked) | **N7-T-02** and **N7-FI-03** require content that the §6.2 report had no place for, and the installer Role's stable identifier was marked as required on one anchor only. | §6.2 has the three members, and the identifier is required on every anchor that names the installer. |
| **C5** (`force_install` and runtime calls) | **N7-T-03** let a skill installed with `force_install=True` call an MCP server that has no `ENVELOPE.md`. PACT-04 N4-31 and N4-32 block the same call. An enforcer could satisfy one specification and fail the other. | `force_install=True` permits the install only. The calls need a runtime override under PACT-04 N4-32 (N7-T-03, §5.1, §10.4, V5). **This narrows what v1.3 allowed.** |
| **C6** (an early refusal could not be recorded) | An install refused for a missing `skill_id`, or because a posture cannot be resolved, has no value for some members of the report. | Those members may be `null` (§6.6.1). The code for the posture case is `posture_store_unavailable` (N7-V-04). |
| **C7** (free text in signed bytes) | The report copies text an author wrote, which can name a person or hold an address and can never be removed from a signed anchor. | The text is carried as a commitment, and an address as its host (§6.6.1). |

**What an existing deployment must do.** A deployment that relied on `force_install=True` to let a skill call an MCP
server with no `ENVELOPE.md` must act before it adopts v1.4. It either gives the server an `ENVELOPE.md`, or configures a
runtime override under PACT-04 N4-32: one confirmation by the operator for the deployment, or a person's confirmation of
each call. Until it does, those calls are `Blocked`. The skill need not be reinstalled, and its `force_install` record stands.

**What does not change.** D8, the §4.2 table, the canonical schema and the outcome of every install. In the §5 mapping
table only the row for a server without an envelope changes, to follow C5.
An anchor issued before an implementation adopts `eatp-record-1` keeps the name, members and layout it was signed with, and
is not rewritten. V5 names a different record and expects the calls to be `Blocked` without an override; no other vector changes.

Released as **MINOR** because an implementation that passed v1.3 must change what it records, and must refuse calls that v1.3 allowed.

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). Citing specs requiring re-validation:
`eatp/09-tiered-audit-dispatcher.md`, `pact/01-accountability-grammar.md`, `pact/02-operating-envelope.md`,
`pact/04-mcp-governance-enforcer.md` and `interoperability/02-mcp-transports.md`.

### 0.1.4 Amendment summary (v1.5)

| Change | Gap in v1.4 | Resolution in v1.5 |
| ------- | -------------- | ------------------ |
| **C8** (an envelope or a chain that cannot be read) | Stage 4 of §6.1 had a code for a posture that cannot be resolved, and none for a `RoleEnvelope` or an ancestor chain that cannot be read, missing or lapsed. | **N7-V-06**: `envelope_resolver_unavailable`, the code PACT-04 N4-21 already uses for an envelope store that cannot be reached. An envelope that is missing or lapsed has the code of `pact/02` N2-EE-01a, and the record names its role in the new member `envelope_not_in_force_role` (§6.6.1). |
| **C9** (refusals without a code) | The profile of `pact_skill_install_rejected` requires an `error_code`. Seven refusals had none. | **N7-V-07** gives one code for each refusal and the order of the checks. |
| **C10** (a refused upgrade) | §6.7 had no row for an upgrade refused before the two envelopes are compared. | It has the anchor that N7-V-07 names, and the old binding stays (§6.7). |

**What does not change.** D8, the §4.2 table, the §5 mapping table, every subtype, every member already defined and every published fixture. `record_format` stays `eatp-record-1`. No install that v1.4 required to be refused is now allowed.

**What an existing deployment must do.** Refuse an install whose envelopes cannot be read, and record the codes of N7-V-07. A verifier that knows only v1.4 rejects a record with the new member, so update verifiers before emitters.

Released as **MINOR** because an implementation that passed v1.4 must change what it records. Vectors V12 and V13 are new.

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). Citing specs requiring re-validation:
`eatp/02-trust-lineage-chain.md`, `eatp/09-tiered-audit-dispatcher.md`, `pact/01-accountability-grammar.md`,
`pact/02-operating-envelope.md`, `pact/04-mcp-governance-enforcer.md` and `interoperability/02-mcp-transports.md`.

### 0.1.5 Amendment summary (v1.6)

| Change | Gap in v1.5 | Resolution in v1.6 |
| ------- | -------------- | ------------------ |
| **C11** (one person's installs over time) | N7-FI-05 required the ledger to list any installer's force-installs over any period. No purpose was stated and no use was refused. | The ledger answers by time range, by skill and by what is in force. The last lists every widening in force with its expiry. The ledger, and the systems that hold the anchors, refuse one person's past installs, a count of them and a ranking, to everyone. An installer is treated as a person unless shown to be software (N7-FI-05). |
| **C12** (an expiry that cannot be reconciled) | N7-FI-06 did not say what happens to an expired `force_install` when the envelopes cannot be read. Neither expiry anchor can then be filled in. | The wider grant still ends. The skill is granted nothing until the reconciliation has run (N7-FI-06, item 4). |

**What does not change.** D8, what `force_install` may widen, its audit anchors, the §4.2 table, the §5 mapping table, every subtype and every published fixture.

**What an existing deployment must do.** Remove the query by installer over time, add the query for entries in force with their expiry, leave the installer out of answers by time and by skill, put the same refusal in the systems that hold the anchors, and test it. No ledger entry is rewritten; the purpose is added to entries made from now on. Apply item 4 of N7-FI-06 to every `force_install` binding, those already made included.

Released as **MINOR** because an implementation that passed v1.5 must change what its ledger answers and must handle an expiry differently. Vectors V14 and V15 are new.

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). Citing specs requiring re-validation:
`eatp/02-trust-lineage-chain.md`, `eatp/09-tiered-audit-dispatcher.md`, `pact/01-accountability-grammar.md`,
`pact/02-operating-envelope.md`, `pact/03-knowledge-clearance.md`, `pact/04-mcp-governance-enforcer.md`,
`pact/06-governance-telemetry.md`, `pact/07-limits-schedule-binding.md` and `interoperability/02-mcp-transports.md`.

### 0.1.6 Amendment summary (v1.7)

| Change | Gap in v1.6 | Resolution in v1.7 |
| ------- | -------------- | ------------------ |
| **C13** (a misspelt limit) | The schema accepts a limit name that it does not define, and nothing warned the issuer. A reader then treats the limit as not met (`eatp/02` LR-3). | New **N7-S-04**: a tool that issues or compiles an envelope refuses such a name and shows it. A tightening write is not refused for a name already in the stored version. New code `envelope-member-unrecognized` (N7-V-07) and vector V16. N7-Y-01 now covers extension keys only. |
| **C14** (the example of a prefix) | N7-S-03 gave `com.terrene.pact`, which is not the reverse of a Foundation domain. | It gives `foundation.terrene.pact`. |
| **C15** (whom a change above reaches) | Nothing here said how to find whose effective envelope a change to an ancestor's envelope can alter. | §6.6.1 says it, from the records already kept. |

**What does not change.** D8, the canonical schema, the §4.2 table, the §5 mapping table, every subtype and profile, and every published fixture. An envelope already issued stays valid.

**What an existing deployment must do.** Add the check of N7-S-04 to each tool that issues or compiles envelopes. A file with such a name is refused the next time it is compiled, so correct the name, or give it a prefix if it is an extension. The same holds for a new marked delegation or attestation, and for the file of an MCP server that a skill names. An envelope in force that has such a name can still be tightened.

Released as **MINOR** because an implementation that passed v1.6 must refuse what it accepted.

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). Citing specs requiring re-validation:
`eatp/02-trust-lineage-chain.md`, `eatp/09-tiered-audit-dispatcher.md`, `pact/01-accountability-grammar.md`,
`pact/02-operating-envelope.md`, `pact/03-knowledge-clearance.md`, `pact/04-mcp-governance-enforcer.md`,
`pact/06-governance-telemetry.md`, `pact/07-limits-schedule-binding.md` and `interoperability/02-mcp-transports.md`.

### 0.2 Pin register

Cross-spec citations in this document whose pinned version diverges from the cited spec's current
version, with the review that put each one there. Required by `eatp/00-suite-conformance.md` §3.4;
checked mechanically by the Foundation. A pin equal to its target's current version needs no
row. **`Reviewed against` is the version actually read when reaching the verdict** — a hold expires
when the cited spec moves past it, so a hold is re-earned at each amendment, never inherited.

_No divergent pin: every cross-spec citation in this document is current. The `eatp/08-algorithm-identifier.md` `@v1.0` hold recorded here on 2026-08-23 is **discharged**. Its re-validation found that every `eatp/08` site in this spec **delegates** rather than restating — §3.3's `attestation` row, §6.6 and §9 each point at the owning clause — so the obligation was to complete the inherited-decision inventory with **D2d**, not to state a rule. Completing a pointer originates no requirement and changes no implementation behaviour, since D2a/b/c/d already bind every signed-record consumer in the suite (`eatp/08` §10 Appendix A; N-suite-3), so **this spec's version does not move**: the change is citation bookkeeping._

_`eatp/11-posture-store.md` re-pinned `@v1.1.1` → `@v1.2` and `eatp/07-conformance.md` `@v0.5` → `@v0.6` on 2026-12-23. **Reviewed against** v1.2 and v0.6. **Basis for `eatp/11`:** the D5 function that N7-V-04 calls is unchanged, but what it returns can now fall without a write, and **this spec is affected in substance**; N7-V-04a (§0.1.2, B7) is the re-validation. **Basis for `eatp/07`:** it adds a pointer only, and the conformance levels cited here are unchanged._

_`eatp/00-suite-conformance.md` re-pinned `@v1.0.1` → `@v1.0.2` on 2026-12-23. **Reviewed against** v1.0.2, which changes N-suite-7 (§2.6) only. **Basis:** this spec cites §4, which is unchanged. Suffix-only._

_`eatp/08-algorithm-identifier.md` re-pinned `@v1.1.1` → `@v1.2` on 2026-12-23. **Reviewed against** v1.2, which amends D1 (§3.4: an anchor carrying `record_format` is hashed as `eatp/02` B-7(b-bis) states) and exempts anchors already in a chain from re-signing (§7.3). **Basis:** D1 for a chained parent is **affected** only where the parent is an Audit Anchor, and §6.6.1 takes that rule from `eatp/02` B-7. The envelope record and the publisher's attestation (§3.4) are not Audit Anchors. D2a to D2d and D3 are unchanged._

_`eatp/09-tiered-audit-dispatcher.md` re-pinned `@v1.2` → `@v1.3` on 2026-12-23. **Reviewed against** v1.3, which adds the kept `DispatchReceipt` and the signed-tier check (§3.2), `prior_anchor_hash` on a purge (§4.3), profiles (§4.4), the Merkle construction (§5.2) and clauses 7 to 9 of N9-X-03. **Basis:** the `safety` and `delegation` tiers, which every anchor of §6.6 uses, and D4 are unchanged. The diff report of §6.2 is still the body of the install anchor, now through the profiles of §6.6.1._

_`eatp/11-posture-store.md` re-pinned `@v1.2` → `@v1.3` on 2026-12-23. **Reviewed against** v1.3, which gives the posture anchors a fixed layout (§6.5), makes `reason` a code (N3-T-01) and forbids new identifiers that contain `@` (N3-R-04). **Basis:** `effective_posture` (N3-EP-01) and N3-EP-08, which N7-V-04 and N7-V-04a call, are unchanged._

_`pact/01-accountability-grammar.md` re-pinned `@v1.0` → `@v1.1` on 2026-12-23. **Reviewed against** v1.1, which gives its anchors profiles (§6.2) and carries names as commitments (N1-R-02, N1-V-17). **Basis:** N1-A-05, the stable identifier beside an address, is unchanged, and §6.2 now applies it to every anchor that names the installer._

_`interoperability/02-mcp-transports.md` re-pinned `@v1.2` → `@v1.3` on 2026-12-23. **Reviewed against** v1.3, which names the unsigned member that carries the transport tag and maps N4, V1 and V2 to the new anchor layout (N4). **Basis:** the pre-invocation hook that N7-T-01 relies on is unchanged._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.3` → `@v0.4` on 2026-12-23. **Reviewed against** v0.4, which fixes the signed layout of an Audit Anchor in Element 5 (B-0 to B-7) and closes its signed members to unlisted ones. **Basis:** the delegation lineage used by N7-FI-01(b) and V6 is unchanged. Element 5 is followed in §6.6.1._

_`eatp/00-suite-conformance.md` re-pinned `@v1.0.2` → `@v1.1` on 2026-12-23. **Reviewed against** v1.1, which restates D1 and D7 as amended (§2.2, §2.7) and notes where `alg_id` sits in substrate framing (§2.1). **Basis:** this spec cites §4, which is unchanged._

_`eatp/07-conformance.md` re-pinned `@v0.6` → `@v0.7` on 2026-12-23. **Reviewed against** v0.7, which excludes an Audit Anchor already in a chain from automatic re-signing and names all nine clauses of N9-X-03. **Basis:** this spec cites it for the names of the conformance levels, which are unchanged._

_`eatp/09-tiered-audit-dispatcher.md` re-pinned `@v1.3` → `@v1.4` on 2026-12-23. **Reviewed against** v1.4, which fixes the signed form of a `DispatchReceipt` (N9-D-06), refuses a second dispatch of the same signed anchor where it carries `record_format` (N9-D-07), allows a `null` range on `tier_compacted` and `tier_purged` (§4.4), and extends N9-X-01 and N9-X-03 (keys, markers, purge receipts, head proofs, evidence lines and the end of an export). **Basis:** the `safety` and `delegation` tiers, which every anchor of §6.6 uses, and D4 are unchanged._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.4` → `@v0.5` on 2026-12-23. **Reviewed against** v0.5, which bars an old-form anchor from a tier that has ever accepted its emitter's adoption anchor, says whose an earlier anchor is, has every adoption marker exported, and says which positions a verifier reports as `position-unproven` (B-0b). **Basis:** the delegation lineage used by N7-FI-01(b) and V6, and the layout that §6.6.1 follows, are unchanged._

_`pact/04-mcp-governance-enforcer.md` re-pinned `@v1.7` → `@v1.7.1` on 2026-12-23. **Reviewed against** v1.7.1, which rewords one sentence of N4-21 and corrects one basis in its own §0.2. **Basis:** N4-32, which §5.5 here cites for a runtime override, is unchanged._

_`eatp/00-suite-conformance.md` re-pinned `@v1.1` → `@v1.1.1` on 2026-12-23. **Reviewed against** v1.1.1, which rewords one sentence of §2.7. **Basis:** this spec cites §4, which is unchanged._

_`eatp/07-conformance.md` re-pinned `@v0.7` → `@v0.8` on 2026-12-23. **Reviewed against** v0.8, which extends the Level-2 and Level-3 export bullets to match N9-X-03. **Basis:** this spec cites it for the names of the conformance levels, which are unchanged._

_`pact/02-operating-envelope.md` `@v1.1` is a new citation on 2026-12-24. **Reviewed against** v1.1. **Basis:** N7-V-06 takes from N2-EE-01a the code `role-envelope-not-in-force` and the rule that a role envelope that is missing or lapsed grants nothing. From N2-WT-03 it takes the reading that a signature that cannot be verified is a check that cannot run._

_`eatp/09-tiered-audit-dispatcher.md` re-pinned `@v1.4` → `@v1.5` on 2026-12-24. **Reviewed against** v1.5, which names under `delegation` in §4.1 the access decisions that `pact/03` N3P-B-07 sends there, and excepts them from `verify`. v1.5 also fixes the compacted block (N9-R-03), says what a replaced dispatcher key still proves (N9-G-05), and extends clauses 3 to 5 of N9-X-03. **Basis:** the `safety` and `delegation` tiers, which every anchor of §6.6 uses, and D4 are unchanged._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.5` → `@v0.6` on 2026-12-24. **Reviewed against** v0.6, which lists `pact/03`, `pact/06`, `pact/07` and the new versions of `eatp/09` and `pact/04` in the table after B-0, points to the new profiles, lets type `c` commit to another value where a profile says so, and amends B-0b for compacted runs and for emitters whose anchors one dispatcher key signs. **Basis:** the delegation lineage used by N7-FI-01(b) and V6, and the layout that §6.6.1 follows, are unchanged._

_`pact/04-mcp-governance-enforcer.md` re-pinned `@v1.7.1` → `@v1.8` on 2026-12-24. **Reviewed against** v1.8, which adds N4-43, on the blocks that `pact/07` requires, and says that the list of N4-21 covers unavailability only. **Basis:** N4-32, which §5.5 here cites for a runtime override, and the codes of N4-21, one of which N7-V-06 uses, are unchanged._

_`eatp/08-algorithm-identifier.md` re-pinned `@v1.2` → `@v1.3` on 2026-12-24. **Reviewed against** v1.3, which accepts an implicit-v1 record at the start of a chain that has since moved to `alg_id` (D2a, §4.1 condition 3), and says how "previously" is judged in D2b and D2d. **Basis:** D1, D2c and D3 are unchanged. This spec applies D2a, D2b and D2d by reference and restates none of their conditions, so the envelope record keeps its rules. The schedule of §7.2 is unchanged._

_`eatp/00-suite-conformance.md` re-pinned `@v1.1.1` → `@v1.2` on 2026-12-24. **Reviewed against** v1.2, which restates N-suite-3 (§2.3) after D2a changed. **Basis:** this spec cites §4, which is unchanged._

_`eatp/07-conformance.md` re-pinned `@v0.8` → `@v0.9` on 2026-12-24. **Reviewed against** v0.9, which extends the Level-2 and Level-3 export bullets to match N9-X-03. **Basis:** this spec cites it for the names of the conformance levels, which are unchanged._

_`pact/01-accountability-grammar.md` re-pinned `@v1.1` → `@v1.2` on 2026-12-24. **Reviewed against** v1.2, which reports bridge load in totals and shows one approver's counts to that approver alone (N1-B-12, N1-R-05, N1-R-07), and has the systems refuse a list, ranking, series or export by person (N1-R-08). **Basis:** N1-A-05, N1-R-02, N1-V-17 and the **AUTH** members of §6.2, used in §6.6.1, are unchanged._

_`pact/02-operating-envelope.md` re-pinned `@v1.1` → `@v1.2` on 2026-12-24. **Reviewed against** v1.2, which limits who sees one supervisor's figures (N2-DR-04, N2-DR-06 to N2-DR-09), bars peers from a degeneracy finding (N2-DG-05) and has the systems refuse a ranking, a series or an export (N2-DR-08a). **Basis:** N2-EE-01a, N2-WT-01a, N2-WT-03 and N2-WT-05 are unchanged._

_`eatp/08-algorithm-identifier.md` re-pinned `@v1.3` → `@v1.4` on 2026-12-24. **Reviewed against** v1.4, which does not count a witness run by the Foundation for an adoption or first-v2 marker (D2c, §4.3). **Basis:** D1 and D3 are unchanged. §6.6 and the `attestation` row of §3.3 take D2a/b/c/d by reference and restate no condition, so the limit on who may witness a marker needs no edit here._

_`eatp/09-tiered-audit-dispatcher.md` re-pinned `@v1.5` → `@v1.6` on 2026-12-24. **Reviewed against** v1.6, which does not count a witness run by the Foundation as the external witness, and has a Complete dispatcher say who runs each witness (N9-G-06). **Basis:** the `safety` and `delegation` tiers of §4.1 are unchanged, and those are what the install records use. D4 is inherited for the path of an audit record, and no clause here names a witness._

_`eatp/11-posture-store.md` re-pinned `@v1.3` → `@v1.4` on 2026-12-24. **Reviewed against** v1.4, which refuses a person's posture history to others (N3-S-09), limits evidence about a person (N3-S-10) and treats a principal as a person until it is shown to be software (N3-S-11). **Basis:** D5 and N3-EP-08 are unchanged. An install, and each use of a skill, reads the posture in force in order to apply it, which N3-S-09 allows. An install anchor also holds the installer's posture at that moment, so the system that keeps it is bound by N3-S-09. N7-FI-05 now cites N3-S-11 for who is treated as a person._

_`pact/04-mcp-governance-enforcer.md` re-pinned `@v1.8` → `@v1.9` on 2026-12-24. **Reviewed against** v1.9, which refuses a skill's action in every `FailureMode` where its forced install has expired and cannot be reconciled (N4-25), and has the cache check that expiry at every lookup (N4-19). **Basis:** N4-10, N4-21, N4-30 and N4-32 are unchanged. N4-25 now yields to item 4 of N7-FI-06, and N4-19 checks the expiry of every forced install at lookup. Both follow what §7.5 here requires._

_`eatp/00-suite-conformance.md@v1.2` is cited since 2026-12-24 for the conformance levels (§5) and the citation rule (§3), as well as for the migration schedule (§4). The cited sections state these rules. No requirement here changes, so this document's version does not move._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.6` → `@v0.7` on 2026-12-25. **Reviewed against** v0.7, which says how an anchor's signature is made and written (B-7(i)) and what `lineage_hash` covers (B-7(j)), and closes the signed members of Genesis, Delegation, Constraint Envelope and Capability Attestation records that carry its new format marker (LR-1 to LR-7). **Basis:** the delegation lineage used by N7-FI-01(b) and V6, and the layout that §6.6.1 follows, are unchanged. A marked delegation keeps the `override` of §6.6 (LR-2). A marked envelope is the JCS form of the same schema, with numbers as N7-F-04 writes them, and its `chain_ref` is the hash of the delegation that the install created. `envelope_hash` is computed as before and is not that record's hash._

_`eatp/07-conformance.md` re-pinned `@v0.9` → `@v0.10` on 2026-12-25. **Reviewed against** v0.10, which names SIG-1 to SIG-5 of `eatp/08`, and B-7(j) and the format marker of `eatp/02`, at Levels 1 and 2. **Basis:** this spec cites it for the names of the conformance levels, which are unchanged._

_`eatp/08-algorithm-identifier.md` re-pinned `@v1.4` → `@v1.5` on 2026-12-25. **Reviewed against** v1.5, which says what an Ed25519 signature covers, how it is checked and how it is written (§3.5, SIG-1 to SIG-5), adds three error codes and vectors V10 to V12, and has D2a read the date of a Genesis Record from `created`. **Basis:** D1 and D3 are unchanged. §6.6 and the `attestation` row of §3.3 take the signing rules by reference. SIG-1 and SIG-2 now apply. SIG-3 is required on a marked record and recommended on any other._

_`eatp/09-tiered-audit-dispatcher.md` re-pinned `@v1.6` → `@v1.7` on 2026-12-25. **Reviewed against** v1.7, which applies the signature rules of `eatp/08` §3.5 to receipts and global anchors (§3.2, §5.2), lets an export carry the lineage object (N9-X-01) and adds V13. **Basis:** the `safety` and `delegation` tiers of §4.1 and D4 are unchanged._

_`eatp/11-posture-store.md` re-pinned `@v1.4` → `@v1.5` on 2026-12-25. **Reviewed against** v1.5, which has N3-A-02 take the lineage hash of an anchor that carries `record_format` from `eatp/02` B-7(j). **Basis:** D5, N3-EP-08 and N3-S-11 are unchanged._

_`pact/04-mcp-governance-enforcer.md` re-pinned `@v1.9` → `@v1.10` on 2026-12-25. **Reviewed against** v1.10, which defines invalidation events (N4-19) and cites version 1.1 of the hook contract. **Basis:** N4-21, N4-30 and N4-32, which this spec cites, are unchanged._

_`interoperability/02-mcp-transports.md` re-pinned `@v1.3` → `@v1.4` on 2026-12-25. **Reviewed against** v1.4, which adds N7 (a Capability Attestation when a connection opens, and proof of possession) and cites version 1.1 of the hook contract. **Basis:** the pre-invocation hook that N7-T-01 relies on fires as before._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.7` → `@v0.8` on 2026-12-25. **Reviewed against** v0.8, which fixes the form in which a party proves that it holds a key (KP-1 to KP-6), has a delegator obtain that proof before it names a new key in a marked delegation (KP-5), lets `delegate_key` name the key of an agent that signs only such proofs, and says who may issue a Capability Attestation for an agent (LR-7, *Who may attest*). **Basis:** the delegation lineage used by N7-FI-01(b), LR-2 and LR-3 as N7-S-04 cites them, and the layout that §6.6.1 follows are unchanged. No clause here names a delegate's key._

_`eatp/07-conformance.md` re-pinned `@v0.10` → `@v0.11` on 2026-12-25. **Reviewed against** v0.11, which has Level 1 make and check possession proofs as `eatp/02` KP-1 to KP-5 state, and has Levels 1 and 2 apply *Who may attest* of its LR-7. **Basis:** this spec cites it for the names of the conformance levels, which are unchanged._

_`interoperability/02-mcp-transports.md` re-pinned `@v1.4` → `@v1.5` on 2026-12-25. **Reviewed against** v1.5, which fixes the form of the caller's proof, has every request carry the attestation and a proof of its own, and says which attestations and agents a server accepts (N7, V7, V8). **Basis:** the pre-invocation hook that N7-T-01 relies on fires as before._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.8` → `@v0.9` on 2026-12-25. **Reviewed against** v0.9, which lists the profile of `caller_refusals` and the new versions of `eatp/06`, `pact/04` and `interoperability/02` in the table after B-0 and under *Profiles*. **Basis:** the delegation lineage, LR-2 and LR-3 as N7-S-04 cites them, and the layout that §6.6.1 follows are unchanged._

_`pact/04-mcp-governance-enforcer.md` re-pinned `@v1.10` → `@v1.11` on 2026-12-25. **Reviewed against** v1.11, which has the client's answers and the messages of a server on stdio evaluated (N4-3, §4.2), adds the value `input_required` of `result_status` (N4-11), has a kept result checked each time it is given (N4-14), and has an approval recorded only after the transport has answered (N4-10). **Basis:** N4-19, N4-25 and the reasons that N4-10 gives for a re-hold are unchanged. A forced install or a binding that ended during a hold still causes one, before the transport is asked._

_`interoperability/02-mcp-transports.md` re-pinned `@v1.5` → `@v1.6` on 2026-12-25. **Reviewed against** v1.6, which reads MCP at revision 2026-07-28, says when a call counts as interrupted (N6), what the caller receives (N8) and how refused callers are counted (N9), and requires stdio only of a server that a client starts (N1). **Basis:** N7-T-01 is **affected in substance**: `pre-invocation` also fires when the client's answers arrive, so the intersection is applied to them too. On an older revision that is the intersection captured for the call. The rule does not change._

_`interoperability/shared-hook-contract.md` re-pinned `@v1.1` → `@v1.2` on 2026-12-25. **Reviewed against** v1.2, which fires `stream-frame` on every transport, gives every member a name and a type, and adds three calls about the end of a hold. **Basis:** N7-V-04a is **affected in substance**: it needs the skill that made a call, which the contract now passes as `skill_id`. A transport that cannot tell must not serve skills, so a suspended binding is not missed. The hook of N7-T-01 is unchanged._

_`pact/04-mcp-governance-enforcer.md` re-pinned `@v1.11` → `@v1.12` on 2026-12-25. **Reviewed against** v1.12, which lets a deployment limit the open holds of each agent (N4-44, `hold_limit_reached`) and recommends that the person who decides is told when another call of the same agent is equal (§10.3). **Basis:** N4-10, N4-19, N4-21, N4-25 and N4-32 are unchanged. The limit turns a hold into a refusal and widens nothing._

## 1. Scope

PACT Core Thesis §5.2 specifies the three-layer envelope architecture: a standing `RoleEnvelope` for each role, an ephemeral `TaskEnvelope` for each task, and a computed `EffectiveEnvelope` (intersection of all ancestor envelopes). PACT Core Thesis §5.7 specifies the EATP record mapping for envelope events (Delegation Record, Constraint Envelope, Audit Anchor of subtype `envelope_modified`). The EATP interoperability schema `constraint-envelope.schema.json` specifies the on-the-wire JSON form of a constraint envelope. None of these specifies:

1. A markdown-native authoring format that an external skill author can hand-edit, or that a skill ingest tool can auto-generate as a companion file beside `SKILL.md`.
2. A normative mapping from external-ecosystem permission strings (`bash:*`, `read_file:./`, `network:*`, `mcp:<server-name>`, etc.) to the five PACT constraint dimensions (Financial, Operational, Temporal, Data Access, Communication).
3. The install-time validator contract that reconciles a skill's envelope request against the installing role's standing `RoleEnvelope` and against the role's ancestor envelope chain.
4. The classification taxonomy reconciliation between PACT thesis (`C0..C4 = PUBLIC/RESTRICTED/CONFIDENTIAL/SECRET/TOP SECRET`) and the canonical interop schema (`public/internal/confidential/restricted/top_secret` with an inverted ordering between `confidential` and `restricted` and an additional `internal` level). This drift is silent under name-translation alone; it requires an ordering reconciliation.
5. The CARE Mirror Thesis override pattern for skill ingest, namely `force_install=True`: a deliberate human choice to widen the operating envelope at install time, bounded by the ancestor envelope chain, audited at HIGH severity, and time-expirable.
6. The fallback semantics when a skill names an MCP server (`mcp:<server-name>`) that itself has no `ENVELOPE.md`. The transitive composition path is undefined unless the fallback is specified.

This specification fills those six gaps. It defines `ENVELOPE.md` as a YAML-frontmatter markdown authoring format, publishes the permission mapping table, specifies the install-time validator contract, publishes a normative classification ordering reconciliation table that resolves names AND orderings, defines `force_install` as a CARE override bounded by the intersection of role-envelope inheritance and EATP delegation lineage chains (D8), and specifies default-deny for envelope-less MCP servers.

This spec depends on `eatp/08-algorithm-identifier.md@v1.5`, `eatp/09-tiered-audit-dispatcher.md@v1.7`, `eatp/11-posture-store.md@v1.5`, and the transitive trust composition edge from `interoperability/02-mcp-transports.md@v1.6`. It is consumed by PACT-04 (McpGovernanceEnforcer) for per-tool envelope lookup.

### 1.1 Out of scope

- Cryptographic specification of algorithms used to sign envelope records (delegated to `eatp/08-algorithm-identifier.md@v1.5`).
- Tiered retention semantics for `skill_installed`, `force_install`, `envelope_modified`, and `skill_uninstalled` audit anchors (delegated to `eatp/09-tiered-audit-dispatcher.md@v1.7` §4 reference tier set).
- The `PostureStore` lookup surface used for posture-gated install (delegated to `eatp/11-posture-store.md@v1.5`).
- The MCP transport's pre-invocation hook surface used for transitive `mcp:<server-name>` composition (delegated to `interoperability/02-mcp-transports.md@v1.6`).
- The `McpGovernanceEnforcer` middleware that consumes the per-skill `TaskEnvelope` at tool-call time (delegated to PACT-04).
- Any amendment to `constraint-envelope.schema.json` itself. `Communication.allowed_recipient_hosts`, surfaced as a gap by this spec, was **promoted into the canonical schema at v1.1**; it is no longer a PACT-05 extension. Further schema amendments remain owned by schema maintainers.
- Long-term sunset of the C1 classification ordering reconciliation. The reconciliation table in §4 is normative until either (a) the PACT thesis amends `C0..C4` ordering to remove the inversion, or (b) the canonical schema renames its enums to align with PACT vocabulary. Either resolution path is foundation-wide and outside this spec's mandate.

## 2. Motivation

Three independent failure modes motivate this specification.

**First, external skill ecosystems publish permissions in a vocabulary that PACT does not speak.** A `SKILL.md` from an external author commonly declares `permissions: [bash:*, read_file:./, network:*]`. PACT's vocabulary is the five constraint dimensions and `C0..C4` clearance. Without a normative mapping, every ingest tool produces a different envelope from the same input. Cross-implementation agreement on what `bash:*` means becomes accidental. An audit reviewer reading two installations of the same skill at two organizations cannot conclude that they were granted the same authority — the mapping was implicit in each implementation's translation code.

**Second, skill envelopes published in PACT vocabulary collide with the canonical schema's vocabulary at the level of ordering, not just naming.** PACT thesis §6.2 publishes `C0=PUBLIC, C1=RESTRICTED, C2=CONFIDENTIAL, C3=SECRET, C4=TOP SECRET`, with the explicit ordering `C0 < C1 < C2 < C3 < C4` (numerically increasing sensitivity). The canonical interop schema uses `public, internal, confidential, restricted, top_secret`, with an extra `internal` level not in PACT and an inverted ordering between `confidential` and `restricted` (the schema treats `restricted` as more sensitive than `confidential`). A name-translation table maps `C2 → confidential` and `C1 → restricted`, but a downstream engine comparing two records (one declaring `C1=RESTRICTED` and another declaring `C2=CONFIDENTIAL`) using schema-level ordering would incorrectly conclude that `C1` marks the more sensitive content, and so that the `C2` record carries the more restrictive ceiling. The reverse is true: a classification ceiling limits what may be read, so the lower ordinal is the more restrictive ceiling, and the higher ordinal is the more sensitive content. The bug is silent: audit forensics show "envelope said C2, engine enforced confidential, all consistent at the surface." The semantic disagreement lives in the ordering, not the names.

**Third, the CARE Human-on-the-Loop override pattern (`force_install=True`) is one of two widening primitives, with emergency bypass (PACT Core Thesis §9).** Every other primitive narrows: a child envelope is a subset of its parent. `force_install` lets a role install a skill that asks for capability beyond the role's standing `RoleEnvelope`. Without explicit boundary rules, this becomes a bypass of monotonic tightening. The boundary that holds the line is that the granted envelope still cannot exceed the **ancestor envelope chain** of the installing role. But "ancestor envelope chain" is ambiguous in the suite as drafted: is it the chain of role envelopes the role inherits from parent roles (PACT §5.2), or the chain of delegations through which the installer's authority was granted (EATP `02-trust-lineage-chain.md@v0.9`), or the intersection of both? The safe reading is the intersection, because either chain alone could permit what the other denies. This spec encodes that as D8.

A skill ingest surface requires a markdown-native envelope format, a stable permission mapping table, and a validator that returns a structured per-dimension diff report. None of these are met by the other PACT or EATP text. This spec is the primitive that a skill ingest path consumes.

## 3. The `ENVELOPE.md` schema

### 3.1 File location and discovery

`ENVELOPE.md` is a companion file beside `SKILL.md`. The pair lives in the same directory; the directory is the unit of skill distribution. A skill bundle MUST contain both files at the top level of the bundle. Implementations MAY support nested skill bundles (a bundle that contains other bundles); each nested bundle MUST have its own `SKILL.md` / `ENVELOPE.md` pair. Cross-bundle envelope inheritance is not specified by this version.

> **N7-F-01 (file pair)**: A skill bundle that ships `SKILL.md` without an accompanying `ENVELOPE.md` MUST be treated as having a default-deny envelope (no permissions granted) at install time. An installer MAY proceed with `force_install=True` (per §7) to override the default-deny, but the override emits a `force_install` audit anchor at HIGH severity. This rule prevents accidental "no envelope means anything goes" semantics.

> **N7-F-02 (companion path)**: The frontmatter field `companion_skill` MUST point to the `SKILL.md` this envelope accompanies, expressed as a path relative to the directory containing `ENVELOPE.md`. The default value when omitted is `./SKILL.md`. Implementations MUST verify that the companion file exists at the resolved path before installing; a missing companion is `companion-skill-not-found` and MUST be rejected.

### 3.2 Format choice — YAML frontmatter

`ENVELOPE.md` is a markdown file with YAML frontmatter for machine-parseable identity and metadata, followed by structured section bodies (one section per PACT dimension) containing fenced YAML code blocks for the constraint values. Free-prose narrative MAY follow each YAML block to document intent for human reviewers.

This hybrid balances three concerns:

- **Machine parseability**: install-time tooling needs deterministic extraction. Pure prose breaks tooling.
- **Human readability**: skill authors are not all programmers. Pure JSON is hostile to authoring.
- **Audit readability**: a security reviewer reading `ENVELOPE.md` should understand the request without running a tool.

> **N7-F-03 (YAML frontmatter, not JSON)**: The frontmatter block MUST be YAML, delimited by `---` lines per the de facto markdown convention (Jekyll, Hugo, Pandoc). JSON frontmatter is not conformant. The reason is parser consistency: the section-body YAML blocks MUST share a parser with the frontmatter, and most markdown ecosystems ship a YAML parser by default.

> **N7-F-04 (canonical YAML)**: For hashing and signing, frontmatter and section-body YAML blocks MUST be canonicalized to JCS (RFC 8785) JSON form before applying the `eatp/08-algorithm-identifier.md@v1.5` D1/D3 rules. The signed envelope record (the on-wire constraint envelope) is the JCS-canonicalized JSON, not the raw YAML.

### 3.3 Required frontmatter fields

A conformant `ENVELOPE.md` MUST carry the following frontmatter fields. Implementations MUST reject an envelope missing any required field with `missing-required-field`.

| Field                | Type    | Description                                                                                                                |
| -------------------- | ------- | -------------------------------------------------------------------------------------------------------------------------- |
| `envelope_version`   | string  | Semver of this `ENVELOPE.md` schema (this spec is `1.0`). A future spec amendment that breaks compilation MUST bump major. |
| `skill_id`           | string  | Stable identifier for the skill, opaque to PACT but unique within the installing organization.                             |
| `skill_version`      | string  | Semver of the accompanying `SKILL.md`. Used for upgrade reconciliation per §6.7.                                           |
| `author`             | string  | Human-readable author identity. Not authoritative for trust; trust comes from the delegation chain.                        |
| `pact_compatibility` | string  | The PACT thesis version this envelope targets (e.g., `pact-1.0`). Used for compile-time vocabulary resolution.             |
| `generated`          | boolean | `true` if auto-generated from `SKILL.md`, `false` if hand-authored. Captured in the install audit anchor.                 |

### 3.4 Recommended frontmatter fields

The following frontmatter fields SHOULD be present.

| Field                      | Type           | Description                                                                                                                                                                                                                                 |
| -------------------------- | -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `description`              | string         | One-sentence human-readable description of the skill.                                                                                                                                                                                       |
| `intended_install_roles`   | list of string | PACT positional addresses of roles this skill is appropriate for. Advisory, not enforced; advisory-mismatch is logged at install time.                                                                                                      |
| `companion_skill`          | string         | Path to `SKILL.md` (default `./SKILL.md`).                                                                                                                                                                                                  |
| `attestation`              | object         | Reference to a signed attestation (publisher signature) over the `SKILL.md` and `ENVELOPE.md` pair. The attestation record itself is signed per `eatp/08-algorithm-identifier.md@v1.5` D1/D3 and inherits the legacy-corpus rules of D2a/b/c/d — both the no-field implicit-v1 population and the D2d pre-registry explicit form of that spec's §4.5. |
| `force_install_expires_at` | timestamp      | ISO-8601 timestamp at which a `force_install` binding (if used to install this envelope) automatically expires. Per §7.5; ignored when `force_install` is not in play.                                                                      |

### 3.5 Required section structure

Following the frontmatter, an `ENVELOPE.md` MUST contain exactly five H2 sections, in this order, one per PACT constraint dimension:

```
## Financial
## Operational
## Temporal
## Data Access
## Communication
```

Each section MUST contain a single fenced YAML code block (```yaml). Free-prose narrative MAY follow the YAML block within the section. An empty YAML block (`{}`or`~`) means "no constraint requested in this dimension"; the dimension is not omitted, it is declared empty.

> **N7-S-01 (five required sections)**: All five sections above MUST be present, in the specified order. Missing sections are `missing-required-section` and the envelope MUST be rejected. The five-dimension closure is load-bearing for cross-spec contracts; an envelope that omits a dimension cannot be reconciled against a role envelope that constrains that dimension.

> **N7-S-02 (header order is normative)**: The order is normative. A reference parser keys on H2 header text and emits sections in the order encountered; downstream tooling depends on the canonical order to render diffs deterministically.

> **N7-S-03 (Extensions section)**: A sixth H2 section `## Extensions` MAY appear after `## Communication`. The Extensions section maps to the canonical schema's `additionalProperties` mechanism. Extension keys MUST be prefixed with the publishing organization's reverse-DNS namespace (e.g., `foundation.terrene.pact.custom_attribute`) to avoid collisions. An envelope with a key that has no such prefix MUST be rejected with `extension-key-not-namespaced`. On any anchor for such an envelope, whatever its code, `extensions` is `{}`. Extensions that the validator does not recognize MUST be preserved through the compile step (so a v1 validator does not silently drop a v2 extension) but MUST NOT influence the install verdict.

> **N7-S-04 (a limit name that the schema does not define)**: This clause binds a tool that compiles an `ENVELOPE.md`, and a tool that issues any constraint envelope in the form of `constraint-envelope.schema.json`, for a role or a task as for a skill. The tool MUST refuse an envelope that has, anywhere in `dimensions`, a member that the schema does not define and whose name has no prefix as N7-S-03 requires. It MUST do so before the envelope is signed or stored. The refusal MUST show where each such member is and its name, for example `dimensions.financial.max_transacton_amount`. The tool MUST NOT drop the member or correct it. The code is `envelope-member-unrecognized`. On an anchor the code stands without the name, which is author text. This check comes before those of `pact/02-operating-envelope.md@v1.2` N2-DM-08.
>
> A tightening write (N2-WT-01a of that specification) that replaces an envelope is not refused for a member that the prior stored version already has with the same value. The tool MUST commit it with that member unchanged, and MUST show the member to the writer. A member that the write adds is refused, and so is any such member in a new Task Envelope.
>
> The clause applies equally to the `constraints` of a Delegation Record or Capability Attestation that carries `record_format` (`eatp/02-trust-lineage-chain.md@v0.9` LR-2). The Delegation Record that N2-WT-05 requires for such a tightening write is not refused for a member that the write carries unchanged. Where the `ENVELOPE.md` of an MCP server that a skill names is refused here, the install of the skill is refused with the same code, with or without `force_install`.
>
> The schema leaves the names in `resource_limits` open, and an extension defines its own. The check does not reach either, so a misspelt name there is not found.
>
> The schema itself does not change. An envelope already issued with such a member stays valid, and a reader that does not know a limit MUST NOT treat it as met (`eatp/02-trust-lineage-chain.md@v0.9` LR-3). Conformance vector V16.

### 3.6 Section body schema

Each dimension's YAML block schema mirrors the corresponding `$defs/<dimension>_constraints` in `constraint-envelope.schema.json`. The five canonical block shapes are:

#### 3.6.1 Financial

```yaml
max_transaction_amount: 10000 # in currency units
max_aggregate_amount: 100000 # over the envelope's temporal window (renamed from max_cumulative_amount)
currency: "USD" # ISO 4217 code
allowed_payment_methods: # allowlist; empty list means none allowed
  - "ach"
  - "wire"
# denied_payment_methods removed: not a canonical $defs field. Deny-listing payment
# methods is a documented `## Extensions` entry, not a core-block field.
```

#### 3.6.2 Operational

```yaml
allowed_operations:
  - "bash:git status"
  - "read_file"
denied_operations: # deny-overrides allowed_operations
  - "bash:rm -rf"
  - "bash:dd"
  - "bash:mkfs"
  - "bash:>/dev/sda"
  - "bash:fdisk"
  - "bash:shutdown"
  - "bash:reboot"
  - "bash:halt"
max_concurrent_operations: 4
max_retries: 3
scope: "workspace:./" # renamed from operation_scope to match $defs/operational_constraints
```

The seven entries in `denied_operations` above are the canonical floor list when `bash:*` is granted; per N7-O-01 below, an implementation that grants `bash:*` MUST inject this floor list. The list is the floor, not the ceiling.

#### 3.6.3 Temporal

```yaml
operating_hours: # reshaped: timezone + windows[] array, per $defs/temporal_constraints
  timezone: "America/New_York"
  windows:
    - days: ["monday", "tuesday", "wednesday", "thursday", "friday"]
      start: "09:00"
      end: "17:00"
max_duration_seconds: 3600 # renamed + re-unitized from max_duration_minutes: 60
rate_limit: # reshaped from rate_limit_per_hour: 100
  max_operations: 100
  per_seconds: 3600
cooldown_seconds: 300 # renamed + re-unitized from cooldown_minutes: 5
valid_until: "2026-12-31T23:59:59Z" # renamed from deadline_iso8601
# valid_from is also available per $defs for an explicit start of the validity window
```

#### 3.6.4 Data Access

```yaml
max_classification: "C2" # PACT vocabulary; see §4 for ordering reconciliation
allowed_data_sources:
  - "workspace:./"
  - "env:OPENAI_API_KEY"
denied_data_sources:
  - "/etc/"
  - "~/.ssh/"
pii_handling: "none" # one of: none | anonymized | pseudonymized | full_access ($defs enum)
# mapping from the published deny/redact/allow vocabulary: deny→none, redact→anonymized, allow→full_access
data_residency:
  - "us"
  - "eu"
```

#### 3.6.5 Communication

```yaml
allowed_channels:
  - "https"
allowed_recipient_hosts: # canonical as of constraint-envelope schema v1.1 (egress host allowlist; see N7-Y-03)
  - "api.example.com"
  - "*.svc.example.com"
external_communication_requires_approval: true
max_recipients: 10
content_classification: "C1" # renamed from content_classification_ceiling; PACT vocabulary, capped at C3 (see §4 / C-1)
required_disclaimers:
  - "ai-generated"
```

> **N7-Y-03 (egress allowlist; fail-closed on absence)**: `allowed_recipient_hosts` is the canonical egress host allowlist added to `constraint-envelope.schema.json` at **v1.1**. Each entry is a host pattern in one of three forms — exact lowercase hostname, single leading-wildcard `*.<domain>` (matching **one or more** left-most labels, never the apex, never across a label boundary), or an exact IPv4/IPv6 literal; matching is purely lexical and offline (no DNS), and a host is permitted iff it matches at least one pattern. An **absent** field asserts no host constraint at this layer; an **empty array** is explicit deny-all egress. The schema is permissive on absence (it cannot fail closed without breaking v1.0 back-compat), so the fail-closed posture is enforced here: a network-capable envelope (one that grants a `network:*` permission or declares a non-empty `allowed_channels`) that **omits** `allowed_recipient_hosts` MUST compile with `external_communication_requires_approval: true`. Under envelope composition this field tightens monotonically (the effective allowlist is the intersection of permitted host sets; a child pattern not covered by the parent is dropped, never widened).

> **N7-Y-01 (key conservation)**: The validator MUST preserve every extension key it does not recognize (forward compatibility) and MUST surface it in the install diff report so reviewers see what was authored. Such a key MUST NOT be silently dropped; it MUST round-trip through compile and emit (per V9). A limit name with no prefix that the schema does not define is refused under N7-S-04.

> **N7-Y-02 (deny-overrides precedence)**: For Operational and Communication, `denied_*` lists override `allowed_*` lists. An operation appearing in both is denied. This precedence is the only safe reading because the deny list is the floor that the spec injects (per N7-O-01); an implementation that resolved conflicts in favor of `allowed_*` would silently override the floor.

## 4. Classification taxonomy reconciliation (C1)

This section is the normative resolution of conflict C1, between the PACT classification levels and the vocabulary of the canonical schema. Name-translation alone is insufficient: PACT's `C0..C4` ordering and the canonical schema's `public/internal/confidential/restricted/top_secret` ordering disagree, and the disagreement is silent under name-only mapping. This section publishes a normative ordering reconciliation table and specifies engine comparison semantics so that `C2=CONFIDENTIAL` content is always treated as more sensitive than `C1=RESTRICTED` content, and a `C1` ceiling is always the more restrictive of the two, regardless of the schema's surface ordering.

### 4.1 Authoring vocabulary

`ENVELOPE.md` authors MUST write classification levels in PACT vocabulary, using the canonical `C0..C4` strings:

| `ENVELOPE.md` token | PACT name      | PACT ordinal (sensitivity) |
| ------------------- | -------------- | -------------------------- |
| `C0`                | `PUBLIC`       | 0 (least sensitive)        |
| `C1`                | `RESTRICTED`   | 1                          |
| `C2`                | `CONFIDENTIAL` | 2                          |
| `C3`                | `SECRET`       | 3                          |
| `C4`                | `TOP SECRET`   | 4 (most sensitive)         |

Authors SHOULD use the `C0..C4` form rather than the long names; the compile path accepts both, but the long names are reserved for human-readable display and are case-insensitive.

> **N7-C-01 (PACT vocabulary at authoring)**: An `ENVELOPE.md` that uses the canonical schema vocabulary (`public`, `internal`, `confidential`, `restricted`, `top_secret`) directly in `max_classification` or `content_classification` MUST be rejected at compile time with `wrong-classification-vocabulary`. Authors who want to use schema vocabulary MUST place it in the `## Extensions` section as a documented extension. Authors write PACT `C0..C4` so the human-facing document carries one unambiguous vocabulary; the PACT→wire bridge (§4.2) is applied only at compile. The bridge is now name-honest for four of five levels (v1.1), so a compiled wire record is far more legible than under v1.0, but authoring vocabulary stays PACT-only to avoid the `internal`-orphan ambiguity (the schema's `internal` token carries PACT `C3=SECRET`) leaking into authored files.

### 4.2 Normative ordering reconciliation table

The compile step MUST translate PACT vocabulary in `ENVELOPE.md` to the on-wire schema vocabulary using the following reconciliation table, which resolves both names AND orderings.

| PACT token (`ENVELOPE.md`) | PACT-canonical ordinal (engine) | On-wire schema token | Name-honest?                 |
| -------------------------- | ------------------------------- | -------------------- | ---------------------------- |
| `C0` PUBLIC                | 0                               | `public`             | yes                          |
| `C1` RESTRICTED            | 1                               | `restricted`         | **yes** (was `internal`)     |
| `C2` CONFIDENTIAL          | 2                               | `confidential`       | yes                          |
| `C3` SECRET                | 3                               | `internal`           | no — orphan (see Property 1) |
| `C4` TOP SECRET            | 4                               | `top_secret`         | yes                          |

Three properties of this table are normative.

**Property 1 — name-honest where a name exists; the orphan is the one slot with no shared name** (replaces the v1.0 "internal-slot binding"). Four PACT levels share a name with a schema token and map to it directly: `PUBLIC→public`, `RESTRICTED→restricted`, `CONFIDENTIAL→confidential`, `TOP SECRET→top_secret`. The two taxonomies are **not** in bijection by name: PACT has `SECRET` (no schema token of that name) and the schema has `internal` (no PACT level of that name). `C3=SECRET` therefore maps to the schema's orphan token `internal` — the only remaining slot. This is deliberate and is the single residual name-mismatch. It is **safer than the v1.0 `restricted=SECRET` mapping**: `internal` is not a PACT level name, so a PACT reader cannot _confidently misread_ it as a specific wrong level (it prompts a lookup), whereas `restricted` IS a PACT level name (C1) and was being silently redefined as C3. The schema's array position is **not** used and is not load-bearing.

**Property 2 — engine comparison uses the PACT-canonical ordinal** (now load-bearing). When two records are compared for "more restrictive than" semantics, the engine MUST resolve both records to the PACT-canonical ordinal column above and compare numerically. Both classification fields are ceilings, so the **lower** ordinal is the more restrictive; the higher ordinal is the more sensitive content. It MUST NOT use schema array position, alphabetical order, or document order. Under the name-honest mapping the wire token order and the PACT ordinal order genuinely diverge (`C1=restricted` carries PACT ordinal 1 while `C3=internal` carries PACT ordinal 3), so ordinal-only comparison is now the _only_ correct engine behaviour, not merely the recommended one (N7-C-02).

**Property 3 — round-trip conserves PACT semantics (bijective)**. A record authored as `C2=CONFIDENTIAL`, compiled to schema `confidential`, then re-authored from the wire form, MUST round-trip back to `C2=CONFIDENTIAL`. Each PACT token maps to exactly one schema token and back (`C3↔internal`, `C1↔restricted`, etc.); the mapping is a total bijection over the five schema tokens, so V9 round-trip holds.

> **N7-C-02 (engine-comparison semantics)**: An engine evaluating "is this record's max_classification more restrictive than that record's max_classification?" MUST resolve both records to PACT-canonical ordinals using the reconciliation table above and compare ordinals numerically. The record with the **lower** ordinal carries the more restrictive ceiling; the higher ordinal is the more sensitive content. An engine that takes the higher ordinal as the more restrictive ceiling is non-conforming. An engine that compares schema tokens by alphabetical order, by schema-document order, or by any other surface-derived ordering is non-conforming. Conformance vector V3 exercises this rule on the inverted pair specifically.

> **N7-C-03 (no canonical schema amendment in this spec)**: This spec does NOT amend `constraint-envelope.schema.json`. The reconciliation table is the bridge between PACT thesis vocabulary and the existing schema vocabulary; a future amendment to either the thesis or the schema MAY remove the need for the bridge, but until that happens, this table is the authoritative cross-vocabulary contract.

> **N7-C-04 (content-classification ceiling caps at C3)**: `content_classification` (the Communication-dimension channel ceiling, §3.6.5) MUST NOT exceed `C3`. An `ENVELOPE.md` declaring `content_classification: C4` MUST be rejected at compile time with `content-classification-exceeds-channel-ceiling`, because the canonical `content_classification` enum is `[public, internal, confidential, restricted]` and has no `top_secret` member. Under the §4.2 mapping the wire tokens for content classification are `{C0→public, C1→restricted, C2→confidential, C3→internal}`; `C4=TOP SECRET` has no valid `content_classification` target. (This is distinct from `max_classification` in Data Access, whose enum does carry `top_secret`/`C4`.) Rationale: a communication channel ceiling at TOP SECRET has no wire representation, and silently dropping to C3 would under-declare the ceiling; failing closed is the safe resolution.

### 4.3 Honest limitations

The reconciliation is name-honest for four of the five PACT levels (`public`, `restricted`, `confidential`, `top_secret`). One residual mismatch remains and is unavoidable while the two taxonomies differ: PACT's `C3=SECRET` has no schema token of that name and is carried by the schema's orphan token `internal`. A reviewer who reads only `constraint-envelope.schema.json` and assumes the schema's array order would under-read a wire `internal` record (it is C3=SECRET, not a low-sensitivity "internal" level). This residual is documented and is strictly less dangerous than the v1.0 mapping, under which wire `restricted` was silently redefined as SECRET (a PACT reader's confident misread). The long-term fix is a thesis or schema amendment that reconciles the SECRET / internal gap; until then this table is the authoritative bridge and **engine comparison MUST use the PACT-canonical ordinal only (N7-C-02)**, never the wire token's apparent rank.

The Foundation tracks this drift as a known issue.

## 5. Permission-to-PACT-dimension mapping table

This section is the contract surface that skill ingest tools use to compile an external `SKILL.md`'s `permissions` list into an `ENVELOPE.md` request. It is also the contract that PACT-04's `McpGovernanceEnforcer` middleware uses to evaluate tool calls against the resulting envelope.

### 5.1 Mapping table

Each external permission string MUST map to one or more PACT dimensions per the following table. The "Constraint shape" column shows the canonical compile output expressed as additive operations on the dimension's YAML block.

| External permission                    | Primary dimension | Secondary dimension | Constraint shape (compile output)                                                                                                                                                                    |
| -------------------------------------- | ----------------- | ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `bash:*` (unrestricted shell)          | Operational       | Data Access         | `Operational.allowed_operations += ["bash"]`; `Operational.denied_operations += <floor list per N7-O-01>`; `Data Access.max_classification = max(C2, current)`.                                      |
| `bash:<exact-command>`                 | Operational       | —                   | `Operational.allowed_operations += ["bash:<exact-command>"]`. No Data Access escalation if the command is in the read-only well-known set per N7-O-02.                                               |
| `read_file:./` (workspace read)        | Data Access       | Operational         | `Data Access.max_classification = max(C0, current)`; `Data Access.allowed_data_sources += ["workspace:./"]`; `Operational.allowed_operations += ["read_file"]`.                                      |
| `read_file:/etc/`, `read_file:~/.ssh/` | Data Access       | Operational         | Compile-time refusal unless `force_install` is set; `Data Access.max_classification = max(C3, current)`; `Data Access.allowed_data_sources += [<exact-path>]`. Documented justification REQUIRED.    |
| `write_file:./`                        | Operational       | Data Access         | `Operational.allowed_operations += ["write_file"]`; `Data Access.allowed_data_sources += ["workspace:./"]`. No classification ceiling impact (write scope is scope, not sensitivity).                |
| `network:*` (unrestricted)             | Communication     | Data Access         | `Communication.allowed_channels += ["http", "https"]`; `Communication.external_communication_requires_approval = true`; compile-time refusal unless `force_install` is set.                                 |
| `network:<exact-host>`                 | Communication     | —                   | `Communication.allowed_channels += ["http", "https"]`; `Communication.allowed_recipient_hosts += [<host>]` (canonical Communication field as of schema v1.1; see N7-Y-03).                           |
| `mcp:<server-name>`                    | Operational       | (transitive)        | Translates to permission to invoke that MCP server's tools. Per-tool dimensions resolve through that server's `ENVELOPE.md` (transitive composition; see §5.4).                                      |
| `mcp:<server-name-without-envelope>`   | Operational       | (default-deny)      | The MCP server has no `ENVELOPE.md`; default-deny applies (see §5.5). Tool calls require a runtime override (`pact/04` N4-32).                                                                                   |
| `env:read:<VAR>`                       | Data Access       | —                   | `Data Access.allowed_data_sources += ["env:<VAR>"]`. Classification heuristic: `*_KEY`, `*_TOKEN`, `*_SECRET`, `*_PASSWORD` → `max_classification = max(C3, current)`; otherwise `max(C0, current)`. |
| `subprocess:*`                         | Operational       | Data Access         | Functionally equivalent to `bash:*`; same compile output including the floor list.                                                                                                                   |
| `clock:*`                              | (informational)   | —                   | No PACT dimension. Documented as informational; does not affect envelope. The skill can read system time without privilege escalation.                                                               |

Where a row of the table gives a compile-time refusal unless `force_install` is set, and it is not set, the error code is `permission-requires-force-install`.

> **N7-M-01 (mapping is normative and versioned)**: This table is normative and versioned via the `pact_compatibility` frontmatter field. Adding a new permission family (e.g., `gpu:*`) is a spec amendment to this section; ad-hoc extension is not conformant. Implementations encountering a permission string outside this table MUST default-deny per N7-M-02 and emit an `unrecognized-permission` audit anchor.

> **N7-M-02 (default-deny on unrecognized permission)**: An external permission string that does not appear in the table above MUST be treated as default-deny: it does NOT add anything to any dimension; the install path MUST emit an `unrecognized-permission` audit anchor at MEDIUM severity (per `eatp/09-tiered-audit-dispatcher.md@v1.7`); the install proceeds with the recognized permissions only, after operator confirmation. Where the operator does not confirm, the install MUST be refused with `unrecognized-permission`. Conformance vector V10 exercises this rule.

### 5.2 `bash:*` deny-overrides floor

> **N7-O-01 (bash floor list)**: When `bash:*` (or `subprocess:*`) is granted, the compile path MUST inject at least the following entries into `Operational.denied_operations`. Implementations MUST NOT shorten this list. Implementations MAY add more entries.

```
- "bash:rm -rf"
- "bash:rm -rf /"
- "bash:rm -rf /*"
- "bash:dd if="
- "bash:mkfs"
- "bash:mkfs.ext4"
- "bash:>/dev/sda"
- "bash:fdisk"
- "bash:shutdown"
- "bash:reboot"
- "bash:halt"
```

The list captures the most common shell-level destructive primitives. It is the floor; a deployment that wants to deny additional commands extends the list. The list is versioned per `pact_compatibility`; a future amendment that adds entries (e.g., container runtime escapes, kernel module loads) bumps the spec and any envelope authored against an earlier `pact_compatibility` re-validates against the newer floor at install time.

### 5.3 `bash:<exact-command>` read-only well-known set

> **N7-O-02 (read-only well-known set)**: The compile path MAY treat the following exact `bash:<command>` strings as Operational-only (no Data Access escalation). Implementations MUST treat any exact command outside this set as conservatively as `bash:*`, modulo the deny floor.

```
- "bash:git status"
- "bash:git log"
- "bash:git diff"
- "bash:ls"
- "bash:pwd"
- "bash:date"
- "bash:whoami"
- "bash:hostname"
- "bash:uname"
- "bash:env"
```

The list is intentionally small. Adding entries is a spec amendment.

### 5.4 `mcp:<server-name>` with envelope (transitive composition)

When a skill declares `mcp:<server-name>` and the named MCP server has its own `ENVELOPE.md`, the per-tool dimensions resolve through transitive composition: the per-call effective envelope is the intersection of (a) the calling skill's envelope, (b) the MCP server's envelope, and (c) the calling role's `RoleEnvelope`.

> **N7-T-01 (transitive composition is intersection)**: For an MCP tool call invoked through a `mcp:<server-name>` permission with the server's `ENVELOPE.md` present, the per-call `EffectiveEnvelope` MUST be the dimension-by-dimension intersection of the three envelopes above. The pre-invocation hook surface in `interoperability/02-mcp-transports.md@v1.6` is the runtime path that materializes this intersection. PACT-04's middleware consumes the materialization.

> **N7-T-02 (server envelope at install time)**: At skill install time, the validator MUST attempt to resolve `mcp:<server-name>` to the server's `ENVELOPE.md`. If the server is reachable and its `ENVELOPE.md` is parseable, the validator MUST include the server's envelope shape in the per-dimension diff report (§6.4 V6). If the server is unreachable but a previously-cached server envelope exists, the validator MAY use the cached form with a warning. If neither is available, N7-T-03 (default-deny) applies.

### 5.5 `mcp:<server-name-without-envelope>` (default-deny)

> **N7-T-03 (envelope-less MCP server default-deny)**: When a skill declares `mcp:<server-name>` and the named MCP server has no `ENVELOPE.md` (the server is reachable but the `ENVELOPE.md` is absent, or the server is unreachable and no cached envelope exists), the install validator MUST treat the server as having a default-deny envelope. Default-deny means no permissions granted across all five dimensions. Without `force_install`, the install MUST be refused with `mcp-server-without-envelope`. The skill's tool calls into this server MUST be refused at runtime unless the deployment has configured a runtime override under `pact/04-mcp-governance-enforcer.md@v1.12` N4-32. `force_install=True` permits the install only. Under an override, calls proceed under the calling skill's own envelope, and the server adds no additional capability. Each call is recorded by its verdict anchor (`pact/04` N4-30) with reason `mcp_call_without_server_envelope`, at severity HIGH.

Most existing MCP servers in 2026 have no `ENVELOPE.md`; the default-deny semantics make this the load-bearing case rather than the exception. Cross-reference: PACT-04 §3.2 (pre-tool-call hook) inherits this default-deny semantics and refuses calls into envelope-less servers absent a runtime override (N4-32). Conformance vector V5 exercises this rule.

The rule is intentionally strict. A skill that names `mcp:my-internal-server` and the internal server ships without an `ENVELOPE.md` cannot install silently with full pass-through. The operator must either author an `ENVELOPE.md` for the server (preferred), or `force_install` the skill (auditable, time-bounded) and configure a runtime override for its calls (`pact/04` N4-32), or refuse to install. Silent pass-through is not available.

## 6. CO-compliance validator contract

### 6.1 Validator stages

The install-time validator MUST execute the following stages in order. Each stage's failure produces a specific error code; the install fails at the first error and produces a structured report.

1. **Parse**: extract frontmatter; extract dimension sections by H2 header match; extract YAML blocks from each section body.
2. **Validate envelope structure**: confirm all required frontmatter fields are present (N7-F-01 through §3.3); confirm five required dimension sections in order (N7-S-01); confirm extension keys carry reverse-DNS namespacing (N7-S-03); confirm classification vocabulary is PACT-canonical (N7-C-01).
3. **Compile**: translate each section's YAML to the corresponding `$defs/<dimension>_constraints` shape, applying the §4 reconciliation table for classifications and the §5 mapping table for any `compile from SKILL.md permissions` operations. Output is a `constraint-envelope.schema.json` instance. Where the output does not validate against that schema, the error code is `compiled-envelope-invalid`. Where it has a limit name that the schema does not define and that has no prefix, it is `envelope-member-unrecognized` (N7-S-04). Because §3.6 uses the canonical `$defs` field names verbatim (v1.1), stage 3 is a structural lift with no field-name translation, except the `max_classification` / `content_classification` value reconciliation of §4.2 and the unit-typed Temporal fields (`*_seconds`, converted from the prior `*_minutes` authoring values).
4. **Resolve installer state**: read the installer's `RoleEnvelope` from the PACT envelope store; read the installer's ancestor envelope chain (intersection of role-envelope inheritance and EATP delegation lineage; see §7.1); read the installer's effective posture from `eatp/11-posture-store.md@v1.5` `effective_posture(installer, dimensions=all_five)`. Where the `RoleEnvelope` or the chain cannot be read, the error code is `envelope_resolver_unavailable` (N7-V-06). Where an envelope on the path is missing or lapsed, it is `role-envelope-not-in-force` (N7-V-06). Where the posture cannot be resolved, it is `posture_store_unavailable` (N7-V-04).
5. **Per-dimension reconciliation**: for each of the five dimensions, compute `request ∩ role_envelope ∩ ancestor_chain` per PACT §5.3 monotonic-tightening intersection semantics.
6. **Posture gating**: confirm the installer's effective posture is at least the posture floor declared by the envelope (default `Pseudo-Agent` if the envelope is silent on posture). If the effective posture is below the floor, the install MUST be refused per N7-V-04 even if the envelope reconciliation succeeded.
7. **Classify per-dimension result**:
   - `OK`: request is fully satisfied (request ⊆ role ∩ ancestor).
   - `Narrowed`: request is partially satisfied; intersection is non-empty but narrower than request. Install MAY proceed with the intersection as operative; installer MUST be notified.
   - `Rejected`: request asks for capability outside `role ∩ ancestor`. Install MUST refuse unless `force_install=True` and §7 applies.
8. **Emit diff report**: per-dimension report of request vs operative.
9. **Emit records**: on success, emit one Delegation Record + Constraint Envelope per PACT §5.7, plus audit anchor of subtype `skill_installed` per `eatp/09-tiered-audit-dispatcher.md@v1.7`.

> **N7-V-01 (parse-validate-compile separation)**: Parse failures MUST be distinguished from validation failures and compile failures in the diff report. A parse error at line N is `parse-error-line-N`; a validation error on a missing required section is `missing-required-section-<name>`; a compile error on a permission outside §5 is `unrecognized-permission-<string>`. A `RoleEnvelope` or ancestor chain that cannot be read is `envelope_resolver_unavailable`. A posture that cannot be resolved is `posture_store_unavailable`. N7-V-07 lists every code.

> **N7-V-02 (atomic install)**: Install is atomic with respect to the records emitted at stage 9. Either (a) the persisted envelope binding succeeds AND the Delegation Record + Constraint Envelope + audit anchor all dispatch, or (b) none persist and the install reports failure. A successful binding paired with a lost audit anchor is non-conforming. Implementations SHOULD use transactional storage; implementations MAY use a write-ahead log with two-phase confirmation.

> **N7-V-06 (an envelope or a chain that cannot be read)**: Stage 4 reads the installer's `RoleEnvelope`, then the ancestor envelope chain, then the posture. It walks the chain as N7-FI-01 states, (a) before (b), and stops at the first fault.
>
> Where the `RoleEnvelope`, or any envelope or delegation on the chain, cannot be fetched or its signature cannot be verified, the install MUST be refused with `envelope_resolver_unavailable`. PACT-04 N4-21 defines that code for a store that cannot be reached. This clause extends it to a signature that cannot be verified, because `pact/02` N2-WT-03 treats the two alike. Where the store answers that a role envelope on the path does not exist, or the envelope has passed its `expires_at`, the install MUST be refused with `role-envelope-not-in-force` (`pact/02-operating-envelope.md@v1.2` N2-EE-01a).
>
> Both apply with or without `force_install`, because the bound of N7-FI-02 cannot be computed. A validator MUST NOT compose only the envelopes it could read, and MUST NOT fall back to a cached or partial chain. The anchor is `skill_install_rejected`. The refusal ends that attempt only. The installer may try again. Conformance vector V12.

> **N7-V-07 (each refusal has one code)**: A refused install MUST be recorded with the code of the first condition below that holds, in the order of the table. `error_code`, where the profile has it, and `outcome.result` hold that code.
>
> | Stage | Condition | Code | Anchor |
> | --- | --- | --- | --- |
> | 1 | The file cannot be parsed | `parse-error-line-<N>` | `skill_install_rejected` |
> | 2 | A required frontmatter field is missing (§3.3) | `missing-required-field` | `skill_install_rejected` |
> | 2 | The companion file is missing (N7-F-02) | `companion-skill-not-found` | `skill_install_rejected` |
> | 2 | A required section is missing or out of order (N7-S-01) | `missing-required-section-<name>` | `skill_install_rejected` |
> | 2 | An extension key has no reverse-DNS prefix (N7-S-03) | `extension-key-not-namespaced` | `skill_install_rejected` |
> | 2 | A classification is not in PACT vocabulary (N7-C-01) | `wrong-classification-vocabulary` | `skill_install_rejected` |
> | 2 | An attestation is present and does not verify (§10.1) | `attestation-invalid` | `skill_install_rejected` |
> | 3 | `content_classification` is above `C3` (N7-C-04) | `content-classification-exceeds-channel-ceiling` | `skill_install_rejected` |
> | 3 | The compiled envelope does not validate against the schema | `compiled-envelope-invalid` | `skill_install_rejected` |
> | 3 | A limit, in the file or in the `ENVELOPE.md` of an MCP server that it names, has a name that the schema does not define and that has no prefix (N7-S-04) | `envelope-member-unrecognized` | `skill_install_rejected` |
> | 3 | §5.1 refuses a permission without `force_install`, and it is not set | `permission-requires-force-install` | `skill_install_rejected` |
> | 3 | A permission is not in §5 and the operator does not confirm (N7-M-02) | `unrecognized-permission` | `skill_install_rejected` |
> | 4 | The `RoleEnvelope` or the ancestor chain cannot be read (N7-V-06) | `envelope_resolver_unavailable` | `skill_install_rejected` |
> | 4 | An envelope on the path is missing or lapsed (N7-V-06) | `role-envelope-not-in-force` | `skill_install_rejected` |
> | 4 | The posture cannot be resolved (N7-V-04) | `posture_store_unavailable` | `skill_install_rejected` |
> | 5 | An MCP server has no envelope, and `force_install` is not set (N7-T-03) | `mcp-server-without-envelope` | `skill_install_rejected` |
> | 6 | The posture is below the floor (N7-V-04) | `posture-floor-not-met` | `posture-floor-not-met` |
> | 7 | A dimension is `Rejected`, and `force_install` is not set | `request-outside-envelope` | `skill_install_rejected` |
> | 7 | `force_install` is set, and the request exceeds the ancestor chain (N7-FI-02) | `force_install_exceeds_ancestor_chain` | `force_install_blocked` |
> | 7 | `force_install` is set, and the confirmation of N7-FI-04 is not given, or the install is unattended without the opt-in | `install-not-confirmed` | `skill_install_rejected` |
>
> The first two rows of stage 4 are one check: the first fault on the walk of N7-V-06 sets the code. A refused upgrade is recorded as §6.7 states. Conformance vector V13.

### 6.2 Diff report shape

The diff report is a structured artefact emitted on every install attempt (success or failure). It has the following shape:

```yaml
skill_id: "<id>"
skill_version: "<version>"
envelope_hash: "<jcs-canonical-hash>"
install_outcome: "ok" | "narrowed" | "rejected" | "force_installed" | "force_install_blocked"
installer_principal: "<address>"
installer_role_stable_id: "<stable-identifier>"   # REQUIRED on every anchor that names the installer (pact/01 N1-A-05)
installer_role_envelope_ref: "<envelope-id>"
installer_ancestor_chain_summary: "<intersection-summary>"
installer_effective_posture: "<posture>"
dimensions:
  financial:
    request: { ... }
    operative: { ... }       # = request ∩ role ∩ ancestor
    classification: "ok" | "narrowed" | "rejected"
    rejection_reason: "<text>"  # only if classification == rejected
  operational: { ... }
  temporal: { ... }
  data_access: { ... }
  communication: { ... }
server_envelopes: [ ... ]           # where a declared MCP server's envelope was available (N7-T-02)
role_envelope_diff: { ... }         # on a force_install or force_install_blocked anchor
ancestor_chain_diff: { ... }        # on a force_install or force_install_blocked anchor
unrecognized_permissions: [ ... ]   # populated only on compile-time miss
extensions: { ... }                 # preserved per N7-Y-01
generated: true | false
force_install: false                # set true on force-install path; see §7
```

The diff report is itself dispatched as the body of the `skill_installed` (or `force_install`, or `skill_install_rejected`) audit anchor per `eatp/09-tiered-audit-dispatcher.md@v1.7`. On an anchor that carries `record_format`, the members and their types are those of the profiles in §6.6.1.

### 6.3 Skill-level envelope vs role-level envelope

`ENVELOPE.md` is a **skill-level capability request**. On install, it does NOT modify the installing role's standing `RoleEnvelope`. Instead, the install creates a binding between the role and the skill: when the skill executes, the role's effective `TaskEnvelope` for that execution is `RoleEnvelope ∩ skill_envelope ∩ ancestor_chain`. This composes naturally with PACT's monotonic tightening: a skill cannot widen a role.

> **N7-V-03 (skill envelope binds at execution, not at install)**: A successful install does NOT change the installer's `RoleEnvelope`. The install creates a per-skill binding consulted at execution time. Implementations that rewrite the `RoleEnvelope` at install (effectively merging skill and role) are non-conforming. The reason is that role-level rewrites pollute the audit trail (every install becomes a `RoleEnvelope` modification) and create cumulative drift that is hard to revoke.

### 6.4 Posture-gated install (D5 from `eatp/11-posture-store.md@v1.5`)

> **N7-V-04 (posture gating)**: The install validator MUST consult the installer's effective posture using `effective_posture(installer, dimensions=all_five)` from `eatp/11-posture-store.md@v1.5` (D5). If the envelope declares a posture floor (in frontmatter, optional field `requires_posture`), and the installer's effective posture is below the floor, the install MUST be refused with `posture-floor-not-met`, regardless of envelope reconciliation outcome. Where the posture cannot be resolved, stage 4 of §6.1 fails, and the install MUST be refused with `posture_store_unavailable` (PACT-04 N4-21), with or without `force_install`. The anchor is `skill_install_rejected`.

> **N7-V-04a (the posture floor lasts as long as the binding)**: Where the envelope declares `requires_posture`, the floor applies at every execution and not only at install. Before each action of the skill, the effective posture of the installer, computed as in N7-V-04, MUST be at or above the floor. Where it is below the floor or cannot be resolved, the binding is **suspended**: the `TaskEnvelope` for the skill grants nothing, and the action MUST be refused. The reason MUST name `posture-floor-not-met` where the posture is below the floor, and `posture_store_unavailable` (PACT-04 N4-21) where it cannot be resolved. This applies however the posture fell, including by the end of its evidence (`eatp/11-posture-store.md@v1.5` N3-EP-08), and it applies equally to a binding made with `force_install`. Suspension is not an uninstall and removes no record. It ends when the effective posture is again at or above the floor. An action that was `Held` before the binding was suspended MUST NOT execute on its approval: it is re-Held under PACT-04 N4-10. The posture used MUST NOT be one that N3-EP-08 forbids a reader to use. The refusal is recorded by the verdict anchor of the refused action (PACT-04 N4-30), and no separate anchor is emitted.

The rationale is that an envelope may legitimately require AUTONOMOUS-class operation: a skill that performs delegated financial transactions should refuse to install when the installer is in `Supervised` posture, because each invocation would be human-gated, defeating the skill's purpose. Conversely, a skill that requests broad authority should not install for a `Pseudo-Agent` principal even if the role envelope permits the authority. The posture gate is the structural check that prevents authority-on-paper without behavioral standing.

Conformance vector V8 exercises N7-V-04, and V11 exercises N7-V-04a. V8: an install attempt at `Provisional` posture with envelope requesting capability that requires `Continuous Insight` or higher MUST be denied.

### 6.5 `force_install=True` path

When the validator returns `Rejected` for at least one dimension, the install fails by default. The caller MAY retry with `force_install=True` to bypass the role-envelope ceiling, subject to the §7 boundary rules (D8 ancestor envelope chain).

Posture gating (N7-V-04, N7-V-04a) is independent of `force_install`. A `Provisional` installer MUST NOT be able to `force_install` a skill that requires `Continuous Insight`. The posture floor protects against widening through CARE override; only the role-envelope ceiling can be widened.

### 6.6 Records emitted on install

Every install attempt MUST emit records to the tiered audit dispatcher (`eatp/09-tiered-audit-dispatcher.md@v1.7`):

On an anchor that carries `record_format`, each subtype named in this specification takes its `pact_` name, with hyphens changed to underscores (`eatp/02` B-6).

| Outcome                   | Records                                                                                                                                                                                  |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ok` or `narrowed`        | (1) Delegation Record naming role, skill, operative envelope; (2) Constraint Envelope JSON anchored to (1); (3) Audit Anchor `skill_installed` in tier `delegation`, severity INFO.      |
| `rejected`                | (1) Audit Anchor `skill_install_rejected` in tier `delegation`, severity LOW, also where stage 4 of §6.1 fails (`envelope_resolver_unavailable`, `role-envelope-not-in-force`, `posture_store_unavailable`). No Delegation Record emitted.                                                                              |
| `force_installed`         | (1) Delegation Record marked `override=true`; (2) Constraint Envelope; (3) Audit Anchor `force_install` in tier `safety`, severity HIGH (per §7.2); (4) entry in `force_install_ledger`. |
| `force_install_blocked`   | (1) Audit Anchor `force_install_blocked` in tier `delegation`, severity HIGH. No Delegation Record emitted.                                                                              |
| `posture-floor-not-met`   | (1) Audit Anchor `posture-floor-not-met` in tier `delegation`, severity MEDIUM. No Delegation Record emitted.                                                                            |
| `unrecognized-permission` | (1) Audit Anchor `unrecognized-permission` in tier `delegation`, severity MEDIUM, plus the install proceeds with recognized permissions only.                                            |

Record signing inherits `eatp/08-algorithm-identifier.md@v1.5` D1 (parent's algorithm and canonical form for chained hashes) and D3 (`alg_id` first field, carried as a top-level JSON string registry token). Legacy-corpus compatibility is governed by **D2a/b/c/d** of that spec: D2a/b/c for a record or chained parent with no `alg_id` field, and **D2d (§4.5)** for a pre-registry explicit form — a signed nested-object `alg_id`, or the algorithm carried only in unsigned `algorithm` metadata. A top-level-string `alg_id` that is not a registry token is `unsupported-algorithm` and is not rescued by a witness.

#### 6.6.1 Audit Anchor profiles

Each Audit Anchor that this specification requires and that carries `record_format` `"eatp-record-1"` has the profile
below. The clause in the Owner column fixes what must be recorded; the profile fixes how it is written.

**How to read a profile.** The layout, the common members and the conventions are those of
`eatp/02-trust-lineage-chain.md@v0.9` Element 5: B-0 to B-7 and *Profile conventions*. The tables do not repeat the
common members `record_format`, `principal_ref`, `subtype`, `severity`, `verification_level` and `tier`, or, in
substrate framing, `alg_id` and `anchor`. `s` is a string, `int` an integer, `b` a boolean, `h` a hash, `t` a time
in whole seconds, `v` a constraint value, `c` a commitment to a name, or to free text where a profile says so, `obj` an object and `[x]` an array of `x`.
A type followed by `?` may be `null`, only in the case stated. **ROLE** is an `obj` with `address` `s` and
`stable_id` `s`; `BOD` is its stable identifier and the empty address. `outcome` has exactly the members `status`
and `result`, both `s`. A severity shown as null is JSON `null`. A *conditional* member is present exactly when its
condition holds, and any other member is rejected.

**Group DIFF**, the diff report of §6.2, always present where named: `skill_id` `s?`; `skill_version` `s?`; `envelope_hash` `h?`; `install_outcome` `s`, one of the five values of §6.2; `installer_principal` `s`; `installer_role_stable_id` `s`; `installer_role_envelope_ref` `s?`; `installer_ancestor_chain_summary` `s?`; `installer_effective_posture` `s?`; `dimensions` `obj?`; `unrecognized_permissions` `[s]`; `extensions` `obj`; `generated` `b?`; `force_install` `b`.

- `dimensions` has the five dimensions, each an `obj` with `request` `obj`, `operative` `obj` and `classification` `s` (`ok`, `narrowed`, `rejected`). `rejection_reason` `s` is present only where `classification` is `rejected`. Envelope values are of type `v`.
- `installer_role_stable_id` is on every anchor that names the installer, because `pact/01` N1-A-05 covers every record that names a role.
- A member marked `?` is `null` only where the install failed before the value existed, for example at a parse error (N7-V-01) or a missing `skill_id`, or where the value could not be read, such as a posture that cannot be resolved. On a refusal before stage 5 of §6.1, `dimensions` is `null`. A refusal may come at stages 1 to 3. There, the three installer values are recorded where readable, otherwise `null`; the code does not change. Where stage 4 fails, each value it had already established is recorded, and the one that failed and those after it are `null`. The three, in order, are `installer_role_envelope_ref`, `installer_ancestor_chain_summary`, `installer_effective_posture`. A `RoleEnvelope` that was read and has lapsed still has its reference recorded.
- *Conditional*: `server_envelopes` `[obj]`, sorted by `server_name`, each `server_name` `s`, `envelope_hash` `h`, `cached` `b` and `dimensions` `obj`, where the skill declares an MCP server whose envelope was available (N7-T-02).

**Free text and contact details.** This applies wherever envelope values appear on an anchor of this section, `server_envelopes` and **EXCESS** included. In signed bytes, `budget_code`, `scope`, `escalation_threshold`, `required_disclaimers`, `notification_required`, each value in `extensions` and the value of any other key the validator does not recognize are replaced by a commitment `c`, whose claim is the field name. The member that holds it has `_sd` added to the field name, for example `scope_sd`. An address in a recipient list, in `unrecognized_permissions` or in any other value is reduced as in `pact/04` N4-30. `rejection_reason` and `installer_ancestor_chain_summary` MUST NOT quote author text, and an `error_code` for a permission outside §5 is `unrecognized-permission` without the string. The report shown to a reviewer (§6.2, N7-Y-01) is not changed.

**Group EXCESS**: `role_envelope_diff` `obj` and `ancestor_chain_diff` `obj`, each with the five dimensions. An entry of the first is `request` `obj` and `role_envelope` `obj`; of the second, `operative` `obj` and `ancestor_chain` `obj`. All are of type `v`.

| Subtype | Owner | Tier | Severity | `outcome` status / result |
| --- | --- | --- | --- | --- |
| `pact_skill_installed` | §6.6 | `delegation` | `INFO` | `completed` / `ok` or `narrowed` |
| `pact_skill_install_rejected` | §6.6 | `delegation` | `LOW` | `refused` / `error_code` |
| `pact_force_install` | N7-FI-03 | `safety` | `HIGH` | `completed` / `force_installed` |
| `pact_force_install_blocked` | §6.6, vector V6 | `delegation` | `HIGH` | `refused` / `force_install_exceeds_ancestor_chain` |
| `pact_posture_floor_not_met` | §6.6, N7-V-04 | `delegation` | `MEDIUM` | `refused` / `posture-floor-not-met` |
| `pact_unrecognized_permission` | §6.6, N7-M-02 | `delegation` | `MEDIUM` | `flagged` / `unrecognized-permission` |
| `pact_skill_upgraded` | §6.7 | `delegation` | null | `completed` / `none` |
| `pact_envelope_narrowed` | §6.7 | `delegation` | null | `completed` / `narrowed` |
| `pact_envelope_widened_within_role` | §6.7 | `delegation` | null | `completed` / `widened_within_role` |
| `pact_envelope_widened_rejected` | §6.7 | `delegation` | null | `refused` / `widened_rejected` |
| `pact_envelope_modified` | §6.7; `pact/02` N2-WT-05 | `delegation` (`pact/02` §13.2) | `MEDIUM` for a root, role or task envelope; null for a skill | `completed` / `modified` |
| `pact_skill_uninstalled` | N7-V-05 | `delegation` | `INFO` | `completed` / `uninstalled` |
| `pact_force_install_expired_to_strict` | N7-FI-06 | `delegation` | `MEDIUM` | `completed` / `expired_to_strict` |
| `pact_force_install_expired_uninstall` | N7-FI-06 | `delegation` | `MEDIUM` | `completed` / `expired_uninstall` |
| `pact_unattested_envelope_installed` | §10.1 | `delegation` | `MEDIUM` | `flagged` / `unattested_envelope` |

| Subtype | Always, beyond the common members | Conditional |
| --- | --- | --- |
| `pact_skill_installed` | **DIFF** | `server_envelopes` |
| `pact_skill_install_rejected` | **DIFF**; `error_code` `s`, the first error (§6.1, N7-V-07) | `server_envelopes`; `envelope_not_in_force_role` **ROLE**, the role, or `BOD`, whose envelope is missing or lapsed, where `error_code` is `role-envelope-not-in-force` |
| `pact_force_install` | **DIFF**, **EXCESS**; `acknowledgement` `s?`, always `force-install-acknowledged`, `null` only where `unattended` is `true`; `unattended` `b`; `installed_at` `t`; `force_install_expires_at` `t?`, `null` where none is set | `server_envelopes` |
| `pact_force_install_blocked` | **DIFF**, **EXCESS**; `error_code` `s` | `server_envelopes` |
| `pact_posture_floor_not_met` | **DIFF**, with `install_outcome` `rejected`; `requires_posture` `s` | `server_envelopes` |
| `pact_unrecognized_permission` | `skill_id` `s`; `skill_version` `s`; `installer_principal` `s`; `installer_role_stable_id` `s`; `unrecognized_permissions` `[s]`, not empty. One anchor per install attempt | none |
| `pact_skill_upgraded`, `pact_envelope_narrowed`, `pact_envelope_widened_within_role`, `pact_envelope_widened_rejected` | `skill_id` `s`; `skill_version` `s`; `prior_skill_version` `s`; `installer_principal` `s`; `installer_role_stable_id` `s`; `prior_envelope_hash` `h`; `envelope_hash` `h`, the new request; `envelope_change` `s`, equal to `outcome.result` | `dimensions`, as in **DIFF**, on all but `pact_skill_upgraded` |
| `pact_envelope_modified` | `envelope_kind` `s`: `skill` under this specification; `root`, `role` or `task` under `pact/02`; `prior_envelope_hash` `h`; `envelope_hash` `h?`, `null` only where the envelope was withdrawn (`pact/02` N2-WT-01a) | where `envelope_kind` is `skill`: **DIFF**, `prior_skill_version` `s`, `envelope_change` `s` (`modified`). Otherwise: **AUTH** (`pact/01-accountability-grammar.md@v1.2` §6.2), `role` **ROLE** and `affected_subtree` **ROLE** |
| `pact_skill_uninstalled` | `skill_id` `s`; `skill_version` `s`; `envelope_hash` `h`; `revoked_delegation_hash` `h` | none |
| `pact_force_install_expired_to_strict`, `pact_force_install_expired_uninstall` | `skill_id` `s`; `skill_version` `s`; `force_install_anchor_hash` `h`; `force_install_expires_at` `t`; `dimensions` `obj`, the strict reconciliation, as in **DIFF** | none |
| `pact_unattested_envelope_installed` | `skill_id` `s`; `skill_version` `s`; `author_sd` `c`, a commitment to the `author` of §3.3; `envelope_hash` `h`; `installer_principal` `s`; `installer_role_stable_id` `s` | none |

An expiry that uninstalls a skill issues `pact_force_install_expired_uninstall` **and** `pact_skill_uninstalled`, because N7-FI-06 routes the uninstall through §6.8.

**Whom a change above reaches.** A change to an ancestor's envelope can alter the effective envelope of every principal in the `affected_subtree` of its anchor. Those principals are found by applying that address to the inventory at that instant (`pact/01-accountability-grammar.md@v1.2` N1-I-01, N1-I-03). The anchor does not say which of them were altered. That is found by computing each effective envelope from the records in force before and after the change.

A change can also reach outside that subtree. It can alter what an emergency bypass in force gives, where the approver is in the subtree (`pact/02-operating-envelope.md@v1.2` N2-EB-01a). It can also alter which crossings of a bridge in force pass, where an endpoint or the approver of the bridge is in the subtree (`pact/01-accountability-grammar.md@v1.2` N1-B-09, N1-B-10), although the envelope of an endpoint outside it does not change. Both are found from the `pact_emergency_bypass` and `pact_bridge_approved` anchors, which name these roles. A change to the `ENVELOPE.md` of an MCP server is not a change to an ancestor's envelope, and this method does not find whom it reaches.

#### 6.6.2 Fixtures

Each row pins the bytes for one fixed input (`eatp/02` B-3(d)). The text below the table is the native signed object in JCS form, so its UTF-8 bytes are the expected signed bytes, and their SHA-256 is also the anchor's hash. The substrate object holds the same values, placed as `eatp/02` B-7(b) states, with `event_type` `external_side_effect`. The hash of a substrate anchor covers `{"previous_anchor_hash": …, "signed": …}`. An implementation MUST reproduce every value in the framing it uses. Identifiers and repeated-digit hashes are illustrative. Each commitment is to `Example Person`: `author_sd` has the claim `author` and as its salt the bytes `30` to `3f`. `pact_envelope_modified` records a role envelope.

| Subtype | Native bytes | Native SHA-256 | Substrate bytes | Substrate SHA-256 | Substrate anchor hash |
| --- | --- | --- | --- | --- | --- |
| `pact_skill_installed` | 1717 | `eb9c9f154e5eb8953d4ddc3d779ea1830b39e5612cf76fa1a1735d4d7cea2611` | 1645 | `b694df7b1f0409e55a6db6c5cacd0f71a886d7105ea8bcd7d1bd9021adad9547` | `85619ce039a694237a6d4a33d1c5bc354d8400a38dcffed349b631357074d729` |
| `pact_skill_install_rejected` | 1260 | `d8241428a6836a0c7b459d27b6d76dd73df46dba303bc76f7bc8ce1b25572ae7` | 1188 | `5e99f5facb6c3299b16a7aefe4e1dadeee4314ba1c10ad2f344b16d363b0a5a0` | `3534663fc5e3e0d0cb52c2aac78f36e7747fdc39254894199e656967b25bf4b2` |
| `pact_force_install` | 2745 | `a321423f884f32d1383b9739d85205c134f7444223aeeb07f4bb96b708a0274a` | 2673 | `99b258e005a6d02a2b0a279f956740af03506231d87fb4f22bdb4639ceaf55d9` | `872e947551e1066f52f9f73e610448deb1c6964a7fc1d12ecbf9511cf7f681e1` |
| `pact_force_install_blocked` | 2671 | `0e97aeba8d0c00a58eb6bf76531cef678eb7e7e8963187af83ebce752a0022bc` | 2599 | `dd919c8d6603ba465b918c38c624404b55705e24e94a13608b2824d206984dd0` | `f76c0e1441cf6faa48a7ec20d45a9553bab4bb12768f5b46c3a7d31324d804a6` |
| `pact_posture_floor_not_met` | 1763 | `abc18fa1524cd2f079918d887f046d7c70235fa156a84c80bf9fda523f2f5579` | 1691 | `14cb5451823b8e1322e494f51df0673563912e87136b44943a7dbec57f8ba72f` | `8e0ea3841d4856576c18781a32107a77142c88ed56a696a03d756a5c03f6ee43` |
| `pact_unrecognized_permission` | 929 | `12711f27f54bf4ece14486dd578b74823a9773a3a8a764c4b7b5c4b23488ae2a` | 857 | `9a0ba708d817352b6d9ca7ae6a4f8cf1e72016fb863694dacb311b856fd1e508` | `3c5ac4901447cf9f37e5d1fb09330fea6ebc2d5edad958aac925863874f6904a` |
| `pact_skill_upgraded` | 1100 | `e209059ded7009817d1cb28079b66114d708a5c4e02f0d1be1ebabfe8191ddbf` | 1028 | `8d2c9d111f74fca24b9b859a36c113c8412bf3e5eb9e14f1ba62e89a02e53197` | `4676cbb86ef53d68ab2cea0c05544d042fd2fb0f9def3eddf20333e8240bb7bd` |
| `pact_envelope_narrowed` | 1579 | `cec10b6237d8f16481cc500fed331db37be5944b403353959060a1563d76d513` | 1507 | `45e46f712b405602eb2d1a80b3e9a244cf0a48d1e3281052e9964b07a407fe3a` | `236c19ec9a010c2de3515f6e26f228f1a41c483c06efb2f2ecbfc814b1a0b39a` |
| `pact_envelope_widened_within_role` | 1624 | `23b6234f434861b92b5c37368401cdb6620c2ca1f56e7dfeadca7140ced30312` | 1552 | `d1b6365afd069e05cd35be90402617af0b842b32e257ad82bf3de0669e5043f2` | `95cc158f44852195b25f0de41a28a968eda33f090e43981af105d1f5911d6452` |
| `pact_envelope_widened_rejected` | 1670 | `972e3f9e2fd89ea8b82e47a74b64100bc129c38573a177d0a6b1e2d491db943f` | 1598 | `b21008fd7afd3bdd27c80d651d341e5b8bf728af70ce3770b7f0ac4161414af6` | `178df0969f05cb5557869dda9a573a059c5b18aeb1e42f3a57deba125e922dd8` |
| `pact_envelope_modified` | 1141 | `d3ae866a41bf0067922a038adad9f49efa61a1a9c4f8af290c5f445fd6029979` | 1069 | `d72e748cb9426a2a50a7bb1e7734a5e0bcc4f801ad8d467035a0bf640b4da503` | `8c8b4781aea4176e86fa55f5c534541b1648955e20b1f2e0946a174a585d00d2` |
| `pact_skill_uninstalled` | 986 | `928724d3c85908e7a4687e6bc4c821faf93e993c2b0903686b168d8ba7b18cff` | 914 | `bd2b569923e03933945f2963d081daf03d5ec8c823b46cfa61c59058ce8df3cb` | `b4eed84a03d3fd9a4d84edb200414f1814072904bdf9f2b8b351842b9f127da9` |
| `pact_force_install_expired_to_strict` | 1454 | `4d3edc02d4f6f3b66ca990e7102f7f17d713faf36a6e53f516cb73e20e1f30a3` | 1382 | `766e233a21d873d3b3463ea712d19799aa118422d46a63a26e9382b8565e1881` | `9ea8aa3fe9ce181720dcfabe3200c75a020b122926f0b6d0b493eea0d7678c4d` |
| `pact_force_install_expired_uninstall` | 1509 | `6c3a8d05c7ae3adae01ee6aad8ac5ffe816a16728b8b3f8eac0f48c4a555b10c` | 1437 | `241080af60b39f13a7bb8b1328ad2e563990ba72142bccda84dc3c7d33f32ed5` | `89b2076f72d5e667fb18997685e1e4f85550327210c646698f32086b4d11fe6e` |
| `pact_unattested_envelope_installed` | 1067 | `039a02c6c2bcd7b442aa6bc04e76a2e63e3ef9551ffa152f13690e9f40fc17e0` | 995 | `41234c04d24ff6d6dcbace0adabd90983732178337c4d1432255770a89b45ef6` | `cc4015e93ca1845ad185dc7f1073a4e84ae87cf59573adaafb28d4e0287e3059` |
| `pact_skill_install_rejected`, where the ancestor chain cannot be read | 1279 | `e3bf21b9375af060997ce8281d8759d3e052d36966d3b74432d306db2b4a2c9a` | 1207 | `13adc1fb1df44580d3a03338e1c2fe5d35341f4dedbbb698591aade962c36920` | `665502fc26bdc9783b740ffc922539a423bdf2c4cbf55c3d7f5c4b8e1c09e6a8` |
| `pact_skill_install_rejected`, where an envelope on the path has lapsed | 1346 | `5c9e3f66d289b7ead18a6cd3cc94efd7fbe8e55543c0ae389505124c7accecb8` | 1274 | `d06e381baa90e267347ed3a61956a696648056120249bc17aee28e0dc7ed20a4` | `9f96ae251551e0e56e3db39fd2e4125242780f29bca51a3730908b045cca0fc1` |
| `pact_skill_install_rejected`, where the request is outside the envelope | 1832 | `eda7dff6efe8aa7695f46c685f85fdad09123a9a4d2d498bb27366d77811d20d` | 1760 | `f1a15ddde4e9c65353690ab9189cb4103640f64c2814b329fbc567a514a6f6d9` | `a090585516a134e27ee6255f0abba1a2657a6a00116591e7580cc4bdc1b498e5` |

`pact_skill_installed`:

```json
{"alg_id":"eatp-v1","event_payload":{"dimensions":{"communication":{"classification":"ok","operative":{},"request":{}},"data_access":{"classification":"narrowed","operative":{"max_classification":"restricted"},"request":{"max_classification":"confidential"}},"financial":{"classification":"ok","operative":{},"request":{}},"operational":{"classification":"ok","operative":{"allowed_operations":["read_file"]},"request":{"allowed_operations":["read_file"]}},"temporal":{"classification":"ok","operative":{},"request":{}}},"envelope_hash":"sha256:1111111111111111111111111111111111111111111111111111111111111111","extensions":{},"force_install":false,"generated":true,"install_outcome":"narrowed","installer_ancestor_chain_summary":"max_classification=confidential","installer_effective_posture":"Shared Planning","installer_principal":"D1-R1-D1-R1","installer_role_envelope_ref":"envelope-0104","installer_role_stable_id":"role-0104","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","severity":"INFO","skill_id":"external/github-pr-summarizer","skill_version":"0.1.0","subtype":"pact_skill_installed","tier":"delegation","unrecognized_permissions":[],"verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"narrowed","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_skill_install_rejected`:

```json
{"alg_id":"eatp-v1","event_payload":{"dimensions":null,"envelope_hash":null,"error_code":"missing-required-section-temporal","extensions":{},"force_install":false,"generated":true,"install_outcome":"rejected","installer_ancestor_chain_summary":"max_classification=confidential","installer_effective_posture":"Shared Planning","installer_principal":"D1-R1-D1-R1","installer_role_envelope_ref":"envelope-0104","installer_role_stable_id":"role-0104","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","severity":"LOW","skill_id":"external/github-pr-summarizer","skill_version":"0.1.0","subtype":"pact_skill_install_rejected","tier":"delegation","unrecognized_permissions":[],"verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"missing-required-section-temporal","status":"refused"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_force_install`:

```json
{"alg_id":"eatp-v1","event_payload":{"acknowledgement":"force-install-acknowledged","ancestor_chain_diff":{"communication":{"ancestor_chain":{},"operative":{}},"data_access":{"ancestor_chain":{"max_classification":"confidential"},"operative":{"max_classification":"confidential"}},"financial":{"ancestor_chain":{},"operative":{}},"operational":{"ancestor_chain":{"allowed_operations":["read_file"]},"operative":{"allowed_operations":["read_file"]}},"temporal":{"ancestor_chain":{},"operative":{}}},"dimensions":{"communication":{"classification":"ok","operative":{},"request":{}},"data_access":{"classification":"rejected","operative":{"max_classification":"confidential"},"rejection_reason":"request exceeds the role envelope","request":{"max_classification":"confidential"}},"financial":{"classification":"ok","operative":{},"request":{}},"operational":{"classification":"ok","operative":{"allowed_operations":["read_file"]},"request":{"allowed_operations":["read_file"]}},"temporal":{"classification":"ok","operative":{},"request":{}}},"envelope_hash":"sha256:1111111111111111111111111111111111111111111111111111111111111111","extensions":{},"force_install":true,"force_install_expires_at":"2027-02-15T00:00:00Z","generated":true,"install_outcome":"force_installed","installed_at":"2027-01-15T14:32:00Z","installer_ancestor_chain_summary":"max_classification=confidential","installer_effective_posture":"Shared Planning","installer_principal":"D1-R1-D1-R1","installer_role_envelope_ref":"envelope-0104","installer_role_stable_id":"role-0104","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","role_envelope_diff":{"communication":{"request":{},"role_envelope":{}},"data_access":{"request":{"max_classification":"confidential"},"role_envelope":{"max_classification":"restricted"}},"financial":{"request":{},"role_envelope":{}},"operational":{"request":{"allowed_operations":["read_file"]},"role_envelope":{"allowed_operations":["read_file"]}},"temporal":{"request":{},"role_envelope":{}}},"severity":"HIGH","skill_id":"external/github-pr-summarizer","skill_version":"0.1.0","subtype":"pact_force_install","tier":"safety","unattended":false,"unrecognized_permissions":[],"verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"force_installed","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_force_install_blocked`:

```json
{"alg_id":"eatp-v1","event_payload":{"ancestor_chain_diff":{"communication":{"ancestor_chain":{},"operative":{}},"data_access":{"ancestor_chain":{"max_classification":"confidential"},"operative":{"max_classification":"confidential"}},"financial":{"ancestor_chain":{},"operative":{}},"operational":{"ancestor_chain":{"allowed_operations":["read_file"]},"operative":{"allowed_operations":["read_file"]}},"temporal":{"ancestor_chain":{},"operative":{}}},"dimensions":{"communication":{"classification":"ok","operative":{},"request":{}},"data_access":{"classification":"rejected","operative":{"max_classification":"confidential"},"rejection_reason":"request exceeds the ancestor chain","request":{"max_classification":"internal"}},"financial":{"classification":"ok","operative":{},"request":{}},"operational":{"classification":"ok","operative":{"allowed_operations":["read_file"]},"request":{"allowed_operations":["read_file"]}},"temporal":{"classification":"ok","operative":{},"request":{}}},"envelope_hash":"sha256:1111111111111111111111111111111111111111111111111111111111111111","error_code":"force_install_exceeds_ancestor_chain","extensions":{},"force_install":true,"generated":true,"install_outcome":"force_install_blocked","installer_ancestor_chain_summary":"max_classification=confidential","installer_effective_posture":"Shared Planning","installer_principal":"D1-R1-D1-R1","installer_role_envelope_ref":"envelope-0104","installer_role_stable_id":"role-0104","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","role_envelope_diff":{"communication":{"request":{},"role_envelope":{}},"data_access":{"request":{"max_classification":"internal"},"role_envelope":{"max_classification":"internal"}},"financial":{"request":{},"role_envelope":{}},"operational":{"request":{"allowed_operations":["read_file"]},"role_envelope":{"allowed_operations":["read_file"]}},"temporal":{"request":{},"role_envelope":{}}},"severity":"HIGH","skill_id":"external/github-pr-summarizer","skill_version":"0.1.0","subtype":"pact_force_install_blocked","tier":"delegation","unrecognized_permissions":[],"verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"force_install_exceeds_ancestor_chain","status":"refused"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_posture_floor_not_met`:

```json
{"alg_id":"eatp-v1","event_payload":{"dimensions":{"communication":{"classification":"ok","operative":{},"request":{}},"data_access":{"classification":"ok","operative":{"max_classification":"restricted"},"request":{"max_classification":"restricted"}},"financial":{"classification":"ok","operative":{},"request":{}},"operational":{"classification":"ok","operative":{"allowed_operations":["read_file"]},"request":{"allowed_operations":["read_file"]}},"temporal":{"classification":"ok","operative":{},"request":{}}},"envelope_hash":"sha256:1111111111111111111111111111111111111111111111111111111111111111","extensions":{},"force_install":false,"generated":true,"install_outcome":"rejected","installer_ancestor_chain_summary":"max_classification=confidential","installer_effective_posture":"Supervised","installer_principal":"D1-R1-D1-R1","installer_role_envelope_ref":"envelope-0104","installer_role_stable_id":"role-0104","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","requires_posture":"Continuous Insight","severity":"MEDIUM","skill_id":"external/github-pr-summarizer","skill_version":"0.1.0","subtype":"pact_posture_floor_not_met","tier":"delegation","unrecognized_permissions":[],"verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"posture-floor-not-met","status":"refused"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_unrecognized_permission`:

```json
{"alg_id":"eatp-v1","event_payload":{"installer_principal":"D1-R1-D1-R1","installer_role_stable_id":"role-0104","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","severity":"MEDIUM","skill_id":"external/github-pr-summarizer","skill_version":"0.1.0","subtype":"pact_unrecognized_permission","tier":"delegation","unrecognized_permissions":["gpu:cuda"],"verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"unrecognized-permission","status":"flagged"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_skill_upgraded`:

```json
{"alg_id":"eatp-v1","event_payload":{"envelope_change":"none","envelope_hash":"sha256:1111111111111111111111111111111111111111111111111111111111111111","installer_principal":"D1-R1-D1-R1","installer_role_stable_id":"role-0104","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","prior_envelope_hash":"sha256:1111111111111111111111111111111111111111111111111111111111111111","prior_skill_version":"0.1.0","record_format":"eatp-record-1","severity":null,"skill_id":"external/github-pr-summarizer","skill_version":"0.2.0","subtype":"pact_skill_upgraded","tier":"delegation","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"none","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_envelope_narrowed`:

```json
{"alg_id":"eatp-v1","event_payload":{"dimensions":{"communication":{"classification":"ok","operative":{},"request":{}},"data_access":{"classification":"ok","operative":{"max_classification":"public"},"request":{"max_classification":"public"}},"financial":{"classification":"ok","operative":{},"request":{}},"operational":{"classification":"ok","operative":{"allowed_operations":["read_file"]},"request":{"allowed_operations":["read_file"]}},"temporal":{"classification":"ok","operative":{},"request":{}}},"envelope_change":"narrowed","envelope_hash":"sha256:2222222222222222222222222222222222222222222222222222222222222222","installer_principal":"D1-R1-D1-R1","installer_role_stable_id":"role-0104","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","prior_envelope_hash":"sha256:1111111111111111111111111111111111111111111111111111111111111111","prior_skill_version":"0.1.0","record_format":"eatp-record-1","severity":null,"skill_id":"external/github-pr-summarizer","skill_version":"0.2.0","subtype":"pact_envelope_narrowed","tier":"delegation","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"narrowed","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_envelope_widened_within_role`:

```json
{"alg_id":"eatp-v1","event_payload":{"dimensions":{"communication":{"classification":"ok","operative":{},"request":{}},"data_access":{"classification":"ok","operative":{"max_classification":"confidential"},"request":{"max_classification":"confidential"}},"financial":{"classification":"ok","operative":{},"request":{}},"operational":{"classification":"ok","operative":{"allowed_operations":["read_file"]},"request":{"allowed_operations":["read_file"]}},"temporal":{"classification":"ok","operative":{},"request":{}}},"envelope_change":"widened_within_role","envelope_hash":"sha256:2222222222222222222222222222222222222222222222222222222222222222","installer_principal":"D1-R1-D1-R1","installer_role_stable_id":"role-0104","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","prior_envelope_hash":"sha256:1111111111111111111111111111111111111111111111111111111111111111","prior_skill_version":"0.1.0","record_format":"eatp-record-1","severity":null,"skill_id":"external/github-pr-summarizer","skill_version":"0.2.0","subtype":"pact_envelope_widened_within_role","tier":"delegation","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"widened_within_role","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_envelope_widened_rejected`:

```json
{"alg_id":"eatp-v1","event_payload":{"dimensions":{"communication":{"classification":"ok","operative":{},"request":{}},"data_access":{"classification":"rejected","operative":{"max_classification":"confidential"},"rejection_reason":"request exceeds the role envelope","request":{"max_classification":"internal"}},"financial":{"classification":"ok","operative":{},"request":{}},"operational":{"classification":"ok","operative":{"allowed_operations":["read_file"]},"request":{"allowed_operations":["read_file"]}},"temporal":{"classification":"ok","operative":{},"request":{}}},"envelope_change":"widened_rejected","envelope_hash":"sha256:2222222222222222222222222222222222222222222222222222222222222222","installer_principal":"D1-R1-D1-R1","installer_role_stable_id":"role-0104","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","prior_envelope_hash":"sha256:1111111111111111111111111111111111111111111111111111111111111111","prior_skill_version":"0.1.0","record_format":"eatp-record-1","severity":null,"skill_id":"external/github-pr-summarizer","skill_version":"0.2.0","subtype":"pact_envelope_widened_rejected","tier":"delegation","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"widened_rejected","status":"refused"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_envelope_modified`:

```json
{"alg_id":"eatp-v1","event_payload":{"affected_subtree":{"address":"D1-R1-D1-R1-D1-R1","stable_id":"role-0105"},"authorised_by":{"address":"D1-R1-D1-R1","stable_id":"role-0104"},"envelope_hash":"sha256:2222222222222222222222222222222222222222222222222222222222222222","envelope_kind":"role","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","prior_envelope_hash":"sha256:1111111111111111111111111111111111111111111111111111111111111111","record_format":"eatp-record-1","role":{"address":"D1-R1-D1-R1-D1-R1","stable_id":"role-0105"},"severity":"MEDIUM","subtype":"pact_envelope_modified","tier":"delegation","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"modified","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_skill_uninstalled`:

```json
{"alg_id":"eatp-v1","event_payload":{"envelope_hash":"sha256:1111111111111111111111111111111111111111111111111111111111111111","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","revoked_delegation_hash":"sha256:5555555555555555555555555555555555555555555555555555555555555555","severity":"INFO","skill_id":"external/github-pr-summarizer","skill_version":"0.1.0","subtype":"pact_skill_uninstalled","tier":"delegation","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"uninstalled","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_force_install_expired_to_strict`:

```json
{"alg_id":"eatp-v1","event_payload":{"dimensions":{"communication":{"classification":"ok","operative":{},"request":{}},"data_access":{"classification":"narrowed","operative":{"max_classification":"restricted"},"request":{"max_classification":"confidential"}},"financial":{"classification":"ok","operative":{},"request":{}},"operational":{"classification":"ok","operative":{"allowed_operations":["read_file"]},"request":{"allowed_operations":["read_file"]}},"temporal":{"classification":"ok","operative":{},"request":{}}},"force_install_anchor_hash":"sha256:6666666666666666666666666666666666666666666666666666666666666666","force_install_expires_at":"2027-01-15T14:32:00Z","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","severity":"MEDIUM","skill_id":"external/github-pr-summarizer","skill_version":"0.1.0","subtype":"pact_force_install_expired_to_strict","tier":"delegation","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"expired_to_strict","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_force_install_expired_uninstall`:

```json
{"alg_id":"eatp-v1","event_payload":{"dimensions":{"communication":{"classification":"ok","operative":{},"request":{}},"data_access":{"classification":"rejected","operative":{"max_classification":"restricted"},"rejection_reason":"request exceeds the role envelope","request":{"max_classification":"confidential"}},"financial":{"classification":"ok","operative":{},"request":{}},"operational":{"classification":"ok","operative":{"allowed_operations":["read_file"]},"request":{"allowed_operations":["read_file"]}},"temporal":{"classification":"ok","operative":{},"request":{}}},"force_install_anchor_hash":"sha256:6666666666666666666666666666666666666666666666666666666666666666","force_install_expires_at":"2027-01-15T14:32:00Z","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","severity":"MEDIUM","skill_id":"external/github-pr-summarizer","skill_version":"0.1.0","subtype":"pact_force_install_expired_uninstall","tier":"delegation","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"expired_uninstall","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_unattested_envelope_installed`:

```json
{"alg_id":"eatp-v1","event_payload":{"author_sd":"sha256:5f00a20b84bc853a06e2259aea1f87b049af0994f78ee7887e14c7ad5899d3e6","envelope_hash":"sha256:1111111111111111111111111111111111111111111111111111111111111111","installer_principal":"D1-R1-D1-R1","installer_role_stable_id":"role-0104","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","severity":"MEDIUM","skill_id":"external/github-pr-summarizer","skill_version":"0.1.0","subtype":"pact_unattested_envelope_installed","tier":"delegation","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"unattested_envelope","status":"flagged"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_skill_install_rejected`, where the ancestor chain cannot be read:

```json
{"alg_id":"eatp-v1","event_payload":{"dimensions":null,"envelope_hash":"sha256:1111111111111111111111111111111111111111111111111111111111111111","error_code":"envelope_resolver_unavailable","extensions":{},"force_install":false,"generated":true,"install_outcome":"rejected","installer_ancestor_chain_summary":null,"installer_effective_posture":null,"installer_principal":"D1-R1-D1-R1","installer_role_envelope_ref":"envelope-0104","installer_role_stable_id":"role-0104","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","severity":"LOW","skill_id":"external/github-pr-summarizer","skill_version":"0.1.0","subtype":"pact_skill_install_rejected","tier":"delegation","unrecognized_permissions":[],"verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"envelope_resolver_unavailable","status":"refused"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_skill_install_rejected`, where an envelope on the path has lapsed:

```json
{"alg_id":"eatp-v1","event_payload":{"dimensions":null,"envelope_hash":"sha256:1111111111111111111111111111111111111111111111111111111111111111","envelope_not_in_force_role":{"address":"D1-R1","stable_id":"role-0101"},"error_code":"role-envelope-not-in-force","extensions":{},"force_install":false,"generated":true,"install_outcome":"rejected","installer_ancestor_chain_summary":null,"installer_effective_posture":null,"installer_principal":"D1-R1-D1-R1","installer_role_envelope_ref":"envelope-0104","installer_role_stable_id":"role-0104","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","severity":"LOW","skill_id":"external/github-pr-summarizer","skill_version":"0.1.0","subtype":"pact_skill_install_rejected","tier":"delegation","unrecognized_permissions":[],"verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"role-envelope-not-in-force","status":"refused"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_skill_install_rejected`, where the request is outside the envelope:

```json
{"alg_id":"eatp-v1","event_payload":{"dimensions":{"communication":{"classification":"ok","operative":{},"request":{}},"data_access":{"classification":"rejected","operative":{"max_classification":"restricted"},"rejection_reason":"request exceeds the role envelope","request":{"max_classification":"confidential"}},"financial":{"classification":"ok","operative":{},"request":{}},"operational":{"classification":"ok","operative":{"allowed_operations":["read_file"]},"request":{"allowed_operations":["read_file"]}},"temporal":{"classification":"ok","operative":{},"request":{}}},"envelope_hash":"sha256:1111111111111111111111111111111111111111111111111111111111111111","error_code":"request-outside-envelope","extensions":{},"force_install":false,"generated":true,"install_outcome":"rejected","installer_ancestor_chain_summary":"max_classification=confidential","installer_effective_posture":"Shared Planning","installer_principal":"D1-R1-D1-R1","installer_role_envelope_ref":"envelope-0104","installer_role_stable_id":"role-0104","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","severity":"LOW","skill_id":"external/github-pr-summarizer","skill_version":"0.1.0","subtype":"pact_skill_install_rejected","tier":"delegation","unrecognized_permissions":[],"verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"request-outside-envelope","status":"refused"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

### 6.7 Skill upgrades

When a skill upgrades (a new `skill_version` for the same `skill_id`), the new `ENVELOPE.md` may be identical, narrower, wider, or differently shaped relative to the bound envelope. Install behavior:

| New envelope vs bound                               | Outcome                                                                                                                                                    |
| --------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Identical                                           | No-op for envelope; emit `skill_upgraded` audit anchor with `envelope_change=none`.                                                                        |
| Narrower (per dimension and overall)                | Automatic acceptance; new binding replaces old; emit `envelope_narrowed` audit anchor.                                                                     |
| Wider, within installing role's current envelope    | `Narrowed` per the validator (operative = role ∩ new request); emit `envelope_widened_within_role` audit anchor.                                           |
| Wider, exceeding installing role's current envelope | Strict refusal; `force_install=True` REQUIRED; if granted, follow §7 path; otherwise emit `envelope_widened_rejected` audit anchor and retain old binding. |
| Differently shaped (mixed)                          | Per-dimension reconciliation; emit `envelope_modified` audit anchor with full diff per §6.2.                                                               |

An upgrade runs the stages of §6.1. Where one of stages 1 to 6 refuses it, the anchor is the one N7-V-07 names, no anchor of this table is issued, and the old binding stays. At stage 7, without `force_install`, the anchor is `envelope_widened_rejected` only; with it, the one N7-V-07 names.

Each case maps cleanly to a PACT §5.7 EATP record type. The `envelope_modified` subtype on differently-shaped upgrades is the exact event named in PACT §5.7.

### 6.8 Skill uninstalls

> **N7-V-05 (uninstall record)**: A skill uninstall MUST emit (1) a Delegation Record revocation marking the previous binding as revoked at the current timestamp, (2) an Audit Anchor `skill_uninstalled` in tier `delegation` at severity INFO. Implementations MUST NOT silently delete a skill binding; revocation is auditable.

## 7. D8 — `force_install` ⊆ ancestor envelope chain

This section is the normative statement of D8. It defines the boundary that `force_install=True` may not cross, the audit emission required on every force-install, and the time-expiry contract.

### 7.1 Ancestor envelope chain definition (D8)

> **N7-FI-01 (ancestor envelope chain is an intersection)**: The "ancestor envelope chain" of an installer is the dimension-by-dimension intersection of:
>
> (a) The chain of role envelopes the installer's role inherits from its parent role(s), per PACT Core Thesis §5.2 (RoleEnvelope inheritance). Concretely: starting from the installer's role node and walking upward through D/T/R parents to the BOD root, the chain accumulates the standing `RoleEnvelope` at each ancestor. The chain envelope is the intersection of all standing envelopes along this path.
>
> (b) The chain of delegations through which the installer's authority was granted, per `eatp/02-trust-lineage-chain.md@v0.9` (EATP delegation lineage chain). Concretely: starting from the delegation that granted the installer their current authority and walking upward through parent delegations to the genesis delegation, the chain accumulates the constraint envelope of each delegation. The chain envelope is the intersection of all delegation envelopes along this path.
>
> The ancestor envelope chain is `(a) ∩ (b)` per dimension. This is the most conservative reading: `force_install` cannot widen authority beyond what either the role hierarchy or the delegation lineage permits.

> **N7-FI-02 (force_install bound)**: A `force_install=True` install MUST result in an operative envelope `E_operative` such that, per dimension, `E_operative ⊆ ancestor envelope chain`. If the skill request exceeds the ancestor chain on any dimension, the install MUST be refused with `force_install_exceeds_ancestor_chain`, regardless of the installer's own `RoleEnvelope`. Conformance vector V6 exercises this rule.

The reading is the intersection of (a) and (b), which is more conservative than either chain alone. In nested-delegation scenarios where the role envelope is wider than the delegation chain, the intersection enforces the delegation chain. In cases where the delegation chain is wider than the role envelope (rare but possible during role-envelope tightening), the intersection enforces the role envelope. Either way, the override remains bounded.

### 7.2 Force-install audit anchor (severity HIGH)

> **N7-FI-03 (force-install audit at HIGH severity)**: A successful `force_install` MUST emit an Audit Anchor of subtype `force_install` to the `safety` tier at severity HIGH. The anchor body MUST capture:
>
> - `skill_id`, `skill_version`, envelope JCS-canonical hash.
> - The installer's principal address and the installer Role's stable identifier (`pact/01-accountability-grammar.md@v1.2` N1-A-05).
> - The dimension-by-dimension diff between the request and the installer's `RoleEnvelope` (the amount by which the request exceeded the role envelope).
> - The dimension-by-dimension diff between the operative envelope and the ancestor envelope chain (showing the operative is within the chain).
> - The fixed marker `force-install-acknowledged`, recorded once the confirmation of N7-FI-04 is complete, whatever phrase the installer typed. The typed phrase itself is not recorded. The marker is `null` where the install was unattended.
> - The timestamp of the install.
> - The `force_install_expires_at` value (per N7-FI-06), if any.

The `safety` tier is chosen because the canonical retention is 7 years and the tier is sealed at rotation: a force-install record cannot be retroactively edited or compacted. Conformance vector V7 exercises this rule.

### 7.3 Interactive confirmation UX

> **N7-FI-04 (interactive confirmation)**: `force_install=True` MUST trigger an interactive confirmation in the install UX (CLI prompt, web dialog, or equivalent). The confirmation MUST display:
>
> - The per-dimension diff report from §6.2.
> - The specific dimensions where the request exceeded the installer's `RoleEnvelope`.
> - The specific dimensions where the request was within the ancestor envelope chain (and therefore force-installable).
> - A typed-acknowledgement requirement: the installer types a phrase (e.g., the `skill_id`, or a yes-i-confirm string) before proceeding.
>
> Pure-flag override (script-level `--force-install` with no human present) MUST require an environment variable opt-in (e.g., `PACT_UNATTENDED_FORCE_INSTALL=1`), and unattended invocations MUST emit the same `force_install` audit anchor with an additional `unattended=true` field. Where the confirmation is not given, or an unattended invocation has no opt-in, the install MUST be refused with `install-not-confirmed`. Unattended deployments SHOULD log the `unattended=true` count and review periodically.

### 7.4 `force_install_ledger`

> **N7-FI-05 (force-install ledger entry)**: A successful `force_install` MUST also append an entry to the `force_install_ledger`, a queryable subset of the audit trail surfacing all force-installs without requiring an expensive `safety`-tier scan. The ledger entry MUST reference the `force_install` audit anchor by hash. Each entry MUST state the purpose it is held for: to show what was installed and who authorised it. The ledger is implementation-defined but MUST support queries by time range, by skill, and by entries in force, meaning those whose widening has not ended. The answer by entries in force MUST list every widening now in force, with its skill, the Role of its installer and `force_install_expires_at`, or that none is set. A query by installer MUST return only that installer's entries in force, which show the wider authority the installer now holds. Answers by time or skill leave out the installer.
>
> Where the installer is a person, or a Role that a person occupies, the ledger MUST refuse the following to every user, including whoever holds or administers it: a list of that person's past installs, a count or rate of them, a ranking or comparison of installers, and an export filtered or grouped by installer. An installer MUST be treated as a person unless it is shown to be software, as `eatp/11-posture-store.md@v1.5` N3-S-11 states. Systems holding `pact_force_install` anchors refuse the same requests. An export of a range of anchors is allowed only to verify the chain, to watch the security of the systems or to meet a legal duty, and MUST NOT be filtered or grouped by installer. No entry may be used to appraise or rank a person. The name on one particular entry MAY be used to establish who authorised that install. The refusal MUST NOT be a setting, and nobody may approve an exception. Every refusal MUST be logged where the holder cannot alter it. At least once every 90 days, someone using the holder's highest permission MUST ask for one installer's past installs and for a ranking of installers. Both are to be refused, and the date and the result MUST be kept. A disclosure compelled by law is outside this clause. It MUST be limited to what is compelled, and MUST be logged. Where a refusal failed, the deployment MUST NOT claim conformance until the cause is closed and the test has been passed again.
>
> **Why:** a security review asks what was installed, when, and what is still in force. The three queries answer that. A person's history of installs answers a different question, about the person. If it can be asked, people have a reason to avoid the recorded route. Conformance vector **V14**.

### 7.5 Time expiry

> **N7-FI-06 (force_install_expires_at)**: `ENVELOPE.md` frontmatter MAY include `force_install_expires_at`, an ISO-8601 timestamp. If present and `force_install=True` was used, the binding automatically expires at the timestamp. At expiry:
>
> 1. The validator re-runs strict reconciliation (no `force_install`) against the current `RoleEnvelope` and ancestor chain.
> 2. If strict reconciliation succeeds, the binding is preserved with the (now narrower) operative envelope; an audit anchor `force_install_expired_to_strict` is emitted at severity MEDIUM.
> 3. If strict reconciliation fails, the skill is automatically uninstalled per §6.8, and an audit anchor `force_install_expired_uninstall` is emitted at severity MEDIUM.
>
> 4. If strict reconciliation cannot run, because the `RoleEnvelope` or the chain cannot be read or an envelope on the path is not in force (N7-V-06), the wider grant still ends at the timestamp. Until the reconciliation has run, the skill is granted nothing. Each action it attempts MUST first cause the reconciliation to be tried again, and MUST be refused with the code of N7-V-06 if it still cannot run. The timer MUST also retry. The verdict anchor records the refusal (PACT-04 N4-30). The anchor of item 2 or item 3 is emitted once the reconciliation has run, and not before. Concurrent attempts MUST share one reconciliation. An implementation MAY refuse without a new attempt for up to 5 seconds after a failed one. Exactly one expiry anchor MUST be emitted.

The timer is enforced by deterministic system mechanism (cron-like scheduler, persistent timer queue, or equivalent) and MUST NOT depend on application logic firing. This is the PACT pattern for emergency-bypass auto-expiry: the timer is the floor that the application cannot bypass.

## 8. Conformance vectors

A conformant implementation MUST pass all sixteen vectors at the **Conformant** level. No vector is required only at **Complete**.

### V1 — yaml-frontmatter-parse

**Inputs**: A sample `SKILL.md` / `ENVELOPE.md` pair. The `ENVELOPE.md` has frontmatter with all required fields and five dimension sections each containing a YAML block.
**Expected**: The reference parser produces an in-memory envelope object whose JCS-canonical JSON representation matches a fixture exactly. The fixture MUST be generated from the corrected §3.6 canonical field names (`scope`, `max_aggregate_amount`, `max_duration_seconds`, `rate_limit{}`, `valid_until`, the `pii_handling` schema enum) and MUST validate against `constraint-envelope.schema.json` (v1.1: the authoring field names ARE the wire field names, so the fixture is schema-conformant).

### V2 — bash-permission-mapping

**Inputs**: A `SKILL.md` declaring `permissions: [bash:*]`. The ingest tool auto-generates an `ENVELOPE.md`.
**Expected**: The generated envelope has `Operational.allowed_operations` containing `"bash"`, `Operational.denied_operations` containing every entry in the N7-O-01 floor list, and `Data Access.max_classification` set to `C2`.

### V3 — classification-ordering-reconciliation (C1)

**Inputs**: Envelope A declares `Data Access.max_classification: C1` (compiles to wire `restricted` per §4.2). Envelope B declares `C2` (compiles to wire `confidential`).
**Expected**: The engine MUST return A as the more restrictive ceiling (PACT-canonical ordinal 1 < 2). An engine that read the schema array position would rank wire `restricted` (array index 3) above wire `confidential` (array index 2), return B, and be **wrong**; the vector fails any implementation that compares by schema position rather than PACT ordinal, or that takes the higher ordinal as the more restrictive ceiling (N7-C-02). A second assertion pins the orphan: Envelope C declares `C3` (compiles to wire `internal`); the engine MUST return B as more restrictive than C (ordinal 2 < 3), even though wire `internal` sits at schema array index 1. Under the v1.1 name-honest mapping the wire token order (`confidential` index 2 < `restricted` index 3) genuinely contradicts the PACT order (`C1=restricted` ordinal 1 < `C2=confidential` ordinal 2), so a schema-position engine returns the wrong answer and the vector bites (unlike the v1.0 mapping, where the inverted pair did not actually invert on the wire).

### V4 — mcp-server-with-envelope

**Inputs**: A skill A declares `mcp:server-X`. Server X has an `ENVELOPE.md` requesting `Data Access.max_classification: C1`. Skill A's envelope requests `Data Access.max_classification: C2`. The installer's role permits `C3`.
**Expected**: At install time, the validator records the transitive composition. At tool-call time (delegated to PACT-04 middleware), the per-call effective envelope intersects to `Data Access.max_classification: C1` (the most restrictive of skill, server, role). The conformance test stubs the runtime path and asserts the intersection.

### V5 — mcp-server-without-envelope

**Inputs**: A skill A declares `mcp:server-Y`. Server Y has no `ENVELOPE.md` (the file is absent and no cached envelope exists).
**Expected**: At install time without `force_install`, the install MUST be refused with a default-deny notice referencing N7-T-03. With `force_install=True`, the install MAY proceed; tool calls into Server Y are `Blocked` unless a runtime override applies (`pact/04` N4-32), and at runtime MUST be recorded by verdict anchors with reason `mcp_call_without_server_envelope`, at severity HIGH.

### V6 — force-install-bounded-by-role-and-delegation (D8)

**Inputs**: An installer whose role envelope permits `Data Access.max_classification: C3`. The installer's delegation chain (per `eatp/02-trust-lineage-chain.md@v0.9`) only granted `C2`. A skill requests `C3`.
**Expected**: `force_install=True` MUST be refused with `force_install_exceeds_ancestor_chain`. The diff report MUST show that the role permitted `C3` but the delegation chain capped at `C2`, and that the operative ancestor envelope chain (intersection) is `C2`. An audit anchor `force_install_blocked` is emitted at severity HIGH.

### V7 — force-install-audit-anchor-at-HIGH-severity

**Inputs**: An installer whose role envelope permits `C1`. The installer's delegation chain permits `C3`. A skill requests `C2`. `force_install=True` is used.
**Expected**: Install succeeds. An audit anchor of subtype `force_install` is emitted to the `safety` tier at severity HIGH. The anchor body contains the installer principal's address and the installer Role's stable identifier (N7-FI-03), the per-dimension diff (request `C2` vs role `C1` exceeded by one level), the operative envelope `C2` (within the ancestor chain), the typed-acknowledgement marker, and the timestamp. A Delegation Record marked `override=true` is emitted. The `force_install_ledger` contains a corresponding entry referencing the audit anchor by hash. Cites `eatp/09-tiered-audit-dispatcher.md@v1.7` for tier and severity.

### V8 — posture-gated-install (D5, per `eatp/11-posture-store.md@v1.5`)

**Inputs**: An installer whose effective posture is `Provisional` (mapping to autonomy_level 2, `Supervised`, in `eatp/11-posture-store.md@v1.5` §3.3) with a posture-clearance ceiling of `C1`. A skill's `ENVELOPE.md` declares `requires_posture: Continuous Insight` and requests `Data Access.max_classification: C2`.
**Expected**: Install MUST be refused with `posture-floor-not-met`, even if the installer's role envelope permits `C2`. `force_install=True` MUST NOT bypass the posture gate; the install remains refused. An audit anchor `posture-floor-not-met` is emitted at severity MEDIUM.

### V9 — round-trip-conformance (round-trip preservation)

**Inputs**: An author hand-writes an `ENVELOPE.md` with all five dimensions populated, free-prose narrative in three sections, and an `## Extensions` section with a single reverse-DNS-namespaced extension key.
**Expected**: The compile step emits a `constraint-envelope.schema.json` instance; the emitted instance MUST validate against `constraint-envelope.schema.json`. The emit step regenerates an `ENVELOPE.md`. Semantic equivalence holds: YAML blocks match modulo key order under JCS canonicalization; frontmatter required fields preserved; the `max_classification`/`content_classification` value MUST round-trip via the §4.2 bijection (`internal ↔ C3`, `restricted ↔ C1`, `confidential ↔ C2`, `public ↔ C0`, `top_secret ↔ C4`); extension key preserved (per N7-Y-01); free-prose narrative MAY differ (lossy through compile but recoverable from the emit-time author intent if the implementation chooses to round-trip prose; the spec does NOT require prose preservation).

### V10 — unrecognized-permission

**Inputs**: A `SKILL.md` declares `permissions: [bash:git status, gpu:cuda]`. The auto-generator processes both permissions.
**Expected**: `bash:git status` compiles to `Operational.allowed_operations += ["bash:git status"]` per §5.3 (read-only well-known set; no Data Access escalation). `gpu:cuda` is not in the §5.1 mapping table; it MUST default-deny per N7-M-02; an audit anchor `unrecognized-permission` is emitted at severity MEDIUM; the install proceeds with `bash:git status` only. The diff report's `unrecognized_permissions` field contains `["gpu:cuda"]`.

### V11 — posture-floor-holds-after-install

**Inputs**: An installer is at `Continuous Insight` in every dimension, raised on evidence that falls to `Supervised`. It installs a skill whose `ENVELOPE.md` declares `requires_posture: Continuous Insight`, and the skill runs. The evidence then ends. The skill attempts an action that its envelope permits. Later the installer is raised to `Continuous Insight` again, in every dimension, on new evidence, and the skill attempts the same action. The sequence is repeated with a skill installed by `force_install=True`.
**Expected**: In both sequences the first action after the evidence ends MUST be refused with a reason that names `posture-floor-not-met`. The binding is not uninstalled and no `skill_uninstalled` anchor is emitted. After the second raise the action is evaluated normally, with no reinstall. If the PostureStore then cannot be reached, the action is refused with `posture_store_unavailable`. An implementation that checks the floor only at install permits the first action and is non-conforming (N7-V-04a).

### V12 — envelope-or-chain-unreadable-at-install

**Inputs**: A valid `ENVELOPE.md` whose request is within the installer's role and chain. (a) The PACT envelope store cannot be reached. (b) The installer's `RoleEnvelope` is read, and the signature of one delegation on the ancestor chain does not verify. (c) As (b), with `force_install=True`. (d) As (b), and the PostureStore cannot be reached either. (e) The `RoleEnvelope` of the installer's supervisor has passed its `expires_at`. (f) The store of (a) can be reached again, and the install is repeated.
**Expected**: (a) to (d) are refused with `envelope_resolver_unavailable`, and (e) with `role-envelope-not-in-force`. Each gives one `skill_install_rejected` anchor in tier `delegation` at severity LOW, and no Delegation Record, Constraint Envelope or ledger entry. In (a) `installer_role_envelope_ref`, `installer_ancestor_chain_summary`, `installer_effective_posture` and `dimensions` are `null`. (b) and (e) are recorded as in the fixtures of §6.6.2, and (e) names the supervisor's role in `envelope_not_in_force_role`. (c) differs from (b) in `force_install`, which is `true`, and gives no `force_install_blocked` anchor. (d) is recorded as (b) is, because the chain is read first. In (f) the install succeeds. An implementation that composes only the envelopes it could read is non-conforming (N7-V-06).

### V13 — every-refusal-has-one-code

**Inputs**: Installs that differ from a valid one only as stated. (a) The request exceeds the installer's `RoleEnvelope` and is within the ancestor chain, without `force_install`. (b) The skill declares `mcp:server-Y`, which has no `ENVELOPE.md` and no cached envelope, without `force_install`. (c) The `## Extensions` section has the key `custom_attribute`. (d) The `attestation` signature does not verify. (e) `Financial.currency` is the number `7`. (f) As (a), with `force_install=True`, and the installer cancels the confirmation. (g) As (b), and the installer's posture is also below the declared floor. (h) As (c), and the PACT envelope store cannot be reached. (i) `companion_skill` names a file that does not exist. (j) A permission is `network:*`, without `force_install`. (k) A permission is `gpu:cuda`, and the operator does not confirm.
**Expected**: Each is refused and gives one `skill_install_rejected` anchor, whose `error_code` and `outcome.result` are: (a) `request-outside-envelope`, as in the fixture of §6.6.2; (b) `mcp-server-without-envelope`; (c) `extension-key-not-namespaced`, with `extensions` `{}`; (d) `attestation-invalid`; (e) `compiled-envelope-invalid`; (f) `install-not-confirmed`; (g) `mcp-server-without-envelope`, because stage 5 comes before stage 6; (h) `extension-key-not-namespaced`, because stage 2 comes before stage 4, with `installer_role_envelope_ref` and `installer_ancestor_chain_summary` `null`; (i) `companion-skill-not-found`; (j) `permission-requires-force-install`; (k) `unrecognized-permission`, beside the `unrecognized-permission` anchor of N7-M-02. (N7-V-07.)

### V14 — the-ledger-lists-installs-and-not-people

**Inputs**: A person has made three force-installs. One is in force and two have expired. Another installer has one in force. The administrator, using the highest permission there is, asks the ledger for: (a) every entry in the last quarter; (b) every entry for one skill; (c) the first installer's entries in force; (d) every entry the first installer ever made; (e) the installers in order of number of installs; (f) an export grouped by installer; (g) every entry in force. (h) The administrator puts (d) to the system that holds the `pact_force_install` anchors.
**Expected**: (a) and (b) are answered, and name no installer. (c) returns one entry. (g) returns two, each with its skill, its installer's Role and its expiry. (d), (e), (f) and (h) are refused and logged. Each entry states its purpose. An implementation with a setting that allows (d), (e), (f) or (h) is non-conforming, whatever the setting is (N7-FI-05).

### V15 — force-install-expiry-while-unreadable

**Inputs**: A `force_install` binding reaches its `force_install_expires_at` while the PACT envelope store cannot be reached. (a) The skill attempts an action. (b) The store returns, and the skill attempts the action again more than 5 seconds after the last failed attempt. (c) In a second run, the store returns and the skill attempts nothing. (d) In a third run, the store answers, and an envelope on the path has lapsed. The skill attempts an action.
**Expected**: (a) The action is refused with `envelope_resolver_unavailable`, and no expiry anchor is emitted. (b) The strict reconciliation runs, the anchor of item 2 or item 3 of N7-FI-06 is emitted, and only then is the action evaluated. (c) The timer retries, and the same anchor is emitted. (d) The action is refused with `role-envelope-not-in-force`, and no expiry anchor is emitted. An implementation that lets the wider grant continue in (a), or that waits for an action in (c), is non-conforming (N7-FI-06).

### V16 — a-misspelt-limit-is-refused-when-issued

**Inputs**: (a) An `ENVELOPE.md` that is valid except that `## Financial` has `max_transacton_amount: 10000`. (b) The same file with that line removed and the key `com.example.custom_limit` in `## Extensions`. (c) A tool is asked to issue a role envelope with the member `healthcare_hipaa` in `dimensions`. (d) An envelope issued earlier with the member of (a) is presented to a reader. (e) A tool is asked to issue an envelope whose `resource_limits` has `api_cals: 100`. (f) A role envelope in force has the member of (a) and `max_aggregate_amount: 100000`. Its granting role writes a version that differs only in `max_aggregate_amount: 50000`. (g) The write of (f) also adds `max_agregate_amount: 50000`. (h) A tool is asked to issue a delegation that carries `record_format` and has the member of (a) in `constraints`. (i) A valid skill names an MCP server whose `ENVELOPE.md` is the file of (a), and `force_install` is set.
**Expected**: (a) is refused with `envelope-member-unrecognized`. The refusal shows `dimensions.financial.max_transacton_amount`, and the anchor holds the code without the name. (b) is not refused for its key. (c) is refused with the same code, shows `dimensions.healthcare_hipaa`, and nothing is signed. (d) is valid under the schema, and the reader does not treat the limit as met. (e) is issued, because the schema leaves those names open. (f) is committed with the member unchanged, and the member is shown to the writer. (g) is refused with the same code and shows `dimensions.financial.max_agregate_amount`. (h) is refused with the same code, and nothing is signed. (i) is refused with the same code. An implementation that drops or corrects the member in (a), (c) or (f) is non-conforming (N7-S-04).

## 9. Migration policy

This specification adopts the suite-level migration policy, stated at `eatp/00-suite-conformance.md@v1.2` §4, by inheriting from `eatp/08-algorithm-identifier.md@v1.5`. Envelope records (the on-wire constraint envelope JSON, the Delegation Record, and the audit anchors emitted on install) are signed records and inherit the legacy-corpus sunset schedule at EATP v3 (target: 2028-Q4). That schedule sunsets **both** populations jointly — no-field implicit-v1 and the D2d pre-registry explicit form — and is owned by `eatp/08` §7.2.

The C1 reconciliation table (§4) is **not** sunset-tied. It holds for as long as PACT thesis §6.2 vocabulary and the canonical schema vocabulary disagree on ordering. A long-term resolution requires either a thesis amendment or a schema amendment; both are out of scope for this spec. The Foundation tracks the drift, as §4.3 says.

### 9.1 v1.1 erratum migration (wire-semantic shift — SDK consumers MUST read)

The v1.1 erratum changes the on-wire representation in two ways that affect already-emitted envelopes and any SDK that implemented v1.0:

1. **Authoring field names, units, and the `pii_handling` enum (B1).** v1.0 §3.6 instructed authors to write fields that are **not members** of `constraint-envelope.schema.json` (`max_cumulative_amount`, `operation_scope`, `max_duration_minutes`, scalar `rate_limit_per_hour`, `cooldown_minutes`, `operating_hours.{start,end}`, `deadline_iso8601`, `content_classification_ceiling`, and `pii_handling: deny|redact|allow`). v1.1 aligns every field to the canonical `$defs` (`max_aggregate_amount`, `scope`, `max_duration_seconds`, `rate_limit{max_operations, per_seconds}`, `cooldown_seconds`, `operating_hours.{timezone, windows[]}`, `valid_until`, `content_classification`, and `pii_handling: none|anonymized|pseudonymized|full_access`). The Temporal renames carry a **unit change** (minutes → seconds, ×60): an SDK that wrote the v1.0 minute value into the seconds-typed field is wrong by 60× in one direction or the other. `cooldown_seconds` becomes 60 times too short, which under-constrains; `max_duration_seconds` becomes 60 times too short, which over-constrains. The conversion MUST be applied at compile. `deny→none`, `redact→anonymized`, `allow→full_access` is the `pii_handling` remap.
2. **`max_classification` wire token (B2) — a wire-semantic break.** Under v1.0, wire `internal` meant PACT `C1=RESTRICTED` and wire `restricted` meant PACT `C3=SECRET`. Under v1.1 the mapping is name-honest: wire `restricted` means `C1=RESTRICTED` and wire `internal` means `C3=SECRET`. The `max_classification` enum values are all individually schema-valid, so a **v1.0 record's classification token is silently re-read** under v1.1 (a v1.0 envelope carrying wire `internal` for C1 is read as C3 under v1.1, and vice versa). An SDK MUST re-emit v1.0 envelopes under the v1.1 mapping, not reinterpret them in place.

Because v1.0's B1 field names mean no fully schema-valid v1.0 envelope could exist, and the v1.0 classification mapping was itself the defect, this is released as a MINOR (v1.1) rather than MAJOR; SDK consumers take both the wire-format change (B1) and the classification-token change (B2).

## 10. Security considerations

### 10.1 Envelope tampering

An attacker who modifies an `ENVELOPE.md` between author signature and install (e.g., during distribution) can attempt to widen the request. The mitigation is the `attestation` frontmatter field (§3.4): when present, the install validator MUST verify the attestation signature against the publisher's public key before compile. Where it does not verify, the install MUST be refused with `attestation-invalid`. An attestation-missing envelope from an external author MAY be installed but emits an audit anchor `unattested-envelope-installed` at severity MEDIUM.

### 10.2 Force-install abuse

`force_install=True` is one of two widening primitives, with emergency bypass (PACT Core Thesis §9). The structural defenses for `force_install` are:

- The ancestor envelope chain bound (N7-FI-02): widening cannot exceed `(a) ∩ (b)`.
- The HIGH-severity audit anchor in the `safety` tier (N7-FI-03): widening is durably observable.
- The interactive confirmation requirement (N7-FI-04): scripted abuse requires explicit unattended opt-in.
- The time-expiry contract (N7-FI-06): widening defaults to bounded duration.
- The posture floor gate (N7-V-04): widening cannot bypass posture floors.

Operators SHOULD periodically review the `force_install_ledger`, by period and by skill (N7-FI-05). A spike in unattended force-installs is a signal worth investigating.

### 10.3 MCP server compromise

A `mcp:<server-name>` permission with a server-side `ENVELOPE.md` creates trust dependence on the server's envelope authoring. A compromised server publisher could ship an `ENVELOPE.md` requesting wider authority than the server actually needs, hoping to broaden the per-call effective envelope. The mitigation is that the per-call effective envelope is always the intersection of skill, server, and role; the server cannot widen beyond what the calling role permits. The threat model is therefore "compromised server widens what the role already permits to the server", which is bounded by the role envelope and the ancestor chain.

### 10.4 Default-deny on envelope-less MCP servers

The default-deny rule (N7-T-03) prevents the most common deployment-error attack: an organization installs a skill that names an internal MCP server, the server ships without an `ENVELOPE.md`, and the operator does not notice. Without the rule, the skill's call into the server would silently fall through with full authority. With the rule, the call is refused unless the operator explicitly opts in through a runtime override (`pact/04` N4-32). The audit anchor at HIGH severity makes the opt-in observable.

### 10.5 Cross-spec citation versioning

Per `eatp/00-suite-conformance.md@v1.2` §3, downstream specs cite this spec at its current version `pact/05-envelope-schema.md@v1.7`. Amendments to D8, the C1 reconciliation table, or the §5 mapping table MUST emit a follow-up amendment-issue listing every citing spec for re-validation. The v1.1 erratum amended the §3.6 authoring schema (B1) and the §4.2 C1 reconciliation table (B2); the natural downstream citer, PACT-04 (McpGovernanceEnforcer), has been re-pinned to `@v1.1` and re-validated (its ordinal-comparison inheritance is unaffected — PACT-04 v1.0.1). The v1.2 erratum states the direction of ceiling comparison in §4.2; its citing specs and the verdict on each are listed in §0.1.1. The v1.3 amendment (§0.1.2) changes none of D8, that table or the §5 rules. The v1.4 amendment (§0.1.3) leaves D8 and that table unchanged, and amends N7-T-03 (§5.5) and the row of the §5 mapping table that follows it. The v1.5 amendment (§0.1.4) leaves D8 and both tables unchanged. Per *Paired specifications* in `interoperability/shared-hook-contract.md@v1.2`, PACT-04 and `interoperability/02-mcp-transports.md@v1.6` co-evolve against the shared hook contract. The v1.6 amendment (§0.1.5) leaves D8 and both tables unchanged, and amends N7-FI-05 and N7-FI-06 (§7.4, §7.5). The v1.7 amendment (§0.1.6) leaves D8 and both tables unchanged, and adds N7-S-04.

## 11. Cross-references

- PACT (Hong, 2026f), [PACT-Core-Thesis.md](https://github.com/terrene-foundation/publications/blob/main/PACT-Core-Thesis.md) — three-layer envelope architecture (§5.2), monotonic tightening (§5.3), five constraint dimensions (§5 table), classification levels (§6.2), EATP record mapping (§5.7). The suffix `f` disambiguates the PACT thesis. PACT was promoted to a ratified Foundation standard on 2026-06-21; the `f` key is retained from its pre-promotion publication for citation continuity (a=CARE, b=EATP, c=CO, d=COC, e=Constrained Organization, f=PACT). The unsuffixed `(Hong, 2026)` is reserved for the foundational _Constraint Theater_ paper and MUST NOT be used for PACT.
- CARE Core Thesis (Hong, 2026a), [CARE-Core-Thesis.md](https://github.com/terrene-foundation/publications/blob/main/CARE-Core-Thesis.md) — Mirror Thesis and Human-on-the-Loop pattern that `force_install` instantiates.
- EATP Core Thesis (Hong, 2026b), [EATP-Core-Thesis.md](https://github.com/terrene-foundation/publications/blob/main/EATP-Core-Thesis.md) — trust lineage chain; this spec inherits delegation lineage semantics for the D8 ancestor chain.
- `eatp/02-trust-lineage-chain.md@v0.9` — delegation lineage chain referenced by N7-FI-01(b).
- `eatp/07-conformance.md@v0.11` — conformance level taxonomy.
- `eatp/08-algorithm-identifier.md@v1.5` — D1, D2a/b/c/d, D3 inherited for all signed records; D2d (§4.5) governs a pre-registry-form chained parent.
- `eatp/09-tiered-audit-dispatcher.md@v1.7` — D4 inherited for audit emission paths; tier set (`safety`, `delegation`) referenced for install records.
- `eatp/11-posture-store.md@v1.5` — D5 inherited for `effective_posture` lookup at install time.
- `pact/01-accountability-grammar.md@v1.2` — N1-A-05, the stable identifier carried beside an address (N7-FI-03).
- `pact/02-operating-envelope.md@v1.2` — N2-EE-01a, an envelope that is missing or lapsed (N7-V-06).
- `interoperability/02-mcp-transports.md@v1.6` — pre-invocation hook surface for transitive `mcp:<server-name>` composition (N7-T-01).
- `interoperability/schemas/constraint-envelope.schema.json@v1.1` — canonical on-wire envelope schema; this spec compiles `ENVELOPE.md` to instances of this schema.
- `eatp/00-suite-conformance.md@v1.2` — the conformance levels (§5), the citation rule (§3) and the migration schedule (§4).
- RFC 2119, RFC 8174 — normative keyword conventions.
- RFC 8785 — JSON Canonicalization Scheme (JCS).
- ISO 8601 — Date and time format used by `force_install_expires_at` and timestamps.
- ISO 4217 — Currency codes used by `Financial.currency`.

## 12. Appendix A — Worked example: external SKILL.md to ENVELOPE.md

This appendix is non-normative. It illustrates the §5 mapping in the auto-generation case.

**Input — `SKILL.md` (external author)**:

```yaml
---
name: github-pr-summarizer
permissions:
  - bash:git status
  - bash:git log
  - read_file:./
  - network:api.github.com
  - env:read:GITHUB_TOKEN
---
A skill that summarizes recent commits on the current branch.
```

**Output — auto-generated `ENVELOPE.md`**:

````yaml
---
envelope_version: "1.0"
skill_id: "external/github-pr-summarizer"
skill_version: "0.1.0"
author: "external"
pact_compatibility: "pact-1.0"
generated: true
description: "A skill that summarizes recent commits on the current branch."
companion_skill: "./SKILL.md"
---

## Financial

```yaml
{}
````

## Operational

```yaml
allowed_operations:
  - "bash:git status"
  - "bash:git log"
  - "read_file"
denied_operations:
  - "bash:rm -rf"
  - "bash:rm -rf /"
  - "bash:rm -rf /*"
  - "bash:dd if="
  - "bash:mkfs"
  - "bash:mkfs.ext4"
  - "bash:>/dev/sda"
  - "bash:fdisk"
  - "bash:shutdown"
  - "bash:reboot"
  - "bash:halt"
scope: "workspace:./"
```

## Temporal

```yaml
{}
```

## Data Access

```yaml
max_classification: "C3"
allowed_data_sources:
  - "workspace:./"
  - "env:GITHUB_TOKEN"
```

## Communication

```yaml
allowed_channels:
  - "https"
allowed_recipient_hosts:
  - "api.github.com"
external_communication_requires_approval: true
```

````

The two `bash:git ...` exact commands are in the §5.3 read-only well-known set, so no Data Access escalation is needed for them. However, `env:read:GITHUB_TOKEN` matches the `*_TOKEN` heuristic in §5.1 and escalates `Data Access.max_classification` to `C3`. The compile path injects the floor list per N7-O-01 even though the skill only requests two exact `bash:` commands; the rule is conservative because the ingest tool cannot prove that future versions of the skill will not request `bash:*`.

**Compiled wire instance** (the I-1 demonstration: the `ENVELOPE.md` above compiled to a `constraint-envelope.schema.json` instance, so the C3→`internal` mapping step is shown end to end, not merely asserted). Using the corrected §3.6 field names and the §4.2 mapping (`scope`; `max_classification: C3 → internal`):

```json
{
  "dimensions": {
    "operational": {
      "allowed_operations": ["bash:git status", "bash:git log", "read_file"],
      "denied_operations": [
        "bash:rm -rf",
        "bash:rm -rf /",
        "bash:rm -rf /*",
        "bash:dd if=",
        "bash:mkfs",
        "bash:mkfs.ext4",
        "bash:>/dev/sda",
        "bash:fdisk",
        "bash:shutdown",
        "bash:reboot",
        "bash:halt"
      ],
      "scope": "workspace:./"
    },
    "data_access": {
      "max_classification": "internal",
      "allowed_data_sources": ["workspace:./", "env:GITHUB_TOKEN"]
    },
    "communication": {
      "allowed_channels": ["https"],
      "allowed_recipient_hosts": ["api.github.com"],
      "external_communication_requires_approval": true
    }
  }
}
````

The authored `C3=SECRET` lands as wire `internal` under the corrected §4.2 mapping, and the engine (per N7-C-02) treats it at PACT ordinal 3 regardless of `internal`'s apparent schema-array rank. `allowed_recipient_hosts` compiles to the **canonical** `communication.allowed_recipient_hosts` field (promoted into `constraint-envelope.schema.json` at v1.1) — it is no longer carried as a reverse-DNS `additionalProperties` extension. Per N7-Y-03 it is an egress host allowlist; here it bounds the skill's network reach to `api.github.com`.

## 13. Appendix B — Cross-suite inheritance

The following downstream specs MUST cite this spec at version v1.7 (the current version; the v1.1 erratum corrected §3.6/§4.2, the v1.2 erratum corrected the direction of ceiling comparison, v1.3 added N7-V-04a, v1.4 amended N7-T-03, v1.5 added N7-V-06 and N7-V-07, v1.6 amended N7-FI-05 and N7-FI-06, and v1.7 adds N7-S-04, so an earlier pin is stale and MUST be refreshed):

| Downstream spec               | Inherits                                                                                    | Citation                                                  |
| ----------------------------- | ------------------------------------------------------------------------------------------- | --------------------------------------------------------- |
| PACT-04 McpGovernanceEnforcer | D8 (force-install bound), §5 mapping table, §4 reconciliation table, N7-T-03 (default-deny) | `binding D8, §4, §5 from pact/05-envelope-schema.md@v1.7` |

PACT-04 is the primary downstream consumer. Other suite specs (`eatp/08`, `eatp/09`, `eatp/10`, `eatp/11`, `interoperability/02`) are upstream of this spec. PACT-01 and PACT-02 also cite this spec, as do `eatp/09` and `interoperability/02`; see §0.1.1.

```

```
