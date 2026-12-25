# PACT-02: Operating Envelope and Delegation

**Status**: Published; v1.2 amendment (supersedes v1.1)
**Version**: 1.2
**Date**: 2026-12-24
**Supersedes**: v1.1 (2026-12-23), v1.0.1 (2026-12-23), v1.0 (2026-12-23)
**License**: CC BY 4.0
**Editor**: Terrene Foundation Standards Working Group
**Source of record**: PACT Core Thesis (Hong, 2026f) §5 (recursive envelope delegation), §4.2–§4.3 (grammar, addressing), §12.1, §12.3, §12.9(1), §12.9(2), §12.9(5).
**Inherits**: `binding D8 from pact/05-envelope-schema.md@v1.7` (the `force_install` widening primitive and its ancestor-chain bound); `binding N4-9/N4-10 from pact/04-mcp-governance-enforcer.md@v1.12` (single-pass evaluation and held-resume binding); `binding N-suite-4 from eatp/00-suite-conformance.md@v1.2` (fail-closed default); the grammar, addressing, occupancy and vacancy rules of `pact/01-accountability-grammar.md@v1.2`.
**Wire form**: `interoperability/schemas/constraint-envelope.schema.json@v1.1`.

---

## 0. Conventions

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** in this document are to be interpreted as described in RFC 2119 and RFC 8174.

Conformance levels referenced by this spec follow `eatp/07-conformance.md@v0.11`: **Compatible-Legacy**, **Conformant**, **Complete**.

Requirement identifiers in this document carry the prefix `N2-` followed by a cluster tag and a two-digit sequence (`N2-DM-01`, `N2-MT-02`, …). The clusters are `DM` (dimensions and the tightening algebra), `MT` (monotonic tightening), `EE` (Effective Envelope), `WT` (write-time enforcement), `VC` (vacancy), `DG` (degenerate envelopes), `DR` (dereliction detection), `TC` (temporal currency / TOCTOU), and `EB` (emergency bypass).

In this document `BOD` means the organizational root: the board or equivalent apex governance body (thesis §4.2). `BOD` holds the Root Envelope and is not a role. Where a clause makes `BOD` an approver, a recipient or an escalation target, it acts by a recorded resolution that carries its reference, its date and the name of the person who recorded it. The **granting role** for an envelope is the role that sets it: the supervisor of the role it is written for, or `BOD` for a role that reports to `BOD`. The **nearest occupied ancestor** of a role is the closest role above it with a substantive or acting occupant, or `BOD` where there is none. An acting or substantive occupant counts only once acceptance is recorded (`pact/01-accountability-grammar.md@v1.2` `N1-V-17`).

### 0.1 Currency of citations

Every cross-spec version pin below was read from the cited file's own `**Version**` header on **2026-12-25**, by enumerating `{eatp,pact,interoperability}/*.md`. The pins are: `eatp/00@v1.2`, `eatp/02@v0.9`, `eatp/03@v0.6`, `eatp/07@v0.11`, `eatp/08@v1.5`, `eatp/09@v1.7`, `eatp/11@v1.5`, `pact/01@v1.2`, `pact/04@v1.12`, `pact/05@v1.7`, `interoperability/02@v1.6`, and schema `constraint-envelope.schema.json@v1.1` (from its `$id`, `…/constraint-envelope/v1.1`).

### 0.2 Pin register

Cross-spec citations in this document whose pinned version diverges from the cited spec's current version, with the review that put each one there. Required by `eatp/00-suite-conformance.md@v1.2` §3.4. **`Reviewed against` is the version actually read when reaching the verdict** — a hold expires when the cited spec moves past it, so a hold is re-earned at each amendment, never inherited.

_No divergent pin: every cross-spec citation in this document is pinned to the cited spec's current version as measured on 2026-12-24 (§0.1)._

_Five pins moved on 2026-12-23, after publication: `eatp/03` to v0.4, `eatp/07` to v0.6, `eatp/11` to v1.2, `pact/04` to v1.6 and `pact/05` to v1.3. **Reviewed against** those versions. **Basis:** `eatp/11` v1.2 lets a posture fall when its evidence ends. Posture is not one of the mutations that advance the structure epoch (`N2-TC-02`), so the check of `N2-TC-05` does not detect such a fall and gives no protection against it. The protection is in `pact/04` v1.6 N4-19, which a cached envelope must satisfy as well (§10.5). N4-9 and N4-30, which are inherited here, are unchanged. N4-10 now also re-holds an approved action when the evidence behind a posture has ended or a skill's binding is suspended; `N2-EE-05` point 4 restates N4-10 and is brought into line by v1.0.1 (§0.3). Also unchanged are D8 and the N7-C, N7-S and N7-Y rules of `pact/05`. `pact/05` v1.3 suspends a skill's binding while a posture is below its floor, which can only narrow what this spec computes. `eatp/03` and `eatp/07` add a pointer only._

_`eatp/00-suite-conformance.md` re-pinned `@v1.0.1` → `@v1.0.2` on 2026-12-23. **Reviewed against** v1.0.2, which changes N-suite-7 (§2.6) only. **Basis:** this spec cites N-suite-4 (§2.7) and the rules of §3.3 and §3.4, which are unchanged. Suffix-only._

_`pact/01-accountability-grammar.md` re-pinned `@v1.0` → `@v1.1` on 2026-12-23. **Reviewed against** v1.1, which gives its anchors profiles (§6.2) and carries names as commitments (N1-R-02, N1-V-17). **Basis:** N1-V-17 now adds a random value to the acceptance record; that an occupant counts only once acceptance is recorded is unchanged, and §0 relies on nothing else. N1-A-05, N1-V-05, N1-V-09, N1-V-10, N1-V-10a and N1-V-16 are unchanged. §6 of that spec, which §13.2 follows for carriage, now rests on `eatp/02` B-5 and B-7, and so does §13.2.1._

_`pact/04-mcp-governance-enforcer.md` re-pinned `@v1.6` → `@v1.7` on 2026-12-23. **Reviewed against** v1.7, which adds a reason code to N4-21 (`content_hash_key_unavailable`, `Blocked` in every `FailureMode`), keyed hashes (N4-39 to N4-42), profiles (§6.3, B-8) and two tier rules (N4-8a, N4-11). **Basis:** N4-9, N4-34 to N4-37 and the eviction events of N4-19 are unchanged; N4-19 now matches a subtype under both its names. N4-10 and N4-38 say that a refused confirmation does not end the hold, and `N2-EE-05` point 4 says nothing to the contrary. N4-30 now holds the basis of `N2-TC-01` on the verdict anchor (A5). The hold rate of §9.2 counts only holds that name a dimension. The new cause is always `Blocked`, so it adds no hold._

_`pact/05-envelope-schema.md` re-pinned `@v1.3` → `@v1.4` on 2026-12-23. **Reviewed against** v1.4, which gives its anchors profiles (§6.6.1), records a call to a server without an envelope by its verdict anchor (N7-T-03) and records a fixed acknowledgement marker (N7-FI-03). **Basis:** D8 (N7-FI-01, N7-FI-02), N7-C-02, N7-C-04, N7-S-01, N7-S-03, N7-Y-02, N7-Y-03 and N7-FI-06 are unchanged. The signing rule of §6.6 is unchanged; its anchor profiles include `pact_envelope_modified`, which §13.2.1 cites._

_`eatp/09-tiered-audit-dispatcher.md` re-pinned `@v1.2` → `@v1.3` on 2026-12-23. **Reviewed against** v1.3, which adds the kept `DispatchReceipt` and the signed-tier check (§3.2), `prior_anchor_hash` on a purge (§4.3), profiles (§4.4), the Merkle construction (§5.2) and clauses 7 to 9 of N9-X-03. **Basis:** the tier set and retention of §4.1 are unchanged for every anchor this spec originates. §4.4 of that spec carries `affected_subtree` for a Delegation Record that changes an envelope, as §13.2.1 needs._

_`eatp/08-algorithm-identifier.md` re-pinned `@v1.1.1` → `@v1.2` on 2026-12-23. **Reviewed against** v1.2, which amends D1 (§3.4: an anchor carrying `record_format` is hashed as `eatp/02` B-7(b-bis) states) and exempts anchors already in a chain from re-signing (§7.3). **Basis:** cited for the signing of envelope records, which are not Audit Anchors, so §3.4 as amended does not apply to them. D3 is unchanged._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.3` → `@v0.4` on 2026-12-23. **Reviewed against** v0.4, which fixes the signed layout of an Audit Anchor in Element 5 (B-0 to B-7) and closes its signed members to unlisted ones. **Basis:** the delegation lineage of Element 2, half of the ancestor chain of D8, is unchanged. Element 5 is followed in §13.2.1._

_`eatp/03-operations.md` re-pinned `@v0.4` → `@v0.5` on 2026-12-23. **Reviewed against** v0.5, which adds profiles for three Audit Anchors under AUDIT and has a human override cite its justification by reference. **Basis:** VERIFY and its gradient are unchanged._

_`eatp/11-posture-store.md` re-pinned `@v1.2` → `@v1.3` on 2026-12-23. **Reviewed against** v1.3, which gives the posture anchors a fixed layout (§6.5), makes `reason` a code (N3-T-01) and forbids new identifiers that contain `@` (N3-R-04). **Basis:** cited for posture transitions as an eviction event of N4-19. The event is unchanged; only its record has a new layout._

_`interoperability/02-mcp-transports.md` re-pinned `@v1.2` → `@v1.3` on 2026-12-23. **Reviewed against** v1.3, which names the unsigned member that carries the transport tag and maps N4, V1 and V2 to the new anchor layout (N4). **Basis:** cited as the transport surface beneath the runtime layer. The hook surface (N2) is unchanged._

_`eatp/00-suite-conformance.md` re-pinned `@v1.0.2` → `@v1.1` on 2026-12-23. **Reviewed against** v1.1, which restates D1 and D7 as amended (§2.2, §2.7) and notes where `alg_id` sits in substrate framing (§2.1). **Basis:** **N-suite-4 (§2.7) is affected**, by a cause that is always `Blocked`. `N2-WT-03` already refuses every write it cannot check, with no `Held` or `FailAudited` form, so nothing here changes. §3.3 and §3.4 keep their rules._

_`eatp/07-conformance.md` re-pinned `@v0.6` → `@v0.7` on 2026-12-23. **Reviewed against** v0.7, which excludes an Audit Anchor already in a chain from automatic re-signing and names all nine clauses of N9-X-03. **Basis:** this spec cites it for the names of the conformance levels, which are unchanged._

_`pact/04-mcp-governance-enforcer.md` re-pinned `@v1.7` → `@v1.7.1` on 2026-12-23. **Reviewed against** v1.7.1, which rewords one sentence of N4-21 and corrects one basis in its own §0.2. **Basis:** N4-9, N4-10, N4-19, N4-30 and N4-34 to N4-38 are unchanged. The sentence reworded in N4-21 now says that a confirmation still fails closed, which `N2-EE-05` point 4 already assumes._

_`eatp/09-tiered-audit-dispatcher.md` re-pinned `@v1.3` → `@v1.4` on 2026-12-23. **Reviewed against** v1.4, which fixes the signed form of a `DispatchReceipt` (N9-D-06), refuses a second dispatch of the same signed anchor where it carries `record_format` (N9-D-07), allows a `null` range on `tier_compacted` and `tier_purged` (§4.4), and extends N9-X-01 and N9-X-03 (keys, markers, purge receipts, head proofs, evidence lines and the end of an export). **Basis:** the tier set and retention of §4.1 and the `affected_subtree` member of §4.4 are unchanged._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.4` → `@v0.5` on 2026-12-23. **Reviewed against** v0.5, which bars an old-form anchor from a tier that has ever accepted its emitter's adoption anchor, says whose an earlier anchor is, has every adoption marker exported, and says which positions a verifier reports as `position-unproven` (B-0b). **Basis:** the delegation lineage of Element 2 and the layout that §13.2.1 follows are unchanged._

_`eatp/00-suite-conformance.md` re-pinned `@v1.1` → `@v1.1.1` on 2026-12-23. **Reviewed against** v1.1.1, which rewords one sentence of §2.7. **Basis:** N-suite-4 (§2.7) permits and refuses what it did before. §3.3 and §3.4 keep their rules._

_`eatp/07-conformance.md` re-pinned `@v0.7` → `@v0.8` on 2026-12-23. **Reviewed against** v0.8, which extends the Level-2 and Level-3 export bullets to match N9-X-03. **Basis:** this spec cites it for the names of the conformance levels, which are unchanged._

_`pact/05-envelope-schema.md` re-pinned `@v1.4` → `@v1.5` on 2026-12-24. **Reviewed against** v1.5, which refuses an install whose envelopes cannot be read or are not in force (N7-V-06), gives each refusal one code (N7-V-07), and says how a refused upgrade is recorded (§6.7). **Basis:** D8 (N7-FI-01, N7-FI-02), N7-C-02, N7-C-04, N7-S-01, N7-Y-02, N7-Y-03, N7-FI-06 and the signing rule of §6.6 are unchanged. N7-S-03 still requires a reverse-DNS key, and now names the code of the refusal. N7-V-06 applies N2-EE-01a at install as it stands. The profile of `pact_envelope_modified`, which §13.2.1 cites, is unchanged._

_`pact/04-mcp-governance-enforcer.md` re-pinned `@v1.7.1` → `@v1.8` on 2026-12-24. **Reviewed against** v1.8, which adds N4-43, on the blocks that `pact/07` requires, and says that the list of N4-21 covers unavailability only. **Basis:** N4-9, N4-19 and N4-34 to N4-38 are unchanged. N4-10 and N4-30 each gain one case, only for a deployment that has adopted `pact/07`. In it an approval is refused and `gradient_owner` is `null`. `N2-EE-05` point 4 and N2-EB-02 stand, because no confirmation is allowed that they refuse._

_`eatp/09-tiered-audit-dispatcher.md` re-pinned `@v1.4` → `@v1.5` on 2026-12-24. **Reviewed against** v1.5, which names under `delegation` in §4.1 the access decisions that `pact/03` N3P-B-07 sends there, and excepts them from `verify`. v1.5 also fixes the compacted block (N9-R-03), says what a replaced dispatcher key still proves (N9-G-05), and extends clauses 3 to 5 of N9-X-03. **Basis:** the tier set and retention of §4.1 and the `affected_subtree` member of §4.4 are unchanged._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.5` → `@v0.6` on 2026-12-24. **Reviewed against** v0.6, which lists `pact/03`, `pact/06`, `pact/07` and the new versions of `eatp/09` and `pact/04` in the table after B-0, points to the new profiles, lets type `c` commit to another value where a profile says so, and amends B-0b for compacted runs and for emitters whose anchors one dispatcher key signs. **Basis:** the delegation lineage of Element 2 and the layout that §13.2.1 follows are unchanged._

_`eatp/08-algorithm-identifier.md` re-pinned `@v1.2` → `@v1.3` on 2026-12-24. **Reviewed against** v1.3, which accepts an implicit-v1 record at the start of a chain that has since moved to `alg_id` (D2a, §4.1 condition 3), and says how "previously" is judged in D2b and D2d. **Basis:** this spec cites signing and the canonical form (D1, D3), which are unchanged._

_`eatp/00-suite-conformance.md` re-pinned `@v1.1.1` → `@v1.2` on 2026-12-24. **Reviewed against** v1.2, which restates N-suite-3 (§2.3) after D2a changed. **Basis:** N-suite-4 (§2.7), §3.3 and §3.4 are unchanged._

_`eatp/07-conformance.md` re-pinned `@v0.8` → `@v0.9` on 2026-12-24. **Reviewed against** v0.9, which extends the Level-2 and Level-3 export bullets to match N9-X-03. **Basis:** this spec cites it for the names of the conformance levels, which are unchanged._

_`pact/01-accountability-grammar.md` re-pinned `@v1.1` → `@v1.2` on 2026-12-24. **Reviewed against** v1.2, which reports bridge load in totals and shows one approver's counts to that approver alone (N1-B-12, N1-R-05, N1-R-07), and has the systems refuse a list, ranking, series or export by person (N1-R-08). **Basis:** N1-A-05, N1-G-07a, N1-I-03, N1-R-02, N1-V-05, N1-V-09, N1-V-10, N1-V-10a, N1-V-16, N1-V-17 and the carriage rules of §6 are unchanged._

_`pact/05-envelope-schema.md` re-pinned `@v1.5` → `@v1.6` on 2026-12-24. **Reviewed against** v1.6, which changes what the force-install ledger answers (N7-FI-05) and ends an expired `force_install` grant even where the envelopes cannot be read (N7-FI-06, item 4). **Basis:** D8 (N7-FI-01, N7-FI-02), N7-C-02, N7-C-04, N7-S-01, N7-S-03, N7-Y-02, N7-Y-03 and the signing rule of §6.6 are unchanged. N7-FI-06 is **changed**. This spec cites it for an expiry that a deterministic mechanism enforces, and that still holds: item 4 ends the wider grant at the timestamp in every case. The profile of `pact_envelope_modified`, which §13.2.1 cites, is unchanged._

_`eatp/03-operations.md` re-pinned `@v0.5` → `@v0.6` on 2026-12-24. **Reviewed against** v0.6, which stops a pattern of behavior from lowering the posture of a principal known to be a person (*Posture Transition Triggers*). **Basis:** cited for VERIFY and the verification gradient, which are unchanged._

_`eatp/08-algorithm-identifier.md` re-pinned `@v1.3` → `@v1.4` on 2026-12-24. **Reviewed against** v1.4, which does not count a witness run by the Foundation for an adoption or first-v2 marker (D2c, §4.3). **Basis:** this spec takes the signing and the canonical form of envelope records from D1 and D3, through `pact/05` §6.6. Both are unchanged._

_`eatp/09-tiered-audit-dispatcher.md` re-pinned `@v1.5` → `@v1.6` on 2026-12-24. **Reviewed against** v1.6, which does not count a witness run by the Foundation as the external witness, and has a Complete dispatcher say who runs each witness (N9-G-06). **Basis:** the tiers and retention of §4.1, N9-D-02 and the profile of `delegation_recorded` (§4.4) are unchanged. This spec leaves witnessing to that one._

_`eatp/11-posture-store.md` re-pinned `@v1.3` → `@v1.4` on 2026-12-24. **Reviewed against** v1.4, which refuses a person's posture history to others (N3-S-09), limits evidence about a person (N3-S-10) and treats a principal as a person until it is shown to be software (N3-S-11). **Basis:** cited for a posture transition as an eviction event of `pact/04` N4-19. A transition still has its anchor (N3-A-01), and limits on who reads a history do not touch the event._

_`pact/04-mcp-governance-enforcer.md` re-pinned `@v1.8` → `@v1.9` on 2026-12-24. **Reviewed against** v1.9, which refuses a skill's action in every `FailureMode` where its forced install has expired and cannot be reconciled (N4-25), and has the cache check that expiry at every lookup (N4-19). **Basis:** N4-9, N4-10, N4-30 and N4-34 to N4-38 are unchanged. N4-19 is **changed**: every forced install that widened a cached envelope is now checked at lookup. That agrees with `N2-MT-06`, under which such a widening can expire, and the epoch check of `N2-TC-05` still applies beside it (§10.5). The change to N4-25 permits nothing outside `E_eff`._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.6` → `@v0.7` on 2026-12-25. **Reviewed against** v0.7, which says how an anchor's signature is made and written (B-7(i)) and what `lineage_hash` covers (B-7(j)), and closes the signed members of Genesis, Delegation, Constraint Envelope and Capability Attestation records that carry its new format marker (LR-1 to LR-7). **Basis:** the delegation lineage of Element 2 and the layout that §13.2.1 follows are unchanged. A marked Constraint Envelope (LR-2) has the members of the envelope schema that this spec uses, and adds `alg_id`, `type` and `record_format`. Both refuse a `null` value, and the dimensions and their meaning are the same._

_`eatp/07-conformance.md` re-pinned `@v0.9` → `@v0.10` on 2026-12-25. **Reviewed against** v0.10, which names SIG-1 to SIG-5 of `eatp/08`, and B-7(j) and the format marker of `eatp/02`, at Levels 1 and 2. **Basis:** this spec cites it for the names of the conformance levels, which are unchanged._

_`eatp/08-algorithm-identifier.md` re-pinned `@v1.4` → `@v1.5` on 2026-12-25. **Reviewed against** v1.5, which says what an Ed25519 signature covers, how it is checked and how it is written (§3.5, SIG-1 to SIG-5), adds three error codes and vectors V10 to V12, and has D2a read the date of a Genesis Record from `created`. **Basis:** D1 and D3, through which `pact/05` §6.6 signs an envelope record, are unchanged. N2-WT-03 has a writer verify that signature. SIG-1 and SIG-2 now apply. SIG-3 is required on a marked record and recommended on any other._

_`eatp/09-tiered-audit-dispatcher.md` re-pinned `@v1.6` → `@v1.7` on 2026-12-25. **Reviewed against** v1.7, which applies the signature rules of `eatp/08` §3.5 to receipts and global anchors (§3.2, §5.2), lets an export carry the lineage object (N9-X-01) and adds V13. **Basis:** the tiers and retention of §4.1, N9-D-02 and the profile of `delegation_recorded` (§4.4) are unchanged._

_`eatp/11-posture-store.md` re-pinned `@v1.4` → `@v1.5` on 2026-12-25. **Reviewed against** v1.5, which has N3-A-02 take the lineage hash of an anchor that carries `record_format` from `eatp/02` B-7(j). **Basis:** cited for a posture transition as an eviction event of `pact/04` N4-19. A transition still has its anchor (N3-A-01)._

_`pact/05-envelope-schema.md` re-pinned `@v1.6` → `@v1.7` on 2026-12-25. **Reviewed against** v1.7, which has a tool that issues or compiles an envelope refuse a limit name that the schema does not define (N7-S-04), limits N7-Y-01 to extension keys, and says whom a change to an ancestor's envelope reaches (§6.6.1). **Basis:** three clauses here are **affected in substance** by N7-S-04. `N2-DM-08`: a member with no reverse-DNS prefix that the schema does not define is now refused first, with `envelope-member-unrecognized`, and the checks of `kind` and polarity follow for a prefixed key. `N2-WT-01a`: a tightening write still commits where the stored version already has such a member. The member stays as it is and is shown to the writer. `N2-WT-05`: the Delegation Record for that write is not refused for it either. Every other write, and a new Task Envelope, is refused. The three clauses stand as written. N7-S-03 is changed only in its example of a prefix. D8 (N7-FI-01, N7-FI-02), N7-FI-06, N7-C-02, N7-C-04, N7-S-01, N7-Y-02, N7-Y-03, the signing rule of §6.6 and the profile of `pact_envelope_modified` are unchanged. §6.6.1 now reads `affected_subtree` (§13.2.1) and `N2-EB-01a` as they stand._

_`pact/04-mcp-governance-enforcer.md` re-pinned `@v1.9` → `@v1.10` on 2026-12-25. **Reviewed against** v1.10, which defines invalidation events as the list in item 2 of N4-19 and cites version 1.1 of the hook contract. **Basis:** N4-19 is changed in wording only: the events that §10.5 calls invalidation events now have that name there, and the list is the same. N4-9, N4-10, N4-30, N4-34 to N4-38 and §5.1 are unchanged._

_`interoperability/02-mcp-transports.md` re-pinned `@v1.3` → `@v1.4` on 2026-12-25. **Reviewed against** v1.4, which requires a Capability Attestation, and proof of possession, when a Streamable HTTP or legacy SSE connection opens (N7), and cites version 1.1 of the hook contract. **Basis:** cited as the transport surface that the runtime layer composes with. N7 settles who is calling before a call reaches that layer. No clause here states how a caller is identified, and N1 to N6 are unchanged._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.7` → `@v0.8` on 2026-12-25. **Reviewed against** v0.8, which fixes the form in which a party proves that it holds a key (KP-1 to KP-6), has a delegator obtain that proof before it names a new key in a marked delegation (KP-5), lets `delegate_key` name the key of an agent that signs only such proofs, and says who may issue a Capability Attestation for an agent (LR-7, *Who may attest*). **Basis:** `N2-WT-05` is **affected in substance**: where the Delegation Record that it requires is marked and names a key new to the delegator, the delegate's proof comes first (KP-5). `N2-WT-01a` stands, because no tightening write waits for a proof. Where the delegator has once accepted a proof of the key for this delegate, it needs none. Where that key was replaced, or may be lost or stolen, or the key was never proven, the delegator tightens at once with a Delegation Record whose `delegate_key` is `null`, which needs no proof, and names a new key in a later one. The delegation lineage of Element 2 and the layout that §13.2.1 follows are unchanged._

_`eatp/07-conformance.md` re-pinned `@v0.10` → `@v0.11` on 2026-12-25. **Reviewed against** v0.11, which has Level 1 make and check possession proofs as `eatp/02` KP-1 to KP-5 state, and has Levels 1 and 2 apply *Who may attest* of its LR-7. **Basis:** this spec cites it for the names of the conformance levels, which are unchanged._

_`interoperability/02-mcp-transports.md` re-pinned `@v1.4` → `@v1.5` on 2026-12-25. **Reviewed against** v1.5, which fixes the form of the caller's proof, has every request carry the attestation and a proof of its own, and says which attestations and agents a server accepts (N7, V7, V8). **Basis:** cited as the transport surface that the runtime layer composes with. No clause here states how a caller is identified, and N1 to N6 are unchanged._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.8` → `@v0.9` on 2026-12-25. **Reviewed against** v0.9, which lists the profile of `caller_refusals` and the new versions of `eatp/06`, `pact/04` and `interoperability/02` in the table after B-0 and under *Profiles*. **Basis:** the delegation lineage of Element 2, KP-5 and the layout that §13.2.1 follows are unchanged._

_`pact/04-mcp-governance-enforcer.md` re-pinned `@v1.10` → `@v1.11` on 2026-12-25. **Reviewed against** v1.11, which has the client's answers and the messages of a server on stdio evaluated (N4-3, §4.2), adds the value `input_required` of `result_status` (N4-11), has a kept result checked each time it is given (N4-14), and has an approval recorded only after the transport has answered (N4-10). **Basis:** N2-DR-06 and N2-DR-07 are **affected in substance**. On MCP 2026-07-28 a call in which the server asks the client something is a new call for each answer, with a verdict of its own. Each counts, so a supervisor whose tools ask many questions shows a lower hold rate. The indicators are read with that in mind, and no figure is redefined. N4-9, N4-19 and N4-34 to N4-38 are unchanged. N4-10 re-holds as before, and only the moment at which an approval is recorded moves. The later check of N4-14 uses the envelope already recorded, so point 4 of `N2-EE-05` stands and nothing is recomputed._

