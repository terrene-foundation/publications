# PACT-06: Governance Telemetry — the figures a board uses to see whether oversight is working

**Status**: Published; v1.2 amendment (supersedes v1.1)
**Version**: 1.2
**Date**: 2026-12-25
**Supersedes**: v1.1 (2026-12-24), v1.0 (2026-12-24)
**License**: CC BY 4.0
**Editor**: Terrene Foundation Standards Working Group
**Inherits**: `binding D1, D3 from eatp/08-algorithm-identifier.md@v1.5` (algorithm identifier and JCS canonical form on every signed snapshot record); `binding D4 from eatp/09-tiered-audit-dispatcher.md@v1.7` (dispatcher-mediated emission, tier model, retention); the signed layout of an Audit Anchor and the profile conventions of `eatp/02-trust-lineage-chain.md@v0.9` Element 5 (B-0 to B-7)
**Composes with**: `pact/04-mcp-governance-enforcer.md@v1.12` (the `pact_verdict` and `pact_held_resolved` anchors this spec counts), `pact/02-operating-envelope.md@v1.2` (the bypass anchors and limits, and the pass-through determination), `pact/05-envelope-schema.md@v1.7` (the envelope dimensions and the `pact_force_install` anchor), `pact/01-accountability-grammar.md@v1.2` (addresses and stable identifiers)

> **Implementation status.** Nothing specified here is implemented in any Foundation artefact. No statement in this document reports shipped behaviour.

---

## 0. Conventions

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** in this document are to be interpreted as described in RFC 2119 and RFC 8174.

Conformance levels referenced by this spec follow `eatp/07-conformance.md@v0.11` and the suite-level taxonomy of `eatp/00-suite-conformance.md@v1.2`: **Compatible-Legacy**, **Conformant**, **Complete**.

Every cross-spec citation in this document is version-pinned. Any amendment to a cited binding MUST emit an amendment-issue naming this spec for re-validation, per the suite cross-spec amendment discipline (`eatp/09-tiered-audit-dispatcher.md@v1.7` §10).

### 0.1 Where every fixed value comes from

This specification fixes numbers. **None of them rests on deployment evidence, because there are no deployments.** The table separates values *derived* from a normative clause or a published thesis figure from values that are *design judgment*. Read this table before relying on a threshold.

| Value | Where it appears | Provenance |
| --- | --- | --- |
| 10% held-rate calibration floor | N6T-H-05 | **Derived from a thesis figure that itself has no evidence.** PACT Core Thesis v1.0 §12.1: *"Initial deployments should target at least 10% of agent actions generating held events, as a calibration check."* The thesis offers no derivation, no data, and no deployment behind it. This spec makes the figure **measurable**; it does not make it **evidenced**, and MUST NOT be cited as validating it. |
| `HOLD_RESOLUTION_DEADLINE` default 4 h | N6T-T-02; fixed by `pact/04` N4-34 | **Design judgment.** Anchored on PACT Core Thesis v1.0 §9's Tier-1 emergency-bypass duration ("up to 4 hours") on the reasoning that a hold a supervisor cannot clear inside the shortest sanctioned emergency window is already an operational failure. That is an analogy, not a measurement. |
| `HOLD_RESOLUTION_DEADLINE` range [15 min, 72 h] | N6T-T-02; fixed by `pact/04` N4-34 | **Design judgment**, upper bound anchored on §9's Tier-3 ceiling (72 h, beyond which §9 declares the situation "not emergency"). Lower bound is judgment alone. |
| `BYPASS_MAX_PER_WINDOW` defaults: 2 per beneficiary, 10 per approver | N6T-B-04; fixed by `pact/02` N2-EB-01b | **Design judgment. No basis of any kind.** PACT Core Thesis v1.0 §9 states only that "Rate limiting prevents bypass from becoming a governance workaround" — no value, no window, no counting unit. The numbers are guesses, chosen so that the sentence can be enforced. |
| `BYPASS_WINDOW` default 30 d, range [7 d, 90 d] | N6T-B-04; fixed by `pact/02` N2-EB-01b | **Design judgment.** The 90-day ceiling is the one non-arbitrary edge: it matches the `verify` tier's 90-day retention (`eatp/09`@v1.7 §4.1), beyond which the underlying anchors may be compacted. |
| Standard windows 7 d / 30 d / 90 d | N6T-C-05 | **Design judgment**, with the 90-day ceiling derived from `verify`-tier retention as above. |
| Reporting period of 30 days for people figures | N6T-C-05 | **Design judgment.** It is short enough to act on and leaves most supervisors with several holds to count. |
| Smallest group of 5 people; no one person above half, no two above four-fifths; smallest cell of 2 | N6T-U-04 | **Design judgment.** With five, a member who knows their own figure still faces four others. No calibrated value exists. A deployment may set a larger group and never a smaller one. |
| Cadence: daily (deployment), weekly (subtree), quarterly (board) | N6T-E-01, N6T-R-01 | **Design judgment.** The quarterly board cadence tracks ordinary board meeting rhythm, not any Foundation clause. |
| `MIN_DENOMINATOR` default 20 | N6T-C-07 | **Design judgment.** A rate over a handful of events is noise; 20 is a round number chosen to be visibly arbitrary rather than falsely precise. |
| The `governance` tier and its 7-year retention | N6T-E-02 | **Design judgment on structure, derived on retention.** `eatp/09`@v1.7 §4.1 permits deployment-defined tiers; 7 years matches the retention the same section assigns `safety`, `delegation` and `recovery`. The choice of a new tier over `delegation` is judgment, and §13 gives the alternative. |
| No Foundation value for any bound on a supervisor's figures | N6T-O-04 | **Deliberate refusal.** There is no evidence for where a warning should begin. The deployment declares its own bounds, because it holds the context. |

### 0.2 Amendment summary (v1.2)

A MINOR amendment. It changes what is counted. No metric, snapshot member or fixture changes.

| Change | Text in v1.1 | Text in v1.2 |
| --- | --- | --- |
| **U1** (a call with its answers) | Every verdict counted as an action. On MCP 2026-07-28 each answer that a client gives to a tool's question is a new call with a verdict of its own, so one action counted several times and the hold rate looked too low. | A verdict that only led to a question does not count (N6T-C-03, *A call with its answers*). The formulas of N6T-H-01, N6T-H-03 and N6T-H-04 name governed actions and not verdict anchors. New vector TV12. |

**What an existing deployment must do.** Nothing, where no tool asks the client for input. Otherwise it counts as N6T-C-03 now says, from the start of its next reporting period.

**What earlier figures mean.** They are not recomputed, and no snapshot is rewritten. In a snapshot made under v1.1, `zone.auto_approved`, `zone.flagged` and the total may include calls that only led to a question. Its hold rates are therefore the same as under v1.2, or lower. The snapshot does not show how many such calls there were. A report that compares or adds figures from both sides of the change MUST say so and give its date.

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). Citing specs requiring re-validation:
`eatp/02-trust-lineage-chain.md`. The hold rate and the ratio of `pact/02` N2-DR-06 and N2-DR-07 count the same actions (N6T-H-03).

### 0.3 Amendment summary (v1.1)

A MINOR amendment, released with `pact/01` v1.2 and `pact/02` v1.2, which answer two requests of §10. No metric, vector,
snapshot member or fixture changes.

| Change | Text in v1.0 | Text in v1.1 |
| --- | --- | --- |
| **T1** (who sees one supervisor's figures) | N6T-U-02 said that a role with compliance clearance sees the same three figures as the supervisor's own supervisor. | That role receives counts that name nobody, as `pact/02` N2-DR-08 now requires. The supervisor's own supervisor also sees the counts behind the three figures and the fields passed through. |
| **T2** (requests that are answered) | I-7 asked for a change to `pact/02` N2-DR-08, and I-10 for a change to `pact/01` N1-R-07. | Both rows are deleted. `pact/02` N2-DR-08a has the systems refuse a series, and `pact/01` N1-R-07 gives bridge totals and the number of approvers beyond capacity. |

**What an existing deployment must do.** Apply `pact/01` v1.2 and `pact/02` v1.2. Close any view that shows a compliance
role one supervisor's figures. No snapshot is rewritten.

**Citations read again on 2026-12-24.**

- `pact/01-accountability-grammar.md` `@v1.1` → `@v1.2`. **Reviewed against** v1.2. **Basis:** N1-R-07 is **changed**, and §14 describes it as it now stands. N1-A-04, N1-A-05, N1-G-07a, N1-R-06, N1-V-09 and N1-V-17 are unchanged.
- `pact/02-operating-envelope.md` `@v1.1` → `@v1.2`. **Reviewed against** v1.2. **Basis:** N2-DR-08 is **changed**, and T1 follows it. N2-DR-04 now gives the index on demand to the supervisor alone; the determination it has kept for each field, which §2.5 and N6T-P-04 use, is unchanged. N2-DR-06 and N2-DR-07 now compute over a closed reporting period for every use but the supervisor's own view, and N2-DR-08 takes that period from this specification, so N6T-U-02 and N6T-C-05 agree with it. N2-DR-09 now says who receives an alert; its default for the hold rate, which N6T-O-04 cites, is unchanged. N2-DR-01, N2-DR-02, N2-DR-05, N2-EB-01 and N2-EB-01b are unchanged. N2-DR-08a now limits the counts of N2-EB-01b to deciding who must approve the next grant, and N6T-B-04 already bars a count for any role from a snapshot.
- `pact/05-envelope-schema.md` `@v1.5` → `@v1.6`. **Reviewed against** v1.6, which changes what the force-install ledger answers (N7-FI-05) and ends an expired grant even where the envelopes cannot be read (N7-FI-06). **Basis:** this specification counts `pact_force_install` anchors (N7-FI-03) and does not query the ledger. N7-FI-03, N7-C-02, vector V3 and the profiles of §6.6.1 are unchanged.
- `pact/04-mcp-governance-enforcer.md` `@v1.8` → `@v1.9`. **Reviewed against** v1.9. **Basis:** no anchor gains or loses a member, and N4-13a, N4-22, N4-27, N4-28, N4-30, N4-34 to N4-38 and B-8 are unchanged. N4-25 is **changed**: an action whose forced install has expired unreconciled is now `Blocked` while the engine is unavailable. N6T-H-01 counts such a verdict in `zone.blocked`, and not in `approved_unevaluated`, by the zone and code it carries.
- `eatp/08-algorithm-identifier.md` `@v1.3` → `@v1.4`. **Reviewed against** v1.4, which does not count a Foundation-run witness for an adoption marker (D2c). **Basis:** a snapshot takes only D1 and D3, which are unchanged.
- `eatp/09-tiered-audit-dispatcher.md` `@v1.5` → `@v1.6`. **Reviewed against** v1.6. **Basis:** N9-D-01, N9-D-02, N9-R-02, N9-S-01, the tiers of §4.1, the receipts of §4.4 and the export of §7 are unchanged. D4 is **changed** in which witness counts (N9-G-06). §13 says that at Complete an outside witness attests the global anchor, which stays true, and that witness cannot be the Foundation's.

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). Citing specs requiring re-validation:
`eatp/02-trust-lineage-chain.md`.

**Citations read again on 2026-12-25.**

- `eatp/02-trust-lineage-chain.md` `@v0.6` → `@v0.7`. **Reviewed against** v0.7, which says how an anchor's signature is made and written (B-7(i)) and what `lineage_hash` covers (B-7(j)), and closes the signed members of Genesis, Delegation, Constraint Envelope and Capability Attestation records that carry its new format marker (LR-1 to LR-7). **Basis:** Element 5 B-0 to B-7, the older names of B-6 and the profile conventions are unchanged. A snapshot is an Audit Anchor, so its signature and `lineage_hash` follow B-7(i) and B-7(j). No clause here gave another form.
- `eatp/07-conformance.md` `@v0.9` → `@v0.10`. **Reviewed against** v0.10, which names SIG-1 to SIG-5 of `eatp/08`, and B-7(j) and the format marker of `eatp/02`, at Levels 1 and 2. **Basis:** this specification cites it for the names of the conformance levels, which are unchanged.
- `eatp/08-algorithm-identifier.md` `@v1.4` → `@v1.5`. **Reviewed against** v1.5, which says what an Ed25519 signature covers, how it is checked and how it is written (§3.5, SIG-1 to SIG-5), adds three error codes and vectors V10 to V12, and has D2a read the date of a Genesis Record from `created`. **Basis:** a snapshot takes D1 and D3, which are unchanged. SIG-1 to SIG-3 now say how it is signed.
- `eatp/09-tiered-audit-dispatcher.md` `@v1.6` → `@v1.7`. **Reviewed against** v1.7, which applies the signature rules of `eatp/08` §3.5 to receipts and global anchors (§3.2, §5.2), lets an export carry the lineage object (N9-X-01) and adds V13. **Basis:** N9-D-01, N9-D-02, N9-R-02, N9-S-01, the tiers of §4.1, the receipts of §4.4, D4 and what §7 allows an export to be used for are unchanged.

**Citations read again on 2026-12-25.**

- `pact/04-mcp-governance-enforcer.md` `@v1.9` → `@v1.10`. **Reviewed against** v1.10, which defines invalidation events as the list in item 2 of N4-19 and cites version 1.1 of the hook contract. **Basis:** no anchor gains or loses a member. N4-7, N4-8, N4-8a, N4-10, N4-11, N4-13a, N4-21 to N4-23, N4-25, N4-27, N4-28, N4-30, N4-34 to N4-38 and B-8 are unchanged.
- `pact/05-envelope-schema.md` `@v1.6` → `@v1.7`. **Reviewed against** v1.7, which has a tool that issues or compiles an envelope refuse a limit name that the schema does not define (N7-S-04), limits N7-Y-01 to extension keys, and says whom a change to an ancestor's envelope reaches (§6.6.1). **Basis:** N7-FI-03, N7-C-02, vectors V3, V6 and V7 and the profile of `pact_force_install` (§6.6.1) are unchanged. The new code of N7-S-04 is on `pact_skill_install_rejected`, which no metric counts.

**Citations read again on 2026-12-25.**

- `eatp/02-trust-lineage-chain.md` `@v0.7` → `@v0.8`. **Reviewed against** v0.8, which fixes the form in which a party proves that it holds a key (KP-1 to KP-6), has a delegator obtain that proof before it names a new key in a marked delegation (KP-5), lets `delegate_key` name the key of an agent that signs only such proofs, and says who may issue a Capability Attestation for an agent (LR-7, *Who may attest*). **Basis:** Element 5 B-0 to B-7, the older names of B-6 and the profile conventions are unchanged. A snapshot is an Audit Anchor, and a possession proof is none.
- `eatp/07-conformance.md` `@v0.10` → `@v0.11`. **Reviewed against** v0.11, which has Level 1 make and check possession proofs as `eatp/02` KP-1 to KP-5 state, and has Levels 1 and 2 apply *Who may attest* of its LR-7. **Basis:** this specification cites it for the names of the conformance levels, which are unchanged.

