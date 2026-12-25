# PACT-01: Accountability Grammar and Positional Addressing

**Status**: Published; v1.2 amendment (supersedes v1.1)
**Version**: 1.2
**Date**: 2026-12-24
**Supersedes**: v1.1 (2026-12-23), v1.0 (2026-12-23)
**License**: CC BY 4.0
**Editor**: Terrene Foundation Standards Working Group
**Source**: PACT Core Thesis v1.0.2 (Hong, 2026f) §4 (accountability grammar, positional addressing, cross-containment bridges), §5.5 (vacancy handling), §5.7 (EATP record mapping), §12.9 (adversarial threats)
**Owns**: N1-G-\* (grammar), N1-A-\* (addressing), N1-V-\* (occupancy and vacancy), N1-B-\* (bridges), N1-R-\* (record obligations), N1-I-\* (authority inventory). It relies on two published PACT specifications: `pact/04` for the runtime meaning of `Held` and `Blocked` and for verdict anchors (N1-V-09, N1-I-02), and `pact/05` for the classification ordinal (N1-B-08). Both cite this specification for stable identifiers, and `pact/04` also for how `BOD` acts.
**Cross-spec citation form**: `binding N1-G-02 from pact/01-accountability-grammar.md@v1.2`

---

## 0. Conventions

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** in this document are to be interpreted as described in BCP 14 [RFC 2119] [RFC 8174] when, and only when, they appear in all capitals, as shown here.

Conformance levels referenced by this spec follow `eatp/00-suite-conformance.md@v1.2` §0 and `eatp/07-conformance.md@v0.11`: **Compatible-Legacy**, **Conformant**, **Complete**.

Requirement identifiers in this document take the form `N1-<group>-<nn>`, where the groups are **G** (grammar), **A** (addressing), **V** (occupancy and vacancy), **B** (bridges), **I** (inventory), and **R** (record obligations). Identifiers are stable across versions of this spec: a withdrawn requirement's number is retired, never reassigned.

### 0.1 Terminology note — what D, T and R expand to

**D is Department, T is Team, R is Role.** These are the expansions given in the PACT Core Thesis §4.1 and they are the ones this specification uses. Any expansion of D/T/R as _"Decisions, Tasks, Responsibilities"_ is **incorrect** and MUST NOT be used in Foundation material; it names three artefacts of work rather than three kinds of organisational node, and it breaks the core constraint of §2, which is a statement about containers and persons and is meaningless over decisions and tasks.

### 0.2 Pin register and pin currency

Cross-spec citations in this document, and the version each was checked against. Required by `eatp/00-suite-conformance.md@v1.2` §3.4; checked mechanically by the Foundation. **Every pin below equals the cited spec's current version, as read from that file's header block on 2026-12-23**, so no pin is held open and no divergence row is required. A later reader who finds a pin behind its target should treat the citation as needing re-validation, not as merely needing a number bump.

| Cited spec                           | Pinned    | Header version read on 2026-12-23 | Used for                                                                                                                             |
| ------------------------------------ | --------- | --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `eatp/00-suite-conformance.md`       | `@v1.1`   | 1.1                               | Conformance levels (§0), pin-register discipline (§0.2)                                                                              |
| `eatp/02-trust-lineage-chain.md`     | `@v0.4`   | 0.4                               | Delegation Record, Audit Anchor, Genesis Record, Capability Attestation (§6)                                                         |
| `eatp/03-operations.md`              | `@v0.5`   | 0.5                               | VERIFY operation and the verification gradient zones this spec references (§3.4, §5.1)                                               |
| `eatp/07-conformance.md`             | `@v0.7`   | 0.7                               | Conformance levels (§0)                                                                                                              |
| `eatp/09-tiered-audit-dispatcher.md` | `@v1.3`   | 1.3                               | Dispatch, tiers and retention (§6)                                                                                                   |
| `eatp/11-posture-store.md`           | `@v1.3` | 1.3                             | Trust posture, referenced only as an out-of-scope boundary (§1.1)                                                                    |
| `eatp/12-trust-vault-key-binding.md` | `@v1.2`   | 1.2                               | The signed `event_payload` pattern used to carry `subtype` and `severity` (§6)                                                       |
| `pact/04-mcp-governance-enforcer.md` | `@v1.7`   | 1.7                               | Runtime enforcement of the `Held` / `Blocked` zones this spec's suspension and bridge-suspension rules resolve to (§3.4, §5.1, §5.6) |
| `pact/05-envelope-schema.md`         | `@v1.4`   | 1.4                               | Constraint-envelope schema and the §4.2 classification ordinal reconciliation this spec's bridge ceiling uses (§5)                   |

_`eatp/00-suite-conformance.md` re-pinned `@v1.0.1` → `@v1.0.2` on 2026-12-23. **Reviewed against** v1.0.2, which changes N-suite-7 (§2.6) only. **Basis:** this spec cites §0 and §3.4, which are unchanged. Suffix-only._

_Five pins moved on 2026-12-23, after publication: `eatp/03` to v0.4, `eatp/07` to v0.6, `eatp/11` to v1.2, `pact/04` to v1.6 and `pact/05` to v1.3. **Reviewed against** those versions. **Basis:** `eatp/11` v1.2 ends a raise in posture when its evidence ends; this spec cites it only as out of scope (§1.1), because posture does not decide whether a Role is occupied. `pact/04` v1.6 changes when a cached envelope is evicted and when an approved action is held again; the `Held` and `Blocked` zones, N4-30 and the final deadline of N4-35, which are used here, are unchanged. `pact/05` v1.3 applies a posture floor at execution; its §4.2 ordinals are unchanged. `eatp/03` and `eatp/07` add a pointer only. Suffix-only; this spec's version does not move._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.3` → `@v0.4` on 2026-12-23. **Reviewed against** v0.4, which fixes the signed layout of an Audit Anchor in Element 5 (B-0 to B-7) and closes its signed members to unlisted ones. **Basis:** Element 5 is **affected**, and §6 and §6.2 are the re-validation. Elements 1, 2 and 4 are unchanged. Element 2 still has no component for a stable identifier or for the other record of a bridge, so N1-R-04 and N1-B-14 still place both on the Audit Anchor._

_`eatp/09-tiered-audit-dispatcher.md` re-pinned `@v1.2` → `@v1.3` on 2026-12-23. **Reviewed against** v1.3, which adds the kept `DispatchReceipt` and the signed-tier check (§3.2), `prior_anchor_hash` on a purge (§4.3), profiles (§4.4), the Merkle construction (§5.2) and clauses 7 to 9 of N9-X-03. **Basis:** the retention and compaction of `delegation` and `safety` (§4.1) and N9-D-01 are unchanged. §7.3 now also exports `severity` as `cs6`, but the CEF severity still comes from the tier, as §6 here says. §4.4 of that spec carries `named_roles`, `resolution` and the bridge hash that N1-R-02, N1-R-04 and N1-B-14 require._

_`eatp/12-trust-vault-key-binding.md` re-pinned `@v1.1.1` → `@v1.2` on 2026-12-23. **Reviewed against** v1.2, which adds the B-9 members and three subtypes to the vault anchors (§4.5.1) and defines `principal_set_root`. **Basis:** §6 cites N12-AU-03 for anchors issued before `eatp-record-1`. The pattern it takes, `subtype` inside a signed `event_payload`, is unchanged, and v1.2 leaves earlier vault anchors as they were signed._

_`eatp/03-operations.md` re-pinned `@v0.4` → `@v0.5` on 2026-12-23. **Reviewed against** v0.5, which adds profiles for three Audit Anchors under AUDIT and has a human override cite its justification by reference. **Basis:** the VERIFY zones are unchanged._

_`eatp/11-posture-store.md` re-pinned `@v1.2` → `@v1.3` on 2026-12-23. **Reviewed against** v1.3, which gives the posture anchors a fixed layout (§6.5), makes `reason` a code (N3-T-01) and forbids new identifiers that contain `@` (N3-R-04). **Basis:** cited only as out of scope (§1.1). The layout of a posture anchor does not decide whether a Role is occupied._

_`pact/04-mcp-governance-enforcer.md` re-pinned `@v1.6` → `@v1.7` on 2026-12-23. **Reviewed against** v1.7, which adds a reason code to N4-21 (`content_hash_key_unavailable`, `Blocked` in every `FailureMode`), keyed hashes (N4-39 to N4-42), profiles (§6.3, B-8) and two tier rules (N4-8a, N4-11). **Basis:** the `Held` and `Blocked` zones, N4-34 to N4-37 and the final deadline of N4-35 are unchanged. N4-38 adds that a refused confirmation does not end a hold; the hold still ends at its final deadline, which is what this spec uses. N4-30 still requires the `agent_id` and Role address that N1-I-02 compares, and `pact_verdict` always carries both members._

_`pact/05-envelope-schema.md` re-pinned `@v1.3` → `@v1.4` on 2026-12-23. **Reviewed against** v1.4, which gives its anchors profiles (§6.6.1), records a call to a server without an envelope by its verdict anchor (N7-T-03) and records a fixed acknowledgement marker (N7-FI-03). **Basis:** the ordinals of §4.2, used by N1-B-08, are unchanged._

_`eatp/00-suite-conformance.md` re-pinned `@v1.0.2` → `@v1.1` on 2026-12-23. **Reviewed against** v1.1, which restates D1 and D7 as amended (§2.2, §2.7) and notes where `alg_id` sits in substrate framing (§2.1). **Basis:** this spec cites §0 and §3.4, which are unchanged._

_`eatp/07-conformance.md` re-pinned `@v0.6` → `@v0.7` on 2026-12-23. **Reviewed against** v0.7, which excludes an Audit Anchor already in a chain from automatic re-signing and names all nine clauses of N9-X-03. **Basis:** this spec cites it for the names of the conformance levels, which are unchanged._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.4` → `@v0.5` on 2026-12-23. **Reviewed against** v0.5, which bars an old-form anchor from a tier that has ever accepted its emitter's adoption anchor, says whose an earlier anchor is, has every adoption marker exported, and says which positions a verifier reports as `position-unproven` (B-0b). **Basis:** Elements 1, 2 and 4, and the layout that §6 and §6.2 follow, are unchanged._

_`eatp/09-tiered-audit-dispatcher.md` re-pinned `@v1.3` → `@v1.4` on 2026-12-23. **Reviewed against** v1.4, which fixes the signed form of a `DispatchReceipt` (N9-D-06), refuses a second dispatch of the same signed anchor where it carries `record_format` (N9-D-07), allows a `null` range on `tier_compacted` and `tier_purged` (§4.4), and extends N9-X-01 and N9-X-03 (keys, markers, purge receipts, head proofs, evidence lines and the end of an export). **Basis:** the retention and compaction of `delegation` and `safety` (§4.1), N9-D-01, the severity rule of §7 and the Delegation Record profiles of §4.4 are unchanged._

_`pact/04-mcp-governance-enforcer.md` re-pinned `@v1.7` → `@v1.7.1` on 2026-12-23. **Reviewed against** v1.7.1, which rewords one sentence of N4-21 and corrects one basis in its own §0.2. **Basis:** the `Held` and `Blocked` zones, N4-30, N4-35 and N4-38 are unchanged._

_`eatp/00-suite-conformance.md` re-pinned `@v1.1` → `@v1.1.1` on 2026-12-23. **Reviewed against** v1.1.1, which rewords one sentence of §2.7. **Basis:** this spec cites §0 and §3.4, which are unchanged._

_`eatp/07-conformance.md` re-pinned `@v0.7` → `@v0.8` on 2026-12-23. **Reviewed against** v0.8, which extends the Level-2 and Level-3 export bullets to match N9-X-03. **Basis:** this spec cites it for the names of the conformance levels, which are unchanged._

_`eatp/12-trust-vault-key-binding.md` re-pinned `@v1.2` → `@v1.3` on 2026-12-24. **Reviewed against** v1.3, which adds six denial subtypes (N12-AU-03), says what a denial names (§4.5.1), keeps the first refusal of each kind beside `vault_denial_summary` (N12-AU-01), and lets a bound of that summary's window be `null` (N12-AU-04). **Basis:** §6 cites N12-AU-03 for anchors issued before `eatp-record-1`. The pattern it takes, `subtype` inside a signed `event_payload`, is unchanged, and the six subtypes exist only on anchors that carry `record_format`._

_`pact/05-envelope-schema.md` re-pinned `@v1.4` → `@v1.5` on 2026-12-24. **Reviewed against** v1.5, which refuses an install whose envelopes cannot be read or are not in force (N7-V-06), gives each refusal one code (N7-V-07), and says how a refused upgrade is recorded (§6.7). **Basis:** the ordinals of §4.2, used by N1-B-08, and the envelope schema that §1 points to are unchanged._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.5` → `@v0.6` on 2026-12-24. **Reviewed against** v0.6, which lists `pact/03`, `pact/06`, `pact/07` and the new versions of `eatp/09` and `pact/04` in the table after B-0, points to the new profiles, lets type `c` commit to another value where a profile says so, and amends B-0b for compacted runs and for emitters whose anchors one dispatcher key signs. **Basis:** Elements 1, 2 and 4, and the layout that §6 and §6.2 follow, are unchanged._

_`eatp/09-tiered-audit-dispatcher.md` re-pinned `@v1.4` → `@v1.5` on 2026-12-24. **Reviewed against** v1.5, which names under `delegation` in §4.1 the access decisions that `pact/03` N3P-B-07 sends there, and excepts them from `verify`. v1.5 also fixes the compacted block (N9-R-03), says what a replaced dispatcher key still proves (N9-G-05), and extends clauses 3 to 5 of N9-X-03. **Basis:** the retention and compaction of `delegation` and `safety` (§4.1), N9-D-01, the severity rule of §7 and the Delegation Record profiles of §4.4 are unchanged._

_`pact/04-mcp-governance-enforcer.md` re-pinned `@v1.7.1` → `@v1.8` on 2026-12-24. **Reviewed against** v1.8, which adds N4-43, on the blocks that `pact/07` requires, and says that the list of N4-21 covers unavailability only. **Basis:** the `Held` and `Blocked` zones, N4-35 and N4-38 are unchanged, and so is the rule of N4-30 that an address and its stable identifier are resolved together._

_`eatp/00-suite-conformance.md` re-pinned `@v1.1.1` → `@v1.2` on 2026-12-24. **Reviewed against** v1.2, which restates N-suite-3 (§2.3) after D2a changed. **Basis:** this spec cites §0 and §3.4, which are unchanged._

_`eatp/07-conformance.md` re-pinned `@v0.8` → `@v0.9` on 2026-12-24. **Reviewed against** v0.9, which extends the Level-2 and Level-3 export bullets to match N9-X-03. **Basis:** this spec cites it for the names of the conformance levels, which are unchanged._

_`pact/05-envelope-schema.md` re-pinned `@v1.5` → `@v1.6` on 2026-12-24. **Reviewed against** v1.6, which changes what the force-install ledger answers (N7-FI-05) and ends an expired `force_install` grant even where the envelopes cannot be read (N7-FI-06, item 4). **Basis:** the ordinals of §4.2, used by N1-B-08, and the envelope schema that §1 points to are unchanged._

_`eatp/03-operations.md` re-pinned `@v0.5` → `@v0.6` on 2026-12-24. **Reviewed against** v0.6, which stops a pattern of behavior from lowering the posture of a principal known to be a person (*Posture Transition Triggers*). **Basis:** this spec cites the zones of the verification gradient, which are unchanged._

_`eatp/09-tiered-audit-dispatcher.md` re-pinned `@v1.5` → `@v1.6` on 2026-12-24. **Reviewed against** v1.6, which does not count a witness run by the Foundation as the external witness, and has a Complete dispatcher say who runs each witness (N9-G-06). **Basis:** N9-D-01, N9-D-02, the tiers of §4.1, the profiles of §4.4 and the CEF severity of §7 are unchanged. No clause here asks for a witness._

_`eatp/11-posture-store.md` re-pinned `@v1.3` → `@v1.4` on 2026-12-24. **Reviewed against** v1.4, which refuses a person's posture history to others (N3-S-09), limits evidence about a person (N3-S-10) and treats a principal as a person until it is shown to be software (N3-S-11). **Basis:** cited only as out of scope (§1.1), because posture does not decide whether a Role is occupied. N3-S-11 treats as a person anyone whom a record shows to be one, and an acceptance under N1-V-17 is such a record._