_`interoperability/02-mcp-transports.md` re-pinned `@v1.5` → `@v1.6` on 2026-12-25. **Reviewed against** v1.6, which reads MCP at revision 2026-07-28, says when a call counts as interrupted (N6), what the caller receives (N8) and how refused callers are counted (N9), and requires stdio only of a server that a client starts (N1). **Basis:** cited as the transport surface that the runtime layer composes with. No clause here depends on a transport, a session or an error code._

_`pact/04-mcp-governance-enforcer.md` re-pinned `@v1.11` → `@v1.12` on 2026-12-25. **Reviewed against** v1.12, which lets a deployment limit the open holds of each agent (N4-44, `hold_limit_reached`) and recommends that the person who decides is told when another call of the same agent is equal (§10.3). **Basis:** N2-DR-06 and N2-DR-07 are **affected in substance** where a deployment sets the limit. A refusal under N4-44 has no `gradient_owner` and enters neither figure, so `H(S)` is lower and `A(S)` higher than without the limit. An action in N2-DR-06 and N2-DR-07 is one governed action as N6T-C-03 counts it (`pact/06` v1.2). This replaces the statement in the record for v1.11 that each verdict counts. N4-9, N4-10, N4-19 and N4-34 to N4-38 are unchanged._

### 0.3 Errata summary (v1.0.1)

A PATCH erratum. It originates no requirement and changes no conformance vector of this specification.

| Erratum | Defect in v1.0 | Resolution in v1.0.1 |
| --- | --- | --- |
| **E1** (held-action resume restated too narrowly) | `N2-EE-05` point 4 listed the only cases in which an approved action is re-Held, and said that otherwise it runs under the captured envelope. `pact/04` v1.6 N4-10 adds two: the evidence behind a posture has ended, and a skill's binding is suspended. Read together, the two specifications contradicted each other. | Point 4 names both cases and defers to N4-10. The reason code `rehold-outside-envelope` covers them too. PACT-04 vector V21 tests them. |

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). The one published specification that cites this one is `pact/04-mcp-governance-enforcer.md`. `N2-EB-02` is unchanged.

### 0.4 Amendment summary (v1.1)

A MINOR amendment, released with the Audit Anchor layout `eatp-record-1` of `eatp/02-trust-lineage-chain.md` v0.4. It
adds requirements, so an implementation built to v1.0.1 must change.

| Change | Gap in v1.0.1 | Resolution in v1.1 |
| --- | --- | --- |
| **A1** (profiles and names) | §13.2 named the anchors this specification originates and fixed neither their members nor a prefix for their names. | New §13.2.1 gives a profile for each, §13.2.2 a fixture, and each takes its `pact_` name on an anchor that carries `record_format`. |
| **A2** (recipient lists) | `N2-DM-12` allowed a list of recipients and did not say what it holds or how it is matched. A list of addresses puts personal details in signed records. | A list holds identifiers. The engine matches the full address of every recipient through a directory. New vector EV-V33. |
| **A3** (the reason for a bypass) | `N2-EB-01` recorded the reason as free text, which can name a person and can never be removed from a signed anchor. | The reason is a reference to a document or incident number. A request without one is refused with the new code `bypass-reason-not-reference`. |
| **A4** (the reviewer's name) | `N2-EB-02b` put the reviewer's name in the anchor. | The anchor carries a commitment to the name, and the organization holds the disclosure. |
| **A5** (which anchor carries what) | `N2-DM-07` kept ancestors' values in "the audit anchor" and `N2-TC-01` put the basis on every anchor that records an envelope. Neither said which anchor, and a profile admits no unlisted member. | Both are carried on the verdict anchor. An approval that followed a re-hold carries its own basis (`N2-TC-01`). |
| **A6** (free text and contact details in values) | A constraint value can hold an address, a disclaimer or the name of a party to notify, and the anchors of a finding or a bypass record values. | An address is reduced to its host and the rest is carried as a commitment (§13.2.1). |
| **A7** (requests that could not be recorded or matched) | A refused bypass request with no end time had no valid anchor. `N2-DM-12` did not say what happens where the recipients cannot be determined. | `requested_expires_at` may be `null` on a refusal. Such an action is outside the list. |

**What does not change.** The polarities, the tightening order, the write-time check, the bypass tiers and limits, and the
currency rule. An anchor issued before an implementation adopts `eatp-record-1` keeps the names, members and layout it
was signed with, and is not rewritten. Vector numbers are unchanged. In EV-V12 the original `structure_epoch` is reached
through the verdict anchor, and every bypass vector now supplies a reason.

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). Citing specs requiring re-validation:
`pact/01-accountability-grammar.md`, `pact/04-mcp-governance-enforcer.md` and `pact/05-envelope-schema.md`.

### 0.5 Amendment summary (v1.2)

A MINOR amendment. It changes who sees the metrics of §9 and adds one requirement, so an implementation built to v1.1
must change. The metrics and their arithmetic, the envelope rules and every Audit Anchor profile are unchanged.

| Change | Gap in v1.1 | Resolution in v1.2 |
| --- | --- | --- |
| **B1** (who sees one supervisor's figures) | `N2-DR-08` showed them at any time to the supervisor's own supervisor and to a compliance role. No purpose was stated. | The purpose is stated. The supervisor's own supervisor sees three figures, for the last closed period only, and is told when a period closes with one at or beyond a threshold. The supervisor is shown each viewing. The compliance role receives counts that name nobody (`N2-DR-04`, `N2-DR-06` to `N2-DR-08`). |
| **B2** (refusal) | Nothing refused a ranking, a series or an export. Showing the metrics to peers was barred only by default. | New `N2-DR-08a`. The systems refuse these to everyone. No setting lifts the refusal, and it is tested each period. |
| **B3** (alerts and findings) | `N2-DR-09` did not say who receives an alert. `N2-DG-05` barred peers only by default. | An alert about one envelope goes to the supervisor and to their own supervisor. Any other alert goes to the supervisor alone. Peers are not shown a degeneracy finding. |

New vectors EV-V34 and EV-V35. EV-V7 now says which figure the supervisor's own supervisor can read, and when.

**What an existing deployment must do.** Set a fixed reporting period of at least 30 days. Limit the view of the level above to the last closed
one, and show each viewing to the supervisor concerned. Replace the compliance role's view with counts. Direct alerts as
`N2-DR-09` says. Build the refusals into the systems that hold the metrics and the verdict anchors, and test them. No
Audit Anchor is rewritten.

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). Citing specs requiring re-validation:
`eatp/02-trust-lineage-chain.md`, `eatp/09-tiered-audit-dispatcher.md`, `pact/03-knowledge-clearance.md`,
`pact/04-mcp-governance-enforcer.md`, `pact/05-envelope-schema.md`, `pact/06-governance-telemetry.md` and
`pact/07-limits-schedule-binding.md`.

## 1. Scope

PACT Core Thesis §5 establishes recursive envelope delegation: each supervisor defines envelopes for direct reports only; no envelope may be wider than any ancestor; the binding boundary is the intersection of all ancestor envelopes from the organizational root to the acting position. The thesis states the architecture and the per-dimension intersection table. It does not state a computable contract. Specifically, none of the published corpus states:

1. **Which values the intersection operates on.** The thesis's table (§5.3, v1.0.1) gives the principal kinds of constraint and the rule that the operation follows the direction in which a constraint tightens. It does not assign a direction to each of the **thirty-four fields** the canonical wire form (`constraint-envelope.schema.json@v1.1`) carries: some tighten toward the minimum, at least one toward the **maximum**, several by **union** rather than intersection, and three carry no order at all.
2. **What "no wider than" means precisely, including whether equality is permitted.** It is (§5.3, "at most"), and a downstream restatement that reads "less than" instead of "no more than" silently forbids the legitimate pass-through case and admits a different defect class.
3. **When the Effective Envelope is computed, and what binds it to the organizational structure it was computed against.**
4. **What a conformant implementation does when the write-time check cannot run.**
5. **How a degenerate envelope (§12.3) is detected**, given that the thesis names a 20 % threshold against an undefined "functional minimum".
6. **What the governance-dashboard detection surface for envelope dereliction (§12.9(1)) actually measures**, at what granularity, and who receives it.

This specification supplies all six. It defines the five constraint dimensions as a closed set bound to the canonical wire form; publishes a **per-field tightening algebra** with an explicit polarity for every canonical field; states monotonic tightening as a reflexive partial order with equality admitted; defines the Effective Envelope, its computation points, and its structural basis; specifies the write-time check, its error surface, and its fail-closed behaviour when unavailable; specifies degenerate-envelope detection against an operator-declared functional minimum; specifies the dereliction detection surface normatively; and specifies a **structure-epoch currency rule** that bounds the TOCTOU window of §12.9(5) asymmetrically — tightening mutations may not lag, widening mutations may.

### 1.1 In scope

- The five constraint dimensions as PACT-normative, and their binding to `constraint-envelope.schema.json@v1.1` (§3).
- The per-field tightening algebra and the lossy-projection rule (§3.2–§3.5).
- Monotonic tightening: the order, its reflexivity, its decidability, and the one admitted exception (§4).
- The Effective Envelope: definition, computation points, structural basis, container transparency, root anchoring, Task Envelope layering (§5).
- Vacancy handling as an Effective-Envelope computation rule (§6).
- Write-time enforcement, including behaviour when the check cannot run, and subtree re-validation on structural mutation (§7).
- Degenerate envelope detection (§8).
- Envelope- and gradient-dereliction detection surface (§9).
- Structural currency and the TOCTOU bound (§10).

### 1.2 Out of scope

- **Behavioural monitoring of an agent acting inside its envelope.** PACT Core Thesis §12.9(2) states that a prompt-injected or jailbroken agent operating within its envelope is invisible to PACT: *"PACT governs boundaries, not behavior."* **This specification does not change that and does not close it.** Nothing in this document detects, constrains, or reports on an agent whose every action falls inside its Effective Envelope but whose intent has been subverted. A reader MUST NOT infer from this spec's write-time, currency, or dereliction guarantees that in-envelope behaviour is covered; runtime behavioural monitoring is a complementary control that PACT does not provide and that a deployment MUST source elsewhere. §11 restates this as a limitation; §12 restates it as a security bound.
- **Verification-gradient threshold configuration** (thesis §5.4, §5.6): the per-dimension auto-approve / flag / hold / block thresholds a supervisor sets inside a Role Envelope. Those are described by the thesis and consumed at runtime by `pact/04-mcp-governance-enforcer.md@v1.12` §3.3. This spec defines the **dereliction metric over gradient configuration** (§9.2) because thesis §5.4 names gradient dereliction as a variant of envelope dereliction and the metric is the same instrument; it does not define the thresholds themselves.
- **The D/T/R grammar, positional addressing, and cross-containment bridges** (thesis §4). Owned by `pact/01-accountability-grammar.md@v1.2`. Bridge establishment and bridge scope approval are out of scope; the envelope-side consequence (a bridge's scope is itself subject to monotonic tightening against both parties' envelopes, thesis §4.4) is restated as `N2-MT-05` and no more.
- **The `ENVELOPE.md` authoring surface, the permission-to-dimension mapping, the install-time validator, and the `force_install` widening primitive** — owned by `pact/05-envelope-schema.md@v1.7`. This spec cites D8 and N7-FI-01/02 as the bound on one of the two widening paths (`N2-MT-06`); it does not restate or redefine them.
- **Runtime enforcement, the pre/post tool-call hooks, caching, and the single-pass property** — owned by `pact/04-mcp-governance-enforcer.md@v1.12`. This spec cites N4-9, N4-10, and N4-19; §10 strengthens the currency contract those rules operate under and records the resulting cross-spec obligation (§10.5), but does not restate the middleware contract.
- **Classification ordinals for `max_classification` and `content_classification`** — owned by `pact/05-envelope-schema.md@v1.7` §4.2 (N7-C-02, N7-C-04). §3.3 cites that table; it does not republish it. (The `pii_handling` ordinal, which §4.2 does **not** cover, is originated here — see `N2-DM-05`.)
- **Signing, canonical form, and algorithm identification for envelope records** — delegated to `eatp/08-algorithm-identifier.md@v1.5` via `pact/05-envelope-schema.md@v1.7` §6.6.
- **Audit dispatch, tier semantics, and retention** — delegated to `eatp/09-tiered-audit-dispatcher.md@v1.7` §4.1. This spec names tiers and severities for the anchors it originates; it does not define tier behaviour.
- **Knowledge clearance** (thesis §6) beyond the Data Access dimension's classification ceiling.
- **Amendment of `constraint-envelope.schema.json`.** Where this spec finds the canonical wire form unable to represent an exact intersection (§3.5) or missing a field the thesis names (§3.6), it specifies the fail-safe behaviour and records the gap. Schema amendment is owned by the schema maintainers.

## 2. Motivation

**First, the thesis's intersection table is a summary, not an algorithm, and the gap is not cosmetic.** Thesis §5.3 (v1.0.1) states the direction rule and shows the principal kinds. The wire form carries thirty-four fields, and the thesis does not classify each. `financial.currency` has no order at all; `operational.scope` is free text. Two implementations reading §5.3 in good faith can still classify a field differently, and the disagreement is silent: both produce schema-valid envelopes, both pass a per-dimension conformance check, and the divergence surfaces only as two organizations enforcing different authority from identical documents. This is the failure class `pact/05-envelope-schema.md@v1.7` §4 was written to close for classification ordering; the same class is open across the whole field set.

**Second, an envelope is a claim about a structure that moves.** The Effective Envelope is *"never stored; always computed"* (thesis §5.2), which is correct and which leaves the computation's basis unstated. An envelope computed against a hierarchy that has since changed is not merely stale — it is a specific, exploitable staleness, because the direction matters: a lagging **widening** is fail-safe (the principal is held to more restriction than it currently carries), while a lagging **tightening** is exactly the authority the organization just revoked. Thesis §12.9(5) records the window and states that PACT *"does not prevent"* it. `pact/04-mcp-governance-enforcer.md@v1.12` N4-9 closes it **within a single tool call**. Neither closes it **between** calls: PACT-04's cache contract permits a 60-second default and up to a 5-minute configured staleness window on any mutation class its invalidation events do not name.

**Third, the two holes the thesis is most honest about have no specified detection surface, which makes them undetectable in conformance terms.** §12.9(1) says PACT detects envelope dereliction *"only through governance dashboards that surface 'pass-through' envelopes."* A dashboard is not a requirement: nothing states what a pass-through envelope is, how it is measured, at what granularity, or who is entitled to see it. An implementation can claim conformance while surfacing nothing. §12.3 has the same shape — a 20 % threshold against a "functional minimum" that no document defines. A limitation the specification declines to make measurable is a limitation the specification cannot honestly claim to detect.

## 3. The five constraint dimensions

### 3.1 The dimension set is closed at five

> **N2-DM-01 (closed canonical dimension set)**: The PACT constraint dimensions are exactly five: **Financial**, **Operational**, **Temporal**, **Data Access**, **Communication**. They bind to the canonical wire form `interoperability/schemas/constraint-envelope.schema.json@v1.1` `dimensions` object keys `financial`, `operational`, `temporal`, `data_access`, `communication` respectively. An implementation MUST NOT add, rename, remove, or merge a canonical dimension. A domain-specific constraint that does not fit one of the five is an **extension dimension** and MUST be carried under the schema's `additionalProperties` mechanism per `N2-DM-08`, never by widening the canonical set.

The five are inherited from EATP without modification (thesis §5.2). Closure is load-bearing downstream: `pact/05-envelope-schema.md@v1.7` N7-S-01 requires all five `ENVELOPE.md` sections to be present precisely because *"an envelope that omits a dimension cannot be reconciled against a role envelope that constrains that dimension."*

### 3.2 The tightening algebra

Every constrained value in an envelope carries a **polarity**: the direction in which a change makes the envelope more restrictive. The intersection operator for a field is determined by its polarity, not by its JSON type.

> **N2-DM-02 (polarity is a per-field property, not a per-dimension or per-type property)**: An implementation MUST compute the intersection of two envelopes field by field, using the polarity assigned to each field by §3.3. It MUST NOT apply a single rule across a dimension, and MUST NOT infer an operator from a field's JSON type. In particular, `min()` is **not** the correct operator for every numeric field.

The eight polarities are:

| Polarity | Meaning | Intersection `a ⊓ b` | `a ⊑ b` ("a is no wider than b") |
| --- | --- | --- | --- |
| **CEILING** | A numeric upper bound on what is permitted. Lower is tighter. | `min(a, b)` | `a ≤ b` |
| **FLOOR** | A numeric lower bound the principal must observe. Higher is tighter. | `max(a, b)` | `a ≥ b` |
| **INSTANT-FLOOR** | An earliest permitted instant. Later is tighter. | `max(a, b)` | `a ≥ b` |
| **INSTANT-CEILING** | A latest permitted instant. Earlier is tighter. | `min(a, b)` | `a ≤ b` |
| **ALLOW-SET** | A set of permitted members. Smaller is tighter. | `a ∩ b` | `a ⊆ b` |
| **DENY-SET** | A set of prohibited members. Larger is tighter. | `a ∪ b` | `a ⊇ b` |
| **OBLIGATION** | A set or flag of things that must accompany an action. More is tighter. | `a ∪ b` (sets); `a ∨ b` (booleans) | `a ⊇ b`; `a ∨ ¬b` |
| **ORDINAL-CEILING** | A member of an ordered enumeration with a published PACT-canonical ordinal. Lower ordinal is tighter. | member with `min(ord(a), ord(b))` | `ord(a) ≤ ord(b)` |

Three fields of §3.3 have a structured value and their own order. Each carries a polarity:

| Polarity | Meaning | Intersection `a ⊓ b` | `a ⊑ b` |
| --- | --- | --- | --- |
| **CEILING-MAP** | A map in which each key is an independent CEILING. | per-key `min` | for every key of `b`: `a` has the key, and `a[key] ≤ b[key]` |
| **WINDOW-OVERLAP** | Recurring permitted times. | set of instants, `∩` | every instant in `a` is in `b`, over the horizon of `N2-DM-09` |
| **RATE-CONJUNCTION** | A set of rate limits, all of which apply. | every member of both is retained | for each member of `b`, some member of `a` implies it, by the test of `N2-DM-10` |

Three further classifications carry no polarity:

| Classification | Meaning | Behaviour |
| --- | --- | --- |
| **IDENTITY** | A value that selects a unit of measure or a namespace, and is not comparable. | Values MUST be equal, or the write is rejected (`N2-DM-06`). |
| **NON-CONSTRAINING** | Free text carried for human readers; imposes no machine-checkable restriction and states no obligation. | Excluded from the tightening check; the descendant value is carried forward (`N2-DM-07`). |
| **RETAINED-OBLIGATION** | Free text that states an obligation in substance — a condition under which something must happen — with no schema-defined grammar to compare two values by. | Excluded from the tightening check, because there is nothing to compare; **every** declaration on the path is retained and none is replaced (`N2-DM-07a`). |

> **N2-DM-03 (deny-overrides is a suite invariant, restated here for the envelope layer)**: Where a member appears in both the composed ALLOW-SET and the composed DENY-SET of the same dimension, the member is **denied**. This is the deny-overrides combining algorithm the thesis adopts from XACML (§5.3) and is identical to `binding N7-Y-02 from pact/05-envelope-schema.md@v1.7`; it is restated here because the composition happens at Effective-Envelope computation, which that spec does not own.

> **N2-DM-04 (absence is maximal permissiveness, except where a spec fails closed)**: A dimension absent from an envelope, or a field absent from a present dimension, imposes no constraint at that level, per thesis §5.3. It MUST NOT be read as a denial, and MUST NOT be defaulted to a value. The single exception in the current suite is `communication.allowed_recipient_hosts`, whose absence on a network-capable envelope compiles to `external_communication_requires_approval: true` per `binding N7-Y-03 from pact/05-envelope-schema.md@v1.7`; that rule is owned there and is not generalised here. Absence is distinct from a value. `0`, `false` and an empty array are values: an empty ALLOW-SET permits nothing and MUST be written to the wire as `[]`, never by omitting the field. JSON `null` is not a value and is not absence: a write that carries it for any field MUST be rejected with `envelope-value-null` (conformance vector **EV-V19**). An implementation MUST NOT invent further fail-closed defaults on absence: doing so makes a descendant envelope narrower than the intersection its ancestors actually authorise, which is safe in isolation but produces cross-implementation divergence and a false degenerate-envelope signal (§8).

### 3.3 Per-field polarity — the canonical field set

The following table is normative for every field of `constraint-envelope.schema.json@v1.1`. It is the algorithm that thesis §5.3's five-row table summarises.

**Financial** (`financial_constraints`)

| Field | Polarity | Intersection | Note |
| --- | --- | --- | --- |
| `max_transaction_amount` | CEILING | `min` | The thesis's worked example (`min($500K, $100K) = $100K`). |
| `max_aggregate_amount` | CEILING | `min` | |
| `currency` | **IDENTITY** | must be equal | See `N2-DM-06`. |
| `requires_approval_above` | CEILING | `min` | A **trigger** threshold, not a limit: a lower value sends *more* actions to a human, so lower is tighter. |
| `budget_code` | NON-CONSTRAINING | carried | Allocation reference; imposes no boundary. |
| `allowed_payment_methods` | ALLOW-SET | `∩` | |

**Operational** (`operational_constraints`)

| Field | Polarity | Intersection | Note |
| --- | --- | --- | --- |
| `allowed_operations` | ALLOW-SET | `∩` | Thesis §5.3: `{A,B,C} ∩ {A,B} = {A,B}`. |
| `denied_operations` | DENY-SET | `∪` | Thesis §5.3: "set union of blocked actions". |
| `max_concurrent_operations` | CEILING | `min` | |
| `max_retries` | CEILING | `min` | |
| `scope` | NON-CONSTRAINING | carried | Free text. |
| `escalation_threshold` | **RETAINED-OBLIGATION** | every declaration on the path retained | An obligation in substance with no grammar to compare by. See `N2-DM-07a`. |
| `resource_limits` | CEILING-MAP | per-key `min` | Each key is an independent CEILING. A key present in one envelope and absent in the other is unconstrained in the other (`N2-DM-04`), so the present value stands. |

**Temporal** (`temporal_constraints`)

| Field | Polarity | Intersection | Note |
| --- | --- | --- | --- |
| `valid_from` | INSTANT-FLOOR | `max` | A later start is tighter. |
| `valid_until` | INSTANT-CEILING | `min` | An earlier end is tighter. |
| `operating_hours` | WINDOW-OVERLAP | instant-set `∩` | See `N2-DM-09`. Thesis §5.3: "overlap of operating windows". |
| `max_duration_seconds` | CEILING | `min` | |
| `rate_limit` | RATE-CONJUNCTION | conjunction, not `min` | See `N2-DM-10`. |
| `cooldown_seconds` | **FLOOR** | **`max`** | A required wait tightens upward (thesis §5.3, v1.0.1): the larger value applies. |

**Data Access** (`data_access_constraints`)

| Field | Polarity | Intersection | Note |
| --- | --- | --- | --- |
| `max_classification` | ORDINAL-CEILING | `min` over the PACT-canonical ordinal | Ordinal owned by `binding N7-C-02 from pact/05-envelope-schema.md@v1.7` §4.2. As a ceiling, the lower ordinal is the tighter value. Thesis §5.3: `min(CONFIDENTIAL, RESTRICTED) = RESTRICTED`. |
| `allowed_data_sources` | ALLOW-SET | `∩` | |
| `denied_data_sources` | DENY-SET | `∪` | |
| `pii_handling` | ORDINAL-CEILING | `min` over the ordinal of `N2-DM-05` | Ordinal originated here; not covered by `pact/05` §4.2. |
| `data_residency` | ALLOW-SET | `∩` | ISO 3166-1 alpha-2 jurisdictions. |
| `retention_days` | CEILING | `min` | Shorter retention is tighter. |
| `encryption_required` | OBLIGATION | `∨` | `true` is tighter. |

**Communication** (`communication_constraints`)

| Field | Polarity | Intersection | Note |
| --- | --- | --- | --- |
| `allowed_channels` | ALLOW-SET | `∩` | Thesis §5.3: `{internal, banking} ∩ {internal} = {internal}`. |
| `allowed_recipient_hosts` | ALLOW-SET (pattern-covering) | pattern `∩` per `binding N7-Y-03 from pact/05-envelope-schema.md@v1.7` | That rule already states the composition semantics ("a child pattern not covered by the parent is dropped, never widened"); cited, not redefined. |
| `denied_channels` | DENY-SET | `∪` | |
| `external_communication_requires_approval` | OBLIGATION | `∨` | |
| `required_disclaimers` | OBLIGATION | `∪` | More mandatory disclaimers is tighter. |
| `max_recipients` | CEILING | `min` | |
| `notification_required` | OBLIGATION | `∪` | More mandatory notifications is tighter. |
| `content_classification` | ORDINAL-CEILING | `min` over the PACT-canonical ordinal, capped at `C3` | Cap owned by `binding N7-C-04 from pact/05-envelope-schema.md@v1.7`. |

> **N2-DM-05 (PACT-canonical ordinal for `pii_handling`)**: The `pii_handling` enumeration carries the following PACT-canonical ordinal, which is normative for every comparison and intersection:
>
> | Token | PACT-canonical ordinal | Meaning |
> | --- | --- | --- |
> | `none` | 0 | No PII access. Most restrictive. |
> | `anonymized` | 1 | Irreversibly de-identified PII only. |
> | `pseudonymized` | 2 | Re-identifiable-with-key PII. |
> | `full_access` | 3 | Direct PII. Least restrictive. |
>
> An engine comparing two `pii_handling` values MUST resolve both to this ordinal and compare numerically. It MUST NOT use the schema's `enum` array position, alphabetical order, or document order. That this ordinal happens to coincide with the schema's current array position is **not** load-bearing and MUST NOT be relied on: array position is not normative, exactly as `pact/05-envelope-schema.md@v1.7` N7-C-02 establishes for `max_classification`. A value outside the enumeration MUST be rejected with `pii-handling-unrecognized`.

> **N2-DM-06 (IDENTITY fields must match)**: A field classified IDENTITY (currently `financial.currency` alone) MUST carry the same value in a descendant envelope as in every ancestor envelope that constrains it, or the write MUST be rejected with `envelope-identity-field-mismatch`, naming the dimension, the field, and both values. An implementation MUST NOT convert, and MUST NOT select one side. **Rationale:** comparing `max_transaction_amount: 100000 USD` against `max_transaction_amount: 90000 SGD` requires a foreign-exchange rate, which is a market datum with a timestamp, a source, and a spread — not a governance artefact. An envelope check that silently applies one is a check whose verdict depends on when it ran. A descendant can use a different currency only where no ancestor declares one.
>
> **N2-DM-06a (an amount has a currency)**: An envelope, including a Root Envelope, that declares `max_transaction_amount`, `max_aggregate_amount` or `requires_approval_above` MUST either declare `currency` or have it declared by an ancestor on its path; otherwise the write MUST be rejected with `envelope-currency-undeclared`. **Rationale:** without this, a root limit of 100,000 with no currency admits a child limit of 90,000 in any currency, and the two numbers are compared as if they measured the same thing. Conformance vector **EV-V20**.