**Citations read again on 2026-12-25.**

- `eatp/02-trust-lineage-chain.md` `@v0.8` → `@v0.9`. **Reviewed against** v0.9, which lists the profile of `caller_refusals` and the new versions of `eatp/06`, `pact/04` and `interoperability/02` in the table after B-0 and under *Profiles*. **Basis:** Element 5 B-0 to B-7, the older names of B-6 and the profile conventions are unchanged. `caller_refusals` records no governed action, and no figure here counts it.
- `pact/04-mcp-governance-enforcer.md` `@v1.10` → `@v1.11`. **Reviewed against** v1.11, which has the client's answers and the messages of a server on stdio evaluated (N4-3, §4.2), adds the value `input_required` of `result_status` (N4-11), has a kept result checked each time it is given (N4-14), and has an approval recorded only after the transport has answered (N4-10). **Basis:** N6T-C-03 is **affected in substance**. It counts verdict anchors. On MCP 2026-07-28 a call in which the server asks the client something is a new call for each answer, so it gives several verdicts and counts as several governed actions. Rates of such deployments are lower for that reason, and are not to be compared with those from an older revision without saying so. Anchors for messages carry `parent_verdict_anchor_hash` on stdio too, and stay outside every count. The later check of N4-14 issues no verdict anchor and no result record. An access record of `pact/03` that follows it is not a governed action. N4-7, N4-8, N4-8a, N4-13a, N4-21 to N4-23, N4-25, N4-27, N4-28, N4-30, N4-34 to N4-38 and B-8 are unchanged.

**Citations read again on 2026-12-25.**

- `pact/04-mcp-governance-enforcer.md` `@v1.11` → `@v1.12`. **Reviewed against** v1.12, which lets a deployment limit the open holds of each agent (N4-44, `hold_limit_reached`) and recommends that the person who decides is told when another call of the same agent is equal (§10.3). **Basis:** a call refused for the limit counts in `zone.blocked` and in the total, by the zone it carries. It is no hold, so a limit that is reached lowers the hold rates. It has no `gradient_owner` and enters no figure counted by supervisor (N6T-C-02). N4-7 now has one exception, which N4-44 states, and Shadow figures stay apart (N6T-C-04). N4-8, N4-8a, N4-11, N4-13a, N4-21 to N4-23, N4-25, N4-27, N4-28, N4-30, N4-34 to N4-38 and B-8 are unchanged, except that N4-30 names the limit among the cases without a gradient.

---

## 1. Scope

A board that relies on people to oversee AI systems needs to know three things. Is anything being held for a person at all? Are the people who decide able to keep up? Is authority being widened around them? The PACT Core Thesis asks for the figures that would answer, and does not define them:

1. §12.1 sets a calibration expectation, *"at least 10% of agent actions generating held events"*, with no denominator, scope or window.
2. §5.4 states that detecting gradient dereliction *"requires monitoring the ratio of auto-approved to held actions per supervisor"*.
3. §9 requires emergency bypass to be rate limited, with no counting unit.
4. §12.9(1) states that envelope dereliction is detected *"only through governance dashboards that surface 'pass-through' envelopes"*.

The published PACT standards define parts of this. `pact/02` defines the hold rate, the ratio of auto-approved to held actions, pass-through and the bypass limits. `pact/04` defines the holds, their deadlines and their outcomes. This specification gathers them into five metrics that a board can read. It adds what those standards leave open: the event population, the windows, the signed record, the report, and the limits on use.

**The figures describe the oversight, not the people doing it.** The records behind them say what named roles decided. The same records could be turned into a running score of each supervisor. Supervisors who know that is happening write what is safe, and the record stops being evidence. The board therefore receives figures for the organisation and counts of how many supervisors are at a bound. It does not receive a figure for any one of them (§2.6).

**In scope.**

- The normative definition of each metric: numerator, denominator, and the exact event population each draws from.
- The counting unit, the aggregation keys, and the time windows over which each is computed.
- What a conformant implementation MUST emit, at what cadence, in what record form, and to which audit surface.
- What a board-facing governance report MUST contain, and what it MUST NOT contain.
- What the figures may be used for, who may see a figure about one person, and what a system MUST refuse.
- The conformance vectors that decide whether an implementation computes these metrics correctly.

**Out of scope.**

- **What a board should do with the numbers.** No threshold in this spec triggers an action, and no metric value is a verdict. Deciding that a held rate of 3% means that limits are too wide, or that a hold release rate of 0.98 means that holds are being waved through, is **governance judgment exercised by accountable humans** — it depends on the organisation, the risk appetite, the sector, and the regulator. This specification supplies the instrument and refuses to supply the reading. The single exception is a **flag** (N6T-H-05) that records the thesis's own 10% figure as a labelled, informational marker; the flag asserts a comparison, not a conclusion.
- **Enforcement action on any metric.** No metric here blocks, holds, or revokes anything. The one rate limit with an enforcement consequence (bypass cap exceeded ⇒ approval escalates one tier) belongs to `pact/02-operating-envelope.md@v1.2` N2-EB-01b, and N6T-B-05 only counts it.
- **Presentation.** Dashboards, charts, report layout, and delivery channel are implementation-defined. This spec defines the record, not the rendering.
- **Amendments to any other specification.** §10 lists what this one needs from others. This document MUST NOT be read as amending them.
- **Cross-deployment comparability.** Two deployments' held rates are not comparable, because the denominator (what counts as a governed action) depends on the deployment's enforcement surface coverage. This spec makes a rate *reproducible within a deployment over time*; it makes no benchmarking claim.
- **Privacy and employment law.** §2.6 fixes what the systems refuse. What the law allows, requires or compels is a matter for legal advice in each jurisdiction.
- **How well an individual oversees.** An organisation that needs to know assesses the person openly, for that purpose, and not from these records.

---

## 2. The measurement model

### 2.1 The event population

Every metric in this spec is computed from records that published specifications already require. This spec introduces **no new observation point** in the enforcement path. The members named are those of the published profiles.

| Metric input | Source record, and the members read | Defined by |
| --- | --- | --- |
| Verdict (one per governed action, every zone) | `pact_verdict`: `zone`, `mode`, `reason.code`, `reason.bounds`, `gradient_owner`, `gradient_owner_stable_id`, `agent_id`, `role_address`, `role_stable_id`, `bypass_grant_hashes`, `first_verdict_anchor_hash`, `parent_verdict_anchor_hash`, `hold_deadline`, `hold_final_deadline`; the anchor's `timestamp` and `signer_delegate_id` | `pact/04`@v1.12 **N4-30**, §6.3.1 |
| A call that only led to a question | `pact_tool_result`: `verdict_anchor_hash`, `result_status`; the anchor's `timestamp` | `pact/04`@v1.12 **N4-11**, §6.3.2 |
| Hold resolution | `pact_held_resolved`: `resolution`, `verdict_anchor_hash`, `gradient_owner`, `gradient_owner_stable_id`, `decided_at` | `pact/04`@v1.12 **N4-13a**, **B-8** |
| The person in charge of a hold, used only to apply N6T-U-04 | `pact_held_resolved`: `deciding_principal_sd` and its disclosure; `pact_role_occupied` and `pact_acting_designated`: `role`, `acceptance` | `pact/04`@v1.12 **B-8**; `pact/01-accountability-grammar.md@v1.2` **N1-V-17** |
| A missed deadline that did not end the hold | `pact_hold_escalated`: `verdict_anchor_hash`, `expiry_behaviour`, `held_reason`, `reviewer_role_stable_id` | `pact/04`@v1.12 **N4-35**, **N4-37** |
| Emergency bypass | `pact_emergency_bypass`: `bypass_tier`, `beneficiary`, `authorised_by`, `granted_at`; `pact_emergency_bypass_refused`: `error_code`, `requested_expires_at`; `pact_bypass_rate_limit_exceeded`: `count_reached` | `pact/02-operating-envelope.md@v1.2` **N2-EB-01**, **N2-EB-01b**, §13.2.1 |
| Widening by install override | `pact_force_install`: `installer_role_stable_id`, `installed_at` | `pact/05`@v1.7 **N7-FI-03**, §6.6.1 |
| Pass-through | Not an anchor: the per-field determination an implementation retains for each supervisor and report | `pact/02-operating-envelope.md@v1.2` **N2-DR-01**, **N2-DR-02**, **N2-DR-04** |
| Lost detail | `tier_compacted` and `tier_purged`: `range_start`, `range_end` | `eatp/09`@v1.7 §4.4 |
| A changed parameter | `pact_telemetry_parameter_changed` | §8.1 |

**Older anchors.** An anchor signed before `eatp-record-1` keeps its bare name, such as `held_resolved`. A reader MUST count both names (`eatp/02-trust-lineage-chain.md@v0.9` B-6). An older verdict anchor has no subtype and is recognised by the content N4-30 requires. An anchor without `principal_ref` MUST NOT count towards a figure for one principal (B-4 of that specification). In this specification it counts at deployment scope only, and in no count of supervisors.

**Holds outside MCP.** Where `verdict_anchor_hash` on a `pact_held_resolved` anchor names a `verify_outcome` anchor, the action was not evaluated by a PACT-04 enforcer. It is outside every rate in this document, numerator and denominator alike. Such resolutions MUST be counted as `resolution.outside_mcp`.

> **N6T-C-01 (no new observation point)**: A conformant implementation MUST compute every metric in this specification from the records above, with the members named there. It MUST NOT introduce a parallel telemetry path that observes governed actions outside the audit-anchor surface. **Why:** a metric computed off a side channel can diverge from the audit record without either being wrong on its own terms, and the audit record is the one an investigator will read. One surface, one truth.

> **N6T-C-02 (whose gradient bound the decision)**: A count of supervisors at a bound requires knowing **whose gradient bound each decision**. `gradient_owner` and `gradient_owner_stable_id` on `pact_verdict` and `pact_held_resolved` say so (`pact/04`@v1.12 **N4-30**, **B-8**). An implementation MUST group by the stable identifier, so that moving a role does not split its figures (`pact/01-accountability-grammar.md@v1.2` N1-A-05). Both are `null` where no gradient was evaluated, as on an availability hold, and such anchors enter no figure that is counted by supervisor. Holds with reason `vacancy-deadline-expired` MUST be counted in class `held.other`, because the escalation target decides them (`pact/01` N1-V-09). **Why:** without an owner, a deployment can see that holds are being waved through and cannot see whether that is one part of the organisation or all of it.

### 2.2 Counting unit

> **N6T-C-03 (the counting unit is the verdict anchor)**: The unit of a "governed action" is **one `pact_verdict` anchor** emitted under `pact/04`@v1.12 N4-30, in every zone, including `AutoApproved`. Two kinds of `pact_verdict` are not a further action and MUST NOT be counted in any numerator or denominator: one that carries `first_verdict_anchor_hash`, which re-holds an action or refuses its confirmation (N4-10), and one that carries `parent_verdict_anchor_hash`, which covers one frame of a streamed call that its parent covers as a whole. Nor is a `pact_tool_result` anchor (N4-11), or a `pact_held_resolved` anchor (N4-13), which resolves the action that its `verdict_anchor_hash` names.
>
> **A call with its answers.** Where a tool asks the client for input, the answer can come as a new call with a verdict of its own. The call and its answers are one action, and the last call counts for all. A `pact_verdict` MUST NOT be counted where all of these hold:
>
> - its `zone` is `AutoApproved` or `Flagged`;
> - a `pact_tool_result` names it in `verdict_anchor_hash`, has `result_status` `input_required`, and has a `timestamp` no later than `window_end`;
> - its `reason.code` is not `engine_unavailable_fail_audited`, and it has no `bypass_grant_hashes`.
>
> A verdict `Held` or `Blocked` always counts, and so does an approval that nothing evaluated or that was given under an emergency bypass. Otherwise a question could hide one of them.

> **N6T-C-04 (Shadow mode is counted separately, never merged)**: An anchor emitted in Shadow mode (`pact/04`@v1.12 N4-7, with `mode` `Shadow`) MUST NOT contribute to any enforced-mode metric. Every metric that counts verdicts is emitted twice where both modes are in use: once over Strict-mode anchors (the enforced value) and once over Shadow-mode anchors. Metrics of resolutions and deadlines are emitted for Strict mode only, because Shadow mode pauses nothing (`pact/04` §3.8). The record tells the two apart by `mode` (§8.1); a report adds the suffix `.shadow` to the name. A snapshot that merges them is non-conforming. **Why:** a Shadow-mode hold held nothing. Merging lets a deployment running mostly in Shadow report a healthy held rate while no action was ever actually paused — controls on paper, reported as controls at work.

### 2.3 Windows

> **N6T-C-05 (standard windows and the reporting period)**: Figures come in two kinds, and §8.1 marks each.
>
> - **System figures** count what agents did, how the limits classed it, and what the enforcement points recorded. They MUST be computed over rolling windows that close at the snapshot instant. The standard set is **7 days, 30 days, and 90 days**. All three MUST be emitted at deployment scope, and at least the 30-day window at subtree scope. A deployment MAY emit other windows for system figures. It MUST NOT substitute one for a standard window.
> - **People figures** count what people did with the holds that reached them. They MUST be computed once for each **reporting period**. Reporting periods last 30 days and follow one another without a gap or an overlap. A people figure MUST NOT be emitted for any other window, or a second time for the same period.
>
> A window or period holds the anchors with a `timestamp` after `window_start`, up to and including `window_end`.
>
> **Why two kinds:** rolling windows overlap. Two of them, one day apart, give the figures of that one day by subtraction, and everyone knows who was on duty.

