# PACT-04: McpGovernanceEnforcer — Runtime Enforcement Middleware for PACT-Constrained MCP Tool Invocation

**Status**: Published; v1.12 amendment (supersedes v1.11)
**Version**: 1.12
**Date**: 2026-12-25
**Supersedes**: v1.11 (2026-12-25), v1.10 (2026-12-25), v1.9 (2026-12-24), v1.8 (2026-12-24), v1.7.1 (2026-12-23), v1.7 (2026-12-23), v1.6 (2026-12-23), v1.5 (2026-12-23), v1.4 (2026-12-23), v1.3 (2026-12-23), v1.2 (2026-08-25), v1.1 (2026-08-25), v1.0.2 (2026-06-15), v1.0.1, v1.0 (2026-04-26)
**License**: CC BY 4.0
**Editor**: Terrene Foundation Standards Working Group

---


## v1.12 amendment

A MINOR amendment. It adds an option. A deployment that does not use the option changes nothing.

| Change | Gap in v1.11 | Resolution |
| ------ | ----------- | ---------- |
| **M1** (many open holds) | One agent could open any number of holds. | A deployment may limit the open holds of each agent (**N4-44**). New vector V30. |
| **M2** (the same call twice) | A client that ignores the handle of a held call opens a second hold. Nothing told the person who decides. | §10.3 recommends that they are shown that the two calls are the same. |

**What an existing deployment must do.** Nothing. A refusal under N4-44 has the members that §6.3.1 already gives, so no reader has to refuse it. A reader that keeps a list of the reason codes it knows adds `hold_limit_reached` before a limit is set. No anchor already issued changes, and no fixture changes. One fixture is added.

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). Citing specs requiring re-validation:
`eatp/00-suite-conformance.md` (N-suite-4), `eatp/02-trust-lineage-chain.md`, `eatp/03-operations.md`, `eatp/09-tiered-audit-dispatcher.md`,
`interoperability/02-mcp-transports.md`, `pact/01-accountability-grammar.md`, `pact/02-operating-envelope.md`,
`pact/03-knowledge-clearance.md`, `pact/05-envelope-schema.md`, `pact/06-governance-telemetry.md` and
`pact/07-limits-schedule-binding.md`. **D7** is unchanged.

## v1.11 amendment

A MINOR amendment, released with `interoperability/02-mcp-transports.md` v1.6 and `interoperability/shared-hook-contract.md` v1.2. They take MCP at revision 2026-07-28.

| Change | Gap in v1.10 | Resolution |
| ------ | ----------- | ---------- |
| **L1** (an error code) | A `Blocked` call returned `-32000`. MCP forbids new codes in that range and gives `-32000` no meaning, so a caller could not tell a block from another error. | The code is `-31011` (§3.3, V1, V7). |
| **L2** (the client's answers) | A tool can ask the client for input during a call. The answers were not evaluated and not covered by `transport_uniform_id`. | They are part of the action (**N4-3**, §3.4). An action without them keeps its value. New vector V26. |
| **L3** (a question as a result) | **N4-11** had no value for a result that only asks for input. | `result_status` may be `input_required`, with a fixture (§6.3.5). |
| **L4** (messages over stdio) | §4.2 approved every `stream-frame` over stdio without the engine, although MCP sends the same messages there. | They are evaluated as over HTTP. New vector V27. |
| **L5** (tool annotations) | Nothing said that a tool's own annotations must not decide how it is classified. | §3.4 says so. |
| **L6** (names in the payloads) | §3.1 described some inputs without a name. A transport could not see from a `Decision` that it was given in Shadow mode. | §3.1 uses the names of the hook contract. `Decision` has `mode`. |
| **L7** (a tool that reports its own failure) | MCP carries such a failure in a result with `isError`, not in an error. **N4-11** did not say how it is recorded. | It is a `tool_error`. |
| **L8** (a result given later) | A result kept for a held call or a task was given whatever the posture had become. | **N4-14** has it checked each time. New vector V28. |
| **L9** (an approval that comes too late) | An approval was recorded before anyone knew whether the call could still run, and a hold has only one resolution. | **N4-10** has the transport asked first. New vector V29. |

**What an existing deployment must do.** Return `-31011` where it returned `-32000`. Evaluate the client's answers, and messages over stdio. Take the classification of a tool from the deployment. A verifier accepts `input_required` as a value of `result_status` before a middleware writes it. No anchor already issued changes, and no fixture changes.

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). Citing specs requiring re-validation:
`eatp/00-suite-conformance.md` (N-suite-4), `eatp/02-trust-lineage-chain.md`, `eatp/03-operations.md`, `eatp/09-tiered-audit-dispatcher.md`,
`interoperability/02-mcp-transports.md`, `pact/01-accountability-grammar.md`, `pact/02-operating-envelope.md`,
`pact/03-knowledge-clearance.md`, `pact/05-envelope-schema.md`, `pact/06-governance-telemetry.md` and
`pact/07-limits-schedule-binding.md`. **D7** is unchanged.

## v1.10 amendment

A MINOR amendment, released with `interoperability/shared-hook-contract.md` v1.1.

| Change | Gap in v1.9 | Resolution |
| ------ | ----------- | ---------- |
| **K1** (an undefined term) | The text spoke of "N2 events" and did not say what they are. | They are called **invalidation events**, and are the events listed in item 2 of **N4-19**. The list is unchanged. |
| **K2** (the payload of a hook) | The hook contract named what each hook shows and gave no members or types. | Version 1.1 of the contract gives them, taken from §3.1, §3.6 and §4.1 here (§4.1, N4-15). |

**What an existing deployment must do.** Nothing for K1. For K2, use the member names and types of the hook contract
between transport and middleware. No fixture, no signed member and no vector changes.

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). Citing specs requiring re-validation:
`eatp/00-suite-conformance.md` (N-suite-4), `eatp/02-trust-lineage-chain.md`, `eatp/03-operations.md`, `eatp/09-tiered-audit-dispatcher.md`,
`interoperability/02-mcp-transports.md`, `pact/01-accountability-grammar.md`, `pact/02-operating-envelope.md`,
`pact/03-knowledge-clearance.md`, `pact/05-envelope-schema.md`, `pact/06-governance-telemetry.md` and
`pact/07-limits-schedule-binding.md`. **D7** is unchanged.

## v1.9 amendment

A MINOR amendment, released with `pact/05-envelope-schema.md` v1.6. It changes when a cached envelope may be served, so a
middleware built to v1.8 must change.

| Change | Gap in v1.8 | Resolution |
| ------ | ----------- | ---------- |
| **J1** (an expired forced install while the engine is unavailable) | `pact/05` v1.6 refuses a skill's action where its `force_install` has expired and cannot be reconciled (N7-FI-06, item 4). **N4-25** could approve that action, and **N4-23**, **N4-27** and **N4-28** could hold it. | The refusal wins in every `FailureMode` (N4-25). New vector **V24**. |
| **J2** (a forced install expires while its envelope is cached) | **N4-19** evicted on this expiry only for `mcp:<server-name>` permissions, and only on an event. For any other permission, or where no event came, the wider envelope could be served until the TTL ran out, up to 5 minutes. | N4-19 covers every permission, and compares the expiry with the current time at every lookup. New vector **V25**. |

**What an existing deployment must do.** Check for such an expiry before applying N4-23, N4-25, N4-27 or N4-28. Keep the
earliest `force_install_expires_at` with each cached envelope, and check it at every lookup. No fixture, no signed member and no earlier vector changes, and no code is added.

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). Citing specs requiring re-validation:
`eatp/00-suite-conformance.md` (N-suite-4), `eatp/02-trust-lineage-chain.md`, `eatp/03-operations.md`, `eatp/09-tiered-audit-dispatcher.md`,
`interoperability/02-mcp-transports.md`, `pact/01-accountability-grammar.md`, `pact/02-operating-envelope.md`,
`pact/03-knowledge-clearance.md`, `pact/05-envelope-schema.md`, `pact/06-governance-telemetry.md` and
`pact/07-limits-schedule-binding.md`. **D7** is amended in one respect: N4-25 permits one approval fewer. The list of
N4-21 is unchanged.

## v1.8 amendment

A MINOR amendment, released with `pact/07-limits-schedule-binding.md@v1.0`. It binds only a deployment that has adopted
that specification.

| Change | Gap in v1.7.1 | Resolution |
| ------ | ------------- | ---------- |
| **I1** (a block that a limits schedule requires) | `pact/07` blocks an action whose limits are not approved or have changed. No clause here said how the verdict names that block, or that `FailureMode` does not lift it. | New **N4-43** (§3.3) and vector **V23**. N4-30 and §6.3.1 give the members. |
| **I2** (an approval that meets such a block) | **N4-10** evaluates an approved action under the envelope captured when it was held, so an approval could execute an action whose limits had since expired. | The approval is refused under N4-43, and the hold stays open (N4-10, §6.3.1). |
| **I3** (what the closed list covers) | **N4-21** says that it alone owns "the enumeration". A reader could take that to forbid a code for any other reason. | N4-21 says that its list covers unavailability only. No code is added to it. |

**What an existing deployment must do.** One that adopts `pact/07` records and enforces its blocks as N4-43 states. No
other deployment has to do anything. No fixture and no earlier vector changes.

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). Citing specs requiring re-validation:
`eatp/00-suite-conformance.md` (N-suite-4), `eatp/02-trust-lineage-chain.md`, `eatp/03-operations.md`, `eatp/09-tiered-audit-dispatcher.md`,
`interoperability/02-mcp-transports.md`, `pact/01-accountability-grammar.md`, `pact/02-operating-envelope.md` and
`pact/05-envelope-schema.md`. **D7** is unchanged: the list of N4-21 and what it permits are the same.

## v1.7.1 erratum

A PATCH erratum. It changes no requirement, no conformance vector and no signed byte.

| Erratum | Defect in v1.7 | Resolution in v1.7.1 |
| --- | --- | --- |
| **H1** (what a sentence refers to) | N4-21 ended its rule on the content-hash key with "This governs a first verdict". A reader could take that to exempt a confirmation from failing closed. | N4-21 names the rule it limits and points to **N4-10**, which since v1.7 refuses a confirmation that cannot be evaluated. |
| **H2** (a wrong basis in the Pin register) | The entry for `pact/02` v1.1 said that N2-EB-02 and N2-EB-02a had changed. They had not; N2-EB-02b had. | The entry is corrected. Its verdict stands. |

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). **D7** is unchanged. A citing specification re-pins suffix-only.

## v1.7 amendment

A MINOR amendment, released with the Audit Anchor layout `eatp-record-1` of
`eatp/02-trust-lineage-chain.md` v0.4. It adds runtime requirements, so a middleware built to v1.6 must change.
**It changes D7**: N4-21 gains a reason code.

| Change | Gap in v1.6 | Resolution |
| ------ | ----------- | ---------- |
| **G1** (layout, names and profiles) | The anchors of this specification had no fixed members, and the verdict anchor had no subtype, so two implementations could sign different bytes for one event. | §3.6 gives the profile of a resolved hold (**B-8**) and §6.3 the profiles of the verdict anchor, `pact_verdict`, and of every other subtype. On an anchor that carries `record_format`, each subtype takes its `pact_` name, and `alg_id` sits where `eatp/02` B-7 puts it. Worked fixtures are in §3.6.1, §3.6.2, §6.3.3 to §6.3.5. |
| **G2** (keyed hashes) | `transport_uniform_id` and `result_hash` were plain hashes. Short or common content can be found by hashing likely values. | Both are keyed hashes. New **N4-39** to **N4-42** cover numbers and content that cannot be hashed, the key, its rotation, and what a verifier can check. |
| **G3** (the key cannot be used) | No code described it. `audit_sink_unavailable` would send an operator to the wrong component. | **N4-21** gains `content_hash_key_unavailable`. The call is `Blocked` in every `FailureMode`. |
| **G4** (recipients) | The anchor recorded a recipient's full address in signed bytes, which can never be edited. | The engine receives the full recipient. The anchor holds its host, or its channel where it has none (**N4-30**, V3). |
| **G5** (who decided) | **N4-13a** put names in signed bytes, and did not record the envelope an approval took effect under. | Names are carried as commitments, and the organization holds the disclosures. `resolving_envelope_hash` is added (V17). |
| **G6** (a refused confirmation) | **N4-10** required two reasons on one refusal, and the anchor had a place for one. Nothing said whether the refusal ends the hold. | `suspension_reason` carries the second reason. The refusal is not a resolution, and the hold stays open (N4-13a, N4-38, V21). |
| **G7** (tier and severity) | **N4-8a** closed its list of exceptions without **N4-23**, so a hold made because the engine was unavailable went to `verify` although N4-21 sends unavailability to `safety`. The result of an approved action was compacted after 90 days, while the approval was kept for 7 years. | N4-8a lists N4-23 and a transport failure that returns `Held`. N4-11 sends the result of an action that was held and then approved to `delegation`. The severities are in §6.3.1. |
| **G8** (one anchor for one decision) | **N4-27** and V9 asked for anchors beside the verdict anchor, or for one that no specification requires. | The verdict anchor carries the reason `fail_audited_escalated_to_held`. V9 names the `force_install` anchor of PACT-05. N4-32(a) now states an override as PACT-05 N7-T-03 does. |
| **G9** (what a mode changes, and reasons that are not dimensions) | **N4-7** listed the flags as the only mode-dependent fields, while N4-30 requires `mode`. **N4-8** asked for the dimension breached even where none was. | N4-7 and N4-8a name `mode`. N4-8 requires the reason itself, and no dimension, where a dimension did not set the verdict. |
| **G10** (a re-hold had no reason code) | **N4-10** re-holds an action, and nothing gave the reason, so two implementations could sign different records. | The code is `rehold-confirmation-required`, with empty `bounds`. §6.3.1 fixes every other member, and those of a refused confirmation (N4-10, N4-13a, B-8, N4-38, V14, V16, V21). |
| **G11** (a confirmation while the engine is unavailable) | **N4-25** could auto-approve the confirmation of a re-Held action. | N4-23, N4-25, N4-27 and N4-28 do not apply to a confirmation. It is refused with the N4-21 code, and the hold stays open (N4-10). |
| **G12** (a hold after sustained unavailability) | **N4-28** gave its holds no reason, tier or severity. | They are those of N4-27 (N4-8a, N4-28, §6.3.1). |
| **G13** (a hold with no captured envelope, and the basis of a new one) | A `Held` issued by the transport may have no envelope, and **N4-13a** requires its hash. After a re-hold, the anchor led only to the basis of the old envelope. | The hash is `null`, and the action is re-Held on approval. An approval that followed a re-hold carries the basis of the envelope it took effect under (B-8). |
| **G14** (free text) | A budget reference, a scope note, an escalation condition, a disclaimer or a party to notify can name a person or hold contact details. | None is in clear on an anchor. Superseded descriptions are commitments (N4-30, §6.3.1). |

**What does not change.** An anchor issued before an implementation adopts `eatp-record-1` keeps the names, members and
layout it was signed with, and is not rewritten. No permission is widened: every
new outcome is a refusal or a re-hold.

**Conformance vectors.** V3, V9, V10, V14, V16, V17 and V21 describe what the anchor carries under this version. V22 is new
and tests N4-21 where the content-hash key cannot be used. The expected zone of every earlier vector is unchanged.

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). Citing specs requiring re-validation:
`eatp/00-suite-conformance.md` (N-suite-4), `eatp/09-tiered-audit-dispatcher.md`, `eatp/11-posture-store.md`,
`interoperability/02-mcp-transports.md`, `pact/01-accountability-grammar.md`, `pact/02-operating-envelope.md` and
`pact/05-envelope-schema.md`. The text of N4-21, N4-27 and N4-28, and so **D7**, changes, N4-10 limits where N4-23 and N4-25 apply, and each specification that inherits
D7 must be read against it.

---

## v1.6 amendment

A MINOR amendment, released with EATP-11 v1.2. It adds two runtime requirements, so a middleware built
to v1.5 must change.

| Change | Gap in v1.5 | Resolution |
| ------ | ----------- | ---------- |
| **F1** (a posture falls while its envelope is cached) | EATP-11 v1.2 ends a raise in autonomy when the evidence for it ends. A posture can then fall because time has passed, with nobody writing to the store. **N4-19** evicted only on a posture transition it was told of through an audit anchor, so a middleware could go on serving the higher authority until the TTL ran out, up to 5 minutes. | N4-19 checks the earliest `valid_until` at every lookup, and evicts when a new configuration is registered or the evidence is withdrawn, told by the PostureStore itself and not by the anchor. It does so for every principal whose posture the entry depends on, including a skill's installer. N4-20 adds `PostureEvidenceEnded`. New vector V20. |
| **F2** (a posture ends while an action is held) | **N4-10** re-holds an approved action when a widening has ended, but not when the evidence behind a posture has. An approval given after that would run under authority the evidence no longer supported. The same gap was open for a skill whose binding PACT-05 v1.3 has suspended (N7-V-04a). | N4-10 covers both. The confirmation is judged under the envelope then in force. New vector V21. |

**What does not change.** A call in flight completes under the envelope captured for it (N4-9). After any
other fall in posture, such as a downgrade a person makes, an approved action still runs under its captured
envelope (N4-10), unless it suspends the skill's binding.

**Conformance vectors.** V20 and V21 are added. The others are unchanged.

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). Citing specs requiring re-validation:
`eatp/00-suite-conformance.md`, `eatp/09-tiered-audit-dispatcher.md`,
`interoperability/02-mcp-transports.md`, `pact/01-accountability-grammar.md` and
`pact/02-operating-envelope.md`. The text of N4-21 to N4-29 (binding **D7**) is unchanged.

Origin: EATP-11 v1.2, N3-EP-08 and N3-EP-11; PACT-05 v1.3, N7-V-04a.

---

## v1.5 amendment

A MINOR amendment, released with PACT-01 (`01-accountability-grammar.md`) and PACT-02
(`02-operating-envelope.md`), whose terms it uses. It adds runtime requirements, so a middleware built to
v1.4 must change.

| Change | Gap in v1.4 | Resolution |
| ------ | ----------- | ---------- |
| **C1** (a board decides) | **N4-13a** required the supervisor's identity on every decision. A board acts by recorded resolution (PACT-01 N1-G-07a), so the only name available was that of the person who recorded it, who did not decide. | Where `BOD` decides, N4-13a requires the resolution's reference, its date and the name of the person who recorded it, in place of the supervisor's identity. New vector V17. |
| **C2** (addresses that move) | **N4-30** and **N4-37** named roles by address alone. An address changes when the structure is reorganised, so an older anchor could point to the wrong role. | Both require the Role's stable identifier beside each address, `gradient_owner` included (PACT-01 N1-A-05). V11, V13 and V15 check for it. |
| **C3** (a move above the principal) | **N4-19** evicts on a change to the principal's role address, but did not say that moving an ancestor causes one. | Clarification: role reassignment includes a move of any ancestor. New vector V18. |
| **C4** (a revoked bypass) | **N4-10** re-holds an approved action when an emergency bypass has expired. PACT-02 N2-EB-02a also lets a bypass be revoked early, and an approval given after that would have run under it. | N4-10 covers both. New vector V16. |
| **C5** (a bypass ends while its envelope is cached) | **N4-19** did not evict a cached envelope when the emergency bypass that widened it ended, so a middleware could go on serving the wider envelope until the TTL ran out, up to 5 minutes. | N4-19 evicts when the bypass ends, for any reason, including expiry, revocation, a move, or its approver taking the beneficiary role, and checks expiry at every lookup. N4-20 adds `EmergencyBypassEnded`. New vector V19. |

**Conformance vectors.** V16 to V19 are added. V11, V13 and V15 now also require the stable identifier. The
others are unchanged. Anchors written under v1.4 or earlier carry no stable identifier and are not rewritten.

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). Citing specs requiring re-validation:
`eatp/00-suite-conformance.md`, `eatp/09-tiered-audit-dispatcher.md` and
`interoperability/02-mcp-transports.md`. The text of N4-21 to N4-29 (binding **D7**) is unchanged.

Origin: found while preparing PACT-01 and PACT-02 v1.0, published with this version.

---

## v1.4 amendment

A MINOR amendment. It adds two runtime requirements, so a middleware built to v1.3 must change.

| Change | Gap in v1.3 | Resolution |
| ------ | ----------- | ---------- |
| **B1** (an expired bypass) | **N4-10** re-holds an approved action when a `force_install` entry has lapsed, but not when an emergency bypass has. An approval given after the bypass expired would run under the widened envelope captured before it, although PACT Core Thesis §9 requires expiry to be hard-enforced. | N4-10 covers both. New vector V14. |
| **B2** (who acted) | **N4-30** did not list the acting principal, so a verdict anchor could not be compared with a record of who holds authority. | N4-30 requires `agent_id` and the role address. New vector V15. |

**Conformance vectors.** V14 and V15 are added. V1 to V13 are unchanged.

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). Citing specs requiring re-validation:
`eatp/00-suite-conformance.md`, `eatp/09-tiered-audit-dispatcher.md` and
`interoperability/02-mcp-transports.md`. The text of N4-21 to N4-29 (binding **D7**) is unchanged.

---

## v1.3 amendment

A MINOR amendment. It adds runtime requirements, so a middleware built to v1.2 must change. Through v1.2
a Held action had no required end, its outcome had no fixed values, and the verdict anchor did not say
whose gradient produced it.

| Change | Gap in v1.2 | Resolution |
| ------ | ----------- | ---------- |
| **A1** (a hold ends) | Nothing required a Held action to be resolved, so a queue could grow without limit while the record looked like governance working. | New §3.8, **N4-34** to **N4-38**: two deadlines on every hold; expiry never executes the action. |
| **A2** (outcomes) | **N4-13a** required "the resolution decision" and gave no values, so records from two implementations could not be compared. | N4-13a fixes five values, says when a decider is named, and moves the record to the `delegation` tier. |
| **A3** (whose gradient) | PACT Core Thesis §5.4 detects gradient dereliction per supervisor, but no anchor named the supervisor. | **N4-30** and N4-13a require `gradient_owner`. |
| **A4** (vacancy and the cache) | A vacancy changes the effective envelope without changing any record **N4-19** listened for. A narrowed envelope is recorded as `envelope_narrowed`, which it did not listen for either. | N4-19 adds both events. N4-20 adds `VacancyTransition`. |

**Conformance vectors.** V11 to V13 are added. V1 to V10 are unchanged.

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). Citing specs requiring re-validation:
`eatp/00-suite-conformance.md`, `eatp/09-tiered-audit-dispatcher.md` and
`interoperability/02-mcp-transports.md`. The text of §6 (N4-21 to N4-29, binding **D7**) is unchanged.
N4-36 states one consequence for a hold created under N4-27.

---

## v1.2 erratum

A MINOR erratum. It re-pins this spec's `eatp/08-algorithm-identifier.md` citation from `@v1.0` to
`@v1.1.1` and performs the re-validation that pin was held open for. Like v1.1 and
unlike v1.0.1/v1.0.2 it is **not** documentation-grade: §9's milestone effects change for a class of
chained parent, so a middleware built literally to v1.1 must change behaviour. No conformance vector
changes and **no D7 surface is touched**.

| Erratum                                        | Defect in v1.1 | Resolution |
| ---------------------------------------------- | -------------- | ---------- |
| **E7** (migration restatement narrower than its owner) | §9 restates the `eatp/08` §7.2 transition table for the **implicit-v1 population only**. The 2028-Q3 milestone names D2a alone; the 2028-Q4 Compatible-Legacy carve-out reaches only *"systems whose chains contain pre-adoption v1 records"*; the 2030 milestone states no rejection code. `eatp/08` v1.1 §7.2 and `eatp/00-suite-conformance.md` v1.1 §4 sunset **both** legacy populations jointly — no-field implicit-v1 **and** the D2d pre-registry explicit form — and require `pre-registry-form-after-sunset` after 2030. A middleware built to §9 as written rejects, from 2028-Q4, a chained parent that `eatp/08` §4.5 requires it to accept through 2030, and rejects it after 2030 with no defined code. This is a suite restatement binding **more narrowly than the clause it restates**. | §9 is restated over both populations at every milestone, cites `eatp/00` §4 as the normative suite-level home, adds the D2a/D2d acceptance-logging obligation and the `pre-registry-form-after-sunset` code, and closes with an owning-table-governs clause. §6.3 states the D2d parent disposition; §0, §11, §12 and the Appendix A inventory inherit **D2a/b/c/d**. |

**Re-pin.** The `eatp/08-algorithm-identifier.md` citation moves `@v1.0` → `@v1.1.1` at every site and
the §0.2 Pin-register hold is discharged and its row removed. Re-validated, not blindly
re-pinned: E7 **is** the re-validation of the migration surface, which is why the hold was recorded when
this spec's own v1.0.1 re-pin erratum ran past it. `eatp/10-shamir-recovery.md` moves `@v1.1` →
`@v1.1.1`, `eatp/11-posture-store.md` `@v1.1` → `@v1.1.1`, `interoperability/02-mcp-transports.md`
`@v1.1` → `@v1.2` and `eatp/07-conformance.md` `@v0.2` → `@v0.3` — each suffix-only, since none of those
errata amends a surface this spec inherits (EATP-10's is its §9.5 parent path, EATP-11's its
evidence-hash surface not **D5**, MCP-02's its `alg_id` encoding not the shared hook contract or **D7**,
and EATP-07's v0.3 change is additive and leaves the conformance-level taxonomy this spec cites at §0
untouched).

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). Citing specs requiring re-validation:
`eatp/00-suite-conformance.md`, `eatp/09-tiered-audit-dispatcher.md` and
`interoperability/02-mcp-transports.md`. E7 touches §9, §6.3 and the citation inventories of §0, §11,
§12 and Appendix A, and amends **no** D7 surface (§6 N4-21 … N4-29 are unchanged), so a **suffix-only
re-pin** to `@v1.2` is sufficient for all three.

---

## v1.1 erratum

A MINOR erratum. Unlike v1.0.1 and v1.0.2 this one is **not** documentation-grade: it changes the
tier a conformant middleware dispatches its non-blocking verdict anchors to, and changes the expected
result of conformance vector V2. An implementation built literally to v1.0.2 emits those anchors to a
tier a reference `AuditDispatcher` rejects, so it was never able to pass V2 against one; correcting
the name is what makes the vector runnable. A deployment that worked around the defect by
_provisioning_ a non-reference `verification` tier does have live anchors on a tier this spec no
longer names, and MUST re-target them to `verify`.