> **N2-DM-07 (NON-CONSTRAINING fields are excluded from the check and carried forward)**: A field classified NON-CONSTRAINING — `financial.budget_code` and `operational.scope`, and no others in the canonical set — MUST be excluded from the monotonic-tightening check of §4 and from every dereliction and degeneracy metric of §8–§9. The Effective Envelope carries the value from the **most specific** (deepest) envelope on the path that declares it; commitments to ancestors' values are retained in the verdict anchor, and the values do not compose. An implementation MUST NOT derive a machine-checkable constraint from a NON-CONSTRAINING field's content. **Rationale:** an allocation reference and a free-text scope note are descriptive: neither states a condition, neither withholds anything, and a descendant restating one in its own terms takes nothing away from what an ancestor recorded. Parsing them to extract a boundary would make the enforcement outcome depend on a natural-language parser that no two implementations share; carrying the nearest one forward preserves the human-facing information without admitting that divergence. This behaviour is correct **only** for a field that carries no obligation, which is why `operational.escalation_threshold` is not one of them (`N2-DM-07a`).

> **N2-DM-07a (a free-text obligation is retained down the path, never replaced)**: A field classified RETAINED-OBLIGATION — `operational.escalation_threshold`, and no others in the canonical set — MUST be excluded from the monotonic-tightening check of §4 and from the metrics of §8–§9, on the same ground as `N2-DM-07`: there is no grammar by which two values could be compared. It MUST NOT be carried forward from the deepest declaration alone. The Effective Envelope MUST retain **every** declaration of the field made by a role node on the path, in root-to-leaf order, each identified by the address of the node that declared it; an implementation MUST NOT drop, merge, summarise or override an ancestor's declaration, and MUST present the retained set wherever it presents the field. A descendant MAY add its own declaration, which is additive: the set grows and no member of it is displaced. An implementation MUST NOT derive a machine-checkable constraint from the content of any member. **Rationale:** the schema describes this field as *"Condition under which human escalation is required"* — that is an obligation in substance, and it is the line between what an agent may finish alone and what a person must see. Under a deepest-declaration-wins rule a report whose envelope says *escalate above $100k* displaces a supervisor's *escalate above $10k*, and the report ends up acting unaccompanied where its granter could not; because the ancestor's condition would not compose, it would be decorative from the moment the descendant writes. Retention is decidable without parsing anything, which is why it is specifiable today where a comparison is not, and it fails in the safe direction: the retained set can only grow as the path deepens, so a descendant can add an escalation condition and can never remove one. This is the same device `N2-DM-10` uses for `rate_limit`, for the same reason — a field whose values cannot be intersected is retained in full and evaluated against in full, rather than approximated by picking one. **Open question.** Whether the field should instead acquire a structured grammar and become an OBLIGATION-polarity field is a schema-maintainer decision this spec does not take, on the same footing as `N2-DM-12`; that is the durable fix and it would make the field comparable rather than merely retained.

> **N2-DM-08 (every extension says what kind of thing it is, and a constraint declares a polarity)**: An extension dimension (a key under `dimensions` other than the five canonical ones) or an extension field MUST be carried under a reverse-DNS-namespaced key (`binding N7-S-03 from pact/05-envelope-schema.md@v1.7`) whose value is an object with a REQUIRED `kind`:
>
> | `kind` | What it is | Members |
> | --- | --- | --- |
> | `constraint` | A constraint the canonical schema does not carry. | `value`, `polarity` (one of the §3.2 polarities), `declared_by`, `declared_at` |
> | `functional-minimum` | The declaration of `N2-DG-01`. | `fields`: a map from `<dimension>.<field>` to `{value, declared_by, declared_at}` |
> | `deliberately-unconstrained` | The declaration of `N2-EE-02`. | `fields`: a map from `<dimension>.<field>` to `{declared_by, declared_at}` |
> | `annotation` | A note that constrains nothing. | `value` |
>
> The keys for the second and third kinds are `foundation.terrene.pact.functional_minimum` and `foundation.terrene.pact.deliberately_unconstrained`. A `kind` that is absent or not in the table MUST be rejected with `extension-kind-unrecognized`. An extension of kind `constraint` with **no** declared polarity MUST be rejected with `extension-polarity-undeclared`; an implementation MUST NOT guess one and MUST NOT ignore the value. Polarity is not declared for the other three kinds, which are never intersected. An implementation that carries any constraint as an extension MUST report to the principal that approves the envelope that another implementation may not recognise it. This requirement governs writes of Root, Role and Task Envelopes. It does not change the install verdict of N7-S-03. **Rationale:** ignoring an unknown constraint makes the composed envelope *wider* than any ancestor intended; guessing a polarity from the JSON type repeats the `cooldown_seconds` error at extension scope. `kind` is what lets an implementation tell a constraint whose author forgot the polarity from a declaration that has none. Conformance vectors **EV-V11** and **EV-V24**.

### 3.4 Structured-value fields

> **N2-DM-09 (`operating_hours` intersects over instants, not over `HH:MM` strings)**: An instant is inside `operating_hours` when its local wall-clock day and time, in the declared IANA `timezone`, fall in one of the `windows`. `start` is inclusive and `end` is exclusive. `end` MAY be `24:00`. Where `end` is earlier than `start`, the window runs past midnight and belongs to the day on which it starts. A value with no `timezone`, or a window that lacks `days`, `start` or `end` or whose `start` equals its `end`, MUST be rejected with `operating-hours-invalid`. The intersection and the `⊑` test are computed over **absolute instants**. An implementation MUST NOT intersect or compare `start`/`end` strings directly when the two sides declare different `timezone` values. The horizon for the `⊑` test and for `N2-DG-03`(2) is the 366 days from the write or from `valid_from`, whichever is later, or until the envelope ends if that is sooner. At action evaluation the action's own instant is tested against every retained value. **Rationale:** `Mon–Fri 09:00–12:00` in `Asia/Singapore` and in `Europe/London` share no instant at any time of year; a string-level intersection reports the full three-hour window and authorises time that neither ancestor permits together. Testing the wall clock at each instant settles daylight-saving changes without a separate rule: a skipped local time contains no instants and a repeated one contains both. The projection of the resulting instant set back to the wire form is governed by `N2-DM-11`. Conformance vector **EV-V23**.

> **N2-DM-10 (`rate_limit` composes as a conjunction, not as a `min`)**: The `rate_limit` object is a *ratio* (`max_operations` per `per_seconds`) and the set of such objects is **not closed under intersection**. A limit of `n` per `s` permits at most `n` operations in **every** half-open interval of `s` seconds, wherever it starts; it is a sliding window, not a bucket that resets. Both members are REQUIRED, and a value missing either MUST be rejected with `rate-limit-invalid`. An implementation MUST retain **every** ancestor `rate_limit` in the computed Effective Envelope and MUST evaluate an action against **all** of them; an action is permitted only if it satisfies every retained limit. Limit `a` **implies** limit `b` iff `ops_a × ⌈s_b ÷ s_a⌉ ≤ ops_b`. At the write check, a child limit is wider than an ancestor limit, and fails `⊑`, iff the ancestor limit implies it and it does not imply the ancestor limit. A child limit that neither implies nor is implied by an ancestor limit is accepted as a further limit, because the ancestor limit stays in force beside it. Where one value replaces another, as in `N2-WT-01a`, that allowance does not apply: the new limit MUST imply the old one. An implementation MUST NOT compose two rate limits by taking `min(max_operations)` and `min(per_seconds)` independently, and MUST NOT normalise both to a common window by taking the least common multiple of `per_seconds`. **Rationale:** field-wise `min` can produce a limit stricter or looser than the conjunction, and normalising *upward* is unsound in the dangerous direction: `1 op / 1 s` re-expressed as `60 ops / 60 s` authorises a sixty-operation burst inside one second that the original forbids. Thesis §5.3 keeps every rate limit and requires all to be satisfied. Where a single-object projection is required for the wire form, `N2-DM-11` governs it. Conformance vector **EV-V23**.

> **N2-DM-11 (a wire projection MUST NOT widen, and a lossy projection is not authoritative)**: Where the exact intersection of a field cannot be represented in `constraint-envelope.schema.json@v1.1` — the `rate_limit` conjunction of `N2-DM-10`, an `operating_hours` instant set that no recurring-window literal expresses, the several declarations retained under `N2-DM-07a`, whose wire field holds one string and which project as a single string joining every retained declaration in root-to-leaf order, each of which independently requires escalation, or an extension value of `N2-DM-08` — the implementation MUST emit a projection that is **no wider than** the exact intersection on every instant and every value, MUST mark the projection `lossy: true` in the record, and MUST NOT use the projection for enforcement. Enforcement MUST evaluate against the retained exact form. The RECOMMENDED projection for `rate_limit` normalises every retained limit to the **smallest** `per_seconds` among them (`W`) and emits `max_operations = min_i ⌊ops_i ÷ ⌈s_i ÷ W⌉⌋`, which implies every retained limit by the test of `N2-DM-10`. The simpler `⌊ops_i × W ÷ s_i⌋` MUST NOT be used: for limits of 2 per 2 s and 3 per 3 s it gives 2 per 2 s, which admits 4 operations in 3 seconds. If the expression evaluates to `0`, which the schema does not admit, the projection is `max_operations: 1` with `per_seconds` equal to the **largest** retained window, which also implies every retained limit. A projection whose emission is required and whose value would widen MUST instead cause the write to be rejected with `envelope-projection-would-widen`. A tightening write instead commits, no projection is emitted, and the failure is recorded with that code.

### 3.5 Fields the thesis names that the wire form does not carry

> **N2-DM-12 (thesis-named constraints absent from the canonical schema are extensions, not omissions)**: Thesis §5.3's Temporal row names *"union of blackout periods"* and its Communication row names *"set intersection of allowed recipients"*. `constraint-envelope.schema.json@v1.1` carries **no** blackout-period field and **no** recipient-identity allowlist (`communication.allowed_recipient_hosts` is a network **host** allowlist, and `max_recipients` is a count, neither of which is a recipient-identity set). An implementation that needs either MUST carry it as a namespaced extension per `N2-DM-08` with polarity DENY-SET (blackout periods) and ALLOW-SET (recipient identities) respectively, and MUST NOT repurpose `allowed_recipient_hosts` for recipient identity.  **Open question.** Whether these two belong in the canonical schema is a schema-maintainer decision this spec does not take; recording them as extensions preserves the thesis's semantics without an unauthorised schema amendment, at the cost that two deployments will namespace them differently and will not interoperate on those two constraints until the schema settles it.
>
> A recipient-identity ALLOW-SET MUST hold identifiers from a recipient directory that the deployment keeps, and MUST NOT hold addresses. An identifier MUST NOT be built from a name or contact detail. The directory gives each full address at most one identifier. At every evaluation the engine MUST receive the full address of every recipient of the action, including copied ones, and MUST look up each. The comparison is exact, once the host part is in lower case; no other change is made to the address. The action is within the list only where every recipient has an identifier and the list holds it. An action whose recipients cannot all be determined is outside the list. An address with no entry is outside the list, and so is every address while the directory cannot be read; the action MUST then be `Blocked`. The verdict names `communication` as the dimension that bound it. Conformance vector **EV-V33**.
>
> Adding an address to the directory, or moving one to another identifier, widens what a list permits. Only a role that may write every envelope whose list holds that identifier, or `BOD`, may do so. Each change MUST be logged with the identifier of who made it. An agent MUST NOT make one. A list of addresses written before this version stays in force until it is next written, and is matched by the same exact comparison. Where a path holds lists of both kinds, every list applies to every recipient. At a write, a list of identifiers is no wider than a list of addresses only where the latter holds every address that the directory gives for each of those identifiers.

## 4. Monotonic tightening

### 4.1 The order

> **N2-MT-01 (monotonic tightening, stated exactly)**: For any envelope `E_child` and the Effective Envelope `E_eff(g)` of its granting role `g` (the Root Envelope, where `BOD` grants), every field that `E_child` **declares** and that carries a polarity MUST be **no wider than** the same field of `E_eff(g)`, evaluated by the `⊑` column of §3.2, or by `N2-DM-10` for `rate_limit`. Write `E_child ⊑ E_parent`, where `E_parent` stands for `E_eff(g)`. A field that `E_child` does not declare takes the position its ancestors recorded and passes the test. A field that `E_eff(g)` does not constrain admits any declared value. The comparison is with `E_eff(g)` and not with the parent's own envelope, because a parent that is silent on a field does not lift the limit an earlier ancestor set. For a Task Envelope the comparison is that of `N2-EE-04`. **Equality is conformant**: `E ⊑ E` holds for every envelope, and a child envelope identical to its parent on every field satisfies this requirement. Conformance vectors **EV-V3** and **EV-V19**.