_`pact/04-mcp-governance-enforcer.md` re-pinned `@v1.8` → `@v1.9` on 2026-12-24. **Reviewed against** v1.9, which refuses a skill's action in every `FailureMode` where its forced install has expired and cannot be reconciled (N4-25), and has the cache check that expiry at every lookup (N4-19). **Basis:** the `Held` and `Blocked` zones, N4-30 and the final deadline of N4-35 are unchanged. The new refusal is about a skill's forced install, and not about a suspended Role or bridge._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.6` → `@v0.7` on 2026-12-25. **Reviewed against** v0.7, which says how an anchor's signature is made and written (B-7(i)) and what `lineage_hash` covers (B-7(j)), and closes the signed members of Genesis, Delegation, Constraint Envelope and Capability Attestation records that carry its new format marker (LR-1 to LR-7). **Basis:** the fields of Elements 1, 2 and 4 and the layout that §6 and §6.2 follow are unchanged. A marked delegation (LR-2) has no member for the stable identifier of N1-A-05 or the cross-reference of N1-B-14, so both stay on the anchor, where this spec puts them. Where a new occupant of a Role signs with a new key, LR-7 has the delegation to that Role, and the live records below it, issued again. That adds to N1-V-17 and does not conflict with it._

_`eatp/07-conformance.md` re-pinned `@v0.9` → `@v0.10` on 2026-12-25. **Reviewed against** v0.10, which names SIG-1 to SIG-5 of `eatp/08`, and B-7(j) and the format marker of `eatp/02`, at Levels 1 and 2. **Basis:** this spec cites it for the names of the conformance levels, which are unchanged._

_`eatp/09-tiered-audit-dispatcher.md` re-pinned `@v1.6` → `@v1.7` on 2026-12-25. **Reviewed against** v1.7, which applies the signature rules of `eatp/08` §3.5 to receipts and global anchors (§3.2, §5.2), lets an export carry the lineage object (N9-X-01) and adds V13. **Basis:** N9-D-01, N9-D-02, the tiers of §4.1, the profiles of §4.4 and the CEF severity of §7 are unchanged._

_`eatp/11-posture-store.md` re-pinned `@v1.4` → `@v1.5` on 2026-12-25. **Reviewed against** v1.5, which has N3-A-02 take the lineage hash of an anchor that carries `record_format` from `eatp/02` B-7(j). **Basis:** cited only as out of scope (§1.1), because posture does not decide whether a Role is occupied._

_`pact/05-envelope-schema.md` re-pinned `@v1.6` → `@v1.7` on 2026-12-25. **Reviewed against** v1.7, which has a tool that issues or compiles an envelope refuse a limit name that the schema does not define (N7-S-04), limits N7-Y-01 to extension keys, and says whom a change to an ancestor's envelope reaches (§6.6.1). **Basis:** the ordinals of §4.2, used by N1-B-08, and the envelope schema that §1 points to are unchanged. §6.6.1 there now reads N1-I-01, N1-I-03, N1-B-09 and N1-B-10 as they stand. N7-S-04 binds the tool that issues an envelope, and this spec issues none._

_`pact/04-mcp-governance-enforcer.md` re-pinned `@v1.9` → `@v1.10` on 2026-12-25. **Reviewed against** v1.10, which defines invalidation events as the list in item 2 of N4-19 and cites version 1.1 of the hook contract. **Basis:** the `Held` and `Blocked` zones, N4-30 and the final deadline of N4-35 are unchanged._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.7` → `@v0.8` on 2026-12-25. **Reviewed against** v0.8, which fixes the form in which a party proves that it holds a key (KP-1 to KP-6), has a delegator obtain that proof before it names a new key in a marked delegation (KP-5), lets `delegate_key` name the key of an agent that signs only such proofs, and says who may issue a Capability Attestation for an agent (LR-7, *Who may attest*). **Basis:** the fields of Elements 1, 2 and 4 and the layout that §6 and §6.2 follow are unchanged. N1-V-17 is **affected in substance** where a new occupant signs with a key of its own: the marked delegation that names the key needs that occupant's proof first (KP-5). That adds to N1-V-17 and does not conflict with it. §6 names the Capability Attestation, and no clause here has a party attest itself._