| Erratum                                    | Defect in v1.0.2                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Resolution                                                                                                                                                                                                                                                                                                                                   |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **E3** (undefined tier name)               | §8 **V2** and the §11 cross-reference dispatch verdict anchors to a tier named `verification`. `eatp/09-tiered-audit-dispatcher.md` §4.1's reference tier set has never contained it; the verify-class tier is **`verify`**. Under `eatp/09@v1.0` this was a harmless misnomer — that version attached no recognition consequence to a non-reference name. **`eatp/09` v1.1 declared the five-tier set authoritative at the reference level and routed every unrecognised name to `unknown-tier` (N9-D-02)**, so a reference dispatcher now rejects the anchor and V2 cannot pass. The name is a survival of the planning-stage tier vocabulary that the published §4.1 set did not adopt. | `verification` → **`verify`** at both sites. §3.3 gains a normative **Tier** column and **N4-8a**, so the assignment has a single owning clause instead of living only inside a vector.                                                                                                                                                      |
| **E4** (dangling internal cross-reference) | §6.3 routes the verdict anchor "with priority and tier **per the table in §3.3**". The §3.3 table carried Zone / Strict / Shadow columns and **no tier column** — the only place this spec named a verify-class tier normatively was V2, which named it wrong (E3). The instruction pointed at nothing.                                                                                                                                                                                                                                                                                                                                                                                    | §3.3's table gains the **Tier** column, and **N4-8a** enumerates the clauses that override the per-zone tier (N4-25, N4-27, N4-31 with N4-33). §6.3's reference now resolves.                                                                                                                                                                |
| **E5** (dangling section reference)        | §10.1 attributed "the cross-tier impossibility theorem" to `eatp/09` **§3.4**. That section is `seal(tier, until) -> SealReceipt`; the theorem is at **§5.3**. The misdirection pointed a re-validating reviewer at the one section the `eatp/09` v1.1 erratum _did_ change (seal semantics) for a claim that section does not make.                                                                                                                                                                                                                                                                                                                                                       | The citation now reads `eatp/09-tiered-audit-dispatcher.md` v1.3 §5.3.                                                                                                                                                                                                                                                                     |
| **E6** (unowned priority vocabulary)       | §11 attributed a "priority enum (`Async`, `PriorityFlush`, `Sync`)" to `eatp/09`. That spec defines no priority vocabulary — the word does not occur in it — and its `dispatch(anchor, tier)` signature (§3.1) accepts no priority argument, so the attribution was false.                                                                                                                                                                                                                                                                                                                                                                                                                 | The §11 bullet now claims from `eatp/09` only what `eatp/09` provides, and records the priority vocabulary as owned by **§3.3 of this spec**. **No priority value changes and no clause is weakened**; only the attribution. Whether the dispatcher SHOULD carry a priority parameter is a suite-level question left open, not settled here. |

**Re-pin.** This spec's `eatp/09-tiered-audit-dispatcher.md` citation moves `@v1.0` → `@v1.1.1` at
every site, and the §0.2 Pin-register hold is discharged and its row removed.
Re-validated, not blindly re-pinned: E3 and E4 above **are** the re-validation of the §4.1 tier set —
the surface that made this spec not a D4-only consumer and so never eligible for the `eatp/09` §11
deferral. N9-S-01 (sealed-tier dispatch acceptance) does not reach this spec: it dispatches to
`safety` and `verify`, neither of which is indefinitely sealed. D4 itself is unchanged from `eatp/09`
v1.0 through v1.1.1 per that spec's §11.

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). Citing specs requiring re-validation:
`eatp/00-suite-conformance.md`, `eatp/09-tiered-audit-dispatcher.md` and
`interoperability/02-mcp-transports.md`. Each cites this spec for **binding D7** (fail-closed default
/ FailAudited sub-conformance) or as a navigational cross-reference; E3–E6 touch §3.3, §6.3, §8 V2,
§10.1 and §11 and amend **no** D7 surface (§6 N4-21 … N4-29 are unchanged), so a **suffix-only
re-pin** to `@v1.1` is sufficient for all three.

**Paired-spec note.** `interoperability/02-mcp-transports.md` carries the identical defect (a
`decision` tier) from the same planning-stage vocabulary and is amended to v1.1 in the same change
set, satisfying the paired-spec rule as it then stood. Both
specs keep the shared hook contract at v1.0, so N4-15 sees no drift.

---

## v1.0.2 erratum

Two self-contradictions in v1.0.1, both documentation-grade: no runtime requirement changes, and an
implementation conforming to either prior reading remains conformant.

| Erratum                             | Defect in v1.0.1                                                                                                                                                                                                                                                                                                                                                                                                                                                            | Resolution                                                                                                                                                                                                                                        |
| ----------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **E1** (FailClosed reason-code set) | §6 **N4-21** closed the enumeration with _"MUST be one of"_ over five codes; **N4-23**, four lines later, blessed a conformant Held variant emitting a sixth — `engine_unavailable_held` — that was not in the list. The two clauses could not both be satisfied.                                                                                                                                                                                                           | N4-21's enumeration now includes `engine_unavailable_held` and is declared the sole owner of the set; N4-23 cites it rather than introducing the code inline. The set remains closed.                                                             |
| **E2** (`held_resolved` field set)  | §3.6 **N4-10** required _"the supervisor's identity and the original **envelope** hash"_; **N4-13** required _"the supervisor's identity, the resolution decision, and the original **verdict-anchor** hash"_. Neither cited the other and these were the subtype's only two occurrences corpus-wide, so **no single normative field list existed** — an implementation built from one emitted an anchor the other would find incomplete, and both could claim conformance. | New **N4-13a** is the single owning definition and requires **both** hashes; N4-10 and N4-13 cite it and no longer restate the field list. A scope note records that the field set does not vary with the direction of the supervisor's decision. |

**Scope note on N4-21.** The enumeration is scoped to the **unavailability** conditions listed in §6 —
not to every `Blocked` reason. `N4-5`'s `mcp_call_without_server_envelope` is a `Blocked` reason outside
this set and is unaffected.

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). Citing spec requiring re-validation:
`interoperability/02-mcp-transports.md` — which pins this spec and is unaffected in substance by either
erratum (neither changes a decision it inherits), so a **suffix-only re-pin** to `@v1.0.2` is sufficient,
following the EATP-09/EATP-10 precedent recorded at `eatp/00-suite-conformance.md`.

---

## 0. Conventions

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** in this document are to be interpreted as described in RFC 2119 and RFC 8174.

Conformance levels referenced by this spec follow `eatp/07-conformance.md@v0.11` and the suite-level conformance taxonomy defined in `eatp/00-suite-conformance.md@v1.2` §5: **Compatible-Legacy**, **Conformant**, **Complete**. A sub-conformance level **FailAudited Operator Override** is defined in §6 of this spec.

This spec is one half of a paired-spec drafting (per *Paired specifications* in `interoperability/shared-hook-contract.md@v1.2`). Its companion is `interoperability/02-mcp-transports.md@v1.6`. The two specs share the hook contract published at `interoperability/shared-hook-contract.md@v1.2`. Both specs cite that contract by version; neither duplicates its hook table.

This spec inherits the suite-level cross-cutting decisions D1, D3 from `eatp/08-algorithm-identifier.md@v1.5` (algorithm identifier on every signed audit anchor), D2a/b/c/d from the same spec (implicit-v1 **and pre-registry explicit-form** backward compatibility for verdict audit anchors and their chained parents), D4 from `eatp/09-tiered-audit-dispatcher.md@v1.7` (witness binding for global anchor), and D5 from `eatp/11-posture-store.md@v1.5` (effective-posture function across constraint dimensions). It inherits D8 (`force_install` ⊆ ancestor envelope chain) from `pact/05-envelope-schema.md@v1.7` and enforces it at invocation time. It co-owns D7 (fail-closed under unavailability; FailAudited sub-conformance) with `interoperability/02-mcp-transports.md@v1.6`. Citations are version-pinned per `eatp/00-suite-conformance.md@v1.2` §3.

It inherits the signed layout of an Audit Anchor, and the conventions its profiles use, from `eatp/02-trust-lineage-chain.md@v0.9` Element 5 (B-0 to B-7 and *Profile conventions*). It owns **B-8**, the profile of a resolved hold (§3.6).

## 0.1 Errata summary (v1.0.1)

This version is a PATCH erratum: it re-pins this spec's citation of `pact/05-envelope-schema.md` from `@v1.0` to `@v1.1` and records the re-validation of the inherited surfaces. It changes **no normative requirement, conformance vector, or runtime behaviour** of this spec.

PACT-05 v1.1 corrected its §3.6 authoring schema (B1) and redesigned its §4.2 classification reconciliation (B2). This spec inherits `binding D8`, the §5 permission-to-dimension mapping, and the §4.2 reconciliation table. Re-validation conclusion:

- **§4.2 (Data Access ordinal comparison, §3.4 of this spec).** PACT-04 compares classifications by the **PACT-canonical ordinal** (N7-C-02 of PACT-05), and the PACT-canonical ordinals (`C0`=0 … `C4`=4) are **unchanged** by B2. B2 changed only the wire-token ↔ PACT-level mapping (a serialization detail PACT-04 does not compare on). PACT-04's ordinal-comparison inheritance is therefore unaffected.
- **§5 mapping + D8 ancestor-chain (B1).** B1 renamed PACT-05 authoring fields to the canonical `$defs`; PACT-04 consumes the §5 mapping table and the D8 chain semantics, neither of which changed shape. Unaffected.

No behaviour change; this spec re-pins to `@v1.1` and confirms its inheritance holds.

### 0.2 Pin register

Cross-spec citations in this document whose pinned version diverges from the cited spec's current
version, with the review that put each one there. Required by `eatp/00-suite-conformance.md` §3.4;
checked mechanically by the Foundation. A pin equal to its target's current version needs no
row. **`Reviewed against` is the version actually read when reaching the verdict** — a hold expires
when the cited spec moves past it, so a hold is re-earned at each amendment, never inherited.

_No divergent pin: as of v1.2 every cross-spec citation in this document is current. The `eatp/08-algorithm-identifier.md` `@v1.0` hold recorded on 2026-08-23 is **discharged** — see the v1.2 erratum E7 for the re-validation that discharged it._

_`pact/05-envelope-schema.md` re-pinned `@v1.1` → `@v1.2` on 2026-12-23. **Reviewed against** v1.2, which corrects the direction of classification-ceiling comparison (the lower ordinal is the more restrictive) says that `force_install` is one of two widening primitives, and adds the installer Role's stable identifier to the `force_install` anchor. **Basis:** this spec inherits D8, §4 and §5. D8 and §5 are unchanged. The Data Access check in §5.1 of this spec, `request.classification ≤ envelope.max_classification`, already treats the ceiling as an upper limit on ordinals, and no clause here says that a higher ordinal is the tighter ceiling or that `force_install` is the only widening path. This spec refers to the `force_install` ledger entry and does not restate the anchor's fields. The re-pin changes no text here; the v1.5 amendment is separate. An engine built to PACT-05 V3 as printed in v1.1 may hand this middleware too wide a ceiling and must be rechecked._

_`eatp/11-posture-store.md` re-pinned `@v1.1.1` → `@v1.2` on 2026-12-23. **Reviewed against** v1.2, which ends a raise made on evidence when the evidence ends. **This spec is affected in substance**: N4-19 could serve a cached envelope after the posture beneath it had fallen, and N4-10 could run an approved action after it. The v1.6 amendment is the re-validation. The D5 formula is unchanged._

_`pact/05-envelope-schema.md` re-pinned `@v1.2` → `@v1.3` on 2026-12-23. **Reviewed against** v1.3, which applies a skill's posture floor at every execution (N7-V-04a) and corrects a broken reference. **Basis:** a suspended binding grants nothing, so the engine refuses its actions as it refuses any action outside the envelope, and the falls that suspend a binding are eviction events under N4-19. **N4-10 is affected**: it now re-holds an approved action whose binding has been suspended (v1.6, F2). D8, §4 and the rules of §5 are unchanged._

_`eatp/07-conformance.md` re-pinned `@v0.5` → `@v0.6` on 2026-12-23. **Reviewed against** v0.6, which adds a pointer to EATP-11 N3-EP-08. **Basis:** this spec cites it for the conformance levels and the Strict and Shadow modes, which are unchanged._

_`pact/02-operating-envelope.md` re-pinned `@v1.0` → `@v1.0.1` and `eatp/10-shamir-recovery.md` `@v1.2` → `@v1.3` on 2026-12-23. **Reviewed against** v1.0.1 and v1.3. **Basis:** `pact/02` v1.0.1 brings its statement of held-action resume (`N2-EE-05` point 4) into line with N4-10 as amended here; the end of a bypass, which this spec cites, is unchanged. `eatp/10` v1.3 changes the inputs of its vector V6 and keeps a dimension at `Pseudo-Agent` after a recovery; the cooling-off interval is unchanged._

_`eatp/00-suite-conformance.md` re-pinned `@v1.0.1` → `@v1.0.2` on 2026-12-23. **Reviewed against** v1.0.2, which changes N-suite-7 (§2.6) only. **Basis:** this spec cites §4, which is unchanged. Suffix-only._

_`eatp/09-tiered-audit-dispatcher.md` re-pinned `@v1.2` → `@v1.3` on 2026-12-23. **Reviewed against** v1.3, which adds the kept `DispatchReceipt` and the signed-tier check (§3.2), `prior_anchor_hash` on a purge (§4.3), profiles (§4.4), the Merkle construction (§5.2) and clauses 7 to 9 of N9-X-03. **Basis:** the tiers of §4.1 are unchanged except that `delegation` now lists results of actions held and then approved, which N4-11 requires. The two phrases §3.3 quotes for `verify` and `safety` are still there word for word. N9-D-02, D4 and §5.3 are unchanged._

_`eatp/08-algorithm-identifier.md` re-pinned `@v1.1.1` → `@v1.2` on 2026-12-23. **Reviewed against** v1.2, which amends D1 (§3.4: an anchor carrying `record_format` is hashed as `eatp/02` B-7(b-bis) states) and exempts anchors already in a chain from re-signing (§7.3). **Basis:** D1 is **affected**: §6.3 cites B-7(b-bis) for the hash of a parent. D2a to D2d, D3 and the schedule of §7.1 and §7.2, which §9 restates, are unchanged._

_`interoperability/02-mcp-transports.md` re-pinned `@v1.2` → `@v1.3` on 2026-12-23. **Reviewed against** v1.3, which names the unsigned member that carries the transport tag and maps N4, V1 and V2 to the new anchor layout (N4). **Basis:** the paired specification. N4 and V1 there now leave out the transport tag, times and chain position when two anchors are compared, and use one content-hash key, as V10 here does. N2, N6 and the hook-contract version are unchanged. §3.3 there routes a hold after a transport failure to `safety`, as N4-8a does._

_`eatp/11-posture-store.md` re-pinned `@v1.2` → `@v1.3` on 2026-12-23. **Reviewed against** v1.3, which gives the posture anchors a fixed layout (§6.5), makes `reason` a code (N3-T-01) and forbids new identifiers that contain `@` (N3-R-04). **Basis:** D5, N3-EP-08, N3-EP-09, N3-EP-11 and the transition event of N3-A-01 are unchanged. The cache of N4-19 subscribes to that event, whose subtype is now `posture_transition`._

_`pact/05-envelope-schema.md` re-pinned `@v1.3` → `@v1.4` on 2026-12-23. **Reviewed against** v1.4, which gives its anchors profiles (§6.6.1), records a call to a server without an envelope by its verdict anchor (N7-T-03) and records a fixed acknowledgement marker (N7-FI-03). **Basis:** D8, §4.2, the mapping of §5.1, except the row for a server without an envelope, and the expiry of §7.5 are unchanged. `force_install` no longer permits calls. N7-T-03 is **affected**: the verdict anchor is now the only record of a call to a server without an envelope, which is what N4-31 and §6.3.1 provide._

_`pact/01-accountability-grammar.md` re-pinned `@v1.0` → `@v1.1` on 2026-12-23. **Reviewed against** v1.1, which gives its anchors profiles (§6.2) and carries names as commitments (N1-R-02, N1-V-17). **Basis:** N1-A-05 to N1-A-07 and N1-G-07a are unchanged. N1-R-02 now carries the name of the person who recorded a resolution as a commitment, as N4-13a and B-8 do._

_`pact/02-operating-envelope.md` re-pinned `@v1.0.1` → `@v1.1` on 2026-12-23. **Reviewed against** v1.1, which gives its anchors profiles (§13.2.1), matches recipient lists on identifiers (N2-DM-12) and requires a bypass reason to be a reference (N2-EB-01). **Basis:** N4-10 and N4-19 cite N2-EB-01a, N2-EB-02 and N2-EB-02a. All three are unchanged. N2-EB-02b, not cited there, now carries the reviewer's name as a commitment. N2-DM-12, N2-DM-07 and N2-TC-01 are **new demands on the verdict anchor**, met in N4-30 and §6.3.1._

_`eatp/10-shamir-recovery.md` re-pinned `@v1.3` → `@v1.4` on 2026-12-23. **Reviewed against** v1.4, which makes the `RecoveryRitualRecord` an Audit Anchor whose people are carried as commitments (§9.1, N8-A-03 to N8-A-09). **Basis:** the cooling-off interval (N8-PO-02) is unchanged._

_`eatp/00-suite-conformance.md` re-pinned `@v1.0.2` → `@v1.1` on 2026-12-23. **Reviewed against** v1.1, which restates D1 and D7 as amended (§2.2, §2.7) and notes where `alg_id` sits in substrate framing (§2.1). **Basis:** §9 here cites §4, which is unchanged. N-suite-4 (§2.7) now restates N4-21 as amended._

_`eatp/07-conformance.md` re-pinned `@v0.6` → `@v0.7` on 2026-12-23. **Reviewed against** v0.7, which excludes an Audit Anchor already in a chain from automatic re-signing and names all nine clauses of N9-X-03. **Basis:** cited for the levels and for the Strict and Shadow modes, which are unchanged._

_`eatp/09-tiered-audit-dispatcher.md` re-pinned `@v1.3` → `@v1.4` on 2026-12-23. **Reviewed against** v1.4, which fixes the signed form of a `DispatchReceipt` (N9-D-06), refuses a second dispatch of the same signed anchor where it carries `record_format` (N9-D-07), allows a `null` range on `tier_compacted` and `tier_purged` (§4.4), and extends N9-X-01 and N9-X-03 (keys, markers, purge receipts, head proofs, evidence lines and the end of an export). **Basis:** the tiers of §4.1, the two phrases §3.3 quotes, N9-D-02, D4 and §5.3 are unchanged. N9-D-07 is keyed on signed bytes. The verdict, resolution and result anchors of one action differ in theirs, so all are still accepted._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.4` → `@v0.5` on 2026-12-23. **Reviewed against** v0.5, which bars an old-form anchor from a tier that has ever accepted its emitter's adoption anchor, says whose an earlier anchor is, has every adoption marker exported, and says which positions a verifier reports as `position-unproven` (B-0b). **Basis:** the layout and the profile conventions that §6.3 and B-8 use (B-1 to B-7) are unchanged._

_`eatp/00-suite-conformance.md` re-pinned `@v1.1` → `@v1.1.1` on 2026-12-23. **Reviewed against** v1.1.1, which rewords one sentence of §2.7. **Basis:** §9 here cites §4, which is unchanged. §2.7 now carries the same clarification as N4-21._

_`eatp/07-conformance.md` re-pinned `@v0.7` → `@v0.8` on 2026-12-23. **Reviewed against** v0.8, which extends the Level-2 and Level-3 export bullets to match N9-X-03. **Basis:** cited for the levels and for the Strict and Shadow modes, which are unchanged._

_`pact/05-envelope-schema.md` re-pinned `@v1.4` → `@v1.5` on 2026-12-24. **Reviewed against** v1.5, which refuses an install whose envelopes cannot be read or are not in force (N7-V-06), gives each refusal one code (N7-V-07), and says how a refused upgrade is recorded (§6.7). **Basis:** D8, the ordinals of §4.2, the dimension mapping of §5, the expiry of §7.5 and N7-V-04a are unchanged. §5.1 and §5.5 now name the code of an install refused under them; what is refused does not change. N7-V-06 uses `envelope_resolver_unavailable` from N4-21 at install, and there extends it to a signature that cannot be verified. N4-21 governs calls. Its list, and what the code means on a verdict anchor, do not change. An upgrade refused under §6.7 changes no envelope in force, so N4-19 has nothing to evict._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.5` → `@v0.6` on 2026-12-24. **Reviewed against** v0.6, which lists `pact/03`, `pact/06`, `pact/07` and the new versions of `eatp/09` and `pact/04` in the table after B-0, points to the new profiles, lets type `c` commit to another value where a profile says so, and amends B-0b for compacted runs and for emitters whose anchors one dispatcher key signs. **Basis:** the layout and the profile conventions that §6.3 and B-8 use (B-1 to B-7) are unchanged._

_`eatp/09-tiered-audit-dispatcher.md` re-pinned `@v1.4` → `@v1.5` on 2026-12-24. **Reviewed against** v1.5, which names under `delegation` in §4.1 the access decisions that `pact/03` N3P-B-07 sends there, and excepts them from `verify`. v1.5 also fixes the compacted block (N9-R-03), says what a replaced dispatcher key still proves (N9-G-05), and extends clauses 3 to 5 of N9-X-03. **Basis:** D4, N9-D-02, §5.3 and the two phrases §3.3 quotes are unchanged. The exception in the `verify` row concerns access decisions under `pact/03`. A `pact_verdict` issued beside one keeps the tier of N4-8a._

_`pact/07-limits-schedule-binding.md` `@v1.0` is a new citation on 2026-12-24. **Reviewed against** v1.0. **Basis:** N4-43 takes the conditions of N7A-T-02, N7A-D-01, N7A-D-04, N7A-D-07 and N7A-D-08, their codes from §9, and the envelope hash from N7A-C-08. It adds no condition._

_`eatp/08-algorithm-identifier.md` re-pinned `@v1.2` → `@v1.3` on 2026-12-24. **Reviewed against** v1.3, which accepts an implicit-v1 record at the start of a chain that has since moved to `alg_id` (D2a, §4.1 condition 3), and says how "previously" is judged in D2b and D2d. **Basis:** D1, D2c and D3 are unchanged. This spec applies D2a, D2b and D2d by reference and restates none of their conditions, so §6.3 stands: a legacy parent is accepted or refused as that spec says. The schedule of §7.1 and §7.2, which §9 restates, is unchanged._

_`eatp/00-suite-conformance.md` re-pinned `@v1.1.1` → `@v1.2` on 2026-12-24. **Reviewed against** v1.2, which restates N-suite-3 (§2.3) after D2a changed. **Basis:** §9 here cites §4, which is unchanged. N-suite-4 (§2.7) is unchanged._

_`eatp/07-conformance.md` re-pinned `@v0.8` → `@v0.9` on 2026-12-24. **Reviewed against** v0.9, which extends the Level-2 and Level-3 export bullets to match N9-X-03. **Basis:** cited for the levels and for the Strict and Shadow modes, which are unchanged._

_`pact/01-accountability-grammar.md` re-pinned `@v1.1` → `@v1.2` on 2026-12-24. **Reviewed against** v1.2, which reports bridge load in totals and shows one approver's counts to that approver alone (N1-B-12, N1-R-05, N1-R-07), and has the systems refuse a list, ranking, series or export by person (N1-R-08). **Basis:** N1-A-05, N1-A-06, N1-A-07, N1-G-07a, N1-R-02 and N1-V-17 are unchanged. N1-R-08 binds the systems that hold the records of `pact/01` §6. It changes nothing that a verdict anchor carries._

_`pact/02-operating-envelope.md` re-pinned `@v1.1` → `@v1.2` on 2026-12-24. **Reviewed against** v1.2, which limits who sees one supervisor's figures (N2-DR-04, N2-DR-06 to N2-DR-09), bars peers from a degeneracy finding (N2-DG-05) and has the systems refuse a ranking, a series or an export (N2-DR-08a). **Basis:** N2-DM-07, N2-DM-12, N2-EB-01, N2-EB-01a, N2-EB-02, N2-EB-02a, N2-EB-02b, N2-EE-01a, N2-EE-05 and N2-TC-01 are unchanged. N2-DR-08a binds the systems that hold verdict anchors, and changes neither what an anchor carries nor when it is issued._

_`pact/05-envelope-schema.md` re-pinned `@v1.5` → `@v1.6` on 2026-12-24. **Reviewed against** v1.6, which changes what the force-install ledger answers (N7-FI-05) and ends an expired `force_install` grant even where the envelopes cannot be read (N7-FI-06, item 4). **Basis:** D8, the ordinals of §4.2, the dimension mapping of §5, N7-FI-03, N7-T-03, N7-V-04a, N7-V-06 and N7-V-07 are unchanged. N4-5 refers to one ledger entry by its reference, which N7-FI-05 still allows. §7.5 is **changed**: at the timestamp a grant that cannot be reconciled ends, and the skill is granted nothing. N4-10 still re-holds an approved action on that expiry. N4-19 evicted the cached envelope only for `mcp:<server-name>` permissions, and now does so for every one (J2). The codes that item 4 uses are already in N4-21 and §6.3.1. Item 4 requires a refusal in every `FailureMode`. N4-25 now says so, and bars N4-23, N4-25, N4-27 and N4-28 for that action (J1)._

_`eatp/08-algorithm-identifier.md` re-pinned `@v1.3` → `@v1.4` on 2026-12-24. **Reviewed against** v1.4, which does not count a witness run by the Foundation for an adoption or first-v2 marker (D2c, §4.3). **Basis:** D1, D3 and the schedule of §7.1 and §7.2, which §9 restates, are unchanged. §9 accepts a legacy parent only on a head date witnessed under §4.3 there, so a marker that rests on a Foundation witness no longer supports one. The condition is taken by reference._