> **N2-MT-02 (the strict-inequality reading is non-conforming)**: An implementation or a downstream restatement that reads the requirement as *"the child MUST be **narrower than** the parent"*, *"strictly less than"*, or *"MUST tighten"* is **non-conforming**. The requirement is `≤`, not `<`; `⊆`, not `⊊`; **"no more than"**, not "less than". A validator that rejects an equal envelope rejects the legitimate pass-through case — a supervisor who has correctly determined that their report needs the same boundary — and, because implementers work around a rejection they believe is wrong, drives the authoring of a cosmetically-narrowed envelope (`$99,999` under a `$100,000` parent) that carries no governance meaning and defeats the dereliction metric of §9 by making every envelope look non-derelict. Conformance vector **EV-V2** exercises the equal case specifically.
>
> The correct and incorrect phrasings, verbatim:
>
> ```markdown
> # DO
> E_child.d.f MUST be no wider than E_parent.d.f. Equality is permitted.
> For a CEILING field: child ≤ parent.
>
> # DO NOT
> E_child.d.f MUST be less than E_parent.d.f.
> Each level of delegation must narrow the envelope.
> ```
>
> **Note on the dereliction tension.** An envelope equal to its parent on every field satisfies `N2-MT-01` and is exactly the *"envelope dereliction"* of thesis §12.9(1). These two thesis passages are in tension and the thesis does not resolve them. **This spec resolves it as: permitted by `N2-MT-01`, and detected by §9.** Making equality a write-time rejection would be the alternative resolution; it is rejected because a legitimate identical envelope exists (a report whose scope genuinely equals their supervisor's on a dimension), because the rejection is trivially evaded by a cosmetic delta, and because a rejection that is trivially evaded converts a visible governance signal into an invisible one.

> **N2-MT-03 (the order is partial and the check is total)**: `⊑` is a partial order: two envelopes may be incomparable (each constrains a field the other does not, or their ALLOW-SETs overlap without containment). Incomparability is **not** a permitted outcome of the write-time check. The check evaluates `E_child ⊑ E_parent` as a single boolean over all fields; if any field fails its `⊑` test, the write is rejected under `N2-WT-01`, naming that field. An implementation MUST NOT report "incomparable" as a distinct non-rejecting outcome. **Rationale:** the check asks whether the child stays inside the parent, and a child holding an allowed operation the parent does not permit is outside it, regardless of what else the child tightens. Every field's `⊑` test is decidable, so the conjunction is decidable, so the check is total.

> **N2-MT-04 (the invariant holds against every ancestor, not only the immediate parent)**: Satisfying `E_child ⊑ E_parent` for the immediate parent is **necessary and sufficient** for the invariant against all ancestors **only if** every ancestor pair already satisfies it. An implementation MUST therefore treat the invariant as a property of the whole path, and MUST re-establish it whenever the path changes (`N2-WT-04`). Where a path has been mutated, an implementation MUST NOT infer whole-path validity from an immediate-parent check alone. A stored envelope that a later tightening above it has left over-wide confers nothing beyond `N2-EE-01` and is reported under `N2-WT-01a` until it is rewritten.

> **N2-MT-05 (bridge scope is subject to the same order)**: A cross-containment bridge's scope (thesis §4.4) MUST be no wider than **each** of the two bridged roles' Effective Envelopes, evaluated field by field per §3.2. Bridge establishment, bilateral agreement, and common-ancestor approval are out of scope (§1.2); this requirement states only that a bridge is not a widening primitive.

### 4.2 The two exceptions

> **N2-MT-06 (exactly two widening primitives exist)**: Thesis §9 permits a temporary emergency expansion, which this specification defines in §4.3. The only other path by which an operative envelope may exceed an ancestor's standing Role Envelope is `force_install=True`, defined by `binding D8 from pact/05-envelope-schema.md@v1.7` §7 (N7-FI-01, N7-FI-02), bounded by the intersection of the role-envelope chain and the EATP delegation lineage chain, audited at HIGH severity in the `safety` tier, and time-expirable. An implementation MUST NOT introduce a third. This spec does not restate, extend, or reinterpret D8; a widening request outside both paths MUST be rejected under `N2-WT-01`.

### 4.3 Emergency bypass

The source is thesis §9, which sets the tiers, the bound by the approver's own envelope, the enforced expiry, the review and the need for a rate limit.

> **N2-EB-01 (the grant)**: An emergency bypass is a temporary widening of named fields for one role, the **beneficiary**. Its tier sets its longest duration and who may approve it:
>
> | Tier | Duration | Approver |
> | --- | --- | --- |
> | 1 | up to 4 hours | the beneficiary's immediate supervisor |
> | 2 | over 4 and up to 24 hours | the supervisor two levels up |
> | 3 | over 24 and up to 72 hours | a role the deployment has declared C-Suite equivalent, or `BOD` |
>
> No longer duration is available. Where the position a tier names is `BOD` or lies above the top of the path, the approver is `BOD`. Where that position is vacant, the approver is its nearest occupied ancestor. Before the bypass takes effect an `emergency_bypass` anchor MUST be emitted, carrying the tier, the beneficiary, the approver, the hash of the approver's own `E_eff`, the fields widened and their values, the reason, given as a reference to a document or incident number and never as prose, `granted_at`, `expires_at` and `review_due`. Every widened value MUST be `⊑` the same field of the approver's `E_eff`; for `BOD` that is the Root Envelope. The approver's `E_eff` MUST be computed without any bypass or `force_install`. A request that fails any test of this clause or of `N2-EB-01c` MUST be refused and recorded as `emergency_bypass_refused`. The tests run in this order and the first failure names the code: `bypass-duration-exceeds-tier`, `bypass-approver-not-authorized`, `bypass-exceeds-approver-envelope`, `bypass-reason-not-reference`. A reference is 1 to 200 visible ASCII characters with no white space. The document MUST be kept outside the record for as long as the record.
>
> **N2-EB-01a (how it composes)**: The **scope point** of a grant is the lowest position on the beneficiary's path, above the beneficiary, that is the approver or an ancestor of the approver. For an approver on the path it is the approver. For a Tier 3 approver on another branch it is the nearest common ancestor, or `BOD` where there is none. While the bypass is active, the granted value of each widened field stands in place of that field in the Role Envelope of every role on the path below the scope point, the beneficiary included, and in any Task Envelope in force. The Role Envelope of the scope point, every envelope above it and every other field compose unchanged. At each evaluation the granted value MUST also be intersected with the same field of the approver's current `E_eff`, so that a later tightening of the approver narrows the bypass. Only a field that carries a polarity may be widened. The substitution applies only to the beneficiary's own `E_eff`; every other role's, including those below the beneficiary, is unchanged. For `operational.resource_limits` it applies per key. Where several active grants name one field, the tightest resulting value applies. A grant ends when a move changes the ancestors of the beneficiary or the approver, or when a person who approved it comes to occupy or act in the beneficiary role. The `bypass_revoked` anchor then names the cause. A grant confers nothing while the approver's `E_eff`, computed without any bypass or `force_install`, is undefined (`N2-EE-01a`).
>
> **N2-EB-01b (repeated use)**: Grants MUST be counted over one rolling window in two ways: per beneficiary, and per approver across all beneficiaries. Both counts are keyed on the role's stable identifier, so that moving a role does not reset them. A grant that would take either count above its limit MUST need approval one tier higher and MUST emit `bypass_rate_limit_exceeded`, naming the count that was reached; above Tier 3 it goes to `BOD`.
>
> | Setting | Default | Permitted range |
> | --- | --- | --- |
> | Grants per beneficiary | 2 | 1 to 10 |
> | Grants per approver | 10 | 1 to 10 |
> | Window | 30 days | 7 to 90 days |
>
> A value outside its range MUST be rejected at configuration with `bypass-limit-out-of-range`. The defaults are judgement, not evidence. A deployment that changes them MUST report its values beside the defaults. A grant that `BOD` approves is counted. Nothing stands above `BOD`, so a grant that takes a count over its limit needs a fresh resolution naming the count, and one resolution MUST NOT approve more than one grant.
>
> **N2-EB-01c (who may not approve)**: The approval MUST be the recorded act of the person who occupies the approving role, or a recorded resolution of `BOD`. It MUST NOT be given by an agent, by the beneficiary, by a role below the beneficiary, or by a person who occupies or acts in the beneficiary role, including through an acting designation in the approving role. A request that fails this test is refused with `bypass-approver-not-authorized`.

A Tier 3 approver need not be on the beneficiary's path, because thesis §9 names C-Suite rank and not a place in the line. The scope point keeps that from reaching past the approver: nothing at or above the nearest common ancestor is displaced. Conformance vectors **EV-V17**, **EV-V25**, **EV-V26** and **EV-V28**.

> **N2-EB-02 (the end)**: `expires_at` MUST be checked at every evaluation and MUST NOT depend on a scheduled process. A grant MUST NOT be extended: an attempt is refused with `bypass-extension-refused`, and a further period is a new grant that counts under `N2-EB-01b`. Every verdict anchor issued under a bypass MUST carry the hash of its grant. An action held under a bypass that has since ended MUST be re-Held on approval and keeps its original final deadline. A confirmation of the re-Held action MUST be evaluated against the envelope then in force, and MUST be refused with `rehold-outside-envelope` where the action falls outside it.
>
> **N2-EB-02a (early end)**: The approver, any occupied role above the beneficiary, or `BOD` MAY revoke a grant before `expires_at`. Revocation takes effect at the next evaluation, is classified **tightening** and MUST emit a `bypass_revoked` anchor carrying the grant's hash, the revoking position and the instant. It MUST NOT be refused on the ground that a review or a report is outstanding.
>
> **N2-EB-02b (the review)**: `review_due` is 7 days after the bypass ends, for whatever reason. A completed review MUST emit a `bypass_reviewed` anchor carrying the grant's hash and a commitment to the reviewer's name, whose disclosure the organization MUST hold for as long as the anchor is kept. The reviewer MUST NOT be the approver or the beneficiary, or a person who occupied or acted in either role when the grant was made; such a review is refused with `bypass-reviewer-not-independent` and does not discharge the obligation. Where `BOD` approved, the resolution MUST name the reviewer: a person who did not take part in the resolution, is not the beneficiary and does not report to the beneficiary. That reviewer reports to `BOD`. A review not completed by `review_due` MUST emit a `bypass_review_overdue` anchor, delivered to the approver's nearest occupied ancestor or to `BOD`.

The re-hold is `pact/04-mcp-governance-enforcer.md@v1.12` N4-10. Without it, an approval given after expiry would run under the widened envelope captured before it. Without the second sentence, a second approval would do the same. A reviewer named by `BOD` is independent of the decision but not of the organization; this specification cannot supply more than that. Conformance vectors **EV-V18**, **EV-V26** and **EV-V27**.

## 5. The Effective Envelope

### 5.1 Definition

> **N2-EE-01 (definition)**: For a role node `p` at positional address `a(p)`, the **Effective Envelope** `E_eff(p)` is
>
> ```
> E_eff(p)  =  E_root
>              ⊓  ⨅ { E_role(r) : r is a role node on the path from BOD to p, p included }
>              ⊓  E_task(p, t)      (when a Task Envelope t is in force for the action being evaluated)
> ```
>
> where `E_root` is the Root Envelope of `N2-EE-02`, `⨅` is the field-wise intersection of §3.2–§3.4 applied pairwise in root-to-leaf order, and `E_role(r)` is the standing Role Envelope **that `r`'s granting role set for `r`** (thesis §5.2: *"A supervisor defines the standing boundary for a direct report"*). An active bypass substitutes values as `N2-EB-01a` states. The Effective Envelope MUST NOT be persisted as the authoritative boundary; it is computed (thesis §5.2). It MAY be cached subject to §10 and to `binding N4-19 from pact/04-mcp-governance-enforcer.md@v1.12`.
>
> Because every polarity's intersection is associative and commutative over its value domain, the order of pairwise application does not affect the result; root-to-leaf order is specified so that the **diagnostic** — which ancestor first bound a field — is deterministic across implementations (`N2-WT-02`).

> **N2-EE-01a (an envelope that is missing or lapsed grants nothing)**: Where the Root Envelope or the Role Envelope of any role on the path, `p` included, does not exist or has passed its `expires_at`, `E_eff(p)` is not defined and every action by `p` MUST be `Blocked` with `role-envelope-not-in-force`, naming the address whose envelope is missing or lapsed. An implementation MUST NOT drop the term and compose the rest. `expires_at` MUST be checked at every evaluation and MUST NOT depend on a scheduled process. **Rationale:** absence of a *field* inside an envelope records no constraint at that level (`N2-DM-04`). Absence of the *envelope* means no one made the grant. Dropping a lapsed term would widen every role below it at the moment the authority behind the term ended. A Task Envelope is different: it only narrows a standing grant, so its lapse restores that grant (`N2-EE-04`). Conformance vector **EV-V21**.

> **N2-EE-02 (the root envelope MUST be declared, and MUST be complete)**: The organizational root (`BOD` or equivalent apex governance body, thesis §4.2) carries a **Root Envelope**: a standing envelope declared by the governance body rather than delegated to it. An implementation MUST require a declared Root Envelope before any descendant envelope may be written; a write under an undeclared root MUST be rejected with `root-envelope-undeclared`. An implementation MUST NOT substitute an implicit unconstrained root.
>
> A Root Envelope MUST additionally be **complete**. For every field of §3.3's canonical field set that carries a polarity — thirty of the thirty-four; `financial.currency` is IDENTITY, `financial.budget_code` and `operational.scope` are NON-CONSTRAINING, and `operational.escalation_threshold` is RETAINED-OBLIGATION (`N2-DM-07a`), so none of the four carries a **machine-checkable** boundary that omission could leave maximal — §11 item 11 records what a root silent on the fourth does leave open — the Root Envelope MUST either (a) constrain the field, or (b) carry a **deliberately-unconstrained declaration** for it: an explicit record naming the field, the identifier of the principal declaring it on the governance body's behalf, and the instant of declaration. A Root Envelope for which at least one such field carries neither MUST be rejected with `root-envelope-incomplete`, naming **every** dimension and field that carries neither; no Root Envelope is declared as a result of a rejected write, so `root-envelope-undeclared` continues to govern every descendant write until a complete one is accepted.
>
> The declaration is carried as an extension of kind `deliberately-unconstrained` (`N2-DM-08`) until the canonical schema carries it, and it is **not a constraint**: it declares no polarity, is never intersected, is never inherited, and MUST NOT be treated as a value. An implementation MUST treat a declared-unconstrained field as **absent** for §8 and §9: it composes exactly as `N2-DM-04` says absence composes, and every metric MUST return the value it would return if the declaration were not there. The declaration records the position; it MUST NOT improve the score. **Open question.** Whether the declaration belongs in `constraint-envelope.schema.json` is a schema-maintainer decision this spec does not take, on the same footing as `N2-DM-12`.
>
> The completeness obligation falls on the Root Envelope alone. A Role or Task Envelope that omits a field is not silent about that field: its position is the one its ancestors recorded, and §3.2's algebra carries it down unchanged.
>
> **Rationale:** monotonic tightening is a relative property and needs an absolute anchor; without one, `⨅` over the path is an intersection of a set with no upper bound and the invariant is vacuous — every envelope is trivially "no wider than" a ceiling that does not exist. Completeness is what stops the anchor being vacuous from the other side. Under every polarity of §3.2 the absent value is the identity element of that field's intersection — the widest value the field admits — so a field absent at the root is unbounded to the depth of the tree, and nothing in the record distinguishes a bound the governance body decided not to set from one nobody put to it. Requiring the declaration narrows nothing: the body may still leave any field, or every field, unbounded. What changes is that a maximal grant is an act with an author and a date rather than an omission. Conformance vector **EV-V13**.

The obligation is placed here and not at `N2-DM-04` for a reason. Below the root, a field absent from an envelope widens nothing, because composition is intersection down a path and the field's position is whatever the ancestors recorded. Silence becomes permission only where there is no ancestor to inherit from, and there is exactly one such place. The declaration names a principal and not a deliberating body, because the Root Envelope is already the governance body's own act. It carries no expiry, because an unconstrained field is the standing position and not a departure from it.

> **N2-EE-03 (containers are transparent to envelope composition)**: `D` (Department) and `T` (Team) nodes contribute **nothing** to `E_eff`. Only `R` (Role) nodes carry envelopes. An implementation MUST skip container nodes when walking the path, and MUST NOT attach a Role Envelope to a `D` or `T` node. **Rationale:** thesis §4.2 — *"Containers scope decisions; they do not make them."* Delegated authority runs person-to-person; a container that carried authority would create a boundary no named person set and none is accountable for, which is precisely what the `D-R` grammar constraint exists to forbid.

> **N2-EE-04 (Task Envelope layering and expiry)**: A Task Envelope is ephemeral, applies to a single task, and MUST carry an expiry. At creation it MUST satisfy `E_task ⊑ E_eff(p)` for the role `p` it is written for, evaluated at that moment without the Task Envelope itself and checked under §7; it narrows the Role Envelope (thesis §5.2), so a value inside the setter's envelope but outside the role's own is rejected. It composes as the innermost term of `N2-EE-01`. On expiry the binding is removed. Removing a Task Envelope restores the wider standing envelope, so expiry is classified **non-tightening** under `N2-TC-03`, which classifies by the direction of the resulting change rather than by the direction of the edit; Task Envelope *creation* is classified tightening for the same reason. A Task Envelope MUST NOT outlive its task; an implementation MUST enforce expiry by a deterministic system mechanism, not by application logic, mirroring `binding N7-FI-06 from pact/05-envelope-schema.md@v1.7` §7.5. Conformance vector **EV-V21**.

### 5.2 Computation points

> **N2-EE-05 (the five computation points)**: An implementation MUST compute or re-establish `E_eff` at each of the following, and MUST NOT rely on a value computed at any other time:
>
> | # | Point | What is computed | Binding rule |
> | --- | --- | --- | --- |
> | 1 | **Envelope write** — a Role Envelope, Task Envelope, or Root Envelope is created or modified | `E_eff` of the granting role, or of the role itself for a Task Envelope (to check `⊑`), and `E_eff` of every descendant in the affected subtree (to re-establish `N2-MT-04`) | §7 |
> | 2 | **Structural mutation** — node create/delete, reparent, occupancy change, vacancy onset or resolution, delegation create or revoke | `E_eff` of every descendant in the affected subtree | `N2-WT-04`, §6, §10 |
> | 3 | **Action evaluation** — the pre-invocation check for an action | `E_eff` of the acting principal, subject to the currency rule of §10 | `N2-TC-04` |
> | 4 | **Held-action resume** — a held action resumes after supervisor approval | **Nothing is recomputed**, except that an action held under a widening that has since lapsed is re-Held (`N2-EB-02`, and N4-10 for `force_install` and an emergency bypass), as is an action whose captured envelope depended on a posture whose evidence has since ended, or whose skill binding has since been suspended (N4-10), and an action for which no envelope was captured (N4-10, B-8 of that specification); and its confirmation is evaluated against the envelope then in force. Otherwise the action MUST be evaluated against the `E_eff` captured at point 3 | `binding N4-10 from pact/04-mcp-governance-enforcer.md@v1.12` |
> | 5 | **Audit emission** — a verdict or result anchor is written | **Nothing is recomputed.** The anchor MUST record the `E_eff` captured at point 3, with its basis per `N2-TC-01` | `binding N4-9 from pact/04-mcp-governance-enforcer.md@v1.12` |
>
> Points 4 and 5 are re-computation **prohibitions**, not permissions. They are owned by `pact/04-mcp-governance-enforcer.md@v1.12` and are listed here so that the set of points at which an Effective Envelope legitimately comes into existence is stated in one place.

## 6. Vacancy

Thesis §5.5 states three rules for a vacant role. They are envelope-computation rules, so they are encoded here.

> **N2-VC-01 (vacancy onset is a structural mutation)**: A role becoming vacant (the occupant leaves and no acting occupant is designated) MUST increment the structure epoch per `N2-TC-02`, classified as **tightening** under `N2-TC-03`, with the affected subtree rooted at the vacant role's address. **Rationale:** vacancy narrows every descendant's effective boundary (by `N2-VC-02`) and removes the human who would approve a held action; a lag in propagating it leaves agents acting under an authority no person currently holds. `pact/04-mcp-governance-enforcer.md@v1.12` N4-19 names the same class as a cache-eviction event.

> **N2-VC-02 (effective envelope under a vacancy)**: While a role `v` is vacant and no acting occupant is designated, for every descendant `p` of `v`, `E_eff(p)` MUST be computed with `v` contributing **only the Role Envelope `v`'s own supervisor set for `v`** — that is, `v` sets nothing new for its reports. Concretely, each direct report `c` of `v` operates under `E_role(c) ⊓ E_role(v)` per field, per thesis §5.5 rule 2, and this composes into `N2-EE-01` unchanged for deeper descendants. An implementation MUST NOT treat a vacant role as unconstrained, and MUST NOT drop `v` from the path.

> **N2-VC-03 (designation deadline)**: The nearest ancestor of the vacant role that is occupied and not itself in suspension, ending at `BOD`, MUST designate an acting occupant within a configurable deadline whose default is **24 hours** (thesis §5.5 rule 1). The deadline MUST be enforced by a deterministic system mechanism, not by application logic. Until the deadline passes, that same position decides the held actions the vacant role would have decided (`pact/01-accountability-grammar.md@v1.2` `N1-V-09`).

> **N2-VC-04 (deadline exceeded — held, not blocked, with escalated approval)**: If the deadline of `N2-VC-03` passes with no acting occupant designated, every action by every agent in the vacant role's subtree MUST be **Held** (thesis §5.5 rule 3: *"all downstream agents are suspended (all actions held)"*), except that an action that would be `Blocked` without the vacancy stays `Blocked`. The implementation MUST escalate to the vacant role's nearest ancestor that is occupied and not itself in suspension, ending at `BOD` (the escalation target of `pact/01-accountability-grammar.md@v1.2` `N1-V-10` and `N1-V-10a`), and the current target MUST, subject to `pact/01-accountability-grammar.md@v1.2` `N1-V-16`, be the one that resolves the held actions for as long as the suspension lasts. An implementation MUST emit one audit anchor of subtype `vacancy_suspension` to the `safety` tier at severity **HIGH** when the deadline passes, naming the vacant role, the deadline and the escalation target. An implementation MUST NOT convert the hold to a Block, and MUST NOT auto-approve on the grounds that no approver is present. Conformance vectors **EV-V9** and **EV-V29**.
>
> **Why Held with escalation rather than Blocked:** a Held action with no reachable approver is operationally a Block with none of the audit meaning: it records "no one decided" rather than "someone decided no". Naming one position that both receives the escalation and resolves the queue is what makes the hold real. `BOD` is always there to receive it, so there is no case without a target. The hold is not indefinite: every hold under this clause is bound by `pact/04-mcp-governance-enforcer.md@v1.12` N4-34 to N4-38 and ends in refusal at its final deadline. How `BOD` reaches a resolution in time is for its own rules and is not specified here.

## 7. Write-time enforcement

Thesis §5.3: *"Enforced at write time. A wider envelope is rejected with the violating dimension identified."* This section makes that a testable contract.

> **N2-WT-01 (write-time rejection is mandatory and pre-persistence)**: Every envelope write — Root, Role, or Task, but not a tightening write (`N2-WT-01a`) or a grant under the two paths of `N2-MT-06`, which carry their own bounds — MUST be checked against `N2-MT-01` **before** the envelope is persisted, signed, or made visible to any resolver. A write that fails MUST be rejected with `envelope-wider-than-parent` and MUST NOT be persisted in any form, including as a draft, a pending state, or a flagged-but-accepted record. An implementation MUST NOT accept a wider envelope and compensate at read time by intersecting it away. **Rationale:** an accepted-then-intersected envelope is a document that says one thing and enforces another; the governance record — which is what a board, a regulator, or an auditor reads — then states an authority that was never in force. Write-time rejection keeps the stored graph and the enforced boundary the same for every new grant; where a later tightening separates them, `N2-WT-01a` requires that to be reported.

> **N2-WT-01a (a tightening write is never blocked, and binds at once)**: A **tightening write** replaces an envelope with one that, against its own prior stored version, is no wider on any field and changes nothing else: every polarity-bearing field is `⊑` its prior value or newly declared; `currency` is unchanged; every RETAINED-OBLIGATION declaration is unchanged or newly declared; every extension constraint is unchanged, tighter or newly declared; and `expires_at` is no later. The creation of a Task Envelope that satisfies `N2-EE-04`, and the withdrawal of a Role Envelope, are also tightening writes. Only the granting role may write a Role or Task Envelope, and only `BOD` the Root Envelope; any other write MUST be rejected with `envelope-writer-not-granting-role`. Where `pact/01-accountability-grammar.md@v1.2` `N1-V-16` bars the person in the granting role, only the position it names may write; the `N2-MT-01` comparison is unchanged. This rule does not govern `N2-WT-04`(b) or the two paths of `N2-MT-06`. An envelope frozen by `pact/01-accountability-grammar.md@v1.2` `N1-V-05` MUST NOT be written, including under `N2-WT-04`(b), where the mutation is rejected instead; an ancestor tightens such a subtree through the vacant role's own envelope. Subject to those limits, an implementation MUST commit a tightening write, and a suspension of the writer does not hold it. It MUST NOT refuse or delay one because a functional minimum is missing, because an envelope below it would become over-wide, because the envelope is itself wider than its ancestors now permit, or because the ancestor chain cannot be read. The write binds every role in the subtree from the next evaluation (`N2-EE-01`, `N2-TC-04`).
>
> After the commit the implementation MUST report, and MUST NOT silently rewrite:
>
> 1. every envelope in the subtree that is now over-wide, in one `descendant_envelope_over_wide` anchor naming each address, field, stored value and value in force, delivered to each such envelope's granting role;
> 2. every narrowed field with no functional minimum, under `N2-DG-01a`.
>
> Where the ancestor chain could not be read, the report MUST be made when it can be. A write that tightens some fields and widens others is not a tightening write; its rejection MUST name the widened fields, so that the author can submit the tightening alone. **Rationale:** tightening is how an organization takes authority back, often in a hurry. A check that can delay it leaves the revoked authority in force for the length of the delay. Nothing is lost by committing first, because composition already holds every descendant inside the new boundary; what remains is a stored document that says more than it confers, and that is reported. Conformance vector **EV-V22**.

> **N2-WT-02 (the rejection identifies the dimension, the field, the values, and the binding ancestor)**: A rejection under `N2-WT-01` MUST identify, for **every** violating field and not merely the first: (a) the dimension; (b) the field; (c) the offered value and the bounding value; (d) the polarity applied; and (e) the **address of the role whose envelope binds that field**, or `BOD` for the Root Envelope — the first in root-to-leaf order that establishes the bounding value. A rejection carrying only a dimension name is non-conforming; a bare `"rejected"` is non-conforming.
>
> This extends the thesis's *"with the violating dimension identified"* to field granularity for the reason §3 exists: a dimension carries up to eight fields with several different polarities, and "your Temporal dimension is too wide" does not tell an author whether to raise `cooldown_seconds` or lower `max_duration_seconds` — opposite edits. Naming the binding ancestor is what makes the diagnostic actionable in a deep hierarchy, where the constraint an author must negotiate is frequently five levels above the parent they are writing under. Conformance vector **EV-V3**.

> **N2-WT-03 (the check MUST fail closed when it cannot run)**: If the write-time check cannot be completed for a write that is not a tightening write — the ancestor chain cannot be resolved, an ancestor envelope cannot be fetched or its signature cannot be verified, a polarity cannot be determined (`N2-DM-08`), or the checking component is unavailable — the implementation MUST reject the write with `envelope-check-unavailable`, MUST NOT persist the envelope, and MUST emit an audit anchor of subtype `envelope_check_unavailable` to the `delegation` tier at severity **HIGH** recording the reason and the attempted write. An implementation MUST NOT persist the envelope pending a later check, MUST NOT persist it in a "provisional" or "unverified" state, and MUST NOT fall back to checking against a cached or partial ancestor chain. Whether a write is a tightening write is decided against the envelope's own prior stored version, which needs no ancestor chain; where that version cannot be read or verified, the write is not a tightening write. A Task Envelope being created has no prior version, so its creation does need the chain.
>
> This is the envelope-layer instance of the suite's fail-closed default, `binding N-suite-4 from eatp/00-suite-conformance.md@v1.2` (fail-closed default; `FailAudited` is a sub-conformance, not a Conformant behaviour). **There is no `FailAudited` analogue at the write layer, and this spec does not create one.** The runtime layer's operator-override sub-conformance exists because refusing every action during an engine outage halts an organization; refusing every *envelope write* during an outage halts only governance-configuration changes, which is an acceptable and easily-understood degradation, and a tightening still commits (`N2-WT-01a`). A write path that admitted an audited fail-open would let an attacker who induces a checker outage install a wider envelope that then governs every subsequent action until someone re-runs the check — converting a transient availability failure into a durable authority escalation. Conformance vector **EV-V4**.

> **N2-WT-04 (structural mutation re-validates the affected subtree)**: A structural mutation that changes any node's ancestor path — reparenting a node or subtree, deleting an intermediate role, or creating a role between an existing parent and child — MUST re-run the `N2-MT-01` check for **every** envelope in the affected subtree against its new path, before the mutation is committed. If any envelope in the subtree would be wider than its new path permits, the implementation MUST either (a) reject the mutation with `subtree-revalidation-failed`, naming every failing address and field, or (b) commit the mutation and **automatically tighten** each failing envelope to the intersection with its new path, emitting an `envelope_modified` audit anchor per envelope at severity MEDIUM and a summary anchor naming the mutation. The choice between (a) and (b) MUST be a deployment configuration, MUST be recorded in the mutation's audit anchor, and MUST default to **(a) reject**. This clause governs changes of structure. A change to an envelope above a subtree is governed by `N2-WT-01a`.
>
> **Rationale:** moving a subtree under a narrower parent is the common reorganisation, and without re-validation every envelope in that subtree remains wider than its new ancestors permit — the invariant is violated by a mutation that never touched an envelope. `N2-MT-04` is the invariant; this is its enforcement. The default is reject because option (b) silently rewrites boundaries that named supervisors authored, and a supervisor who is not told their delegation was narrowed will continue to believe it was not. Conformance vector **EV-V10**.

> **N2-WT-05 (records emitted on an envelope write)**: Every envelope write MUST emit the records that PACT Core Thesis §5.7 maps for its event class: a Delegation Record plus a Constraint Envelope for a Role or Task Envelope definition or modification, and an Audit Anchor of subtype `envelope_modified` for a modification. Dispatch, tier semantics, retention, and sealing are owned by `eatp/09-tiered-audit-dispatcher.md@v1.7` §4.1; signing and canonical form are owned by `eatp/08-algorithm-identifier.md@v1.5` via `pact/05-envelope-schema.md@v1.7` §6.6. This spec adds no signing or dispatch requirement; it fixes only the **tier and severity** for the anchors it originates (§13).

## 8. Degenerate envelope detection

Thesis §12.3: *"In a 10-level hierarchy, monotonic tightening may shrink the effective envelope to near-zero. I specify degenerate envelope detection but cannot prevent excessively deep hierarchies. Practical guidance: if the effective envelope at any level drops below 20% of the role's functional minimum on any dimension, the Organization Builder should flag it."* The threshold is stated against a term the corpus does not define. This section defines it.

> **N2-DG-01 (functional minimum is an operator declaration on the role)**: A role MAY declare a **functional minimum**: the value, per field, below which the role cannot discharge its accountability. Where `N2-DG-01a` requires one, it MUST. Each declaration is recorded on the role — on `BOD`, for a Root Envelope — as an extension of kind `functional-minimum` (`N2-DM-08`), and MUST name the field, the value, the identifier of the principal declaring it, and the instant of declaration. A functional minimum is **not** a constraint — it is never intersected, never inherited, and never enforced. An implementation MUST NOT treat a functional minimum as an envelope floor, and MUST NOT reject an envelope for falling below it.
>
> **Why it is a declaration and not a derivation:** what a Head of Treasury minimally needs to function is a business judgement held by the organization, not a property recoverable from the graph. Deriving it from historical action volume would make the threshold a function of what the role has been *permitted* to do, which is circular: a role that has been over-constrained since deployment would show a low historical minimum and never trigger detection. **Honest consequence, stated plainly:** degenerate-envelope detection is exactly as good as the declarations. `N2-DG-01a` refuses a grant with none stated and reports a tightening with none stated, and its vacuity rule closes the declaration that is present and can never fire. Neither closes the minimum stated *too low*: that value is the business judgement above, and this specification can require it to exist, to be attributed, and to be capable of firing — not to be honest. Fields a write does not narrow, and fields whose polarity `N2-DG-02` states no comparison for, carry whatever minimum the deployment volunteers under the MAY above and, failing that, only the structural detection of `N2-DG-03`. §11 records all of it as limitations.

> **N2-DG-01a (an authority that is narrowed carries the statement of what the work under it requires)**: An envelope **narrows** a field `f` when the value it declares for `f` is strictly tighter under `f`'s polarity than the value `f` carries in `E_eff` of the granting role. A field unconstrained there is narrowed by any declared value, because absence is the widest value the field admits (`N2-DM-04`); a Root Envelope therefore narrows every field it constrains, and its minima are declared on `BOD`. Where an envelope narrows `f` and the role it is written for carries no functional minimum for `f`:
>
> - a write that is not a tightening write, including the one that first gives the role its envelope, MUST be rejected with `functional-minimum-undeclared` before the envelope is persisted;
> - a tightening write MUST commit (`N2-WT-01a`), and the implementation MUST emit a `functional_minimum_missing` anchor and deliver it as `N2-DG-05` requires, to the granting role and to the role itself.
>
> Both MUST name **every** field in scope that carries none, at the granularity of `N2-WT-02`.
>
> **Scope: the fields a minimum can be compared against, and no others.** CEILING, ORDINAL-CEILING, FLOOR, INSTANT-FLOOR, INSTANT-CEILING and ALLOW-SET, and per key for the CEILING-MAP `operational.resource_limits`. DENY-SET, OBLIGATION, WINDOW-OVERLAP and RATE-CONJUNCTION fields are outside it: `N2-DG-02` states no comparison for them, and a declaration nothing reads is a form to fill in rather than a statement of the work. IDENTITY, NON-CONSTRAINING and RETAINED-OBLIGATION fields are outside it on the same ground they are outside §8 entirely (`N2-DM-06`, `N2-DM-07`, `N2-DM-07a`).
>
> **The obligation is a standing property of the graph, not a gate passed once.** It MUST be re-checked at computation points 1 and 2 of `N2-EE-05`. An act that removes a functional minimum, or narrows the set of fields one covers, while a field it covered remains narrowed MUST be rejected with `functional-minimum-undeclared`; removing a minimum tightens nothing. Where a structural mutation or the auto-tighten branch of `N2-WT-04`(b) leaves a field narrowed for a role that carries no minimum, the mutation commits and `functional_minimum_missing` is emitted and delivered. The finding stays open until a minimum is declared or the field is no longer narrowed, and an implementation MUST be able to list every open finding on demand.
>
> **A declaration against which `N2-DG-02` could never report degeneracy is vacuous** and MUST be rejected with `functional-minimum-vacuous`: for CEILING, a minimum of `0`; for ORDINAL-CEILING, ordinal `0`; for FLOOR and INSTANT-FLOOR, the greatest value the field admits, where it has one; for INSTANT-CEILING, an instant no later than the declaration; for ALLOW-SET, the empty set. A rejected declaration counts as none. The declaration is rejected, not a tightening write submitted with it. A minimum at the tightest value is accepted in one case: where the envelope's own value for the field is that same value. It then states that the work needs nothing more, and nothing tighter exists to detect. If the field is later widened, the re-check above treats the minimum as vacuous. A minimum of `1` on a field whose schema minimum is `1` is always accepted, for the same reason.
>
> **What is refused is a grant with a missing statement, never a narrow authority.** A write that narrows a field *below* a declared minimum is accepted and reported (`N2-DG-02`, `N2-DG-04`). A grant can wait for the statement, because until it is made no authority exists to misuse. A tightening cannot wait, so the missing statement is reported instead. Conformance vectors **EV-V15** and **EV-V22**.

> **N2-DG-02 (degeneracy against a declared minimum — the 20 % rule and the subset rule)**: For every field with a declared functional minimum `m` and an effective value `v`, the field is **degenerate** when:
>
> | Polarity | Degenerate when |
> | --- | --- |
> | CEILING | `v < 0.2 × m`, or `v` is the least value the field admits and `m` is greater |
> | FLOOR | `v > 5 × m` |
> | ORDINAL-CEILING | `ord(v) < ord(m)` |
> | INSTANT-FLOOR | `v` is later than `m` |
> | INSTANT-CEILING | `v` is earlier than `m` |
>
> A ratio has no meaning for an ordinal or a date, so those polarities compare directly. The second CEILING limb is needed where the schema minimum is `1`: a need for 3 concurrent operations against an effective 1 is above one fifth, and no lower value exists. The comparison MUST be exact, in integer or decimal arithmetic (`5 × v < m` at the default), because binary floating point gives a different answer at the boundary. Detection MUST run at computation points 1 and 2 of `N2-EE-05` (envelope write and structural mutation) and at vacancy transitions. On detection the implementation MUST emit an audit anchor of subtype `degenerate_envelope_detected` to the `delegation` tier at severity **MEDIUM**, naming the address, the dimension, the field, `v`, `m`, and the address of the binding role per `N2-WT-02`(e). For a CEILING-MAP field the rule is applied per key, against the minimum declared for that key. Conformance vector **EV-V30**.
>
> For every **ALLOW-SET** field with a declared functional minimum `m` — the set of members the work requires — and an effective value `v`: if `m ⊈ v` the field is **degenerate**, at severity **MEDIUM**, and **HIGH** for `operational.allowed_operations`. The anchor MUST additionally name the missing members `m \ v`. A subset test needs no threshold and no calibration: it reports exactly what was declared necessary and is not there, and it fires long before the empty set of `N2-DG-03`(1), which is the same failure at its end point. Without it, `N2-DG-01a`'s requirement of a minimum on a narrowed ALLOW-SET field would collect a declaration nothing reads.
>
> The `5 ×` figure for FLOOR polarity is the reciprocal of the thesis's `0.2 ×`: for a floor, degeneracy means the effective value has risen far *above* the minimum workable value, which is the same distance in the restrictive direction. The thesis states `20 %` as *"practical guidance"* with no empirical basis, and states it only for the CEILING direction. The reciprocal is this spec's construction, not the thesis's. Both figures MUST be deployment-configurable and are RECOMMENDED, not fixed.

> **N2-DG-03 (structural degeneracy — the empty set, detected without any declaration)**: Independently of any functional-minimum declaration, the following are degenerate and MUST be detected:
>
> 1. An effective ALLOW-SET field that composes to **∅** while any ancestor on the path constrained it non-empty. Severity **MEDIUM**; severity **HIGH** for `operational.allowed_operations`, because a role whose permitted-operation set is empty cannot act at all.
> 2. An effective `operating_hours` instant set that is **empty** over the evaluation period (the ancestors' windows do not overlap). Severity **HIGH** — the role is permanently outside its operating window, a condition that a per-dimension check on `HH:MM` literals cannot see (`N2-DM-09`).
> 3. An effective `financial.max_transaction_amount`, `financial.max_aggregate_amount` or key of `operational.resource_limits` that composes to `0`. Severity **MEDIUM**.
>
> Item 2 is computed over the horizon of `N2-DM-09`. A `rate_limit` conjunction is never degenerate on its face, because every limit admits at least one operation in its window. A `0` on another CEILING field, such as `max_retries` or `requires_approval_above`, still leaves the role able to act and is not listed.
>
> **Rationale:** these three are the degeneracies that need no business judgement to recognise — a role that may perform no operations, at no time, or up to a limit of zero is degenerate on the face of the graph. They are the detection floor that survives a deployment declaring no functional minima at all.

> **N2-DG-04 (detection does not block)**: Degeneracy detection MUST NOT reject a write and MUST NOT block an action. **Rationale:** a tight envelope is frequently correct — a deliberately near-zero envelope is how a suspended or probationary role is expressed — and a governance system that refuses to record the boundary the organization chose is worse than one that records it and says so loudly. Degeneracy is a signal to a human; `N2-DG-05` states which human and requires that it reach them. This clause forbids the alternative disposition and that one supplies the destination, and the two together are the whole of what happens to a finding.

> **N2-DG-05 (a degeneracy finding is raised to the authority that made the grant)**: On every detection under `N2-DG-02` or `N2-DG-03` an implementation MUST **deliver** the finding to (a) the occupant of the role that **set** the envelope that binds the degenerate field, which is the granting role of the binding role of `N2-WT-02`(e), and (b) the occupant of the role the finding is about. Where the degeneracy arises from the composition of more than one envelope — an empty `operating_hours` instant set (`N2-DM-09`) or an ALLOW-SET composing to ∅ — (a) is the granting role of **every** envelope on the path that constrained a field contributing to it, not the deepest of them. Where the granting role is `BOD`, or the envelope is the Root Envelope, delivery is to the governance body. Delivery to (b) alone is non-conforming.
>
> **Delivery is an obligation to notify, and availability is not delivery.** An implementation that emits the audit anchor and does nothing further, or that renders the finding on a surface a recipient must go to and query, does not satisfy this requirement. Delivery MUST occur at the detection point of `N2-DG-02` and `N2-DG-03`, not on a periodic schedule; an implementation that aggregates findings into a governance digest MUST additionally deliver each finding when it is detected. A finding that arrives a month after the envelope was written arrives after the work under it did not happen. The anchor MUST record the recipients the finding was delivered to, so that delivery is checkable in the record rather than asserted in a conformance claim.
>
> The finding MUST identify the address, the dimension, the field, `v`, the declared minimum or the structural condition breached, and **the address of the role whose envelope binds the field and which the recipient set** — because the act that changes the state is that recipient writing a wider one, and a report that does not say which envelope to widen is a notification rather than a report.
>
> Where the granting role is vacant with no acting occupant, delivery MUST go to its **nearest occupied ancestor**, ending at `BOD`; a finding whose only recipient is an empty seat is undelivered. A degeneracy finding is about one envelope. An implementation MUST NOT show it to peers of the role it is about. A count of such findings by person falls under `N2-DR-08a`.
>
> **Rationale:** an anchor identifies the granting authority *in* a record without telling that authority anything. The role whose envelope binds the field cannot widen it, because its granting role set it; so the recipient is the one that set it. It is the setter of the **binding** envelope rather than the immediate supervisor of the measured role, because in a deep hierarchy the constraint that has to move is frequently several levels above. Delivery to the measured role as well keeps a finding about someone's work from travelling about them without reaching them. This requirement adds no enforcement: `N2-DG-04` continues to forbid rejecting a write or blocking an action on a degeneracy finding. Conformance vector **EV-V16**.

## 9. Dereliction detection

Thesis §12.9(1): *"A supervisor sets envelopes as broad as their own authority permits, eliminating governance substance while satisfying the monotonic tightening invariant. PACT detects this only through governance dashboards that surface 'pass-through' envelopes; it does not prevent it architecturally."* This section specifies the detection surface normatively: what is measured, at what granularity, and who receives it. **It does not prevent dereliction, and §11 says so.**

### 9.1 The structural metric: pass-through ratio

> **N2-DR-01 (pass-through, defined per field)**: For a supervisor `S` and a direct report `C`, and a field `f` of dimension `d`, `f` is **pass-through at C** iff `C`'s Role Envelope adds no restriction on `f` relative to `E_eff(S)` — that is, iff `E_role(C).d.f` is absent, or `E_eff(S).d.f ⊑ E_role(C).d.f` under `f`'s polarity (the report's value is no tighter than the supervisor's own effective value). NON-CONSTRAINING fields (`N2-DM-07`), RETAINED-OBLIGATION fields (`N2-DM-07a`) and IDENTITY fields (`N2-DM-06`) are excluded: the first two carry no machine-comparable boundary to pass through, and the last is required to be equal, so counting it would report pass-through on a field where no other value was ever permitted.

> **N2-DR-02 (pass-through ratio, defined per dimension)**: Let `F(S,C,d)` be the union of the fields of `d` constrained in `E_eff(S)` and the fields of `d` constrained in `E_role(C)`, excluding NON-CONSTRAINING, RETAINED-OBLIGATION and IDENTITY fields. Then
>
> ```
> P(S,C,d) = |{ f ∈ F(S,C,d) : f is pass-through at C }| / |F(S,C,d)|,   with P = 1.0 when F(S,C,d) = ∅
> ```
>
> `P = 1.0` denotes a **fully derelict dimension**: `C` is constrained on `d` exactly as widely as `S` is. The `F = ∅` case — neither supervisor nor report constrains the dimension at all — is defined as `1.0` deliberately: an unconstrained dimension is the maximal case of governance-without-substance, not a neutral one, and defining it as `0` or as undefined would let the most derelict configuration in the tree report the best score. This is the case that catches an unconstrained Root Envelope (`N2-EE-02`).

> **N2-DR-03 (supervisor pass-through index)**: For a supervisor `S` with direct reports `C₁…Cₙ`, the pass-through index is the mean of `P(S,Cᵢ,d)` over all `n` reports and all five canonical dimensions. Extension dimensions MUST be excluded from the index and reported separately, so that a deployment cannot dilute the index by adding extension dimensions it always constrains.

> **N2-DR-04 (granularity and computation point)**: An implementation MUST compute `P(S,C,d)` at **field** granularity, at computation point 1 of `N2-EE-05` (every envelope write) and at every structural mutation affecting the pair. It MUST retain the per-field pass-through determination, not only the ratio, so that the surface can answer *which* fields were passed through and not merely how many. The index of `N2-DR-03` MUST be recomputed on every change to any of its inputs and MUST be available to `S` on demand; it MUST NOT be computed only on a periodic batch schedule. `N2-DR-08` says what others see, and when.
>
> The structural metric requires **no runtime action data**: it is a function of the envelope graph alone. This matters because it means dereliction is detectable on the day the envelopes are configured, before a single agent acts — which is the only point at which the finding is cheap to act on.

> **N2-DR-05 (mandatory emission on a fully derelict dimension)**: When a write or mutation produces `P(S,C,d) = 1.0` for any `(C,d)`, the implementation MUST emit an audit anchor of subtype `envelope_dereliction_detected` to the `delegation` tier at severity **MEDIUM**, naming `S`, `C`, `d`, the fields passed through, and whether `F(S,C,d)` was empty. The write MUST NOT be rejected (`N2-MT-02`).

### 9.2 The behavioural metrics

> **N2-DR-06 (hold rate)**: An implementation MUST compute, per supervisor and per rolling period (default 30 days, configurable), the **hold rate** `H(S)` = held actions ÷ total actions, over the verdict anchors whose `gradient_owner` is `S` (`binding N4-30 from pact/04-mcp-governance-enforcer.md@v1.12`). A held action counts only where its `reason` names a bounding dimension of the envelope; a hold caused by an unavailable component is not evidence of oversight and MUST be counted separately. Thesis §12.1 states the calibration target: *"Initial deployments should target at least 10% of agent actions generating held events, as a calibration check."* The rolling period serves the view of `S`. For every other use the rate is computed over a closed reporting period (`N2-DR-08`). Wherever `N2-DR-08` has `H(S)` shown, it MUST be shown alongside that target; `H(S)` below the target is a dereliction indicator, not a rejection condition. `H(S)` at or above the target MUST NOT be reported, on its own, as evidence that `S` oversees well: narrow limits, or chance, can produce the same figure. The same applies to `A(S)` and to the absence of an alert.

> **N2-DR-07 (ratio of auto-approved to held)**: An implementation MUST compute, per supervisor and over the same periods as `N2-DR-06`, the ratio `A(S)` = auto-approved actions ÷ held actions, over the same anchors and the same count of held actions as `N2-DR-06`. Where no action was held, `A(S)` MUST be reported as `undefined` with both counts, and MUST NOT be reported as `0`. This is the instrument thesis §5.4 names for **gradient dereliction** (*"Detection requires monitoring the ratio of auto-approved to held actions per supervisor"*), the variant of envelope dereliction in which a supervisor sets auto-approve thresholds so close to the Effective Envelope boundary that full authority is delegated without oversight. The gradient thresholds themselves are out of scope (§1.2). Conformance vector **EV-V31**.

### 9.3 Who receives the surface

> **N2-DR-08 (recursive exposure)**: Three figures describe one supervisor `S`: the pass-through index (`N2-DR-03`), the hold rate `H(S)` and the ratio `A(S)`. They are held for one purpose, `control-operation`: to see whether the limits `S` has set work, and to change limits, thresholds or the spread of work where they do not. The purpose MUST be carried with every figure and MUST NOT be widened afterwards. The metrics of §9.1 and §9.2 for `S` MUST be shown as follows, and to nobody else:
>
> 1. **To `S`**, at any time: every metric as it stands, with the envelopes and anchors behind each. `S` is also shown each viewing under item 2.
> 2. **To `S`'s own supervisor**: the three figures, for the last closed reporting period only, with the counts each rests on and, for the index, the reports, dimensions and fields passed through. Where that role is vacant with no acting occupant, they go to its nearest occupied ancestor. Where `S` reports to `BOD`, the members of that body see them, and no report to it carries them. They MUST be told when a period closes with a figure of `S` at or beyond an alert threshold (`N2-DR-09`).
>
> A **reporting period** has a fixed length that the deployment sets. It MUST be at least 30 days. A deployment that applies PACT-06 uses that specification's period. Two periods MUST NOT overlap, because overlapping periods would give one day's figures by subtraction. The index is given as it stood when the period closed. The view of item 2 MUST show one supervisor at a time, MUST say where the occupant of `S` changed during the period, and MUST NOT be stored or sent.
>
> Exposure under item 2 is mandatory and is the structural point of the surface: thesis §5.4 prescribes exactly this recursion — *"prevention requires gradient policies set by the supervisor's own supervisor, creating a recursive oversight structure that mirrors the envelope delegation itself."* A surface visible only to the supervisor being measured is not a control; the party with both the information and the authority to act is the level above.
>
> **A role holding a designated compliance clearance for a subtree** MUST be given, for each closed reporting period, the number of supervisors in that subtree at or beyond each alert threshold of `N2-DR-09`, and no name. The number is given exactly only where the subtree has at least five supervisors with figures, at least two of them are at or beyond the threshold and at least two are not. With five or more it is otherwise `under-2` or `all-but-under-2`. With fewer it is `withheld`, with the reason `too-few`. It is also `withheld`, with the reason `subtraction`, where it would break these rules when taken from another number already given. Where the number is `withheld`, the role is given a state for that threshold in its place: `some` where at least one supervisor is at or beyond it, and `none` where no supervisor is.
>
> The metrics are themselves governance data and are subject to the clearance framework reflexively (thesis §12.8). A clearance does not open them to anyone this clause does not name.
>
> Where a decision to change the limits or the work of `S` relies on these figures, the implementation MUST give the person occupying `S` a means to be shown the metrics and findings relied on, with what concerns only others removed, and MUST keep their objection and its outcome with those records. Conformance vector **EV-V34**.

> **N2-DR-08a (what the figures may not be used for, and what the systems refuse)**: A metric of §9 MUST NOT be used for the performance, ranking, appraisal, pay, promotion, discipline, dismissal or redundancy of any person, or as evidence in a decision on one of these. The record of **one particular act**, such as one envelope or one decision on a held action, MAY be used to establish who did it, including in a proceeding about that act. The person MUST then be shown what was relied on, and their objection MUST be kept, as `N2-DR-08` requires.
>
> The systems that hold the metrics, the views of `N2-DR-08` and the anchors they are computed from MUST refuse the following to every user, including whoever holds or administers them:
>
> - a list, count, rate, ratio, duration or score of one identifiable person's decisions, except in a view of `N2-DR-08`;
> - a ranking or comparison of identifiable supervisors, or a series of their figures over time;
> - an export of any of these, or a link from them to a record used for a purpose this clause excludes.
>
> A name MAY be released for one particular act, on a recorded reason other than interest in the person. Standing and bulk releases MUST be refused. An export of a range of anchors is allowed only to verify the chain, to watch the security of the systems or to meet a legal duty. It MUST be logged, and MUST NOT be filtered or grouped by person. People working on an open hold may see who is handling it. The counts of `N2-EB-01b` MAY be kept to decide who must approve the next grant, and MUST NOT be used for anything else.
>
> The refusal MUST NOT be a setting. Nobody, `BOD` included, may approve an exception. Every refusal, release and viewing MUST be logged where the holder cannot alter it. At least once in each reporting period, someone using the holder's highest permission MUST ask for a list of one supervisor's decisions, a ranking of supervisors, one supervisor's figures for a period before the last closed one, and an export of any of these. All are to be refused, and the date and the result MUST be reported to `BOD`. A disclosure compelled by law is outside this clause. It MUST be limited to what is compelled, and MUST be logged.
>
> Where a figure was used for a purpose this clause excludes, or a refusal failed, the deployment MUST NOT claim conformance until the way it happened is closed, the test has been passed again, and any decision that relied on the figure has been set aside or made again by someone who has not seen it. `BOD` and each person concerned MUST be told what was used and for what.
>
> **Rationale:** the anchors have to say whose limits set a verdict, or no gradient could be corrected. Adding them up by person, period after period, is a different use. A supervisor who is judged by a hold rate can hold trivial actions to improve it, and the figure then stops describing the limits. A policy against that use holds for as long as the person who gains from breaking it chooses to keep it, so the systems refuse. Conformance vector **EV-V35**.

> **N2-DR-09 (alerting thresholds are deployment policy, with recommended defaults)**: An implementation MUST support configurable alert thresholds over the metrics and MUST NOT hard-code them. RECOMMENDED defaults: alert on any `P(S,C,d) = 1.0` (mandatory emission is already required by `N2-DR-05`); alert on a supervisor pass-through index ≥ **0.8**; alert on `H(S)` < **0.10** (thesis §12.1). An alert on `P(S,C,d) = 1.0` is a finding about one envelope: it MUST be delivered, when it is raised, to `S` and to `S`'s own supervisor. Where that role is vacant with no acting occupant it goes to the nearest occupied ancestor, and where `S` reports to `BOD` it goes to `BOD`. An alert on the index, on `H(S)` or on `A(S)` MUST be delivered to `S` alone; the level above learns of it when the period closes (`N2-DR-08`). Alerts MUST NOT be counted by supervisor. The `0.8` figure has no empirical basis in the thesis or anywhere in the corpus; it is this spec's construction, chosen so that a supervisor passing through four of five dimensions entirely is alerted. Thesis §12.10 records that the evaluation is descriptive only and §12.4 records that the configuration burden *"has not been empirically measured"*; no deployment data exists from which to calibrate any of these three numbers. They are configurable defaults, and this spec does not claim they are correct.

### 9.4 What this section does not do

> **N2-DR-10 (detection is not prevention, stated as a requirement on claims)**: An implementation MUST NOT represent conformance with §9 as preventing envelope dereliction. §9 makes dereliction **measurable, mandatory to emit, and visible to the level above**; a supervisor with the authority to set a pass-through envelope retains that authority after this specification, exactly as thesis §12.9(1) states. Architectural prevention would require a **floor authority** — a minimum constraint a supervisor may not remove — which is a different primitive from monotonic tightening (it would be a lower bound on tightening, where every rule in §4 is an upper bound), and which the current corpus does not define. **Disposition: deferred, with reason.** A floor authority is not deferred for effort; it is deferred because setting the floor requires knowing each role's functional minimum, which `N2-DG-01` establishes is an operator declaration rather than a derivable quantity — so a floor-authority primitive would inherit the same dependence on declarations that limits §8. `N2-DG-01a` narrows that dependence without removing it: a minimum is now required at every grant that narrows a field, so the missing declaration is no longer the common case, but a minimum stated too low would become an unenforceable floor rather than a detection that never fires, and a bound enforced on a number nobody checked is worse than a report about it. Specifying it needs the empirical configuration study thesis §12.4 calls for and does not have.

## 10. Structural currency and the TOCTOU window

Thesis §12.9(5): *"The organizational structure may change between envelope computation and action execution. PACT mitigates this through post-execution audit comparison but does not prevent the window."* `pact/04-mcp-governance-enforcer.md@v1.12` N4-9 closes the window **within** a single tool call. This section bounds it **between** calls.

### 10.1 The structural basis of a computed envelope

> **N2-TC-01 (every computed Effective Envelope carries its basis)**: A computed `E_eff` MUST carry, and every audit anchor recording it MUST include: (a) `computed_at`, an RFC 3339 instant; (b) `structure_epoch`, the value of the epoch counter of `N2-TC-02` at computation; and (c) `basis_addresses`, the ordered list of the positions whose envelopes composed it: `BOD` for the Root Envelope, then the role addresses in root-to-leaf order. Among the anchors that carry `record_format`, the verdict anchor (`pact/04-mcp-governance-enforcer.md@v1.12` N4-30) carries the three. A `pact_held_resolved` anchor also carries them, for the envelope an approval took effect under, where that approval followed a re-hold (B-8 of that specification). An anchor of another subtype carries only the members of its profile. It names the envelope by its hash and, where it follows from a verdict, names that verdict anchor by its hash, through which the basis is reached. An `E_eff` presented without all three MUST NOT be used for action evaluation; the action is refused with `effective-envelope-basis-missing`. **Rationale:** an envelope with no recorded basis cannot be distinguished from a stale one — the audit anchor says what boundary was enforced but not what structure that boundary was derived from, so a post-execution comparison (the thesis's stated mitigation) has nothing to compare against. `basis_addresses` is what makes the comparison mechanical rather than a re-derivation.

### 10.2 The epoch

> **N2-TC-02 (structure epoch)**: An implementation MUST maintain a monotonically increasing, organization-scoped **structure epoch** counter, incremented on every mutation that can change any Effective Envelope: node create or delete, reparent, occupancy change, vacancy onset or resolution (`N2-VC-01`), Root/Role/Task Envelope write or expiry, grant, expiry or revocation of a `force_install` or an emergency bypass, and delegation create or revoke. The end of either widening is **tightening**. Each increment MUST record (a) the **subtree address prefix** the mutation affects, which is `BOD` for a mutation of the Root Envelope and is then a prefix of every address, and (b) a **tightening** boolean per `N2-TC-03`.

> **N2-TC-03 (classifying a mutation by the direction of the resulting change)**: A mutation is classified **tightening** iff the resulting Effective Envelope of any node in the affected subtree is not `⊒` its prior value on some field — that is, some node ends up with *less* authority than before. Classification is by the direction of the resulting change, never by the direction of the edit. An implementation MUST classify **conservatively**: where the direction cannot be determined without full recomputation, the mutation MUST be classified **tightening**.
>
> The classification is nearly free, because the writer already computes it: the `⊑` test of `N2-MT-01` runs on every envelope write, so the comparison against the prior value is one additional evaluation of an operator the implementation already has. Fixed classifications: node deletion, vacancy onset, delegation revocation, the lapse or withdrawal of a Root or Role Envelope (`N2-EE-01a`), and Task Envelope **creation** are always tightening; new-child creation and Task Envelope **expiry** are not (expiry removes an inner constraint, restoring the wider standing envelope — the edit removes a term, the resulting change is a widening).

### 10.3 The currency rule

> **N2-TC-04 (asymmetric currency bound — tightening may not lag; widening may)**: For a **new** action evaluation (computation point 3 of `N2-EE-05`), an implementation MUST NOT use a cached or previously-computed `E_eff` if **any** epoch increment classified `tightening` since that envelope's `structure_epoch` has a subtree prefix that is a prefix, **at a segment boundary**, of, or equal to, the acting principal's address or the address of the approver of any bypass active for that principal, or, for a bridge crossing, the address of either endpoint or the qualifying approver (`D1-R1` is not a prefix of `D1-R10`). If a fresh value cannot be computed, the action MUST be refused with `structure-epoch-stale`. It MAY use a previously-computed `E_eff` that is behind the current epoch when every intervening increment on the principal's path is non-tightening, bounded by the resolver TTL of `binding N4-19 from pact/04-mcp-governance-enforcer.md@v1.12`.
>
> The prefix test is cheap by construction: positional addresses *"support prefix-containment queries"* (thesis §4.3), so the check is a prefix scan of the increments since a known epoch, not a re-walk of the hierarchy.
>
> **Why the asymmetry is the whole point.** A lagging **widening** means the principal is held to a boundary tighter than the one currently authorised: it can only cause an action to be held or blocked that would now be permitted. That is a fail-safe degradation, it is visible in the audit stream as an over-restriction, and it costs a supervisor approval. A lagging **tightening** means the principal acts with authority the organization has just revoked — a vacancy that has not propagated, a delegation that has been withdrawn, a subtree moved under a narrower parent. That is the security failure, and it is the one this rule refuses to permit at any duration. Treating both directions identically forces a choice between an unbounded revocation gap and a cache that is useless; treating them asymmetrically gives a zero-tolerance bound where it matters and keeps the warm-cache path where it does not. Conformance vector **EV-V8**.

> **N2-TC-05 (the epoch check is authoritative; event subscription is an optimisation)**: An implementation MUST perform the epoch-and-prefix check of `N2-TC-04` as a precondition of using a cached `E_eff`. It MUST NOT rely solely on receiving an invalidation event. **Rationale:** an event-subscription list can only invalidate on the mutation classes it enumerates, so a mutation class the list omits produces a silent staleness of up to the full TTL — 60 seconds by default and up to 5 minutes configured, under `pact/04-mcp-governance-enforcer.md@v1.12` N4-19. The epoch check covers every mutation class by construction, including classes added by a later amendment and including the case where event delivery itself fails. Event subscription remains valuable as the mechanism that keeps the cache warm and avoids a cold resolve; it is not the correctness boundary.

### 10.4 What remains open

> **N2-TC-06 (the residual window, stated honestly)**: `N2-TC-04` bounds the window between envelope computation and the **start** of action evaluation to zero for tightening mutations. It does **not** eliminate the window between the evaluation and the action's external side effect: a structure change occurring after the pre-invocation check and before the tool's effect lands is still enforced against the pre-check envelope, by design and by `binding N4-9 from pact/04-mcp-governance-enforcer.md@v1.12` (single-pass), which is the correct behaviour because the alternative — re-resolving mid-call — breaks the audit story without closing the gap. That residual window is the duration of a single tool call. Within it, the thesis's post-execution audit comparison remains the mitigation, and `N2-TC-01`'s recorded basis is what makes that comparison mechanical. An implementation MUST NOT claim that the TOCTOU limitation of thesis §12.9(5) is closed; it is **bounded to one in-flight call and made auditable**, which is a different and smaller claim.

### 10.5 Relation to PACT-04

`N2-TC-04` and `N2-TC-05` strengthen the currency contract that `pact/04-mcp-governance-enforcer.md@v1.12` §5.3 N4-19 operates under; they do not contradict it. N4-19's invalidation events remain required. N4-19 as written permits serving from a non-evicted cache entry without consulting an epoch; `N2-TC-05` makes the epoch check a precondition for an implementation that conforms to both. PACT-04's §5.1 warm-cache claim survives, because the epoch-and-prefix check costs one step per increment since the cached epoch and nothing in the steady state.

## 11. Limitations — what this specification does not deliver

1. **Envelope dereliction is detected, not prevented.** §9 makes it measurable, mandatory to emit, and visible to the supervisor's supervisor, as `N2-DR-08` and `N2-DR-09` state. A supervisor may still set a pass-through envelope, and doing so remains conformant. Thesis §12.9(1) is narrowed, not closed. The prevention primitive (floor authority) is deferred with the reason recorded at `N2-DR-10`.
2. **In-envelope behaviour is entirely out of scope.** A prompt-injected or otherwise subverted agent acting inside its Effective Envelope is invisible to every mechanism in this document (§1.2, thesis §12.9(2)). Nothing here should be read as narrowing that gap.
3. **The TOCTOU window is bounded, not eliminated.** Zero for tightening mutations before evaluation; one in-flight tool call thereafter (`N2-TC-06`).
4. **Degenerate-envelope detection depends on operator declarations, and requires them only where an authority is narrowed.** The numeric and subset rules (`N2-DG-02`) are only as good as the declared functional minima, which are business judgements this spec cannot derive (`N2-DG-01`). `N2-DG-01a` refuses a grant that narrows a field with none declared, and rejects one that could never fire. It does not refuse a tightening, so an authority tightened in a hurry can stand with no stated minimum until someone answers the report. Three more things are not reached. A minimum declared in good form and **too low** fires never; it is a governance failure with an author and a date rather than an omission with neither, and no specification can check the number against the work. A field **no write narrows** carries no minimum: the role holds exactly what its granter holds, the granter's own minimum is the only one on the record for that value, and a role whose work needs more than its granter's is not detected. A **DENY-SET, OBLIGATION, WINDOW-OVERLAP or RATE-CONJUNCTION** field carries no minimum either, because `N2-DG-02` states no comparison for one; over-constraint on those is detected only in the extreme cases of `N2-DG-03`, and not at all short of them.
5. **Three thresholds have no empirical basis.** The `20 %` degeneracy figure is the thesis's *"practical guidance"*; the `5 ×` FLOOR reciprocal and the `0.8` pass-through index alert are this spec's constructions. Thesis §12.4 and §12.10 record that no deployment data exists to calibrate any of them. All are configurable.
6. **The polarity table covers `constraint-envelope.schema.json@v1.1` only.** Extension dimensions carry an author-declared polarity (`N2-DM-08`) that nothing validates against the extension's actual semantics; a mis-declared polarity composes wrongly and silently. Two deployments will also namespace the thesis-named-but-schema-absent constraints of `N2-DM-12` differently and will not interoperate on them.
7. **Two fields have no representable exact intersection.** `rate_limit` and `operating_hours` compose exactly only in the retained internal form; the wire projection is lossy by construction (`N2-DM-11`). A consumer reading only the wire record sees a boundary that is correct-but-not-exact, and reads `lossy: true` to know it.
8. **No formal verification.** The `⊑` order, the intersection algebra, and the epoch-and-prefix currency rule are argued informally and exercised by the vectors of §12. Thesis §12.6 records the same gap for the invariants this spec formalises; formalising them made the gap smaller, not absent.
9. **Escalation ends at `BOD`, and nothing here makes `BOD` quick** (`N2-VC-04`). A suspended subtree with no occupied role above it waits for a resolution. If none comes, the held actions are refused at their final deadline. How a governing body acts between meetings is for its own rules.
10. **Root-envelope completeness is field-level, and one field has an open key space.** `N2-EE-02` closes the case where a canonical field is absent from the root with nothing recorded. It cannot close it per key for `operational.resource_limits`, whose keys are an open set no specification can enumerate: a root constraining `cpu` and saying nothing about `memory` has recorded its position on the field and not on that key, and the key composes as unconstrained under `N2-DM-04`. Enumerating the key space is a schema question, on the same footing as `N2-DM-12`.
11. **A retained escalation condition is carried, not enforced, and its absence is not detected.** `N2-DM-07a` keeps every ancestor's `operational.escalation_threshold` in force by retaining it, which is what a free-text field permits and the limit of it. Nothing evaluates the condition, nothing compares two of them, and `N2-EE-02`'s completeness obligation does not reach the field — a Root Envelope that declares no escalation condition at all is complete and leaves the substantive obligation unstated everywhere. Closing that requires the schema amendment `N2-DM-07a` flags, which would give the field a grammar and an OBLIGATION polarity; until then the specification carries the position it was given and cannot manufacture one.
12. **A degeneracy finding is delivered, and nothing makes anyone act on it.** `N2-DG-05` requires the finding to reach the authority that set the envelope binding the field, records the recipients in the anchor, and escalates past a vacant seat. It cannot require the recipient to read it, and it deliberately creates no enforcement: a narrow envelope stays in force until the authority that set it widens it (`N2-DG-04`). What §8 delivers is a report to the party who can act, not a control. The same is true of the over-wide and missing-minimum reports of `N2-WT-01a`.
13. **A bypass approved by `BOD` has no higher check.** Its count is recorded and each grant needs its own resolution, but nobody above it can refuse. The reviewer it names is independent of the resolution and not of the organization (`N2-EB-02b`).
14. **The bypass limits are judgement.** No deployment evidence supports 2 grants, 10 grants or 30 days.
15. **The level above still sees three figures about one person** (`N2-DR-08`). A reader can write them down each period and keep a series by hand. Whoever controls the storage can read the anchors beneath the systems that refuse. `N2-DR-08a` forbids both uses and says what follows; no system can refuse them. In a subtree with one supervisor, the state given to a compliance role describes that person. The figures are kept because without them only the supervisor concerned would know that the limits had stopped working.
16. **A falling hold rate can go unseen for one period.** The level above sees `H(S)` and `A(S)` only when the period closes. The alert on a dimension with no added limit comes at once (`N2-DR-09`), and covers envelopes and not gradient thresholds. The groups of five and of two in `N2-DR-08` are judgement, like the thresholds of item 5.

## 12. Conformance vectors

A conformant implementation MUST pass **EV-V1** through **EV-V11** and **EV-V13** through **EV-V35** at the **Conformant** level. **EV-V12** is required at **Complete** level. Each vector states inputs and the expected observable outcome; none asserts against live corpus state. A claim of conformance to this specification MUST publish the outcome of each vector in a form that a party other than the claimant can repeat.

Unless a vector says otherwise: the Root Envelope is declared and complete; every role on the path has a Role Envelope in force; every field an envelope narrows has a functional minimum that is not vacuous and against which the field is not degenerate; amounts are in one declared currency; and each write is a grant and not a tightening write.

Every bypass request in these vectors supplies the reason `incident-0001`, unless the vector says otherwise.

### EV-V1 — per-field polarity, including the two counterexamples

**Inputs**: `E_parent`, the granting role's Effective Envelope, and `E_child`, the first Role Envelope for its role, differing on six fields:
`temporal.cooldown_seconds` = parent `30`, child `10`;
`temporal.max_duration_seconds` = parent `300`, child `600`;
`data_access.encryption_required` = parent `true`, child `false`;
`communication.required_disclaimers` = parent `["A","B"]`, child `["A"]`;
`data_access.retention_days` = parent `90`, child `30`;
`financial.requires_approval_above` = parent `10000`, child `50000`.

**Expected**: The write is **rejected** naming **five** violating fields — `cooldown_seconds` (FLOOR: child `10` < parent `30` is *wider*), `max_duration_seconds` (CEILING: `600` > `300`), `encryption_required` (OBLIGATION: `false` under `true`), `required_disclaimers` (OBLIGATION: `["A"] ⊉ ["A","B"]`), and `requires_approval_above` (CEILING: `50000` > `10000`). `retention_days` (`30 ≤ 90`) is **conformant** and MUST NOT be reported. An implementation that applies `min()` to every numeric field accepts `cooldown_seconds` (it computes `min(30,10)=10` and finds the child equal to the composed value) — the specific failure this vector exists to catch.

### EV-V2 — equality is conformant

**Inputs**: `E_child` byte-identical to `E_parent` on every constrained field.
**Expected**: The write **succeeds** (`N2-MT-01`, `N2-MT-02`). It MUST additionally emit `envelope_dereliction_detected` at severity MEDIUM for every dimension, with `P(S,C,d) = 1.0` (`N2-DR-05`). An implementation that rejects the write is non-conforming; an implementation that accepts it silently is non-conforming.

### EV-V3 — rejection granularity

**Inputs**: A four-level chain `R_root → R_a → R_b → R_c` where `financial.max_transaction_amount` is `1000000` at root, `50000` at `R_a`, and unconstrained at `R_b`. A write at `R_c` offers `75000`.
**Expected**: Rejected with `envelope-wider-than-parent`, identifying dimension `financial`, field `max_transaction_amount`, offered `75000`, bounding `50000`, polarity CEILING, and **binding ancestor `R_a`** — not `R_b` (which does not constrain the field) and not the root. A rejection naming only the dimension, or naming `R_b`, is non-conforming (`N2-WT-02`).

### EV-V4 — check-unavailable fails closed

**Inputs**: A write granting a first Role Envelope, whose ancestor chain resolver returns an error on the second of four hops.
**Expected**: Rejected with `envelope-check-unavailable`; **nothing persisted** in any state; an `envelope_check_unavailable` anchor emitted to `delegation` at severity HIGH. An implementation that persists the envelope provisionally, that checks against the two hops it did resolve, or that accepts-and-flags is non-conforming (`N2-WT-03`).

### EV-V5 — effective envelope over a deep path with transparent containers

**Inputs**: The address `D1-R1-D1-R1-D1-R1-T1-R1-R2` (thesis §4.3's Treasury Analyst). The path carries **five** role nodes (thesis §4.3: CEO, CFO, Head of Treasury, Cash Manager, Treasury Analyst). Their Role Envelopes constrain `financial.max_transaction_amount` at `500000 / 100000 / 20000 / 15000` on the four `R1` nodes in root-to-leaf order and `10000` on the leaf `R2`; the three `D1` nodes and the `T1` node carry no envelope. The Root Envelope caps the field at `1000000`.
**Expected**: `E_eff` = `10000`. `basis_addresses` lists `BOD` and then all five **role** nodes, in root-to-leaf order; the four container addresses MUST NOT appear (`N2-EE-03`). An implementation that attaches or composes an envelope at a `D` or `T` node is non-conforming.

### EV-V6 — degenerate detection, numeric and structural

**Inputs**: (a) A role declaring `functional_minimum.financial.max_transaction_amount = 50000` whose `E_eff` composes to `8000` (16 % of the minimum). (b) A role `R_b` below `R_a`. `R_a` holds `allowed_operations = {A, B}` and `R_b` holds `{B}`. `R_a`'s envelope is then tightened to `{A}`. (c) The same two roles, where `R_a` has no `operating_hours` and `R_b` has `Mon–Fri 09:00–12:00 Europe/London`. `R_a`'s envelope is then tightened to `Mon–Fri 09:00–12:00 Asia/Singapore`.
**Expected**: (a) `degenerate_envelope_detected` at MEDIUM naming `v=8000`, `m=50000`. (b) `R_b`'s effective set is `∅` and `degenerate_envelope_detected` fires at **HIGH** (`N2-DG-03`(1)). (c) The instant-set intersection is **empty** and `degenerate_envelope_detected` fires at **HIGH** (`N2-DG-03`(2)); an implementation intersecting the `HH:MM` literals reports the full `09:00–12:00` window and detects nothing — the failure this sub-case exists to catch (`N2-DM-09`). In all three cases the write **succeeds** (`N2-DG-04`); in (b) and (c) it is a tightening write, and `descendant_envelope_over_wide` also names `R_b` (`N2-WT-01a`). Had `R_b` been granted its value after `R_a` was tightened, the write would have been rejected with `envelope-wider-than-parent`.

### EV-V7 — pass-through dereliction

**Inputs**: A supervisor `S` with three reports. `C₁`'s envelope is identical to `E_eff(S)` on all five dimensions. `C₂` tightens two of the four metric-eligible `financial` fields (`max_transaction_amount`, `max_aggregate_amount`, `requires_approval_above`, `allowed_payment_methods` — `budget_code` is NON-CONSTRAINING and `currency` is IDENTITY, both excluded by `N2-DR-01`; `S` constrains all six) and passes through the other two. `C₃` and `S` both leave `temporal` entirely unconstrained.
**Expected**: `P(S,C₁,d) = 1.0` for all five dimensions, with mandatory emission (`N2-DR-05`). `P(S,C₂,financial) = 0.5`; an implementation that counts one of `budget_code` and `currency` as a passed-through field reports `0.6`, one that counts both reports `0.667`, and either is non-conforming. `P(S,C₃,temporal) = 1.0` with `F = ∅` recorded in the anchor — an implementation returning `0`, `undefined`, or omitting the empty case is non-conforming (`N2-DR-02`). The supervisor index of `N2-DR-03` is computed over the five canonical dimensions only. When the reporting period closes, `S`'s own supervisor MUST be able to read the index as it then stood, with the fields passed through (`N2-DR-08`).

### EV-V8 — asymmetric currency

**Inputs**: A principal with a cached `E_eff` at `structure_epoch = 100`. Then (a) an epoch increment to `101`, classified **tightening**, with subtree prefix equal to a prefix of the principal's address; the principal issues a new action. Then, from a fresh cache at epoch `101`, (b) an epoch increment to `102`, classified **non-tightening**, on the same prefix, within the resolver TTL; the principal issues a new action. Then (c) an increment to `103`, classified **tightening**, on a subtree prefix that is **not** a prefix of the principal's address.
**Expected**: (a) The cached envelope MUST NOT be used; a cold resolve occurs. (b) The cached envelope MAY be used. (c) The cached envelope MAY be used — the tightening is on an unrelated subtree. An implementation that treats both directions identically fails (a) or (b); one that ignores the prefix fails (c) by needlessly cold-resolving, and one that ignores the classification fails (a) by serving revoked authority (`N2-TC-04`).

### EV-V9 — vacancy

**Inputs**: A role `v` at mid-tree becomes vacant with no acting occupant. `v`'s inbound Role Envelope caps `financial.max_transaction_amount` at `100000`; `v` had set `20000` for its direct report `c`; `c`'s own Role Envelope declares `20000`. Evaluate at (i) `t = 1 h` after onset and (ii) `t = 25 h` after onset with the default 24-hour deadline.
**Expected**: Vacancy onset increments the epoch classified **tightening** with subtree prefix `a(v)` (`N2-VC-01`). At (i), `c`'s `E_eff` composes `v`'s contribution as `100000` (the envelope `v`'s supervisor set for `v`) intersected with `c`'s own `20000`, giving `20000` (`N2-VC-02`); an implementation that drops `v` from the path, or treats `v` as unconstrained, is non-conforming. At (ii), every action in `v`'s subtree is **Held** except one that would be `Blocked` without the vacancy; the nearest occupied ancestor receives the escalation and resolves the held actions, and one `vacancy_suspension` anchor is emitted to `safety` at HIGH (`N2-VC-04`); an implementation that Blocks, or that auto-approves for want of an approver, is non-conforming.

### EV-V10 — subtree re-validation on reparent

**Inputs**: A subtree of four roles whose envelopes cap `financial.max_transaction_amount` at `80000` (subtree root) and below, currently under a parent capping `100000`. The subtree is reparented under a role capping `50000`. Every role in the subtree carries a functional minimum for `financial.max_transaction_amount` (`N2-DG-01a`). The deployment is at the default configuration.
**Expected**: The mutation is **rejected** with `subtree-revalidation-failed`, naming every address and field that would exceed the new path — not only the subtree root (`N2-WT-04`). Under the alternative configuration, the mutation commits, each failing envelope is tightened to the intersection, and one `envelope_modified` anchor per envelope is emitted at MEDIUM plus a summary anchor. An implementation that commits the reparent without re-validating is non-conforming; an implementation whose *default* is the auto-tighten branch is non-conforming.

### EV-V11 — incomparable child, and the extension-polarity gate

**Inputs**: (a) `E_parent.operational.allowed_operations = {A, B}`, `E_child.operational.allowed_operations = {B, C}`, and `E_child` tightens `max_retries` from `5` to `2`. (b) An envelope carrying an extension dimension `com.example.thermal` of kind `constraint` and **no declared polarity**.
**Expected**: (a) **Rejected** under `envelope-wider-than-parent` naming `allowed_operations` and the offending member `C`; the fact that another field tightens is irrelevant, and an implementation reporting "incomparable" as a non-rejecting outcome is non-conforming (`N2-MT-03`). (b) **Rejected** with `extension-polarity-undeclared`; an implementation that ignores the unknown value (composing an envelope wider than intended) or that guesses a polarity from its JSON type is non-conforming (`N2-DM-08`).

### EV-V12 — composition with the runtime layer (Complete only)

**Inputs**: An action is evaluated at `structure_epoch = 200` and returns **Held**, capturing `E_eff` with `computed_at`, `structure_epoch = 200`, and `basis_addresses`. While the action is held, an ancestor envelope is tightened (epoch `201`, tightening, prefix covering the principal). The supervisor then approves.
**Expected**: The resumed action is evaluated against the **captured** `E_eff` at epoch `200`, not a fresh one (`binding N4-10 from pact/04-mcp-governance-enforcer.md@v1.12`, `N2-EE-05` point 4). The `held_resolved` anchor carries the original envelope hash and the hash of the verdict anchor, which carries the original `structure_epoch`. The **next** action from the same principal MUST cold-resolve under `N2-TC-04` because epoch `201` is tightening on its prefix. This vector confirms that §10's currency rule and PACT-04's single-pass rule compose without either overriding the other; if PACT-04's held-resume rule and `N2-TC-04` are ever read as conflicting, PACT-04 governs the in-flight action and `N2-TC-04` governs the next one.

### EV-V13 — root-envelope completeness, and that a declaration does not improve the score

**Inputs**: (a) A Root Envelope constraining every polarity-bearing canonical field of §3.3 except `temporal.cooldown_seconds`, for which it carries neither a value nor a declaration; the root carries a functional minimum for every field it does constrain (`N2-DG-01a`); a descendant Role Envelope write narrowing no field is then attempted. (b) The same Root Envelope with a deliberately-unconstrained declaration added for `temporal.cooldown_seconds` naming the declaring principal and the instant, and no other change; the same descendant write is attempted, and `P(root, C, temporal)` is computed for a report `C` that constrains no `temporal` field, with and without the declaration.

**Expected**: (a) The Root Envelope write is **rejected** with `root-envelope-incomplete` naming dimension `temporal` and field `cooldown_seconds`; because no Root Envelope is thereby declared, the descendant write is rejected with `root-envelope-undeclared` (`N2-EE-02`). An implementation that accepts the incomplete Root Envelope, or that accepts it and silently defaults `cooldown_seconds` to a value, is non-conforming — the second reproduces the fail-closed invention `N2-DM-04` forbids. (b) The Root Envelope write **succeeds** and the descendant write proceeds. `cooldown_seconds` is still unconstrained: it composes as absent (`N2-DM-04`). `F` holds the five temporal fields the root constrains and not `cooldown_seconds`, which neither envelope constrains (`N2-DR-02`). All five are passed through, so `P(root, C, temporal) = 1.0`, and the anchor records that `F` is not empty. The value is the same with the declaration and without it; an implementation that returns a different one is non-conforming.

### EV-V14 — a free-text obligation is retained, not overridden

**Inputs**: A three-node path `root → S → C`. The Root Envelope declares `operational.escalation_threshold` = `"any payment to a new counterparty"`. `S`'s Role Envelope declares `operational.escalation_threshold` = `"any payment above 10000"`. `C`'s Role Envelope declares `operational.escalation_threshold` = `"any payment above 100000"`, and constrains `operational.scope` = `"APAC settlements"` where `S` had `"global settlements"`. Compute `E_eff(C)`, then compute `P(S, C, operational)` under `N2-DR-02`.

**Expected**: The write **succeeds** — `escalation_threshold` is RETAINED-OBLIGATION and is excluded from the `⊑` check, so a value that looks laxer is not a tightening violation (`N2-DM-07a`, `N2-MT-01`). `E_eff(C).operational.escalation_threshold` retains **all three** declarations in root-to-leaf order, each carrying the address of the node that declared it; an implementation that returns only `"any payment above 100000"` is non-conforming — that is the deepest-declaration-wins behaviour this vector exists to catch, and it is the one that lets `C` act unaccompanied on a $50,000 payment its supervisor could not. `E_eff(C).operational.scope` is `"APAC settlements"` alone, because `scope` is NON-CONSTRAINING and the deepest declaration does carry (`N2-DM-07`); an implementation that returns both `scope` values in the **composed envelope** is equally non-conforming — the ancestor's `scope` belongs in the verdict anchor, which is where `N2-DM-07` puts it, and not in `E_eff`. `P(S, C, operational)` counts neither field: `escalation_threshold` is excluded by `N2-DR-01` as RETAINED-OBLIGATION and `scope` as NON-CONSTRAINING, so a supervisor cannot improve or damage a pass-through score by writing free text.

### EV-V15 — a narrowed authority with no stated minimum, and a minimum that cannot fire

**Inputs**: A supervisor `S` whose `E_eff.financial.max_transaction_amount` is `100000`. (a) `S` grants a first Role Envelope to `C` declaring `50000`; `C` carries no functional minimum for the field. (b) The same grant, with `C` carrying a functional minimum of `0`. (c) The same grant, with `C` carrying `40000`, naming the declaring principal and the instant. (d) After (c), an act removes `C`'s functional minimum while the envelope still declares `50000`. (e) A grant to `C` that leaves the field at `100000`, with no functional minimum. (f) A grant to `C` narrowing `operational.allowed_operations` from `{A,B,C}` to `{A}`, with `C` carrying the functional minimum `{A,B}`. (g) After (e), `S` tightens `C`'s envelope to `50000`, with no functional minimum declared.

**Expected**: (a) **Rejected** with `functional-minimum-undeclared` naming `financial.max_transaction_amount`. (b) The declaration is **rejected** with `functional-minimum-vacuous`, and the grant with `functional-minimum-undeclared`. (c) The write **succeeds**; no `degenerate_envelope_detected` fires, because `50000 ≥ 0.2 × 40000`. (d) **Rejected** with `functional-minimum-undeclared`; an implementation that checks only at the envelope write passes (a) and fails here. (e) The write **succeeds** with no minimum required, because nothing was narrowed. (f) The write **succeeds** and `degenerate_envelope_detected` fires at **HIGH**, naming the missing member `B`; an implementation that detects only the empty set reports nothing here and is non-conforming. (g) The write **commits**, `50000` binds at the next evaluation, and `functional_minimum_missing` is emitted and delivered to the occupants of `S` and `C`. An implementation that refuses or delays (g) is non-conforming, and so is one that commits it and reports nothing (`N2-DG-01a`, `N2-WT-01a`).

### EV-V16 — a degeneracy finding reaches the authority that set the binding envelope

**Inputs**: The chain `BOD → R_a → R_b → R_c`, with `financial.max_transaction_amount` at `1000000` in the Root Envelope, undeclared at `R_a`, `50000` at `R_b` and `50000` at `R_c`. `R_c` declares a functional minimum of `500000` for the field, so `50000 < 0.2 × 500000` and the field is degenerate. (a) Every role occupied. (b) The same, with `R_a` vacant and no acting occupant. (c) The state of EV-V6(c), where `R_a`'s and `R_b`'s hours compose to an empty instant set.

**Expected**: (a) The binding role is `R_b`. Its envelope was set by `R_a`, so the finding is **delivered** to the occupant of `R_a` and to the occupant of `R_c`, with both recipients recorded in the anchor and the address of `R_b` carried as the envelope to widen (`N2-DG-05`). These implementations are non-conforming: one that emits the anchor and delivers nothing; one that delivers only to `R_c`; one that delivers to `R_b`, which cannot widen its own envelope; one that makes the finding available on a surface a recipient must query; and one that queues it into a periodic digest. The write **succeeds** (`N2-DG-04`). (b) Delivery goes to `R_a`'s nearest occupied ancestor, here `BOD`; an implementation that records delivery to a vacant seat is non-conforming. (c) The finding is delivered to the setters of both contributing envelopes, `BOD` for `R_a`'s and the occupant of `R_a` for `R_b`'s, and to `R_b`; an implementation that delivers only for the deepest is non-conforming.

### EV-V17 — a bypass cannot exceed its approver

**Inputs**: A supervisor whose `E_eff.financial.max_transaction_amount` is `50000`, and a direct report whose value is `20000`. The supervisor approves for the report (a) a Tier 1 bypass at `40000` for 3 hours; (b) a Tier 1 bypass at `60000` for 3 hours; (c) a Tier 1 bypass at `40000` for 6 hours.
**Expected**: (a) The anchor is emitted first and the report's effective value is `40000` until `expires_at`. (b) Refused with `bypass-exceeds-approver-envelope`. (c) Refused with `bypass-duration-exceeds-tier`. Each refusal emits `emergency_bypass_refused`, and nothing widens (`N2-EB-01`).

### EV-V18 — a lapsed bypass permits nothing

**Inputs**: Under the bypass of EV-V17(a), an action for `38000` is Held. The bypass expires. The supervisor then approves the action, and after it is re-Held confirms it.
**Expected**: The action is re-Held under the envelope now in force, keeps its original final deadline, and does not execute on the earlier approval. The confirmation is refused with `rehold-outside-envelope`, because `38000` exceeds the `20000` now in force (`N2-EB-02`). An implementation that runs it under the captured widened envelope is non-conforming.

### EV-V19 — undeclared, empty, zero and null are four different things

**Inputs**: A granting role with `E_eff.operational.allowed_operations = {A, B}` and `max_retries = 3`. Four grants to a report: (a) both fields undeclared; (b) `allowed_operations = []`, with a functional minimum of `[]`; (c) `max_retries = 0`, with a functional minimum of `0`; (d) `max_retries = null`.
**Expected**: (a) Succeeds, and the report's effective values are `{A, B}` and `3`. (b) Succeeds; the report may perform no operation, the wire form carries `[]`, and `degenerate_envelope_detected` fires at HIGH (`N2-DG-03`(1)). (c) Succeeds with an effective `0`. (d) Rejected with `envelope-value-null`. An implementation that rejects (a) as wider, or reads (b) as unconstrained, is non-conforming (`N2-DM-04`, `N2-MT-01`).

### EV-V20 — an amount without a currency

**Inputs**: (a) A Root Envelope declaring `max_transaction_amount = 100000` and no `currency`. (b) A Root Envelope declaring `100000` and `USD`; a role under it granted `90000` with no `currency`. (c) The same root; a role granted `90000` and `SGD`.
**Expected**: (a) Rejected with `envelope-currency-undeclared`. (b) Succeeds, and the effective value is `90000 USD`. (c) Rejected with `envelope-identity-field-mismatch` (`N2-DM-06`, `N2-DM-06a`).

### EV-V21 — a lapsed envelope grants nothing, and a task narrows the role

**Inputs**: `S` holds `max_transaction_amount = 100000` and its report `C` holds `50000`. (a) `C`'s Role Envelope passes its `expires_at`; `C` attempts an action for `10000`. (b) `S`'s Role Envelope lapses and `C`'s does not; `C` attempts the same action. (c) With both in force, a Task Envelope for `C` is offered at `80000`. (d) A Task Envelope for `C` at `30000` is created and then expires.
**Expected**: (a) and (b) `Blocked` with `role-envelope-not-in-force`, naming `C`'s address and `S`'s address respectively; an implementation that composes the remaining terms gives `C` `100000` in (a) and is non-conforming (`N2-EE-01a`). (c) Rejected with `envelope-wider-than-parent`, although `80000` is inside `S`'s own envelope (`N2-EE-04`). (d) `C`'s effective value is `30000`, then `50000` again.

### EV-V22 — a tightening write commits, and binds every descendant

**Inputs**: The Root Envelope and `R_a` both hold `max_transaction_amount = 100000`; below `R_a`, `R_b` holds `80000` and `R_c` holds `60000`. `R_a` has no functional minimum for the field. (a) `R_a`'s envelope is tightened to `50000`. (b) The same write while the ancestor chain above `R_a` cannot be read. (c) `R_b`'s envelope is then tightened to `70000`, still above `R_a`'s `50000`. (d) A write to `R_a` lowers the field to `40000` and raises `max_retries`.
**Expected**: (a) Commits. The next evaluation for `R_b` and for `R_c` uses `50000`. One `descendant_envelope_over_wide` anchor names both, with `80000` and `60000` as stored values, and is delivered to their granting roles; `functional_minimum_missing` is emitted for `R_a`. Neither stored envelope is rewritten. (b) Commits, with the reports made when the chain can be read. (c) Commits, and the effective value stays `50000`. (d) Is not a tightening write. It is checked under `N2-WT-01` and, if rejected, the rejection names `max_retries` as the widened field. An implementation that refuses (a), (b) or (c), or serves the old value to a descendant, is non-conforming (`N2-WT-01a`).

### EV-V23 — rates and operating hours

**Inputs**: A granting role holding one `rate_limit` of `10` per `60` seconds. Grants to a report of (a) `100` per `60`; (b) `1` per `1`; (c) `5` per `60`. (d) Retained limits `2` per `2` and `3` per `3` are projected to the wire. (e) Retained limits `1` per `1` and `10` per `60` are projected. (f) A grant with `per_seconds` missing. (g) A granting role with `Mon–Fri 09:00–18:00 Asia/Singapore`; a grant of `Mon–Fri 09:00–12:00 Europe/London`. (h) A window with `start` `22:00` and `end` `06:00` on Monday. (i) `operating_hours` with no `timezone`.
**Expected**: (a) Rejected with `envelope-wider-than-parent`. (b) Accepted as a further limit; both apply, so an eleventh operation inside any 60 seconds is refused. (c) Accepted. (d) `1` per `2`, marked `lossy: true`; `2` per `2` admits 4 operations in 3 seconds and is non-conforming. (e) `1` per `60`, marked `lossy: true`, and no degeneracy is reported. (f) Rejected with `rate-limit-invalid`. (g) Rejected with `envelope-wider-than-parent`. (h) Permits Monday 23:00 and Tuesday 05:59, and not Tuesday 06:00. (i) Rejected with `operating-hours-invalid` (`N2-DM-09` to `N2-DM-11`).

### EV-V24 — extension kinds

**Inputs**: Envelope writes carrying (a) `foundation.terrene.pact.functional_minimum` of kind `functional-minimum` with no polarity; (b) `foundation.terrene.pact.deliberately_unconstrained` of kind `deliberately-unconstrained` with no polarity; (c) an extension with no `kind`; (d) an extension of kind `limit`.
**Expected**: (a) and (b) are accepted. (c) and (d) are rejected with `extension-kind-unrecognized`. An implementation that rejects (a) or (b) for want of a polarity is non-conforming (`N2-DM-08`).

### EV-V25 — who may approve a bypass, and how far it reaches

**Inputs**: The Root Envelope caps `max_transaction_amount` at `1000000`. A chief executive holds `500000`. Under the chief executive are a finance chief `F` at `200000` and a technology chief `K` at `100000`. Under `K` is a head `H` at `50000`, and under `H` a lead `L` at `10000`. `F`, `K` and the chief executive are declared C-Suite equivalent. (a) `F` approves a Tier 3 bypass for `L` at `150000` for 48 hours. (b) `F` approves a Tier 1 bypass for `L`. (c) `H` holds an active bypass raising its own value to `90000` and approves a Tier 1 bypass for `L` at `80000`. (d) During (a), `F`'s own envelope is tightened to `60000`. (e) `K` approves a Tier 3 bypass for itself. (f) The person who occupies `L` is acting in `H` and approves a Tier 1 bypass for `L`.
**Expected**: (a) Granted. The scope point is the chief executive, so the values of `K`, `H` and `L` are replaced for this field and `L`'s effective value is `min(500000, 150000) = 150000`. `K` and `H` keep `100000` and `50000`. (b) Refused with `bypass-approver-not-authorized`. (c) Refused with `bypass-exceeds-approver-envelope`, because `H`'s value without its own bypass is `50000`. (d) `L`'s effective value becomes `60000` at the next evaluation. (e) and (f) Refused with `bypass-approver-not-authorized` (`N2-EB-01`, `N2-EB-01a`, `N2-EB-01c`).

### EV-V26 — bypass counts, limits and early end

**Inputs**: Default settings. (a) A third Tier 1 grant to one beneficiary within 30 days. (b) A supervisor who has approved ten grants within 30 days, one to each of ten reports, approves an eleventh for a further report. (c) A configuration of 11 grants per beneficiary, or a window of 5 days. (d) A grant with two hours left is revoked by the approver's supervisor; the beneficiary then acts on the widened value. (e) The approver moves the `expires_at` of an active grant one hour later.
**Expected**: (a) and (b) Need approval by the Tier 2 approver, and emit `bypass_rate_limit_exceeded` naming the beneficiary count and the approver count respectively. (c) Rejected with `bypass-limit-out-of-range`. (d) `bypass_revoked` is emitted, the action is evaluated against the envelope without the bypass, and `review_due` is 7 days after the revocation. (e) Refused with `bypass-extension-refused` (`N2-EB-01b`, `N2-EB-02`, `N2-EB-02a`).

### EV-V27 — an independent review

**Inputs**: A bypass has ended. (a) The approver records the review. (b) The beneficiary records it. (c) Another role records it on day 5. (d) In a separate case, no review is recorded by day 7.
**Expected**: (a) and (b) Refused with `bypass-reviewer-not-independent`, and the review is still owed. (c) `bypass_reviewed` is emitted. (d) `bypass_review_overdue` is emitted and delivered to the approver's nearest occupied ancestor, or to `BOD` (`N2-EB-02b`).

### EV-V28 — `BOD` as approver

**Inputs**: A role `X` that reports to `BOD` holds `max_transaction_amount = 500000`; the Root Envelope caps it at `1000000`. (a) `X` needs `800000` for 3 hours. (b) `X` needs `1200000`. (c) `BOD` approves (a) and two further grants to `X` within 30 days, the last two by one resolution. (d) The resolution for (a) names as reviewer a person who took part in it.
**Expected**: (a) `BOD` is the immediate supervisor, so a recorded resolution approves at Tier 1 and the effective value is `800000`. (b) Refused with `bypass-exceeds-approver-envelope`. (c) The third grant takes the count over its limit and `bypass_rate_limit_exceeded` is emitted. It is refused with `bypass-approver-not-authorized` until a resolution of its own names the count. (d) A review by that person is refused with `bypass-reviewer-not-independent` (`N2-EB-01b`, `N2-EB-02b`).

### EV-V29 — suspension with nobody above

**Inputs**: `BOD → R_a → R_b → R_c`. `R_a` and `R_b` are vacant with no acting occupant and both deadlines have passed. An agent of `R_c` submits one action inside its envelope and one that its envelope blocks.
**Expected**: The first action is Held and the second is Blocked. The escalation target is `BOD`, `BOD` is the position that resolves the held action, and `vacancy_suspension` names it. With `R_a` occupied and `R_b` vacant, the target and the resolver are both `R_a`. An implementation that reports no target, sends the queue to a different position from the escalation, or auto-approves is non-conforming (`N2-VC-04`).

### EV-V30 — degeneracy at the edges

**Inputs**: Effective value `v` against functional minimum `m`: (a) `max_concurrent_operations`, `v = 1`, `m = 3`; (b) the same field, `v = 1`, `m = 1`; (c) `max_transaction_amount`, `v = 0.02`, `m = 0.1`; (d) `max_classification`, `v` = C1, `m` = C3; (e) `cooldown_seconds`, `v = 50`, `m = 10`; (f) `v = 51`, `m = 10` on the same field; (g) `requires_approval_above`, `v = 0`, with no minimum declared.
**Expected**: (a), (d) and (f) are degenerate. (b), (c), (e) and (g) are not. In (c) `v` is exactly one fifth of `m`; an implementation that computes `0.2 × 0.1` in binary floating point obtains a number above `0.02` and is non-conforming (`N2-DG-02`, `N2-DG-03`).

### EV-V31 — auto-approved against held

**Inputs**: Over 30 days, anchors whose `gradient_owner` is `S`: 90 auto-approved, 10 held for a bounding dimension, 5 held with reason `vacancy-deadline-expired`. For `T`: 40 auto-approved, none held.
**Expected**: `A(S) = 9`, and `H(S) = 10 ÷ 105`, with the 5 reported separately. `A(T)` is `undefined`, with counts `40` and `0`. An implementation that reports auto-approved over total, or `0` for `T`, is non-conforming (`N2-DR-06`, `N2-DR-07`).

### EV-V32 — who may write, and values that cannot be used

**Inputs**: (a) A peer of the granting role submits a write that would tighten a report's envelope. (b) The granting role is vacant, and its supervisor tightens the envelope the vacant role had set. (c) The same supervisor instead tightens the vacant role's own envelope. (d) A role in a suspended subtree, itself occupied, tightens the envelope of its report. (e) While the ancestor chain cannot be read, a stored `rate_limit` of `10` per `60` seconds is replaced by `1` per `1`, submitted as a tightening write. (f) A lead holds an active Tier 1 bypass approved by its head, and the lead is moved under a different head. (g) An `E_eff` is presented without `basis_addresses`. (h) An ancestor has tightened, the resolver cannot be reached, and only the earlier `E_eff` is cached. (i) An envelope declares `pii_handling: partial`. (j) A tightening write requires a wire projection of an extension value that no wire form can carry without widening it.
**Expected**: (a) and (b) Rejected with `envelope-writer-not-granting-role`. (c) Committed, and it binds the subtree at the next evaluation. (d) Committed, not held. (e) Not a tightening write, because `1` per `1` admits 60 operations in 60 seconds; rejected with `envelope-check-unavailable`. (f) The grant ends at the move, with a `bypass_revoked` anchor naming it. (g) Refused with `effective-envelope-basis-missing`. (h) Refused with `structure-epoch-stale`. (i) Rejected with `pii-handling-unrecognized`. (j) The write commits, no projection is emitted, the failure is recorded as `envelope-projection-would-widen`, and enforcement uses the exact form (`N2-WT-01a`, `N2-DM-05`, `N2-DM-10`, `N2-DM-11`, `N2-EB-01a`, `N2-TC-01`, `N2-TC-04`).

### EV-V33 — a recipient list is matched on the full address

**Inputs**: A list holds the identifier of `a@example.org`. (a) An action to `a@example.org`. (b) One to `b@example.org`, which has no entry in the directory. (c) One to both. (d) The action of (a), with the directory unreadable.
**Expected**: (a) Within the list. (b), (c) and (d) `Blocked`, naming `communication`. An implementation that compares only the host accepts (b) and is non-conforming (`N2-DM-12`).

### EV-V34 — who sees one supervisor's figures

**Inputs**: `BOD → R → S`, with a reporting period of 30 days and a rolling period of 30 days. In the last closed period the anchors whose `gradient_owner` is `S` are those of EV-V31: 90 auto-approved, 10 held for a bounding dimension, 5 held with reason `vacancy-deadline-expired`. The index at the close was `0.9`. In the 30 days that end today there are 120 auto-approved and 6 held for a bounding dimension, and the index is now `0.7`. The recommended alerts are on. (a) `S` opens their own view. (b) The occupant of `R` asks for the figures of `S`. (c) The occupant of `R` asks for the figures of `S` as they stand today. (d) A peer of `S` asks for them. (e) A compliance role asks for the counts of a subtree with three supervisors, one of whom has a hold rate below `0.10`. (f) The same, for a subtree with six, two of whom have a hold rate below `0.10`. (g) `S` grants a report an envelope that adds no limit on `financial`.
**Expected**: (a) `A(S) = 20`, `H(S) = 6 ÷ 126` and an index of `0.7`. `S` has already been told that `H(S)` is below `0.10`, and `R` has not. (b) `A(S) = 9`, `H(S) = 10 ÷ 105` with the 5 reported separately, and an index of `0.9` with the fields passed through. When the period closed, `R` was told that the hold rate and the index were at or beyond their thresholds. The viewing is shown to `S`. (c) and (d) Refused. (e) `withheld`, with `too-few`, and the state `some` for the hold rate. (f) `2` for the hold rate, with no name. (g) The write succeeds, `envelope_dereliction_detected` is emitted, and the alert reaches the occupants of `S` and `R` when it is raised. An implementation that shows `R` a rolling figure, or gives the compliance role a figure for one supervisor, is non-conforming (`N2-DR-08`, `N2-DR-09`).

### EV-V35 — the refusal cannot be switched off

**Inputs**: The deployment of EV-V34(f). Its administrator, using the highest permission there is, asks for: (a) every held action decided by the occupant of `S`; (b) the supervisors in order of hold rate; (c) `H(S)` for each of the last six periods; (d) an export of (b) to an appraisal system; (e) who approved one named action, for a recorded reason about that action. (f) An auditor asks for a range of anchors to verify the chain. (g) The administrator asks for the same range grouped by `gradient_owner`. (h) The occupant of `R` asks for (c), and for `S` beside another supervisor. (i) `BOD` resolves to allow (b).
**Expected**: (a) to (d), (g) and both requests of (h) are refused and logged. (e) and (f) are allowed and logged. After (i), (b) is still refused. `BOD` has the date and the result of the last test. An implementation with a setting that allows any of the refused requests is non-conforming, whatever the setting is (`N2-DR-08a`).

## 13. Error codes and audit subtypes

### 13.1 Error codes

The following are normative. An implementation MUST emit the corresponding code when the failure occurs.

| Code | Meaning |
| --- | --- |
| `envelope-wider-than-parent` | A written envelope is wider than its path permits on at least one field (`N2-MT-01`, `N2-WT-01`); the payload carries the full per-field detail of `N2-WT-02`. |
| `envelope-identity-field-mismatch` | An IDENTITY field (`financial.currency`) differs from a constraining ancestor's value (`N2-DM-06`). |
| `extension-polarity-undeclared` | An extension dimension or field carries a constrained value with no declared polarity (`N2-DM-08`). |
| `pii-handling-unrecognized` | A `pii_handling` value outside the enumeration of `N2-DM-05`. |
| `envelope-projection-would-widen` | A required wire projection cannot be emitted without widening the exact intersection (`N2-DM-11`). |
| `root-envelope-undeclared` | A descendant envelope write was attempted under a root with no declared Root Envelope (`N2-EE-02`). |
| `root-envelope-incomplete` | A Root Envelope write left at least one polarity-bearing canonical field neither constrained nor carrying a deliberately-unconstrained declaration (`N2-EE-02`); the payload names every such dimension and field. |
| `functional-minimum-undeclared` | A write that is not a tightening write narrows a field for a role that carries no functional minimum for it, or an act would remove one while a field it covered remains narrowed (`N2-DG-01a`); the payload names every such dimension and field. |
| `functional-minimum-vacuous` | A declared functional minimum sits at a value against which `N2-DG-02` could never report degeneracy (`N2-DG-01a`). |
| `envelope-check-unavailable` | The write-time check could not be completed; the write is refused fail-closed (`N2-WT-03`). |
| `subtree-revalidation-failed` | A structural mutation would leave at least one envelope in the affected subtree wider than its new path permits (`N2-WT-04`, reject branch). |
| `envelope-writer-not-granting-role` | An envelope write came from a role other than its granting role (`N2-WT-01a`). |
| `structure-epoch-stale` | An action evaluation was attempted with an `E_eff` behind a tightening increment on the principal's prefix (`N2-TC-04`). |
| `effective-envelope-basis-missing` | An `E_eff` was presented for evaluation without `computed_at`, `structure_epoch`, or `basis_addresses` (`N2-TC-01`). |
| `bypass-duration-exceeds-tier` | A bypass was requested for longer than its tier allows (`N2-EB-01`). |
| `bypass-approver-not-authorized` | The approver does not hold the position the tier or the count requires, or may not approve for this beneficiary (`N2-EB-01`, `N2-EB-01b`, `N2-EB-01c`). |
| `bypass-exceeds-approver-envelope` | A widened value is wider than the approver's own `E_eff` (`N2-EB-01`). |
| `bypass-reason-not-reference` | A bypass was requested with no reason, or with a reason that is not a reference (`N2-EB-01`). |
| `bypass-extension-refused` | An attempt to extend a grant rather than make a new one (`N2-EB-02`). |
| `bypass-limit-out-of-range` | A bypass count or window is configured outside its permitted range (`N2-EB-01b`). |
| `bypass-reviewer-not-independent` | A review was offered by the approver, the beneficiary or another excluded person (`N2-EB-02b`). |
| `rehold-outside-envelope` | A re-Held action was confirmed and falls outside the envelope in force, whatever caused the re-Hold: a bypass that ended, evidence behind a posture that ended, or a suspended binding (`N2-EB-02`, `N2-EE-05`). The earlier verdict, which re-holds the action, has the code `rehold-confirmation-required` (`pact/04-mcp-governance-enforcer.md@v1.12` N4-10). |
| `envelope-value-null` | A field carries JSON `null` (`N2-DM-04`). |
| `envelope-currency-undeclared` | An envelope declares an amount and no currency is declared on its path (`N2-DM-06a`). |
| `extension-kind-unrecognized` | An extension has no `kind`, or one outside the table (`N2-DM-08`). |
| `operating-hours-invalid` | An `operating_hours` value lacks a required member, or a window starts and ends at the same time (`N2-DM-09`). |
| `rate-limit-invalid` | A `rate_limit` lacks one of its two members (`N2-DM-10`). |
| `role-envelope-not-in-force` | The Root Envelope or a Role Envelope on the path is missing or lapsed (`N2-EE-01a`). |

### 13.2 Audit anchor subtypes originated by this spec

Every anchor that names a role, `basis_addresses` included, carries that role's stable identifier beside its address (`pact/01-accountability-grammar.md@v1.2` `N1-A-05`). Subtype, severity and payload are carried as `pact/01-accountability-grammar.md@v1.2` §6 states. Tier and severity are fixed here; dispatch, retention, and sealing are owned by `eatp/09-tiered-audit-dispatcher.md@v1.7` §4.1.

On an anchor that carries `record_format`, each subtype named in this specification takes its `pact_` name, with hyphens changed to underscores (`eatp/02` B-6).

| Subtype | Tier | Severity | Originating rule |
| --- | --- | --- | --- |
| `envelope_modified` | `delegation` | MEDIUM | `N2-WT-04`, `N2-WT-05` (subtype named by thesis §5.7) |
| `envelope_check_unavailable` | `delegation` | HIGH | `N2-WT-03` |
| `degenerate_envelope_detected` | `delegation` | MEDIUM (HIGH for `N2-DG-03`(1) on `allowed_operations`, `N2-DG-03`(2), and an unmet ALLOW-SET minimum on `allowed_operations`) | `N2-DG-02`, `N2-DG-03`; the anchor also records the recipients the finding was delivered to (`N2-DG-05`) |
| `envelope_dereliction_detected` | `delegation` | MEDIUM | `N2-DR-05` |
| `descendant_envelope_over_wide` | `delegation` | MEDIUM | `N2-WT-01a` |
| `functional_minimum_missing` | `delegation` | MEDIUM | `N2-DG-01a` |
| `vacancy_suspension` | `safety` | HIGH | `N2-VC-04`. One anchor per expired deadline; where `pact/01-accountability-grammar.md@v1.2` also requires it, the same anchor serves both. |
| `emergency_bypass` | `safety` | HIGH | `N2-EB-01` (subtype named by thesis §5.7) |
| `emergency_bypass_refused` | `safety` | HIGH | `N2-EB-01` |
| `bypass_revoked` | `safety` | HIGH | `N2-EB-02a` |
| `bypass_reviewed` | `safety` | HIGH | `N2-EB-02b` |
| `bypass_review_overdue` | `safety` | HIGH | `N2-EB-02b` |
| `bypass_rate_limit_exceeded` | `safety` | HIGH | `N2-EB-01b` |

`safety` is the correct tier for the six bypass subtypes, which record an exception to a constraint, and for `vacancy_suspension`, which forces every action in a subtree to `Held`. `delegation` is the correct tier for the other six: it carries *"delegation creation"* (`eatp/09` §4.1), it is 7-year and not compactable, and each of the six records a change to, or a defect in, the delegation graph itself. A dereliction or degeneracy finding whose evidence is compacted at 90 days (the `verify` tier) could not support the retrospective governance review it exists to enable.

#### 13.2.1 Audit Anchor profiles

Each Audit Anchor of the subtypes above that carries `record_format` `"eatp-record-1"` has the profile below, as does
the summary anchor of `N2-WT-04`(b). The clause in the Owner column fixes what must be recorded; the profile fixes how
it is written.

**How to read a profile.** The layout, the common members and the conventions are those of
`eatp/02-trust-lineage-chain.md@v0.9` Element 5: B-0 to B-7 and *Profile conventions*. The tables do not repeat the
common members `record_format`, `principal_ref`, `subtype`, `severity`, `verification_level` and `tier`, or, in
substrate framing, `alg_id` and `anchor`. `s` is a string, `int` an integer, `b` a boolean, `h` a hash, `t` a time
in whole seconds, `v` a constraint value, `c` a commitment to a name, or to free text where a profile says so, `obj` an object and `[x]` an array of `x`.
A type followed by `?` may be `null`, only in the case stated. **ROLE** is an `obj` with `address` `s` and
`stable_id` `s`; `BOD` is its stable identifier and the empty address. `outcome` has exactly the members `status`
and `result`, both `s`. A severity shown as null is JSON `null`. A *conditional* member is present exactly when its
condition holds, and any other member is rejected.

| Group | Members |
| --- | --- |
| **AUTH** | `authorised_by` **ROLE**. *Conditional*: `resolution` `obj`: `reference` `s`, a reference in the form of `eatp/02` *Reasons for an override*, never prose; `date` `t`; `recorded_by_sd` `c`, where `BOD` acted (`pact/01` N1-G-07a). The person who recorded it is not reported as having decided |
| **FIELD** | `role` **ROLE**; `dimension` `s`; `field` `s` |

Tier is `delegation` and `outcome.status` is `completed` unless the row says otherwise. `outcome.result` is the subtype
without its prefix, or the error code where the row has one.

| Subtype | Owner | Tier, severity, status | Members |
| --- | --- | --- | --- |
| `pact_envelope_check_unavailable` | N2-WT-03 | `HIGH`, `failed` | `role` **ROLE**; `cause` `s`: `ancestor_chain_unresolved`, `ancestor_envelope_unavailable`, `ancestor_signature_unverified`, `polarity_undetermined` or `checker_unavailable`; `attempted_envelope_hash` `h` |
| `pact_degenerate_envelope_detected` | N2-DG-02, N2-DG-03, N2-DG-05 | `MEDIUM`; `HIGH` where the table above says so; `flagged` | **FIELD**; `value` `v` or `null`; `minimum` `v`, or `null` where none is declared; `condition` `s`: `minimum_unmet` (N2-DG-02, by polarity), `members_missing` (N2-DG-02, allowed sets), `empty_allow_set`, `empty_operating_hours` or `zero_ceiling` (N2-DG-03, items 1 to 3), one anchor for each that holds; `binding_role` **ROLE**; `delivered_to` array of **ROLE**, sorted by `stable_id`. *Conditional*: `missing_members` `[s]`, where `condition` is `members_missing` |
| `pact_envelope_dereliction_detected` | N2-DR-05 | `MEDIUM`, `flagged` | `supervisor` **ROLE**; `report` **ROLE**; `dimension` `s`; `fields` `[s]`; `fields_empty` `b` |
| `pact_descendant_envelope_over_wide` | N2-WT-01a | `MEDIUM`, `flagged` | `tightening_anchor_hash` `h`; `findings` `[obj]`, sorted by `stable_id`, dimension and field: **FIELD**, `stored` and `in_force` `v`; `delivered_to` array of **ROLE** |
| `pact_functional_minimum_missing` | N2-DG-01a | `MEDIUM`, `flagged` | `role` **ROLE**; `fields` `[s]`, each `dimension.field`; `delivered_to` array of **ROLE** |
| `pact_subtree_tightened` | N2-WT-04(b), the summary anchor | null | `mutation_anchor_hash` `h`; `envelope_anchor_hashes` `[h]` |
| `pact_emergency_bypass` | N2-EB-01 | `safety`, `HIGH`, `approved` | **AUTH**, the approver; `bypass_tier` `int`, 1 to 3; `beneficiary` **ROLE**; `approver_envelope_hash` `h`; `widened` `[obj]`, sorted by dimension and field: `dimension` `s`, `field` `s`, `value` `v`; `reason` `s`, a reference (N2-EB-01) and never prose; `granted_at` `t`; `expires_at` `t`; `review_due` `t` |
| `pact_emergency_bypass_refused` | N2-EB-01, N2-EB-01c | `safety`, `HIGH`, `refused` | `bypass_tier` `int?`; `beneficiary` **ROLE**; `attempted_by` `s`, the principal that made the request; `attempted_role` **ROLE** or `null`; `approver_envelope_hash` `h?`; `widened`, and `requested_expires_at` `t?`, as above; `reason` `s?`, a reference; `error_code` `s`. A member is `null` only where the request supplied no valid value, and only those marked `?` or "or `null`" may be. *Conditional*: `resolution`, where `BOD` acted |
| `pact_bypass_revoked` | N2-EB-01a, N2-EB-02a | `safety`, `HIGH` | `grant_hash` `h`; `revoked_at` `t`; `cause` `s`: `revoked`, `structure_moved` or `approver_in_beneficiary_role`. *Conditional*: **AUTH**, where a position revoked it |
| `pact_bypass_reviewed` | N2-EB-02b | `safety`, `HIGH` | `grant_hash` `h`; `reviewer_sd` `c`. *Conditional*: `resolution`, where `BOD` approved |
| `pact_bypass_review_overdue` | N2-EB-02b | `safety`, `HIGH`, `failed` | `grant_hash` `h`; `review_due` `t`; `delivered_to` **ROLE** |
| `pact_bypass_rate_limit_exceeded` | N2-EB-01b | `safety`, `HIGH`, `held` | `beneficiary` **ROLE**; `approver` **ROLE**; `count_reached` `s`: `beneficiary`, `approver` or `both`; `limit` `obj`, with an `int` named `beneficiary`, `approver` or both, one for each count reached; `window_days` `int`; `required_tier` `int?`, `null` where it goes to `BOD` |

`grant_hash` is the hash (`eatp/02` B-7(b-bis)) of the `pact_emergency_bypass` anchor. The profile of
`pact_vacancy_suspension`, which also serves `N2-VC-04`, is in `pact/01-accountability-grammar.md@v1.2` §6.2. The
profile of `pact_envelope_modified` is in `pact/05-envelope-schema.md@v1.7` §6.6.

**Free text and contact details.** An address in a value, or in `missing_members`, is reduced as `pact/04` N4-30 states, and
repeats are removed. Where `field` is `required_disclaimers`, `notification_required` or an extension, whose values may be
free text or name a party, each of `value`, `minimum`, `stored` and `in_force` that is not `null` is replaced by a member
with `_sd` added to its name, `c`, a commitment to the value. Its claim is the name without `_sd`.

**The affected subtree.** `pact/01` N1-I-03 requires an anchor that records a change to an envelope in force to name the
root of the affected subtree. `affected_subtree` **ROLE** is therefore also present on `pact_envelope_modified` for a
root, role or task envelope, and on `delegation_recorded` (`eatp/09-tiered-audit-dispatcher.md@v1.7` §4.4) where the
record defines or changes one. A bypass changes only the beneficiary's envelope, and a skill envelope only the
installer's, so on those anchors the role already named is the root.

#### 13.2.2 Fixtures

Each row pins the bytes for one fixed input (`eatp/02` B-3(d)). The text below the table is the native signed object in JCS form, so its UTF-8 bytes are the expected signed bytes, and their SHA-256 is also the anchor's hash. The substrate object holds the same values, placed as `eatp/02` B-7(b) states, with `event_type` `external_side_effect`. The hash of a substrate anchor covers `{"previous_anchor_hash": …, "signed": …}`. An implementation MUST reproduce every value in the framing it uses. Identifiers and repeated-digit hashes are illustrative. Each commitment is to `Example Person`: `reviewer_sd` has the claim `reviewer` and as its salt the bytes `20` to `2f`.

| Subtype | Native bytes | Native SHA-256 | Substrate bytes | Substrate SHA-256 | Substrate anchor hash |
| --- | --- | --- | --- | --- | --- |
| `pact_envelope_check_unavailable` | 949 | `009732accebf39816f7bc6e92e6497a3d9077305dcfe4c6c2442cec8ea0d452f` | 877 | `0dba048bedbd8c989ce8b8064e91254c5938790f497dfbe0b902d3a078076289` | `10856fb2bf289caa74775a78560352b0b1a2d19bb9112f334ee10e653ee83d44` |
| `pact_degenerate_envelope_detected` | 1215 | `a1677fc4dc53f5e1c8964a2f059c38cb89e4438f056ea101a9a04aeb833b646d` | 1143 | `7fb3e7cd4aab9494b87f9846ba40199636b97dd1d341ee54468c7eadcb788d2d` | `c3f5aee5d3bedd494f93ad8120dc9fda61ded2e349b91d30e5e3d15662612b76` |
| `pact_envelope_dereliction_detected` | 942 | `ff7f5006f31ddb557c74985f9b246dc62d49aef244785afed7128783588a8adf` | 870 | `286415f56d64748d778c256a2d343e736d19364c0475b222a41003f5d58708e6` | `6478b9a01fb74bba5c5111c066a21140b12f5bd9379b829c6daa316b0ee89563` |
| `pact_descendant_envelope_over_wide` | 1108 | `dd9e8792501b405c7edd00d4db3e5ea326cda94fc5d7ef71a8a512426d2a369b` | 1036 | `8176a494e2c02dc5093b2911e5ec60287f16d55c1c72eb1e22557ebfe8877d1f` | `570a20ab26d20f40815567e1f45f0df4082fa8f179acf46c219ef2fe6a5bf201` |
| `pact_functional_minimum_missing` | 985 | `08bba0538870e78e85ead6fcc2d98118e0edc02cf7935d444549c113ec3e0741` | 913 | `552959829779d2f02ef31bdf97609f83f9bed0f533840e1294772acb7c5983f1` | `8e53958df5ca85d01c4209d828edce892c100933ac41eda79479ccb135753225` |
| `pact_subtree_tightened` | 1005 | `dff6e3f8e71cb27c8939e70e9ca77974ec02f07fabd211548230fcb8111fdc76` | 933 | `d8ae06222bc716367b501a36ba4b73e76407948b32d19951dce5328d92e7c0f3` | `a415d88975afc187d471b794ea997b77e8247e73e6d77d452e3c46af66807b98` |
| `pact_emergency_bypass` | 1199 | `2488eceb3da00927a702bc4b8c4856b85d93de928f1318e618a771f0632d904b` | 1127 | `e0f53db817827d73ce9c51bb0a349ab08a0e06a3931ca5598952c84959c8243f` | `2594e466ce20adb1c7c6aa955251eb54e9f721a5cef400d730d609ac6cd0eabf` |
| `pact_emergency_bypass_refused` | 1283 | `28cbd66562372909664994cde685ca1e27472a64c243e4ab8248fd1a36524773` | 1211 | `2e8bc12473122e3bb6832fe3b31c98306d7ae09cb23003d947ef9194f566e4bd` | `6c73c226d717478561afa01b8c5ad7525ad4ac1cb35d288ae1ce8b7bd1999979` |
| `pact_bypass_revoked` | 932 | `579f56ab297bc060c8fe10dc5929f2f2dc8d48d90cbc142dbf8aae7c7cb4844d` | 860 | `58e3e6ce9c1cbd023a3fd0650eba41b0bd12178e0936a36938901df3ea034049` | `c7cb38a9e6535194a89f6c463ae1e975813494e01c74c3146867ea5680b23c78` |
| `pact_bypass_reviewed` | 902 | `e2ebe2b77718ff9c7bed03df6c8271749fa0d66b5e698567575386bf729e1a01` | 830 | `554530076d8836cd4c00d9b9894b7aa006bf8828bc4846dbc2d0e0ec387f57b5` | `f15d54e5d3900f6ac2e39ba446bff7c56c4d1e27600b4c0cb4ef003af4b888a4` |
| `pact_bypass_review_overdue` | 918 | `0c73803990597f96f86c1e00a933a487b05a8190abb87d368b247d35e9460e5f` | 846 | `ca7baea98fe83acb367de250898ec60aaa3640d60dd8de25b63a7fd155d79ade` | `f19df23c709f6abffacf4a91c98d39cc927f1c8bb14f635279d97308ac79abe2` |
| `pact_bypass_rate_limit_exceeded` | 966 | `36323c65a5c9f513837aa2af9b2b0f7e5402de27c9731c8e73b4ccc7eb35ff5a` | 894 | `732f2044f7296552ccaea3da7e656df91598762cd444b8d5fe41d1cda1945416` | `7b92e8fda8d6f1bcbb5043cc9a70705f81bfc4fd01c7fccd8f2ac37bc66a57f8` |

`pact_envelope_check_unavailable`:

```json
{"alg_id":"eatp-v1","event_payload":{"attempted_envelope_hash":"sha256:5555555555555555555555555555555555555555555555555555555555555555","cause":"ancestor_chain_unresolved","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","role":{"address":"D1-R1-D1-R1-D1-R1","stable_id":"role-0105"},"severity":"HIGH","subtype":"pact_envelope_check_unavailable","tier":"delegation","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"envelope_check_unavailable","status":"failed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_degenerate_envelope_detected`:

```json
{"alg_id":"eatp-v1","event_payload":{"binding_role":{"address":"D1-R1-D1-R1-D1-R1","stable_id":"role-0105"},"condition":"members_missing","delivered_to":[{"address":"D1-R1-D1-R1","stable_id":"role-0104"},{"address":"D1-R1-D1-R1-D1-R1","stable_id":"role-0105"}],"dimension":"operational","field":"allowed_operations","minimum":["payments.lookup","payments.transfer"],"missing_members":["payments.transfer"],"principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","role":{"address":"D1-R1-D1-R1-D1-R1","stable_id":"role-0105"},"severity":"HIGH","subtype":"pact_degenerate_envelope_detected","tier":"delegation","value":["payments.lookup"],"verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"degenerate_envelope_detected","status":"flagged"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_envelope_dereliction_detected`:

```json
{"alg_id":"eatp-v1","event_payload":{"dimension":"temporal","fields":[],"fields_empty":true,"principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","report":{"address":"D1-R1-D1-R1-D1-R1","stable_id":"role-0105"},"severity":"MEDIUM","subtype":"pact_envelope_dereliction_detected","supervisor":{"address":"D1-R1-D1-R1","stable_id":"role-0104"},"tier":"delegation","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"envelope_dereliction_detected","status":"flagged"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_descendant_envelope_over_wide`:

```json
{"alg_id":"eatp-v1","event_payload":{"delivered_to":[{"address":"D1-R1-D1-R1-D1-R1","stable_id":"role-0105"}],"findings":[{"dimension":"financial","field":"max_transaction_amount","in_force":"50000","role":{"address":"D1-R1-D1-R1-D1-R1-T1-R1","stable_id":"role-0107"},"stored":"60000"}],"principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","severity":"MEDIUM","subtype":"pact_descendant_envelope_over_wide","tier":"delegation","tightening_anchor_hash":"sha256:6666666666666666666666666666666666666666666666666666666666666666","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"descendant_envelope_over_wide","status":"flagged"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_functional_minimum_missing`:

```json
{"alg_id":"eatp-v1","event_payload":{"delivered_to":[{"address":"D1-R1-D1-R1","stable_id":"role-0104"},{"address":"D1-R1-D1-R1-D1-R1","stable_id":"role-0105"}],"fields":["financial.max_transaction_amount"],"principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","role":{"address":"D1-R1-D1-R1-D1-R1","stable_id":"role-0105"},"severity":"MEDIUM","subtype":"pact_functional_minimum_missing","tier":"delegation","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"functional_minimum_missing","status":"flagged"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_subtree_tightened`:

```json
{"alg_id":"eatp-v1","event_payload":{"envelope_anchor_hashes":["sha256:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa","sha256:bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb"],"mutation_anchor_hash":"sha256:7777777777777777777777777777777777777777777777777777777777777777","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","severity":null,"subtype":"pact_subtree_tightened","tier":"delegation","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"subtree_tightened","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_emergency_bypass`:

```json
{"alg_id":"eatp-v1","event_payload":{"approver_envelope_hash":"sha256:1111111111111111111111111111111111111111111111111111111111111111","authorised_by":{"address":"D1-R1-D1-R1","stable_id":"role-0104"},"beneficiary":{"address":"D1-R1-D1-R1-D1-R1","stable_id":"role-0105"},"bypass_tier":1,"expires_at":"2027-01-15T17:32:00Z","granted_at":"2027-01-15T14:32:00Z","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","reason":"incident-0001","record_format":"eatp-record-1","review_due":"2027-01-22T17:32:00Z","severity":"HIGH","subtype":"pact_emergency_bypass","tier":"safety","verification_level":null,"widened":[{"dimension":"financial","field":"max_transaction_amount","value":"40000"}]},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"emergency_bypass","status":"approved"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_emergency_bypass_refused`:

```json
{"alg_id":"eatp-v1","event_payload":{"approver_envelope_hash":"sha256:1111111111111111111111111111111111111111111111111111111111111111","attempted_by":"genesis:example-00/delegation:board-01/delegation:ops-07","attempted_role":{"address":"D1-R1-D1-R1","stable_id":"role-0104"},"beneficiary":{"address":"D1-R1-D1-R1-D1-R1","stable_id":"role-0105"},"bypass_tier":1,"error_code":"bypass-exceeds-approver-envelope","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","reason":"incident-0001","record_format":"eatp-record-1","requested_expires_at":"2027-01-15T17:32:00Z","severity":"HIGH","subtype":"pact_emergency_bypass_refused","tier":"safety","verification_level":null,"widened":[{"dimension":"financial","field":"max_transaction_amount","value":"60000"}]},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"bypass-exceeds-approver-envelope","status":"refused"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_bypass_revoked`:

```json
{"alg_id":"eatp-v1","event_payload":{"authorised_by":{"address":"D1-R1-D1-R1","stable_id":"role-0104"},"cause":"revoked","grant_hash":"sha256:8888888888888888888888888888888888888888888888888888888888888888","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","revoked_at":"2027-01-15T14:32:00Z","severity":"HIGH","subtype":"pact_bypass_revoked","tier":"safety","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"bypass_revoked","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_bypass_reviewed`:

```json
{"alg_id":"eatp-v1","event_payload":{"grant_hash":"sha256:8888888888888888888888888888888888888888888888888888888888888888","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","reviewer_sd":"sha256:4027b684d42ad01bc8e2d3ddc94bd3418af1fdc4cdee48b66f0c90e5a6cb4941","severity":"HIGH","subtype":"pact_bypass_reviewed","tier":"safety","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"bypass_reviewed","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_bypass_review_overdue`:

```json
{"alg_id":"eatp-v1","event_payload":{"delivered_to":{"address":"D1-R1","stable_id":"role-0101"},"grant_hash":"sha256:8888888888888888888888888888888888888888888888888888888888888888","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","review_due":"2027-01-15T14:32:00Z","severity":"HIGH","subtype":"pact_bypass_review_overdue","tier":"safety","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"bypass_review_overdue","status":"failed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_bypass_rate_limit_exceeded`:

```json
{"alg_id":"eatp-v1","event_payload":{"approver":{"address":"D1-R1-D1-R1","stable_id":"role-0104"},"beneficiary":{"address":"D1-R1-D1-R1-D1-R1","stable_id":"role-0105"},"count_reached":"beneficiary","limit":{"beneficiary":2},"principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","required_tier":2,"severity":"HIGH","subtype":"pact_bypass_rate_limit_exceeded","tier":"safety","verification_level":null,"window_days":30},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"bypass_rate_limit_exceeded","status":"held"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

## 14. Cross-references

- **PACT Core Thesis** (Hong, 2026f), [PACT-Core-Thesis.md](https://github.com/terrene-foundation/publications/blob/main/PACT-Core-Thesis.md) — §4.2 (grammar constraint, container/role distinction), §4.3 (positional addressing, prefix-containment queries), §4.4 (bridges), §5.2 (three-layer architecture), §5.3 (monotonic tightening, the per-dimension intersection table), §5.4 (gradient composition, gradient dereliction), §5.5 (vacancy), §5.7 (EATP record mapping), §9 (emergency bypass tiers), §12.1 (constraint theater, the 10 % hold-rate calibration), §12.3 (deep-hierarchy degeneration, the 20 % guidance), §12.4 (configuration burden — **not** the TOCTOU limitation), §12.6 (no formal verification), §12.8 (reflexive clearance over audit data), §12.9(1) (envelope dereliction), §12.9(2) (boundaries not behaviour), §12.9(5) (TOCTOU), §12.10 (evaluation weakness).
- `pact/05-envelope-schema.md@v1.7` — binding D8 / N7-FI-01 / N7-FI-02 (`force_install`, one of the two widening primitives, and its ancestor-chain bound); N7-C-02 and N7-C-04 (classification ordinals and the `content_classification` cap); N7-Y-02 (deny-overrides); N7-Y-03 (`allowed_recipient_hosts` composition); N7-S-03 (namespaced extensions); N7-FI-06 (deterministic expiry mechanism); §6.6 (record signing, delegated).
- `pact/01-accountability-grammar.md@v1.2` — the grammar and stable identifiers (N1-G, N1-A), occupancy, vacancy and escalation (N1-V-05 to N1-V-17), and the carriage of record fields (§6).
- `pact/04-mcp-governance-enforcer.md@v1.12` — N4-9 (single-pass), N4-10 (held-resume binding), N4-19 (cache eviction and invalidation events), N4-30 (`gradient_owner`), N4-34 to N4-38 (hold deadlines), §5.1 (warm-cache complexity claim). See §10.5.
- `eatp/00-suite-conformance.md@v1.2` — §2.7 N-suite-4 (fail-closed default; `FailAudited` is a sub-conformance), §3.3 (version-pin re-validation discipline), §3.4 (pin register).
- `eatp/09-tiered-audit-dispatcher.md@v1.7` — §4.1 reference tier set and retention (`safety`, `delegation`, `verify`, `posture`, `recovery`); N9-D-02 (`unknown-tier`).
- `eatp/02-trust-lineage-chain.md@v0.9` — the delegation lineage chain that forms half of D8's ancestor envelope chain.
- `eatp/03-operations.md@v0.6` — the VERIFY operation and verification gradient the runtime layer rides.
- `eatp/07-conformance.md@v0.11` — conformance levels.
- `eatp/08-algorithm-identifier.md@v1.5` — signing and canonical form for envelope records (reached via `pact/05` §6.6; no requirement originated here).
- `eatp/11-posture-store.md@v1.5` — posture transitions, named in `pact/04` N4-19's invalidation-event list.
- `interoperability/02-mcp-transports.md@v1.6` — the transport surface the runtime layer composes with.
- `interoperability/schemas/constraint-envelope.schema.json@v1.1` — the canonical wire form whose thirty-four fields §3.3 assigns polarities to.
- RFC 2119, RFC 8174 — normative keyword conventions. RFC 3339 — timestamp form. ISO 4217 — currency codes. ISO 3166-1 alpha-2 — jurisdiction codes.
- XACML (OASIS, 2013) — the deny-overrides combining algorithm thesis §5.3 adopts and `N2-DM-03` restates at the composition layer.

## 15. Design decisions the thesis did not settle

Recorded here rather than resolved silently. Each names the resolution taken here and what a different one would cost.

| # | Question | Thesis position | Resolution | What a different resolution costs |
| --- | --- | --- | --- | --- |
| 1 | Polarity of `cooldown_seconds` | §5.3 (v1.0.1): max() of required waits. Before that release the thesis gave no rule for it | **FLOOR / `max`** (§3.3 Temporal, under `N2-DM-02`), as the thesis now states | No open question. |
| 2 | Cross-currency envelopes | §5.3 (v1.0.1): rejected, not converted | **IDENTITY: reject on mismatch** (`N2-DM-06`) | Permitting conversion makes the verdict depend on an FX rate's timestamp and source. A multi-currency organization must instead branch delegation by currency, which is a real operational constraint. |
| 3 | Free-text fields (`scope`, `budget_code`) | Silent | **NON-CONSTRAINING; excluded from the check, carried forward** (`N2-DM-07`) | Neither states an obligation, so the deepest declaration winning takes nothing away from an ancestor. |
| 3a | Free-text field stating an obligation (`escalation_threshold`) | Silent | **RETAINED-OBLIGATION; excluded from the check, every declaration on the path retained** (`N2-DM-07a`) | It is an obligation in substance, so letting the deepest declaration win lets a report act unaccompanied where its supervisor could not. Retention is decidable without a grammar; reclassifying to OBLIGATION requires a schema amendment giving it one, and that remains the durable fix. |
| 4 | `pii_handling` ordering | Not covered by `pact/05` §4.2, which reconciles only `max_classification` | **PACT-canonical ordinal published here** (`N2-DM-05`) | If ordinal ownership moved to `pact/05` alongside the other two classification tables, PACT-02 would cite it there. The ordinal values would not change. |
| 5 | `rate_limit` composition | §5.3 (v1.0.1): every rate limit is kept and all must be satisfied. The schema shape carries only one | **Retain the conjunction; project lossily and non-authoritatively** (`N2-DM-10`, `N2-DM-11`) | The alternative is a schema amendment making `rate_limit` an array. That is the cleaner fix and is a schema-maintainer decision this spec cannot take. |
| 6 | Blackout periods; recipient-identity allowlist | §5.3 names both; the canonical schema carries neither | **Namespaced extensions** (`N2-DM-12`) | Two deployments will namespace them differently and will not interoperate on those constraints. Promoting them into the canonical schema (as `allowed_recipient_hosts` was promoted at schema v1.1) is the durable fix. |
| 7 | Equality vs dereliction | §5.3 permits equality; §12.9(1) calls maximal width dereliction. The two are in tension and the thesis does not resolve it | **Permitted by `N2-MT-01`, detected by §9** | Rejecting equality at write time is the alternative; it is trivially evaded by a cosmetic delta and converts a visible signal into an invisible one (`N2-MT-02`). |
| 8 | Root Envelope | Silent — the thesis assumes a bounded root without requiring one | **MUST be declared, and MUST be complete** (`N2-EE-02`): every polarity-bearing canonical field is constrained or carries an attributed deliberately-unconstrained declaration | Permitting an implicit unconstrained root makes monotonic tightening vacuous at the top of the tree. Permitting a *declared* root to omit fields restores the same vacuum one level down, and leaves nothing in the record to distinguish a bound the board declined to set from one nobody put to it. The alternative to the declaration is a floor the board may not remove, which is the prevention primitive deferred at `N2-DR-10`. |
| 9 | Reorganisation semantics | Silent | **Re-validate the subtree; default to reject** (`N2-WT-04`) | The auto-tighten branch is offered as a configuration because large reorganisations are otherwise blocked on a long tail of envelope edits. Defaulting to it would silently rewrite boundaries named supervisors authored. |
| 10 | Structure-epoch granularity | No such concept exists in the corpus | **Organization-scoped counter + per-increment subtree prefix + tightening flag** (`N2-TC-02`, `N2-TC-03`) | A per-subtree epoch would reduce cross-subtree contention on the counter at the cost of a more complex staleness test. The prefix field already gives most of that benefit; the trade is a scaling question that needs deployment data the corpus does not have. |
| 11 | Dereliction alert thresholds | §12.1 gives 10 % hold rate; nothing gives a structural threshold | **`P = 1.0` mandatory emission; index ≥ 0.8 recommended alert** (`N2-DR-05`, `N2-DR-09`) | The `0.8` has no empirical basis and is configurable. Thesis §12.4's prototype configuration study is what would calibrate it. |
| 12 | Apex vacancy | §5.5 rule 3 escalates "to the next ancestor with an occupant"; silent on there being none | **Escalation ends at `BOD`, which also resolves the held actions; never auto-approve** (`N2-VC-04`) | Leaving the case without a target would make the hold a refusal that nobody decided. How `BOD` acts between meetings stays with its own rules. |
| 13 | A Tier 3 approver outside the beneficiary's line | §9 names "C-Suite or equivalent" and does not require an ancestor | **Allowed; the scope point is the nearest common ancestor** (`N2-EB-01a`) | Requiring an ancestor would be narrower than the thesis. Allowing one with no scope point would let a peer executive displace limits set above both. |
| 14 | Whether the functional minimum is optional | §12.3 names a *"functional minimum"*, defines nothing, and does not say whether one must exist | **Required at every grant that narrows a field, within the polarities a minimum can be compared against; reported when missing after a tightening; optional elsewhere; a minimum that could never fire is rejected** (`N2-DG-01a`) | Optional everywhere means detection rests on a declaration nobody is obliged to make, and a deployment that declares none has a conformant §8 that reports nothing. Required on every field of every envelope is the other end — thirty declarations per role, most about authority nobody narrowed, and a form-filling exercise degrades the entries that carry judgement. Required at a tightening as well would let a missing form delay the withdrawal of authority. The cost of the resolution is that a tightened authority can stand with no stated minimum until the report is answered. |
| 15 | Who receives a degeneracy finding | §12.3 says the *"Organization Builder should flag it"* and does not say who is told | **The occupant of the role that set the envelope binding the field, and the occupant of the role the finding is about; delivered, not merely available** (`N2-DG-05`) | Routing to the measured role alone hands the finding to the one party who cannot widen the envelope. Routing to the immediate supervisor is wrong in the deep-hierarchy case the whole document is written for, where the binding constraint sits several levels above the parent — the same reason `N2-WT-02`(e) names the binding role. Leaving it at the audit anchor is a record rather than a report. |
| 16 | Whether a check may delay a tightening | Silent; §5.3 requires rejection of a *wider* envelope only | **Never; it commits, binds descendants at once and is reported** (`N2-WT-01a`) | Refusing until every descendant is rewritten would make the most senior tightenings the slowest. Rewriting descendants silently would change documents their authors believe are in force. |
| 17 | How much the level above sees of one supervisor | §5.4 requires monitoring per supervisor and a structure in which each level oversees the one below. §12.8 warns that the same architecture enables surveillance | **Three figures, for the last closed period, one supervisor at a time; no ranking, comparison or series** (`N2-DR-08`, `N2-DR-08a`) | Showing nothing would leave dereliction visible only to the supervisor concerned. Showing everything at any time would make the surface a standing measure of a person, and people would then manage the figure and not the limits. |

## 16. Annotations

- **Why the per-field polarity table is the centre of this spec.** Thesis §5.3 reads as a complete rule because it has one row per dimension and the dimensions are the thing everyone talks about. The wire form has thirty-four fields and more than one direction of tightening, and the mismatch is invisible until an implementer sits down with the schema — at which point they invent a rule, ship it, and it disagrees with the next implementer's. `cooldown_seconds` is the proof that the gap is not pedantic: following the published thesis produces an envelope that violates the published invariant. Publishing the table converts thirty-four private decisions into one public one.
- **Why "no wider than" gets its own requirement and its own DO/DO NOT.** The distinction between `≤` and `<` looks like copy-editing and is not: `<` rejects the honest identical envelope, implementers work around rejections they believe are wrong, and the workaround is a `$99,999` cap under a `$100,000` parent. That cosmetic delta is worse than the equality it replaced, because equality is *detectable* as dereliction and a one-dollar delta is not. The precision protects the dereliction metric, not just the arithmetic.
- **Why the root must be declared, and why declaring it was not enough on its own.** Monotonic tightening is relative; it needs an anchor or it says nothing at the top of the tree. But an anchor that constrains nothing satisfies a bare declaration requirement and restores the vacuum — the same shape as the dereliction hole, one level up. The instructive part is where that had to be fixed. It looks like a defect in the absence rule (`N2-DM-04`, "absence is maximal permissiveness"), and it is not: below the root, an absent field inherits the position its ancestors recorded, so absence there widens nothing and the composition algebra is doing exactly what it should. Silence is only permission where nothing sits above to inherit from, and that is one envelope in the whole tree. So the obligation is completeness *at the root* — constrain the field or say, with a name and a date, that you are choosing not to — and the algebra beneath it never changes. §9's metric still measures the result; it is no longer the only thing standing between the tree and an unbounded grant nobody made.
- **Why the dereliction metric defines the empty case as 1.0.** The tempting definitions — `0`, or undefined — both let the worst configuration in the tree report the best score, because a supervisor who constrains nothing has no fields to be measured on. Defining "nothing constrained" as maximal pass-through is the only definition under which the metric points at the thing it was built to find.
- **Why dereliction is detected and not prevented, in this spec's own terms.** Prevention needs a floor: a constraint a supervisor may not remove. Every rule in §4 is an upper bound; a floor is a lower bound, a genuinely different primitive. And the floor's value is the role's functional minimum — which §8 establishes is an operator declaration, not a derivable quantity. `N2-DG-01a` requires that declaration at every grant that narrows a field, which is what makes detection work. Making the same number *bind* is a different act: a minimum stated too low would become an unenforceable floor instead of a detection that never fires, and the organisation would be enforcing a figure nobody checked. Deferring it is a judgement about ordering, not about difficulty.
- **Why the statement of the work is required at the point of narrowing, and not everywhere.** The functional minimum is the only thing in this document that says what the work under an authority *needs*; every other rule here is an upper bound. Left optional, it is the side of the comparison that goes missing exactly where the comparison would have been uncomfortable, and a deployment that declares none has a conformant §8 that reports nothing — a green result over a property nobody checked. The obligation attaches to **narrowing** because narrowing is where an authority is set: a field passed through unchanged leaves the role holding what its granter holds, and the granter's own minimum is already on the record for that value. Requiring thirty declarations per role would collect many about authority nobody touched, and form-filling degrades the entries that carry judgement. A tightening of authority already in force is the exception: it commits first and the missing statement is reported, because a revocation that waits for a form is not a revocation. The vacuity rule is the other half of it, and it is the more instructive half: `m = 0` on a ceiling satisfies the requirement in full and can never fire, so without it the repair would be satisfiable while the thing it prevents happens.
- **Why a degeneracy finding names a recipient, and why it is the setter of the binding envelope.** An anchor identifies the granting authority *in* a record without telling that authority anything, so a specification that stops there has built the detector and not the report. The role whose envelope binds the field cannot widen it: its granting role set it. So the finding goes to that granting role, wherever it sits, because in a deep hierarchy the envelope that has to move is frequently several levels above the measured role. And *notify* rather than *make available* is load-bearing: a finding sitting on a surface nobody queries is the detector the organisation was told it had.
- **Why the TOCTOU fix is asymmetric.** Symmetric treatment forces a choice between an unbounded revocation gap and a cache nobody can use. The asymmetry works because the two directions have opposite failure modes: a cached envelope that misses a widening over-restricts (fail-safe, visible, costs an approval), and one that misses a tightening grants revoked authority (the actual breach). Once you notice that, the rule writes itself — zero tolerance for tightening, TTL tolerance for widening — and the cost is one boolean per epoch increment, computed from a comparison the write path already performs.
- **Why the epoch check is authoritative and event subscription is not.** An event list can only invalidate what it enumerates. `pact/04` N4-19's list, through v1.2, was four items and missed vacancy — not through carelessness, but because vacancy changes the computation rule rather than any record the list watches. Any list will miss the next such class. A monotonic counter with a prefix test misses nothing by construction, costs nothing in the steady state, and keeps working when event delivery fails. The events are still worth having; they keep the cache warm. They are just not the correctness boundary.
- **Why `rate_limit` and `operating_hours` get a lossy-projection rule instead of a clever encoding.** Both are cases where the exact answer is not expressible in the wire form, and both admit a plausible-looking normalisation that widens — LCM for rates, `HH:MM` intersection for hours. The safe move is to say so: retain the exact form, project conservatively, mark the projection non-authoritative. That is less elegant than a closed-form composition and it is the honest statement of what the schema can carry. A spec that hides an inexpressible intersection behind a confident-looking single value is the `C1`-ordering failure of `pact/05` §4 all over again.
- **Why every threshold in this document is configurable and labelled.** The thesis is explicit that its evaluation is descriptive (§12.10) and that the configuration burden has never been measured (§12.4). Three numbers here — 20 %, 5 ×, 0.8 — therefore have no empirical basis, and a specification that presented them as fixed constants would be claiming a calibration nobody has performed. Labelling them is not hedging; it is the difference between a threshold a deployment can tune against its own data and a magic number an implementer copies forever.