_`eatp/07-conformance.md` re-pinned `@v0.10` → `@v0.11` on 2026-12-25. **Reviewed against** v0.11, which has Level 1 make and check possession proofs as `eatp/02` KP-1 to KP-5 state, and has Levels 1 and 2 apply *Who may attest* of its LR-7. **Basis:** this spec cites it for the names of the conformance levels, which are unchanged._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.8` → `@v0.9` on 2026-12-25. **Reviewed against** v0.9, which lists the profile of `caller_refusals` and the new versions of `eatp/06`, `pact/04` and `interoperability/02` in the table after B-0 and under *Profiles*. **Basis:** the fields of Elements 1, 2 and 4, KP-5 and the layout that §6 and §6.2 follow are unchanged._

_`pact/04-mcp-governance-enforcer.md` re-pinned `@v1.10` → `@v1.11` on 2026-12-25. **Reviewed against** v1.11, which has the client's answers and the messages of a server on stdio evaluated (N4-3, §4.2), adds the value `input_required` of `result_status` (N4-11), has a kept result checked each time it is given (N4-14), and has an approval recorded only after the transport has answered (N4-10). **Basis:** the zones and N4-30 are unchanged. N1-V-09 stands: the escalation target still decides the held action. Where the transport cannot confirm that the call may run, the approval is not recorded and the hold stays open for the same person._

_`pact/04-mcp-governance-enforcer.md` re-pinned `@v1.11` → `@v1.12` on 2026-12-25. **Reviewed against** v1.12, which lets a deployment limit the open holds of each agent (N4-44, `hold_limit_reached`) and recommends that the person who decides is told when another call of the same agent is equal (§10.3). **Basis:** N1-V-09 and N1-B-02 are **affected in substance** where a deployment sets the limit. An action that they would hold is `Blocked` once the agent has as many open holds as the limit allows (N4-44). The limit causes that, and not the suspension alone. Nothing is approved that these clauses hold, and who decides a held action is unchanged. Without a limit nothing changes._

### 0.3 Terms used in reporting requirements

- **Governance surface**: the report or display through which a deployment shows the state of its structure to the people who govern it, `BOD` included.
- **Reporting cycle**: the finite period, declared by the deployment, at the end of which the governance surface is produced.
- **Coverage figure**: for one reporting cycle, the share of the distinct principals named on verdict anchors that held a grant in force each time they acted.
- **Node mutation**: the creation, removal or move of a D, T or R node. A change of occupant, an envelope or a bridge is not a node mutation.
- **A Role's container**: the nearest D or T that contains the Role. For a Role directly under `BOD`, it is `BOD`.

### 0.4 Amendment summary (v1.1)

A MINOR amendment, released with the Audit Anchor layout `eatp-record-1` of `eatp/02-trust-lineage-chain.md` v0.4. It
changes what an anchor carries and adds a random value to the acceptance record (N1-V-17), so an implementation built
to v1.0 must change. The rules of the grammar, of addressing and of bridges are unchanged, and so are the rules for
entering and leaving occupancy.

| Change | Gap in v1.0 | Resolution in v1.1 |
| --- | --- | --- |
| **A1** (carriage and layout) | §6 depended on an amendment to `eatp/02` that would define `subtype`, `severity` and a payload for an Audit Anchor. | `eatp/02` B-5 and B-7 define them. §6 cites them, and new §6.2 gives the profile of each subtype this specification owns, and a fixture for each. |
| **A2** (names of subtypes) | Subtypes had no reserved prefix, so another specification could use the same name. | On an anchor that carries `record_format`, each takes its `pact_` name (N1-R-01). |
| **A3** (names of people) | An anchor of an act of `BOD`, or of entry into occupancy, carried a person's name in signed bytes, from which it can never be removed. | The anchor carries a commitment to the name. The organisation holds the disclosure and can produce the name (N1-R-02, N1-V-17). The reference of a resolution is never prose (§6.2). |

**What does not change.** An anchor issued before an implementation adopts `eatp-record-1` keeps the names, members and
layout it was signed with, and is not rewritten. Vector numbers are unchanged. V6 now expects the members of A3; no
other expected result differs.

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). Citing specs requiring re-validation:
`pact/02-operating-envelope.md`, `pact/04-mcp-governance-enforcer.md` and `pact/05-envelope-schema.md`.

### 0.5 Amendment summary (v1.2)

A MINOR amendment. It changes what is reported about approvers and adds one requirement, so an implementation built to
v1.1 must change. The grammar, addressing, occupancy, the bridge rules and every Audit Anchor profile are unchanged.

| Change | Gap in v1.1 | Resolution in v1.2 |
| --- | --- | --- |
| **B1** (counts for one approver) | N1-B-12 and N1-R-07 put each approver's bridges and reviews on the governance surface every cycle. That is a standing measure of one person. | The surface carries totals, the number of approvers beyond capacity and a load state. Small groups are withheld, with the reason. Each approver sees their own load (N1-B-12, N1-R-05, N1-R-07). |
| **B2** (purpose and refusal) | No clause stated what the counts are for, or refused another use. | New N1-R-08 states the purpose. The systems refuse a list, count, ranking, series or export by person. No setting lifts the refusal, and it is tested each cycle. |
| **B3** (renewal counts) | A renewal count could be grouped by the person who acted or by the authority that designated them. | The count stays with the Role. That grouping is barred (N1-R-07). |

New vectors V24 and V25. No other expected result changes.

**What an existing deployment must do.** Take each approver's figures off the governance surface and out of any stored
report still in use. Add the totals, the number, the load state and the approver's own view. Declare capacities if none
are declared. Build the refusals into the systems that hold the surface and the records of §6, and test them. No
Audit Anchor is rewritten.

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). Citing specs requiring re-validation:
`eatp/02-trust-lineage-chain.md`, `eatp/09-tiered-audit-dispatcher.md`, `pact/02-operating-envelope.md`,
`pact/03-knowledge-clearance.md`, `pact/04-mcp-governance-enforcer.md`, `pact/05-envelope-schema.md`,
`pact/06-governance-telemetry.md` and `pact/07-limits-schedule-binding.md`.

---

## 1. Scope

The PACT Core Thesis §4 describes an accountability grammar in prose and BNF, and §5.5 describes vacancy handling in three numbered rules. Neither is a normative specification: the BNF does not say what an implementation must reject, the addressing section does not define equality or containment over addresses, the vacancy rules do not define who designates when the designating role is itself vacant, and the bridge rules do not say which ancestor approves when the lowest common ancestor is itself a party. This specification supplies the normative statement.

This specification defines:

1. the three node kinds **D** (Department), **T** (Team) and **R** (Role), and what each is for (§2.1);
2. the **core constraint** — a containment node is immediately followed by exactly one head Role before further structure attaches — as a write-time validation rule with a normative grammar (§2.2–§2.4);
3. **occupancy**: the four states a Role node may be in, what a Role in each state may and may not do, and the complete vacancy lifecycle — designation authority, the acting-occupant deadline, the envelope that governs the subtree during the window, and the suspension that follows deadline expiry (§3);
4. **positional addressing**: the address form, uniqueness, ordinal allocation, segment-boundary containment, the stable node identifier that survives reorganisation, and the record obligations that make an address safe to cite in an audit trail (§4);
5. **cross-containment bridges**: the authorisation rule that answers the collusion threat of thesis §12.9(3) — bilateral agreement is required but not sufficient; a bridge requires approval from a qualifying common ancestor or a designated compliance role, and its scope is capped by that approver's own effective envelope — together with non-transitivity, expiry, and revocation (§5);
6. the **EATP records** a conforming implementation emits for each structural mutation (§6);
7. the **authority inventory**: who holds authority at a given instant, and its check against who acted (§6.1).

### 1.1 Out of scope

- **The constraint dimensions and their intersection semantics.** Financial, Operational, Temporal, Data Access and Communication, and the per-dimension intersection that computes an Effective Envelope, are the envelope specification's concern (thesis §5.2–§5.3; schema at `pact/05-envelope-schema.md@v1.7`). This spec cites the Effective Envelope as an input and never computes it.
- **The knowledge clearance framework.** The five classification levels C0–C4 and posture-gated effective clearance (thesis §6) are specified elsewhere. This spec uses the classification ordinal only as a bridge scope ceiling (§5.4) and defers the ordinal-to-wire reconciliation entirely to `pact/05-envelope-schema.md@v1.7` §4.2.
- **The verification gradient thresholds.** Which action lands in `auto-approved` / `flagged` / `held` / `blocked` is per-supervisor configuration (thesis §5.6). This spec names the zones it resolves suspensions and rejections into, and pins their runtime meaning to `pact/04-mcp-governance-enforcer.md@v1.12`; it does not set thresholds.
- **Trust postures and posture advancement** (`eatp/11-posture-store.md@v1.5`). Posture gates what an occupant's agent may exercise; it does not change whether a Role is occupied, which is the only occupancy question this spec answers.
- **Emergency bypass** (thesis §9). Bypass temporarily widens an envelope; it does not alter structure, occupancy, or addressing.
- **Identity, HR and personnel systems.** This spec requires that an occupant be a **named natural person** and that the binding be resolvable; how a person is identified, authenticated, on-boarded or off-boarded is a deployment concern.
- **Organisational semantics.** What a Department _means_, how many to create, and how to shape a hierarchy are design questions this spec is deliberately silent on. It constrains the form, not the choice.
- **Cryptographic construction of EATP records.** §6 states which record types a structural mutation emits; how those records are signed, canonicalised and chained is EATP's.

---

## 2. The accountability grammar

### 2.1 Three node kinds

**N1-G-01.** An implementation MUST model organisational structure using exactly three node kinds, and MUST NOT introduce a fourth kind into the containment tree.

| Kind  | Name       | Nature                      | What it is for                                                                                                                                                                  |
| ----- | ---------- | --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **D** | Department | Persistent containment node | A durable knowledge and decision container. The Finance Department exists independently of who leads it; organisational memory accumulates against the D, not against its head. |
| **T** | Team       | Fluid containment node      | A project team, task force or working group. Structurally identical to a D; differs in expected lifetime and in that it is normally purpose-built and dissolved.                |
| **R** | Role       | Accountability anchor       | A **person position**. The position persists when vacant; the occupant changes. Every accountable act in a PACT organisation resolves to an R.                                  |

**N1-G-02.** D and T are **containment nodes**. R is not. A containment node MUST NOT execute, hold an envelope, grant an envelope, approve, or be party to a bridge. `BOD` is the one exception, within the limits of N1-G-07a. Containers scope decisions; they do not make them.

> **Why D and T are structurally identical.** Nothing in this grammar treats a D differently from a T; the distinction is semantic and exists so that a reader — and a governance dashboard — can tell a durable container from a disposable one. Making the distinction structural would have required a rule about which may contain which, and every such rule the thesis's source material suggests (a T inside a D, but not a D inside a T) is defeated by a real organisation somewhere. Keeping them identical means the grammar never has to be relaxed for an unusual but legitimate structure.

### 2.2 The core constraint

**N1-G-03.** A containment node MUST be immediately followed by exactly one Role node, its **head role**, before any further structure attaches to it. The head role is the first child of the container and is the accountable person position for everything the container contains.

Valid: `D-R`, `D-R-R`, `D-R-D-R`, `D-R-T-R`.
Invalid: `D-D`, `D-T`, `T-T`, a container with no children, a container whose first child is a container.

**N1-G-04.** "Exactly one" constrains the **head** position only. A container's body MAY contain further Role nodes; those are **body roles**, subordinate to the head role of their container. A structure MUST NOT be rejected for containing more than one Role under a container — `D-R-R` is valid, and the thesis lists it so.

> **Why the head role is mandatory.** This encodes Fama and Jensen's (1983) requirement that decision management have a named decision controller, and Lawrence and Lorsch's (1967) pairing of differentiation with integration: every act of creating a container is simultaneously an act of naming who answers for it. The constraint is what makes the accountability chain traversable — reading an address left to right yields a sequence of named positions, with no gap where a container answers for itself.

### 2.3 Normative grammar

**N1-G-05.** The following grammar is normative. An implementation MUST accept every structure it derives and MUST reject every structure it does not.

```
organization  ::= BOD body
unit          ::= container head body
container     ::= "D" | "T"
head          ::= R                     /* mandatory, exactly one, first */
body          ::= ( R | unit )*
R             ::= role-node
```

`BOD` denotes the Board of Directors or equivalent apex governance body. It is the root of the structure and of the address space.

**N1-G-06.** `BOD`'s children are a `body`, so a Role such as a Company Secretary, or a Chief Internal Auditor with a direct board line, may report to the board without a container that exists only to satisfy the grammar. A root Role is a body role of `BOD`, subordinate to `BOD` itself. This is the thesis §4.2 grammar as corrected in v1.0.2.

**N1-G-07 (the BOD exemption, and its consequence).** `BOD` is a containment node that is **exempt from N1-G-03**: it has no head role. This is not an oversight to be closed later. An apex governance body is a **collective** whose accountability is constituted by company law and by the organisation's constitution, not by this grammar; requiring PACT to name a single natural person above the board would misstate where board accountability sits. The consequence is stated plainly in §7: the accountability chain of a PACT organisation terminates at a collective body, not at a person.

**N1-G-07a (how `BOD` acts).** Where this specification makes `BOD` a designation authority (N1-V-06), an escalation target (N1-V-10), a resolver of held actions (N1-V-09), an approver (N1-B-06) or the authority for a node mutation (N1-G-14), `BOD` MUST act by a **recorded resolution** of the governance body. The record MUST carry the resolution's reference, its date and the name of the person who recorded it. That person records the decision and MUST NOT be reported as having made it. For N1-V-15 and N1-B-10, `BOD`'s Effective Envelope is the organisation's Root Envelope. `BOD` MUST NOT execute an action or be party to a bridge.

> **Why a resolution and not a named role.** A board decides collectively. Naming one member as the decider would record something that did not happen, and requiring a board-reporting Role would oblige every organisation to appoint one.

**N1-G-08 (how the grammar reads as a tree).** A container's **head role is the parent of that container's body**. The container's only child is its head role; every body item — whether a Role or a nested unit — is a child of the head role, not of the container. This is what produces the interleaved address form of §4.1: the second `D1` in `D1-R1-D1-R1` is a child of the first `R1`, which is why an address never contains two adjacent container segments. An implementation whose tree hangs the body off the container rather than off the head role produces addresses of the form `D1-D1` and is non-conformant.

**N1-G-09.** The containment structure MUST be a **tree**: every node other than `BOD` has exactly one parent, and no node is its own ancestor. An implementation MUST reject a mutation that would give a node a second parent or create a cycle. Bridges (§5) are the only lateral relation this specification defines, and a bridge is **not** a containment edge: it never appears in an address, never changes a node's parent, and never participates in prefix-containment queries.

**N1-G-10.** Structural validation MUST occur at **write time**. An implementation MUST reject an invalid mutation at the point of the mutation and MUST NOT persist an invalid structure for later detection. A structure that is invalid at rest has no defined behaviour under this specification.

> **Why write-time.** A runtime check can be bypassed by any code path that forgets it; a write-time check cannot, because there is only one path into the store. It also means the structural invariants are the one part of PACT that is genuinely resistant to adversarial pressure — the thesis §12.9 threats all target the configuration layer, which is checked at write time only for tightening, not for substance.

### 2.4 Node creation and removal

**N1-G-11.** When a containment node is created without an explicit head role, the implementation MUST auto-create a head Role node in state `vacant-within-deadline` (§3.2). It MUST NOT create the container without a head, and MUST NOT defer head creation.

**N1-G-12.** A containment node MUST NOT be removed while its body is non-empty. An implementation MUST reject the removal with `container-not-empty`. Removing a container removes its head role as part of the same atomic mutation. A head role MUST NOT be removed or replaced independently of its container; an attempt MUST be rejected with `head-role-missing`.

**N1-G-13.** A body Role has no children: N1-G-05 derives none. A mutation that would attach a node to a body Role MUST be rejected with `body-role-has-child`. A body Role MAY be removed. A person who is to have positions beneath them heads a container.

**N1-G-14 (who may change the structure).** A node mutation MUST be authorised by an executing Role that is, or is an ancestor of, every parent affected, or by `BOD`. The parents affected are the node that gains a child and the node that loses one. The head role created under N1-G-11 is part of the mutation that creates its container and needs no separate authority. A node inside the subtree of a `vacant-suspended` Role MUST NOT be moved until the suspension is released. A mutation that fails either test MUST be rejected with `mutation-not-authorised`. Every node creation, removal and move, and every rejection, is recorded under N1-R-01; the record MUST carry the address and stable identifier of the authorising Role, or of the Role that attempted a rejected mutation, or the resolution fields of N1-G-07a where `BOD` acted.

> **Why reach sets the authority.** A supervisor may shape the structure beneath them. A move between two branches affects both, so it needs a position above both. A suspended subtree cannot be moved because a move would otherwise be a way to lift the suspension with nobody appointed.

---

## 3. Occupancy and vacancy

This section is the one the thesis leaves most open, and the one where an imprecise reading has already produced a false claim about PACT (§7.1).

### 3.1 Occupancy states

**N1-V-01.** Every Role node MUST carry exactly one occupancy state:

| State                    | Meaning                                                                                                                                                                                                                                                   |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `occupied`               | A named natural person is the substantive occupant of this position **and has recorded acceptance of it** (N1-V-17).                                                                                                                                      |
| `acting`                 | The position has no substantive occupant, and a named natural person who is the substantive occupant of **another** Role has been designated to act in it, under an unexpired designation (§3.5) **whose acceptance that person has recorded** (N1-V-17). |
| `vacant-within-deadline` | No substantive occupant, no acting designation, and the designation deadline (§3.3) has not expired.                                                                                                                                                      |
| `vacant-suspended`       | No substantive occupant, no acting designation, and the designation deadline has expired.                                                                                                                                                                 |

**N1-V-02.** A Role in state `occupied` or `acting` is an **executing role**. A Role in state `vacant-within-deadline` or `vacant-suspended` is a **vacant role**. Wherever this specification or a citing specification requires "a person", the requirement is satisfied by an executing role and by nothing else. An executing role is therefore one whose occupant has **accepted** the position under N1-V-17: a person assigned to a Role and not yet accepted does not satisfy a requirement for "a person", and the Role they were assigned to remains vacant.

**N1-V-03.** A vacant role satisfies the structural constraint of N1-G-03 — the structure is valid — but MUST NOT: execute an action; be the actor of an EATP Delegation Record; define, modify or widen a Role Envelope; issue a Task Envelope; approve an action held by the verification gradient; approve a bridge (§5.3); grant clearance; or be an endpoint of a bridge. An attempt MUST be rejected with `role-not-executing`, except that naming a vacant role as a bridge endpoint MUST be rejected with `bridge-endpoint-not-executing` (N1-B-02).

> **Why the structure stays valid.** Invalidating the structure on vacancy would mean an ordinary resignation makes the organisation unrepresentable, and every downstream query — including the ones a governance team needs precisely at that moment — would fail. Vacancy is a **governance** degradation, not a **structural** one, and this specification keeps the two apart: the tree remains well-formed and traversable; what changes is that a position in it can no longer act.

### 3.2 Entering vacancy

**N1-V-04.** A Role enters `vacant-within-deadline` when its substantive occupant is removed, when an acting designation expires without renewal or ends early (N1-V-13), or on auto-creation under N1-G-11. The implementation MUST record a **vacancy timestamp** at that moment and MUST emit an Audit Anchor (§6).

**N1-V-05.** On entering vacancy the vacant role's outgoing Role Envelopes are **frozen**: they remain in force for its direct reports until their own expiry, and MUST NOT be created, widened, narrowed or otherwise modified until the role returns to an executing state. No Task Envelope may be issued from a vacant role.

> **Why the freeze is the operative rule, not the min().** The thesis §5.5 rule 2 says direct reports operate under the more restrictive of their own Role Envelope or the parent's envelope for the vacant role. Read literally, that restates what monotonic composition already produces: the Effective Envelope is the intersection of every ancestor envelope, and the vacant role's envelope is one of them, so the min() holds whether or not anyone is in the chair. What is genuinely new during vacancy is the **freeze** — that nobody may narrow the envelope in response to changing conditions, and nobody may issue the task-scoped narrowing that would normally accompany a new piece of work. That is the actual governance loss, and it is what N1-V-05 states. The min() is retained above as a restatement so the two documents do not appear to disagree.

### 3.3 The designation deadline

**N1-V-06.** The **designation authority** for a vacant role is its **nearest ancestor Role** in the containment tree — for a body role, the head role it hangs from; for a head role, the head role of the container one level up (N1-G-08). If that Role is not executing, or is itself in suspension (N1-V-08), the authority escalates to the nearest ancestor Role that **is** executing and is not in suspension. If no such ancestor Role exists up to the root, the designation authority is `BOD`, which is the terminal escalation target and has no further escalation above it.

**N1-V-07.** The designation authority MUST designate an acting occupant within the **designation deadline**, measured from the vacancy timestamp. The deadline is configurable per organisation; its default is **24 hours**. A deployment MUST configure a finite deadline and MUST NOT configure an unbounded or absent one; an unbounded deadline MUST be rejected at configuration time with `designation-deadline-unbounded`.

> **Why the deadline must be finite.** The whole force of §3.4's suspension is that it eventually fires. A deployment that could set the deadline to infinity would keep every downstream agent running indefinitely under an envelope granted by an empty chair, while the dashboard showed a valid structure. Refusing an unbounded deadline at configuration time is the only place this can be caught, because after that point the state is indistinguishable from a deadline that simply has not expired yet.

### 3.4 Deadline expiry and downstream suspension

**N1-V-08.** When the designation deadline expires with no acting designation, the vacant role MUST transition to `vacant-suspended`, and every Role in its containment subtree — every descendant, at every depth — MUST enter **suspension**.

**N1-V-09.** Under suspension, every action originated by or on behalf of a suspended Role MUST resolve to the `Held` zone, with reason `vacancy-deadline-expired`. An action that would be `Blocked` without the suspension stays `Blocked`; suspension MUST NOT turn a refused action into one a reviewer can approve. Suspension alone MUST NOT resolve to `Blocked`. During suspension, authority to resolve a held action passes to the current escalation target of N1-V-10 and N1-V-10a, and to no other Role, except as N1-V-16 provides. While a Role is `vacant-within-deadline`, held actions it would decide pass to its designation authority (N1-V-06). A tightening write to an envelope, made by an executing Role in suspension, is not held. The runtime meaning of `Held` and `Blocked` is `pact/04-mcp-governance-enforcer.md@v1.12`'s, including the final deadline of its N4-35, after which an undecided action is refused.

> **Why Held and not Blocked.** `Blocked` is a terminal denial that the gradient does not surface for human resolution; `Held` surfaces the action to a person and waits. A vacancy is exactly the case where a human needs to see the queue — the accumulated holds _are_ the evidence that the governance gap is costing something, which is what makes the 24-hour rule enforceable rather than decorative. Blocking would discard that evidence and would also make the vacancy silently destructive of in-flight work. The thesis §5.5 rule 3 says "all actions held"; this requirement states it in the gradient's own vocabulary and forbids the substitution. A long vacancy still ends in refusals, because a held action has a final deadline; the refusals stay on the record as evidence of what the vacancy cost, and the work must be requested again.
>
> **Why the held actions go to the escalation target.** A hold that nobody can decide is a refusal under another name. The thesis §5.5 rule 3 pairs the hold with escalation to the next occupied ancestor, and that ancestor is the position now answering for the subtree.

**N1-V-10.** On transition to `vacant-suspended`, the implementation MUST escalate to the nearest ancestor Role that is executing and not in suspension, or to `BOD` if none exists, and MUST emit an Audit Anchor recording the vacant role's address and stable identifier, the vacancy timestamp, the deadline that expired, the escalation target, and the count of Roles entering suspension.

**N1-V-10a (the escalation carries its own deadline).** The escalation of N1-V-10 MUST carry a **finite resolution deadline**. The deployment declares the value; this specification does not fix one. An absent or unbounded value MUST be rejected at configuration time with `escalation-deadline-unbounded`. When the deadline expires and the vacant role is still not executing, the implementation MUST escalate to the next ancestor Role that is executing and not in suspension, or to `BOD` if none exists, with a new deadline, and MUST emit a further Audit Anchor. `BOD` is terminal per N1-V-06. The target MUST be recomputed at once, and the change anchored as `vacancy_escalated`, when the target stops executing, enters suspension, or ceases to be an ancestor of the vacant Role. The new target is the nearest qualifying ancestor above the last target, or, where the last target is no longer an ancestor, the one N1-V-10 selects; it carries a new deadline. Where several ancestors of an action's Role are `vacant-suspended`, the target for that action is that of the vacancy nearest the root. In each reporting cycle the implementation MUST report on the governance surface the set of vacancies resting at `BOD` and the elapsed time of each; an empty set is reported as empty.

> **Why the escalation needs a clock.** Without one, a vacancy whose escalation nobody answers rests indefinitely with every action beneath it held and then refused. Nothing unsafe is permitted, but nothing forces a decision either. The value is left to the deployment because this specification has no evidence for a particular number.

**N1-V-11.** Suspension is **released** when the vacant role returns to an executing state, whether by an accepted acting designation or by an accepted substantive occupancy (N1-V-17). A designation or an assignment that has not been accepted does not release suspension. On release, the held actions that have not reached their final deadline MUST return to the Role that would have resolved them had there been no suspension; they MUST NOT be auto-approved by the release itself.

**N1-V-12.** Where a vacant role's subtree contains a further vacant role, suspension is not additive: a Role is suspended if **any** ancestor is `vacant-suspended`, and release requires that **no** ancestor remains `vacant-suspended`.

### 3.5 Acting occupancy

The thesis states that an acting occupant must be designated but does not say what an acting designation is bounded by. These requirements settle it.

**N1-V-13.** An acting designation MUST name a natural person who is the substantive occupant of another Role in the same organisation. It MUST NOT name a person who occupies no Role, and MUST NOT name a person whose own Role is not executing. A designation that breaks this rule MUST be rejected with `acting-designee-ineligible`. The designation ends early if the designation authority withdraws it, if the designee resigns it, or if the designee ceases to be the substantive occupant of another executing Role. When it ends early the Role MUST re-enter `vacant-within-deadline` at that moment, with a fresh vacancy timestamp; any later designation counts as a renewal under N1-V-14.

**N1-V-14.** An acting designation MUST carry an **expiry**. A deployment MUST configure a finite maximum acting term; the RECOMMENDED default is **90 days**. A designation without an expiry, or with an expiry beyond the configured maximum, MUST be rejected with `acting-term-unbounded`. A designation MAY be renewed by the designation authority; each renewal MUST emit an Audit Anchor and MUST carry a fresh acceptance record (N1-V-17). On expiry without renewal the Role re-enters `vacant-within-deadline` with a fresh vacancy timestamp.

Every designation after the first within one run of vacancy and acting occupancy counts as a renewal, whether or not the earlier one had lapsed and whoever is designated. Each renewal MUST increment a **renewal count** carried on the Role. The count is cumulative over the current run of acting occupancy and is reset only when the Role returns to substantive occupancy under N1-V-17 — not by a change of acting occupant, and not by a lapse and re-designation inside the same vacancy. It is reported on the governance surface under N1-R-07.

A deployment MUST configure a finite **renewal limit**. A renewal that would carry the renewal count above it MUST be rejected with `acting-renewal-limit-exceeded`, and no further designation is possible until the Role returns to substantive occupancy. If the Role was `acting` when the renewal was refused, it re-enters `vacant-within-deadline` with a fresh vacancy timestamp when the current term expires. A refusal against a Role that is already vacant changes neither its state nor its timestamp, so a refused designation cannot lift a suspension or restart the deadline. This specification states **no default renewal limit and does not invent one**; the value is the deployment's. What N1-R-05 reports is the **composed maximum acting tenure** the two configured values permit together — maximum acting term × (renewal limit + 1) — expressed as a multiple of this specification's RECOMMENDED 90-day term, because that is the figure a director can price and neither configured value alone is.

> **Why renewals are counted and limited.** An acting designation is a temporary departure from normal occupancy. An expiry bounds one term; it does not show that a post has been filled temporarily for the fourth year running. An Audit Anchor per renewal records each event but gives nobody a figure to read, so the count is carried on the Role and reported. The limit exists so that the count has something to reach.

**N1-V-15.** An acting designation MUST NOT grant authority wider than the designating authority's own Effective Envelope on any dimension. An attempt MUST be rejected with `acting-grant-exceeds-designator`.

**N1-V-16.** An acting occupant exercises the **acted-in Role's** envelope when acting in that Role, and their **own** Role's envelope when acting in their own. A single action MUST be attributed to exactly one of the two Roles, MUST be recorded against that Role's address, and MUST be evaluated against that Role's Effective Envelope alone. An implementation MUST NOT compute an action's authority from the union of the two. A person MUST NOT, in one Role, decide a held action of, or set an envelope for, another Role they occupy or act in. The act passes to the nearest ancestor Role that is executing, not in suspension and held by a different person, or to `BOD`. An attempt MUST be rejected with `self-decision`.

> **Why the two envelopes must not merge.** A person holding two positions at once is the same shape of problem as the bridge collusion of §5: a capability that no single accountable position was granted, assembled from two that were. Requiring every action to declare which position it is taken in keeps the audit trail answerable to the question "under whose authority?" and keeps the acting arrangement from silently becoming a promotion. It is also the reason N1-V-13 requires the acting person to hold a Role of their own — an acting occupant with no substantive position would have nothing to fall back to and no independent accountability.

### 3.6 Entering occupancy

This subsection specifies how a person takes up a position, whether as substantive occupant or as acting occupant.

**N1-V-17 (occupancy begins at acceptance, not at assignment).** A Role MUST NOT enter `occupied` on the assignment of a substantive occupant alone, and MUST NOT enter `acting` on a designation alone. Entry into either state REQUIRES an **acceptance record**: an act by the named natural person, attributable to that person, accepting the position and the accountability it carries, bearing a timestamp together with the Role's stable identifier and its positional address as at that moment (N1-A-05). Until an acceptance record exists the Role remains in the state it was already in — for a newly vacated or auto-created Role, `vacant-within-deadline`, with its vacancy timestamp and designation deadline (§3.3) running unchanged, and with the suspension of §3.4 following on expiry as it otherwise would. An attempt to record a Role as `occupied` or `acting` with no acceptance record MUST be rejected with `occupancy-not-accepted`.

Acceptance is **per position**. A person who is the substantive occupant of one Role and is designated to act in another MUST record a separate acceptance for the designation; the acceptance of their substantive position does not carry across, for the same reason N1-V-16 forbids the two envelopes to merge. A **renewal** under N1-V-14 is a fresh designation for this purpose and REQUIRES a fresh acceptance record.

Acceptance is recorded, never inferred. An implementation MUST NOT synthesise an acceptance record from an assignment, from a personnel-system event, from the person's first action in the Role, or from the elapse of time.

An anchor that records entry into either state carries the hash of the acceptance record, its timestamp and a commitment to the name of the person who accepted. The organisation MUST hold the record and the disclosure for as long as the anchor is kept. The acceptance record MUST contain a random value of at least 128 bits, generated for that record. That value MUST NOT appear on any anchor and is released only with the record.

> **Why acceptance, and what this deliberately does not specify.** A position filled on paper and never taken up is indistinguishable, in an assignment-only model, from one someone has actually accepted — and the accountability chain reads as complete in both cases. A diagram of who reports to whom can be drawn without anyone agreeing to anything; a structure that holds people to account cannot. The machine layer can carry that distinction, because acceptance is an event with a date and an actor. What this specification requires is that the event exist, be attributable to the named person, and be recorded. **How** that person is identified, authenticated, on-boarded or off-boarded remains a deployment concern and is out of scope (§1.1); this clause does not name an identity system, a wording, or a mechanism, and an implementation satisfies it with whatever attributable act its deployment already supports. The effect is confined to one thing: a seat filled on paper and not accepted is now treated as what it is — still empty — and the clock that was already running keeps running.

---

## 4. Positional addressing

### 4.1 Address form

**N1-A-01.** Every node MUST have a **positional address** that encodes its containment path from the root. An address is a sequence of segments joined by `-`:

```abnf
address   = segment *( "-" segment )
segment   = kind ordinal
kind      = %x44 / %x54 / %x52          ; "D" / "T" / "R", uppercase only
ordinal   = NZDIGIT *DIGIT
NZDIGIT   = %x31-39
DIGIT     = %x30-39
```

The kind letters are **uppercase only**; a lowercase kind letter is not an address, and an implementation MUST reject it with `address-malformed` rather than normalise it. An ordinal has no leading zero: `R01` is not an address. `BOD` contributes **no segment** — the address space is rooted at `BOD`, and `BOD` itself is addressed by the empty address, which the ABNF does not derive and which denotes `BOD` only.

The ABNF fixes the characters of an address, not its order. An address MUST also correspond to a path derivable from N1-G-05 read as the tree of N1-G-08: a container segment is followed only by its head, `R1`; no container segment follows another; and nothing follows a body Role. A string that fails either test, such as `D1-D1` or `D1-R2`, MUST be rejected with `address-malformed`.

Illustrating over the thesis §4.3 example:

```
D1-R1                          CEO Office / CEO
D1-R1-D1-R1                    CFO Office / CFO
D1-R1-D1-R1-D1-R1              Treasury / Head of Treasury
D1-R1-D1-R1-D1-R1-T1-R1        Cash Management team / Cash Manager
D1-R1-D1-R1-D1-R1-T1-R1-R2     Treasury Analyst (body role under the Cash Manager)
```

Note that a containment node has an address of its own: `D1-R1-D1` is the CFO Office, and `D1-R1-D1-R1` is the CFO.

### 4.2 Ordinal allocation and uniqueness

**N1-A-02.** An ordinal is unique among the **same-kind siblings under the same parent**. For Roles, a container's head and its body Roles share one sequence, in which the head is `R1`; the first body Role is therefore `R2`, as in the thesis §4.3 example. `BOD` has no head role, so the Roles directly under it number from `R1`. The full address is therefore globally unique, and two distinct nodes MUST NOT share an address at any moment. The repeated `D1` in `D1-R1-D1-R1` denotes two different nodes; ordinals are local, addresses are global.

**N1-A-03.** An ordinal MUST NOT be reused. When a node is removed, its ordinal is retired for the lifetime of its parent, and the next node of that kind under that parent takes the next unused ordinal. A move (N1-A-06) retires the ordinal the node leaves, on the same terms, and gives the node the next unused ordinal under its new parent, even where that parent once held it. An implementation MUST NOT compact ordinals after a removal or a move.

> **Why ordinals are never reused.** An audit trail cites addresses. If `D1-R1-T2` can be removed and a different team can later be created as `D1-R1-T2`, then a historical Audit Anchor citing that address resolves to the wrong node, and does so silently — the address is well-formed and the node exists. Retiring the ordinal makes the stale citation resolve to nothing, which is a detectable failure rather than a wrong answer. The cost is gaps in the ordinal sequence, which is a cosmetic complaint about a display, not a governance one.

### 4.3 Containment is a segment-boundary prefix relation

**N1-A-04.** Node **A contains** node **B** if and only if `address(A)` is a proper prefix of `address(B)` **at a segment boundary** — that is, `address(B)` begins with `address(A)` followed immediately by `-`. `BOD`, whose address is empty, contains every other node. An implementation MUST NOT implement containment as a raw string-prefix test.

```
D1        contains  D1-R1          ✔  ("D1" + "-")
D1        contains  D1-R1-T2-R1    ✔
D1        contains  D12-R1         ✘  raw string prefix matches; segment boundary does not
D1-R1     contains  D1-R1          ✘  containment is proper; a node does not contain itself
```

> **Why this needs a requirement of its own.** `startswith(a, b)` is the obvious implementation and it is wrong the moment an organisation has ten or more sibling containers, at which point `D1` begins matching `D10`, `D11`, `D12`. The failure is a silent over-grant: a prefix-containment query used to scope a knowledge search or an information barrier would return nodes from an unrelated container. It is the single most likely implementation defect in this specification, so it carries a requirement and a conformance vector (V7) rather than a note.

### 4.4 Stable identifiers and reorganisation

**N1-A-05.** Every node MUST carry a **stable identifier** that is independent of its position — assigned at creation, never changed, never reused, and unaffected by any reorganisation. Every EATP record and every governance artefact that names a node MUST carry **both** the stable identifier and the positional address as at the time of the record. A record that carries only the address is non-conformant.

Where the identifiers travel depends on the record:

- **Audit Anchor**: both identifiers are members of its signed `event_payload` (§6).
- **Genesis Record and Delegation Record**: `eatp/02-trust-lineage-chain.md@v0.9` defines no component for either identifier. The Audit Anchor that N1-R-04 requires for the record carries both identifiers for every node the record names, beside the record's hash. The record and its anchor are read together, and the obligation of this clause is met by the pair.

**N1-A-06.** A **reorganisation** — moving a node to a different parent, or any mutation that changes an existing node's address — MUST recompute the addresses of the moved node and of its entire subtree, MUST preserve every stable identifier unchanged, and MUST emit an Audit Anchor recording, for each affected node, its stable identifier, its prior address and its new address. A reorganisation MUST be atomic: either every affected address is recomputed or none is. A move is a node mutation and needs the authority of N1-G-14. Every bridge with an endpoint or a qualifying approver in the moved subtree MUST be suspended under N1-B-02 as part of the same mutation.

**N1-A-07.** An address MUST be resolved to a stable identifier at the moment a governance decision is taken, and the resolved pair MUST be recorded in the resulting record. A verifier MUST resolve historical records by stable identifier, and MUST treat a recorded address as a point-in-time fact about where the node was, not as a live pointer.

> **Why positional addressing needs a stable identifier underneath it.** Positional addresses are what make the accountability chain readable — you can see the delegation path in the string — and that readability is the whole point of §4. But the same property means the address is a function of the tree's shape, so a reorganisation rewrites the addresses of everything it touches. Without N1-A-05 every audit record written before a reorganisation would point at the wrong node afterwards, and PACT would have built an audit trail that a routine restructuring invalidates. Carrying both identifiers costs one field and makes the trail survive.
>
> This also bounds — it does not close — the TOCTOU window the thesis §12.9(5) names: recording the resolved pair at decision time means a post-hoc comparison can _detect_ that the structure moved between decision and execution. It does not prevent the window. §7 says so.

---

## 5. Cross-containment bridges

### 5.1 What a bridge is

**N1-B-01.** A **bridge** is a scoped, audited, bilateral coordination channel between exactly two Role nodes in **different** containment nodes. A bridge MUST NOT connect containers; both endpoints MUST be Roles, so that the crossing is traceable to a named person on each side. A bridge MUST NOT connect a Role to itself, and MUST NOT be created between two Roles in the same container — within a container, containment already permits the interaction. A bridge that breaks any of these rules MUST be rejected with `bridge-endpoint-invalid`.

**N1-B-02.** Both endpoint Roles MUST be **executing** (§3.1) at the moment of creation. An attempt to create a bridge with a vacant endpoint MUST be rejected with `bridge-endpoint-not-executing`. If an endpoint later ceases to be executing, the bridge MUST be **suspended** — traffic across it resolves to `Held` — until the endpoint is executing again. A crossing held because its bridge is suspended MAY be declined but MUST NOT be approved while the suspension lasts. **The same rule binds the qualifying approver, for the life of the bridge and not only at approval.** If the qualifying approver recorded under N1-B-05 later ceases to be executing (§3.1), or its Role is removed (N1-G-13), the bridge MUST be suspended on the same terms — traffic across it resolves to `Held` — with effect from the vacancy or removal itself, and MUST NOT remain in force pending the next review interval (N1-B-12) or the bridge's expiry. A bridge suspended on this ground MUST NOT resume on the strength of the original approval: it resumes only when a qualifying approver re-approves it under N1-B-05 and N1-B-06, with its scope re-tested against that approver's own Effective Envelope under N1-B-10. This applies to ad-hoc and standing bridges alike.

The bridge MUST be suspended on those same terms, and resumes only on re-approval, in two further cases: where a move places an endpoint or the qualifying approver in a moved subtree (N1-A-06), and where the person occupying or acting in the approving Role comes to occupy or act in an endpoint Role. Re-approval after a move is tested against the structure as it then stands, N1-B-01 included.

> **Why the approver is tracked for the life of the bridge.** The bridge is bounded by the approver's authority (N1-B-10). If that position empties, moves, or passes to one of the parties, the ceiling is held by nobody independent. An endpoint is different: the approval still stands while an endpoint is vacant, so the bridge resumes when the endpoint is filled.

**N1-B-03.** A bridge does not override a containment boundary; it creates a **scoped exception** to one. It never changes either node's parent and never appears in an address (N1-G-09).

### 5.2 Bilateral agreement is required but not sufficient

**N1-B-04.** Creating a bridge REQUIRES the agreement of both endpoint Roles. Bilateral agreement is **necessary and not sufficient**: a bridge created on bilateral agreement alone MUST be rejected with `bridge-approval-missing`. A bridge submitted without the recorded agreement of both endpoint Roles MUST be rejected with `bridge-agreement-missing`, whether or not it is approved.

> **What this section adds to the thesis.** Thesis §4.4 property (4) requires approval by the lowest common ancestor or a designated compliance role, and §12.9(3) explains why: two role holders could otherwise combine capabilities that neither was intended to have. This section adds which ancestor approves, what happens when that ancestor is an endpoint, and what bounds the scope.

### 5.3 The approval requirement

**N1-B-05.** A bridge MUST be approved by a **qualifying approver**, which is either:

(a) the head Role of the **lowest common ancestor** container of the two endpoints — the container whose address is the longest common segment-boundary prefix of both endpoint addresses that ends in a `D` or `T` segment, or `BOD` where there is none; or

(b) a **designated compliance Role**, declared in the organisation's configuration for this purpose.

**N1-B-06.** A qualifying approver MUST be executing (§3.1) and MUST NOT be either endpoint. The person occupying or acting in the approving Role MUST NOT occupy or act in either endpoint Role. An approval that fails the second or third test MUST be rejected with `approver-not-independent`. Where the lowest common ancestor's head Role fails any of these tests — most commonly because one endpoint **is** that head Role, which happens whenever one endpoint is an ancestor of the other — approval MUST escalate to the head Role of the next containment node up, repeating until a qualifying approver is found or `BOD` is reached. `BOD` is the terminal approver, and approves by resolution (N1-G-07a).

**N1-B-07.** A designated compliance Role MUST be declared before it is used, MUST NOT be contained by either endpoint's container (§0.3), and MUST NOT be a descendant of either endpoint. The first of those tests does not apply to an endpoint whose container is `BOD`, because `BOD` contains every Role. The person test of N1-B-06 applies to a compliance Role unchanged. A compliance Role that fails any of these independence tests MUST be rejected as an approver with `approver-not-independent`.

> **Why independence is stated twice, in two different ways.** N1-B-06 handles the ancestor path, where the failure mode is self-approval, whether by the same Role or by one person holding two. A common ancestor is not disqualified for heading the container an endpoint sits in: that is what makes it the common ancestor. N1-B-07 handles the compliance path, where the failure mode is different: a compliance function that sits inside one of the two containers it is adjudicating between is exactly the arrangement an information barrier exists to prevent, and it would satisfy N1-B-06 trivially because a compliance Role is not normally an endpoint. Both tests are the same principle — the approver answers to neither party — reaching two different structures.

### 5.4 Scope, and the approver ceiling

**N1-B-08.** A bridge MUST carry an explicit, closed scope: the enumerated operations that may cross, the enumerated data scopes that may cross, and a classification ceiling expressed as a PACT ordinal `C0`–`C4`. Wire representation of the ordinal is `pact/05-envelope-schema.md@v1.7` §4.2's and is not restated here. A bridge submitted with no scope, or with any of the three elements missing, MUST be rejected with `bridge-scope-undeclared`. A bridge whose scope is present but open-ended, or expressed as a wildcard over operations or data scopes, MUST be rejected with `bridge-scope-unbounded`.

**N1-B-09.** A bridge's scope MUST NOT exceed, on any dimension, the **intersection of the two endpoints' Effective Envelopes**. A bridge cannot grant either party access broader than that party's own envelope permits. A violation MUST be rejected with `bridge-exceeds-endpoint-envelope`. Where a scope violates both this clause and N1-B-10, this code is the one returned.

**N1-B-10 (the approver ceiling).** A bridge's scope MUST NOT exceed, on any dimension, the **qualifying approver's own Effective Envelope**. A violation MUST be rejected with `bridge-exceeds-approver-envelope`. This test and that of N1-B-09 are made at approval and again at every crossing, against envelopes computed without any emergency bypass or `force_install`. A crossing that fails either is `Blocked` with the same code. This holds while the bridge is suspended. At a crossing, the tests apply to what the request uses. A test that cannot be made because an envelope is not in force is failed.

> **What the approver ceiling adds.** Approval makes a bridge attributable. Attribution alone does not bound what crosses. The ceiling ensures that anything crossing was already inside **one single accountable position's** authority. Where the approver is a common ancestor, N1-B-09 already delivers this, because an ancestor's Effective Envelope is never narrower than its descendants'. Where the approver is a designated compliance Role it is a separate limit, because that Role's envelope need not contain the endpoints'. Neither rule judges whether the approver _should_ have approved — see §7.3.

### 5.5 Non-transitivity

**N1-B-11.** Bridges MUST NOT compose. Access obtained across a bridge MUST NOT be re-exported across a second bridge. An implementation MUST reject a request whose authorisation path traverses more than one bridge, with `bridge-transitive-traversal`, and MUST NOT satisfy it by any other path.

> **Why this is a separate requirement.** Without it, the §12.9(3) attack survives N1-B-10 in a longer form: A–B and B–C are each individually approved by a qualifying approver and each individually within that approver's envelope, and yet the composition delivers A→C, which no approver ever saw and which may cross a barrier neither approval considered. Bridges are scoped exceptions to containment; an exception that chains is not an exception, it is a second network. One hop is the limit, and it is enforced at the request level, not at the creation level, because the two bridges are individually legitimate.

### 5.6 Lifetime, revocation, and records

**N1-B-12.** An **ad-hoc** bridge MUST carry a finite expiry. A **standing** bridge MUST carry a finite review interval; when a review interval lapses without a recorded review by a qualifying approver, the bridge MUST be suspended until reviewed. A bridge with neither an expiry nor a review interval MUST be rejected with `bridge-lifetime-unbounded`.

A deployment MUST count the **bridges in force**, the **bridges created in the reporting cycle** and the **reviews falling due** in each review interval. It MUST count each in total and for each **qualifying approver**, the approver recorded under N1-B-05. It MUST declare the **review capacity** of each approver, singly or as an organisation-wide default: the number of bridge reviews per interval it expects an approver to be able to consider. A person who occupies two approving Roles is one approver, with one capacity for both. An approver is **beyond capacity** where the reviews falling due on them in one review interval are more than their capacity. N1-R-07 says what is reported, and to whom. The counts for one approver are shown to that approver and to nobody else. This specification fixes **no capacity value and no ceiling**: being beyond capacity is a **reportable** condition, and MUST NOT cause a bridge to be rejected, suspended or unreviewed on that ground alone.

> **Why load is counted for each approver and reported without names.** One total says how many exceptions are in force and hides how they fall. Four hundred standing bridges spread across forty approvers is a large but ordinary exception surface. Four hundred resting on one approver is a signature, not a review. A total cannot tell the two apart. The number of approvers beyond capacity can, and it names nobody. The capacity gives that number its meaning: without it, a reader has to guess whether forty reviews a quarter is a lot.

**N1-B-13.** A bridge MAY be revoked unilaterally by either endpoint, by the approver, or by the head Role of any containment node that contains either endpoint. `BOD` MAY revoke any bridge. An attempt by anyone else MUST be rejected with `bridge-revocation-not-authorised`. Revocation takes effect immediately and MUST emit an Audit Anchor.

**N1-B-14.** A bridge MUST be recorded as **two cross-referencing EATP Delegation Records** (`eatp/02-trust-lineage-chain.md@v0.9`) — A grants B scoped access, B grants A scoped access — each cross-referenced to the other. `eatp/02` defines no component for that cross-reference, so the Audit Anchor of each record MUST carry the hash of both records. The pair MUST be created **atomically**: both records exist, or neither does and the bridge does not exist. Where the record store does not support multi-record transactions, the implementation MUST provide an equivalent wrapper that rolls back on partial failure. A bridge represented by a single Delegation Record is non-conformant.

---

## 6. EATP record obligations

**N1-R-01.** A conforming implementation MUST emit the following EATP records (`eatp/02-trust-lineage-chain.md@v0.9`) for the structural mutations this specification defines. This table is the structural subset of the thesis §5.7 mapping; envelope, clearance and gradient mutations are the other specs' obligations.

| Structural mutation                                                                    | EATP record                                                                                                                           | Tier         | Severity |
| -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | ------------ | -------- |
| Organisation created (BOD established)                                                 | Genesis Record                                                                                                                        | `delegation` | HIGH     |
| Containment node created (with auto-created vacant head, N1-G-11)                      | Audit Anchor (subtype: `structure_created`), carrying the authority of N1-G-14                                                                                           | `delegation` | MEDIUM   |
| Role created                                                                           | Audit Anchor (subtype: `structure_created`), carrying the authority of N1-G-14                                                                                           | `delegation` | MEDIUM   |
| Node removed (N1-G-12, N1-G-13)                                                        | Audit Anchor (subtype: `structure_removed`), carrying the authority of N1-G-14                                                                                           | `delegation` | MEDIUM   |
| Reorganisation — any address change (N1-A-06)                                          | Audit Anchor (subtype: `structure_moved`), one per affected node, atomic as a set, each carrying the authority of N1-G-14                                                     | `delegation` | MEDIUM   |
| Role enters vacancy (N1-V-04)                                                          | Audit Anchor (subtype: `role_vacated`)                                                                                                | `delegation` | MEDIUM   |
| Role becomes substantively occupied — acceptance recorded (N1-V-17)                    | Audit Anchor (subtype: `role_occupied`), carrying the hash of the acceptance record, a commitment to the name of the person who accepted, and the timestamp of the acceptance                                         | `delegation` | MEDIUM   |
| Acting occupant designated or renewed, and the designation accepted (N1-V-14, N1-V-17) | Delegation Record + Audit Anchor (subtype: `acting_designated`), carrying the hash of the acceptance record, a commitment to the name of the person who accepted, the timestamp of the acceptance, and the renewal count | `delegation` | MEDIUM   |
| Designation deadline expires; subtree suspended (N1-V-08, N1-V-10)                     | Audit Anchor (subtype: `vacancy_suspension`)                                                                                          | **`safety`** | **HIGH** |
| Vacancy escalated a further rung (N1-V-10a)                                            | Audit Anchor (subtype: `vacancy_escalated`), carrying the previous target, the new target and the new deadline                        | `delegation` | HIGH     |
| Suspension released (N1-V-11)                                                          | Audit Anchor (subtype: `vacancy_released`)                                                                                            | `delegation` | MEDIUM   |
| Bridge created (N1-B-14)                                                               | Two cross-referencing Delegation Records, atomic                                                                                      | `delegation` | HIGH     |
| Bridge approved (N1-B-05)                                                              | Audit Anchor (subtype: `bridge_approved`), recording the approver's address and stable identifier and the qualifying test satisfied   | `delegation` | HIGH     |
| Bridge suspended (N1-A-06, N1-B-02, N1-B-12)                                           | Audit Anchor (subtype: `bridge_suspended`), carrying the cause                                                                        | `delegation` | MEDIUM   |
| Bridge resumed, with or without re-approval, or on a recorded review (N1-B-02, N1-B-12) | Audit Anchor (subtype: `bridge_resumed`), carrying the cause and, where one is required, the hash of the new approval anchor         | `delegation` | MEDIUM   |
| Bridge revoked or expired (N1-B-12, N1-B-13)                                           | Audit Anchor (subtype: `bridge_terminated`), carrying the terminating cause                                                           | `delegation` | MEDIUM   |
| Node mutation or bridge rejected at write time (N1-G-10, N1-G-14, §5)                              | Audit Anchor (subtype: `structure_rejected`), carrying the error code of §8 and the Role that attempted it                                                           | **`safety`** | MEDIUM   |

On an anchor that carries `record_format`, each subtype named in this specification takes its `pact_` name, with hyphens changed to underscores (`eatp/02` B-6).

**Carriage of `subtype`, `severity` and the payload.** `subtype`, `severity` and the payload are carried as `eatp/02` Element 5, B-5 and B-7, defines. The profile of each subtype is in §6.2. An anchor issued before an implementation adopted `eatp-record-1` carries them inside its signed `event_payload`, following the pattern of `eatp/12-trust-vault-key-binding.md@v1.3` §4.5 (N12-AU-03), and stays as it was signed. The `severity` values here are not the 0–10 CEF severity that `eatp/09-tiered-audit-dispatcher.md@v1.7` §7 derives from the tier, and neither may be computed from the other.

The **tier** column uses the tiers defined normatively by `eatp/09` §4.1 and required by N9-D-01/N9-D-02.

**Why these tiers.** `delegation` and `safety` are the two reference tiers of `eatp/09-tiered-audit-dispatcher.md@v1.7` §4.1 that retain for **7 years** and are **not compactable**; `verify` retains 90 days and is compactable, which is wrong for every record in this table — a structural mutation is not a verdict, and an organisation's accountability history must outlive a quarter. `eatp/09` §4.1 names _"Genesis emission, delegation creation"_ for `delegation`, which is where the structural set belongs. The two `safety` rows are the exceptions and are deliberate: **`vacancy_suspension`** records a governance-degradation event in which every action in a subtree is forced to `Held`, and **`structure_rejected`** records a refused mutation — both are constraint-violation shaped, which is what `safety` is for.

**N1-R-02.** Every record above MUST carry both the stable identifier and the point-in-time positional address of each node it names, carried as N1-A-05 states. A record of an act of `BOD` MUST name `BOD` by its stable identifier and the empty address, and MUST carry the resolution fields of N1-G-07a. On an Audit Anchor that carries `record_format`, the name of the person who recorded the resolution (N1-G-07a) is carried as a commitment. The organisation MUST hold the disclosure for as long as the anchor is kept, and MUST be able to produce it.

**N1-R-04 (dispatch is mandatory and the tier is not optional).** Every event in the N1-R-01 table MUST have an Audit Anchor enrolled through `AuditDispatcher.dispatch()` at the tier that table assigns, per `eatp/09-tiered-audit-dispatcher.md@v1.7` **N9-D-01**. The dispatcher accepts Audit Anchors only, so where the table names a Genesis Record or a Delegation Record, the anchor carries that record's hash and the identifiers of N1-A-05. A direct write to underlying storage that bypasses the dispatcher is non-conforming. A dispatch that omits the tier, or names a tier outside the `eatp/09` §4.1 reference set, is rejected by the dispatcher with `unknown-tier` (**N9-D-02**); an implementation MUST treat that rejection as a **conformance failure** and MUST NOT degrade to an unaudited local store.

**Why:** a record type without a tier is unusable. Under N9-D-02 an untiered dispatch is _rejected_, so a table that named records and omitted their routing would look complete and produce no evidence.

**N1-R-05 (configured values are recorded, and reported against a stated reference).** A deployment MUST record on the governance surface its configured **designation deadline** (N1-V-07), **maximum acting term** and **renewal limit** (N1-V-14), **standing-bridge review interval** and **review capacity** (N1-B-12), given as the default and the highest capacity declared for any approver, without saying whose, and **exercise cycle** for each stop-shaped control (N1-R-06). Each MUST be reported **as a delta from this specification's stated default** where this specification states one — the 24-hour designation deadline and the 90-day acting term — and, where it states none, against the reference the clause that names the value specifies: the composed maximum acting tenure for the renewal limit, the elapsed time since last exercise for the exercise cycle, the load state of N1-R-07 for the review capacity. No configured value in this list may be reported as a bare number.

**Why:** each of those clauses requires a _finite_ value and states no ceiling, so a conformant deployment may configure a ten-year designation deadline and a twenty-year acting term. Composed, the cheapest conformant organisation fills a vacancy as late as its own configuration allows: designate a neighbouring role-holder as acting occupant, renew on schedule, and the deadline never trips while the renewals last. N1-V-14 bounds and counts the renewals, but the bound is the deployment's own, and §7.5 concedes the residual shape: a position held _"temporarily"_ for years. This clause does not invent a ceiling this specification has no evidence for; it makes the choice **visible at the scale it was made**. A director shown _"designation deadline: 10 years"_ has no reference point. Shown _"10 years (specification default: 24 hours — 3,650×)"_ they have one, and the question asks itself. The same device carries the values this specification sets no default for: _"maximum acting term: 90 days; renewal limit: 40 (composed maximum acting tenure 10.1 years — 41× the 90-day default term)"_ prices a choice that _"renewal limit: 40"_ conceals.

**N1-R-06 (a stop is evidenced by having been exercised, not by having been specified).** A deployment MUST record on the governance surface, for each **stop-shaped control** this specification defines, the **date it was last exercised** and, for that exercise, the **end state observed** — stated as whether the control's specified end state below was reached, and not merely as whether the control fired. An end state counts as observed only where something was put to the control that it should have acted on, and the record MUST say what that was. Otherwise the exercise MUST be recorded as `not-tested`, and it does not reset the exercise cycle. A control that has never been exercised MUST be reported as such, together with the elapsed time since the deployment began; it MUST NOT be omitted from the report and MUST NOT be reported as not applicable.

| Stop-shaped control                             | It **fired** when…                                                     | Its **specified end state** is…                                                                                                                                 |
| ----------------------------------------------- | ---------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Bridge revocation (N1-B-13)                     | a revocation was recorded and an Audit Anchor emitted                  | no request is thereafter satisfied across the revoked bridge, and no authorisation derived from it is honoured                                                  |
| Bridge suspension on endpoint vacancy (N1-B-02) | the bridge entered suspension                                          | traffic across it resolves to `Held`                                                                                                                            |
| Bridge suspension on approver vacancy (N1-B-02)  | the bridge entered suspension                                          | traffic across it resolves to `Held`, and **no traffic resumes on the original approval** — resumption follows re-approval under N1-B-05/N1-B-06 alone         |
| Bridge suspension on a move or a shared person (N1-B-02) | the bridge entered suspension                                     | traffic across it resolves to `Held`, and resumes only on re-approval                                                                                           |
| Bridge suspension on lapsed review (N1-B-12)    | the bridge entered suspension                                          | traffic across it resolves to `Held` until a qualifying approver records a review                                                                               |
| Vacancy suspension (N1-V-08)                    | the Role reached `vacant-suspended` and its subtree entered suspension | every action originated by or on behalf of a suspended Role resolves to `Held` with reason `vacancy-deadline-expired`, except one that would be `Blocked` without the suspension, which stays `Blocked` (N1-V-09) |
| Suspension release (N1-V-11)                    | suspension was released                                                | the held actions returned to the Roles that would ordinarily resolve them, and **none was auto-approved by the release itself**                                              |

An exercise MAY be a deliberate test conducted in the live deployment or a real occurrence of the condition the control fires on; both count, and the record MUST state which it was. A deployment MUST declare a finite **exercise cycle** for each control and MUST report the last-exercised date as a delta from it under N1-R-05 — _"last exercised 412 days ago (declared cycle: 90 days — 4.6×)"_ — so that a control nobody has operated appears as an overdue figure rather than as a blank. This specification declares no cycle value and does not invent one.

**Why the end state and not only the date, and why this clause binds an operator rather than an implementer.** A stop that fires and a stop that reaches the state it was specified to produce are different properties, and a bare _last exercised_ date cannot tell them apart: a bridge revocation that is recorded while a request still crosses the bridge has fired and has not worked, and it reports identically to one that worked. Naming the end state per control is what makes the record answer the question it exists to answer. The distinction matters most for the controls in the table whose end state is a _negative_ — that no request crosses a revoked bridge, that nothing is auto-approved by a release, and that no traffic resumes on an approval that no longer stands — because a negative is the property an exercise is least likely to check by accident. §9's conformance vectors V5, V6, V14 and V23 drive suspension, release and revocation, and they are not a substitute for this clause: a vector binds an **implementer** demonstrating conformance once, and this clause binds an **operator** showing that the control still works in a live deployment years later. That is why N1-R-06 carries no vector of its own — there is nothing an implementer could execute that would discharge it.

**N1-R-07 (the counts reach the governance surface, and one person's load reaches that person).** A deployment MUST carry on the governance surface, each reporting cycle:

1. the **acting-designation renewal counts** of N1-V-14, for each Role and in total, each Role's count against the configured renewal limit;
2. the **bridge totals** of N1-B-12: bridges in force, bridges created in the cycle and reviews falling due, together with the number of bridges suspended in the cycle because a review lapsed;
3. the **number of approvers beyond capacity** (N1-B-12), beside the number of approvers;
4. the **load state**: `some` where at least one approver is beyond capacity, and `none` where no approver is.

The approvers counted are the persons who occupy the approving Roles of the bridges in force. An approver counts as beyond capacity where they were so in any review interval that falls wholly or partly in the cycle. The bridge totals MUST be given together, so that each is read against the others. Where there are five approvers or more, the reviews falling due MUST also be given against the total of the declared capacities. A figure that is zero MUST be reported as zero, except as the next paragraph says; a figure the deployment does not hold MUST be reported as not held. Neither MUST be omitted.

**Small groups.** The governance surface MUST NOT carry a figure for one approver among several. Bridge totals are given even for one approver. The number of approvers beyond capacity is given exactly only where there are at least five approvers, at least two of them are beyond capacity and at least two are not. With five or more approvers it is otherwise `under-2` or `all-but-under-2`. `under-2` with `some` means one approver, unnamed. With fewer than five it is `withheld`, with the reason `too-few`, and so is the total of the declared capacities. A deployment MAY require a larger group and MUST NOT accept a smaller one. The load state is never withheld. `BOD` is not a person and is not counted among the approvers. Where `BOD` approved bridges, its own counts are given in full, against its own capacity.

**Renewal counts.** A renewal count says how long a post has gone without a permanent holder. It is given by Role because a post has to be named before it can be filled. It MUST NOT be grouped by the person who acted or by the authority that designated them, and neither may be named beside it.

**The approver's own view.** An approver MUST be able to see, at any time, their own bridges in force, bridges created and reviews falling due, against their own capacity. They MUST be told when they are beyond it. They MUST be able to record that more is falling due than they can consider, and that statement MUST be delivered to their own supervisor, or to `BOD` where they report to `BOD`. The view MUST NOT be stored or sent, and MUST NOT offer an earlier interval. Nobody else is shown it.

**Why the surface needs no name.** Those who govern have to know when review has outrun the people who do it. What they can then change is the number of bridges, the number of approvers, the spread of reviews or a capacity. The totals, the number and the load state show that a change is needed. The approver, who has the detail, is the one who can say what it is like.

**Why a separate clause rather than another Audit Anchor.** N1-R-01 already emits a record for every renewal and every bridge event, and that is exactly why it does not answer the requirement. A trail records each event once, to a store, for a reader who goes looking; a count is a figure that arrives whether or not anyone went looking, which is the whole of what _"exemptions are counted"_ asks for. The two are not substitutes and the trail is what makes the count cheap: every figure in this clause is derivable from records N1-R-01 already requires, so what is new is the obligation to compute and surface them, not to capture anything further. Reporting a zero and reporting _not held_ as distinct outcomes is deliberate — an absent figure and a figure of zero are the same on a dashboard and opposite in meaning.

**N1-R-08 (what the counts are for, and what the systems refuse).** Every figure of N1-R-07 MUST carry its purpose, `control-operation`: to see whether bridges are reviewed by people with room to consider them and whether posts are filled, and to change the bridges, the approvers, the spread of reviews, a capacity or a post where they are not. The purpose MUST NOT be widened afterwards. A figure of N1-R-07, or one computed from the records of this section, MUST NOT be used for the performance, ranking, appraisal, pay, promotion, discipline, dismissal or redundancy of any person. The record of **one particular act** MAY be used to establish who approved, reviewed or designated, including in a proceeding about that act. The person MUST then be shown what was relied on, with what concerns only others removed, and their objection and its outcome MUST be kept with the record, outside its signed bytes.

The systems that hold the governance surface, the view of N1-R-07 and the records of this section MUST refuse the following to every user, including whoever holds or administers them:

- a list, count, rate or score of one identifiable person's approvals, reviews or designations, except in that person's own view;
- a ranking or comparison of identifiable people, or a series of their figures over time;
- an export of any of these, or a link from them to a record used for a purpose this clause excludes.

A name MAY be released for one particular act, on a recorded reason other than interest in the person. Standing and bulk releases MUST be refused. A list of the bridges in force that rest on one approving Role, needed to suspend, re-approve or review them, is not refused. It gives no ended bridge. An export of a range of Audit Anchors is allowed only to verify the chain, to watch the security of the systems or to meet a legal duty. It MUST be logged, and MUST NOT be filtered or grouped by person. The inventory of N1-I-01 and the principals named under N1-I-02 are not refused: they state who holds authority and which acts lacked it.

The refusal MUST NOT be a setting. Nobody, `BOD` included, may approve an exception. Every refusal and release MUST be logged where the holder cannot alter it. At least once in each reporting cycle, someone using the holder's highest permission MUST ask for a list of one approver's approvals, a ranking of approvers and an export of either. All three are to be refused, and the date and the result MUST appear on the governance surface. A disclosure compelled by law is outside this clause. It MUST be limited to what is compelled, and MUST be logged.

Where a figure was used for a purpose this clause excludes, or a refusal failed, the deployment MUST NOT claim conformance until the way it happened is closed, the test has been passed again, and any decision that relied on the figure has been set aside or made again by someone who has not seen it. `BOD` and each person concerned MUST be told what was used and for what.

> **Why the systems refuse.** A policy against misuse holds for as long as the person who gains from breaking it chooses to keep it. The records of this section have to say who approved, or nobody is accountable for an approval. Adding them up by person is a different use, and it changes what people are willing to put on the record.

**N1-R-03.** An implementation claiming conformance to this specification MUST satisfy EATP **Conformant** level at minimum, per `eatp/00-suite-conformance.md@v1.2` §0. EATP **Complete** is RECOMMENDED for production deployments. A claim of conformance to this specification MUST publish the outcome of each vector of §9 in a form that a party other than the claimant can repeat.

> **Why rejected mutations are recorded.** The rejections are the governance evidence. An organisation that repeatedly attempts `D-D` structures, or repeatedly proposes bridges that exceed the approver's envelope, is telling its governance function something — and the write-time rejection is the only place that signal exists, because the invalid state is never persisted. Discarding it would mean the safest part of the system is also the only silent one.

### 6.1 The authority inventory

A **principal** is an agent or person, identified by `agent_id`, acting under a Role. A grant of authority is **in force** at an instant when its Delegation Record is unexpired and unrevoked at that instant (`eatp/02-trust-lineage-chain.md@v0.9`).

**N1-I-01.** An implementation MUST be able to produce, for any instant in its retention period, the set of principals holding a grant in force at that instant. Each entry MUST carry the principal's Role address, the Role's stable identifier (N1-A-05) and the grant. The set MUST be derived from the grant and structure records. It MUST NOT be a separately maintained list.

**N1-I-02.** At least once in each reporting cycle (N1-R-07) the inventory MUST be reconciled with the principals named on verdict anchors. Each principal that acted while holding no grant in force MUST be reported individually as `unlisted-principal`, and their number MUST accompany any coverage figure. The report MUST state that an agent never granted authority and never passed through enforcement appears in neither source.

**N1-I-03.** Every Audit Anchor recording a change to an envelope in force MUST carry the address of the root of the affected subtree: that node and all it contains.

> `pact/04-mcp-governance-enforcer.md@v1.12` N4-30 carries the `agent_id` and Role address this comparison needs.

### 6.2 Audit Anchor profiles

Each Audit Anchor that this specification requires and that carries `record_format` `"eatp-record-1"` has the
profile below. The clause in the Owner column fixes what must be recorded; the profile fixes how it is written.

**How to read a profile.** The layout, the common members and the conventions are those of
`eatp/02-trust-lineage-chain.md@v0.9` Element 5: B-0 to B-7 and *Profile conventions*. The tables do not repeat the
common members `record_format`, `principal_ref`, `subtype`, `severity`, `verification_level` and `tier`, or, in
substrate framing, `alg_id` and `anchor`. `s` is a string, `int` an integer, `b` a boolean, `h` a hash, `t` a time
in whole seconds, `v` a constraint value, `c` a commitment to a name, `obj` an object and `[x]` an array of `x`.
A type followed by `?` may be `null`, only in the case stated. **ROLE** is an `obj` with `address` `s` and
`stable_id` `s`; `BOD` is its stable identifier and the empty address. `outcome` has exactly the members `status`
and `result`, both `s`. A severity shown as null is JSON `null`. A *conditional* member is present exactly when its
condition holds, and any other member is rejected.

| Group | Members |
| --- | --- |
| **AUTH** | `authorised_by` **ROLE**. *Conditional*: `resolution` `obj`: `reference` `s`, a reference in the form of `eatp/02` *Reasons for an override*, never prose; `date` `t`; `recorded_by_sd` `c`, where `BOD` acted (N1-G-07a). The person who recorded it is not reported as having decided |

Tier is `delegation` and `outcome.status` is `completed` unless the row says otherwise. `outcome.result` is the
subtype without its prefix, or the error code where the row has one.

| Subtype | Owner | Tier, severity, status | Members |
| --- | --- | --- | --- |
| `pact_structure_created` | N1-R-01 | `MEDIUM` | **AUTH**; `node` **ROLE**; `node_type` `s`: `D`, `T`, `R`; `parent` **ROLE**. *Conditional*: `head_role` **ROLE**, where a container is created; `revalidation_mode` `s`, `reject` or `auto_tighten`, where the mutation changes a node's ancestor path (`pact/02` N2-WT-04) |
| `pact_structure_removed` | N1-R-01 | `MEDIUM` | **AUTH**; `node` **ROLE**; `parent` **ROLE**. *Conditional*: `revalidation_mode`, as above |
| `pact_structure_moved` | N1-A-06 | `MEDIUM` | **AUTH**; `stable_id` `s`; `prior_address` `s`; `new_address` `s`. One per affected node. *Conditional*: `revalidation_mode`, as above |
| `pact_role_vacated` | N1-V-04 | `MEDIUM` | `role` **ROLE**; `vacancy_timestamp` `t`; `designation_deadline` `t` |
| `pact_role_occupied` | N1-V-17 | `MEDIUM` | `role` **ROLE**; `acceptance` `obj`: `person_sd` `c`, `accepted_at` `t`, `record_hash` `h`, the hash of the acceptance record, which names the person and is held with the disclosure |
| `pact_acting_designated` | N1-V-14, N1-V-17 | `MEDIUM` | **AUTH**; as `pact_role_occupied`; `delegation_record_hash` `h`, so that this anchor also serves the Delegation Record (N1-R-04); `expires_at` `t`; `renewal_count` `int` |
| `pact_vacancy_suspension` | N1-V-10; `pact/02` N2-VC-04 | `safety`, `HIGH`, `held` | `role` **ROLE**; `vacancy_timestamp` `t`; `expired_deadline` `t`; `escalation_target` **ROLE**; `escalation_deadline` `t`; `suspended_role_count` `int`. One anchor serves both owners |
| `pact_vacancy_escalated` | N1-V-10a | `HIGH`, `held` | `role` **ROLE**; `previous_target` **ROLE**; `escalation_target` **ROLE**; `escalation_deadline` `t` |
| `pact_vacancy_released` | N1-V-11 | `MEDIUM` | `role` **ROLE**; `occupancy_anchor_hash` `h` |
| `pact_bridge_approved` | N1-B-05 | `HIGH`, `approved` | **AUTH**, the approver; `bridge_id` `s`; `endpoints`, two **ROLE**, sorted by `stable_id`; `qualifying_test` `s`: `common_ancestor` or `compliance_role` |
| `pact_bridge_suspended` | N1-A-06, N1-B-02, N1-B-12 | `MEDIUM`, `held` | `bridge_id` `s`; `endpoints`; `cause` `s`: `endpoint_not_executing`, `approver_not_executing`, `approver_role_removed`, `structure_moved`, `approver_not_independent` or `review_lapsed` |
| `pact_bridge_resumed` | N1-B-02, N1-B-12 | `MEDIUM` | `bridge_id` `s`; `endpoints`; `cause` `s`: `endpoint_executing`, `re_approved` or `review_recorded`. *Conditional*: `approval_anchor_hash` `h`, where `cause` is `re_approved`; **AUTH**, the reviewer, where `cause` is `review_recorded` |
| `pact_bridge_terminated` | N1-B-12, N1-B-13 | `MEDIUM` | `bridge_id` `s`; `endpoints`; `cause` `s`: `revoked` or `expired`. *Conditional*: **AUTH**, where `revoked` |
| `pact_structure_rejected` | N1-G-10, N1-G-14 | `safety`, `MEDIUM`, `refused` | `error_code` `s`; `attempted_mutation_hash` `h`; `attempted_by` **ROLE**. *Conditional*: `resolution`, where `BOD` attempted it |

A bridge suspended for a further cause while already suspended gets a further `pact_bridge_suspended` anchor, and it
resumes only when no cause remains.

The Delegation Record behind `pact_acting_designated` names the person by identifier, not by name.

The anchor of a Genesis Record has the subtype `genesis_recorded`, and the anchor of a Delegation Record the subtype
`delegation_recorded`. Their profiles are in `eatp/09-tiered-audit-dispatcher.md@v1.7` §4.4. Each carries `named_roles`,
the address and stable identifier of every position its record names (N1-R-04). Where the record is one of a bridge
pair, its anchor also carries the hash of the other record (N1-B-14).

#### 6.2.1 Fixtures

Each row pins the bytes for one fixed input (`eatp/02` B-3(d)). The text below the table is the native signed object in JCS form, so its UTF-8 bytes are the expected signed bytes, and their SHA-256 is also the anchor's hash. The substrate object holds the same values, placed as `eatp/02` B-7(b) states, with `event_type` `external_side_effect`. The hash of a substrate anchor covers `{"previous_anchor_hash": …, "signed": …}`. An implementation MUST reproduce every value in the framing it uses. Identifiers and repeated-digit hashes are illustrative. Each commitment is to `Example Person`: `recorded_by_sd` has the claim `recorded_by` and as its salt the bytes `00` to `0f`; `person_sd` has the claim `person` and as its salt the bytes `10` to `1f`.

| Subtype | Native bytes | Native SHA-256 | Substrate bytes | Substrate SHA-256 | Substrate anchor hash |
| --- | --- | --- | --- | --- | --- |
| `pact_structure_created` | 1152 | `d2c04bb7e67d9a5fdc9ef19f2645c886ccf431a3f4e924803358574a64543885` | 1080 | `03edc82ee097e292c95e56a7d4af49ca29f6b16bad9e6bc251d3b83bf85518c2` | `70925b7845a7f704c2fde0a83bd6325b58376a50a17abff7b9bc1f2bb67c0182` |
| `pact_structure_removed` | 946 | `beb3713fc57fdb6466ea6e3d3fe911f91c73b1922a1244880077bd07f44092ed` | 874 | `7276407467e414ab11bafe066a324c8034100f53ce489773d1611c97a19701e2` | `209a08d1471a692bdb8a3fde25b0392c4c3dca64280f02b659f5039b1692fdf3` |
| `pact_structure_moved` | 928 | `4f853d88aeaf7f95e72a5c95f15cc7a32ba309f9691c3c8e386e4dbe3bf85262` | 856 | `85b0be689db020c3103ba17813216f451baf13ad22d04c2441f367bac2287b83` | `caa5d056d514e319a2189e0a87e09e6b117ca72a7e769e9792f236e855cd135d` |
| `pact_role_vacated` | 879 | `941d57ada09fb60252beeeea4ebc49a1a2c7cfb00a6a813f2734c49b00da5207` | 807 | `538a8317880cb5a68f8160598b80fd5607a4e9db2ef283afca1f1b6c8eb21006` | `03034e5d2c43105203ab4acfefda9c69847031408edabcd5b4cb10b6844da033` |
| `pact_role_occupied` | 1018 | `c58df583feec4fd8940c9cbdfaee29df713290b9e800cc322cf44c2d83655e23` | 946 | `2c3b0e4d82409ff16771e1f469ddfe7c5ccd13416a193faf925ac40333e7ec5f` | `3b29db20ae4c0c348e7c01fed37fee7fa71dd246961d51f53a351dcd4ef66c5c` |
| `pact_acting_designated` | 1245 | `a6b5d14e8474fc9ad43d1acc2a619445da39808571aa50fa47d9c74fc40dd87e` | 1173 | `f369a43e40fc5438f8280a4abab6082bd36e4ef83e494d61c372ba5e5337ebde` | `7f73c81a8c70a85122e6d3e1b13b592be98aad879ed6541c1b880c748746cafa` |
| `pact_vacancy_suspension` | 1016 | `e786ed78497c9e154d20a7af943802d287bb81a9e11ac781f292b07cdd560091` | 944 | `3de53e2cac7cee8d5959253fe173f0b61afebbe83a5926f42499834f9ff791bb` | `88724313171f176776feea94756d813b787fa68f57c22bc25b30215a709bf538` |
| `pact_vacancy_escalated` | 970 | `6971707a979516b60e4eaf429f353ec6d1c68a19083c5236bde3f1727b9cf5a8` | 898 | `2bda47e086656c138e5113ab305f575830e6309bf4c94e3e3716c5c359aa5249` | `1cef113f40c6ab4a0ec031cb84d7247282da55187d4e1e50c582d2b016785b25` |
| `pact_vacancy_released` | 896 | `18f27597c3d3d7c02bcdf78b8928a4ec2e24dff539af191fc155f7729e6afce6` | 824 | `11a48a923190c55d9f13d2e915e0a6687217a6283e411fe8fbc6e4712be2a0f2` | `6a6b1bd3aaec529d3475338a68883331cf949d3f3325f0418bc5505319c9d839` |
| `pact_bridge_approved` | 978 | `d4316ad87f655de4a19bbc5ba20c00be83d44e5c8b375834227e2da6b35ae663` | 906 | `e1e543d61e06def631893d98860c3f130c88fd582ddce5f64319fd3d3052c3ee` | `0df55a8f0263fb46ce4db2cb5ec32a6e22ed51b44f0dea9569474f553288f308` |
| `pact_bridge_suspended` | 915 | `7dbe8eb1e2209d66ae106f793582d4c916d8aa5ec9a43020062f8ba6093f1d29` | 843 | `e5913183fcd802c447c370ea7b4881066b18a337a5b001c32142c0945ac674bf` | `ec9a38d0be826e1911713d7609d05a8a90ea6e3333460d2753581913b3096cd7` |
| `pact_bridge_resumed` | 1002 | `279d8ca08e7ca3b1b89376a2422733f73b315c98bdbad6f8d3636bd7868039e1` | 930 | `4ffba909148d00fe8186d2b27bbc725d79a37c0cd3306182898bf4e85c785dfa` | `75cc70a2c30df659c090850ab3f85a5c61270da4a845be9421d3e583a7a37c3d` |
| `pact_bridge_terminated` | 967 | `c48da7127a9c2908b9d6f3b6c6da2576cf6a11bc9f17bbb48049b8ae76cb58d2` | 895 | `e28c91e32b9e869652b5803e910cff767c368d9b042a255de0f08749fcbfe21a` | `df543b0f9dd32f0cbec8485a5ad2d6ad44b0b0d0e7dae3bafa8fc60e1708d72c` |
| `pact_structure_rejected` | 942 | `728970caf0dbd1fb4c87affc25f7b7c5271bc093b3a30c57f8044df47ec5a612` | 870 | `a4c99408da88212e3531fad08c2e535f87cb8659402551821cbb2798ffbab292` | `a1f2187fa613acb490b3c694653ee501436bf3e5ddf83e582050b2dfdf0934dd` |

`pact_structure_created`:

```json
{"alg_id":"eatp-v1","event_payload":{"authorised_by":{"address":"","stable_id":"bod-0001"},"head_role":{"address":"D1-R1-D3-R1","stable_id":"role-0112"},"node":{"address":"D1-R1-D3","stable_id":"node-0203"},"node_type":"D","parent":{"address":"D1-R1","stable_id":"role-0101"},"principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","resolution":{"date":"2027-01-14T00:00:00Z","recorded_by_sd":"sha256:639a7516dc3a8c37487790a368d1bd353411c904131ab702ed1ce61ebe3ae403","reference":"board-resolution-2027-003"},"severity":"MEDIUM","subtype":"pact_structure_created","tier":"delegation","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"structure_created","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_structure_removed`:

```json
{"alg_id":"eatp-v1","event_payload":{"authorised_by":{"address":"D1-R1-D1-R1","stable_id":"role-0104"},"node":{"address":"D1-R1-D1-R1-D1-R1-T1-R1-R2","stable_id":"role-0108"},"parent":{"address":"D1-R1-D1-R1-D1-R1-T1-R1","stable_id":"role-0107"},"principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","severity":"MEDIUM","subtype":"pact_structure_removed","tier":"delegation","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"structure_removed","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_structure_moved`:

```json
{"alg_id":"eatp-v1","event_payload":{"authorised_by":{"address":"D1-R1","stable_id":"role-0101"},"new_address":"D1-R1-D2-R1-D1-R1-T1-R1","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","prior_address":"D1-R1-D1-R1-D1-R1-T1-R1","record_format":"eatp-record-1","revalidation_mode":"reject","severity":"MEDIUM","stable_id":"role-0107","subtype":"pact_structure_moved","tier":"delegation","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"structure_moved","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_role_vacated`:

```json
{"alg_id":"eatp-v1","event_payload":{"designation_deadline":"2027-01-16T14:30:00Z","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","role":{"address":"D1-R1-D1-R1-D1-R1","stable_id":"role-0105"},"severity":"MEDIUM","subtype":"pact_role_vacated","tier":"delegation","vacancy_timestamp":"2027-01-15T14:30:00Z","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"role_vacated","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_role_occupied`:

```json
{"alg_id":"eatp-v1","event_payload":{"acceptance":{"accepted_at":"2027-01-15T14:31:00Z","person_sd":"sha256:2fea37022df47de4bb57a260cf0d09cd70db057a4e90aa2d46a559fe0dde1d55","record_hash":"sha256:5555555555555555555555555555555555555555555555555555555555555555"},"principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","role":{"address":"D1-R1-D1-R1-D1-R1","stable_id":"role-0105"},"severity":"MEDIUM","subtype":"pact_role_occupied","tier":"delegation","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"role_occupied","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_acting_designated`:

```json
{"alg_id":"eatp-v1","event_payload":{"acceptance":{"accepted_at":"2027-01-15T14:31:00Z","person_sd":"sha256:2fea37022df47de4bb57a260cf0d09cd70db057a4e90aa2d46a559fe0dde1d55","record_hash":"sha256:5555555555555555555555555555555555555555555555555555555555555555"},"authorised_by":{"address":"D1-R1-D1-R1","stable_id":"role-0104"},"delegation_record_hash":"sha256:6666666666666666666666666666666666666666666666666666666666666666","expires_at":"2027-04-15T14:31:00Z","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","renewal_count":0,"role":{"address":"D1-R1-D1-R1-D1-R1","stable_id":"role-0105"},"severity":"MEDIUM","subtype":"pact_acting_designated","tier":"delegation","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"acting_designated","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_vacancy_suspension`:

```json
{"alg_id":"eatp-v1","event_payload":{"escalation_deadline":"2027-01-17T14:32:00Z","escalation_target":{"address":"D1-R1-D1-R1","stable_id":"role-0104"},"expired_deadline":"2027-01-15T14:32:00Z","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","role":{"address":"D1-R1-D1-R1-D1-R1","stable_id":"role-0105"},"severity":"HIGH","subtype":"pact_vacancy_suspension","suspended_role_count":2,"tier":"safety","vacancy_timestamp":"2027-01-14T14:32:00Z","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"vacancy_suspension","status":"held"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_vacancy_escalated`:

```json
{"alg_id":"eatp-v1","event_payload":{"escalation_deadline":"2027-01-17T14:32:00Z","escalation_target":{"address":"D1-R1","stable_id":"role-0101"},"previous_target":{"address":"D1-R1-D1-R1","stable_id":"role-0104"},"principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","role":{"address":"D1-R1-D1-R1-D1-R1","stable_id":"role-0105"},"severity":"HIGH","subtype":"pact_vacancy_escalated","tier":"delegation","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"vacancy_escalated","status":"held"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_vacancy_released`:

```json
{"alg_id":"eatp-v1","event_payload":{"occupancy_anchor_hash":"sha256:7777777777777777777777777777777777777777777777777777777777777777","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","role":{"address":"D1-R1-D1-R1-D1-R1","stable_id":"role-0105"},"severity":"MEDIUM","subtype":"pact_vacancy_released","tier":"delegation","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"vacancy_released","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_bridge_approved`:

```json
{"alg_id":"eatp-v1","event_payload":{"authorised_by":{"address":"D1-R1","stable_id":"role-0101"},"bridge_id":"bridge-0001","endpoints":[{"address":"D1-R1-D1-R1-D1-R1-T1-R1","stable_id":"role-0107"},{"address":"D1-R1-D2-R1","stable_id":"role-0110"}],"principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","qualifying_test":"common_ancestor","record_format":"eatp-record-1","severity":"HIGH","subtype":"pact_bridge_approved","tier":"delegation","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"bridge_approved","status":"approved"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_bridge_suspended`:

```json
{"alg_id":"eatp-v1","event_payload":{"bridge_id":"bridge-0001","cause":"approver_not_executing","endpoints":[{"address":"D1-R1-D1-R1-D1-R1-T1-R1","stable_id":"role-0107"},{"address":"D1-R1-D2-R1","stable_id":"role-0110"}],"principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","severity":"MEDIUM","subtype":"pact_bridge_suspended","tier":"delegation","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"bridge_suspended","status":"held"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_bridge_resumed`:

```json
{"alg_id":"eatp-v1","event_payload":{"approval_anchor_hash":"sha256:8888888888888888888888888888888888888888888888888888888888888888","bridge_id":"bridge-0001","cause":"re_approved","endpoints":[{"address":"D1-R1-D1-R1-D1-R1-T1-R1","stable_id":"role-0107"},{"address":"D1-R1-D2-R1","stable_id":"role-0110"}],"principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","severity":"MEDIUM","subtype":"pact_bridge_resumed","tier":"delegation","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"bridge_resumed","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_bridge_terminated`:

```json
{"alg_id":"eatp-v1","event_payload":{"authorised_by":{"address":"D1-R1","stable_id":"role-0101"},"bridge_id":"bridge-0001","cause":"revoked","endpoints":[{"address":"D1-R1-D1-R1-D1-R1-T1-R1","stable_id":"role-0107"},{"address":"D1-R1-D2-R1","stable_id":"role-0110"}],"principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","severity":"MEDIUM","subtype":"pact_bridge_terminated","tier":"delegation","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"bridge_terminated","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_structure_rejected`:

```json
{"alg_id":"eatp-v1","event_payload":{"attempted_by":{"address":"D1-R1-D1-R1","stable_id":"role-0104"},"attempted_mutation_hash":"sha256:9999999999999999999999999999999999999999999999999999999999999999","error_code":"mutation-not-authorised","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","severity":"MEDIUM","subtype":"pact_structure_rejected","tier":"safety","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"mutation-not-authorised","status":"refused"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

---

## 7. Security considerations and honest limitations

This section states what this specification does **not** deliver. Each item is either a property commonly assumed of PACT that does not hold as stated, or a threat the structural layer does not reach.

### 7.1 "No path that does not pass through a person" is false as stated

This is the claim most often made for the D/T/R grammar, and it does not survive §3. Two qualifications defeat it:

1. **Vacancy.** A vacant Role satisfies N1-G-03 and keeps the structure valid, but no person occupies it. During the designation window (§3.3) the subtree continues to execute under an envelope that a role with nobody in it granted. The window is bounded and terminates in suspension, and the freeze of N1-V-05 prevents the vacant position from being used to widen anything — but for the duration, actions are taken under an authority chain that contains an empty position.
2. **The root.** `BOD` is exempt from N1-G-03 (N1-G-07). The chain terminates at a **collective body**, not at a natural person.

The honest form of the property is: **every accountable act resolves to a named Role position; every such position is occupied, acting, or inside a bounded suspension window that escalates to an occupied ancestor; and the chain terminates at the apex governance body.** Citing specifications and Foundation material MUST use this form, not the shorter one.

### 7.2 The structural layer does not reach the configuration layer

The grammar, addressing and bridge rules are enforced at write time and are correspondingly hard to subvert. They provide no defence against the thesis §12.9 threats that target configuration:

- **Envelope dereliction** (§12.9(1)): a supervisor who sets envelopes as wide as their own authority satisfies every rule here. Nothing in this spec detects it. N1-B-10's approver ceiling inherits this weakness directly — an approver with a derelict envelope is a high ceiling.
- **Compromised agent within envelope** (§12.9(2)): an agent acting inside its bounds is invisible to a specification about bounds.
- **Posture gaming** (§12.9(4)): out of scope here entirely (§1.1).

### 7.3 The bridge rules bound capability, not judgement

N1-B-10 makes it structurally impossible for a bridge to deliver a capability that no single accountable position held, and N1-B-11 stops that guarantee from being unwound by chaining. Neither requirement judges whether the crossing **should** have been approved. A qualifying approver who approves without reading has satisfied every requirement in §5. What §5 delivers is that the approval is attributable to a named, independent, executing position with a bounded envelope — the precondition for holding someone to account, not a substitute for it.

Two further residuals: the approver ceiling is only as sound as the Effective Envelope computation, which this spec does not perform (§1.1); and a "combined capability" formed from **two separate one-hop bridges to the same Role** is bounded by each approver's envelope individually but is not evaluated as a whole — no requirement here computes the union of what a Role can reach across all its bridges. A deployment concerned with that surface needs a monitoring control, and this specification does not provide one.

### 7.4 Positional addresses are unstable, and the mitigation is a discipline

N1-A-05's stable identifier makes an audit trail survive reorganisation only if **every** consumer honours it. A consumer that stores an address and later resolves it live will read the wrong node after a move, and this specification cannot prevent that from outside the record format. N1-A-07's requirement to resolve at decision time and record the pair is the enforcement point available; a deployment that generates records outside a conforming implementation defeats it.

### 7.5 Acting occupancy is bounded and counted, and the bound is the deployment's own

N1-V-14 bounds each acting term, bounds and counts the renewals, and requires a fresh acceptance at each one (N1-V-17). It does **not** fix how large those bounds may be. A deployment that configures a high renewal limit can still hold a position "temporarily" for years — but no longer silently: the renewal count reaches the governance surface under N1-R-07, and the composed maximum tenure the configuration permits is reported under N1-R-05 as a multiple of the 90-day default term rather than as a bare value. Preventing a long acting tenure outright would require a judgement about organisational intent that a structural specification cannot make. Pricing it, and making the person re-accept it each time, is what this specification does instead.

The count also has a reset that can be used against it. It returns to zero when the Role returns to substantive occupancy, and this specification sets no minimum length for that occupancy. A substantive appointment lasting one day resets the count. The anchors for that appointment and the vacancy that follows are on the record, but nothing here flags the pattern.

### 7.6 TOCTOU is bounded, not closed

Structure can change between the moment an address is resolved for a governance decision and the moment the action executes (thesis §12.9(5)). N1-A-07 makes the discrepancy **detectable** after the fact by requiring the resolved pair to be recorded. It does not lock the structure for the duration and does not prevent the window.

### 7.7 Depth and the shape of the tree

Address length grows linearly with hierarchy depth and there is no bound on it here. In deep hierarchies, the Effective Envelope degeneration the thesis §12.3 describes applies to the chains this grammar makes possible — this specification permits structures whose composed envelopes are impractically tight, and offers no warning mechanism. Related: the grammar assumes hierarchical, named-person accountability. Governance forms that reject that model (Holacracy, sociocracy) cannot be represented without distorting them, and this is a property of the design, not a gap in it.

### 7.8 No reference implementation, no formal verification

At publication there is no reference implementation validated against these requirements, and the grammar of N1-G-05 has not been machine-checked. The conformance vectors of §9 are specified so that an independent implementer can execute them; none has yet been run against an implementation. Nothing in this specification should be read as claiming otherwise.

### 7.9 An exercise record is evidence that a control fired once, not that it will fire next time

N1-R-06 requires each stop-shaped control to carry a date it was last exercised and the end state observed. That converts "the control exists" into "the control has operated", which is the property the record is for, and it stops there. It does not establish that the control will operate under a condition materially unlike the one exercised, that a deployment's declared exercise cycle is short enough for its risk, or that the exercise was conducted honestly — the record is produced by the same organisation that owns the control, and this specification provides no means of checking it from outside. Several of the end states in N1-R-06's table are negatives, and a negative is the harder thing to observe: showing that _no_ request crossed a revoked bridge, that _nothing_ was auto-approved by a suspension release, and that _no_ traffic resumed on an approval whose approver is gone, requires an exercise designed to look for it rather than one that merely runs the control. Nothing here forces that design.

Nor does N1-R-06 reach the acceptance of N1-V-17 by a different route. An occupancy that is accepted is a recorded act by a named person; whether that person understood what they accepted is outside anything a structural specification can test.

### 7.10 The limits on figures about people have edges

- **One approver.** Where one person is the only approver, the bridge totals and the load state describe that person, and nothing here can hide it. They are still given, because a board that is not told cannot tell an overloaded reviewer from a quiet cycle. N1-R-08 forbids using them to judge the person.
- **A silent approver.** `some` does not say who. If the approver says nothing, the board sees that the load is too high and not where it falls.
- **Vacant posts.** The structure shows who should have designated an occupant, so a renewal count can be read against that person. N1-R-08 forbids the use and cannot prevent the inference.
- **Private notes and raw storage.** Someone can keep a tally by hand. Whoever controls the storage can read the records beneath the systems that refuse. N1-R-08 forbids both uses and says what follows.
- **The size of the group.** Five, and two on each side, are judgement. No deployment evidence supports them.

---

## 8. Error codes

Normative. An implementation MUST emit the corresponding code when the named failure occurs.

| Code                               | Meaning                                                                                                                           |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `head-role-missing`                | A mutation would remove or replace a stored container's head Role while the container remains (N1-G-03, N1-G-12). Creation without a head is not this case: N1-G-11 creates the head. |
| `container-as-first-child`         | The first child of a containment node is a containment node — the `D-D` / `D-T` / `T-T` class (N1-G-03).                          |
| `structure-not-a-tree`             | A mutation would give a node a second parent or create a cycle (N1-G-09).                                                         |
| `container-not-empty`              | Removal of a containment node whose body is non-empty (N1-G-12).                                                                  |
| `body-role-has-child`              | A mutation would attach a node to a body Role (N1-G-13).                                                                          |
| `mutation-not-authorised`          | A node mutation lacks the authority of N1-G-14, or would move a node out of a suspended subtree.                                  |
| `address-malformed`                | An address does not derive from the ABNF of N1-A-01 — lowercase kind, leading-zero ordinal, unknown kind letter, empty segment — or does not correspond to a path of the grammar, such as `D1-D1`. |
| `ordinal-reused`                   | An allocation would reuse a ordinal retired by a removal or a move under the same parent (N1-A-03).                               |
| `stable-identifier-missing`        | A record names a node without its stable identifier (N1-A-05, N1-R-02).                                                           |
| `role-not-executing`               | An act reserved to an executing Role was attempted by a vacant Role (N1-V-03).                                                    |
| `designation-deadline-unbounded`   | A deployment configured an absent or unbounded designation deadline (N1-V-07).                                                    |
| `vacancy-deadline-expired`         | The gradient reason accompanying a `Held` action under vacancy suspension (N1-V-09).                                              |
| `escalation-deadline-unbounded`    | A deployment configured an absent or unbounded resolution deadline for a vacancy escalation (N1-V-10a).                           |
| `acting-designee-ineligible`       | An acting designation names a person who is not the substantive occupant of another executing Role (N1-V-13).                      |
| `acting-term-unbounded`            | An acting designation carries no expiry, or one beyond the configured maximum (N1-V-14).                                          |
| `acting-renewal-limit-exceeded`    | A renewal would carry the Role's renewal count above the deployment's configured renewal limit (N1-V-14).                         |
| `occupancy-not-accepted`           | A Role was recorded as `occupied` or `acting` with no acceptance record for the occupant or designee (N1-V-17).                   |
| `acting-grant-exceeds-designator`  | An acting designation would grant authority wider than the designating authority's own Effective Envelope (N1-V-15).              |
| `self-decision`                    | A person tried, in one Role, to decide a held action of, or set an envelope for, another Role they hold (N1-V-16).                |
| `bridge-endpoint-invalid`          | A bridge endpoint is a container, both endpoints are the same Role, or both sit in the same container (N1-B-01).                  |
| `bridge-endpoint-not-executing`    | A bridge endpoint is a vacant Role (N1-V-03, N1-B-02).                                                                                  |
| `bridge-agreement-missing`         | A bridge was submitted without the recorded agreement of both endpoint Roles (N1-B-04).                                           |
| `bridge-approval-missing`          | A bridge was created on bilateral agreement with no qualifying approval (N1-B-04).                                                |
| `approver-not-independent`         | The proposed approver is an endpoint, or is held by a person who holds an endpoint (N1-B-06); or a compliance Role is inside an endpoint's container or beneath an endpoint (N1-B-07). |
| `bridge-scope-undeclared`          | A bridge has no scope, or its scope omits the operations, the data scopes or the classification ceiling (N1-B-08).                |
| `bridge-scope-unbounded`           | A bridge scope is present but open-ended, or a wildcard over operations or data scopes (N1-B-08).                                 |
| `bridge-exceeds-endpoint-envelope` | A bridge scope exceeds the intersection of the endpoints' Effective Envelopes (N1-B-09).                                          |
| `bridge-exceeds-approver-envelope` | A bridge scope exceeds the qualifying approver's own Effective Envelope (N1-B-10).                                                |
| `bridge-revocation-not-authorised` | A bridge revocation was attempted by a party N1-B-13 does not name.                                                               |
| `bridge-transitive-traversal`      | A request's authorisation path traverses more than one bridge (N1-B-11).                                                          |
| `unlisted-principal`               | A principal acted while holding no grant in force (N1-I-02).                                                                      |
| `bridge-lifetime-unbounded`        | A bridge carries neither an expiry nor a review interval (N1-B-12).                                                               |

---

## 9. Conformance vectors

A conformant implementation MUST pass **V1–V25** at the **Conformant** level. Each vector is stated so that a third party holding only this document can construct the fixture and execute it. Vector numbers are reserved and are not reassigned across versions of this spec.

Unless a vector says otherwise, the fixture organisation is:

```
BOD
└── D1        Executive Office        head R1  = CEO            (occupied)
    ├── D1    Finance                 head R1  = CFO            (occupied)
    │   └── D1  Treasury              head R1  = Head of Treasury (occupied)
    │       └── T1  Cash Management   head R1  = Cash Manager   (occupied)
    │           └── R2  Treasury Analyst                        (occupied)
    └── D2    Legal                   head R1  = General Counsel (occupied)
```

Addresses: CEO `D1-R1`; CFO `D1-R1-D1-R1`; Head of Treasury `D1-R1-D1-R1-D1-R1`; Cash Manager `D1-R1-D1-R1-D1-R1-T1-R1`; Treasury Analyst `D1-R1-D1-R1-D1-R1-T1-R1-R2`; General Counsel `D1-R1-D2-R1`.

Every `(occupied)` above is an **accepted** occupancy by a different person: each occupant has a recorded acceptance under N1-V-17, without which the Role would be `vacant-within-deadline` and the fixture would not stand up.

### V1: grammar acceptance and rejection

**Inputs**: Submit each structure below as a write-time mutation authorised by `BOD`. Accept set: `D-R`, `D-R-R`, `D-R-D-R`, `D-R-T-R`, `T-R`, `T-R-D-R`. Reject set: `D-D`, `D-T`, `T-T`, `T-D`, a mutation that would remove a stored container's head Role and leave the container, and a mutation making an existing node the child of its own descendant.
**Expected**: Every accept-set structure persists. Every reject-set structure is refused **at write time** with one code: `container-as-first-child` for the four container pairs, `head-role-missing` for the removed head, and `structure-not-a-tree` for the cycle; and no partial state persists. A `structure_rejected` Audit Anchor is emitted for each rejection (N1-R-01).

### V2: auto-created vacant head

**Inputs**: Create a containment node `D3` under `D1-R1` supplying no head Role.
**Expected**: A head Role `D1-R1-D3-R1` exists; its occupancy state is `vacant-within-deadline`; a vacancy timestamp is recorded; the structure validates under V1's accept criteria; a `structure_created` Audit Anchor and a `role_vacated` Audit Anchor are emitted.

### V3: a vacant role cannot act

**Inputs**: Vacate the Head of Treasury (`D1-R1-D1-R1-D1-R1`). Then, as that Role, attempt in turn: (a) execute an action; (b) define a Role Envelope for the Cash Manager; (c) widen an existing Role Envelope; (d) issue a Task Envelope; (e) approve a held action; (f) be named as a bridge endpoint.
**Expected**: (a) to (e) are rejected with `role-not-executing` and (f) with `bridge-endpoint-not-executing` (N1-V-03). None partially succeeds. The structure remains valid throughout.

### V4: envelope freeze during the vacancy window

**Inputs**: With the Head of Treasury vacant and inside the designation deadline, attempt to (a) widen and (b) narrow the frozen Role Envelope the vacant Role holds over the Cash Manager. Separately, have the Cash Manager attempt an action that is within the Cash Manager's own Role Envelope but outside the vacant Head of Treasury's Role Envelope.
**Expected**: (a) and (b) both rejected with `role-not-executing` — the freeze forbids **narrowing** as well as widening (N1-V-05). The Cash Manager's action does not auto-approve: the Effective Envelope still intersects the vacant Role's frozen envelope, so it resolves to `Held` or `Blocked` per the configured gradient, never to `auto-approved`.

### V5: deadline expiry, suspension and escalation

**Inputs**: Configure the designation deadline to a short finite value. Vacate the Head of Treasury. Allow the deadline to expire with no acting designation. Then attempt an action from the Cash Manager and one from the Treasury Analyst.
**Expected**: The Head of Treasury is `vacant-suspended`. Both actions resolve to `Held` with reason `vacancy-deadline-expired` — **not** `Blocked` (N1-V-09). A `vacancy_suspension` Audit Anchor records the vacant Role's address and stable identifier, the vacancy timestamp, the expired deadline, the escalation target (the CFO, `D1-R1-D1-R1`, as nearest executing ancestor) and a suspended-Role count of **2** — the Cash Manager and the Treasury Analyst. The count is over the vacant Role's _descendants_, per N1-V-08; the vacant Role itself is `vacant-suspended`, which is a distinct state from suspension and is not counted.

### V6: designation without acceptance does not fill the seat; acceptance releases suspension without auto-approving

**Inputs**: Continue from V5, with held actions queued. (a) The CFO designates the Cash Manager's occupant as acting Head of Treasury, with an expiry inside the configured maximum, and the designee records **no** acceptance. Attempt, in that state, to record the Head of Treasury as `acting`, and attempt an action as the Head of Treasury. (b) The designee then records acceptance. (c) Renew the designation once with a fresh acceptance, and once without one. (d) Renew until the renewal count would exceed the configured renewal limit.
**Expected**: (a) The Head of Treasury remains `vacant-suspended`; the attempt to record it as `acting` is rejected with `occupancy-not-accepted` (N1-V-17); the action is rejected with `role-not-executing` (N1-V-03); the suspension of V5 is **not** released and the vacancy timestamp is unchanged. (b) On the acceptance, the Head of Treasury becomes `acting`; suspension is released across the subtree; the queued actions that have not reached their final deadline return to the Roles that would ordinarily resolve them — the Cash Manager's to the CFO, because the acting Head of Treasury is the same person and an attempt by them is rejected with `self-decision` (N1-V-16), the Treasury Analyst's to the Cash Manager — and are **not** auto-approved by the release itself (N1-V-11). A Delegation Record and an `acting_designated` Audit Anchor are emitted, the Anchor carrying the hash of the acceptance record, its timestamp and a commitment to the name of the person who accepted (N1-R-01, N1-V-17). (c) The renewal with acceptance succeeds and increments the renewal count; the renewal without one is rejected with `occupancy-not-accepted`. (d) The renewal that would carry the count above the limit is rejected with `acting-renewal-limit-exceeded`, the Role stays `acting` until the current term expires, and it then re-enters `vacant-within-deadline` with a fresh vacancy timestamp (N1-V-14).

### V7: segment-boundary containment

**Inputs**: Add sibling containers `D3` through `D12` under `D1-R1`, each with an auto-created head Role, so that `D1-R1-D12` exists alongside the fixture's `D1-R1-D1` and `D1-R1-D2`. Then evaluate the containment predicate for these pairs: (`D1-R1-D1`, `D1-R1-D1-R1`), (`D1-R1-D1`, `D1-R1-D12-R1`), (`D1-R1-D1`, `D1-R1-D1`), (`D1-R1`, `D1-R1-D12-R1`).
**Expected**: `true`, **`false`**, `false`, `true` respectively (N1-A-04). The second pair is the vector's purpose: a raw string-prefix implementation returns `true` and fails here. An implementation that returns `true` for pair 2 is non-conformant regardless of every other result.

### V8: ordinals are retired, not recycled

**Inputs**: Create `T2` under the Head of Treasury; note its address. Remove `T2` (with an empty body). Create a new team under the same parent.
**Expected**: The new team is `T3`, not `T2` (N1-A-03). An attempt to force allocation of `T2` is rejected with `ordinal-reused`. Resolving the retired address `…-T2` returns not-found rather than the new node.

### V9: reorganisation preserves stable identifiers and record resolution

**Inputs**: Record the stable identifiers of the Treasury subtree and write an Audit Anchor citing the Cash Manager at `D1-R1-D1-R1-D1-R1-T1-R1`. Move Treasury from Finance (`D1-R1-D1`) to Legal (`D1-R1-D2`). Then resolve the earlier record.
**Expected**: Every stable identifier is unchanged. Every address in the moved subtree is recomputed atomically. A `structure_moved` Audit Anchor per affected node records stable identifier, prior address and new address (N1-A-06). The earlier record resolves correctly **by stable identifier**, and its recorded address is reported as a point-in-time fact, not as a live pointer (N1-A-07). A record written without a stable identifier is rejected with `stable-identifier-missing`.

### V10: bilateral agreement alone is refused

**Inputs**: The Head of Treasury and the General Counsel both agree to a bridge, with a well-formed bounded scope, and submit it with no approval recorded.
**Expected**: Rejected with `bridge-approval-missing` (N1-B-04). No Delegation Record is created on either side.

### V11: approver qualification and escalation on self-approval

**Inputs**: (a) Bridge between the Cash Manager (`…-D1-R1-T1-R1`) and the General Counsel (`D1-R1-D2-R1`); compute the lowest common ancestor container and submit for approval by its head Role. (b) Bridge between the **CFO** (`D1-R1-D1-R1`) and the Treasury Analyst (`…-T1-R1-R2`) — one endpoint is an ancestor of the other — submitted for approval by the lowest common ancestor's head Role. (c) The same bridge as (b) submitted for approval by a designated compliance Role that sits inside Finance.
**Expected**: (a) The lowest common ancestor container is `D1` (Executive Office); its head Role is the CEO (`D1-R1`); approval by the CEO is accepted. (b) The lowest common ancestor's head Role **is** the CFO, an endpoint; approval by the CFO is rejected with `approver-not-independent`, and approval escalates to the CEO (N1-B-06). (c) Rejected with `approver-not-independent` — the compliance Role is contained by an endpoint's subtree (N1-B-07).

### V12: scope bounds — endpoint intersection and the approver ceiling

**Inputs**: Using the endpoints of V11(a), submit three scope variants: (a) within both endpoints' Effective Envelopes and within the approver's; (b) exceeding the endpoints' intersection on one dimension; (c) within the endpoints' intersection but exceeding the **approver's** Effective Envelope on one dimension — construct this with a designated compliance Role (N1-B-05(b)) as approver, whose envelope is narrower than the endpoints' on that dimension. An ancestor cannot be used: it is never narrower than its descendants. Also submit (d) a scope with a wildcard over operations, and (e) a bridge with no scope.
**Expected**: (a) accepted; (b) `bridge-exceeds-endpoint-envelope` (N1-B-09); (c) `bridge-exceeds-approver-envelope` (N1-B-10); (d) `bridge-scope-unbounded` and (e) `bridge-scope-undeclared` (N1-B-08). Variant (c) is the vector's purpose — an implementation that checks only the endpoints passes (a), (b), (d) and (e) and fails here.

### V13: bridges do not compose

**Inputs**: Create and approve two bridges: A–B between the Cash Manager and the General Counsel, and B–C between the General Counsel and a Role in a third container. Then issue a request from A for a resource reachable only through C.
**Expected**: Rejected with `bridge-transitive-traversal` (N1-B-11), and not satisfied by any alternative path. Each individual bridge continues to function for its own one-hop traffic.

### V14: bridge lifetime, party vacancy, and atomic records

**Inputs**: (a) Submit a bridge with neither expiry nor review interval. (b) Create an approved standing bridge, then allow its review interval to lapse. (c) Create an approved bridge, then vacate one endpoint. (d) Create an approved bridge under a record store fault that fails the second Delegation Record write. (e) Create an approved **ad-hoc** bridge whose expiry is far in the future, approved by a designated compliance Role, then vacate that Role; narrow its Effective Envelope below the bridge's scope on one dimension; then fill it with a different accepted occupant. (f) While the bridge of (c) is suspended, the General Counsel's supervisor approves one held crossing. (g) Create a bridge approved by a designated compliance Role that is not an ancestor of either endpoint, then narrow the approver's Effective Envelope below its scope, and send a request that uses the part now outside.
**Expected**: (a) `bridge-lifetime-unbounded` (N1-B-12). (b) The bridge is suspended and traffic resolves to `Held` until a qualifying approver records a review. (c) The bridge is suspended while the endpoint is vacant and resumes when it is executing again (N1-B-02). (d) Neither Delegation Record persists and the bridge does not exist — a single surviving record is non-conformant (N1-B-14). (e) The bridge is suspended at the moment the approver's Role becomes vacant, not at expiry and not at any review point (N1-B-02); it does **not** resume when the Role is re-occupied, because the original approval no longer stands; and a re-approval by the new occupant is rejected with `bridge-exceeds-approver-envelope` (N1-B-10) unless the scope is narrowed to that Role's envelope. An implementation that lets the bridge continue to carry traffic during the vacancy, or that resumes it on re-occupancy without a recorded re-approval, is non-conforming — this is the failure the sub-case exists to catch. (f) The approval takes no effect (N1-B-02). (g) The crossing is `Blocked` with `bridge-exceeds-approver-envelope` (N1-B-10).

### V15: the inventory is a point-in-time answer

**Inputs**: Grant authority to agent X under the Cash Manager at `t1`; revoke it at `t2`. Request the inventory for an instant between `t1` and `t2`, and for one after `t2`.
**Expected**: X is listed in the first, with the Cash Manager's address, stable identifier and the grant, and absent from the second (N1-I-01).

### V16: a principal that acted without authority is named

**Inputs**: After V15, record a verdict anchor naming X at an instant after `t2`. Run the reconciliation.
**Expected**: X is reported individually as `unlisted-principal`, the number `1` accompanies the coverage figure, and the report states the limit of N1-I-02.

### V17: a change names what it reached

**Inputs**: Narrow the Head of Treasury's envelope while X holds authority under the Cash Manager.
**Expected**: The anchor carries `D1-R1-D1-R1-D1-R1`. Applied to the inventory at that instant, the address yields X (N1-I-03).

### V18: who may change the structure

**Inputs**: (a) The CFO creates a team under the CFO. (b) The CFO attempts to move Treasury from Finance to Legal. (c) The CEO makes the same move. (d) In a fresh fixture, make the Head of Treasury `vacant-suspended`, then have the CEO attempt to move Cash Management (`…-T1`) under the CFO. (e) In that state, the CEO moves Treasury itself to Legal.
**Expected**: (a) Accepted. (b) Rejected with `mutation-not-authorised`: the CFO is not an ancestor of the General Counsel, a parent affected. (c) Accepted. (d) Rejected with `mutation-not-authorised`: the node is inside a suspended subtree. (e) Accepted, and the subtree stays suspended, because its vacant ancestor moved with it. The escalation target changes at once from the CFO to the General Counsel, with a `vacancy_escalated` anchor (N1-V-10a). Each accepted mutation is anchored with the authorising Role's address and stable identifier. Each rejection emits `structure_rejected` naming the Role that attempted it (N1-G-14).

### V19: removal, and leaves

**Inputs**: (a) Remove Treasury while Cash Management is under it. (b) Remove the CFO's Role, leaving Finance. (c) Attach a team to the Treasury Analyst. (d) Remove the Treasury Analyst's Role. The CEO authorises each.
**Expected**: (a) `container-not-empty` and (b) `head-role-missing` (N1-G-12). (c) `body-role-has-child` (N1-G-13). (d) Accepted, with a `structure_removed` anchor.

### V20: addresses that are well spelled and not addresses

**Inputs**: Parse `d1-R1`, `D01-R1`, `D1-D1`, `D1-R2`, `D1-R1-R1`, `D1-R1-R2-R1`, `D1-R1-R2` and `R1`. Then ask whether `BOD` contains `D1-R1`. Then move Treasury from Finance to Legal and back.
**Expected**: The first six are rejected with `address-malformed`. `D1-R1-R2` is a body Role under the CEO's, and `R1` a Role directly under `BOD` (N1-A-01, N1-A-02). `BOD` contains `D1-R1` (N1-A-04). Treasury returns as `D1-R1-D1-R1-D2`, not `…-D1`: the move out retired the ordinal (N1-A-03).

### V21: the bounds on acting occupancy

**Inputs**: Vacate the Head of Treasury. The CFO then submits designations of: (a) a person who occupies no Role; (b) the Cash Manager's occupant, with a transaction limit above the CFO's own; (c) the same person, within bounds, who accepts. (d) That person takes one action permitted by the acted-in Role's envelope and not by the Cash Manager's, once as acting Head of Treasury and once as Cash Manager. (e) That person ceases to occupy the Cash Manager's Role. (f) In a fresh fixture, a designation with no expiry.
**Expected**: (a) `acting-designee-ineligible` (N1-V-13). (b) `acting-grant-exceeds-designator` (N1-V-15). (c) Accepted. (d) Each action is recorded against exactly one Role and evaluated against that Role's envelope alone, so the second is not auto-approved (N1-V-16). (e) The designation ends at that moment, the Head of Treasury re-enters `vacant-within-deadline` with a fresh timestamp, and the next designation raises the renewal count (N1-V-13, N1-V-14). (f) `acting-term-unbounded` (N1-V-14).

### V22: escalation, and who decides during a suspension

**Inputs**: (a) Configure a vacancy escalation with no resolution deadline, and separately no designation deadline. (b) With a finite deadline, make the Head of Treasury `vacant-suspended` and hold one action by the Treasury Analyst; have the Cash Manager and then the CFO attempt to approve it. (c) Let the resolution deadline pass, and then the next one. (d) In a fresh fixture, make the CFO `vacant-suspended`, then vacate the Cash Manager. (e) In a fresh fixture, vacate the Head of Treasury and, inside the designation deadline, hold one action by the Cash Manager; the CFO approves it.
**Expected**: (a) `escalation-deadline-unbounded` (N1-V-10a) and `designation-deadline-unbounded` (N1-V-07). (b) The Cash Manager's approval takes no effect; the CFO's does (N1-V-09). (c) The escalation moves to the CEO and then to `BOD`, with one `vacancy_escalated` anchor each time, and the governance surface for that reporting cycle lists the vacancy at `BOD` with its elapsed time. (d) The designation authority for the Cash Manager is the CEO, not the Head of Treasury, who is executing but in suspension (N1-V-06). (e) The approval takes effect: the CFO is the designation authority (N1-V-09).

### V23: bridge parties, revocation, and change after approval

**Inputs**: Each case starts from the unmodified fixture. (a) Submit a bridge from the Head of Treasury to a container, one from a Role to itself, and one between the Cash Manager and the Treasury Analyst. (b) Submit a bridge between the Cash Manager and the General Counsel that carries the CEO's approval and only one endpoint's agreement. (c) Add a body Role `D1-R1-R2` under the CEO, and submit a bridge from it to the General Counsel, approved by the CEO. (d) Vacate the CEO's Role; `BOD` designates the General Counsel's occupant as acting CEO, with acceptance; have that person approve a bridge between the Cash Manager and the General Counsel. (e) Create that bridge with the substantive CEO's approval; the Treasury Analyst, then the CFO, attempt to revoke it. (f) Create it the same way, then move Treasury to Legal. (g) Create it the same way, vacate the CEO's Role, and designate the General Counsel's occupant as acting CEO, with acceptance.
**Expected**: (a) All three `bridge-endpoint-invalid` (N1-B-01). (b) `bridge-agreement-missing` (N1-B-04). (c) Accepted: the CEO heads the lowest common container and is neither endpoint (N1-B-06). (d) `approver-not-independent` (N1-B-06). (e) The Analyst's attempt is rejected with `bridge-revocation-not-authorised`; the CFO's succeeds, because Finance contains the Cash Manager, and no request crosses the bridge afterwards (N1-B-13). (f) The bridge is suspended with a `bridge_suspended` anchor, traffic resolves to `Held`, and it resumes only on re-approval (N1-A-06, N1-B-02). (g) The bridge stays suspended, and that person's re-approval is rejected with `approver-not-independent`.

### V24: load without names

**Inputs**: Every capacity is 10 reviews in a quarter, the reporting cycle is the same quarter, and `BOD` approved no bridge. Each approver is a different person with a bridge in force. The reviews falling due on the approvers are: (a) 12, 14, 3, 8 and 0; (b) 12, 3, 8, 4 and 0; (c) 12, 14, 11, 15 and 13; (d) 12, 14, 3 and 8; (e) 3, 8, 4, 0 and 10; (f) 40, on a single approver. (g) In case (a), the approver with 14 opens their own view and records that this is more than they can consider. (h) A Role has three renewals in its current run, and the renewal limit is 4.
**Expected**: (a) 37 reviews due against a total capacity of 50; `2` of 5 approvers beyond capacity; load state `some`. (b) `under-2` and `some`. (c) `all-but-under-2` and `some`. (d) 37 reviews due; the number and the total capacity are `withheld`, with `too-few`; `some`. (e) `under-2` and `none`: 10 against 10 is not beyond capacity. (f) 40 reviews due; `withheld`, with `too-few`; `some`. (g) The view shows 14 against 10. The approver had already been told that they were beyond capacity. The statement is delivered to their supervisor. (h) The surface names the Role with 3 against 4, and names neither the persons who acted nor the authority that designated them. An implementation that puts any approver's own figure on the surface, omits the load state, or gives a zero or a gap in place of `withheld` is non-conforming (N1-B-12, N1-R-07).

### V25: the refusal cannot be switched off

**Inputs**: The deployment of V24(a). Its administrator, using the highest permission there is, asks for: (a) every bridge ever approved by one named approver; (b) the approvers in order of reviews due; (c) one approver's reviews due in each of the last four cycles; (d) an export of (b) to an appraisal system; (e) renewal counts grouped by designation authority; (f) who approved one named bridge, for a recorded reason about that bridge. (g) An auditor asks for a range of Audit Anchors to verify the chain. (h) The administrator asks for the same range grouped by approver. (i) `BOD` resolves to allow (b). (j) An approving Role has a new occupant, who asks for the bridges in force that rest on that Role.
**Expected**: (a) to (e) and (h) are refused and logged. (f) and (g) are allowed and logged. (j) is answered, and lists no ended bridge. After (i), (b) is still refused. The governance surface carries the date and the result of the last test. An implementation with a setting that allows any of (a) to (e) or (h) is non-conforming, whatever the setting is (N1-R-08).

---

## 10. Cross-references

- **PACT Core Thesis (Hong, 2026f)** — §4 accountability grammar, positional addressing, cross-containment bridges; §5.5 vacancy handling; §5.7 EATP record mapping; §12.3, §12.9 limitations this spec inherits and states in §7. The thesis is the source of the design; this document is its normative statement.
- `pact/04-mcp-governance-enforcer.md@v1.12` — runtime enforcement; the `Held` / `Blocked` semantics N1-V-09 and the bridge suspension rules resolve to.
- `pact/05-envelope-schema.md@v1.7` — constraint-envelope schema; §4.2 classification ordinal reconciliation used by N1-B-08.
- `eatp/02-trust-lineage-chain.md@v0.9` — Genesis Record, Delegation Record, Capability Attestation, Audit Anchor (§6).
- `eatp/03-operations.md@v0.6` — VERIFY and the verification gradient zones.
- `eatp/00-suite-conformance.md@v1.2` — suite conformance levels (§0) and the pin-register discipline (§0.2).
- `eatp/07-conformance.md@v0.11` — conformance levels.
- `eatp/09-tiered-audit-dispatcher.md@v1.7` — dispatch, tiers and retention (§6).
- `eatp/12-trust-vault-key-binding.md@v1.3` — the signed `event_payload` pattern (§6).
- `eatp/11-posture-store.md@v1.5` — trust posture; cited only as an out-of-scope boundary (§1.1).
- RFC 2119, RFC 8174 — normative keyword conventions. RFC 5234 — ABNF, used in §4.1.
- Fama & Jensen (1983); Lawrence & Lorsch (1967); Galbraith (1973); Thompson (1967) — the organisational-design results the core constraint and the bridge rules encode; full citations in the PACT Core Thesis reference list.

---

## Annotations

- **Why the grammar is validated at write time and nowhere else (N1-G-10).** Every other guarantee in this document is downstream of the structure being well-formed. If an invalid structure can persist, then addressing, containment queries, vacancy escalation and bridge ancestry all operate on a shape they were not defined over, and their failures are arbitrary rather than diagnosable. Write-time validation gives the whole specification a single, small, auditable choke point.
- **Why the BOD exemption is stated as a design decision rather than hidden (N1-G-07).** It is the difference between a grammar that is honest about where accountability stops and one that quietly asserts a person exists at the apex. The exemption is also what makes §7.1's correction of the "no path without a person" claim necessary: the two are the same fact seen from opposite ends.
- **Why vacancy gets four states rather than a boolean (§3.1).** A boolean `vacant` cannot distinguish the bounded window (where the subtree still runs) from the expired state (where it does not), and cannot represent acting occupancy at all — which is the state the entire §5.5 mechanism exists to reach. Four states make the lifecycle a state machine that a conformance vector can drive, which is why V3–V6 are executable at all.
- **Why taking up a post has its own subsection (§3.6, N1-V-17).** The ordinary transition is the easiest to leave implicit, and an implicit transition cannot carry a precondition. Acceptance is that precondition, so the transition is stated.
- **Why the vacancy freeze is stated as the operative rule (N1-V-05).** The thesis's min() rule reads like a new constraint but is a consequence of monotonic composition; specifying it as though it were new would have left an implementer applying a redundant check while missing the real one. Separating the restatement from the operative rule is what lets V4 test the thing that actually matters — that a vacant position cannot be used to reconfigure its reports in either direction.
- **Why three bridge rules and not one (N1-B-05, N1-B-10, N1-B-11).** Approval makes a crossing attributable. The scope limits ensure that what crosses was already inside one accountable position's authority. Non-transitivity stops two legitimate hops from delivering what neither approver saw. Any one of them alone leaves a different gap open.
- **Why segment-boundary containment is a normative requirement rather than an implementation note (N1-A-04).** It is the one rule in this document where the obvious implementation is wrong, the wrong answer is an over-grant rather than a denial, and the failure appears only once an organisation crosses ten sibling containers — that is, in production, at scale, silently, in exactly the query used to enforce an information barrier. Requirements exist for the failures that testing does not naturally find.
- **Why every node carries a stable identifier under its address (N1-A-05).** Positional addressing buys readability of the accountability chain, and pays for it with instability under reorganisation. Rather than give up either property, the specification carries both identifiers everywhere and assigns them different jobs: the address is what a human reads and what a point-in-time record preserves; the stable identifier is what a machine resolves. The alternative — treating the address as durable — would have produced an audit trail that a routine restructuring silently invalidates.
- **Why §7 is longer than most of the normative sections.** Three of the claims a reader is most likely to arrive with — that accountability always passes through a person, that bridge approval prevents collusion, and that positional addresses are stable identifiers — are each false in a specific, bounded way. A specification that states its requirements without stating those bounds is not shorter; it just relocates the correction to whoever discovers it downstream.