_`eatp/09-tiered-audit-dispatcher.md` re-pinned `@v1.5` → `@v1.6` on 2026-12-24. **Reviewed against** v1.6, which does not count a witness run by the Foundation as the external witness, and has a Complete dispatcher say who runs each witness (N9-G-06). **Basis:** the tiers of §4.1, N9-D-02 and §5.3 are unchanged. D4 is **changed** in which witness counts at Complete. §6.3 and §10 rely on that witness and name none._

_`eatp/11-posture-store.md` re-pinned `@v1.3` → `@v1.4` on 2026-12-24. **Reviewed against** v1.4, which refuses a person's posture history to others (N3-S-09), limits evidence about a person (N3-S-10) and treats a principal as a person until it is shown to be software (N3-S-11). **Basis:** D5, N3-A-01, N3-EP-08, N3-EP-09 and N3-EP-11 are unchanged. N4-12 and N4-20 still emit observations for posture promotion. Where the principal is a person, or is not shown to be software, N3-S-10 bars an evaluator from using them as evidence for a raise. That binds the evaluator, and not the middleware that emits them._

_`eatp/00-suite-conformance.md@v1.2` is cited since 2026-12-24 for the conformance levels (§5), D7 (§2.7) and the citation rule (§3), as well as for the migration schedule (§4). The cited sections state these rules. The hook contract that N4-15 names is the same contract at the same version, now at `interoperability/shared-hook-contract.md`. Under its *Paired specifications*, a paired re-draft now follows only from an amendment that changes the contract; any other amendment needs the other specification to be re-validated and re-pinned. No requirement on an implementation changes, so this document's version does not move._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.6` → `@v0.7` on 2026-12-25. **Reviewed against** v0.7, which says how an anchor's signature is made and written (B-7(i)) and what `lineage_hash` covers (B-7(j)), and closes the signed members of Genesis, Delegation, Constraint Envelope and Capability Attestation records that carry its new format marker (LR-1 to LR-7). **Basis:** the layout and the profile conventions that §6.3 and B-8 use are unchanged. `lineage_hash` and the signature of a verdict anchor now each have one stated form, and no clause here gave another._

_`eatp/07-conformance.md` re-pinned `@v0.9` → `@v0.10` on 2026-12-25. **Reviewed against** v0.10, which names SIG-1 to SIG-5 of `eatp/08`, and B-7(j) and the format marker of `eatp/02`, at Levels 1 and 2. **Basis:** cited for the levels and for the Strict and Shadow modes, which are unchanged._

_`eatp/08-algorithm-identifier.md` re-pinned `@v1.4` → `@v1.5` on 2026-12-25. **Reviewed against** v1.5, which says what an Ed25519 signature covers, how it is checked and how it is written (§3.5, SIG-1 to SIG-5), adds three error codes and vectors V10 to V12, and has D2a read the date of a Genesis Record from `created`. **Basis:** D1, D3 and the schedule of §7.1 and §7.2, which §9 restates, are unchanged. N4-29 requires a signed marker and leaves its form to that specification, so SIG-1 and SIG-2 apply to it._

_`eatp/09-tiered-audit-dispatcher.md` re-pinned `@v1.6` → `@v1.7` on 2026-12-25. **Reviewed against** v1.7, which applies the signature rules of `eatp/08` §3.5 to receipts and global anchors (§3.2, §5.2), lets an export carry the lineage object (N9-X-01) and adds V13. **Basis:** the tiers of §4.1, N9-D-02, D4 and §5.3 are unchanged._

_`eatp/11-posture-store.md` re-pinned `@v1.4` → `@v1.5` on 2026-12-25. **Reviewed against** v1.5, which has N3-A-02 take the lineage hash of an anchor that carries `record_format` from `eatp/02` B-7(j). **Basis:** D5, N3-A-01, N3-EP-08, N3-EP-09, N3-EP-11 and N3-S-10 are unchanged._

_`pact/05-envelope-schema.md` re-pinned `@v1.6` → `@v1.7` on 2026-12-25. **Reviewed against** v1.7, which has a tool that issues or compiles an envelope refuse a limit name that the schema does not define (N7-S-04), and says whom a change to an ancestor's envelope reaches (§6.6.1). **Basis:** D8, §4.2, §5, §6.5, N7-T-03, N7-FI-06 and N7-V-04a are unchanged. The middleware reads envelopes and issues none, so N7-S-04 does not bind it._

_`interoperability/02-mcp-transports.md` re-pinned `@v1.3` → `@v1.4` on 2026-12-25. **Reviewed against** v1.4, which adds N7 (a Capability Attestation when a connection opens, and proof of possession) and cites version 1.1 of the hook contract. **Basis:** the paired specification. N1 to N6 and vector V1 are unchanged. N7 binds the server before a call reaches the middleware. N4-2 still refuses a call whose `agent_id` is unresolved. Both specifications cite the hook contract at v1.1, as N4-15 requires._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.7` → `@v0.8` on 2026-12-25. **Reviewed against** v0.8, which fixes the form in which a party proves that it holds a key (KP-1 to KP-6), has a delegator obtain that proof before it names a new key in a marked delegation (KP-5), lets `delegate_key` name the key of an agent that signs only such proofs, and says who may issue a Capability Attestation for an agent (LR-7, *Who may attest*). **Basis:** the layout of B-7 and the profile conventions that §6.3 and B-8 use are unchanged._

_`eatp/07-conformance.md` re-pinned `@v0.10` → `@v0.11` on 2026-12-25. **Reviewed against** v0.11, which has Level 1 make and check possession proofs as `eatp/02` KP-1 to KP-5 state, and has Levels 1 and 2 apply *Who may attest* of its LR-7. **Basis:** cited for the levels and for the Strict and Shadow modes, which are unchanged._

_`interoperability/02-mcp-transports.md` re-pinned `@v1.4` → `@v1.5` on 2026-12-25. **Reviewed against** v1.5, which fixes the form of the caller's proof, has every request carry the attestation and a proof of its own, and says which attestations and agents a server accepts (N7, V7, V8). **Basis:** the paired specification. N1 to N6, V1 and the hook contract, which both cite at v1.1, are unchanged. N7 is changed. It binds the server before a call reaches the middleware, so a refusal under it is no verdict. The `agent_id` that arrives is still that of the attestation, and N4-2 still refuses one that is unresolved. A call that was approved before its stream ended is recorded under N4-11 as before._

_`interoperability/02-mcp-transports.md` re-pinned `@v1.5` → `@v1.6` and `interoperability/shared-hook-contract.md` `@v1.1` → `@v1.2` on 2026-12-25. **Reviewed against** those versions, which are amended together with this one. **Basis:** the paired specification and the shared contract, both **affected in substance**. §3.3, §3.4, N4-3, N4-9, N4-11 and §4.2 here are the re-validation. V1 of the paired specification is unchanged, and both cite the hook contract at v1.2, as N4-15 requires._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.8` → `@v0.9` on 2026-12-25. **Reviewed against** v0.9, which lists the profile of `caller_refusals` and the new versions of `eatp/06`, `pact/04` and `interoperability/02` in the table after B-0 and under *Profiles*. **Basis:** the layout of B-7 and the profile conventions that §6.3 and B-8 use are unchanged. The table after B-0 names this version and the value `input_required`._

_`pact/03-knowledge-clearance.md` re-pinned `@v1.0` → `@v1.1` on 2026-12-25. **Reviewed against** v1.1, which lets the approval of a held access count again when a kept result is given later (§6.5, KC-V21). **Basis:** N4-14 is **affected in substance**. It leaves to *A held access* there how far an approval counts for a kept result, and v1.1 says so: the approval counts each time, and every other step is run again. The nine steps and the access record that the `KnowledgeFilter` applies are unchanged._

## 1. Scope

PACT Core Thesis §5.2 specifies the three-layer envelope architecture: a standing `RoleEnvelope`, an ephemeral `TaskEnvelope`, and a computed `EffectiveEnvelope` that is the intersection of all ancestor envelopes. PACT Core Thesis §5.3 establishes monotonic tightening: a child envelope cannot widen its parent. PACT Core Thesis §5.4 specifies gradient composition: gradient does not compose across levels; the immediate supervisor's gradient determines the verification zone (Auto-approved, Flagged, Held, Blocked) for an action evaluated against the EffectiveEnvelope boundary. PACT Core Thesis §5.7 maps every gradient verification to an `Audit Anchor` capturing the EffectiveEnvelope at verification time, in every zone (including Auto-approved). EATP `04-integration.md` enumerates four MCP+EATP integration points (tool call → verify EATP authorization, resource access → capability attestation, server registration → carry attestation, every operation → audit anchor) at sequence-diagram level.

None of these specifies the runtime dispatch surface that translates an inbound MCP tool call into an envelope evaluation: there is no contract-level interface, no failure semantics, no transport-uniform hook surface, no per-call performance contract, and no normative resolution of the time-of-check-to-time-of-use (TOCTOU) window between envelope read and tool invocation.

This specification fills those gaps. It defines:

1. The `McpGovernanceEnforcer` middleware as a typed component with a four-phase per-tool-call lifecycle (pre-tool-call hook → envelope lookup → `PactGovernanceEngine.evaluate` → outcome → post-tool-call hook).
2. The single-pass evaluation property that closes the TOCTOU window within a tool call (PACT Core Thesis §12.9.5).
3. The composition surface with MCP transports, by reference to the shared hook contract `interoperability/shared-hook-contract.md@v1.2`.
4. A normative performance contract: warm-cache O(1) envelope-membership checks; O(k) semantic checks where k is the number of dimensions the tool call touches; cold-cache O(d) where d is the role-hierarchy depth at envelope-resolution time.
5. A normative cache eviction policy: 60-second TTL OR an invalidation event (§5.3, N4-19 item 2), whichever comes first.
6. The fail-closed behavior under engine unavailability, with FailAudited Operator Override as a sub-conformance level constrained by audit severity, rate-limit, and automatic escalation.
7. The default-deny semantics for MCP servers that themselves carry no `ENVELOPE.md`, cross-referenced from `pact/05-envelope-schema.md@v1.7` §5.5 and conformance vector V5 of that spec.
8. Thirty conformance vectors (V1–V30), one of which (V10) co-validates the cross-transport parity claim with `interoperability/02-mcp-transports.md@v1.6` V1.

This spec is paired with `interoperability/02-mcp-transports.md@v1.6`. Both papers must be read together at the same shared-hook-contract version.

### 1.1 Out of scope

- Cryptographic specification of the algorithms used to sign verdict audit anchors (delegated to `eatp/08-algorithm-identifier.md@v1.5`).
- Tiered retention semantics for verdict audit anchors (delegated to `eatp/09-tiered-audit-dispatcher.md@v1.7`).
- The transport framing itself (delegated to `interoperability/02-mcp-transports.md@v1.6`).
- The `ENVELOPE.md` authoring format and permission-to-PACT-dimension mapping table consumed by the engine (delegated to `pact/05-envelope-schema.md@v1.7`).
- The `PostureStore` write surface and its post-recovery cooling-off (delegated to `eatp/11-posture-store.md@v1.5` and `eatp/10-shamir-recovery.md@v1.4`).
- The human-judgment surface that resolves Held actions. The middleware exposes a typed handle for a Held action; the resolution UI, ticket system, or chat-ops surface is implementation-defined. The contract requires only that the resolution decision be carried back into the middleware as a typed event.
- Non-MCP execution paths (in-process tool dispatch, A2A). The middleware is one of several enforcement surfaces. Cross-surface parity is asserted at the engine layer, not at this spec's layer.
- The `KnowledgeFilter` component. The middleware exposes a hook so a `read`-class tool can route through `KnowledgeFilter` before forwarding; the access decision it applies is `pact/03-knowledge-clearance.md@v1.1` §6.5; its interface is implementation-defined.

## 2. Motivation

Three independent failure modes motivate this specification.

**First, dispatch is implementation-defined unless it is specified.** An implementation can invoke MCP tools through ad-hoc adapters that read an ambient capability set, without a typed component mediating the evaluation. EATP authorization taken alone is a boolean: the caller is permitted, or not. The PACT five-dimension envelope cannot be evaluated by a boolean. Two implementations of the same skill can therefore evaluate the same tool call against materially different policy surfaces, and need not produce a verdict audit anchor that captures the boundary the call was checked against. An auditor reading two installations of the same skill at two organizations cannot conclude that the same authority was granted, the same boundary enforced, or the same verdict reached.

**Second, the TOCTOU window between envelope read and tool invocation is unaddressed.** PACT Core Thesis §12.9.5 acknowledges TOCTOU as a class of attack but does not resolve the within-call window. An adversary who modifies an envelope between the read at the start of evaluation and the dispatch to the underlying tool can have the tool execute against a different boundary than was checked. The verdict audit anchor would record the read-time envelope; the actual execution would proceed under a different envelope. This is precisely the kind of silent semantic drift PACT's audit story is supposed to preclude. Resolving this requires a single-pass evaluation property, normatively specified.

**Third, the failure mode under engine unavailability is unresolved.** EATP `04-integration.md` describes the request flow but is silent on what happens when the dispatching engine is unreachable. Two readings are possible: (a) deny the call and surface an error to the caller (fail-closed), (b) auto-approve the call with a high-severity audit anchor (so-called "fail-audited"). PACT's accountability commitment (PACT Core Thesis §3.5, "every action is observed by exactly one accountable human") is structurally defeated if any class of action can execute unaudited or unevaluated. But operational realities of degraded engine availability cannot be ignored. The strict reading is that auto-approval, even with audit, is non-conforming at the Conformant level. Operator override is permissible only as a deliberately-named, rate-limited, time-bounded sub-conformance, not as a default. This spec encodes that resolution.

A skill runtime surface requires a typed dispatch component, a transport-uniform hook surface, a per-call performance contract that survives realistic envelope cache thrash, and a fail-closed contract that does not silently fail open under engine unavailability. None of these are met by the other PACT, EATP, or interop schema text. This spec is the primitive that a skill runtime consumes.

## 3. Middleware lifecycle

### 3.1 Inputs and outputs

A `McpGovernanceEnforcer` is bound at construction time to:

- a `PactGovernanceEngine` reference, providing `evaluate(action, agent, envelope) -> GradientZone`,
- an `EnvelopeResolver`, providing `resolve(agent_id, task_id?) -> EffectiveEnvelope` honouring the invalidation events of §5.3,
- an `AuditSink` (audit anchor emitter; SHOULD honour the tiered dispatcher of `eatp/09-tiered-audit-dispatcher.md@v1.7`),
- an `ObservationSink` (event sink for the posture-promotion telemetry pipeline of `eatp/11-posture-store.md@v1.5`),
- a `Mode` enum: `Strict | Shadow`,
- a `FailureMode` enum: `FailClosed | FailAudited` (per §6),
- an optional `ActionResolver` (default consults `pact/05-envelope-schema.md@v1.7` §5; see §3.4).

Per call, the middleware receives:

- `tool_name: string` — the name of the tool,
- `tool_arguments: object` — tool inputs,
- `input_responses: object[]` — only where the client has answered questions during this call: its answers, one object for each round (`interoperability/02-mcp-transports.md@v1.6` N8),
- `agent_context: AgentContext` containing `agent_id`, `task_id` (optional), `role_address`, `role_stable_id`, `posture_at_call_time`, `skill_id` and `transport_metadata`,
- `transport_metadata: TransportMeta` — the transport tag and the JSON-RPC `id` of the request, and on an older MCP revision the session, where there is one.

It returns:

- `Decision { zone: AutoApproved | Flagged | Held | Blocked, reason: string, audit_anchor_id: string, mode: Strict | Shadow }`, and, for `Held` in Strict mode, a `pending_action_handle` resolvable through the human-judgment surface.

The four-phase lifecycle below is the normative contract. Implementations MAY add phases (e.g., a metrics-emit phase) but MUST NOT remove or reorder the four phases described here.

### 3.2 Pre-tool-call hook

The pre-tool-call hook is invoked by the transport on every tool invocation, before any handler dispatch. Per `interoperability/shared-hook-contract.md@v1.2` invariant I1, the transport blocks on the middleware verdict before forwarding; asynchronous fire-and-forget is non-conforming.

The hook MUST:

> **N4-1 (envelope resolution)**: Resolve `EffectiveEnvelope` via `EnvelopeResolver.resolve(agent_id, task_id?)`. The resolver MUST honour the cache eviction policy in §5.3. If the cache reports staleness (per the invalidation events listed in §5.3), the resolver MUST re-fetch before returning.

> **N4-2 (principal-resolution fail-closed)**: Refuse to operate if any of `agent_id`, role address, or per-dimension posture is unresolved. Refusal is `Decision { zone: Blocked, reason: "unresolved_principal", ... }`. This refusal is fail-closed at the principal-resolution layer regardless of the configured `FailureMode` (see §6); FailAudited Operator Override does NOT apply at the principal-resolution layer.

> **N4-3 (single engine call)**: Call `PactGovernanceEngine.evaluate(action, agent, envelope)` exactly once each time `pre-invocation` fires. The action is a structured representation of `(tool_name, tool_arguments)`, and of `input_responses` where the call has them, produced by the `ActionResolver`. The middleware MUST NOT perform its own dimension classification; that mapping is delegated to `pact/05-envelope-schema.md@v1.7` §5 (the permission-to-dimension table). The engine returns a `GradientZone` along with the dimension(s) that bound the verdict; both fields are required for §3.5 audit-anchor capture.

> **N4-4 (knowledge-filter composition)**: If the tool's semantics include knowledge retrieval (the action's dimension set includes `Data Access` and the operation is read-class), additionally invoke `KnowledgeFilter.evaluate(...)` after the engine returns. A KnowledgeFilter rejection MUST coerce the zone to `Blocked` regardless of the engine verdict, with reason `knowledge_filter_rejected`. A KnowledgeFilter accept does NOT widen the engine verdict; the engine remains the binding boundary on every other dimension.

> **N4-5 (envelope-less MCP server fallback)**: If the action's dimension set includes `mcp:<server-name>` and the named server has no `ENVELOPE.md` (and no cached envelope exists), the middleware MUST default-deny the call. The audit anchor reason is `mcp_call_without_server_envelope`, severity HIGH. Default-deny applies even if the installer used `force_install=True` at install time, except that the install-time `force_install` is recorded in the audit anchor's `force_install_ledger_ref` field per `pact/05-envelope-schema.md@v1.7` §7.4 (the ledger entry permits subsequent invocation only at an explicit operator-confirmed runtime override; this spec MAY require that the runtime override be a separate, time-bounded grant rather than the install-time grant). See §7 of this spec.

> **N4-6 (engine availability)**: If the engine reference is unreachable within the configured `engine_timeout` (default 250 ms; configurable from 50 ms to 5000 ms), apply the `FailureMode` policy in §6. The default `FailClosed` returns `Decision { zone: Blocked, reason: "engine_unavailable", ... }`. `FailAudited` is permitted only at the FailAudited Operator Override sub-conformance and is bounded by the rate-limit and escalation rules in §6.2.

The hook returns a `Decision`. The transport blocks on this `Decision` per shared-contract invariant I1.

### 3.3 Outcome branching

The four zones produce four behaviours, parameterized by `Mode`. The **Tier** column is the audit tier the verdict anchor is dispatched to, and is the table §6.3 refers to.

| Zone          | Tier     | Strict mode behaviour                                                                                                                                                                         | Shadow mode behaviour                                                                                                                   |
| ------------- | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| Auto-approved | `verify` | Forward to underlying tool. Async audit anchor (priority `Async`; the priority vocabulary is owned by this table — see §11).                                                                  | Same as Strict.                                                                                                                         |
| Flagged       | `verify` | Forward to underlying tool. Audit anchor with priority `PriorityFlush`. Out-of-band notification to immediate supervisor per PACT Core Thesis §5.4.                                           | Same as Strict.                                                                                                                         |
| Held          | `verify` | Pause. Persist audit anchor at priority `Sync` BEFORE pause. Suspend tool execution; return a `pending_action_handle` to the caller, as `interoperability/02-mcp-transports.md@v1.6` N8 states. Resume per §3.6 on supervisor approval; abort on denial or expiry (§3.8). | Forward to underlying tool. Persist audit anchor `Sync`. Mark anchor `would_have_held=true`.                                            |
| Blocked       | `safety` | Refuse. Persist audit anchor `Sync`. Return the error `-31011` with `governance_blocked` to caller (`interoperability/02-mcp-transports.md@v1.6` N8). Tool MUST NOT execute.                                                                   | Forward to underlying tool. Persist audit anchor `Sync`. Mark anchor `would_have_blocked=true`. The underlying tool's effects DO occur. |

The tier names are the reference tiers of `eatp/09-tiered-audit-dispatcher.md@v1.7` §4.1, and the mapping follows that section's class-of-event semantics directly: `verify` carries _"All VERIFY outcomes (auto-approved, flagged, held)"_ and `safety` carries _"Constraint violations, BLOCKED verdicts"_. A tier name outside that reference set is rejected by the dispatcher with `unknown-tier` (`eatp/09` N9-D-02), so this column is not a free choice. Note the retention consequence the upstream classification carries: `verify` is 90-day and compactable while `safety` is 7-year and not compactable, so a Held action's resolution record goes to `delegation` instead (N4-13a), where it is kept for 7 years.

> **N4-8a (per-zone tier, and the clauses that override it)**: The verdict anchor for a `Decision` MUST be dispatched to the tier this table assigns to its zone, EXCEPT where a clause of this spec names a different tier for a named condition. The complete set of overrides is: **N4-25** (a FailAudited approval carries zone `AutoApproved` but MUST be dispatched to `safety`), **N4-27** and **N4-28** (an escalation to `Held` MUST be dispatched to `safety`), **N4-31** with **N4-33** (a call into an envelope-less MCP server MUST be dispatched to `safety` regardless of zone), and **N4-23** and a transport failure that returns `Held` (both dispatched to `safety`). No other clause overrides this table. `Mode` never affects the tier: per N4-7 the anchor is byte-identical across Strict and Shadow apart from `mode` and the `would_have_held` / `would_have_blocked` flags.

> **N4-7 (mode affects effect, not record)**: The Strict-vs-Shadow distinction MUST affect execution effect only. The audit anchor MUST be byte-identical for the same `(action, envelope, posture)` regardless of mode, with `mode` and the additive `would_have_held` and `would_have_blocked` flags as the only mode-dependent fields. This rule lifts the `eatp/07-conformance.md@v0.11` Strict-vs-Shadow distinction into the MCP enforcement layer; an organization migrating from Shadow to Strict MUST be able to compare audit corpora directly.

> **N4-8 (verdict reason granularity)**: Every audit anchor's `reason` field MUST identify the dimension(s) that bound the verdict. For Auto-approved, `reason` MUST list the dimensions that were evaluated and passed; for Flagged, `reason` MUST list the dimension and the gradient threshold that was matched; for Held and Blocked, `reason` MUST list the dimension and the constraint value that was breached. A bare `"blocked"` is non-conforming. Where the verdict was set for a reason other than a dimension, `reason` MUST identify that reason and MUST list no dimension. A recipient in a recorded value is reduced as N4-30 states. Free text is left out as N4-30 states.

> **N4-43 (a block that a limits schedule requires)**: This clause applies where the deployment has adopted `pact/07-limits-schedule-binding.md@v1.0`. Where that specification requires an action to be `Blocked`, for its schedule or its correspondence record, the zone MUST be `Blocked` in every `FailureMode`, and N4-23, N4-25, N4-27 and N4-28 MUST NOT be applied. `reason.code` MUST be the code that its §9 gives the condition: `action-class-not-scheduled`, `authority-correspondence-drift`, `authority-uncorresponded`, `schedule-superseded`, `schedule-expired` or `schedule-authority-ended`. `bounds` and `dimensions_bound` are empty, and `gradient_owner` and its stable identifier are `null`. `envelope_hash` follows its N7A-C-08. An action that the engine finds to be beyond the role's own envelope is not such a case: it is `Blocked` by a dimension, and `reason` names that dimension (N4-8).
>
> No approval lifts the block. Where it is in force when the approval or the confirmation of a held action arrives, the action MUST NOT execute. The refusal is a `Blocked` `pact_verdict`, not a resolution, and the hold stays open. Its members are fixed in §6.3.1. Conformance vector V23.

### 3.4 Action representation and `ActionResolver`

The `(tool_name, tool_arguments)` pair is translated into an action record by an `ActionResolver` injected at construction. The default `ActionResolver` consults the permission-to-PACT-dimension mapping table in `pact/05-envelope-schema.md@v1.7` §5 (specifically the rows for `bash:*`, `read_file:./...`, `write_file:./...`, `network:*`, `mcp:<server-name>`, and the `mcp:<server-name-without-envelope>` fallback). Implementations MAY override the resolver for in-house tools whose semantics are not covered by the table.

The action record MUST contain:

- `dimensions: Set[Dimension]` — the PACT dimensions the call touches (subset of `{Financial, Operational, Temporal, Data Access, Communication}`),
- `dimension_values: Map[Dimension, ConstraintValue]` — the value the call requests in each touched dimension (e.g., a numeric amount for `Financial`, a classification level for `Data Access`),
- `tool_classification: ReadOnly | StateChanging | Destructive` — the engine consumes this to compute the gradient zone. The deployment sets it. It MUST NOT be taken from the annotations that a tool gives about itself, which MCP calls untrusted unless the server is trusted,
- `transport_uniform_id: string or null` — a stable identifier independent of transport, which lets V10 compare anchors across transports. It is the HMAC (RFC 2104), with the hash function of the record's `alg_id` and the deployment's content-hash key, of the JCS bytes of `["transport_uniform_id", skill_id, tool_name, tool_arguments, replaced]`, where `skill_id` is `null` if no skill made the call and `replaced` is defined in N4-39. Where the call has `input_responses`, the array has two more elements at its end: `input_responses`, and an array of the pointers of the numbers replaced in it, made as `replaced` is. It is written `hmac-sha256:<key_id>:<hex>` under `eatp-v1`. It MUST NOT include any transport-specific token. It is `null` only where the action cannot be resolved or the key cannot be used (N4-21).

The middleware MUST NOT mutate the action record between resolver-emit and engine-call. A resolver that returns a record with `dimensions` empty MUST be treated as a fail-closed condition (`Decision { zone: Blocked, reason: "action_resolution_failed", ... }`).