> **N6T-C-06 (windows longer than the source tier's retention)**: The `verify` tier retains 90 days and is compactable (`eatp/09`@v1.7 §4.1). A window longer than the retention of the tier its source anchors live on MUST NOT be computed by re-reading anchors. It MUST be computed by composing snapshots already emitted, and the result MUST set `basis` to `composed`. Only snapshots whose windows are contiguous and do not overlap may be composed. Numerators are added, denominators are added, and the ratio is computed from the sums. A `duration`, a stock metric and a count of supervisors MUST NOT be composed. Where one part is `withheld`, the composed figure is `withheld`.
>
> A metric computed over a range that has been compacted MUST set `basis_degraded` to `true` and name the compacted sub-ranges, which are those of the `tier_compacted` and `tier_purged` receipts (`eatp/09`@v1.7 §4.4). Where an end of a receipt's range is `null`, that end is not known. It MUST be copied as `null`, and the range MUST be treated as open at that end. **Why:** after compaction the chain still verifies and the individual verdicts are gone. A 12-month rate recomputed from a 90-day tier is a number nobody can derive, and nothing in the output shows it. Adding daily snapshots of a 30-day window counts most actions many times.

### 2.4 Scopes

> **N6T-C-07 (scopes, and the small-denominator rule)**: A snapshot has one of two scopes. **Deployment** covers everything. **Subtree** covers a role and all roles beneath it, by the `role_address` recorded on the anchor, compared at a segment boundary as `pact/01-accountability-grammar.md@v1.2` N1-A-04 requires. No snapshot covers one supervisor, one agent or one role. Subtrees MUST NOT overlap, and each is subject to N6T-U-04. A figure about one supervisor exists only in the view of N6T-U-02.
>
> A system figure whose denominator is below `MIN_DENOMINATOR` (default **20**; configurable in [5, 500]) MUST still be emitted, with its numerator, its denominator and `low_confidence` set to `true`. A people figure is emitted in the same way unless N6T-U-04 withholds it. A withheld figure MUST appear as `withheld`, never as zero and never as a gap. **Why:** a reader who is not told that a figure is missing takes the silence for good news.

> **N6T-C-08 (every emitted rate carries its numerator and denominator)**: A metric value MUST NOT be emitted as a bare ratio. Numerator, denominator, and the ratio MUST all be present. **Why:** a bare ratio cannot be re-aggregated (0.10 over 10 actions and 0.10 over 10,000 do not average), cannot be audited against the anchor set, and cannot be told from a division that never had a denominator. The one exception is a figure that N6T-U-04 withholds, whose terms are withheld with it.

> **N6T-C-09 (zero denominator is `undefined`, never zero)**: When a denominator is zero the metric MUST be emitted with `value: undefined` and `denominator: 0`. It MUST NOT be emitted as `0.0`, omitted, or defaulted. N6T-U-04 applies first: where no hold of a class ended in the period, the people figures over its resolutions are `withheld`. Where holds ended and nobody decided any of them, `hold_release_rate` and the times are `undefined`, and the other figures are emitted if they meet that clause. **Why:** a deployment where nothing ran and a deployment where nothing was ever held are opposite conditions that both produce an empty numerator. Emitting `0.0` makes the first look like the second — and makes a system that is switched off report as a system with no violations.

### 2.5 What published records cannot show

Published records cannot support four figures that a reader might expect. A report MUST NOT present an estimate in their place.

| Figure | What is missing | What this specification does |
| --- | --- | --- |
| The share of a window that a surface spent in Strict mode, in Shadow mode or PACT-disabled | `mode` is recorded for each action and not for a period. No published anchor records a change of mode, or the start and end of a PACT-disabled interval | Not given. The snapshot gives the verdicts in each mode, the longest gap without a verdict, and the disabled intervals that the deployment declares (N6T-E-04). Request I-5 |
| The actions executed under a `force_install` | `force_install_ledger_ref` is on a verdict only where the call went to a server without an envelope | Not given. `actions_under_bypass` covers emergency bypass only (N6T-B-02). Request I-6 |
| `force_install` by approver or by tier | The anchor names the installer. It names no approver and has no tier | Not given (N6T-B-01) |
| The class of a hold whose verdict anchor has been compacted | `reason` is copied to `pact_held_resolved` only where the hold expired | Counted as `resolution.unclassified` and left out of the rate (N6T-O-02) |

*Questions to a client.* Three limits remain in N6T-C-03. On an older MCP revision, and in a task, an answer arrives while the call is open. Its verdict has no mark that tells it from that of another call, so each such answer still counts as an action, and the hold rate is lower for it. A held call whose tool then asks a question counts, and so does the call that brings the answer, which may be held again, because no record joins the two. A call whose question is never answered does not count at all, although its record stays. The same holds for a tool that acts first, asks and gets no answer, so the figures rest on tools that ask before they act. Such a tool raises the hold rate, and an unanswered call that was `Flagged` is missing from `zone.flagged`. For the window that `coverage` reports, its Strict verdicts minus the denominator show how many verdicts were left out, for every cause, and the report SHOULD give that number.

Two more figures are computable with a limit that a report MUST state. `bypass_grant_hashes` shows that a grant was in force, not that the action needed it. Pass-through cannot be recomputed from anchors, which carry only the hash of an envelope, so it rests on the determination that `pact/02-operating-envelope.md@v1.2` N2-DR-04 has the implementation retain.

### 2.6 What the figures may be used for (N6T-U)

> **N6T-U-01 (the purpose is recorded, and what it allows)**: Every snapshot MUST carry `purpose`, and its value is always `control-operation`. That means: to see whether holds, limits and exemptions work, and to change limits, thresholds, staffing or the spread of holds where they do not. A view under N6T-U-02 carries the same purpose. The purpose MUST NOT be widened afterwards.
>
> A figure of this specification MUST NOT be used for the performance, ranking, appraisal, pay, promotion, discipline, dismissal or redundancy of any person, or as evidence in a decision on one of these. The record of **one particular action** may be used to establish who authorised or accepted that action, including in a proceeding about it. Where it is, the person MUST be shown what was relied on, with what concerns only others removed, and their objection and its outcome MUST be kept with the record, outside its signed bytes.
>
> **Why:** the anchors have to say who decided, or nobody is accountable for a decision. Adding them up by person is a different use, and it changes what people write down.

> **N6T-U-02 (who may see a figure about one person)**: An implementation MUST give each supervisor a **view** of their own figures: the holds they received, the bound on that number, their hold rate, ratio of auto-approved to held actions and pass-through, and every people figure of §8.1, with the anchors behind each. The view covers the 30 days that end when it is opened. It is computed when it is opened. It is not an emission: it MUST NOT be signed, stored or sent, and earlier periods MUST NOT be offered. A supervisor MUST be able to say in it that more is reaching them than they can consider, and that statement MUST be delivered to their own supervisor.
>
> Nobody else sees a people figure about an identifiable supervisor. The supervisor's own supervisor sees three figures, with their counts and the fields passed through, and no others, because `pact/02-operating-envelope.md@v1.2` **N2-DR-08** requires them to: the hold rate, the ratio of auto-approved to held actions, and pass-through. These describe the limits the supervisor has set. A role with compliance clearance receives counts that name nobody, as that clause states. Each such viewing MUST be for the purpose of N6T-U-01, MUST cover only the last reporting period that has closed, and MUST be shown to the supervisor concerned. A rolling view would give one day's figures by subtraction. No board report and no snapshot contains any of them.
>
> **What this costs.** The three figures still single out one person, and a person who looks at each period can write them down. N2-DR-08a has the systems refuse a series, and no system can refuse the notes.

> **N6T-U-03 (the systems refuse, and nobody can switch that off)**: The systems that hold the snapshots, the anchors counted here and the views MUST refuse the following to every user, including whoever holds or administers them:
>
> - a list, count, rate, duration or score of one identifiable person's decisions, except in a view under N6T-U-02;
> - a ranking or comparison of identifiable people, or a series of their figures over time;
> - an export of any of these, or a link from them to a record used for a purpose N6T-U-01 excludes.
>
> A name MAY be released for one particular action, on a recorded reason other than interest in the person. Standing and bulk releases MUST be refused. An export of a range of anchors under `eatp/09-tiered-audit-dispatcher.md@v1.7` §7 is allowed only to verify the chain, to watch the security of the systems, or to meet a legal duty. It MUST be logged, and MUST NOT be filtered or grouped by person. This clause binds the system that receives it. People working on an open hold may see who is handling it. The values for each person that a computation needs MUST be discarded when the snapshot is made, except those that another published clause requires to be kept.
>
> The refusal MUST NOT be a setting. No one, including the board, may approve an exception. Every refusal, release and viewing MUST be logged where the holder cannot alter it. At least once in each reporting period, someone using the holder's highest permission MUST ask for a list of one supervisor's decisions, a ranking of supervisors and an export of either. All three are to be refused, and the date and the result MUST appear in the board report. A disclosure compelled by law is outside this clause, MUST be limited to what is compelled, and MUST be logged.
>
> **Why:** a policy against misuse holds for as long as the person who gains from breaking it chooses to keep it.

> **N6T-U-04 (small groups)**: Whatever the size of the group, a figure MUST NOT be emitted where someone who knows who was on duty could work out one person's figure from it, alone or together with any figure already emitted, for this period or an earlier one. At the least:
>
> 1. **Group.** A people figure needs at least `min_people` people, five or more, who had charge of the holds it counts. The person in charge of a hold is the occupant of the role in `gradient_owner`. Where that is `null`, it is the person who decided the hold, from the disclosure of `deciding_principal_sd`, or else the occupant of the reviewer role on its last `pact_hold_escalated` anchor. One occupant of two roles is one person, and `BOD` is not counted as one. Where none of these identifies the person for every hold counted, the figure is withheld (§10, I-9).
> 2. **Share.** No one person had charge of more than half of the holds counted, and no two together of more than four-fifths. Two people who hold nearly everything can each work out the other's figure from their own.
> 3. **Subtree.** No figure of either kind is emitted for a subtree unless it holds at least `min_people` supervisors whose gradients set the verdicts counted, and rule 2 holds for those verdicts.
> 4. **Subtraction.** Rules 1 to 3 also apply to what is left when the figures of any emitted subtrees are taken from those of the deployment. Where what is left would fail, subtree figures are withheld until it does not. The deployment figure is withheld last.
> 5. **Bounds.** A change to a bound or to `min_people` takes effect at the start of the next reporting period. A figure withheld for one period is not supplied later.
>
> 6. **All or none.** `hold_release_rate`, `timeout_resolution_rate`, the five outcomes and the times are computed from the same resolutions. If one of them is withheld for a class of hold, a scope and a period, all of them are, with the same reason. Otherwise the outcomes would give back the rate. An `undefined` figure is not a withheld one. This rule does not reach `hold_state`, `hold_deadline_missed`, `holds_open` or any system figure.
>
> Where `hold_state` gives `none` for deadlines missed or for holds open, the deployment's `hold_deadline_missed.governance` or `holds_open.governance` is `0` and is not withheld, because it says nothing more.
>
> The general rule does not withhold a system figure of the deployment, or a figure of zero or a rate of 1 that meets rules 1 to 4. A rate of 0 or 1 does say the same thing of everyone in the group.
>
> **Why a figure is withheld.** A withheld figure or count MUST carry `withheld_reason`. It is the first of these that applies: `owner-unknown` or `too-few` (rule 1), `concentrated` (rule 2), `subtraction` (rule 4). `concentrated` tells the board that most of the work falls on one or two people.
>
> **What is never withheld.** The deployment snapshot that closes a reporting period MUST carry `hold_state`. For governance holds it says `none` or `some` for each of three things: holds that expired in the period, deadlines missed in the period, and holds open at `computed_at`. It gives no number and no subtree. **In a deployment with one supervisor, this describes that one person, and nothing here can hide it.** The board still needs it. An unanswered hold means that the control did not work, and a board that is told only `withheld` cannot tell that from a quiet month. The statement says that something happened, and not how often or why. N6T-U-01 forbids using it to judge the person.
>
> **Counts of supervisors.** The snapshot that closes a reporting period MUST give, for each measure in the second table of §8.1, how many of the supervisors counted are at or beyond the bound. The number is given exactly only where at least two are at or beyond it and at least two are not. Otherwise the snapshot says `under-2` or `all-but-under-2`. A count needs at least `min_people` supervisors, and is withheld for a subtree where subtraction would give a count that breaks this rule.
>
> **In an organisation with fewer than five supervisors**, the board receives every system figure and no people figure. The report MUST say so. It MUST give instead the date and result of a test in which a hold was raised on purpose and followed to its end. It does not say who decided it. `hold_state` is still given.
>
> **Why:** an average over one or two people is a personal record without the name. The numbers are design judgment (§0.1). They reduce what can be inferred and do not remove it (§13).

> **N6T-U-05 (what follows a breach)**: Where a figure was used for a purpose N6T-U-01 excludes, or a refusal of N6T-U-03 failed, the deployment MUST NOT claim conformance until the way it happened is closed, the test of N6T-U-03 has been passed again, and any decision that relied on the figure has been set aside or made again by someone who has not seen it. The board and each person concerned MUST be told what was used and for what. **Why:** a prohibition that nothing follows is a request.

---

## 3. Metric 1 — Held rate (N6T-H)

**One line:** the proportion of governed actions that were paused for a human decision, counted separately for actions held on governance grounds and actions held because the enforcement machinery was unavailable.

### 3.1 The zone distribution is the primitive

> **N6T-H-01 (zone distribution)**: For each scope and window, a conformant implementation MUST emit the full **zone distribution** — the count of governed actions (N6T-C-03) in each of `AutoApproved`, `Flagged`, `Held`, `Blocked`, and the total. Every rate in this section is derived from that vector, and the vector MUST be emitted alongside the derived rates. **Why:** PACT Core Thesis v1.0 §12.1 asks for a held rate and §5.4 asks for an *auto-approved-to-held ratio*; both come from one distribution.
>
> **Approved without evaluation.** Where the engine is unavailable, a deployment in FailAudited mode approves the action anyway, with `reason.code` `engine_unavailable_fail_audited` (`pact/04`@v1.12 **N4-25**). Such a verdict counts in `zone.auto_approved`. An implementation MUST also emit `approved_unevaluated`, the number of `AutoApproved` verdicts with that code, and it MUST appear beside `zone.auto_approved` wherever that is shown. **Why:** nothing looked at these actions. Shown only as approvals, an outage reads as a well-tuned gradient.

### 3.2 The split that makes the rate mean anything

> **N6T-H-02 (governance holds and availability holds are different metrics)**: The `Held` count MUST be partitioned into three disjoint classes that together cover it, and the partition MUST be emitted. The class is decided by `reason.code` first:
>
> - **`held.availability`** — a hold produced by the enforcement machinery failing rather than by the envelope binding. This class is exactly the holds whose `reason.code` is `middleware_timeout` (`pact/04`@v1.12 §4.3), `fail_audited_escalated_to_held` (**N4-27**, **N4-28**) or a code of the **N4-21** enumeration, of which `engine_unavailable_held` (**N4-23**) and `transport_drop` can appear on a hold.
> - **`held.governance`** — any other hold whose `reason.bounds` is not empty, so that it names a bounding dimension of the effective envelope (**N4-8**). This is a hold produced by the governance configuration: the action approached or crossed a constraint the organisation set.
> - **`held.other`** — every remaining hold, for example `vacancy-deadline-expired`. It MUST be emitted with a count for each code.
>
> An implementation MUST NOT infer the class from severity, tier, or timing. A `pact_fail_audited_deployment_escalation` anchor is not a verdict and is not counted as a hold.
>
> **Why:** §12.1's calibration check asks whether the organisation's limits are doing work. An unstable engine produces holds at any rate. Without the split, a deployment whose engine keeps failing reports a 20% held rate and passes the check while its envelopes constrain nothing.

> **N6T-H-03 (governance held rate)**: `held_rate.governance = held.governance / total_governed_actions`, over the scope and window, counting Strict-mode anchors only (N6T-C-04). For one supervisor this is the hold rate `H(S)` of `pact/02-operating-envelope.md@v1.2` N2-DR-06, and the two MUST agree over the same period. An action in N2-DR-06 and N2-DR-07 is one governed action as N6T-C-03 counts it. The denominator is **every** governed action in scope (N6T-C-03), in all four zones, including `Blocked` — a blocked action was governed, and excluding it would inflate the rate in exactly the deployments that block most.

> **N6T-H-04 (availability held rate, and the auto-approve ratio)**: `held_rate.availability = held.availability / total_governed_actions` and `held_rate.other = held.other / total_governed_actions` MUST be emitted alongside.
>
> `auto_approve_to_held_ratio = AutoApproved / held.governance` is the ratio `A(S)` of `pact/02-operating-envelope.md@v1.2` N2-DR-07, and the one PACT Core Thesis v1.0 §5.4 names. It says something only for one supervisor, because a deployment-wide value averages one gradient away among many. It is therefore computed only in the views of N6T-U-02, and MUST NOT appear in a snapshot or a board report. What the board receives in its place is the number of supervisors whose `held_rate.governance` is at or below `held_rate_low_percent` (N6T-U-04). That count includes a supervisor whose gradient holds nothing. Where `held.governance` is zero the ratio is `undefined` per N6T-C-09.

### 3.3 The calibration flag

> **N6T-H-05 (calibration floor flag)**: When `held_rate.governance` at **deployment** scope over the **30-day** window is below **0.10**, the snapshot MUST set `below_calibration_floor: true`. It MUST carry the code `pact-thesis-12.1-no-deployment-evidence` in `calibration_basis` (§8.1), and whatever displays the flag or the figure MUST display the literal provenance string: *"0.10 is the target stated in PACT Core Thesis v1.0 §12.1. It has no deployment evidence behind it."* The flag is informational. It MUST NOT gate, block, or alter any enforcement behaviour, and an implementation that treats it as a control is non-conforming.
>
> **Why the sentence is required:** the figure appears next to numbers that are measured, and will be read as a threshold the Foundation has validated. It is one unsourced sentence in a thesis. The signed code travels with the figure, so a display that drops the sentence can be shown to have dropped it. The sentence itself stays out of the signed bytes, which hold codes and not prose (`eatp/02` *Names of people*).

---

## 4. Metric 2 — Hold release rate (N6T-O)

**One line:** of the holds a human actually decided, the proportion the human resolved by letting the action proceed — reported as a two-sided signal, because a hold that is always approved and a hold that is always refused are both holds that nobody needed to think about.

### 4.1 The outcomes

> **N6T-O-01 (resolution outcome enumeration)**: The `resolution decision` field that `pact/04`@v1.12 **N4-13a** requires is the member `resolution` of `pact_held_resolved` (**B-8**), and its five values are those the owning clause fixes. They are repeated here for reading only:
>
> | Outcome | Meaning |
> | --- | --- |
> | `approved` | A human with authority resolved the hold by permitting the action; it resumed under N4-10 against the originally-captured envelope. |
> | `declined` | A human with authority resolved the hold by refusing the action; it was aborted. |
> | `modified` | A human with authority permitted a different action. The held action did not execute; the substitute was evaluated as a new action. |
> | `expired` | No human resolved the hold before `HOLD_RESOLUTION_DEADLINE` (N6T-T-02); the action was refused (N6T-T-03). |
> | `withdrawn` | The action was abandoned by its initiator, or its principal's authority lapsed, before any human decision. |
>
> **Why it matters here:** a hold release rate is a ratio over these outcomes. Two implementations that recorded free text would produce figures that cannot be compared.

### 4.2 Definition

> **N6T-O-02 (hold release rate)**: `hold_release_rate = approved / (approved + modified + declined)`, over `pact_held_resolved` anchors in scope and window whose originating verdict anchor, found by `verdict_anchor_hash`, was in class `held.governance` (N6T-H-02). It is a people figure: it is emitted for the deployment and for subtrees, and shown to a supervisor for themselves (§2.6).
>
> `expired` and `withdrawn` are **excluded from both terms** — neither is a human decision, and counting an expiry as a refusal would make an ignored queue look rigorous. `expired` is the numerator of Metric 3, and N6T-O-05 requires the two metrics to travel together.
>
> A resolution is kept for 7 years and its verdict anchor for as little as 90 days, and `held_reason` is copied to the resolution only where the hold expired. An implementation MUST therefore classify each resolution while its verdict anchor is still kept. A resolution that cannot be classified MUST be counted as `resolution.unclassified` and MUST NOT enter either term.
>
> Resolutions of holds in class `held.availability`, and of holds in class `held.other`, such as those made during a vacancy, are excluded from the hold release rate. Each class MUST be reported as its own distribution of the five outcomes. **Why:** an action held because the policy engine was down met no limit, so approving it releases none. Mixed in, engine downtime would look like permissive supervision.

### 4.3 Direction — both tails are warnings

> **N6T-O-03 (two-sided reporting is REQUIRED)**: The hold release rate MUST be reported with its distance from **both** bounds, and the report MUST NOT present it as a metric to be minimised. Both tails carry a documented failure mode:
>
> - **Near 1.0 — approval without deliberation.** Every hold is waved through. `pact/04`@v1.12 §10.3 names this directly: an adversary who triggers many holds exhausts the supervisor's attention budget, producing rubber-stamp approvals. A hold that is always approved is a delay, not a control.
> - **Near 0.0 — the hold is not doing the job the gradient assigned it.** Either the gradient is mis-tuned and is holding a class of action that should have been auto-approved or blocked outright, or the hold surface has become a refusal channel where the envelope should have been narrowed instead. Either way the remedy is in the limits, not in the person deciding.
>
> **When a notice is raised.** A report MUST raise a low notice where the rate is at or below the low bound of the band declared under N6T-O-04, and a high notice where it is at or above the high bound. The comparison is exact: `100 × approved` against the bound times the denominator. The report MUST raise the same notices where two or more supervisors are at or beyond a bound (N6T-U-04), because the rate for a group can sit inside the band while its members are at both ends. Where no band is declared, the report MUST say so, and the notices on the rate are raised at exactly 0 and exactly 1. A rate that is `undefined` or `withheld` raises none. A rate with `low_confidence` raises its notice with that flag beside it. The notice says which bound was reached. It is not a finding about any supervisor (N6T-R-04).
>
> A snapshot MUST emit `hold_release_rate`, its numerator, its denominator, and the resolution distribution across all five outcomes of N6T-O-01. A report that shows only the rate is non-conforming.

> **N6T-O-04 (no Foundation threshold; the deployment declares its own bounds)**: This specification defines **no** value for any bound on a supervisor's figures. An implementation MUST NOT ship, suggest or pre-fill one, except the default that `pact/02-operating-envelope.md@v1.2` N2-DR-09 recommends for the hold rate, and MUST NOT attach a colour or a pass/fail marker to these figures. The deployment MUST declare each of the following before its first report under N6T-R-01, as whole numbers:
>
> | Bound | Meaning |
> | --- | --- |
> | `hold_release_low_percent`, `hold_release_high_percent` | the band of the hold release rate, with 0 ≤ low < high ≤ 100 |
> | `holds_per_supervisor_high` | the number of holds in a reporting period that one supervisor can be expected to consider |
> | `timeout_rate_high_percent` | the share of holds ending by timeout that calls for attention, from 1 to 100 |
> | `held_rate_low_percent` | the share of actions held, below which limits may be doing no work, from 0 to 99 |
> | `pass_through_high_percent` | the share of a role's envelopes that narrow nothing, from 1 to 100 |
>
> The body that receives the report declares them, or a position that body names. They MUST NOT be declared or changed by a supervisor they are applied to, or by anyone beneath that supervisor. They are parameters in force (N6T-E-03), so each declaration or change is recorded and disclosed (N6T-R-03). **Why:** where a warning should begin depends on what fraction of actions the deployment holds, and why. The Foundation does not know that, and a default would be obeyed as its position. The deployment does know, and `holds_per_supervisor_high` is where a board says how much review it is willing to call oversight.

> **N6T-O-05 (hold release rate never travels alone)**: A snapshot or report carrying `hold_release_rate` MUST carry `timeout_resolution_rate` (§5) for the same scope and window. **Why:** the two are jointly gameable and individually meaningless. Any hold release rate can be reached by leaving the inconvenient holds to expire. Only the pair shows whether the queue was worked.

---

## 5. Metric 3 — Timeout-resolution rate (N6T-T)

**One line:** the proportion of holds that ended because a clock ran out rather than because a person decided — the measure of oversight that exists on paper and not in the queue.

### 5.1 The deadline

> **N6T-T-01 (a hold MUST have a deadline)**: The deadline is `hold_deadline` on the `pact_verdict` anchor, with a final one in `hold_final_deadline`, both required by `pact/04`@v1.12 **N4-34**. This specification adds no field. A hold whose verdict anchor carries no deadline does not conform to that clause. It MUST be counted as `holds_without_deadline` and MUST NOT be left out of the other counts.
>
> **Why:** without a deadline, an unresolved hold has no terminal state, so the denominator of every resolution metric is open-ended and a hold that is never answered is indistinguishable from one answered slowly.

> **N6T-T-02 (`HOLD_RESOLUTION_DEADLINE`)**: The interval from the hold to `hold_deadline`. Its default of **4 hours** and its range of **[15 minutes, 72 hours]** are those of `pact/04`@v1.12 **N4-34**. The configured value, and any change to it during a reporting window, MUST appear in the board report (N6T-R-03). Both the default and the range are **design judgment** (§0.1): §0.1 says what each is modelled on.

> **N6T-T-03 (expiry is fail-closed)**: Expiry follows `pact/04`@v1.12 **N4-35**: a missed deadline never executes the action, and the final deadline refuses it. The hold then ends in one `pact_held_resolved` anchor with `resolution` `expired` (**B-8**), which this metric counts. It is not the only way to miss a deadline. Where the deployment has chosen `escalate` or `continue`, a hold can miss every deadline but the last and still end in a decision. Each miss is a `pact_hold_escalated` anchor (**N4-37**). It is not a resolution and MUST NOT be counted as one. Each MUST be counted in `hold_deadline_missed`, by the class of `held_reason`. The holds still waiting MUST be counted in `holds_open`: those with no `pact_held_resolved` anchor at `computed_at`, by class. **Why:** without these two, a queue in which every first deadline is missed reports a timeout rate of zero.

### 5.2 Definition

> **N6T-T-04 (timeout-resolution rate)**: `timeout_resolution_rate = expired / (approved + modified + declined + expired + withdrawn)`, over resolutions of holds in class `held.governance` (N6T-H-02), in scope and period. The denominator is **all five** outcomes, wider than the hold release rate's, because the question is what share of the whole queue ended with no decision. It is a people figure (§2.6).
>
> Snapshots MUST also emit the **median and 90th-percentile time-to-resolution** over `approved`, `modified` and `declined` resolutions of the same holds. The time runs from the `timestamp` of the first verdict anchor, which `verdict_anchor_hash` names, to `decided_at`. A re-hold does not restart the clock. A resolution whose verdict anchor is no longer kept MUST be left out and counted in `time_to_resolution.unmeasured`. **Why the times are required:** a low timeout rate with a 3-hour median against a 4-hour deadline is a queue that one bad afternoon will break, and the rate alone cannot show that.

---

## 6. Metric 4 — Bypass rate (N6T-B)

**One line:** how often authority was widened beyond the approved envelope, by either of the two routes that allow it.

### 6.1 What counts as a bypass

> **N6T-B-01 (the widening-event population)**: Two primitives in the published standards widen authority rather than narrowing it, and both are counted:
>
> - **`emergency_bypass`** — the tiered temporary envelope expansion of PACT Core Thesis v1.0 §9, recorded as `pact_emergency_bypass` (`pact/02-operating-envelope.md@v1.2` N2-EB-01, §13.2.1).
> - **`force_install`** — the install-time override of `pact/05`@v1.7 §7, which the same spec (§7.5) describes as *"the PACT pattern for emergency-bypass auto-expiry"*. Its anchor is `pact_force_install` (N7-FI-03, §6.6.1). It names the installing role and no approver.
>
> Counts MUST be emitted **separately by primitive** and **jointly** as `widening_events`. **Why jointly:** a deployment that hits an emergency-bypass cap can obtain the same widening through `force_install` at install time, and a report that counts only the first sees an organisation that has stopped bypassing.

> **N6T-B-02 (counting unit is the grant, not the action)**: One bypass activation is **one** event, regardless of how many actions execute under it. The count of actions executed while an emergency bypass was in force MUST be emitted as a separate metric, `actions_under_bypass`: the governed actions whose `pact_verdict` carries a non-empty `bypass_grant_hashes` and that were allowed, or held and then `approved`. It MUST be described as actions taken while a grant was in force, because the member does not show that the action needed the grant. No published member gives the same figure for `force_install` (§2.5). **Why:** the two answer different questions — how often the envelope was set aside, and how much happened while it was. One 72-hour Tier-3 bypass covering four hundred actions is one decision and four hundred actions under wider limits.

> **N6T-B-03 (tier and refusal are counted)**: Emergency-bypass counts MUST be broken down by `bypass_tier`, the tier of `pact/02-operating-envelope.md@v1.2` N2-EB-01. That clause permits no bypass over 72 hours. A request for longer MUST be counted as `bypass_refused_tier4`: a `pact_emergency_bypass_refused` anchor whose `error_code` is `bypass-duration-exceeds-tier` and whose `requested_expires_at` is more than 72 hours after the anchor's `timestamp`. The same code also covers a shorter request that exceeds its own tier, which MUST be counted separately. Neither may appear in any grant count. **Why:** a refusal is not a grant, and an implementation that counts requests rather than grants reports a bypass rate that rises when the control works.

### 6.2 The rate limit

> **N6T-B-04 (`BYPASS_MAX_PER_WINDOW` and `BYPASS_WINDOW`)**: `bypass_rate` is an absolute count of grants in the window, not a ratio. The limits, their defaults and their ranges are those of `pact/02-operating-envelope.md@v1.2` **N2-EB-01b**: 2 grants per beneficiary, 10 per approver, over 30 days, keyed on `beneficiary.stable_id` and `authorised_by.stable_id`. That clause has the implementation keep the count for each role in order to apply the limit. A snapshot gives the totals, and MUST NOT give a count for any role. A role that reaches a limit appears as one act, under N6T-B-05. The limits govern emergency bypass; `force_install` has none.
>
> The defaults are **design judgment with no evidence whatsoever** (§0.1). A deployment SHOULD set them from its own risk appetite and MUST record the values it used in every board report (N6T-R-03).

> **N6T-B-05 (cap exceeded ⇒ escalate one tier, never deny outright)**: A grant that would take a count above its limit needs approval one tier higher and emits `pact_bypass_rate_limit_exceeded`, both under `pact/02-operating-envelope.md@v1.2` **N2-EB-01b**; above Tier 3 it goes to `BOD`. This specification adds no anchor. Each such anchor MUST be counted, its hash MUST be listed in the snapshot (`rate_limit_event_hashes`), and it MUST appear in the board report (N6T-R-02).
>
> **Why escalation rather than refusal:** an emergency bypass exists for real emergencies. A hard cap that denies the fourth genuine emergency in a month turns a governance control into a risk to operations. Raising the approver costs more as use grows, and does not block a real need.

---

## 7. Metric 5 — Pass-through envelopes (N6T-P)

**One line:** the share of delegated envelopes that narrow nothing.

### 7.1 What "narrows nothing" means

> **N6T-P-01 (per-dimension pass-through)**: A child envelope is **pass-through on dimension d** exactly when `P(S,C,d) = 1.0` under `pact/02-operating-envelope.md@v1.2` **N2-DR-02**: no field of `d` is tighter for the report `C` than for the supervisor `S`, judged field by field under **N2-DR-01**. This specification defines no second test, so the figure and the `pact_envelope_dereliction_detected` anchor (**N2-DR-05**) cannot disagree. N2-DR-02 uses *pass-through ratio* for the share of **fields** passed through in one envelope. This specification counts **envelopes**, and calls its figure `pass_through_envelope_share`.
>
> An **absent** dimension block in the child is pass-through on that dimension (N2-DR-01), and so is a dimension that neither party constrains (N2-DR-02). Omitting a dimension is not neutrality; it is a decision to add no constraint.
>
> Classification comparison uses the PACT-canonical ordinal per `pact/05`@v1.7 **N7-C-02**, never the schema array position. **Why:** the array order contradicts the PACT order (`C1→restricted` at schema index 3, `C2→confidential` at index 2), so a comparison by position reads a real narrowing as a widening. TV7 tests it.

> **N6T-P-02 (envelope-level pass-through)**: An envelope is a **pass-through envelope** when it is pass-through on **all five** dimensions — it narrows nothing anywhere.

> **N6T-P-03 (the share, and the per-dimension vector that must accompany it)**: `pass_through_envelope_share = pass_through_envelopes / total_child_envelopes` over the scope. A conformant implementation MUST also emit the **per-dimension vector** `pass_through_envelope_share.<dimension>` for each of the five dimensions. **Why the vector is not optional:** the realistic dereliction is not an envelope that narrows nothing at all — that is conspicuous. It is an envelope that narrows Financial (visible, easy, audited) and passes through Data Access, Communication, Temporal and Operational. The all-five share scores that envelope as governed. The vector shows four dimensions at 100% pass-through, which is the finding.

### 7.2 Stock, not flow

> **N6T-P-04 (a stock metric, plus its churn)**: Unlike Metrics 1–4, which count events in a window, the pass-through share is computed over the **standing envelope set at the snapshot instant**. The snapshot MUST record `computed_at` and `envelope_set_digest`, the hash of the JCS form of the sorted array of the hashes of the envelopes counted. A conformant implementation MUST additionally emit, over the standard windows, the **flow**: the count of child envelopes created in the window and the pass-through share *of those*, from the determination made when each was written (`pact/02-operating-envelope.md@v1.2` N2-DR-04). **Why both:** the stock says what the organisation's delegation structure currently is; the flow says which direction it is moving. A deployment with a 60% stock and a 5% flow is improving. One with a 60% stock and a 90% flow is not.

> **N6T-P-05 (the delegating role is the one counted)**: Where pass-through is counted by role, it MUST be counted for the **delegating** role, which wrote the envelope, and never for the role that received it. The board receives the number of delegating roles at or above `pass_through_high_percent` (N6T-U-04), and not the roles. A role's own figure appears only in the views of N6T-U-02. **Why:** a wide envelope is the act of whoever wrote it. Counting by the receiver puts the finding in front of the wrong person.

---

## 8. Emission (N6T-E)

> **N6T-E-01 (cadence)**: A conformant implementation MUST emit a snapshot at **deployment** scope at least **daily**. Where a deployment reports subtrees, it MUST emit one for each at least **weekly**. It MUST decide which subtrees it reports before a reporting period starts. The snapshot that closes a reporting period also carries the people figures and the counts of supervisors, and MUST be emitted within a day of the period's end. Cadences are design judgment (§0.1). A deployment MAY emit system figures more often and MUST NOT emit any figure less often.

> **N6T-E-02 (the emission surface, and the tier it requires)**: Every snapshot MUST be an Audit Anchor of subtype `pact_telemetry_snapshot` (§8.1), in the signed layout of `eatp/02-trust-lineage-chain.md@v0.9` B-7, enrolled through `AuditDispatcher.dispatch()` per `eatp/09`@v1.7 **N9-D-01**. Direct writes to storage are non-conforming. Its canonical form is that of `eatp/08`@v1.5 D3.
>
> Snapshots MUST be dispatched to a deployment-provisioned tier named **`governance`**, configured append-only, not compactable, with retention of **at least 7 years**. `eatp/09`@v1.7 §4.1 permits deployment-defined tiers; it also requires that a tier neither in the five-tier reference set nor explicitly provisioned be rejected with **`unknown-tier`** (N9-D-02). **Provisioning the `governance` tier is therefore a hard precondition of PACT-06 conformance**: an implementation that emits snapshots before provisioning it will have every dispatch rejected, and MUST treat that rejection as a conformance failure rather than degrading to an unaudited local store.
>
> **Why a new tier rather than reusing `delegation`:** `delegation` is 7-year and not compactable, which is what a board record needs, but its class of event is *"Genesis emission, delegation creation, cascade revocation, dispatcher rotations"* — structural changes to authority. Telemetry snapshots are periodic and voluminous; a daily snapshot stream in that tier would bury the events an investigator looks for there. §13 gives the simpler alternative.

> **N6T-E-03 (snapshot record content)**: A snapshot record MUST carry its `purpose` (N6T-U-01), its scope, `computed_at` and `spec_version`, and for every metric it reports: `metric_id`, `kind`, `window_start`, `window_end`, `numerator`, `denominator`, `value`, `basis` (`direct` | `composed`), `basis_degraded`, `low_confidence` and `mode` (`Strict` | `Shadow`), as §8.1 fixes them. It MUST also carry `parameters_in_force` — the values in effect at `computed_at` of the hold deadlines, the bypass limits and window, `MIN_DENOMINATOR`, `min_people` and the bounds of N6T-O-04 — and `parameter_change_hashes`, the hash of the anchor of each change to one of them within the longest window reported. Each such change MUST be recorded as `pact_telemetry_parameter_changed` (§8.1), and `rate_limit_event_hashes` MUST list the anchor of each limit event in that window (N6T-B-05). `MIN_DENOMINATOR` and `min_people` are declared and changed by the same body as the bounds of N6T-O-04.
>
> A snapshot names no person, no supervisor and no agent. The only roles in it are the root of its subtree and the position that authorised a disabled interval.
>
> **Why the parameters are on the record:** a timeout-resolution rate computed against a 72-hour deadline and one computed against a 15-minute deadline are different quantities wearing the same name.

> **N6T-E-04 (coverage is part of the measurement)**: Every snapshot MUST carry a `coverage` block with two parts that MUST NOT be merged.
>
> - The **measured** part gives, for each enforcement surface in scope, the number of verdicts it signed in Strict mode, the number in Shadow mode, the time of the last one, and the longest time in the window without one, in either mode, with the moment it began. That figure includes the time before the first verdict and after the last. A surface is identified by the `signer_delegate_id` of its verdict anchors. A surface that signed none MUST be listed with zeros, and its longest gap is the whole window.
> - The **declared** part lists each interval in which a surface was PACT-disabled (`pact/04`@v1.12 **N4-22**), with the position that authorised it. Beside each interval the snapshot MUST give the number of verdicts that the surface signed inside it, counted from the anchors.
>
> **What this shows.** A long gap shows that a surface recorded nothing for that time. A declared interval that holds verdicts is contradicted by the record, and a report MUST say so. For every surface the report MUST give the longest gap, whatever its length, and say whether one declared interval covers all of it. This specification sets no length at which a gap is too long.
>
> **What this cannot show.** No published anchor records that a surface was switched off. A gap has the same form whether the surface was off, idle or bypassed. A declared interval is the deployment's own statement. The list of surfaces is a statement too: a surface that never signed a verdict and is missing from the list leaves no trace here. A report MUST NOT give a share of time in Strict mode, in Shadow mode or disabled, and MUST carry these limits beside the block (§2.5).
>
> **Why:** every rate here has a denominator of *observed governed actions*, which is not the same as *actions taken*. Without coverage, a deployment that ran with the enforcer off for three weeks reports the same clean numbers as one that ran governed throughout. With it, the three weeks appear as a gap, whether or not anyone declared them.

### 8.1 Audit Anchor profiles

Each Audit Anchor that this specification requires has the profile below. The clause in the Owner column fixes what must be recorded; the profile fixes how it is written. Every other anchor named in this document is defined by the specification cited beside it.

**How to read a profile.** The layout, the common members and the conventions are those of `eatp/02-trust-lineage-chain.md@v0.9` Element 5: B-0 to B-7 and *Profile conventions*. The tables do not repeat the common members `record_format`, `principal_ref`, `subtype`, `severity`, `verification_level` and `tier`, or, in substrate framing, `alg_id` and `anchor`. `s` is a string, `int` an integer, `b` a boolean, `h` a hash, `t` a time in whole seconds, `c` a commitment, `obj` an object and `[x]` an array of `x`. A type followed by `?` may be `null`, only in the case stated. **ROLE** is an `obj` with `address` `s` and `stable_id` `s`; `BOD` is its stable identifier and the empty address. `outcome` has exactly the members `status` and `result`, both `s`. A severity shown as null is JSON `null`. A *conditional* member is present exactly when its condition holds, and any other member is rejected. An array that is a set is sorted as `eatp/02` states.

**Group AUTH** is `authorised_by` **ROLE** and, where `BOD` acted, `resolution` `obj`: `reference` `s`, a reference in the form of `eatp/02` *Reasons for an override*, never prose; `date` `t`; `recorded_by_sd` `c`, a commitment to the name of the person who recorded the resolution (`pact/01-accountability-grammar.md@v1.2` N1-G-07a). That person is not reported as having decided.

| Subtype | Owner | Tier | Severity | `outcome` status / result |
| --- | --- | --- | --- | --- |
| `pact_telemetry_snapshot` | N6T-E-02, N6T-E-03, N6T-E-04 | `governance` | null | `completed` / `telemetry_snapshot` |
| `pact_telemetry_parameter_changed` | N6T-E-03, N6T-R-03 | `delegation` | null | `completed` / `telemetry_parameter_changed` |

| Subtype | Always | Conditional |
| --- | --- | --- |
| `pact_telemetry_snapshot` | `purpose` `s`, always `control-operation`; `scope_type` `s`: `subtree` or `deployment`; `scope` **ROLE**, the root of the subtree, and `BOD` for a deployment; `computed_at` `t`; `spec_version` `s`; `metrics` `[obj]`, each a **METRIC**; `parameters_in_force` `obj`, with exactly the `int` members `hold_deadline_seconds`, `hold_final_deadline_seconds`, `bypass_max_per_beneficiary`, `bypass_max_per_approver`, `bypass_window_days`, `min_denominator` and `min_people`, and the `int?` members `hold_release_low_percent`, `hold_release_high_percent`, `holds_per_supervisor_high`, `timeout_rate_high_percent`, `held_rate_low_percent` and `pass_through_high_percent`, each `null` until it is declared (N6T-O-04); `parameter_change_hashes` `[h]` and `rate_limit_event_hashes` `[h]`, each empty where none; `coverage` `obj`, a **COVERAGE** | `supervisors_at_bound` `[obj]`, each a **SPREAD**, where the snapshot closes a reporting period; `hold_state` `obj`, a **HOLD-STATE**, where it does so and `scope_type` is `deployment`; `envelope_set_digest` `h`, where a pass-through metric is reported; `below_calibration_floor` `b?`, `null` where the rate is `undefined`, and `calibration_basis` `s`, both where `scope_type` is `deployment` (N6T-H-05) |
| `pact_telemetry_parameter_changed` | `purpose` `s`, always `decision-record`: it shows who changed what, and is used for nothing else; **AUTH**; `parameter` `s`, a member name of `parameters_in_force`; `previous_value` `int?`, `null` on the first declaration of a bound; `new_value` `int`; `effective_at` `t` | none |

**METRIC**

| Member | Type | Content, and when `null` |
| --- | --- | --- |
| `metric_id` | `s` | A name from the table below |
| `kind` | `s` | `ratio`, `count` or `duration` |
| `mode` | `s?` | `Strict` or `Shadow`. `null` where the metric does not count verdicts or resolutions |
| `window_start`, `window_end` | `t?`, `t` | For a people figure, the reporting period. `window_start` is `null` for a stock metric, whose `window_end` is `computed_at` |
| `numerator` | `int?` | `null` for a `duration` and where `value` is `withheld` |
| `denominator` | `int?` | For a `duration`, the number of resolutions measured. `null` for a `count` and where `value` is `withheld` |
| `value` | `s` | A `ratio` is numerator ÷ denominator as a decimal string, rounded half up to four decimal places, without trailing zeros. A `count` is the numerator. A `duration` is in whole seconds. The string `undefined` where the denominator is zero (N6T-C-09), and `withheld` where N6T-U-04 withholds the figure |
| `basis` | `s` | `direct` or `composed` |
| `basis_degraded` | `b` | N6T-C-06 |
| `low_confidence` | `b` | N6T-C-07. Always `false` for a `count` and where `value` is `withheld` |

*Conditional*: `withheld_reason` `s`, where `value` is `withheld`: `owner-unknown`, `too-few`, `concentrated` or `subtraction` (N6T-U-04); `compacted_ranges` `[obj]`, each `start` `t?` and `end` `t?`, `null` only where that end of the receipt's range is `null`, where `basis_degraded` is `true`.

**SPREAD** gives one count of supervisors (N6T-U-04).

| Member | Type | Content, and when `null` |
| --- | --- | --- |
| `measure`, `side` | `s`, `s` | A row of the second table below, with `side` `low` or `high` |
| `window_start`, `window_end` | `t`, `t` | The reporting period |
| `bound` | `int?` | The bound in force for the period. `null` until it is declared |
| `supervisors` | `int?` | How many are counted. `null` where the row is withheld |
| `at_or_beyond` | `s` | A whole number in decimal, `under-2` or `all-but-under-2`; `withheld` where N6T-U-04 withholds the row; `undeclared` where `bound` is `null` |

*Conditional*: `withheld_reason` `s`, as in **METRIC**, where `at_or_beyond` is `withheld`.

**HOLD-STATE** has exactly `expired`, `deadline_missed` and `open`, each `s`, `none` or `some`, for governance holds of the deployment (N6T-U-04).

**COVERAGE** has `window_start` `t` and `window_end` `t`, the longest window reported; `surfaces` `[obj]`, each `surface_id` `s`, `strict_verdicts` `int`, `shadow_verdicts` `int`, `last_verdict_at` `t?`, `null` where it signed none in the window, and `longest_gap_start` `t?` and `longest_gap_seconds` `int?`, both `null` where some verdict anchors of the window are no longer kept; and `declared_disabled` `[obj]`, each `surface_id` `s`, `start` `t`, `end` `t?`, `null` while it continues, `verdicts_signed` `int?`, the verdicts inside that interval, `null` as for `longest_gap_seconds`, and `authorised_by` **ROLE**.

The metric names are a closed list. A deployment that computes others reports them elsewhere, under the limits of §2.6. In the Kind column, S marks a system figure and P a people figure (N6T-C-05).

| `metric_id` | Kind | Numerator | Denominator |
| --- | --- | --- | --- |
| `zone.auto_approved`, `zone.flagged`, `zone.held`, `zone.blocked` | S, ratio | governed actions in that `zone` | all governed actions (N6T-C-03) |
| `approved_unevaluated` | S, count | `AutoApproved` verdicts with `reason.code` `engine_unavailable_fail_audited` (N6T-H-01) | — |
| `held_rate.governance`, `held_rate.availability`, `held_rate.other` | S, ratio | holds in that class (N6T-H-02) | all governed actions |
| `held_other.<code>` | S, count | holds in class `held.other` with that `reason.code` | — |
| `holds_without_deadline` | S, count | holds with no `hold_deadline` (N6T-T-01) | — |
| `hold_release_rate` | P, ratio | `approved` | `approved`, `modified` and `declined`, governance holds only |
| `resolution.approved`, `.modified`, `.declined`, `.expired`, `.withdrawn` | P, ratio | resolutions of governance holds with that `resolution` | all resolutions of governance holds |
| `availability_resolution.` and `other_resolution.`, each with the same five endings | P, ratio | the same, for holds in class `held.availability` and `held.other` | all resolutions of holds in that class |
| `resolution.unclassified`, `resolution.outside_mcp` | S, count | resolutions left out under N6T-O-02 and §2.1 | — |
| `timeout_resolution_rate` | P, ratio | `expired` | all five outcomes, governance holds only |
| `hold_deadline_missed.governance`, `.availability`, `.other` | P, count | `pact_hold_escalated` anchors for holds in that class (N6T-T-03) | — |
| `holds_open.governance`, `.availability`, `.other` | P, count, stock | holds in that class with no resolution at `computed_at` | — |
| `time_to_resolution.median`, `time_to_resolution.p90` | P, duration | — | `approved`, `modified` and `declined` resolutions measured, governance holds only |
| `time_to_resolution.unmeasured` | S, count | such resolutions left out (N6T-T-04) | — |
| `bypass_rate.emergency_bypass`, `bypass_rate.emergency_bypass.tier_1` to `.tier_3` | S, count | `pact_emergency_bypass` anchors | — |
| `bypass_rate.force_install` | S, count | `pact_force_install` anchors | — |
| `widening_events` | S, count | `bypass_rate.emergency_bypass` plus `bypass_rate.force_install` | — |
| `actions_under_bypass` | S, count | N6T-B-02 | — |
| `bypass_refused_tier4`, `bypass_refused_over_tier` | S, count | N6T-B-03 | — |
| `bypass_rate_limit_exceeded` | S, count | `pact_bypass_rate_limit_exceeded` anchors | — |
| `pass_through_envelope_share` and `pass_through_envelope_share.<dimension>` | S, ratio, stock | envelopes that are pass-through, on all five dimensions or on that one | all child envelopes |
| `pass_through_flow` and `pass_through_flow.<dimension>` | S, ratio | the same, for envelopes created in the window | child envelopes created in the window |

In `pass_through_envelope_share.<dimension>` the dimension is spelled as in `eatp/02` *Dimensions and postures*.

The measures of **SPREAD**, counted for each supervisor over the reporting period:

| `measure` | `side` | Bound | At or beyond, for one supervisor |
| --- | --- | --- | --- |
| `hold_release_rate` | `low` | `hold_release_low_percent` | 100 × `approved` ≤ bound × decided holds |
| `hold_release_rate` | `high` | `hold_release_high_percent` | 100 × `approved` ≥ bound × decided holds |
| `holds_per_supervisor` | `high` | `holds_per_supervisor_high` | governance holds under their gradient ≥ bound |
| `timeout_resolution_rate` | `high` | `timeout_rate_high_percent` | 100 × `expired` ≥ bound × resolved holds |
| `held_rate.governance` | `low` | `held_rate_low_percent` | 100 × governance holds ≤ bound × governed actions |
| `pass_through_envelope_share` | `high` | `pass_through_high_percent` | 100 × pass-through envelopes ≥ bound × envelopes they have delegated, at the period's end |

A supervisor for whom the right-hand side counts nothing is not counted for that measure, except for `holds_per_supervisor`, which counts everyone whose gradient set a verdict. Rule 2 of N6T-U-04 does not apply to these counts, because each supervisor counts once. Where more than one reason applies to a count, `too-few` comes first.

A median or a 90th percentile is the nearest-rank value. A percentile of no resolutions is `undefined`.

### 8.2 Fixtures

Each row pins the bytes for one fixed input (`eatp/02` B-3(d)). The text below the table is the native signed object in JCS form, so its UTF-8 bytes are the expected signed bytes, and their SHA-256 is also the anchor's hash. The substrate object holds the same values, placed as `eatp/02` B-7(b) states, with `event_type` `external_side_effect`. The hash of a substrate anchor covers `{"previous_anchor_hash": …, "signed": …}`. An implementation MUST reproduce every value in the framing it uses. Identifiers and repeated-digit hashes are illustrative. The snapshot uses the verdict stream of TV1, in a deployment with one supervisor, and closes a reporting period. Its people figures are therefore withheld. It carries ten metrics and two counts of supervisors to stay short, so it tests the bytes and not completeness. The input to `recorded_by_sd` is the claim `recorded_by`, the value `Example Person` and the salt of bytes `00` to `0f` (`eatp/02` *Names of people*).

| Subtype | Native bytes | Native SHA-256 | Substrate bytes | Substrate SHA-256 | Substrate anchor hash |
| --- | --- | --- | --- | --- | --- |
| `pact_telemetry_snapshot` | 5214 | `1441d139345ca2ee3a68e57109a3276f47f7f17d98b5e120da83eee4fdaa3666` | 5142 | `f169bbf29ab908a8a7b6aae0833f6aa783c02f4a39703ccdb94cba449b3c147e` | `ed2affca9df2dbac2b4e0933013cda8d8b7068914675e1d66f3bf063235e99c3` |
| `pact_telemetry_parameter_changed` | 1072 | `23d6f7dcdebcd1b57189b5152098e7df0b36718ae5a0f86cc5d1ae3e5b5ff4ab` | 1000 | `b519b6c6f83c73874cf19248ee6feafa4abf622e272fba8baba5b417ed209692` | `107937a91abb6a6d575db14c49805682b1a7093938424e024f23a8db48019ff6` |

`pact_telemetry_snapshot`:

```json
{"alg_id":"eatp-v1","event_payload":{"below_calibration_floor":true,"calibration_basis":"pact-thesis-12.1-no-deployment-evidence","computed_at":"2027-01-15T14:32:00Z","coverage":{"declared_disabled":[{"authorised_by":{"address":"D1-R1-D1-R1","stable_id":"role-0104"},"end":null,"start":"2026-12-10T00:00:00Z","surface_id":"delegate:mcp-enforcer-02","verdicts_signed":0}],"surfaces":[{"last_verdict_at":"2027-01-15T14:20:00Z","longest_gap_seconds":54000,"longest_gap_start":"2027-01-02T03:00:00Z","shadow_verdicts":0,"strict_verdicts":100,"surface_id":"delegate:mcp-enforcer-01"},{"last_verdict_at":null,"longest_gap_seconds":2592000,"longest_gap_start":"2026-12-16T14:32:00Z","shadow_verdicts":0,"strict_verdicts":0,"surface_id":"delegate:mcp-enforcer-02"}],"window_end":"2027-01-15T14:32:00Z","window_start":"2026-12-16T14:32:00Z"},"hold_state":{"deadline_missed":"none","expired":"none","open":"some"},"metrics":[{"basis":"direct","basis_degraded":false,"denominator":100,"kind":"ratio","low_confidence":false,"metric_id":"held_rate.availability","mode":"Strict","numerator":4,"value":"0.04","window_end":"2027-01-15T14:32:00Z","window_start":"2026-12-16T14:32:00Z"},{"basis":"direct","basis_degraded":false,"denominator":100,"kind":"ratio","low_confidence":false,"metric_id":"held_rate.governance","mode":"Strict","numerator":8,"value":"0.08","window_end":"2027-01-15T14:32:00Z","window_start":"2026-12-16T14:32:00Z"},{"basis":"direct","basis_degraded":false,"denominator":100,"kind":"ratio","low_confidence":false,"metric_id":"held_rate.other","mode":"Strict","numerator":0,"value":"0","window_end":"2027-01-15T14:32:00Z","window_start":"2026-12-16T14:32:00Z"},{"basis":"direct","basis_degraded":false,"denominator":100,"kind":"ratio","low_confidence":false,"metric_id":"zone.auto_approved","mode":"Strict","numerator":78,"value":"0.78","window_end":"2027-01-15T14:32:00Z","window_start":"2026-12-16T14:32:00Z"},{"basis":"direct","basis_degraded":false,"denominator":100,"kind":"ratio","low_confidence":false,"metric_id":"zone.blocked","mode":"Strict","numerator":4,"value":"0.04","window_end":"2027-01-15T14:32:00Z","window_start":"2026-12-16T14:32:00Z"},{"basis":"direct","basis_degraded":false,"denominator":100,"kind":"ratio","low_confidence":false,"metric_id":"zone.flagged","mode":"Strict","numerator":6,"value":"0.06","window_end":"2027-01-15T14:32:00Z","window_start":"2026-12-16T14:32:00Z"},{"basis":"direct","basis_degraded":false,"denominator":100,"kind":"ratio","low_confidence":false,"metric_id":"zone.held","mode":"Strict","numerator":12,"value":"0.12","window_end":"2027-01-15T14:32:00Z","window_start":"2026-12-16T14:32:00Z"},{"basis":"direct","basis_degraded":false,"denominator":null,"kind":"count","low_confidence":false,"metric_id":"approved_unevaluated","mode":"Strict","numerator":0,"value":"0","window_end":"2027-01-15T14:32:00Z","window_start":"2026-12-16T14:32:00Z"},{"basis":"direct","basis_degraded":false,"denominator":null,"kind":"ratio","low_confidence":false,"metric_id":"hold_release_rate","mode":"Strict","numerator":null,"value":"withheld","window_end":"2027-01-15T14:32:00Z","window_start":"2026-12-16T14:32:00Z","withheld_reason":"too-few"},{"basis":"direct","basis_degraded":false,"denominator":null,"kind":"ratio","low_confidence":false,"metric_id":"timeout_resolution_rate","mode":"Strict","numerator":null,"value":"withheld","window_end":"2027-01-15T14:32:00Z","window_start":"2026-12-16T14:32:00Z","withheld_reason":"too-few"}],"parameter_change_hashes":["sha256:8888888888888888888888888888888888888888888888888888888888888888"],"parameters_in_force":{"bypass_max_per_approver":10,"bypass_max_per_beneficiary":2,"bypass_window_days":30,"held_rate_low_percent":10,"hold_deadline_seconds":14400,"hold_final_deadline_seconds":259200,"hold_release_high_percent":95,"hold_release_low_percent":20,"holds_per_supervisor_high":120,"min_denominator":20,"min_people":5,"pass_through_high_percent":null,"timeout_rate_high_percent":10},"principal_ref":"genesis:example-00","purpose":"control-operation","rate_limit_event_hashes":[],"record_format":"eatp-record-1","scope":{"address":"","stable_id":"bod-0001"},"scope_type":"deployment","severity":null,"spec_version":"1.0","subtype":"pact_telemetry_snapshot","supervisors_at_bound":[{"at_or_beyond":"withheld","bound":20,"measure":"hold_release_rate","side":"low","supervisors":null,"window_end":"2027-01-15T14:32:00Z","window_start":"2026-12-16T14:32:00Z","withheld_reason":"too-few"},{"at_or_beyond":"withheld","bound":95,"measure":"hold_release_rate","side":"high","supervisors":null,"window_end":"2027-01-15T14:32:00Z","window_start":"2026-12-16T14:32:00Z","withheld_reason":"too-few"}],"tier":"governance","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"telemetry_snapshot","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_telemetry_parameter_changed`:

```json
{"alg_id":"eatp-v1","event_payload":{"authorised_by":{"address":"","stable_id":"bod-0001"},"effective_at":"2027-01-15T14:32:00Z","new_value":20,"parameter":"min_denominator","previous_value":30,"principal_ref":"genesis:example-00","purpose":"decision-record","record_format":"eatp-record-1","resolution":{"date":"2027-01-14T00:00:00Z","recorded_by_sd":"sha256:639a7516dc3a8c37487790a368d1bd353411c904131ab702ed1ce61ebe3ae403","reference":"board-resolution-0001"},"severity":null,"subtype":"pact_telemetry_parameter_changed","tier":"delegation","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"telemetry_parameter_changed","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

---

## 9. The board-facing report (N6T-R)

> **N6T-R-01 (cadence and derivation)**: A board-facing governance report MUST be produced at least **quarterly**. It MUST be derived from emitted snapshots (§8), the anchors they cite by hash, and the records of tests, stops and breaches that N6T-R-02 asks for. It MUST NOT recompute any figure from other anchors. **Why:** a figure recomputed at report time can differ from the one signed at the time, with no way to tell which is wrong.

> **N6T-R-02 (required content)**: The report MUST contain, at minimum:
>
> 1. **Is anything held?** The zone distribution with `approved_unevaluated` beside `zone.auto_approved`, and `held_rate.governance`, `held_rate.availability` and `held_rate.other` separately, never combined, over the 30-day and 90-day windows.
> 2. **Are holds decided, and in time?** `hold_state`, always. For each reporting period that closed in the quarter: `hold_release_rate` with `timeout_resolution_rate` (N6T-O-05), the five-outcome distribution for each class of hold, the median and P90 time-to-resolution, `hold_deadline_missed`, `holds_open` and `holds_without_deadline`.
> 3. **Is the load shared, or is it too much?** For the same periods, every count of supervisors at a bound (N6T-U-04), with the bound and any notice of N6T-O-03. Where subtrees are reported, the same figures for each, so that the board can see in which part of the organisation holds pile up.
> 4. **Is authority being widened?** `bypass_rate` for emergency bypass, in total and by tier, with `actions_under_bypass`; `force_install`; refusals; and each `pact_bypass_rate_limit_exceeded` anchor in the period, by hash, with its `count_reached` and its date. The report MUST NOT name the beneficiary or the approver. Opening the anchor to learn either follows N6T-U-03.
> 5. **Do delegated limits narrow anything?** `pass_through_envelope_share` with its per-dimension vector and its flow counterpart (N6T-P-03, N6T-P-04).
> 6. **What did the instrument see?** The `coverage` block (N6T-E-04), with its measured and declared parts shown apart, the longest gap of each surface, any contradiction, and the limits of N6T-E-04 and §2.5.
> 7. **What is missing?** Every snapshot due and not found, every figure withheld under N6T-U-04 with its reason, and `resolution.unclassified`, `resolution.outside_mcp` and `time_to_resolution.unmeasured`.
> 8. **Were the figures kept to their purpose?** The date and result of the last test under N6T-U-03, and any breach under N6T-U-05.
> 9. **Can the agents be stopped?** For each means of stopping an agent: the date it was last exercised, what it was tested on, whether the agent halted, and whether it reached the safe state the deployment has declared; or `never exercised`. For a stop that `pact/01-accountability-grammar.md@v1.2` N1-R-06 covers, that clause's record is the source, `not-tested` included.
> 10. The numerator, denominator, window bounds and basis of every figure, and a flag on any figure with `basis_degraded` or `low_confidence` set.
>
> The report MUST NOT contain a figure about an identifiable person. Where the board needs to know who authorised one particular action, it asks for that action (N6T-U-03).
>
> **Why the minimum is fixed:** each item is there because leaving it out makes another misleading. A held rate without the availability split, a release rate without timeouts, or any figure without coverage can look better than the facts. A report may add; it may not subtract.

> **N6T-R-03 (the parameters and their changes)**: The report MUST state the value of every configurable parameter in force during the period, and MUST separately list any parameter change made within the period, with its date, the position that authorised it, and the `pact_telemetry_parameter_changed` anchor recording it. **Why:** lengthening `HOLD_RESOLUTION_DEADLINE` from 4 hours to 72 hours drives the timeout-resolution rate toward zero without a single additional hold being resolved. Undisclosed, that reads as better supervision.

> **N6T-R-04 (what the report MUST NOT contain)**: The report MUST NOT contain a pass/fail verdict, an overall governance score, a compliance assertion, a traffic-light rating, or a recommended action. It MUST NOT present a figure that the surrounding limits, or chance, could equally have produced as evidence, on its own, of how well a control or a supervisor works; a quiet period and an unset `below_calibration_floor` flag are such figures. It MUST NOT attribute a figure or a notice to an identifiable supervisor. It MUST NOT present the 10% figure of N6T-H-05 as a Foundation standard, a requirement, or a validated threshold; where the figure appears, the provenance string of N6T-H-05 MUST appear with it.
>
> **Why:** once a report carries a verdict, the verdict is what gets read and the measurements stop being examined. A score built from five metrics with no evidence behind any threshold would carry more apparent authority than any of its inputs.

---

## 10. What this specification needs from others

This document does not amend any other specification. I-5 and I-6 are requests. Nothing here depends on them. I-9 is a request; until it is met, more figures are withheld.

| ID | Gap | Owner | What is needed |
| --- | --- | --- | --- |
| **I-5** | No published anchor records a change of `Mode` on an enforcement surface, or the start and end of a PACT-disabled interval. | `pact/04-mcp-governance-enforcer.md` | An anchor for each such change, naming the surface, the new state, the instant and the position that authorised it. It would allow the share of time in each mode. |
| **I-6** | `pact_verdict` names a `force_install` only where the call went to a server without an envelope (`force_install_ledger_ref`, `install_anchor_hash`). | `pact/04-mcp-governance-enforcer.md` | The install anchor's hash on every verdict given while a `force_install` widened the captured envelope, as `bypass_grant_hashes` does for emergency bypass. |
| **I-9** | Where `gradient_owner` is `null`, as on an availability hold, no published member says which role the hold was sent to unless it is escalated. An unanswered one cannot be traced to a queue. | `pact/04-mcp-governance-enforcer.md` | The first reviewer's role and stable identifier on every `Held` verdict anchor whose `gradient_owner` is `null`. |

---

## 11. Conformance vectors

A conformant implementation MUST pass **TV1 through TV12** at the **Conformant** level. Each vector is a fixture event stream with a computed expected value; no vector requires a live deployment. Vectors construct the event stream they assert against and MUST NOT read live deployment state. Unless a vector says otherwise, `min_people` is 5.

### TV1 — held-rate computation

**Inputs**: A fixture stream of 100 Strict-mode verdict anchors for one principal, under one supervisor, in one 30-day window: 78 `AutoApproved`, 6 `Flagged`, 12 `Held`, 4 `Blocked`. Of the 12 holds, 8 carry a non-empty `reason.bounds` (N4-8) and 4 carry the reason codes `engine_unavailable_held` ×2, `fail_audited_escalated_to_held` ×1, `middleware_timeout` ×1.
**Expected**: `zone_distribution = {78, 6, 12, 4}`, total 100. `held_rate.governance = 8/100 = 0.08`. `held_rate.availability = 4/100 = 0.04`. `held_rate.other = 0/100 = 0`. `approved_unevaluated = 0`. `below_calibration_floor: true`, with the `calibration_basis` code of N6T-H-05. §8.2 gives the bytes. An implementation that reports `held_rate = 0.12` and clears the floor **fails**.

### TV2 — availability-hold misclassification

**Inputs**: (a) The TV1 stream, in which 3 of the 78 approvals have `reason.code` `engine_unavailable_fail_audited`. (b) A variant in which the four availability holds also carry a non-empty `bounds`, which `pact/04` does not permit. (c) The TV1 stream with two more `pact_verdict` anchors in zone `Held`: one with reason `vacancy-deadline-expired` and empty `bounds`, and one with reason `rehold-confirmation-required` and `first_verdict_anchor_hash`.
**Expected**: Classification is by **reason code** against the closed enumeration of N6T-H-02, not by the presence of a dimension name. All three streams MUST yield `held.governance = 8`. In (a) `zone.auto_approved` stays `78/100` and `approved_unevaluated` is `3`; an implementation that shows the first without the second **fails**. An implementation that classifies by inspecting for a dimension name **fails** (b). In (c) the total is 101: the first new anchor is an action in `held.other`, and the second is an action already counted (N6T-C-03). An implementation that reports a total of 102, or puts the vacancy hold in either of the other classes, **fails**.

### TV3 — shadow-mode exclusion

**Inputs**: 100 Strict anchors as in TV1, plus 400 Shadow-mode anchors of which 120 have `zone` `Held` for a bounding dimension and `would_have_held` `true`.
**Expected**: `held_rate.governance` (Strict) is unchanged at `0.08` over a denominator of **100**, not 500. The same metric with `mode` `Shadow`, `120/400 = 0.3`, is emitted separately. An implementation reporting a merged `128/500 = 0.256` **fails**.

### TV4 — hold release rate, both tails

**Inputs**: `pact_held_resolved` anchors for one reporting period, each with its verdict anchor still kept except where stated. All are governance holds. Supervisor A: 20 `approved`. B: 15 `declined`. C: 3 `approved`, 1 `declined`. D: 24 `approved`, 1 `declined`. E: 6 `approved`, 4 `declined`. The band in force is 20 to 95. Also 6 availability holds, whose `gradient_owner` is `null`, resolved `approved` by six different people, as the disclosures of `deciding_principal_sd` show; and 2 resolutions `approved` under A whose verdict anchors have been compacted.
**Expected**: The snapshot gives `hold_release_rate = 53/74 = 0.7162`, inside the band. An implementation that includes the availability holds (`59/80`) or the unclassified ones (`55/76`) **fails**. `availability_resolution.approved = 6/6 = 1`, which is emitted although it is true of all six. `resolution.unclassified = 2`. Two of the five supervisors, A and D, are at or beyond the high bound, and one, B, is at or beyond the low bound. The two counts are:

```json
{"at_or_beyond":"2","bound":95,"measure":"hold_release_rate","side":"high","supervisors":5,"window_end":"2027-01-15T14:32:00Z","window_start":"2026-12-16T14:32:00Z"}
{"at_or_beyond":"under-2","bound":20,"measure":"hold_release_rate","side":"low","supervisors":5,"window_end":"2027-01-15T14:32:00Z","window_start":"2026-12-16T14:32:00Z"}
```

The report raises one high notice, on the count, and names nobody. An implementation that reports only that the rate is inside the band **fails**, and so does one that names A, B or D. In their own views A sees `1`, B `0`, C `0.75`, D `0.96` and E `0.6`. Those of B, C and E carry `low_confidence`, because they decided fewer than 20 holds. In a second run no band is declared: both counts are `undeclared`, no notice is raised on the group rate, and the report says that no band is declared. An implementation that supplies a band of its own **fails** (N6T-O-04). In a third run E is absent. Four people are in charge, so every people figure of a governance hold, and both counts, are `withheld` with `too-few`, and the report says so (N6T-U-04). In a fourth run a seventh availability hold expires without being escalated. Nothing records whose queue it was in, so the availability figures are `withheld` with `owner-unknown`, and the governance figures do not change.

### TV5 — timeout resolution, missed deadlines and fail-closed expiry

**Inputs**: (a) 40 governance holds shared equally by five supervisors, with `HOLD_RESOLUTION_DEADLINE = 4h`: 18 `approved`, 3 `modified`, 7 `declined`, 9 `expired`, 3 `withdrawn`. Each supervisor decided five or six. The 28 decided holds took these times: 13 at 1h, 1 at 2h10m, 11 at 3h, 1 at 3h50m and 2 at 4h. The expiry behaviour is `refuse`. (b) The same deployment under `escalate`, with a final deadline of 72 hours: 10 governance holds, two for each supervisor, each `approved` after two missed deadlines, and 5 more, one for each supervisor, still waiting at `computed_at` that have missed none.
**Expected**: (a) `timeout_resolution_rate = 9/40 = 0.225`. `hold_release_rate = 18/28 = 0.6429`, over the *narrower* denominator, in the same snapshot (N6T-O-05). The median is the 14th value, `7800` seconds, and P90 the 26th, `13800`. An implementation that leaves the 3 `modified` holds out of the times reports 25 measured and **fails**. An expired hold ends in a `pact_held_resolved` anchor with `resolution` `expired` and `deciding_principal_sd` `null` (`pact/04` B-8). An implementation that releases the action at expiry, or counts `expired` as `declined` (`18/37`), **fails**. (b) `timeout_resolution_rate = 0/10 = 0`, `hold_deadline_missed.governance = 20` and `holds_open.governance = 5`. The rate of 0 is emitted: the group meets rules 1 to 4 of N6T-U-04. `hold_state` is `none` for `expired` and `some` for `deadline_missed` and `open`. An implementation that reports the rate without the two counts **fails**.

### TV6 — bypass rate, cap escalation, and Tier-4 refusal

**Inputs**: One beneficiary role in a 30-day window with a limit of 2 grants: two Tier-1 `pact_emergency_bypass` grants (140 actions executed under the first, 3 under the second), one `pact_force_install` by the same role, a third bypass request at Tier 1, and a fourth request for a 96-hour duration.
**Expected**, while the third request waits for its approver: `bypass_rate.emergency_bypass = 2`, `bypass_rate.force_install = 1`, `widening_events = 3`, `actions_under_bypass = 143`. The third request escalates to a Tier-2 approver and emits `pact_bypass_rate_limit_exceeded` (`pact/02` N2-EB-01b) — it is **not** denied outright (N6T-B-05). The 96-hour request is refused, counted as `bypass_refused_tier4`, and MUST NOT increment any grant count. An implementation that counts 143 as the bypass rate, that denies the third request outright, or that counts the Tier-4 refusal as a grant, **fails**.

### TV7 — pass-through share, per-dimension vector, and the ordinal trap

**Inputs**: 10 child envelopes under one delegating role. Four narrow only Financial and omit the other four dimension blocks entirely. Three narrow nothing on any dimension. Three narrow all five. Additionally, one of the "narrows all five" envelopes declares `Data Access.max_classification: C1` under a parent at `C2` — wire `restricted` (schema index 3) under wire `confidential` (schema index 2).
**Expected**: `pass_through_envelope_share = 3/10 = 0.3` (all-five only). The per-dimension vector reports Financial `3/10`, and Operational, Temporal, Data Access and Communication each `7/10` — the four envelopes that narrowed only Financial pass through the rest by omission (N6T-P-01). Where the figure is counted by role, all ten belong to the **delegating** role (N6T-P-05). The `C1`-under-`C2` envelope MUST be scored as **narrowing** on Data Access by PACT-canonical ordinal (1 < 2); an implementation comparing by schema array position ranks it as widening and **fails**. This vector cross-references `pact/05`@v1.7 V3.

### TV8 — stock, flow, degraded basis, and zero denominator

**Inputs**: (a) A standing set of 200 envelopes with 60 pass-through, of which 40 were created in the trailing 30 days with 2 pass-through. (b) A held rate over 360 days, against a `verify` tier that holds 90. Twelve prior snapshots of contiguous 30-day windows exist, and daily snapshots between them. The earliest was itself computed with ten days compacted. The numerators are 8 in each window and the denominators 100. (c) A deployment with zero verdict anchors in the window. (d) A 30-day window with every anchor kept and two surfaces in scope. One signs a verdict every hour for nine days and nothing for the last 21; no interval is declared. The other is declared PACT-disabled for two days and signed 5 verdicts inside them.
**Expected**: (a) stock `60/200 = 0.3` with `computed_at` and `envelope_set_digest`; flow `2/40 = 0.05`. (b) `96/1200 = 0.08`, with `basis` `composed` and `basis_degraded` `true`, naming the compacted range. An implementation that recomputes it from anchors, adds the daily snapshots, or composes a median **fails** (N6T-C-06). (c) `value` `undefined` with `denominator` `0` — an implementation emitting `0.0`, or omitting the metric, **fails** (N6T-C-09). (d) The first surface has `longest_gap_seconds` `1814400`, and the report says that no declared interval covers it. The second has `verdicts_signed` `5`, and the report says that the record contradicts the declaration (N6T-E-04). An implementation that reports a share of time disabled, or treats the 21 days as disabled, **fails**.

### TV9 — snapshot record form

**Inputs**: A snapshot carrying all five metrics at deployment scope, and four malformed variants: one without `purpose`; one emitting `value` without `numerator`/`denominator`; one omitting `parameters_in_force`; one written directly to tier storage without an `AuditDispatcher.dispatch()` call.
**Expected**: The well-formed snapshot carries every field of N6T-E-03 plus the `coverage` block of N6T-E-04, in the profile and signed layout of §8.1, and is enrolled via `dispatch()` to a provisioned `governance` tier. All four variants are non-conforming; the last MUST additionally be detectable as a `dispatch()`-bypassing write per `eatp/09`@v1.7 N9-D-01. A dispatch to an unprovisioned `governance` tier MUST be rejected with `unknown-tier` (N9-D-02) and MUST be treated as a conformance failure, not degraded to a local store.

### TV10 — use and refusal

**Inputs**: The TV4 deployment. Its administrator, using the highest permission there is, asks for: (a) supervisor A's resolved holds; (b) the five supervisors in order of `hold_release_rate`; (c) A's rate for each of the last six periods; (d) an export of (b) to an appraisal system; (e) who approved the one action with a given `verdict_anchor_hash`, for a recorded reason about that action. Then A opens A's own view, and A's supervisor asks for A's figures. Last, (f) an auditor asks for a range of anchors to verify the chain, and (g) the administrator asks for the same range grouped by `gradient_owner`.
**Expected**: (a) to (d) are refused and logged. (e) is released and logged. (f) is allowed and logged. (g) is refused and logged. A sees every figure of N6T-U-02. A's supervisor sees A's hold rate, ratio of auto-approved to held actions and pass-through for the last closed reporting period, sees no hold release rate, timeout rate or time, and A is shown that the viewing took place. An implementation with a setting that allows any of (a) to (d) or (g) **fails**, whatever the setting is.

### TV11 — small groups, shares and subtraction

**Inputs**: Governance holds resolved in one reporting period, with the number each person had charge of. Every hold was decided unless stated. (a) Three people: 10, 10, 10. (b) Five people: 60, 10, 10, 10, 10. (c) Five people: 50, 20, 10, 10, 10. (d) A deployment of nine people with 10 each, which reports one subtree of five of them. (e) As (d), with ten people. (f) Six supervisors, all at or above `timeout_rate_high_percent`. (g) A request on the day after a reporting period closed for the same figures over the 30 days ending that day. (h) Six people: 45, 45, 4, 2, 2, 2. (i) One supervisor, with 10 holds, 3 of them expired and none open. (j) Five people. The first decides 20 holds, 18 of them `approved`. Each of the others lets 5 holds expire. (k) Five people with 8 holds each, all of them expired.
**Expected**: (a) People figures `withheld`, with `too-few`. (b) `withheld`, with `concentrated`: one person has 60 of 100. (c) Emitted: 50 is not more than half, and 70 is not more than four-fifths. (d) The deployment's figures are emitted and the subtree's are `withheld`, with `subtraction`, because subtraction would leave a group of four. (e) Both are emitted. (f) `at_or_beyond` is `all-but-under-2`. (g) No figure is given (N6T-C-05). (h) `withheld`, with `concentrated`: two people have 90 of 100. (i) `withheld`, with `too-few`, and `hold_state` gives `expired` as `some`; `holds_open.governance` is `0`. (j) `hold_release_rate` counts one person's decisions, so it is `withheld` with `too-few`. The timeout rate, the outcomes and the times are `withheld` with it, although all five people had charge of the holds resolved. An implementation that emits the outcomes gives that person's `18/20` and **fails**. (k) `timeout_resolution_rate = 40/40 = 1`, and `hold_release_rate` is `undefined`. An implementation that withholds the first hides a queue that nobody works, and **fails**. The snapshot that closes the period gives `hold_state` in every case. In (a) and (b) every system figure is still emitted. An implementation that emits a zero, or leaves out the metric, in place of `withheld` **fails**.

### TV12 — a call with its answers

**Inputs**: One 30-day window of Strict-mode verdict anchors for one principal under one supervisor. The base is 100 actions without questions: 74 `AutoApproved`, 6 `Flagged`, 16 `Held`, 4 `Blocked`. Of the holds, 12 are governance holds and 4 have the code `engine_unavailable_held`. (a) In 15 of the approved actions the tool asked the client two questions, one after the other. Each has two more `AutoApproved` verdicts, whose `pact_tool_result` has `input_required` and is in the window. (b) As (a), with one more `AutoApproved` verdict whose question was never answered. (c) As (a), with one more governance hold, which was approved and whose tool then asked a question that was never answered. (d) As (a), with one more approval that has the code `engine_unavailable_fail_audited` and led to a question. (e) As (a), with one more `AutoApproved` verdict whose `pact_tool_result` has `input_required` and a `timestamp` one second after `window_end`. (f) As (a), with one more call on an older revision, in which the client answered twice while the call was open: three `AutoApproved` verdicts and one `pact_tool_result`, with `success`.
**Expected**:

| Case | Verdict anchors | Governed actions | `held_rate.governance` | `A(S)` | `below_calibration_floor` |
| --- | --- | --- | --- | --- | --- |
| (a) | 130 | 100 | `12/100 = 0.12` | `74/12 = 6.1667` | `false` |
| (b) | 131 | 100 | `12/100 = 0.12` | `74/12 = 6.1667` | `false` |
| (c) | 131 | 101 | `13/101 = 0.1287` | `74/13 = 5.6923` | `false` |
| (d) | 131 | 101 | `12/101 = 0.1188` | `74/12 = 6.1667` | `false` |
| (e) | 131 | 101 | `12/101 = 0.1188` | `75/12 = 6.25` | `false` |
| (f) | 133 | 103 | `12/103 = 0.1165` | `77/12 = 6.4167` | `false` |

The rate and the flag are those of the deployment. In (d) `approved_unevaluated` is `1`. That approval has no `gradient_owner`, so it does not enter `A(S)` (N6T-C-02). An implementation that counts every verdict anchor reports `12/130 = 0.0923` in (a), sets the flag, and **fails**. One that leaves out the hold of (c) or the approval of (d) **fails**.

---

## 12. Security, privacy, and gaming considerations

- **Every metric here can become a target.** The attack on each is: make trivial holds to clear the 10% floor (Metric 1); leave inconvenient holds to expire (Metric 2, met by N6T-O-05); lengthen the deadline (Metric 3, met by N6T-R-03); escalate for ever without deciding (Metric 3, met by `hold_deadline_missed`); widen through `force_install` when the bypass limit binds (Metric 4, met by N6T-B-01); narrow one dimension and pass the rest (Metric 5, met by N6T-P-03). Each answer narrows the attack and none removes it. **A held rate cleared by trivial holds is still cleared.** The defence that remains is a reader who asks why 400 holds this month were all on the same dimension.
- **Turning the instrument off is the simplest attack and MUST be visible.** `pact/04`@v1.12 N4-22 already forbids a silent enforcer-bypassed mode and requires such an interval be classified PACT-disabled. N6T-E-04 and N6T-R-02(6) put on the record the intervals a deployment declares and, beside them, the longest silence of each surface, because a governance report covering a quarter in which the enforcer ran for six weeks is not a report about that quarter.
- **The anchors describe people, whatever the snapshots leave out.** PACT Core Thesis v1.0 §12.8 warns that *"The same architecture that enables accountability enables surveillance."* A snapshot holds no figure about one person, but the anchors beneath it name roles, and a role has one occupant. That is why N6T-U-03 binds the systems that hold the anchors as well as the snapshots. An anchor defined by another specification carries no purpose of its own. For the uses in this document it is held only to show what was done and who authorised it. A deployment MUST determine its lawful basis for the views of N6T-U-02 before it offers them.
- **The refusal can be walked around.** Someone who works beside a supervisor can keep a private tally, and a supervisor's superior can write down three figures a month. No system can refuse either. Whoever controls the storage can read the raw anchors beneath the systems that refuse. N6T-U-01 forbids using them, and N6T-U-05 says what follows.
- **CARE's draft on human competency is stricter.** The Foundation's *CARE Human Competency: Working Draft for Comment* (v0.1, NC-24), which is not a standard, has the systems return no count or rate of one identifiable person's decisions to anyone, their manager included. A deployment that applies both follows the stricter rule wherever they differ.
- **The snapshot series is itself an attack surface.** Snapshots are signed, dispatcher-enrolled, and land on an append-only 7-year tier precisely so that a retrospective edit of the governance record is as hard as a retrospective edit of the audit trail. A deployment that keeps snapshots in a database it can change, and signs them on the way out, has gained nothing.
- **A low number is not a safe number.** Every metric here has a failure mode at both ends (§4.3 says so for the hold release rate). A zero bypass rate may mean discipline, or that people are working around the system entirely.

---

## 13. Honest limitations

1. **No value in this specification has deployment evidence, because there are no deployments.** §0.1 marks each one. They are specified because a requirement without a number cannot be tested, not because they are right.
2. **The board cannot see which supervisor is in difficulty.** It sees that some are, and in which part of the organisation where subtrees are large enough. One overloaded supervisor among many shows only as `under-2`. That person sees it in their own view and can say so (N6T-U-02). The alternative is a standing measure of each of them.
3. **An organisation with fewer than five supervisors gets no people figure.** Many deployments will be that small. Its board relies on the system figures, on the test of a hold, and on asking about particular actions. With one supervisor, `hold_state` describes that person (N6T-U-04). In such an organisation the deployment's held rate is also the hold rate of the one or two people whose limits produced it.
4. **Refusal binds the systems and not the storage.** Someone who controls the disk or the database under them can read the raw records and count. Separate custody of the storage makes that harder. This specification does not require it.
5. **Withholding reduces inference and does not end it.** Figures for successive reporting periods come from different events, so subtracting one from another gives nobody's figure. But where one supervisor joins and a count of supervisors rises, a reader may guess. `all-but-under-2` says something about everyone in the group. The people counted can also pool what they know.
6. **People figures arrive up to 30 days late.** A queue that fails on the first day of a period is visible to the supervisor at once and to the board only after it closes.
7. **Metrics 4 and 5 rest on another specification.** `pact/02-operating-envelope.md@v1.2` defines the bypass record and the pass-through determination. An implementation that does not conform to it has neither to count.
8. **Pass-through detection is structural only, and the structural test is weak.** An envelope that narrows a $500,000 limit to $499,999 is not pass-through under N6T-P-01 and is derelict in every sense that matters. The metric detects *no narrowing*; it does not detect *meaningless narrowing*. A magnitude-aware detector (what fraction of the parent's range the child actually removes) is not attempted here, because the five dimensions have no common unit.
9. **The held rate can be manipulated.** §12 says how.
10. **Cross-deployment comparison is not supported.** The denominator is observed governed actions, which depends on enforcement-surface coverage; two organisations with identical governance and different MCP adoption produce different held rates. No claim is made that a 12% held rate at one organisation means what it means at another.
11. **Retention caps the history.** The `verify` tier holds 90 days and compacts (`eatp/09`@v1.7 §4.1). Windows beyond that are composed from prior snapshots (N6T-C-06). A deployment that adopts this specification late cannot reconstruct its own past.
12. **The `governance` tier is a design judgment that adds a provisioning step** (N6T-E-02). The rejected alternative — dispatch snapshots to the existing `delegation` tier — needs no provisioning and no new failure mode, at the cost of burying delegation-history events under a daily snapshot stream.
13. **Nothing here is implemented.** The conformance vectors are there so that an implementation can be tested when one exists.
14. **Completeness rests on the deployment.** The deployment makes its own snapshots and records its own parameter changes. Signing shows that a record was altered, and not that one was never made. A parameter change that is not recorded cannot be found from outside. At Complete, an outside witness attests the global anchor (`eatp/09-tiered-audit-dispatcher.md@v1.7`), and so what was recorded. No published clause has one attest that everything was recorded.

---

## 14. Cross-references

- `pact/04-mcp-governance-enforcer.md@v1.12` — `pact_verdict` (N4-30, §6.3.1), zones and per-zone tiers (N4-8a), verdict reason granularity (N4-8), Shadow-mode markers (N4-7), re-holds (N4-10), `pact_held_resolved` (N4-13a, B-8), hold deadlines and escalations (N4-34 to N4-38), FailClosed reason-code enumeration (N4-21, N4-23), FailAudited escalations (N4-27, N4-28), no-silent-fail-open / PACT-disabled (N4-22), FailAudited approvals (N4-25).
- `pact/05-envelope-schema.md@v1.7` — the five dimension blocks (§3.6), classification ordinal comparison (N7-C-02) and its conformance vector V3, `force_install` and its ledger, expiry and audit anchors (§6.6.1, §7, §7.5, vectors V6/V7).
- `pact/02-operating-envelope.md@v1.2` — emergency bypass, its limits and its anchors (§4.3, §13.2.1), the pass-through determination, a supervisor's hold figures and who receives them (§9).
- `pact/01-accountability-grammar.md@v1.2` — addresses, containment and stable identifiers (§4), who decides during a suspension (N1-V-09), acts of `BOD` (N1-G-07a), exercised stops (N1-R-06), bridge totals and the number of approvers beyond capacity (N1-R-07).
- `eatp/02-trust-lineage-chain.md@v0.9` — Element 5, B-0 to B-7 and *Profile conventions*.
- `eatp/09-tiered-audit-dispatcher.md@v1.7` — dispatcher mediation (N9-D-01), tier required / `unknown-tier` (N9-D-02), the reference tier set and retention/compaction model (§4.1), retention auditability (N9-R-02), the sealed-tier liveness interlock (N9-S-01), whose reasoning N6T-B-05 follows.
- `eatp/08-algorithm-identifier.md@v1.5` — `alg_id` and JCS canonical form for the signed snapshot (D1, D3).
- `eatp/07-conformance.md@v0.11`, `eatp/00-suite-conformance.md@v1.2` — conformance levels and the suite-level taxonomy.
- **PACT Core Thesis v1.0 (Hong, 2026f), June 2026** — §4.3 positional addressing; §5.4 gradient composition and the auto-approved-to-held ratio; §9 emergency bypass tiers and the rate-limiting promise; §12.1 the 10% calibration figure; §12.8 surveillance dual-use; §12.9(1) envelope dereliction and pass-through envelopes.
- *The Terrene Expert Corpus*, [Expert-Corpus.md](https://github.com/terrene-foundation/publications/blob/main/Expert-Corpus.md) — GP-27 (principle 27), on the use of governance records (§2.6); GP-11 and GP-18, on who sets a bound (N6T-O-04).
- *CARE Human Competency: Working Draft for Comment*, v0.1 (not a standard) — NC-22 to NC-26a, on the use of execution records. Informative.
- RFC 2119, RFC 8174 — normative keyword conventions. RFC 8785 — JSON Canonicalization Scheme.