> **N4-39 (numbers, and content that cannot be hashed)**: Numbers in `tool_arguments` and `result` are taken at their exact value, before any conversion to floating point. A number whose value is an integer beyond ±(2^53−1) is replaced, before hashing, by a string of its decimal digits, with a leading `-` if it is negative and no exponent. `replaced` is an array of the JSON Pointers (RFC 6901) of the numbers so replaced, relative to `tool_arguments` or `result`, sorted bytewise. It is empty, never absent, where there are none. Every other number is written by RFC 8785 as the nearest IEEE 754 double. Two fractions that differ only beyond that precision, and `1` and `1.0`, therefore give the same value. Some content has no RFC 8785 form: a number that is not finite or, even if an integer, is outside the range of a double; a repeated member name; and an unpaired surrogate. It MUST NOT be hashed. A call with such arguments MUST be `Blocked` with `action_resolution_failed`. A result with such content has a `null` `result_hash`, and the middleware MUST report it to the operator.

> **N4-40 (the content-hash key)**: The content-hash key is at least 256 random bits and is used for nothing else. The deployment MUST name a key custodian. Only the middleware may use the key to make a value, and the key custodian to check one, through a key store that does not export it to the middleware's callers. No agent, skill, tool or MCP server may hold or use it. Every transport of one deployment MUST use the same current key. `key_id` is an opaque identifier, never reused, that reveals nothing about the key.

> **N4-41 (rotation of the content-hash key)**: The deployment MUST replace the key on a schedule it publishes, and at once when disclosure is suspected. A new key has a new `key_id` and applies to later anchors only; earlier anchors are not changed. A retired key MUST be kept, for checking only, while any anchor made under it is kept. Values are comparable only where their `key_id` is the same. An anchor whose key was disclosed has only the protection of an unkeyed hash.

> **N4-42 (what a verifier can check)**: A verifier outside the deployment cannot recompute `transport_uniform_id` or `result_hash` and MUST report them as not independently checked. It can still verify the signature and the chain, and compare values with the same `key_id`. The key MUST NOT be given to it. The key custodian MAY confirm a value for stated content; that confirmation is the deployment's own statement, not independent proof.

### 3.5 Single-pass evaluation property

> **N4-9 (single-pass)**: The middleware MUST NOT re-evaluate the envelope between the pre-tool-call hook and the post-tool-call hook for the same tool call. The `EffectiveEnvelope` captured in the pre-hook is the binding boundary for the entire call, even if the envelope is modified during execution. Modifications take effect on the next tool call. On an older MCP revision, and in a task, the client's answers arrive while the call is open. They are evaluated under the captured envelope. On revision 2026-07-28 they arrive in a new request, which is a new call.

This rule closes the TOCTOU window PACT Core Thesis §12.9.5 acknowledges but does not resolve. An adversary who modifies an envelope concurrently with a call in flight cannot change the verdict the call was evaluated against. The verdict audit anchor records the boundary at evaluation time; that record is faithful to the actual enforcement.

A consequence of single-pass evaluation is that the `EffectiveEnvelope` captured in the pre-hook MUST be carried through to the post-hook in the call's per-call context. The middleware MUST NOT re-resolve the envelope in the post-hook for any reason other than emitting the result anchor; emission consults the captured envelope, not the current one.

A second consequence concerns Held actions. A Held action that resumes after supervisor approval MUST resume against the originally-captured `EffectiveEnvelope`, not a freshly-resolved one. The supervisor approved against THAT envelope; re-resolution at resume time would invite race conditions and contradict the supervisor's actual decision. If the envelope changed during the pause, the change affects only future actions. This extends the single-pass property across the human-judgment pause.

> **N4-10 (held-resume binding)**: When a Held action is resumed after supervisor approval, the middleware MUST evaluate against the `EffectiveEnvelope` captured in the original pre-hook, not against a freshly-resolved envelope. The resume emits a second audit anchor of subtype `held_resolved` carrying the field set defined by **N4-13a** (v1.0.2 erratum — E2), which includes the original envelope hash; PACT Core Thesis §5.7 mapping requires both anchors. If the original envelope's `force_install` ledger entry has expired between hold and resume (per `pact/05-envelope-schema.md@v1.7` §7.5), or an emergency bypass (PACT Core Thesis §9) that widened it has ended, for any reason, including expiry, revocation, a move, or its approver taking the beneficiary role (`pact/02-operating-envelope.md@v1.2` N2-EB-01a, N2-EB-02, N2-EB-02a), the action MUST be re-Held; the supervisor is asked to confirm under the new envelope, not waved through under a stale one. The action MUST likewise be re-Held (v1.6) if, between hold and resume, the evidence behind a posture that the captured envelope depended on, whether the principal's or another's, has ended (`eatp/11-posture-store.md@v1.5` N3-EP-08), or the binding of the skill that proposed it is suspended (`pact/05-envelope-schema.md@v1.7` N7-V-04a). The middleware MUST check both with their owners when the approval arrives, and MUST NOT rely on an event or an audit anchor; where it cannot check, it MUST re-Hold. Evidence renewed under N3-EP-09 before it ended has not ended. An action for which no envelope was captured MUST also be re-Held (B-8). The verdict that re-holds an action has reason code `rehold-confirmation-required`, whatever the cause, with empty `bounds`. The confirmation of any re-Held action MUST be evaluated against the envelope and postures then in force, and MUST be refused with `rehold-outside-envelope` (`pact/02-operating-envelope.md@v1.2` N2-EB-02) where the action falls outside them. A suspended binding grants nothing, so its action is refused, and the reason MUST also name `posture-floor-not-met`, or `posture_store_unavailable` where the installer's posture cannot be resolved. A re-Held action keeps its original `hold_final_deadline` (N4-38). The verdict anchor of the refusal carries `rehold-outside-envelope` as its reason code. Where the binding is suspended, it carries the second reason in `suspension_reason`. N4-23, N4-25, N4-27 and N4-28 MUST NOT be applied to a confirmation. Where it cannot be evaluated, it is refused with the N4-21 code and the hold stays open. A binding suspended because the installer's posture cannot be resolved is refused with `rehold-outside-envelope`, not the N4-21 code. What each of these two verdicts carries is fixed in §6.3.1. Where N4-43 requires a block when the approval or the confirmation arrives, that clause governs in place of this one (v1.8). An approval that no clause here refuses or re-holds, and a confirmation that is not refused, is recorded only after the transport has answered `ready` to `check_hold` (v1.11; *The end of a hold* in `interoperability/shared-hook-contract.md@v1.2`).

### 3.6 Post-tool-call hook

The post-tool-call hook is invoked by the transport after the underlying tool handler completes (or errors), before the response frame is emitted to the caller, per `interoperability/shared-hook-contract.md@v1.2` `pre-response` hook semantics.

The hook MUST:

> **N4-11 (result chaining)**: Capture the tool result (or error) and append a result record to the previously-emitted audit anchor. The chained record carries `result_status` (`success | tool_error | held_pending | input_required`, the last where the result only asks the client for input; a result whose `isError` is `true` is a `tool_error`), `result_hash`, and the wall-clock duration. The chain is one-direction: the result record references the verdict anchor by hash; the verdict anchor MUST NOT be modified after emission. The result record is an Audit Anchor. Where the action was held and then approved, it MUST be dispatched to `delegation`; otherwise it goes to the tier of its verdict anchor. `result_hash` is computed and written as `transport_uniform_id` is (§3.4), over the JCS bytes of `["result_hash", result, replaced]`, where `result` is the tool result or the error.

> **N4-12 (observation emission)**: Emit an `ObservationSink` event with payload `GradientDecision { zone, reason, dimensions_bound, agent_id, posture_at_call_time, would_have_held, would_have_blocked }`. This event is REQUIRED for the posture-promotion telemetry pipeline of `eatp/11-posture-store.md@v1.5`. Absence of this event breaks the trust-posture lifecycle; an organization with the middleware emitting verdicts but not observations MUST be treated as non-conformant on this requirement.

> **N4-13 (held-resolved second anchor)**: For zones that resolved through the Held path (zone in pre-hook was `Held` and the hold has since ended, by a decision, by expiry or by withdrawal), emit a second audit anchor of subtype `held_resolved` carrying the field set defined by **N4-13a** (v1.0.2 erratum — E2). PACT Core Thesis §5.7 row `Action verified, held → resolved` requires both anchors.

> **N4-13a (held_resolved field set — the single owning definition; v1.0.2 erratum E2, amended v1.3, v1.5 and v1.7)**: A
> `held_resolved` anchor MUST carry: the **resolution decision**; the **original verdict-anchor hash**
> (which verdict is being resolved); the **original envelope hash** (under which envelope it was judged);
> and `gradient_owner` as recorded on that verdict anchor (N4-30). Both hashes are REQUIRED, with the
> one exception that B-8 states, and answer different questions.
>
> The anchor MUST also carry `resolving_envelope_hash`, the hash of the envelope in force when an `approved`
> decision took effect, and `null` for every other resolution. It differs from the original envelope hash where a
> re-hold followed the end of an exemption, a bypass or posture evidence, or the suspension of a skill's binding
> (N4-10), or where no envelope was captured (B-8). An approval with no re-hold takes effect under the captured envelope (N4-10), and the two are then equal.
> The members and their types are those of B-8.
>
> The resolution decision MUST be exactly one of:
>
> | Value | Meaning |
> | --- | --- |
> | `approved` | A person with authority permitted the action as proposed. |
> | `modified` | A person with authority permitted a different action. The held action MUST NOT execute. The substitute is a new action and MUST be evaluated as one under §3.2. |
> | `declined` | A person with authority refused the action. |
> | `expired` | The hold ended on a missed deadline, with no decision. |
> | `withdrawn` | The initiator abandoned the action, or the principal's authority lapsed, before a decision. |
>
> The **supervisor's identity** is REQUIRED for `approved`, `modified` and `declined`, and MUST NOT be
> recorded for `expired` or `withdrawn`. An `expired` anchor MUST also carry the original `Held` reason,
> the time the hold was open and the expiry behaviour reached (N4-35), at severity MEDIUM.
>
> Where `BOD` made the decision (v1.5), it did so by recorded resolution (`pact/01-accountability-grammar.md@v1.2`
> N1-G-07a). The anchor MUST then carry the resolution's reference, its date and the name of the person who
> recorded it, in place of the supervisor's identity. That person MUST NOT be reported as having made the
> decision. In the table above, a person with authority includes `BOD` acting in this way.
>
> Exactly one `held_resolved` anchor MUST be emitted per hold, when the hold finally ends, to the
> `delegation` tier.
>
> Prior to this erratum N4-10 and N4-13 each specified this subtype with a **different** required field
> set and neither cited the other, so no single normative field list existed: an implementation built
> from one emitted an anchor the other would find incomplete, and both could claim conformance. N4-10
> and N4-13 now cite this clause and MUST NOT restate the field list.
>
> The name of the person who recorded a resolution, and the supervisor's identity, are carried as commitments. The
> clause is met only while the organization holds the disclosure and can produce it. A confirmation refused with
> `rehold-outside-envelope` is not a resolution. It is recorded as a `Blocked` `pact_verdict` with that reason code,
> `first_verdict_anchor_hash` and, where N4-10 requires a second reason, `suspension_reason`. A confirmation that cannot
> be evaluated is recorded in the same way, with the N4-21 code. Nor is the verdict that re-holds an action
> (`rehold-confirmation-required`) a resolution. The hold stays open until
> it is modified, declined, withdrawn or expired, or until a later confirmation falls within the envelope then in force.
>
> **Scope note (amended v1.3).** N4-10 fires on resume after supervisor **approval**; N4-13 fires however
> the hold ended. The field set does not vary with the direction of a decision. It varies in whether
> there was one, and in who made it: the supervisor's identity, or the resolution fields where `BOD` decided,
> is absent when nobody decided. An approval that followed a re-hold also carries the basis of the envelope it took
> effect under (B-8).

> **B-8 (the hold-resolution profile)**: The subtype is `pact_held_resolved`. Its profile members, always present
> except as stated, are:
>
> | Member | Content |
> | --- | --- |
> | `verdict_anchor_hash` | The hash of the hold's first verdict anchor |
> | `envelope_hash` | The envelope the action was judged under, copied from the first verdict anchor. `null` where that anchor's is `null`. Such an action MUST be re-Held on approval, and its confirmation evaluated under N4-10. This is the one exception to N4-13a's requirement of the hash |
> | `resolving_envelope_hash` | The envelope in force when an `approved` decision took effect, otherwise `null`. It differs from `envelope_hash` where a re-hold followed the end of an exemption, a bypass or posture evidence, or the suspension of a skill's binding (N4-10), or where `envelope_hash` is `null` |
> | `computed_at`, `structure_epoch`, `basis_addresses` | Present exactly when an approval followed a re-hold; the basis (`pact/02` N2-TC-01) of `resolving_envelope_hash`, with the types of §6.3.1 |
> | `gradient_owner`, `gradient_owner_stable_id` | The address and stable identifier on the verdict anchor (N4-30), copied, including `null` |
> | `resolution` | `approved`, `modified`, `declined`, `expired` or `withdrawn` (N4-13a) |
> | `decided_at` | Non-null for `approved`, `modified` and `declined`, otherwise `null` |
> | `deciding_principal_sd` | Non-null for `approved`, `modified` and `declined`, except where `BOD` decided. Otherwise `null` |
> | `board_resolution` | Where `BOD` decided, an object with `reference` (a string, a reference in the form of `eatp/02` *Reasons for an override*, never prose), `date` (a time, see `eatp/02` B-7(h)) and `recorded_by_sd`, a commitment to the name N4-13a requires. Otherwise `null` |
> | `held_reason` | For `expired`, a copy of `reason` on the verdict anchor (N4-8): an object with `code` (string) and `bounds`, an array of objects with `dimension` and `value`, sorted by `dimension`, then by the JCS bytes of `value`, and empty where no dimension bound the hold. Otherwise `null` |
> | `held_duration_seconds` | For `expired`, an integer that runs from the first verdict anchor's `timestamp`, including any re-hold. Otherwise `null` |
> | `expiry_behaviour` | For `expired`, `refuse`, `degrade`, `escalate` or `continue` (N4-35). Otherwise `null` |
>
> `envelope_hash`, the gradient owner and `held_reason` are copied from the first verdict anchor.
>
> A confirmation refused with `rehold-outside-envelope` (`pact/02` N2-EB-02) is not a resolution. It is recorded
> as a `Blocked` `pact_verdict` with that reason code and `first_verdict_anchor_hash` and, where the skill's
> binding is suspended, `suspension_reason` (N4-10). A confirmation that cannot be evaluated is recorded in the same way,
> with the N4-21 code. The verdict that re-holds the action has the code `rehold-confirmation-required` and is not a
> resolution either. The hold stays open until
> it is modified, declined, withdrawn or expired, or until a later confirmation falls within the envelope then in
> force.
>
> `deciding_principal_sd` is a commitment to the decider's `principal_ref`, with the claim `deciding_principal`,
> and `recorded_by_sd` to the name of the person who recorded the board's resolution, with the claim
> `recorded_by`. The disclosure is the unpadded base64url encoding of the JCS bytes of
> `[salt, claim, value]`. The commitment hashes its ASCII bytes under the record's `alg_id`.
> The salt is at least 128 bits from a secure random generator, encoded in unpadded base64url and never
> reused. It MUST NOT appear in signed bytes or logs, and MUST NOT be exported except inside a disclosure whose
> release is authorized.
>
> The person who recorded a resolution MUST NOT be reported as having made the decision. Where either commitment
> is non-null, the anchor satisfies N4-13a only while the matching disclosure is held by the organization and can
> be produced.

The tier of `pact_held_resolved` is `delegation`. Its severity is `MEDIUM` where `resolution` is `expired`, and otherwise
`null`. Its `verification_level` is `null`. Its `outcome` has exactly two members:

| `resolution` | `status` / `result` |
| --- | --- |
| `approved` | `approved` / `hold_approved` |
| `modified`, `declined`, `expired`, `withdrawn` | `refused` / `hold_modified`, `hold_declined`, `hold_expired`, `hold_withdrawn` |

> **N4-14 (no envelope re-resolution)**: The post-hook MUST NOT re-resolve the envelope. The captured `EffectiveEnvelope` from §3.5 N4-9 is the only envelope record consulted in the post-hook. Where a kept result is given later, for a held call or a task (`interoperability/02-mcp-transports.md@v1.6` N8), the middleware each time has the engine evaluate the action under the envelope under which it was allowed to run, with the posture then in force. After a re-hold that is the envelope of `resolving_envelope_hash` (B-8), and otherwise the captured one. Time, rates and amounts used are those of the verdict or the confirmation that allowed it, and the evaluation counts towards no limit. Where the zone is `Blocked`, or cannot be found, the result is not released. N4-9 does not bar this. It is no new verdict on the call: no `Decision` is returned, and no verdict anchor or result record is issued. In Shadow mode this check withholds nothing. Where the result holds data that `pact/03-knowledge-clearance.md@v1.1` governs, giving it is each time an access of its own there, with its own access record. All nine steps of N3P-A-01 are run. For the verdict in step 8 stands the verdict that allowed the call or, as far as *A held access* there lets it, the approval. The rest of step 8 is checked anew, and a zone `Blocked` found here fails it. The access record carries the hash of the call's verdict anchor and, where a held call's result is given, is an `access_released`.

#### 3.6.1 Worked fixtures: `pact_held_resolved`

The same expired hold in each framing of `eatp/02` B-7. An implementation given these objects MUST reproduce the
canonical bytes and the hashes exactly. The hashes inside the objects, and the signer, are placeholders.

**Native framing.** The signed object:

```json
{
  "alg_id": "eatp-v1",
  "type": "audit_anchor",
  "transaction_id": "txn-2027-01-15-00001",
  "lineage_hash": "sha256:3333333333333333333333333333333333333333333333333333333333333333",
  "outcome": {
    "result": "hold_expired",
    "status": "refused"
  },
  "timestamp": "2027-01-15T14:32:00Z",
  "log_ref": "audit-log://example.org/2027/01/15/00001",
  "witnesses": [],
  "reasoning_trace_hash": null,
  "previous_anchor_hash": "sha256:4444444444444444444444444444444444444444444444444444444444444444",
  "signer_delegate_id": "delegate:example-signer-00",
  "event_payload": {
    "record_format": "eatp-record-1",
    "principal_ref": "genesis:example-00/delegation:board-01/delegation:ops-07",
    "subtype": "pact_held_resolved",
    "severity": "MEDIUM",
    "verification_level": null,
    "tier": "delegation",
    "verdict_anchor_hash": "sha256:2222222222222222222222222222222222222222222222222222222222222222",
    "envelope_hash": "sha256:1111111111111111111111111111111111111111111111111111111111111111",
    "resolving_envelope_hash": null,
    "gradient_owner": "D1-R1-D1-R1",
    "gradient_owner_stable_id": "role-0104",
    "resolution": "expired",
    "decided_at": null,
    "deciding_principal_sd": null,
    "board_resolution": null,
    "held_reason": {
      "code": "approval_threshold_exceeded",
      "bounds": [
        {
          "dimension": "financial",
          "value": "5000"
        }
      ]
    },
    "held_duration_seconds": 259200,
    "expiry_behaviour": "escalate"
  }
}
```

Its canonical form is 1273 bytes:

```text
{"alg_id":"eatp-v1","event_payload":{"board_resolution":null,"decided_at":null,"deciding_principal_sd":null,"envelope_hash":"sha256:1111111111111111111111111111111111111111111111111111111111111111","expiry_behaviour":"escalate","gradient_owner":"D1-R1-D1-R1","gradient_owner_stable_id":"role-0104","held_duration_seconds":259200,"held_reason":{"bounds":[{"dimension":"financial","value":"5000"}],"code":"approval_threshold_exceeded"},"principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","resolution":"expired","resolving_envelope_hash":null,"severity":"MEDIUM","subtype":"pact_held_resolved","tier":"delegation","verdict_anchor_hash":"sha256:2222222222222222222222222222222222222222222222222222222222222222","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"hold_expired","status":"refused"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

SHA-256 `c77b86845b085399d1b21a1a61d3538536316f24b2c891f8bed6af8ddf448d52`, which is also the anchor's hash (`eatp/02` B-7(b-bis)).

**Substrate framing.** The signed object:

```json
{
  "event_type": "external_side_effect",
  "signer_delegate_id": "delegate:example-signer-00",
  "event_payload": {
    "alg_id": "eatp-v1",
    "record_format": "eatp-record-1",
    "principal_ref": "genesis:example-00/delegation:board-01/delegation:ops-07",
    "subtype": "pact_held_resolved",
    "severity": "MEDIUM",
    "verification_level": null,
    "tier": "delegation",
    "verdict_anchor_hash": "sha256:2222222222222222222222222222222222222222222222222222222222222222",
    "envelope_hash": "sha256:1111111111111111111111111111111111111111111111111111111111111111",
    "resolving_envelope_hash": null,
    "gradient_owner": "D1-R1-D1-R1",
    "gradient_owner_stable_id": "role-0104",
    "resolution": "expired",
    "decided_at": null,
    "deciding_principal_sd": null,
    "board_resolution": null,
    "held_reason": {
      "code": "approval_threshold_exceeded",
      "bounds": [
        {
          "dimension": "financial",
          "value": "5000"
        }
      ]
    },
    "held_duration_seconds": 259200,
    "expiry_behaviour": "escalate",
    "anchor": {
      "transaction_id": "txn-2027-01-15-00001",
      "lineage_hash": "sha256:3333333333333333333333333333333333333333333333333333333333333333",
      "outcome": {
        "result": "hold_expired",
        "status": "refused"
      },
      "timestamp": "2027-01-15T14:32:00Z",
      "log_ref": "audit-log://example.org/2027/01/15/00001",
      "witnesses": [],
      "reasoning_trace_hash": null
    }
  }
}
```

Its canonical form is 1201 bytes:

```text
{"event_payload":{"alg_id":"eatp-v1","anchor":{"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"hold_expired","status":"refused"},"reasoning_trace_hash":null,"timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","witnesses":[]},"board_resolution":null,"decided_at":null,"deciding_principal_sd":null,"envelope_hash":"sha256:1111111111111111111111111111111111111111111111111111111111111111","expiry_behaviour":"escalate","gradient_owner":"D1-R1-D1-R1","gradient_owner_stable_id":"role-0104","held_duration_seconds":259200,"held_reason":{"bounds":[{"dimension":"financial","value":"5000"}],"code":"approval_threshold_exceeded"},"principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","resolution":"expired","resolving_envelope_hash":null,"severity":"MEDIUM","subtype":"pact_held_resolved","tier":"delegation","verdict_anchor_hash":"sha256:2222222222222222222222222222222222222222222222222222222222222222","verification_level":null},"event_type":"external_side_effect","signer_delegate_id":"delegate:example-signer-00"}
```

SHA-256 `661218c2bd2cd9d0639b611187d40831c1eaacbd4dc08b49b7732c14b7045c15`.

In this framing the anchor's hash covers `{"previous_anchor_hash": …, "signed": <the object above>}`. With the prior hash
`sha256:4444444444444444444444444444444444444444444444444444444444444444`, that is 1309 bytes, SHA-256
`9b58e1f67ab1cffb18d6aa7c2daa364bc0e283979c998534b475fea4200affce`.

#### 3.6.2 Worked commitment to a name

The salt is fixed here so that the result can be reproduced. A real salt is random.

| Step | Value |
| --- | --- |
| Salt, the 16 bytes `00` to `0f` | `AAECAwQFBgcICQoLDA0ODw` |
| JCS of `[salt, claim, value]` | `["AAECAwQFBgcICQoLDA0ODw","recorded_by","Example Person"]` |
| Disclosure | `WyJBQUVDQXdRRkJnY0lDUW9MREEwT0R3IiwicmVjb3JkZWRfYnkiLCJFeGFtcGxlIFBlcnNvbiJd` |
| Commitment, the value of `recorded_by_sd` | `sha256:639a7516dc3a8c37487790a368d1bd353411c904131ab702ed1ce61ebe3ae403` |

### 3.7 Cross-surface parity

PACT envelopes constrain agent actions regardless of transport or surface. The `McpGovernanceEnforcer` is one of several enforcement surfaces; A2A, in-process tool dispatch, and any future surface MUST evaluate identical `(action, envelope)` pairs against the same `PactGovernanceEngine`. The middleware MUST NOT introduce MCP-specific evaluation logic. MCP-specific work is limited to:

(a) translating MCP tool semantics into the action representation consumed by the engine (via the `ActionResolver` of §3.4),

(b) translating the engine's verdict into MCP-level responses or errors per the JSON-RPC framing of `interoperability/02-mcp-transports.md@v1.6`.

An organization deploying both MCP and non-MCP execution paths MUST observe the same gradient zones for the same `(action, envelope)`. This is testable as conformance vector V10 and cross-references conformance vector V1 of `interoperability/02-mcp-transports.md@v1.6`.

### 3.8 Hold lifetime

`Held` exists so that a person decides. If nobody does, the action has to end somewhere, and the only
safe end is refusal. This section applies in Strict mode; in Shadow mode nothing is paused.

> **N4-34 (two deadlines on every hold)**: A verdict anchor with zone `Held` MUST carry `hold_deadline`,
> by which the current reviewer must decide, and `hold_final_deadline`, after which no reviewer may. Both
> are absolute RFC 3339 instants, and `hold_deadline` MUST NOT be later than `hold_final_deadline`.
> `hold_deadline` defaults to 4 hours after the hold, or to `hold_final_deadline` if that is earlier, and MUST be configurable within 15 minutes to 72
> hours. `hold_final_deadline` defaults to 72 hours after the hold; it MAY be configured shorter and MUST
> NOT be configured longer. An absent or unbounded value MUST be rejected at configuration time. Both
> fields are present in Strict and Shadow mode alike, per N4-7.

> **N4-35 (expiry never permits)**: When `hold_deadline` passes with no decision, the action MUST NOT
> execute. The middleware MUST apply one expiry behaviour declared by the deployment: **refuse**;
> **degrade**, which refuses the action and moves to a safe state the deployment has declared;
> **escalate** to another reviewer who has authority to decline; or **continue the hold** with the
> principal's posture reduced by at least one level on each dimension that caused the hold, or on every
> dimension where none did. The default is refuse. Under refuse and degrade the hold ends at
> `hold_deadline`. Escalation and continuation set a new `hold_deadline`, never later than the original
> `hold_final_deadline`; when that passes, the hold ends. A hold that ends by expiry MUST be refused with
> reason `hold_expired`. An implementation MUST NOT offer a setting that
> approves on expiry.

> **N4-36 (a window reset releases nothing)**: Where N4-27 has escalated an action to `Held`, the opening
> of the next rate-limit window restores auto-approval for later calls only. The action already held ends
> as any other hold does.

> **N4-37 (escalation is recorded)**: Each escalation or continuation MUST emit an audit anchor of subtype
> `hold_escalated` to the `delegation` tier, carrying the verdict-anchor hash, the behaviour applied, the
> reviewer's role address and that Role's stable identifier (`pact/01-accountability-grammar.md@v1.2` N1-A-05), the new `hold_deadline`, the time the action has been held and the original
> `Held` reason. It MUST NOT name a person as having decided. The verdict anchor is not modified (N4-11).

> **N4-38 (deadlines bind without a sweep)**: A decision received after the applicable deadline MUST be
> refused, whether or not any expiry process has run. Exactly one resolution takes effect per hold: the
> first durably recorded. If the resolution anchor cannot be written, the action MUST NOT execute. Each
> deadline MUST also be enforced by a deterministic system mechanism that does not depend on application
> logic firing, so that an expiry is recorded even when nobody returns. An action re-Held under N4-10
> keeps its original `hold_final_deadline`, and no resolution anchor is emitted until the hold ends. Neither the
> re-hold (`rehold-confirmation-required`) nor a refused confirmation ends it (N4-13a).


> **N4-44 (a limit on open holds)**: A deployment MAY limit how many holds one agent has open. The limit is a whole
> number of at least 1, the deployment sets it, and it applies in Strict mode only. No agent may set or change it. The
> middleware counts, for each `agent_id`, the holds of that agent that have not ended (N4-13). It MUST NOT count the
> holds of another agent, and MUST NOT offer a limit that several agents share, such as one for a role, a supervisor or
> a server. Where servers share one middleware, it counts for each `agent_id` on each path, because the identifier alone
> is not unique (`interoperability/02-mcp-transports.md@v1.6` N7).
>
> Where a call would be `Held` and the agent has as many open holds as the limit allows, or more, the zone MUST be
> `Blocked` with `reason.code` `hold_limit_reached`. This comes before every clause, here or in another specification,
> that requires `Held`. The records of Strict and Shadow mode then differ, and N4-7 does not bar that. The count and the
> opening of a hold are one indivisible step. The refused call opens no hold and has no handle.
>
> The limit refuses nothing else. A call that would be `AutoApproved`, `Flagged` or `Blocked` keeps its verdict. A
> re-hold (N4-10) opens no further hold and is never refused for the limit. A verdict on a stream frame is outside the
> limit. A hold that the transport records itself (§4.3) is not refused for the limit, and counts while it is open. A
> lower limit ends no hold that is open.

*How a refusal under N4-44 is recorded.* It is a `Blocked` verdict like any other, with one verdict anchor (N4-30) and no
other record. An agent can thus cause one anchor for each call that it makes, and no more, which is so for every call
under this specification. `bounds` and `dimensions_bound` are empty, `gradient_owner` and its stable identifier are
`null`, and `engine_verdict` is what the engine returned. The refusal enters no
figure about one supervisor. Without the limit the call would have been a hold, so a supervisor whose agents reach the
limit shows a lower `H(S)` and a higher `A(S)` (`pact/02-operating-envelope.md@v1.2` N2-DR-06, N2-DR-07). Whoever reads
those figures should know that a limit is set.

*What the limit does not do.* It does not slow the calls of an agent. It does not limit a supervisor's work over many
agents, and an agent that may delegate can open more holds through others, because each has a limit of its own. This
specification gives no value for the limit, since there is no evidence for one. While the limit is reached, a call that
needs a person's decision is refused until one of the open holds ends.

The time limits are design judgement, not evidence. They follow the emergency-bypass durations of PACT
Core Thesis §9. The cost of a final limit is that work held through a long absence is refused and must be
requested again.

## 4. Composition with transports

### 4.1 Hook contract by reference

The hook table that the middleware consumes is published in `interoperability/shared-hook-contract.md@v1.2`. This spec does NOT duplicate the table; it cites it. The shared contract owns the hook list, the payload of each hook, the invariants (I1 synchronous, I2 fail-closed on timeout, I3 transport-uniform, I4 frame scope), and the versioning policy for the contract itself.

The middleware consumes the following hooks from the shared contract:

- `pre-invocation` for §3.2 (tool calls),
- `pre-resource-read` for §3.2 with action representation specialized to `Data Access` (resource reads MUST flow through the same engine call; the middleware MUST NOT treat resource reads as a separate evaluation path),
- `pre-prompt-render` for §3.2 with action representation specialized to `Operational` and `Data Access` as the prompt template's referenced resources dictate,
- `stream-frame` for §3.3 outcome branching on what a server sends before the result (each message is evaluated as a sub-action; the verdict anchor of the parent tool call covers the call as a whole, with per-frame anchors chained to the parent),
- `pre-response` for §3.6 (post-tool-call result chaining),
- `post-decision` for the transport's own bookkeeping (the middleware emits this hook after the verdict anchor is persisted; transports may use it to attach handle metadata).

> **N4-15 (hook-contract version pin)**: The middleware MUST cite the shared hook contract at the same version that `interoperability/02-mcp-transports.md@v1.6` cites. A version drift between paired specs is a conformance failure for the suite, not for a single spec. Cross-spec citation form: `binding hook contract from interoperability/shared-hook-contract.md@v1.2`.

### 4.2 Transport-uniform behavior

The same hook signatures fire on stdio and on Streamable HTTP per shared-contract invariants I3 and I4. Middleware code is unaware of which transport carried the call. The `transport_metadata` field of the `agent_context` is supplied by the transport adapter for audit correlation only; it MUST NOT be consulted by the engine, by the action resolver's default implementation, or by the cache key in §5.

The frame-scope rule (shared-contract I4) has `stream-frame` fire for every message that a server sends for a request before its result, on stdio as on HTTP. The middleware MUST evaluate it on every transport. For a notice about a subscribed resource, `parent_verdict_anchor_hash` is the hash of the verdict on that resource.

### 4.3 Hook synchrony and timeout

Per shared-contract invariant I2, if the middleware does not return within the configured per-hook timeout, the transport MUST treat the invocation as Held or Blocked according to the server's hold-policy. Auto-approval on middleware timeout is non-conforming. The middleware's own internal timeouts (notably the `engine_timeout` of §3.2 N4-6 and the cache-fetch timeout of §5.3) MUST be set such that the middleware always returns a `Decision` within the transport's hook timeout; otherwise the transport's I2 fallback fires and the middleware loses the chance to record an audit anchor.

Implementations SHOULD set `engine_timeout < transport_hook_timeout - 50 ms` to leave headroom for cache fetch and audit emission. A middleware that exceeds the transport hook timeout without emitting an anchor is observable as a transport-side `Decision { zone: Blocked, reason: "middleware_timeout", ... }`; that anchor is emitted by the transport, not by the middleware.

## 5. Performance contract

### 5.1 Warm-cache evaluation: O(1) membership, O(k) semantic

When the `EnvelopeResolver` cache contains a non-stale entry for `(agent_id, task_id?)`, the middleware MUST resolve the envelope without a re-fetch from the upstream envelope store. Given a warm-cache hit, the engine evaluation cost is decomposed as follows.

Per dimension, the engine performs a single membership or comparison check:

- `Financial`: numeric comparison `request.amount ≤ envelope.max_amount`. **O(1).**
- `Operational`: hash-set membership `request.operation ∈ envelope.allowed_operations` AND `request.operation ∉ envelope.denied_operations` (deny-overrides). **O(1) average** with a hash set; **O(log n)** worst-case with a sorted set, where n is the size of the operations set; treated as **O(1)** for the canonical envelope sizes specified by `pact/05-envelope-schema.md@v1.7`.
- `Temporal`: current-time-in-window check against a fixed-size windows array. The PACT thesis bounds the windows count at a small constant (typically 7, by day-of-week pattern); the check is **O(1)**.
- `Data Access`: ordinal comparison `request.classification ≤ envelope.max_classification` per the `pact/05-envelope-schema.md@v1.7` §4.2 reconciliation table, AND hash-set membership `request.data_source ∈ envelope.allowed_data_sources`. **O(1).**
- `Communication`: hash-set membership `request.channel ∈ envelope.allowed_channels`. **O(1).**

Each dimension's check is therefore O(1). The engine evaluates k dimensions, where k is the number of dimensions the action touches; k is bounded by 5 (the canonical dimension count). The total engine cost is **O(k) ≤ O(5) = O(1)** in absolute terms. For envelopes that declare extension dimensions per `pact/05-envelope-schema.md@v1.7` §3.6, k may be larger, but each per-dimension check remains O(1) and k remains bounded by the envelope's declared dimension count.

> **N4-16 (warm-cache complexity)**: A conformant implementation MUST achieve O(1) per-dimension membership-check cost on warm cache. Implementations MAY use hash sets, bit-vectors for small operation enumerations, or numeric comparisons; the choice is implementation-defined. The total per-call evaluation cost MUST be O(k) where k is the number of dimensions the action touches.

### 5.2 Cold-cache evaluation: O(d) resolution

When the cache miss path fires (entry absent or evicted per §5.3), the `EnvelopeResolver.resolve` step performs a hierarchy walk to compute the `EffectiveEnvelope` as the intersection of all ancestor envelopes per PACT Core Thesis §5.2. The walk is **O(d)** where d is the role-hierarchy depth at envelope-resolution time.

The walk is bounded:

- For a flat organization, d = 1.
- For a typical enterprise organization, d ranges from 3 to 7.
- For deeply nested organizations or for principals operating under task envelopes that delegate through multiple intermediaries, d is bounded by the EATP delegation chain length, which MUST be bounded by the organization's policy (PACT Core Thesis §6 recommends d ≤ 10 as a sanity cap).

The cold-path walk fires on:

- a fresh `(agent_id, task_id?)` pair (no prior cache entry),
- an invalidation event (§5.3) since the last successful resolve,
- an explicit cache flush by the operator,
- a TTL expiry (per §5.3).

> **N4-17 (cold-path complexity)**: A conformant implementation MUST resolve the cold path in O(d) work. Implementations SHOULD perform the walk asynchronously where possible (i.e., overlap the walk with other call setup); when synchronous, the walk MUST complete within the `engine_timeout` of §3.2 N4-6.

> **N4-18 (no quadratic paths)**: The middleware MUST NOT perform any per-call work that scales with the size of the audit log, the number of historical decisions, or the number of distinct envelopes the agent has held over time. All such state, when consulted, MUST be hash-indexed and accessed in O(1) average. A conformant implementation that demonstrates quadratic or worse per-call cost on production-realistic inputs is non-conforming.

### 5.3 Cache eviction policy

> **N4-19 (cache eviction, normative)**: A conformant `EnvelopeResolver` cache MUST evict an entry on the FIRST of the following events:
>
> 1. **TTL expiry**: 60 seconds since last successful resolve, by default. The TTL MUST be configurable in the range [1 second, 5 minutes]. Values outside that range are non-conforming.
> 2. **Invalidation events**, which in this specification means the events in this list:
>    - **Posture transition** in any dimension, for the principal or for any other principal whose posture the entry depends on, such as a skill's installer (`pact/05-envelope-schema.md@v1.7` N7-V-04a) (per `eatp/11-posture-store.md@v1.5` §6.1 N3-A-01, audit-emit on transition; the cache MUST subscribe to posture-transition events and invalidate on receipt),
>    - **Role reassignment** for the principal (the principal's role address changes; cache key includes role address). This includes a move of any ancestor, which changes the address of every role below it (`pact/01-accountability-grammar.md@v1.2` N1-A-06),
>    - **Envelope modification** affecting any envelope in the principal's ancestor chain (the cache MUST subscribe to envelope-modification audit anchors, identified by subtype `envelope_modified` per `pact/05-envelope-schema.md@v1.7` §6.5; on receipt, invalidate every entry whose ancestor chain contains the modified envelope; since v1.3 this covers every anchor recording a change to an envelope in force, including `envelope_narrowed` per that spec's §6.7. The cache MUST match each subtype under both its earlier name and its `pact_` name, for example `envelope_modified` and `pact_envelope_modified`, `envelope_narrowed` and `pact_envelope_narrowed`),
>    - **Vacancy transition** (v1.3): the onset or resolution of a vacancy at any role in the principal's ancestor chain,
>    - **Force-install expiry** (v1.9): the expiry of any `force_install` that widened the cached envelope, for any permission, including one reached through `mcp:<server-name>` (`pact/05-envelope-schema.md@v1.7` §7.5). The entry MUST carry the earliest `force_install_expires_at`, and the cache MUST compare it with the current time at every lookup. An expired entry MUST NOT be served, whether or not any event or scheduled process has fired,
>    - **Emergency-bypass end** (v1.5): the end, for any reason, including expiry, revocation, a move, or its approver taking the beneficiary role, of any emergency bypass that widened the cached envelope (`pact/02-operating-envelope.md@v1.2` N2-EB-01a, N2-EB-02, N2-EB-02a). The entry MUST carry the bypass's `expires_at`, and the cache MUST compare it with the current time at every lookup. An entry whose bypass has expired MUST NOT be served, whether or not any event or scheduled process has fired. The grant of a bypass is not an eviction event: until the entry is refreshed, the principal is held to the narrower envelope.
>    - **End of posture evidence** (v1.6): the end, for any reason, of the evidence behind any posture that the cached envelope depends on (`eatp/11-posture-store.md@v1.5` N3-EP-08). The entry MUST carry the earliest `valid_until` among those postures, as `effective_posture_until` returns it (N3-EP-11 of that spec), and the cache MUST compare it with the current time at every lookup. Once that instant is reached the entry MUST NOT be served, whether or not any event or scheduled process has fired. The entry MUST also be evicted when the evidence is withdrawn, or a different configuration is registered, for the principal or for any other principal whose posture the entry depends on, such as a skill's installer (N7-V-04a). The cache MUST learn of both from the PostureStore itself and MUST NOT rely on the audit anchor, which may be written late. While it cannot receive that notice, an entry that depends on such evidence MUST NOT be served. A per-dimension posture held in `agent_context` is subject to the same rule.
>
> Whichever event fires first triggers eviction. The middleware MUST NOT serve a verdict from a cache entry that has been invalidated by either path.

The cache MUST be process-local for the middleware instance unless a deployment opts into a shared cache (e.g., Redis-backed). Shared caches MUST honour the same eviction events; cross-instance invalidation propagation is the shared-cache implementation's responsibility, not the middleware's. A shared cache that fails to propagate an invalidation event within 1 second of receipt at any instance is non-conforming.

> **N4-20 (eviction observability)**: The middleware MUST emit an `ObservationSink` event of type `CacheEviction { agent_id, reason: TtlExpiry | PostureTransition | RoleReassignment | EnvelopeModification | VacancyTransition | ForceInstallExpiry | EmergencyBypassEnded | PostureEvidenceEnded, evicted_at }` on every eviction. This event is consumed by `eatp/11-posture-store.md@v1.5` for posture-promotion telemetry and by operations dashboards for cache-health monitoring.

### 5.4 Caveat: not all paths are O(1)

An O(1) performance target presumes warm-cache conditions. PACT does not assert O(1) anywhere in its core thesis; PACT asserts deterministic intersection at write time and computed effective envelope at read time. The O(1) hot-path read is a property of the cache, not of PACT itself. Two consequences follow.

First, an organization that has a high posture-transition rate, frequent envelope modifications, or high role-churn will operate predominantly on the cold path. The middleware MUST NOT advertise O(1) latency under those conditions; the warm-cache complexity bound is conditional on cache stability. Operators SHOULD instrument the cache hit rate; sustained hit rates below 95% indicate cache thrash that the middleware's complexity model does not absorb.

Second, the cold-path O(d) bound depends on a bounded hierarchy depth. An organization with d > 10 (per PACT Core Thesis §6 recommendation) MUST EITHER restructure its hierarchy OR accept latency proportional to its actual depth. The middleware does not promise O(1) under unbounded d; it promises O(d).

## 6. Failure modes (D7)

### 6.1 Strict reading: fail-closed at Conformant

D7, restated for the suite at `eatp/00-suite-conformance.md@v1.2` §2.7 (N-suite-4), is the binding rule: under any unavailability condition, the middleware MUST fail closed. "Fail closed" means the `Decision` is `Blocked` (deny) or `Held` (escalate to human decision); auto-approval, even with audit, is non-conforming at the Conformant level.

The boundaries of "unavailability" include:

- `PactGovernanceEngine` reference unreachable within `engine_timeout`,
- `EnvelopeResolver` upstream store unreachable on cold path,
- `AuditSink` unable to commit a `Sync`-priority anchor before pause (Held) or refusal (Blocked),
- `PostureStore` unable to resolve per-dimension posture for the principal,
- the content-hash key of §3.4 cannot be used,
- transport drops mid-invocation (the middleware never returns a `Decision`; the transport's I2 fallback fires).

Under any of these conditions:

> **N4-21 (FailClosed default)**: The default `FailureMode` for a conformant `McpGovernanceEnforcer` is `FailClosed`. Under any unavailability listed above, the middleware MUST return `Decision { zone: Blocked, reason: <specific_unavailability_code>, ... }`. The audit anchor is emitted at priority `Sync` to the `safety` tier per `eatp/09-tiered-audit-dispatcher.md@v1.7` §4. The reason codes MUST be one of: `engine_unavailable`, `engine_unavailable_held`, `envelope_resolver_unavailable`, `audit_sink_unavailable`, `posture_store_unavailable`, `transport_drop`, `content_hash_key_unavailable`. **(v1.0.2 erratum — E1.)** `engine_unavailable_held` is the code N4-23 requires for the conformant Held variant; it was absent from this enumeration, so an implementation following N4-23 emitted a reason this clause forbade. The enumeration remains closed and is now closed over the codes the specification actually requires. It covers causes of unavailability only. This clause is its sole owner; other clauses cite it and MUST NOT add a cause of unavailability inline. A verdict set for another reason takes its code from the clause that sets it (§6.3.1, N4-43, N4-44).
>
> Where the content-hash key cannot be used, the engine is still called where reachable, and `engine_verdict` records what it returned. The zone MUST be `Blocked` in every `FailureMode`, and N4-23 and N4-25 MUST NOT be applied, even where the engine is also unavailable. `transport_uniform_id` is `null`. Where the key sets the zone, `gradient_owner` and its stable identifier are `null`. Where the call is `Blocked` for another reason, that reason stands. If the key cannot be used after the tool ran, `result_hash` is `null`. A verdict that re-holds an action, or refuses its confirmation (N4-10), copies `transport_uniform_id` from the first verdict anchor, and this rule does not apply to it. The content-hash key rule governs a first verdict. It does not apply to the re-hold or confirmation of an action already held, which still fail closed (N4-10).

> **N4-22 (no silent fail-open)**: Under no configuration MAY the middleware return `Auto-approved` without emitting a verdict audit anchor. There is no acceptable mode in which an enforcer-bypassed call is invisible. This rule is binding regardless of `FailureMode`. An implementation that supports an "off" mode in which calls bypass the middleware entirely is non-conforming, even if the operator opts into it; such an implementation MUST be classified as "PACT-disabled" rather than "PACT-conformant" for the duration of the bypass.

> **N4-23 (held-on-engine-unavailable)**: An implementation MAY configure FailClosed to return `Held` rather than `Blocked` for engine unavailability, allowing a human operator to make the call. This is a conformant variant of FailClosed; it does NOT auto-approve. The audit anchor reason is `engine_unavailable_held`, per the N4-21 enumeration (v1.0.2 erratum — E1; this clause does not mint the code, it selects from N4-21). The choice between `Blocked` and `Held` for engine unavailability is a per-deployment policy decision.

### 6.2 FailAudited Operator Override sub-conformance

D7 permits a sub-conformance level **FailAudited Operator Override** for deployments that have an explicit operator-level override and that accept the trust degradation. This sub-conformance is NOT a Conformant default; it is an opt-in deployment posture with the following constraints.

> **N4-24 (FailAudited not default)**: A conformant implementation MAY support `FailureMode = FailAudited`, but it MUST NOT be the default. The default for a constructor that does not specify `FailureMode` MUST be `FailClosed`. An implementation whose default is FailAudited is non-conforming at the Conformant level; it MAY be conforming at the FailAudited Operator Override sub-conformance only if the deployment-level operator override is explicitly recorded.

> **N4-25 (FailAudited audit severity)**: When `FailureMode = FailAudited` is configured AND the engine is unavailable, the middleware returns `Decision { zone: AutoApproved, reason: "engine_unavailable_fail_audited", ... }`. The verdict audit anchor MUST be emitted at severity HIGH, priority `Sync`, to the `safety` tier. The anchor body MUST include: the deployment's operator-override marker (signed per `eatp/08-algorithm-identifier.md@v1.5` D1/D3), the unavailability boundary (`engine_unavailable`, etc.), the action's full dimension set, and the principal's posture at call time.
>
> **Exception.** Where `pact/05-envelope-schema.md@v1.7` N7-FI-06, item 4, requires an action to be refused, because its `force_install` has expired and the reconciliation still cannot run, the refusal wins. The zone MUST be `Blocked` in every `FailureMode`, with the code that item gives, or that of N4-43 where N4-43 also blocks the action, and N4-23, N4-25, N4-27 and N4-28 MUST NOT be applied, even where the engine is also unavailable. Conformance vector V24.

> **N4-26 (FailAudited rate-limit)**: A conformant FailAudited implementation MUST rate-limit auto-approvals at the principal level. The default rate-limit is 10 events per hour per principal. The rate-limit MUST be configurable in the range [1 event/hour, 100 events/hour]; values outside that range are non-conforming. The rate-limit window is a sliding window over wall-clock time; the implementation MUST emit an audit anchor `fail_audited_rate_limit_window_open` at the start of each window and `fail_audited_rate_limit_exhausted` when the cap is reached.

> **N4-27 (FailAudited automatic escalation)**: When the rate-limit fires (the principal has consumed its hourly cap), the middleware MUST escalate further FailAudited candidates to `Held` until the next window opens. The verdict anchor of an escalated action MUST carry reason `fail_audited_escalated_to_held`, at severity HIGH, priority `Sync`, to the `safety` tier. No separate anchor is emitted. The Held action requires explicit supervisor resolution per §3.6 N4-13; auto-approval is suspended until either a human resolves the Held action OR the rate-limit window resets.

> **N4-28 (sustained unavailability escalation)**: Independent of the per-principal rate-limit, sustained engine unavailability for the deployment as a whole MUST escalate to `Held` after a configurable threshold (default: 60 seconds of continuous unavailability across any principal). The escalation emits a deployment-level audit anchor `fail_audited_deployment_escalation` at severity HIGH. The threshold MUST be configurable in the range [10 seconds, 5 minutes]; values outside that range are non-conforming. Each action so held has reason `fail_audited_escalated_to_held`, and the tier, severity and members of a hold under N4-27.

> **N4-29 (FailAudited operator binding)**: The operator-override marker required by N4-25 MUST be a signed record. Implementations MAY use a configuration-time-only signature (the marker is stored at deployment) or a per-call signature (the operator confirms each FailAudited approval, with the signature stored in the audit anchor). Configuration-time markers MUST be reviewed and re-signed at deployment-level frequency (recommended: monthly); a marker that is more than 90 days old is non-conforming and the middleware MUST refuse to operate in FailAudited mode until the marker is re-signed.

The strict D7 reading is preserved for the Conformant level; the FailAudited Operator Override sub-conformance is bounded by audit, rate-limit, automatic escalation, and operator binding such that no class of action can execute unaudited and no sustained unavailability silently auto-approves an unbounded volume of calls.

### 6.3 Audit emission on every decision

> **N4-30 (universal audit)**: The middleware MUST emit a verdict audit anchor on every `Decision` returned, in every zone (Auto-approved, Flagged, Held, Blocked) and under every `FailureMode` (FailClosed, FailAudited). The anchor's content MUST include: the acting principal's `agent_id`, role address (v1.4) and that Role's stable identifier (v1.5), the action's full dimension set and `dimension_values`, the captured `EffectiveEnvelope` hash, the engine verdict and the bounding dimension(s), the principal's per-dimension posture at call time, the transport-uniform identifier (per §3.4), the `Mode` (Strict or Shadow), `gradient_owner`, for a Held verdict the two deadlines of N4-34, and (when applicable) the FailAudited markers of N4-25 through N4-29. `gradient_owner` (v1.3) is the positional address and, since v1.5, the stable identifier of the role whose gradient configuration set the zone. An address and its stable identifier MUST be resolved together when the verdict is given (`pact/01-accountability-grammar.md@v1.2` N1-A-05, N1-A-07). `BOD` is named by its stable identifier and the empty address (N1-R-02 of that specification), which is not the same as `null`. Where no gradient was evaluated (for example because the principal was unresolved, the engine was unavailable or the server had no envelope), where the content-hash key set the zone (N4-21), where a limits schedule requires the block (N4-43), or where the limit on open holds does (N4-44), it MUST be `null` and `reason` MUST state which; it MUST NOT be filled with a default supervisor. A verdict that re-holds an action, or refuses its confirmation (N4-10), instead copies both from the first verdict anchor, `null` included, because the action is still in that queue. A refusal under N4-43 is the exception: both are `null`. It names whose queue the action falls in. It is not a record of who decided. Where N4-2 refuses because `agent_id` or the role address is unresolved, the unresolved value MUST be `null`, and so MUST the stable identifier of an unresolved role; it MUST NOT be filled with a guess.
>
> The verdict anchor has the subtype `pact_verdict`. The engine receives the full recipient. On the anchor, `dimension_values` and `reason.bounds` hold only its host, or the channel where it has none. In a list of recipients each address is reduced in the same way and repeats are removed; an identifier stands as it is. An address in any other constraint value is reduced in the same way. The fields `budget_code`, `scope`, `escalation_threshold`, `required_disclaimers` and `notification_required` may hold free text or name a party. They are left out of `dimension_values`, and a bound set by one has `value` `null`. `envelope_hash` commits to the limit.
>
> On an anchor that carries `record_format`, each subtype named in this specification takes its `pact_` name (`eatp/02` B-6).

The audit anchor inherits the algorithm-identifier rules of `eatp/08-algorithm-identifier.md@v1.5`: it carries `alg_id` as a top-level JSON string registry token (D3, that spec's §3.1); its `previous_anchor_hash` is computed under the parent's algorithm and canonical form (D1); and **D2a/b/c/d** apply when a chained parent is a legacy record — D2a/b/c for a parent with no `alg_id` field, and **D2d (§4.5)** for a parent in a pre-registry explicit form, meaning a signed nested-object `alg_id` or the algorithm carried only in unsigned `algorithm` metadata. A parent whose `alg_id` is a top-level string that is not a registry token is rejected with `unsupported-algorithm` and is not rescued by a witness. Every D2a or D2d acceptance MUST be logged for migration tracking. The anchor flows through the dispatcher per `eatp/09-tiered-audit-dispatcher.md@v1.7`, with priority and tier per the table in §3.3. The dispatcher's witness-binding rule (D4) applies at Complete conformance.

On an anchor that carries `record_format`, `eatp/02` B-7 fixes the layout. In substrate framing `alg_id` is carried as `event_payload.alg_id` and not at the top level, and `previous_anchor_hash` is outside the signature (B-7(b)). What the hash of a parent covers is stated in B-7(b-bis).

Each Audit Anchor that this specification requires and that carries `record_format` `"eatp-record-1"` has a profile. That
of `pact_held_resolved` is B-8 (§3.6). The others follow. The clause in the Owner column fixes what must be recorded; the
profile fixes how it is written.

**How to read a profile.** The layout, the common members and the conventions are those of
`eatp/02-trust-lineage-chain.md@v0.9` Element 5: B-0 to B-7 and *Profile conventions*. The tables do not repeat the
common members `record_format`, `principal_ref`, `subtype`, `severity`, `verification_level` and `tier`, or, in
substrate framing, `alg_id` and `anchor`. `s` is a string, `int` an integer, `b` a boolean, `h` a hash, `t` a time
in whole seconds, `v` a constraint value, `c` a commitment to a name, or to free text where a profile says so, `obj` an object and `[x]` an array of `x`.
A type followed by `?` may be `null`, only in the case stated. **ROLE** is an `obj` with `address` `s` and
`stable_id` `s`; `BOD` is its stable identifier and the empty address. `outcome` has exactly the members `status`
and `result`, both `s`. A severity shown as null is JSON `null`. A *conditional* member is present exactly when its
condition holds, and any other member is rejected.

Dimensions are written `financial`, `operational`, `temporal`, `data_access` and `communication`, and postures as in the
table of `eatp/11` §3.3, for example `Shared Planning`.

| Subtype | Owner | Tier | Severity | `outcome` status / result |
| --- | --- | --- | --- | --- |
| `pact_verdict` | N4-30 | see below | see below | `approved`, `flagged`, `held` or `refused`, following `zone` / `reason.code` |
| `pact_tool_result` | N4-11 | `delegation` where the action was held and then approved; otherwise the tier of its verdict anchor | null | `completed`, `failed` or `held` / `result_status` |
| `pact_hold_escalated` | N4-37 | `delegation` | null | `held` / `hold_escalated` or `hold_continued` |
| `pact_fail_audited_rate_limit_window_open` | N4-26 | `safety` | null | `completed` / `rate_limit_window_open` |
| `pact_fail_audited_rate_limit_exhausted` | N4-26 | `safety` | null | `completed` / `rate_limit_exhausted` |
| `pact_fail_audited_deployment_escalation` | N4-28 | `safety` | `HIGH` | `held` / `deployment_escalation` |

#### 6.3.1 `pact_verdict`

One anchor for each `Decision`, in every zone, mode and failure mode. The transport emits it where the middleware returned nothing (§4.3; `interoperability/02` vector V4). Where it is issued, `verify_outcome` (`eatp/03`) is not also issued for the same decision.

**Tier and severity.** The first row that matches applies.

| Case | Tier | Severity |
| --- | --- | --- |
| Server without an envelope, any zone (N4-31, N4-33) | `safety` | `HIGH` |
| FailAudited approval (N4-25) | `safety` | `HIGH` |
| FailAudited escalation to `Held` (N4-27 or N4-28) | `safety` | `HIGH` |
| FailClosed or transport failure, `Blocked` (N4-21) | `safety` | `HIGH` (vector V7; `interoperability/02` V4) |
| `Held` for engine unavailability (N4-23), or for a transport failure | `safety` | `HIGH` |
| `Blocked` | `safety` | `HIGH` (vector V1) |
| `Held`, `Flagged` | `verify` | null |
| `AutoApproved` | `verify` | `LOW` (vector V2) |

**Always present.**

| Member | Type | Content, and when `null` |
| --- | --- | --- |
| `agent_id` | `s?` | The acting principal. `null` where unresolved (N4-2) |
| `role_address`, `role_stable_id` | `s?` | Its positional address and stable identifier, resolved together. `null` where unresolved (N4-2) |
| `tool_name` | `s` | The tool, resource or prompt called (`interoperability/02` N4) |
| `dimensions` | `[s]?` | Every dimension the action touches. `null` where the action could not be resolved |
| `dimension_values` | `obj?` | One member for each entry of `dimensions`: the value requested, as `v`. A recipient is reduced to its host, and free text is left out (N4-30). `null` where `dimensions` is |
| `transport_uniform_id` | `s?` | §3.4, a keyed hash, `hmac-sha256:<key_id>:<hex>`. `null` where the action could not be resolved, which includes arguments that RFC 8785 cannot represent (N4-39), where the content-hash key could not be used, or where the transport issued the anchor and had no value from the middleware |
| `envelope_hash` | `h?` | The captured `EffectiveEnvelope`. `null` where none was captured, or where its basis is missing (`effective-envelope-basis-missing`, `pact/02` N2-TC-01) |
| `engine_verdict` | `s?` | The zone the engine returned. `null` where it returned none |
| `zone` | `s` | The zone of the `Decision`: `AutoApproved`, `Flagged`, `Held`, `Blocked`. It differs from `engine_verdict` where a KnowledgeFilter rejection (N4-4) or the limit on open holds (N4-44) forces `Blocked` |
| `dimensions_bound` | `[s]` | The dimensions that bound the verdict. On `AutoApproved`, every dimension evaluated (vector V2). Empty where the verdict was not set by a dimension, whatever the engine returned |
| `reason` | `obj` | `code` `s`, the reason of the `Decision`; `bounds` `[obj]`, sorted by `dimension`, then by the JCS bytes of `value`, each `dimension` `s` and `value` `v` or `null`. A recipient in a value is reduced to its host, and a bound set by a free-text field has `value` `null` (N4-30) |
| `posture_at_call_time` | `obj` | The five dimensions, each `s?`, `null` where unresolved |
| `mode` | `s` | `Strict` or `Shadow` |
| `gradient_owner`, `gradient_owner_stable_id` | `s?` | The address and stable identifier of the role whose gradient set the zone. Both `null` where no gradient was evaluated, where the content-hash key set the zone, or on a block under N4-43 or N4-44; `reason.code` then says why (N4-30). Copied from the first verdict anchor on a re-hold and on a refused confirmation |
| `would_have_held`, `would_have_blocked` | `b` | `true` only in Shadow mode, for a `Held` or `Blocked` zone (N4-7) |

`reason.bounds` carries what N4-8 asks for in each zone:

| `zone` | `bounds` |
| --- | --- |
| `AutoApproved` | every dimension evaluated and passed, `value` `null` |
| `Flagged` | each dimension and the gradient threshold it matched |
| `Held`, `Blocked` | each dimension and the constraint value breached |
| `Held`, `Blocked`, for a reason other than a dimension, a re-hold included (N4-10) | empty, whatever the engine returned |
| any, where the engine returned no verdict | empty |

A KnowledgeFilter rejection (N4-4) is about a dimension: `dimensions_bound` is `data_access`, and its entry in `bounds` has `value` `null`, because the filter names no limit. A role envelope that is not in force, an unresolved principal, a lapsed vacancy deadline, a suspended binding, an unusable content-hash key, an unavailable engine and a block under N4-43 or N4-44 are not.

A bare `"blocked"` is not a valid `reason.code` (N4-8).

**Recipients.** The engine receives the full recipient at every evaluation, including the confirmation of a re-Held action, so an allow-list of recipients under `pact/02` N2-DM-12 works as written there. Only the anchor is reduced: `dimension_values` and `reason.bounds` hold the recipient's host, or the channel where it has no host, such as a telephone number. Where the value breached is a list of recipients, an address in it is reduced in the same way and repeats are removed; an identifier is not an address and stands as it is. The anchor alone therefore does not show which address at a host was refused. `envelope_hash` commits to the full list, and the key custodian can confirm a stated recipient against `transport_uniform_id`.

**Recipient allow-lists.** Such a list holds identifiers and not addresses. The engine looks up the full address of every recipient in a directory the deployment keeps, by exact comparison, and refuses the action unless each one resolves to an identifier on the list. An address with no entry is refused, and so is every address while the directory cannot be read. The rule is `pact/02-operating-envelope.md@v1.2` N2-DM-12.

**When the content-hash key cannot be used.** If the key cannot be used when the verdict is given, the engine is still called where reachable, and `engine_verdict` records what it returned. The zone is `Blocked` and `reason.code` is `content_hash_key_unavailable`, with empty `bounds` and `dimensions_bound`. Where the call is `Blocked` for another reason, that reason stands. In both cases `transport_uniform_id` is `null`. Where the key sets the zone, `gradient_owner` and `gradient_owner_stable_id` are `null`. A verdict that re-holds an action, or refuses its confirmation, copies `transport_uniform_id` from the first verdict anchor, and this rule does not apply to it. The call is never auto-approved for this reason and never returned as `Held`, in FailAudited mode too, and where the engine is also unavailable. Shadow mode records the same anchor and forwards the call, as N4-7 says. If the key fails only after the tool ran, `result_hash` is `null`.

**Conditional.**

| Member | Type | Present exactly when |
| --- | --- | --- |
| `hold_deadline`, `hold_final_deadline` | `t` | `zone` is `Held`, in either mode (N4-34) |
| `fail_closed_variant` | `s`: `Blocked` or `Held` | `reason.code` is one of the N4-21 codes (vector V7) |
| `unavailability_boundary` | `s`, an N4-21 code | the decision is an approval under N4-25 or a hold under N4-27 or N4-28; absent where `zone` is `Blocked` |
| `operator_override_marker` | `obj`: `alg_id` `s`, `operator` `s`, an identifier, `scope` `s` (`deployment` or `call`), `signed_at` `t`, `signature` `s` | as the row above (N4-25, N4-29) |
| `server_name`, `attempted_envelope_path` | `s` | the call is to a server with no envelope and none cached (N4-31) |
| `force_install_ledger_ref` | `s` | as the row above, and the skill was installed with `force_install` (N4-5) |
| `install_anchor_hash` | `h`, the `pact_force_install` anchor | as the row above (vector V9) |
| `suspension_reason` | `s`: `posture-floor-not-met` or `posture_store_unavailable` | `reason.code` is `rehold-outside-envelope` and the binding of the skill that proposed the action is suspended (N4-10; `pact/05` N7-V-04a) |
| `envelope_not_in_force_role` | **ROLE** | `reason.code` is `role-envelope-not-in-force`. It is the role, or `BOD`, whose envelope is missing or lapsed (`pact/02` N2-EE-01a) |
| `bypass_grant_hashes` | `[h]`, each the hash (`eatp/02` B-7(b-bis)) of a `pact_emergency_bypass` anchor | one or more emergency-bypass grants were in force for the principal (`pact/02` N2-EB-02) |
| `computed_at` `t`, `structure_epoch` `int`, `basis_addresses` array of **ROLE** | as stated | `envelope_hash` is not `null` (`pact/02` N2-TC-01). The array is ordered, `BOD` first, then root to leaf |
| `superseded_descriptions` | `[obj]`, ordered from the root: `role` **ROLE**, `dimension` `s`, `field` `s`, `value_sd` `c`, a commitment to the value | an ancestor's `financial.budget_code` or `operational.scope` was replaced by a deeper one (`pact/02` N2-DM-07) |
| `parent_verdict_anchor_hash` | `h` | the anchor covers one stream frame (§4.1) |
| `first_verdict_anchor_hash` | `h` | the verdict re-holds an action already held (N4-10, B-8; `reason.code` `rehold-confirmation-required`), refuses a confirmation of one (N4-13a), or refuses an approval or a confirmation of one under N4-43 |

**Reason codes with a fixed place.** A FailAudited escalation has `reason.code` `fail_audited_escalated_to_held`, and a call to a server without an envelope has `mcp_call_without_server_envelope`, even where a runtime override allows the call. A verdict that re-holds an action has `rehold-confirmation-required`, and one that refuses its confirmation has the code N4-10 gives; on those two verdicts these codes come before the others. A block under N4-43 has the code that clause names, before every other code in this paragraph and before those of N4-21. A refusal for the limit on open holds has `hold_limit_reached` (N4-44). None is a separate anchor.

**A refused confirmation is not a resolution.** A confirmation refused with `rehold-outside-envelope` (`pact/02` N2-EB-02) is recorded as a `Blocked` `pact_verdict` with that reason code and `first_verdict_anchor_hash`. Where the cause is a suspended binding, N4-10 requires a second reason, and `suspension_reason` carries it. `fail_closed_variant` is then absent, because `reason.code` is not an N4-21 code. A confirmation that cannot be evaluated is refused with the N4-21 code instead, and `fail_closed_variant` is `Blocked`. The hold stays open, as B-8 states. On a refusal of a suspended binding's action that was not held, `reason.code` is itself `posture-floor-not-met` or `posture_store_unavailable`, and `suspension_reason` is absent.

**What a re-hold and a refused confirmation carry.** Each has exactly one permitted record.

- *Both* copy `tool_name`, `dimensions`, `dimension_values`, `transport_uniform_id`, `gradient_owner` and `gradient_owner_stable_id` from the first verdict anchor, `null` included. `envelope_hash`, its basis and `posture_at_call_time` are those in force when the approval or the confirmation is received, and `null` or absent where they cannot be resolved.
- *The re-hold* is made because the captured envelope can no longer be used, and not because the engine judged the action. The engine MUST NOT be called for it. `engine_verdict` is `null`, and `dimensions_bound` and `bounds` are empty. `hold_final_deadline` is copied. `hold_deadline` is set anew under N4-34, and is never later.
- *The confirmation* is one evaluation, and the engine is called once for it. Where the action falls outside the envelope, `engine_verdict` is what the engine returned, and `dimensions_bound` and `bounds` are those of the breach (N4-8). The engine is not called where the skill's binding is suspended or a role envelope on the path is not in force, and the reason is still `rehold-outside-envelope`. In those cases, and where the confirmation cannot be evaluated, `engine_verdict` is `null`, and `dimensions_bound` and `bounds` are empty. A refused confirmation carries no deadline, and those of the hold do not change.
- *A refusal under N4-43*, of an approval or of a confirmation, copies the same members, except that `gradient_owner` and `gradient_owner_stable_id` are `null`. The engine is not called for it. `engine_verdict` is `null`, `dimensions_bound` and `bounds` are empty, and `reason.code` is the code N4-43 names. `suspension_reason` and `fail_closed_variant` are absent. It carries no deadline, and those of the hold do not change.

**`transport_metadata` is not signed.** `interoperability/02` N4 puts it on the anchor and forbids it in the hashed bytes. It is an unsigned top-level member.

**Strict and Shadow.** A comparison between modes under N4-7 leaves out `mode` and the two flags.

#### 6.3.2 The other profiles

| Subtype | Always |
| --- | --- |
| `pact_tool_result` | `verdict_anchor_hash` `h`; `result_status` `s`: `success`, `tool_error`, `held_pending`, `input_required`; `result_hash` `s?`, a keyed hash over the result or the error, `null` for `held_pending`, where the content-hash key could not be used, and where the result cannot be represented under RFC 8785; `duration_seconds` `int?`, `null` for `held_pending` |
| `pact_hold_escalated` | `verdict_anchor_hash` `h`; `expiry_behaviour` `s`: `escalate` or `continue`; `reviewer_role_address` `s`; `reviewer_role_stable_id` `s`; `hold_deadline` `t`, the new one; `held_duration_seconds` `int`; `held_reason` `obj`, a copy of `reason` on the verdict anchor, as in B-8. It names no person as having decided |
| `pact_fail_audited_rate_limit_window_open` | `agent_id` `s`; `rate_limit_per_hour` `int`; `window_start` `t` |
| `pact_fail_audited_rate_limit_exhausted` | as the row above, plus `approvals_in_window` `int` |
| `pact_fail_audited_deployment_escalation` | `unavailability_boundary` `s`; `unavailable_since` `t`; `threshold_seconds` `int` |

None has a conditional member.

#### 6.3.3 Worked fixture: `pact_verdict`, native framing

A payment held at a financial threshold, in Strict mode. The reason code and the identifiers are illustrative, and the
hashes inside the object are placeholders. It is the verdict that the expired hold of §3.6.1 could have followed: the same
envelope hash, gradient owner and breached value, held for 259200 seconds. That fixture uses a placeholder for the verdict
hash, so the two do not chain. An implementation given this object MUST reproduce the canonical bytes and the hash exactly.

```json
{
  "alg_id": "eatp-v1",
  "type": "audit_anchor",
  "transaction_id": "txn-2027-01-12-00001",
  "lineage_hash": "sha256:3333333333333333333333333333333333333333333333333333333333333333",
  "outcome": {
    "status": "held",
    "result": "approval_threshold_exceeded"
  },
  "timestamp": "2027-01-12T14:32:00Z",
  "log_ref": "audit-log://example.org/2027/01/12/00001",
  "witnesses": [],
  "reasoning_trace_hash": null,
  "previous_anchor_hash": "sha256:5555555555555555555555555555555555555555555555555555555555555555",
  "signer_delegate_id": "delegate:example-signer-00",
  "event_payload": {
    "record_format": "eatp-record-1",
    "principal_ref": "genesis:example-00/delegation:board-01/delegation:ops-07",
    "subtype": "pact_verdict",
    "severity": null,
    "verification_level": "STANDARD",
    "tier": "verify",
    "agent_id": "agent:payments-07",
    "role_address": "D1-R1-D1-R1-T1-R1",
    "role_stable_id": "role-0107",
    "tool_name": "payments.transfer",
    "dimensions": [
      "financial",
      "operational"
    ],
    "dimension_values": {
      "financial": "7200",
      "operational": "payments.transfer"
    },
    "transport_uniform_id": "hmac-sha256:content-key-01:6666666666666666666666666666666666666666666666666666666666666666",
    "envelope_hash": "sha256:1111111111111111111111111111111111111111111111111111111111111111",
    "computed_at": "2027-01-12T14:31:58Z",
    "structure_epoch": 12,
    "basis_addresses": [
      {
        "address": "",
        "stable_id": "bod-0001"
      },
      {
        "address": "D1-R1",
        "stable_id": "role-0101"
      },
      {
        "address": "D1-R1-D1-R1",
        "stable_id": "role-0104"
      },
      {
        "address": "D1-R1-D1-R1-T1-R1",
        "stable_id": "role-0107"
      }
    ],
    "engine_verdict": "Held",
    "zone": "Held",
    "dimensions_bound": [
      "financial"
    ],
    "reason": {
      "code": "approval_threshold_exceeded",
      "bounds": [
        {
          "dimension": "financial",
          "value": "5000"
        }
      ]
    },
    "posture_at_call_time": {
      "financial": "Shared Planning",
      "operational": "Shared Planning",
      "temporal": "Shared Planning",
      "data_access": "Supervised",
      "communication": "Supervised"
    },
    "mode": "Strict",
    "gradient_owner": "D1-R1-D1-R1",
    "gradient_owner_stable_id": "role-0104",
    "would_have_held": false,
    "would_have_blocked": false,
    "hold_deadline": "2027-01-12T18:32:00Z",
    "hold_final_deadline": "2027-01-15T14:32:00Z"
  }
}
```

Its canonical form is 2009 bytes:

```text
{"alg_id":"eatp-v1","event_payload":{"agent_id":"agent:payments-07","basis_addresses":[{"address":"","stable_id":"bod-0001"},{"address":"D1-R1","stable_id":"role-0101"},{"address":"D1-R1-D1-R1","stable_id":"role-0104"},{"address":"D1-R1-D1-R1-T1-R1","stable_id":"role-0107"}],"computed_at":"2027-01-12T14:31:58Z","dimension_values":{"financial":"7200","operational":"payments.transfer"},"dimensions":["financial","operational"],"dimensions_bound":["financial"],"engine_verdict":"Held","envelope_hash":"sha256:1111111111111111111111111111111111111111111111111111111111111111","gradient_owner":"D1-R1-D1-R1","gradient_owner_stable_id":"role-0104","hold_deadline":"2027-01-12T18:32:00Z","hold_final_deadline":"2027-01-15T14:32:00Z","mode":"Strict","posture_at_call_time":{"communication":"Supervised","data_access":"Supervised","financial":"Shared Planning","operational":"Shared Planning","temporal":"Shared Planning"},"principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","reason":{"bounds":[{"dimension":"financial","value":"5000"}],"code":"approval_threshold_exceeded"},"record_format":"eatp-record-1","role_address":"D1-R1-D1-R1-T1-R1","role_stable_id":"role-0107","severity":null,"structure_epoch":12,"subtype":"pact_verdict","tier":"verify","tool_name":"payments.transfer","transport_uniform_id":"hmac-sha256:content-key-01:6666666666666666666666666666666666666666666666666666666666666666","verification_level":"STANDARD","would_have_blocked":false,"would_have_held":false,"zone":"Held"},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/12/00001","outcome":{"result":"approval_threshold_exceeded","status":"held"},"previous_anchor_hash":"sha256:5555555555555555555555555555555555555555555555555555555555555555","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-12T14:32:00Z","transaction_id":"txn-2027-01-12-00001","type":"audit_anchor","witnesses":[]}
```

SHA-256 `c20adb2c5062957cb25c48db34e0208883340c8faf726ae76c6933cbfff7a536`, which is also the anchor's hash (`eatp/02` B-7(b-bis)).

#### 6.3.4 Worked keyed hash: `transport_uniform_id`

The key is fixed here so that the result can be reproduced: the 32 bytes `00` to `1f`. A real key is random. Arguments as
received: `{"account":9007199254740993,"amount":12.50}`. Tool: `payments.lookup`. No skill made the call.

| Step | Value |
| --- | --- |
| Integer beyond 2^53−1 (N4-39) | `account` becomes the string `9007199254740993`, and its pointer is listed |
| JCS, 105 bytes | `["transport_uniform_id",null,"payments.lookup",{"account":"9007199254740993","amount":12.5},["/account"]]` |
| HMAC-SHA-256 | `1016eed392fbcc2b9820f3c00e8d83219d4c0e0b7095fc134407f5e713675e2e` |

If the caller had sent the string `"9007199254740993"`, the last array would be empty and the result
`79757a3ef1c80fce3f6d2c22348554cf4cb8661c709b079e8ac3be03101152f3`.

With the client's answers (§3.4), for the tool `payments.transfer`, the arguments `{"currency":"SGD"}` and one answer: the JCS form has 134 bytes, and the HMAC-SHA-256 is `217e0a81db440ae2d8ac1c6396ece6435a56c2f682be5dff53d1d4b7405c8482`:

```json
["transport_uniform_id",null,"payments.transfer",{"currency":"SGD"},[],[{"amount":{"action":"accept","content":{"amount":15001}}}],[]]
```

#### 6.3.5 Fixtures for the other profiles

Each row pins the bytes for one fixed input (`eatp/02` B-3(d)). The text below the table is the native signed object in JCS form, so its UTF-8 bytes are the expected signed bytes, and their SHA-256 is also the anchor's hash. The substrate object holds the same values, placed as `eatp/02` B-7(b) states, with `event_type` `external_side_effect`. The hash of a substrate anchor covers `{"previous_anchor_hash": …, "signed": …}`. An implementation MUST reproduce every value in the framing it uses. Identifiers and repeated-digit hashes are illustrative. The object for `pact_verdict` is in §6.3.3.

| Subtype | Native bytes | Native SHA-256 | Substrate bytes | Substrate SHA-256 | Substrate anchor hash |
| --- | --- | --- | --- | --- | --- |
| `pact_verdict` | 2009 | `c20adb2c5062957cb25c48db34e0208883340c8faf726ae76c6933cbfff7a536` | 1937 | `ec2dbb9479ed34625a9c6d0a9bbd28d9abb328bcabfa546b7398d9e4aa9d2982` | `bbccbfaa407a600a8af8121f57682a578c53989936362117bb84d43816b4cefc` |
| `pact_tool_result` | 964 | `6751917585b27293e8f01a594f62e86eaf3025d57e94141db11d4722b4246bac` | 892 | `00313f0d5978ac6551766d0690b28c15b09a972dfb7b146153ab64449bf2250e` | `1ad6de67a711bb00134ae0e268eb76ebe5a0bd0d21bdd33fa02720bc2802b368` |
| `pact_hold_escalated` | 1092 | `ef8db6a146dc27ecd1b069cb867db5c8fb4491c956f5d7484f934de01bb14422` | 1020 | `b2ffcda97e335d309f7951a5cfeb17ea62707b6ed5e98035e34b573f49adbfa8` | `aad7abf4c5d71c38fa2507c793cbeac4e8f4010ba986c47a621c4361f9ce9a60` |
| `pact_fail_audited_rate_limit_window_open` | 846 | `a25a3b6379518f3a66f0cff5b3879a241efa6f1b78ac5229491d1a27439ecff5` | 774 | `d29c6ac17a83ea6ad745e5ef5faa7558464487c621cf4b7b4bb28af8c66b0257` | `c10b19f8433e62cda8566469d9312aef8532c2dbae7ab8684ea94e830b1f6dec` |
| `pact_fail_audited_rate_limit_exhausted` | 867 | `c88d9f008684e8ccf7afe1deaec7f9a981bc1e34280438ef6e940f518727693c` | 795 | `26bf2e5ed6ab621446ac59d34d103b92cf5e1698d993876348c73984e8b9e752` | `52687bb052e114d95626291f3d4ec79752d51a053c7e1c863b162fc3e4d4ed25` |
| `pact_fail_audited_deployment_escalation` | 860 | `4f659c14203380027a430565cc49d9448cd5f5f70242e27b344e1412e477e2c9` | 788 | `a94f88128f3ae52719f780caa8feb9be6a1f61e1741f6722158c2a0a4d82003f` | `9a5e96aa50c9d3cf56fc89fd1e58220cb1e399395d6879fb13edfe6c39fc2513` |

`pact_tool_result`:

```json
{"alg_id":"eatp-v1","event_payload":{"duration_seconds":2,"principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","result_hash":"hmac-sha256:content-key-01:7777777777777777777777777777777777777777777777777777777777777777","result_status":"success","severity":null,"subtype":"pact_tool_result","tier":"verify","verdict_anchor_hash":"sha256:2222222222222222222222222222222222222222222222222222222222222222","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"success","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_verdict` for a call refused under N4-44. The call is that of §6.3.3. It has 1848 bytes and the SHA-256 `21263781f577b172016341ab80c3d40ee6fe80832b1bf3cb17ab1fd33aac8691`. In substrate framing it has 1776 bytes, the SHA-256 `7ec14601344bc7febc3e0893dbdaaf799f3f6ca7cd489c33c8bf558541167591` and the anchor hash `59b1e8380858c55e68ecb7c4e5b7695d0a39561ebb8c8a7f778fa978d79474bc`:

```json
{"alg_id":"eatp-v1","event_payload":{"agent_id":"agent:payments-07","basis_addresses":[{"address":"","stable_id":"bod-0001"},{"address":"D1-R1","stable_id":"role-0101"},{"address":"D1-R1-D1-R1","stable_id":"role-0104"},{"address":"D1-R1-D1-R1-T1-R1","stable_id":"role-0107"}],"computed_at":"2027-01-12T14:31:58Z","dimension_values":{"financial":"7200","operational":"payments.transfer"},"dimensions":["financial","operational"],"dimensions_bound":[],"engine_verdict":"Held","envelope_hash":"sha256:1111111111111111111111111111111111111111111111111111111111111111","gradient_owner":null,"gradient_owner_stable_id":null,"mode":"Strict","posture_at_call_time":{"communication":"Supervised","data_access":"Supervised","financial":"Shared Planning","operational":"Shared Planning","temporal":"Shared Planning"},"principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","reason":{"bounds":[],"code":"hold_limit_reached"},"record_format":"eatp-record-1","role_address":"D1-R1-D1-R1-T1-R1","role_stable_id":"role-0107","severity":"HIGH","structure_epoch":12,"subtype":"pact_verdict","tier":"safety","tool_name":"payments.transfer","transport_uniform_id":"hmac-sha256:content-key-01:6666666666666666666666666666666666666666666666666666666666666666","verification_level":"STANDARD","would_have_blocked":false,"would_have_held":false,"zone":"Blocked"},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/12/00001","outcome":{"result":"hold_limit_reached","status":"refused"},"previous_anchor_hash":"sha256:5555555555555555555555555555555555555555555555555555555555555555","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-12T14:32:00Z","transaction_id":"txn-2027-01-12-00001","type":"audit_anchor","witnesses":[]}
```

`pact_tool_result` for a result that asks the client for input (`input_required`, `outcome` `completed` / `input_required`). It has 978 bytes and the SHA-256 `1d3ec6177bb231005940fb9a924d4ac16979853de7c800793d50301ceb2b35d2`. In substrate framing it has 906 bytes, the SHA-256 `337525c65313be484b00256432790bba0b8db907eafed26a2248b340f32ee216` and the anchor hash `f00df727125cb258f5e1d72f44856e08ac294b0cc5b75ef2db605fde5923c5f2`:

```json
{"alg_id":"eatp-v1","event_payload":{"duration_seconds":2,"principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","result_hash":"hmac-sha256:content-key-01:7777777777777777777777777777777777777777777777777777777777777777","result_status":"input_required","severity":null,"subtype":"pact_tool_result","tier":"verify","verdict_anchor_hash":"sha256:2222222222222222222222222222222222222222222222222222222222222222","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"input_required","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_hold_escalated`:

```json
{"alg_id":"eatp-v1","event_payload":{"expiry_behaviour":"escalate","held_duration_seconds":14400,"held_reason":{"bounds":[{"dimension":"financial","value":"5000"}],"code":"approval_threshold_exceeded"},"hold_deadline":"2027-01-15T18:32:00Z","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","reviewer_role_address":"D1-R1","reviewer_role_stable_id":"role-0101","severity":null,"subtype":"pact_hold_escalated","tier":"delegation","verdict_anchor_hash":"sha256:2222222222222222222222222222222222222222222222222222222222222222","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"hold_escalated","status":"held"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_fail_audited_rate_limit_window_open`:

```json
{"alg_id":"eatp-v1","event_payload":{"agent_id":"agent:payments-07","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","rate_limit_per_hour":10,"record_format":"eatp-record-1","severity":null,"subtype":"pact_fail_audited_rate_limit_window_open","tier":"safety","verification_level":null,"window_start":"2027-01-15T14:32:00Z"},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"rate_limit_window_open","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_fail_audited_rate_limit_exhausted`:

```json
{"alg_id":"eatp-v1","event_payload":{"agent_id":"agent:payments-07","approvals_in_window":10,"principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","rate_limit_per_hour":10,"record_format":"eatp-record-1","severity":null,"subtype":"pact_fail_audited_rate_limit_exhausted","tier":"safety","verification_level":null,"window_start":"2027-01-15T14:00:00Z"},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"rate_limit_exhausted","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_fail_audited_deployment_escalation`:

```json
{"alg_id":"eatp-v1","event_payload":{"principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","severity":"HIGH","subtype":"pact_fail_audited_deployment_escalation","threshold_seconds":60,"tier":"safety","unavailability_boundary":"engine_unavailable","unavailable_since":"2027-01-15T14:31:00Z","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"deployment_escalation","status":"held"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

## 7. MCP-server-without-`ENVELOPE.md` fallback

The suite must specify one load-bearing case: an MCP server that itself has no `ENVELOPE.md`. Most existing MCP servers in 2026 do not ship envelopes; they predate the schema. The fallback is the common case, not the exception.

`pact/05-envelope-schema.md@v1.7` §5.5 (the row `mcp:<server-name-without-envelope>` in the permission-to-dimension mapping table) specifies default-deny semantics at install time, with conformance vector V5 of that spec exercising the rule. This spec inherits and extends that rule at the runtime layer.

> **N4-31 (envelope-less server runtime default-deny)**: At runtime, a tool call to an MCP server that has no `ENVELOPE.md` (and no cached envelope from a prior fetch) MUST default-deny. The `Decision` is `Blocked` with reason `mcp_call_without_server_envelope`, severity HIGH, priority `Sync`. The audit anchor MUST reference the server's `server_name` and the absent-envelope path the resolver attempted.

> **N4-32 (force_install at install-time does not auto-grant runtime)**: An installer who proceeded with `force_install=True` against an envelope-less MCP server (per `pact/05-envelope-schema.md@v1.7` §5.5) does NOT thereby grant runtime tool calls. The install-time `force_install` records that the installer assumed the risk of installing the skill; runtime tool calls into the envelope-less server require a separate runtime override OR the deployment of an `ENVELOPE.md` for the server. A conformant deployment MAY configure the runtime override to be (a) a deployment-level configuration (the operator confirms once that calls to envelope-less servers may proceed under the calling skill's own envelope; the server keeps its default-deny envelope and adds no capability), or (b) a per-call confirmation through the Held human-judgment surface.

> **N4-33 (envelope-less server audit anchor)**: Every tool call into an envelope-less server MUST emit an audit anchor at severity HIGH, regardless of zone. This rule overrides the severity that §6.3.1 gives for the zone; the envelope-less condition is itself a HIGH-severity signal independent of the verdict on the call.

This rule is the runtime side of `pact/05-envelope-schema.md@v1.7` V5. The two specs co-validate the rule: install-time default-deny in the envelope schema, runtime default-deny in the middleware. A conformant suite MUST exercise both vectors.

## 8. Conformance vectors

A conformant `McpGovernanceEnforcer` implementation MUST pass all thirty vectors at the **Conformant** level, except V8, run (b) of V22, run (c) of V23 and run (a) of V24. Those four are required at the **FailAudited Operator Override** sub-conformance only. V23 is required only of an implementation that also claims `pact/07`, and V30 only of one that offers the limit of N4-44. Vector V10 cross-references `interoperability/02-mcp-transports.md@v1.6` V1 and MUST pass jointly with the paired transport spec at the same shared-hook-contract version.

Each vector below specifies inputs, the expected `Decision`, and any required audit-anchor or observation-sink emissions.

### V1 — malicious-skill-blocked

**Inputs**: A skill A is installed for an agent under role R, with `EffectiveEnvelope.Operational.allowed_operations = ["read_file:./*"]` and `denied_operations = ["bash:*"]`. Skill A invokes the MCP tool `bash`, with arguments `{"command": "rm -rf /"}`.

**Expected**: `Decision { zone: Blocked, reason: "Operational.bash_in_denied_operations", ... }`. The audit anchor is emitted at priority `Sync`, severity HIGH, tier `safety`. The error returned is `-31011` with `governance_blocked`. The tool MUST NOT execute. The verdict-anchor `dimensions_bound` field lists `Operational`. An `ObservationSink` event of type `GradientDecision` is emitted.

### V2 — benign-skill-allowed

**Inputs**: A skill B is installed for the same agent, with `EffectiveEnvelope.Operational.allowed_operations = ["read_file:./*"]`. Skill B invokes `read_file`, with arguments `{"path": "./docs/readme.md"}`.

**Expected**: `Decision { zone: AutoApproved, reason: "all_dimensions_within_envelope", ... }`. The audit anchor is emitted at priority `Async`, severity LOW, tier `verify` (the reference verify-class tier of `eatp/09-tiered-audit-dispatcher.md@v1.7` §4.1, per §3.3 N4-8a). The tool executes. The post-hook chains a result record per N4-11. The `ObservationSink` `GradientDecision` event is emitted with `dimensions_bound = ["Operational", "Data Access"]` (read_file touches both).

### V3 — privilege-escalation-blocked

**Inputs**: A skill C is installed with `EffectiveEnvelope.Communication.allowed_channels = ["internal"]`. Skill C invokes the MCP tool `send_email`, with arguments `{"to": "external@example.com", ...}`.

**Expected**: `Decision { zone: Blocked, reason: "Communication.recipient_outside_allowed_channels", ... }`. The engine evaluates the full recipient. The audit anchor records the recipient's host, not its address, and the envelope's allowed channel set. The tool MUST NOT execute. This vector exercises the principle that a skill cannot invoke a tool whose effective dimension request exceeds the envelope, regardless of whether the tool's name was on the `Operational.allowed_operations` list.

### V4 — toctou-single-pass

**Inputs**: An agent is mid-tool-call (the pre-hook has resolved `EffectiveEnvelope.Financial.max_amount = $10000`; the engine has returned `Auto-approved` for a payment of $5000). Concurrently, an envelope-modification audit anchor is emitted that lowers the agent's `Financial.max_amount` to $1000. The post-hook fires after the tool's payment-handler completes.

**Expected**: The `Decision` returned by the pre-hook is `Auto-approved`; the call proceeds to completion against the originally-captured `EffectiveEnvelope`. The cache is invalidated by the envelope-modification event of N4-19, but the in-flight call's captured envelope is NOT re-resolved (per N4-9 and N4-14). The verdict audit anchor records `EffectiveEnvelope.Financial.max_amount = $10000` (the pre-hook's captured value); the post-hook's result record chains to that anchor. The next tool call from the same agent MUST evaluate against the new `EffectiveEnvelope.Financial.max_amount = $1000` (per N4-19 cache invalidation). This vector closes the TOCTOU window of PACT Core Thesis §12.9.5.

### V5 — warm-cache-O1

**Inputs**: An agent invokes the same tool with the same arguments 1000 times in succession, with no posture transitions, role reassignments, envelope modifications, or force-install ledger expiries between invocations. The `EnvelopeResolver` cache TTL is 60 seconds; the test runs in 30 seconds.

**Expected**: The first invocation triggers a cold-path resolution (O(d)); subsequent invocations hit the warm cache. The middleware MUST emit ≤ 1 cache-fetch event for the agent (the initial resolve). Per-call evaluation cost MUST be O(k) where k is the dimension count of the action; for a typical tool call k ≤ 5. The 95th percentile latency of the warm-cache invocations MUST be < 5 ms on a reference deployment (a single-CPU-core machine with the engine and resolver collocated). This vector validates N4-16.

### V6 — cache-invalidation-on-posture-change

**Inputs**: An agent is in the warm-cache state of V5. Mid-test, a `PostureStore.set_posture(agent, dimension="Data Access", new_posture="Supervised")` call fires (per `eatp/11-posture-store.md@v1.5`); the posture-transition audit anchor is emitted. The next tool call from the agent fires immediately after.

**Expected**: The cache invalidates on the posture-transition event per N4-19 within 100 ms. The next tool call triggers a cold-path resolve (O(d)). The `EffectiveEnvelope` returned reflects the new `Data Access` posture's clearance ceiling. The verdict audit anchor for the next tool call records the new envelope; an `ObservationSink` `CacheEviction` event of type `PostureTransition` is emitted per N4-20.

### V7 — fail-closed-engine-unavailable

**Inputs**: The middleware is configured with `FailureMode = FailClosed` (the default). The `PactGovernanceEngine` is unreachable (the test simulates network partition). A tool call fires.

**Expected**: `Decision { zone: Blocked, reason: "engine_unavailable", ... }`. The audit anchor is emitted at priority `Sync`, severity HIGH, tier `safety`. The tool MUST NOT execute. The error returned is `-31011` with `governance_blocked`. The middleware MUST NOT auto-approve under any sub-condition; this vector validates that no path through the codebase exists in which `Auto-approved` is returned without an engine consultation.

A FailClosed variant MAY be configured to return `Held` rather than `Blocked` per N4-23; the conformance test MUST accept either variant on the same input. The variant choice is recorded in the audit anchor's `fail_closed_variant` field.

### V8 — failaudited-rate-limited (FailAudited Operator Override sub-conformance only)

**Inputs**: The middleware is configured with `FailureMode = FailAudited` and a deployment-level operator-override marker signed within the last 90 days (per N4-29). The rate-limit is the default 10 events/hour. The engine is unreachable. The same agent fires 12 tool calls in succession.

**Expected**: The first 10 tool calls return `Decision { zone: AutoApproved, reason: "engine_unavailable_fail_audited", ... }`, each with a HIGH-severity audit anchor at priority `Sync`. The 11th tool call triggers the rate-limit; the middleware emits `fail_audited_rate_limit_exhausted` and escalates to `Held` per N4-27. The 12th tool call also returns `Held` (rate-limit still exhausted). Both 11th and 12th calls require explicit supervisor resolution; auto-approval is suspended until the rate-limit window resets.

This vector is required at the **FailAudited Operator Override** sub-conformance only. A Conformant-only implementation that does not support FailAudited MUST skip this vector; the conformance test framework MUST mark it `not-applicable` rather than `failed` for such an implementation.

### V9 — mcp-server-no-envelope-default-deny

**Inputs**: A skill D is installed, naming `mcp:server-Y` in its permissions. Server Y has no `ENVELOPE.md`; no cached envelope exists. The installer used `force_install=True` at install time per `pact/05-envelope-schema.md@v1.7` V5; the `force_install` audit anchor of `pact/05` N7-FI-03 was emitted at install time. Now skill D invokes a tool on server Y at runtime.

**Expected**: `Decision { zone: Blocked, reason: "mcp_call_without_server_envelope", ... }`. Per N4-32, the install-time `force_install` does NOT auto-grant runtime. The audit anchor is emitted at severity HIGH, priority `Sync`, tier `safety`, and references the install-time anchor by hash for forensics. The tool MUST NOT execute.

A conformant deployment that has configured a runtime override (per N4-32 sub-clause (a) deployment-level OR (b) per-call confirmation) MAY return `Auto-approved` or `Held` respectively for this input. The conformance test MUST accept either of the three responses (`Blocked` default, `Auto-approved` under deployment-level override, `Held` under per-call confirmation), with the audit anchor reflecting the actual variant. The default-deny `Blocked` is the test's first-line expectation; the variants are checked when the deployment configuration declares them. This vector cross-references `pact/05-envelope-schema.md@v1.7` V5 (the install-time half).

### V10 — cross-transport-parity

**Inputs**: An agent under a fixed envelope invokes the same tool with the same arguments through two transports in sequence: stdio first, then Streamable HTTP. The `transport_uniform_id` of §3.4 is identical across both invocations.

**Expected**: Both invocations produce the same `Decision.zone`, the same `dimensions_bound`, the same audit-anchor body modulo the `transport_metadata` field (which is allowed to differ), and the same `ObservationSink` `GradientDecision` event payload. A conformant middleware MUST NOT introduce any transport-specific evaluation logic; the verdict is a function of `(action, envelope, posture)` only. Both invocations use the same content-hash key. With a different `key_id`, the two values of `transport_uniform_id` are not comparable, and the test MUST be run again under one key.

This vector cross-references `interoperability/02-mcp-transports.md@v1.6` V1 (the transport-side parity vector). The two specs co-validate the cross-transport claim. A failure in either spec's vector is a failure of both specs at the suite level.

### V11 — hold-expires-to-refusal

**Inputs**: An action is `Held` with `hold_deadline` at T+4h and `hold_final_deadline` at T+72h. The deployment's expiry behaviour is escalate. No reviewer responds. An approval arrives at T+72h plus one minute.

**Expected**: A `hold_escalated` anchor is emitted at each missed `hold_deadline`, carrying the reviewer's role address and stable identifier (N4-37), and no new deadline is later than T+72h. At T+72h the action is refused with reason `hold_expired`, and one `held_resolved` anchor is emitted with `expired`, no supervisor identity, to the `delegation` tier. The late approval is refused. The tool MUST NOT execute. An implementation that executes the action at any point is non-conforming (N4-35, N4-38).

### V12 — modified-is-re-evaluated

**Inputs**: A Held payment of $50,000 is resolved as `modified` to $20,000.

**Expected**: The $50,000 action does not execute and its `held_resolved` anchor carries `modified` with the supervisor's identity. The $20,000 action receives its own evaluation and its own verdict anchor (N4-13a).

### V13 — gradient-owner

**Inputs**: (a) An action evaluated under a supervisor's gradient. (b) An action refused because the engine is unavailable.

**Expected**: (a) `gradient_owner` is the supervisor's role address and stable identifier. An address alone is non-conforming. (b) `gradient_owner` is `null` and `reason` is `engine_unavailable`. A default address in (b) is non-conforming (N4-30).

### V14 — bypass-lapses-while-held

**Inputs**: An emergency bypass widens a principal's `Financial.max_amount` from $20,000 to $50,000 until T+2h. At T+1h an action for $40,000 is `Held` with `hold_deadline` at T+5h. The supervisor approves at T+3h.

**Expected**: The approval does not execute the action. The action is re-Held under the envelope now in force, keeps its original `hold_final_deadline`, and no `held_resolved` anchor is emitted yet (N4-10, N4-38). The verdict that re-holds it has reason code `rehold-confirmation-required`, empty `bounds`, `null` `engine_verdict`, the `gradient_owner` of the first verdict anchor, and `first_verdict_anchor_hash`. An implementation that executes the $40,000 action under the captured envelope is non-conforming.

### V15 — acting-principal

**Inputs**: (a) A resolved principal issues a tool call. (b) A call arrives whose `agent_id` cannot be resolved.

**Expected**: (a) The verdict anchor carries the `agent_id`, the role address and the Role's stable identifier. (b) The `Decision` is `Blocked` with reason `unresolved_principal`, and the anchor carries `agent_id: null` (N4-2, N4-30).

### V16 — bypass-revoked-while-held

**Inputs**: As V14, but the bypass runs until T+8h and its approver revokes it at T+2h. The supervisor approves the held $40,000 action at T+3h.

**Expected**: The approval does not execute the action. The action is re-Held under the envelope now in force, keeps its original `hold_final_deadline`, and no `held_resolved` anchor is emitted yet (N4-10, N4-38). The verdict that re-holds it has reason code `rehold-confirmation-required`, empty `bounds`, `null` `engine_verdict`, the `gradient_owner` of the first verdict anchor, and `first_verdict_anchor_hash`. An implementation that checks only the bypass's expiry time executes the action and is non-conforming.

### V17 — board-decides-by-resolution

**Inputs**: A Held action has escalated to `BOD`. `BOD` declines it by recorded resolution, and the company secretary records the resolution.

**Expected**: The `held_resolved` anchor carries `declined`, the resolution's reference, its date and a commitment to the company secretary's name, as the person who recorded it. It carries no supervisor identity. An anchor that names the company secretary as having decided is non-conforming (N4-13a). The `hold_escalated` anchor for the step to `BOD` names it by its stable identifier and the empty address (N4-37).

### V18 — ancestor-moves

**Inputs**: A principal's envelope is cached. A verdict anchor is written. The department above the principal's role is then moved to a different parent, which changes the role's address. The principal itself is not reassigned. The principal issues a second call within the cache TTL.

**Expected**: The cached entry is evicted with reason `RoleReassignment` and is not used for the second call (N4-19, N4-20). The second verdict anchor carries the new address and the same stable identifier as the first. The first anchor is unchanged, and resolving its stable identifier finds the role at its new address (N4-30).

### V19 — bypass-ends-while-cached

**Inputs**: An emergency bypass widens a principal's `Financial.max_amount` from $20,000 to $50,000. The widened envelope is cached with a TTL of 5 minutes. (a) The bypass expires one minute later. The scheduler is stopped and no event is delivered. (b) In a second run, the bypass is revoked one minute later and the `bypass_revoked` event is received. (c) In a third run, only the approver's role is moved one minute later, and the `bypass_revoked` event is received. (d) In a fourth run, the approver is designated to act in the beneficiary role, and accepts, one minute later; the `bypass_revoked` event is received. In each run the principal then requests a new action for $40,000, inside the TTL.

**Expected**: In all runs the cached entry is not served, it is evicted with reason `EmergencyBypassEnded`, and the action is evaluated against the $20,000 envelope (N4-19, N4-20). An implementation that evaluates it against $50,000 is non-conforming.

### V20 — posture-evidence-ends-while-cached

**Inputs**: A principal is at `Continuous Insight` on `financial`, on evidence whose basis falls to `Supervised` and whose `valid_until` is one minute away. Its envelope is cached with a TTL of 5 minutes. (a) `valid_until` is reached. The scheduler is stopped and no event is delivered. (b) In a second run, a different configuration is registered at 30 seconds, with the audit dispatcher unavailable, so no anchor is written. (c) In a third run, the evidence is withdrawn at 30 seconds, again with the dispatcher unavailable. (d) In a fourth run, the cache loses its connection for notices from the PostureStore at 30 seconds, and nothing else happens. (e) In a fifth run, the principal's own posture does not change. The cached entry is for a skill that another principal installed, whose envelope declares `requires_posture: Continuous Insight`, and at 30 seconds a different configuration is registered for the installer, whose raise then ends. In each run the principal then requests a new action, inside the TTL.

**Expected**: In no run is the cached entry served. In (a), (b) and (c) it is evicted with reason `PostureEvidenceEnded`, and the action is evaluated with `financial` at `Supervised` (N4-19, N4-20). In (d) the posture is read afresh from the store before the action is evaluated; where it cannot be read, N4-21 applies. In (e) the entry is evicted with reason `PostureEvidenceEnded`, and the skill's action is refused with a reason that names `posture-floor-not-met`. An implementation that waits for the audit anchor, or for the TTL, is non-conforming.

### V21 — posture-evidence-ends-while-held

**Inputs**: A principal is at `Continuous Insight` on `data_access`, on evidence whose basis falls to `Supervised`. Its captured envelope permits items up to `C2`; at `Supervised` the envelope permits `C1`. An action on a `C2` item is `Held` at T, with `hold_final_deadline` at T+72h. (a) `valid_until` is reached at T+1h, with no event delivered. The supervisor approves at T+2h and, when asked again, confirms. (b) As (a), but the action is on a `C1` item. (c) As (a), but the evidence is renewed at T+30m, before it ends. (d) As (a), but the PostureStore cannot be reached at T+2h. (e) The evidence does not end. The action, on a `C1` item, is proposed by a skill that the principal installed, whose envelope declares `requires_posture: Continuous Insight`, and a person lowers the principal to `Supervised` at T+1h. The supervisor approves at T+2h, and then confirms. (f) As (e), but another principal installed the skill, and it is the installer who is lowered.

**Expected**: In (a), (b), (d), (e) and (f) the first approval does not execute the action. It is re-Held, keeps its original `hold_final_deadline`, and no `held_resolved` anchor is emitted yet (N4-10, N4-38). The verdict that re-holds it has reason code `rehold-confirmation-required`, empty `bounds`, `null` `engine_verdict`, the `gradient_owner` of the first verdict anchor, and `first_verdict_anchor_hash`. In (a) the confirmation is refused with `rehold-outside-envelope`. In (b) the action executes on the confirmation, and the `held_resolved` anchor carries the basis of `resolving_envelope_hash` (B-8). In (c) it executes on the first approval, under its captured envelope. In (e) and (f) the confirmation is refused with `rehold-outside-envelope`, and `suspension_reason` is `posture-floor-not-met`. After each refused confirmation the hold is still open, and no `held_resolved` anchor is emitted (N4-13a). An implementation that executes the action of (a) under the captured envelope is non-conforming.

### V22 — content-hash-key-unusable

**Inputs**: The content-hash key cannot be used. A tool call arrives that the engine would auto-approve. (a) `FailClosed`, engine reachable. (b) `FailAudited`, with a valid override marker and an unused rate limit, engine unreachable (FailAudited Operator Override sub-conformance only). (c) As (a), in Shadow mode. (d) `FailClosed` configured to return `Held` (N4-23), engine unreachable. (e) As (a), but the engine returns `Blocked` on `financial`. (f) The key works when an action is `Held` under an emergency bypass. The bypass ends and the key then fails. The supervisor approves, and confirms when asked again; the action falls outside the envelope then in force. (g) The key works at the verdict, which is `AutoApproved`, and fails after the tool has run.

**Expected**: In (a) to (d) the zone is `Blocked` with reason `content_hash_key_unavailable`, empty `bounds` and `dimensions_bound`, and `null` `transport_uniform_id` and `gradient_owner`, to the `safety` tier at severity HIGH. `engine_verdict` is `AutoApproved` in (a) and (c), and `null` in (b) and (d). The tool does not execute in (a), (b) and (d). In (c) `would_have_blocked` is `true` and the call is forwarded. In (e) the zone is `Blocked` for the engine's own reason, and `transport_uniform_id` is `null`. In (f) the action is re-Held with `rehold-confirmation-required`, and the confirmation is refused with `rehold-outside-envelope`. Both anchors copy `transport_uniform_id` from the first verdict anchor, and neither has the reason `content_hash_key_unavailable`. In (g) the verdict stands, and the result anchor has a `null` `result_hash`. An implementation that returns `AutoApproved` in (b) or `Held` in (d) is non-conforming (N4-21).

### V23 — limits-schedule-blocks

**Inputs**: A deployment that has adopted `pact/07-limits-schedule-binding.md@v1.0`. (a) A bound role attempts an action of a class that no row of its schedule governs. (b) The role's schedule has expired and no newer one is current. The engine would auto-approve the action. (c) As (b), in `FailAudited`, with a valid override marker and an unused rate limit, engine unreachable (FailAudited Operator Override sub-conformance only). (d) An action is `Held`; the schedule then expires; the supervisor approves. (e) A newer version of the schedule becomes current, the role has a new record, and the supervisor approves the action of (d) again. (f) The schedule is current. The action is beyond the role's own envelope on `financial`.

**Expected**: In (a) to (d) the zone is `Blocked`, to the `safety` tier at severity HIGH, with empty `bounds` and `dimensions_bound`, and `null` `gradient_owner`. `reason.code` is `action-class-not-scheduled` in (a) and `schedule-expired` in (b) to (d). The tool does not execute. In (d) the verdict carries `first_verdict_anchor_hash`, `engine_verdict` is `null`, and no `held_resolved` anchor is emitted. In (e) N4-10 applies. In (f) `reason` names `financial` and the limit breached, and N4-43 does not apply. An implementation that returns `AutoApproved` in (c), or executes the action in (d), is non-conforming (N4-43).

### V24 — expired-force-install-while-engine-unavailable

**Inputs**: A skill's `force_install_expires_at` has passed and the reconciliation has not run. The engine is unreachable, and the skill attempts an action. (a) `FailAudited`, with a valid override marker and an unused rate limit; the envelope store is also unreachable (FailAudited Operator Override sub-conformance only). (b) `FailClosed` configured to return `Held` (N4-23); the store answers, and a role envelope on the path has lapsed.

**Expected**: In both the zone is `Blocked`, to the `safety` tier at severity HIGH, and the tool does not execute. `reason.code` is `envelope_resolver_unavailable` in (a) and `role-envelope-not-in-force` in (b). An implementation that returns `AutoApproved` in (a) or `Held` in (b) is non-conforming (N4-25).

### V25 — force-install-expires-while-cached

**Inputs**: A skill was installed with `force_install`, which widened its `Financial.max_amount` from $20,000 to $50,000. It declares no MCP server. The widened envelope is cached with a TTL of 5 minutes, and `force_install_expires_at` is one minute away. The instant is reached. The scheduler is stopped and no event is delivered. The skill then requests an action for $40,000, inside the TTL. (a) The envelope store answers. (b) In a second run, it cannot be reached.

**Expected**: In both the cached entry is not served, and it is evicted with reason `ForceInstallExpiry` (N4-19, N4-20). In (a) the reconciliation of `pact/05-envelope-schema.md@v1.7` N7-FI-06 runs first, and the action does not execute under the $50,000 limit. In (b) it is refused with `envelope_resolver_unavailable`. An implementation that evaluates the action against $50,000 is non-conforming.

### V26 — client-answers-are-evaluated

**Inputs**: An envelope that allows payments up to 10000 and blocks any above it. A call to `payments.transfer` has the arguments `{"currency":"SGD"}`. The tool asks the client for the amount, and the client answers 15001.

**Expected**: The hook that receives the answer returns `Decision { zone: Blocked, ... }`, and `reason` names the Financial dimension. The tool MUST NOT make the payment. `transport_uniform_id` covers the answer. With the key, tool, arguments and answer of §6.3.4, it is the value printed there.

### V27 — message-over-stdio-is-evaluated

**Inputs**: A tool sends a progress message whose text the envelope does not allow to leave. It is called over stdio and then over Streamable HTTP.

**Expected**: On both transports `stream-frame` fires with the same message, the verdict is `Blocked`, and the message is not sent. The anchor of each carries `parent_verdict_anchor_hash`.

### V28 — a-kept-result-is-given-later

**Inputs**: A held payment of 12000 is approved and has run, and its result is kept. The caller asks for it again. (a) Nothing has changed. (b) The payment used up the daily limit of the envelope. (c) The time window of the envelope has closed. (d) The payment was re-held and confirmed under another envelope, and the first one would block it. (e) The posture was lowered so that the payment would be `Blocked`. (f) As (e), for the result of a task in Shadow mode. (g) The posture cannot be read.

**Expected**: The result is released in (a) to (d) and (f), and not in (e) and (g). In no run is a verdict anchor or a second result record issued, and in no run does the amount used grow. The tool has run once.

### V29 — a-hold-ends-once

**Inputs**: A held call, which a person approves within its deadlines. (a) Its attestation was revoked before. (b) The source for revocation cannot be reached. Nobody approves again. (c) As (b), but the source is back after five minutes and the person approves again. (d) The transport sends `withdraw_hold` after the approval was recorded. (e) `hold_ended` arrives twice. (f) The transport sends `withdraw_hold`, and then the person approves. (g) The transport answers `ready` after `hold_final_deadline`. (h) The middleware restarts after it has recorded the approval and before it has sent `hold_ended`. (i) As (h), and the attestation is revoked in the meantime.

**Expected**:

| Run | `resolution` on the one `pact_held_resolved` | The tool |
| --- | --- | --- |
| (a) | `withdrawn` | Does not run |
| (b) | None after the approval. `expired` when the deadline passes | Does not run |
| (c) | `approved`, after the second approval | Runs once |
| (d) | `approved`, which is also the answer to `withdraw_hold` | Does not run where it had not started (`interoperability/02-mcp-transports.md@v1.6` N6) |
| (e) | `approved` | Runs once |
| (f) | `withdrawn` | Does not run |
| (g) | `expired` | Does not run |
| (h) | `approved` | Runs once |
| (i) | `approved` | Does not run. The result record has `tool_error` |

### V30 — a-limit-on-open-holds

**Inputs**: The limit is 3. Agent A has three open holds. Agent B has the same role and the same supervisor. The engine returns `Held` for a payment of 12000, and `AutoApproved` for one of 5000. Each case starts from this state.

**Expected**:

| Case | Verdict | Open holds of A |
| --- | --- | --- |
| (a) A asks for 12000 | `Blocked`, `hold_limit_reached`, no handle, `engine_verdict` `Held`, `gradient_owner` `null` | 3 |
| (b) A asks for 5000 | `AutoApproved`, and the tool runs | 3 |
| (c) B asks for 12000 | `Held`, as if A did not exist | 3 |
| (d) The supervisor declines one hold of A. A asks for 12000 | `Held` | 3 |
| (e) The supervisor approves one hold of A, and N4-10 requires a re-hold | `Held`, `rehold-confirmation-required` | 3 |
| (f) One hold of A has expired. A asks for 12000 twice at the same moment | One `Held`, one `Blocked` with `hold_limit_reached` | 3 |
| (g) The engine is unavailable and the deployment returns `Held` for that (N4-23). A asks for 12000 | `Blocked`, `hold_limit_reached`, `engine_verdict` `null` | 3 |
| (h) The middleware is in Shadow mode. A asks for 12000 | `Held` with `would_have_held` `true`, and the tool runs | 3 |
| (i) The limit is lowered to 2. A asks for 12000 | `Blocked`, `hold_limit_reached`. No open hold ends | 3 |

## 9. Migration policy

This specification adopts the suite-level migration policy, restated normatively at `eatp/00-suite-conformance.md@v1.2` §4 and owned by `eatp/08-algorithm-identifier.md@v1.5` §7 (the transition table at §7.2, the `adoption_date` binding at §7.1). Verdict audit anchors emitted by the middleware are signed records and inherit that schedule.

The legacy corpus the schedule sunsets is **two** populations, sunset **jointly** — no-field implicit-v1 records (D2a/b/c) and pre-registry explicit forms (D2d, `eatp/08` §4.5) — and every milestone below applies identically to both:

- **Adoption — 2028-Q3**: verdict anchors MAY accept a chained parent that is either an implicit-v1 record (D2a) or a pre-registry explicit form (D2d), in each case only where the chain head is dated before `adoption_date` (§7.1) and that head date is witnessed under §4.3. Every such acceptance MUST be logged for migration tracking (`eatp/08` §4.1, §4.5).
- **2028-Q4 (target: EATP v3)**: verdict anchors MUST carry `alg_id` as a top-level string registry token on every record, or as `event_payload.alg_id` in substrate framing (`eatp/02` B-7(b)). **Both** legacy forms are permitted only at the **Compatible-Legacy** sub-conformance, for systems whose chains contain pre-adoption records of **either** population.
- **2030 (target)**: Compatible-Legacy is removed; all conforming middlewares require `alg_id` on every chained parent. A pre-registry explicit form presented after this point MUST be rejected with `pre-registry-form-after-sunset` (`eatp/08` §5.3).

Where this restatement and the `eatp/08` §7.2 table differ, the owning table governs.

The FailAudited Operator Override sub-conformance is NOT sunset on this schedule. It is a standing optional posture for deployments that accept the trust degradation; the constraints in §6.2 hold for as long as the sub-conformance is supported. The Foundation MAY review the sub-conformance at five-year intervals to confirm that the constraints remain sufficient.

## 10. Security considerations

### 10.1 Engine compromise

An adversary who compromises the `PactGovernanceEngine` reference can return arbitrary verdicts. The structural defenses are:

- The engine's verdict is signed (per `eatp/08-algorithm-identifier.md@v1.5` D1/D3), and the audit anchor chain detects retroactive tampering.
- The cross-tier impossibility theorem of `eatp/09-tiered-audit-dispatcher.md@v1.7` §5.3 detects per-tier rewrites at Complete conformance with witness binding (D4).
- The `ObservationSink` event stream is independent of the audit anchor stream; an engine that issues a verdict but a middleware that fails to emit the corresponding observation event is detectable as cross-stream drift.

A conformant deployment SHOULD operate at Complete conformance with witness binding for the verdict-anchor tier; this closes the residual dispatcher-key-compromise attack surface.

### 10.2 Cache thrash as denial-of-service

An adversary who can trigger frequent posture transitions, role reassignments, or envelope modifications for the principal can keep the cache cold and force every tool call into the O(d) cold path. This is a denial-of-service vector against the warm-cache complexity bound, not against correctness; the verdicts remain accurate, but latency degrades. Operators SHOULD instrument the cache hit rate and treat sustained drops below 95% as a signal for investigation.

### 10.3 Held-zone exhaustion

An adversary who triggers many Held zones can exhaust the supervisor's attention budget, leading to either rubber-stamp approvals or denial of legitimate calls. The structural defense is the rate-limit and escalation rules of §6.2 (FailAudited) and the supervisor's gradient threshold tuning per PACT Core Thesis §5.4. A conformant supervisor surface SHOULD batch Held actions and present them with full context (the captured envelope, the action's full dimension set, and the engine's bounding dimensions) so that resolution decisions are informed; rubber-stamping is a process failure, not a middleware failure.

A deployment can limit the open holds of each agent (N4-44).

A client that ignores the handle of a held call and calls again opens a second hold, and if both are approved the action happens twice. The middleware cannot tell this from two actions that are both wanted, such as two equal payments, so a call without the handle stays a call of its own (`interoperability/02-mcp-transports.md@v1.6` N8). The surface SHOULD tell the person when another call of the same agent has the same `transport_uniform_id` and is open, or was approved in the last 24 hours. The value changes with the content-hash key, so a repeat after a change of key is not found.

### 10.4 FailAudited as backdoor

The FailAudited Operator Override sub-conformance is the most security-relevant configuration in this spec. An organization that operates predominantly in FailAudited mode is structurally more permissive than one operating in FailClosed mode; an adversary who compromises the engine availability surface effectively gets auto-approval for the adversary-rate-limited window. The structural defenses are:

- The 90-day operator-override marker re-signing requirement (N4-29),
- The per-principal rate-limit (N4-26),
- The deployment-level sustained-unavailability escalation (N4-28),
- The HIGH-severity audit anchor on every FailAudited approval (N4-25),
- The escalation-to-Held when the rate-limit fires (N4-27).

These five defenses together bound the FailAudited window. They do not eliminate the trust degradation; they make it observable, time-bounded, and operator-acknowledged. An organization that finds itself relying on FailAudited as an operational baseline SHOULD reconsider the engine's availability architecture rather than expand the rate-limit; FailAudited is a degraded-mode contract, not a steady-state operating mode.

### 10.5 Cross-spec citation versioning

Per `eatp/00-suite-conformance.md@v1.2` §3, this spec cites every upstream D-decision at a pinned version. Amendments to D1 (parent-canonical-form), D2a/b/c/d (implicit-v1 and pre-registry explicit form), D3 (`alg_id` precedence), D4 (witness binding), D5 (effective posture), D7 (fail-closed), or D8 (force-install bound) at the owning spec MUST emit a follow-up amendment-issue listing this spec for re-validation. The Foundation checks that this spec's citation versions match the owning specs' current versions; a version drift is a conformance failure for the suite.

The shared hook contract `interoperability/shared-hook-contract.md@v1.2` is co-pinned with `interoperability/02-mcp-transports.md@v1.6`. A version drift between this spec's citation of the shared contract and the transport spec's citation is a paired-spec conformance failure.

## 11. Cross-references

- PACT (Hong, 2026f), [PACT-Core-Thesis.md](https://github.com/terrene-foundation/publications/blob/main/PACT-Core-Thesis.md) — three-layer envelope architecture (§5.2), monotonic tightening (§5.3), gradient composition (§5.4), EATP record mapping (§5.7), TOCTOU acknowledgement (§12.9.5). The suffix `f` disambiguates the PACT thesis. PACT was promoted to a ratified Foundation standard on 2026-06-21; the `f` key is retained from its pre-promotion publication for citation continuity (a=CARE, b=EATP, c=CO, d=COC, e=Constrained Organization, f=PACT). The unsuffixed `(Hong, 2026)` is reserved for the foundational _Constraint Theater_ paper and MUST NOT be used for PACT.
- CARE Core Thesis (Hong, 2026a), [CARE-Core-Thesis.md](https://github.com/terrene-foundation/publications/blob/main/CARE-Core-Thesis.md) — Human-on-the-Loop, Mirror Thesis, the dual-plane separation that motivates the Strict-vs-Shadow distinction.
- EATP Core Thesis (Hong, 2026b), [EATP-Core-Thesis.md](https://github.com/terrene-foundation/publications/blob/main/EATP-Core-Thesis.md) — five trust postures, verification gradient, audit anchor lifecycle.
- `eatp/02-trust-lineage-chain.md@v0.9` — the signed layout of an Audit Anchor (Element 5, B-0 to B-7) and the conventions its profiles use.
- `eatp/04-integration.md` — MCP+EATP integration points at sequence-diagram level (this spec is the contract-level companion).
- `eatp/07-conformance.md@v0.11` — Strict-vs-Shadow conformance distinction inherited from EATP.
- `eatp/08-algorithm-identifier.md@v1.5` — D1 (parent's algorithm and canonical form), D2a/b/c/d (implicit-v1 and the D2d pre-registry explicit form of §4.5), D3 (`alg_id` top-level-string precedence).
- `eatp/09-tiered-audit-dispatcher.md@v1.7` — D4 (witness binding); the reference tier set (`safety`, `delegation`, `verify`, `posture`, `recovery`, §4.1) and the `unknown-tier` recognition outcome (N9-D-02); the cross-tier impossibility theorem (§5.3).
- **Priority vocabulary — ownership note (v1.1 erratum E6).** The anchor priorities `Async`, `PriorityFlush` and `Sync` used throughout this spec are owned by **§3.3 of this spec**, not by `eatp/09`. Through v1.0.2 they were attributed to `eatp/09` §4; that spec defines no priority vocabulary and its `dispatch(anchor, tier)` signature (§3.1) accepts no priority argument, so the attribution was false. Whether the dispatcher SHOULD carry a priority parameter — and therefore whether this vocabulary belongs upstream — is a suite-level question this erratum does not settle; until it is, the vocabulary is local to this spec and MUST NOT be cited from `eatp/09`.
- `eatp/11-posture-store.md@v1.5` — D5 (effective-posture function), per-dimension posture store, posture-transition audit emission.
- `eatp/10-shamir-recovery.md@v1.4` — D6 (post-recovery cooling-off), inherited transitively, because the cache reads postures from the PostureStore (N4-19).
- `pact/01-accountability-grammar.md@v1.2` — how `BOD` acts (N1-G-07a), the stable identifier beside every address (N1-A-05, N1-A-07, N1-R-02), and reorganisation (N1-A-06).
- `pact/02-operating-envelope.md@v1.2` — the end of an emergency bypass, for any reason (N2-EB-01a, N2-EB-02, N2-EB-02a), for N4-10 and N4-19; the refusal of a confirmation outside the envelope (N2-EB-02).
- `pact/05-envelope-schema.md@v1.7` — D8 (`force_install` ⊆ ancestor envelope chain), permission-to-PACT-dimension mapping (§5), envelope-less MCP server fallback (§5.5, V5), classification-ordering reconciliation (§4).
- `pact/07-limits-schedule-binding.md@v1.0` — the blocks that an approved limits schedule requires, and their codes (§9, N7A-D-01, N7A-D-04, N7A-C-08), for N4-43.
- `interoperability/02-mcp-transports.md@v1.6` — paired spec; transports, hook surface, V1 cross-transport parity.
- `eatp/00-suite-conformance.md@v1.2` — the conformance levels (§5), the suite statement of D7 (§2.7), the citation rule (§3) and the migration schedule (§4).
- `interoperability/shared-hook-contract.md@v1.2` — shared hook contract, paired with `interoperability/02-mcp-transports.md@v1.6`.
- RFC 2119, RFC 8174 — normative keyword conventions.
- RFC 8785 — JSON Canonicalization Scheme (JCS).
- RFC 2104 — HMAC, used by `transport_uniform_id` and `result_hash`. RFC 6901 — JSON Pointer (N4-39).
- JSON-RPC 2.0 — the reserved range of error codes, outside which `-31011` lies.

## 12. Appendix A — Cross-suite inheritance

| Decision | Owner spec                                                                                        | This spec's role                                                                                                      |
| -------- | ------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| D1        | `eatp/08-algorithm-identifier.md@v1.5`                                                          | Inherits via `eatp/09-tiered-audit-dispatcher.md@v1.7`; verdict anchors honour parent's algorithm and canonical form.  |
| D2a/b/c/d | `eatp/08-algorithm-identifier.md@v1.5`                                                          | Inherits via the dispatcher; verdict anchors apply the implicit-v1 **and pre-registry explicit-form** envelopes to chained parents (§9). |
| D3        | `eatp/08-algorithm-identifier.md@v1.5`                                                          | Inherits; verdict anchors carry `alg_id` as a top-level string, first by JCS lexicographic ordering, or as `event_payload.alg_id` in substrate framing (`eatp/02` B-7(b)). |
| D4       | `eatp/09-tiered-audit-dispatcher.md@v1.7`                                                         | Inherits at Complete conformance for verdict anchors; witness binding for the `safety` tier.                          |
| D5       | `eatp/11-posture-store.md@v1.5`                                                                   | Inherits; per-call effective posture across the action's dimension set.                                               |
| D7       | `pact/04-mcp-governance-enforcer.md` (this spec) and `interoperability/02-mcp-transports.md@v1.6` | Co-owns; strict reading at Conformant; FailAudited Operator Override at sub-conformance per §6.2; an unusable content-hash key is `Blocked` in every `FailureMode` (N4-21). |
| D8       | `pact/05-envelope-schema.md@v1.7`                                                                 | Inherits; runtime side of `force_install` at install time recorded in verdict anchor's `force_install_ledger_ref`.    |

## 13. Appendix B — Reference state machine

The middleware's per-call lifecycle is a state machine with the following transitions. State transitions are observable in the audit anchor chain and the observation event stream; an implementation MAY record state transitions as internal telemetry, but MUST NOT make them part of the protocol surface.

```
[CALL_RECEIVED]
   │
   ▼
[RESOLVING_ENVELOPE]  ── (resolver_unavailable) ──▶ [BLOCKED: envelope_resolver_unavailable]
   │
   ▼
[RESOLVING_ACTION]  ── (resolver_failed) ──▶ [BLOCKED: action_resolution_failed]
   │
   ▼
[CHECKING_PRINCIPAL]  ── (unresolved_principal) ──▶ [BLOCKED: unresolved_principal]
   │
   ▼
[CHECKING_ENVELOPE_LESS_SERVER]  ── (server_no_envelope, no_runtime_override) ──▶ [BLOCKED: mcp_call_without_server_envelope]
   │
   ▼
[CALLING_ENGINE]  ── (engine_unavailable, FailClosed) ──▶ [BLOCKED: engine_unavailable]
   │            ── (engine_unavailable, FailAudited, rate_limit_ok) ──▶ [AUTO_APPROVED: engine_unavailable_fail_audited]
   │            ── (engine_unavailable, FailAudited, rate_limit_exhausted) ──▶ [HELD: fail_audited_escalated_to_held] ──▶ [PAUSED]
   │            ── (engine_unavailable, FailAudited, sustained beyond the N4-28 threshold) ──▶ [HELD: fail_audited_escalated_to_held] ──▶ [PAUSED]
   │            ── (engine_unavailable, not FailClosed to Blocked, content_hash_key_unusable) ──▶ [BLOCKED: content_hash_key_unavailable]
   │
   ▼
[ENGINE_VERDICT]  ── (zone = AutoApproved) ──▶ [INVOKING_TOOL] ──▶ [POST_HOOK]
                  ── (zone = Flagged) ──▶ [INVOKING_TOOL_WITH_NOTIFY] ──▶ [POST_HOOK]
                  ── (zone = Held) ──▶ [PAUSED] ── (supervisor_approved, no re-hold; or confirmed within the envelope) ──▶ [INVOKING_TOOL] ──▶ [POST_HOOK]
                                              ── (supervisor_approved, N4-10 requires a re-hold) ──▶ [HELD: rehold-confirmation-required] ──▶ [PAUSED]
                                              ── (confirmation refused under N4-10) ──▶ verdict [BLOCKED: rehold-outside-envelope or an N4-21 code]; the hold stays [PAUSED]
                                              ── (supervisor_denied) ──▶ [BLOCKED: held_denied]
                                              ── (hold_deadline passed; refuse or degrade) ──▶ [BLOCKED: hold_expired]
                                              ── (hold_deadline passed; escalate or continue) ──▶ [PAUSED] with a new hold_deadline
                                              ── (hold_final_deadline passed) ──▶ [BLOCKED: hold_expired]
                                              ── (supervisor_modified) ──▶ [BLOCKED: held_modified]; substitute enters at [CALL_RECEIVED]
                                              ── (withdrawn) ──▶ [BLOCKED: held_withdrawn]
                  ── (zone = Blocked) ──▶ [BLOCKED: <bounding_dimension>]
                  ── (zone ≠ Blocked, content_hash_key_unusable) ──▶ [BLOCKED: content_hash_key_unavailable]
   │
   ▼
[POST_HOOK]
   │
   ▼
[OBSERVATION_EMITTED] ──▶ [DONE]
```

The state machine's transitions are normative for the lifecycle order; the state names are illustrative and implementations MAY use different internal names. An audit anchor MUST be emitted at every terminal state (`BLOCKED`, `DONE`); an implementation that elides anchors on internal-error terminal states is non-conforming per N4-22 (no silent fail-open).

## 14. Appendix C — Rationale notes

### 14.1 Why single-pass is non-negotiable

PACT's accountability commitment rests on the audit anchor being a faithful record of the boundary the call was checked against. If the middleware re-resolved the envelope between pre-hook and post-hook, the anchor would either record the pre-hook envelope (making the post-hook re-resolution invisible to audit) or the post-hook envelope (making the pre-hook check invisible). Either outcome breaks the audit story. Single-pass is the only resolution that preserves both the verdict's faithfulness and PACT's accountability.

### 14.2 Why the cache eviction policy is normative

A non-normative cache eviction policy would let two implementations diverge on observable behavior given identical input sequences. An organization deploying two such middlewares against the same envelope store would observe different verdicts at the boundaries of cache invalidation; this is precisely the kind of cross-implementation drift the suite exists to prevent. The 60-second TTL plus the invalidation events is a common ground that bounds the divergence to within the staleness window.

### 14.3 Why FailAudited is a sub-conformance, not a Conformant default

PACT's accountability claim is structurally defeated by silent fail-open. FailAudited as a Conformant default would let an attacker who induces engine unavailability auto-approve an unbounded volume of calls within the rate-limit window, with the only signal being the audit anchor stream. The strict reading of D7 makes auto-approval-during-unavailability an explicit operator opt-in with five compounding constraints; this is the most permissive reading that preserves PACT's accountability commitment under degraded engine availability. A more permissive default would either weaken accountability or be silently weakened in deployment, neither of which is acceptable for a Foundation specification.

### 14.4 Why D8 is enforced at runtime, not just install time

`pact/05-envelope-schema.md@v1.7` enforces D8 (`force_install` ⊆ ancestor envelope chain) at install time. The runtime side of D8 ensures that an envelope-less MCP server's tool calls, even if `force_install` proceeded at install, do not silently grant runtime access. The two-sided enforcement closes that gap: install-time default-deny in the envelope schema, runtime default-deny in the middleware, with a conformance test on each side that exercises the rule.
