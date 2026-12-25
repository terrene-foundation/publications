# MCP-02: MCP Transport Surface (Foundation MCP Alignment Profile, Transports Section)

**Status**: Published; v1.5 amendment (supersedes v1.4)
**Version**: 1.5
**Date**: 2026-12-25
**Supersedes**: v1.4 (2026-12-25), v1.3 (2026-12-23), v1.2 (2026-08-25), v1.1 (2026-08-25), v1.0 (2026-04-26)
**License**: CC BY 4.0
**Editor**: Terrene Foundation Standards Working Group

---

## 0. Conventions

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** in this document are to be interpreted as described in RFC 2119 and RFC 8174.

Conformance levels referenced by this spec follow `eatp/07-conformance.md@v0.11` and the suite-level conformance taxonomy defined in `eatp/00-suite-conformance.md@v1.2` §5: **Compatible-Legacy**, **Conformant**, **Complete**.

This spec is the **transport-surface section** of the Foundation MCP Alignment Profile registered among the Foundation's standards categories ("Core Protocols → MCP Alignment Profile"; see `interoperability/01-mcp-alignment-profile.md` §2). It does not re-specify the upstream Model Context Protocol wire format; it specifies which upstream transports a Foundation-conformant MCP server MUST/SHOULD/MAY support, and the Foundation-side governance hook surface those transports MUST expose. Upstream MCP is cited at version-dated URL `modelcontextprotocol.io/specification/2025-06-18` (the latest stable revision at adoption time of this draft).

This spec is **paired** with PACT-04 (`pact/04-mcp-governance-enforcer.md@v1.10`) under the paired-spec rule (*Paired specifications* in `interoperability/shared-hook-contract.md@v1.1`). The two specs share a single hook contract artefact (`interoperability/shared-hook-contract.md@v1.1`); both cite that artefact at the same version, and an amendment that changes the contract forces a paired re-draft. This spec inherits D7 (fail-closed under unavailability; FailAudited sub-conformance) co-owned with PACT-04, plus D1, D2a/b/c/d, D3 from `eatp/08-algorithm-identifier.md@v1.5` (algorithm identifier carriage in audit anchors emitted at hook fire-points, and the legacy-corpus acceptance discipline for chained parents) and D4 from `eatp/09-tiered-audit-dispatcher.md@v1.7` (witness binding for global anchors that include transport-tagged audit anchors). Citations are version-pinned per `eatp/00-suite-conformance.md@v1.2` §3.

## 0.1 Errata summary (v1.1)

A MINOR erratum over v1.0. It is not documentation-grade: it changes the tier a conformant implementation dispatches its non-blocking transport-tagged audit anchors to. It changes no conformance vector — V1–V6 name no tier — and no requirement of N1–N6.

| Erratum                      | Defect in v1.0                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | Resolution in v1.1                                                                                                                                                                                                                                                                                   |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **E1** (undefined tier name) | §3.3's D4 inheritance bullet directs transport-tagged audit anchors to a `decision` tier. `eatp/09-tiered-audit-dispatcher.md` §4.1's reference tier set has never contained it; the verify-class tier is **`verify`**. Under `eatp/09@v1.0` the name was a harmless misnomer; **`eatp/09` v1.1 declared the five-tier set authoritative and routed every unrecognised name to `unknown-tier` (N9-D-02)**, so an implementation following the bullet has its anchors rejected by a reference dispatcher. The name is a survival of the planning-stage tier vocabulary (`decision`, `posture`, `recovery`, `compliance`) that the published `eatp/09` §4.1 set did not adopt — the same root as the `verification` defect in the paired PACT-04 spec. | §3.3's D4 bullet names **`verify`** and `safety`, matching `eatp/09` §4.1's class of event: `verify` carries _"All VERIFY outcomes (auto-approved, flagged, held)"_, `safety` carries _"Constraint violations, BLOCKED verdicts"_. The pairing is unchanged; only the name of the non-blocking half. |

**Re-pin.** The `eatp/09-tiered-audit-dispatcher.md` citation moves `@v1.0` → `@v1.1.1` at every site and the §0.2 Pin-register hold is discharged and its row removed. Re-validated, not blindly re-pinned: E1 **is** the re-validation of the §4.1 tier set, the surface that made this spec not a D4-only consumer and so never eligible for the `eatp/09` §11 deferral. D4 itself is unchanged from `eatp/09` v1.0 through v1.1.1 (that spec's §11). N9-S-01 does not reach this spec: it dispatches to `verify` and `safety`, neither of which is indefinitely sealed. The `pact/04-mcp-governance-enforcer.md` citation moves `@v1.0.2` → `@v1.1` (its paired v1.1 erratum; suffix-only — it amends no D7 surface this spec inherits).

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). Citing specs requiring re-validation: `eatp/00-suite-conformance.md` (binding D7 co-owned) and `pact/05-envelope-schema.md` (the pre-invocation hook surface consumed by its N7-T-01). E1 amends neither D7 (§3.2 N6) nor the hook surface, so a **suffix-only re-pin** to `@v1.1` is sufficient for both.

**Paired-spec note.** PACT-04 carries the identical defect (`verification`) from the same source and is amended to v1.1 in the same change set, satisfying the §0 paired-spec rule. Both specs keep the shared hook contract at v1.0, so the co-pin holds and PACT-04 N4-15 sees no drift.

### 0.1.1 Errata summary (v1.2)

A MINOR erratum over v1.1. It re-pins this spec's `eatp/08-algorithm-identifier.md` citation from `@v1.0` to `@v1.1.1` and performs the re-validation that pin was held open for. It changes no hook contract, no transport floor, no conformance label, and no requirement of N1–N6; it pins the `alg_id` **encoding** this spec's audit anchors carry, at the shape `eatp/08` v1.1 fixed, and completes the backward-compatibility inventory with D2d.

| Erratum                                    | Defect in v1.1 | Resolution in v1.2 |
| ------------------------------------------ | -------------- | ------------------ |
| **E2** (`alg_id` carriage unpinned)        | §3.2 N4, §3.3 and V6 say the anchor's `alg_id` is *"carried in the audit anchor payload"* and is *"the first canonical-form field"*, without pinning its on-wire shape. That is the exact ambiguity `eatp/08` v1.1 **E1** closed, and `eatp/08` §8 names this spec by name: its hook-fire-point anchors are *"squarely within E1's encoding surface, so it MUST re-pin."* As written, V6 passes for a server emitting a nested-object `alg_id` — the shape a reference verifier now routes to `alg-id-shape-mismatch` unless it qualifies for transitional D2d acceptance. | §3.2 N4, §3.3 and V6 pin `alg_id` to a **top-level JSON string** registry token at the head of the JCS canonical form, and record that the nested-object and unsigned-`algorithm`-metadata shapes are acceptance-side transitional forms (D2d) and never conformant emissions. **V6's expected result changes**: a nested-object emitter now fails it. |
| **E3** (D2d absent from the inheritance inventory) | §0 and §3.3 inherit *"D2a/b/c"* only. The legacy corpus this spec's transports observe is **two** populations, not one — the no-field implicit-v1 record and the D2d pre-registry explicit form (`eatp/08` §4.5; `eatp/00-suite-conformance.md` v1.1 §2.3 D2d scoping note and §4) — sunset jointly on one schedule. | §0, §3.3 and §7 inherit **D2a/b/c/d** and name both populations, their shared dated-and-witnessed constraints, and the joint `eatp/08` §7.2 sunset. The suite-level restatement is cited at `eatp/00` §2.3 / §4. |

Both changes restate `eatp/08@v1.1.1`; **no requirement originates here**. Released as MINOR rather than PATCH because V6's expected result changes for a shape that previously passed, which is the same test `eatp/09`/`eatp/10` applied to their own vector corrections.

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). Citing specs requiring re-validation: `eatp/00-suite-conformance.md` (binding D7 co-owned) and `pact/04-mcp-governance-enforcer.md` / `pact/05-envelope-schema.md`. E2 and E3 touch §3.2 N4, §3.3's D1/D3 and D2 bullets, V6 and §7 — and amend **neither** D7 (§3.2 N6, §3.3's D7 bullet, both unchanged) nor the hook surface — so a **suffix-only re-pin** is sufficient for all three.

This erratum also re-pins `eatp/07-conformance.md` `@v0.2` → `@v0.3` (additive draft change; this spec cites EATP-07 only for the conformance-level taxonomy at §0, untouched by v0.3) and `eatp/11-posture-store.md` `@v1.1` → `@v1.1.1` (its erratum amends the evidence-hash surface, not **D5**, which is what N3 and V5 consume here). Both suffix-only.

### 0.1.2 Errata summary (v1.3)

A MINOR erratum over v1.2. It fits N4 to the signed layout of an Audit Anchor that `eatp/02-trust-lineage-chain.md` v0.4 B-7 fixes. It changes no hook contract, no transport floor and no conformance label.

| Erratum | Defect in v1.2 | Resolution in v1.3 |
| --- | --- | --- |
| **E4** (where the transport tag sits) | N4 puts the transport tag on the anchor and forbids it in the hashed bytes, without naming the member. | N4 names it: `transport_metadata`, an unsigned top-level member. |
| **E5** (names and places in the new layout) | N4, V1 and V2 use field names, and one place for `alg_id`, that an anchor carrying `record_format` does not have. | N4 states the corresponding members, where `alg_id` sits, and what a comparison leaves out. |

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). Citing specs requiring re-validation: `eatp/00-suite-conformance.md`, `eatp/08-algorithm-identifier.md`, `pact/02-operating-envelope.md`, `pact/04-mcp-governance-enforcer.md`, `pact/05-envelope-schema.md` and `interoperability/01-mcp-alignment-profile.md`. **D7** and the hook surface are unchanged.

### 0.1.3 Amendment summary (v1.4)

A MINOR amendment over v1.3. No conformance vector changes.

| Change | Gap in v1.3 | Resolution in v1.4 |
| --- | --- | --- |
| **E6** (who is calling) | §6 Q2, under Open questions, required a Capability Attestation when a connection opens. It did not say that an attestation does not prove who presents it. | New **N7** (§3.2) states the requirement, and requires the caller to show possession as well, by a fresh proof made for this server. It covers legacy SSE too, so that a client cannot avoid it by choosing SSE. Q2 is resolved and points to it. |
| **E7** (payloads) | The hook contract gave no members or types. | Version 1.1 of the contract gives them (N2, §5). |

**What an existing deployment must do.** A server on Streamable HTTP or legacy SSE requires an attestation when a connection opens, asks the caller for a fresh proof of possession made for that server, and ties every later request to that caller (N7). A client that cannot give both can no longer connect to it. Every server uses the member names and types of the hook contract.

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). Citing specs requiring re-validation: `eatp/00-suite-conformance.md`, `eatp/08-algorithm-identifier.md`, `pact/02-operating-envelope.md`, `pact/04-mcp-governance-enforcer.md`, `pact/05-envelope-schema.md` and `interoperability/01-mcp-alignment-profile.md`. **D7** and N1 to N6 require what they did.

### 0.1.4 Amendment summary (v1.5)

A MINOR amendment over v1.4.

| Change | Gap in v1.4 | Resolution in v1.5 |
| --- | --- | --- |
| **E8** (the form of the proof) | N7 asked for a proof of possession and did not fix its form, so no vector could test it. | The proof is that of `eatp/02` KP-1 to KP-6. N7 fixes the two headers, the name of the server, the refusals and their codes. New vectors V7 and V8. |
| **E9** (later requests) | N7 had every later request tied to the caller, and did not say how. | Every request carries the attestation and a proof of its own. A session identifier proves nothing. N7 also says when an open stream ends, and what becomes of a call that is still running. |
| **E10** (one name, two agents) | A delegate can name an agent as another path already does, with a key of its own. | The server accepts an `agent_id` only on the path, or from the issuer, for which it knows that agent. It does not accept an attestation that an agent issues for itself (`eatp/02` LR-7, *Who may attest*). |

**What an existing deployment must do.** A client sends both headers with every request, and makes a new proof for each. The operator publishes the exact string that names the server. A server keeps a store of used proofs that all its machines share, keeps their clocks within a minute of each other, and records for each agent on which path or from which issuer it knows it. A client or server that used another form of proof changes both sides together.

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). Citing specs requiring re-validation: `eatp/00-suite-conformance.md`, `eatp/02-trust-lineage-chain.md`, `eatp/08-algorithm-identifier.md`, `pact/02-operating-envelope.md`, `pact/04-mcp-governance-enforcer.md`, `pact/05-envelope-schema.md` and `interoperability/01-mcp-alignment-profile.md`. **D7**, N1 to N6, V1 to V6 and the hook contract are unchanged.

### 0.2 Pin register

Cross-spec citations in this document whose pinned version diverges from the cited spec's current
version, with the review that put each one there. Required by `eatp/00-suite-conformance.md` §3.4;
checked mechanically by the Foundation. A pin equal to its target's current version needs no
row. **`Reviewed against` is the version actually read when reaching the verdict** — a hold expires
when the cited spec moves past it, so a hold is re-earned at each amendment, never inherited.

_No divergent pin: as of v1.2 every cross-spec citation in this document is current. The `eatp/08-algorithm-identifier.md` `@v1.0` hold recorded here on 2026-08-23 is **discharged** — §0.1.1 E2 is the encoding restatement it was waiting on._

_`pact/05-envelope-schema.md` re-pinned `@v1.1` → `@v1.2` on 2026-12-23. **Reviewed against** v1.2, which corrects the direction of classification-ceiling comparison (the lower ordinal is the more restrictive) says that `force_install` is one of two widening primitives, and adds the installer Role's stable identifier to the `force_install` anchor. **Basis:** this spec cites it only for the transitive composition of `mcp:<server-name>` (its §5.4) and compares no classifications. §5.4 is unchanged. Suffix-only; this spec's version does not move._

_`pact/04-mcp-governance-enforcer.md` re-pinned `@v1.4` → `@v1.5` on 2026-12-23. **Reviewed against** v1.5, which records a `BOD` decision by its resolution (N4-13a), adds a stable identifier beside each role address (N4-30, N4-37), says that role reassignment includes a move of any ancestor (N4-19), re-holds an action whose bypass was revoked (N4-10), and evicts a cached envelope when the bypass that widened it ends (N4-19). **Basis:** this spec is the paired specification. It relies on PACT-04's zones and tiers (§3.3, N4-8a), on D7 (N4-21 to N4-29) and on the shared hook contract, none of which v1.5 changes. The new fields are ones the middleware writes into its own anchors; no transport behaviour changes. Suffix-only; this spec's version does not move._

_`eatp/11-posture-store.md` re-pinned `@v1.1.1` → `@v1.2` on 2026-12-23. **Reviewed against** v1.2, which ends a raise made on evidence when that evidence ends (N3-EP-08), requires the configuration to be registered (N3-S-08) and adds `effective_posture_until` (N3-EP-11). **Basis:** N3 and vector V5 rely on the posture being read at each governance check through `effective_posture`. That is unchanged, and it is what makes a fall by lapse of time visible here: the next hook reads the fallen posture on every transport. V5 mutates the posture with a downgrade, which needs no `EvidenceBasis`. Suffix-only; this spec's version does not move._

_`pact/04-mcp-governance-enforcer.md` re-pinned `@v1.5` → `@v1.6` on 2026-12-23. **Reviewed against** v1.6, which stops serving a cached envelope once the evidence behind a posture it depends on has ended (N4-19, N4-20), and re-holds an approved action when that evidence has ended or its skill's binding is suspended (N4-10). **Basis:** this spec is the paired specification. It relies on PACT-04's zones and tiers, on D7 (N4-21 to N4-29) and on the shared hook contract, none of which v1.6 changes. The new checks are inside the middleware. Suffix-only._

_`pact/05-envelope-schema.md` re-pinned `@v1.2` → `@v1.3` on 2026-12-23. **Reviewed against** v1.3, which applies a skill's posture floor at every execution (N7-V-04a) and replaces a reference to an undefined rule with the rule in words (§5.1). **Basis:** this spec cites the transitive composition of `mcp:<server-name>` (its §5.4), which is unchanged. Suffix-only._

_`eatp/07-conformance.md` re-pinned `@v0.5` → `@v0.6` on 2026-12-23. **Reviewed against** v0.6, which adds a pointer to `eatp/11` N3-EP-08. **Basis:** this spec cites it for the conformance levels, which are unchanged. Suffix-only._

_`eatp/00-suite-conformance.md` re-pinned `@v1.0.1` → `@v1.0.2` on 2026-12-23. **Reviewed against** v1.0.2, which changes N-suite-7 (§2.6) only. **Basis:** this spec cites §2.3 and §4, which are unchanged. Suffix-only._

_`pact/04-mcp-governance-enforcer.md` re-pinned `@v1.6` → `@v1.7` on 2026-12-23. **Reviewed against** v1.7, which adds a reason code to N4-21 (`content_hash_key_unavailable`, `Blocked` in every `FailureMode`), keyed hashes (N4-39 to N4-42), profiles (§6.3, B-8) and two tier rules (N4-8a, N4-11). **Basis:** the paired specification, and **affected**: N4 names the subtype `pact_verdict` and the keyed `transport_uniform_id`, and §3.3 sends a hold after a transport failure to `safety` under N4-8a. D7 gains a cause that is always `Blocked`. The middleware decides it before the call is forwarded, so N6, which governs an interrupted call, does not change._

_`eatp/08-algorithm-identifier.md` re-pinned `@v1.1.1` → `@v1.2` on 2026-12-23. **Reviewed against** v1.2, which amends D1 (§3.4: an anchor carrying `record_format` is hashed as `eatp/02` B-7(b-bis) states) and exempts anchors already in a chain from re-signing (§7.3). **Basis:** D1 is **affected** for a chained parent; §3.3 cites the rule and does not restate what the hash covers. D2a to D2d and D3 are unchanged, and N4 and V6 say where `alg_id` sits in substrate framing._

_`eatp/09-tiered-audit-dispatcher.md` re-pinned `@v1.2` → `@v1.3` on 2026-12-23. **Reviewed against** v1.3, which adds the kept `DispatchReceipt` and the signed-tier check (§3.2), `prior_anchor_hash` on a purge (§4.3), profiles (§4.4), the Merkle construction (§5.2) and clauses 7 to 9 of N9-X-03. **Basis:** D4 and the tiers of §4.1 used in §3.3 are unchanged. V4 needs a witnessed global anchor and nothing else from that spec._

_`eatp/11-posture-store.md` re-pinned `@v1.2` → `@v1.3` on 2026-12-23. **Reviewed against** v1.3, which gives the posture anchors a fixed layout (§6.5), makes `reason` a code (N3-T-01) and forbids new identifiers that contain `@` (N3-R-04). **Basis:** N3-A-03, a posture read at each decision, is unchanged. N3 and V5 rest on it._

_`pact/05-envelope-schema.md` re-pinned `@v1.3` → `@v1.4` on 2026-12-23. **Reviewed against** v1.4, which gives its anchors profiles (§6.6.1), records a call to a server without an envelope by its verdict anchor (N7-T-03) and records a fixed acknowledgement marker (N7-FI-03). **Basis:** the composition rule of §5.4, which this spec's hook surface serves, is unchanged._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.3` → `@v0.4` on 2026-12-23. **Reviewed against** v0.4, which fixes the signed layout of an Audit Anchor in Element 5 (B-0 to B-7) and closes its signed members to unlisted ones. **Basis:** Element 4, the attestation a server requires at connection, is unchanged. Element 5 is **affected**, and N4 is the re-validation._

_`eatp/00-suite-conformance.md` re-pinned `@v1.0.2` → `@v1.1` on 2026-12-23. **Reviewed against** v1.1, which restates D1 and D7 as amended (§2.2, §2.7) and notes where `alg_id` sits in substrate framing (§2.1). **Basis:** this spec cites §2.3 and §4, which are unchanged. N-suite-4 (§2.7) gains the cause named under `pact/04` above._

_`eatp/07-conformance.md` re-pinned `@v0.6` → `@v0.7` on 2026-12-23. **Reviewed against** v0.7, which excludes an Audit Anchor already in a chain from automatic re-signing and names all nine clauses of N9-X-03. **Basis:** this spec cites it for the names of the conformance levels, which are unchanged._

_`pact/04-mcp-governance-enforcer.md` re-pinned `@v1.7` → `@v1.7.1` on 2026-12-23. **Reviewed against** v1.7.1, which rewords one sentence of N4-21 and corrects one basis in its own §0.2. **Basis:** the paired specification. N4-8a, N4-30 and the D7 clauses permit and refuse what they did before, so N4, N6 and §3.3 stand._

_`eatp/09-tiered-audit-dispatcher.md` re-pinned `@v1.3` → `@v1.4` on 2026-12-23. **Reviewed against** v1.4, which fixes the signed form of a `DispatchReceipt` (N9-D-06), refuses a second dispatch of the same signed anchor where it carries `record_format` (N9-D-07), allows a `null` range on `tier_compacted` and `tier_purged` (§4.4), and extends N9-X-01 and N9-X-03 (keys, markers, purge receipts, head proofs, evidence lines and the end of an export). **Basis:** D4 and the tiers of §4.1 used in §3.3 are unchanged. N9-D-07 is keyed on signed bytes and not on `transaction_id`, so the several anchors of one call are still accepted._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.4` → `@v0.5` on 2026-12-23. **Reviewed against** v0.5, which bars an old-form anchor from a tier that has ever accepted its emitter's adoption anchor, says whose an earlier anchor is, has every adoption marker exported, and says which positions a verifier reports as `position-unproven` (B-0b). **Basis:** Element 4 and the layout that N4 follows are unchanged._

_`eatp/00-suite-conformance.md` re-pinned `@v1.1` → `@v1.1.1` on 2026-12-23. **Reviewed against** v1.1.1, which rewords one sentence of §2.7. **Basis:** this spec cites §2.3 and §4, which are unchanged._

_`eatp/07-conformance.md` re-pinned `@v0.7` → `@v0.8` on 2026-12-23. **Reviewed against** v0.8, which extends the Level-2 and Level-3 export bullets to match N9-X-03. **Basis:** this spec cites it for the names of the conformance levels, which are unchanged._

_`pact/05-envelope-schema.md` re-pinned `@v1.4` → `@v1.5` on 2026-12-24. **Reviewed against** v1.5, which refuses an install whose envelopes cannot be read or are not in force (N7-V-06), gives each refusal one code (N7-V-07), and says how a refused upgrade is recorded (§6.7). **Basis:** the composition rule of §5.4, which this spec's hook surface serves, is unchanged._

_`pact/04-mcp-governance-enforcer.md` re-pinned `@v1.7.1` → `@v1.8` on 2026-12-24. **Reviewed against** v1.8, which adds N4-43, on the blocks that `pact/07` requires, and says that the list of N4-21 covers unavailability only. **Basis:** the paired specification. N4-8a is unchanged. N4-30 has one more case in which `gradient_owner` is `null`, which N4 here neither reads nor sets. N4-43 permits no approval, so D7, N6 and §3.3 stand._

_`eatp/09-tiered-audit-dispatcher.md` re-pinned `@v1.4` → `@v1.5` on 2026-12-24. **Reviewed against** v1.5, which names under `delegation` in §4.1 the access decisions that `pact/03` N3P-B-07 sends there, and excepts them from `verify`. v1.5 also fixes the compacted block (N9-R-03), says what a replaced dispatcher key still proves (N9-G-05), and extends clauses 3 to 5 of N9-X-03. **Basis:** D4 is unchanged. The verdict anchors of §3.3 are not access decisions under `pact/03`, so they keep their tiers._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.5` → `@v0.6` on 2026-12-24. **Reviewed against** v0.6, which lists `pact/03`, `pact/06`, `pact/07` and the new versions of `eatp/09` and `pact/04` in the table after B-0, points to the new profiles, lets type `c` commit to another value where a profile says so, and amends B-0b for compacted runs and for emitters whose anchors one dispatcher key signs. **Basis:** Element 4 and the layout that N4 follows are unchanged._

_`eatp/08-algorithm-identifier.md` re-pinned `@v1.2` → `@v1.3` on 2026-12-24. **Reviewed against** v1.3, which accepts an implicit-v1 record at the start of a chain that has since moved to `alg_id` (D2a, §4.1 condition 3), and says how "previously" is judged in D2b and D2d. **Basis:** D1, D2c and D3 are unchanged. This spec applies D2a, D2b and D2d by reference and restates none of their conditions, so N4, V6 and §3.3 stand. §3.3 names the dated and witnessed constraints and the sunset, which are unchanged._

_`eatp/00-suite-conformance.md` re-pinned `@v1.1.1` → `@v1.2` on 2026-12-24. **Reviewed against** v1.2, which restates N-suite-3 (§2.3) after D2a changed. **Basis:** §3.3 cites §2.3 for the two legacy populations and §4 for the sunset. Both populations and §4 are unchanged; the third condition of §2.3 now asks for the order of records._

_`eatp/07-conformance.md` re-pinned `@v0.8` → `@v0.9` on 2026-12-24. **Reviewed against** v0.9, which extends the Level-2 and Level-3 export bullets to match N9-X-03. **Basis:** this spec cites it for the names of the conformance levels, which are unchanged._

_`eatp/08-algorithm-identifier.md` re-pinned `@v1.3` → `@v1.4` on 2026-12-24. **Reviewed against** v1.4, which does not count a witness run by the Foundation for an adoption or first-v2 marker (D2c, §4.3). **Basis:** D1, D3 and the top-level string of §3.1, which N4 and V6 use, are unchanged. §3.3 inherits D2a/b/c/d by reference, so a transport anchor whose legacy parent has only a Foundation-witnessed marker is judged as EATP-08 says._

_`eatp/09-tiered-audit-dispatcher.md` re-pinned `@v1.5` → `@v1.6` on 2026-12-24. **Reviewed against** v1.6, which does not count a witness run by the Foundation as the external witness, and has a Complete dispatcher say who runs each witness (N9-G-06). **Basis:** the tiers of §4.1 and N9-D-02 are unchanged. §3.3 and the Complete-level extension of V4 ask for an external witness under D4 and name none. That witness can no longer be the Foundation's._

_`eatp/11-posture-store.md` re-pinned `@v1.3` → `@v1.4` on 2026-12-24. **Reviewed against** v1.4, which refuses a person's posture history to others (N3-S-09), limits evidence about a person (N3-S-10) and treats a principal as a person until it is shown to be software (N3-S-11). **Basis:** D5 and N3-A-03 are unchanged: a posture is read when the decision is made, and is the same on every transport. N3-S-09 gives the posture in force to whoever has to apply it, which is all that N3 here needs._

_`pact/04-mcp-governance-enforcer.md` re-pinned `@v1.8` → `@v1.9` on 2026-12-24. **Reviewed against** v1.9, which refuses a skill's action in every `FailureMode` where its forced install has expired and cannot be reconciled (N4-25), and has the cache check that expiry at every lookup (N4-19). **Basis:** the paired specification. The members of `pact_verdict` (§6.3), the tiers of N4-8a and the hook contract are unchanged. N6 here allows only HELD or BLOCKED after a transport failure. The new rule of N4-25 is about the engine, and also blocks. This spec needs no edit._

_`pact/05-envelope-schema.md` re-pinned `@v1.5` → `@v1.6` on 2026-12-24. **Reviewed against** v1.6, which changes what the force-install ledger answers (N7-FI-05) and ends an expired `force_install` grant even where the envelopes cannot be read (N7-FI-06, item 4). **Basis:** this spec cites the composition of `mcp:<server-name>` (N7-T-01), which is unchanged. A skill whose forced install has expired unreconciled is granted nothing, and the middleware refuses its calls, not the transport._

_`eatp/00-suite-conformance.md@v1.2` is cited since 2026-12-24 for the conformance levels (§5), D7 (§2.7) and the citation rule (§3), as well as for §2.3 and §4. The cited sections state these rules. The hook contract is the same contract at the same version, now at `interoperability/shared-hook-contract.md`. Under its *Paired specifications*, a paired re-draft now follows only from an amendment that changes the contract; any other amendment needs the other specification to be re-validated and re-pinned. No requirement on an implementation changes, so this document's version does not move._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.6` → `@v0.7` on 2026-12-25. **Reviewed against** v0.7, which says how an anchor's signature is made and written (B-7(i)) and what `lineage_hash` covers (B-7(j)), and closes the signed members of Genesis, Delegation, Constraint Envelope and Capability Attestation records that carry its new format marker (LR-1 to LR-7). **Basis:** the layout that N4 follows is unchanged, and so are the fields of Element 4. That specification now says that a Capability Attestation does not prove who presents it. The default resolution of Q2 still has a server require one when a connection opens. Checking it shows what the issuer stated about the named agent, and a server that must know who is calling needs separate proof of it._

_`eatp/07-conformance.md` re-pinned `@v0.9` → `@v0.10` on 2026-12-25. **Reviewed against** v0.10, which names SIG-1 to SIG-5 of `eatp/08`, and B-7(j) and the format marker of `eatp/02`, at Levels 1 and 2. **Basis:** this spec cites it for the names of the conformance levels, which are unchanged._

_`eatp/08-algorithm-identifier.md` re-pinned `@v1.4` → `@v1.5` on 2026-12-25. **Reviewed against** v1.5, which says what an Ed25519 signature covers, how it is checked and how it is written (§3.5, SIG-1 to SIG-5), adds three error codes and vectors V10 to V12, and has D2a read the date of a Genesis Record from `created`. **Basis:** D1, D2b to D2d, D3 and the top-level string of §3.1, which N4 and V6 use, are unchanged._

_`eatp/09-tiered-audit-dispatcher.md` re-pinned `@v1.6` → `@v1.7` on 2026-12-25. **Reviewed against** v1.7, which applies the signature rules of `eatp/08` §3.5 to receipts and global anchors (§3.2, §5.2), lets an export carry the lineage object (N9-X-01) and adds V13. **Basis:** the tiers of §4.1, N9-D-02 and D4 are unchanged._

_`eatp/11-posture-store.md` re-pinned `@v1.4` → `@v1.5` on 2026-12-25. **Reviewed against** v1.5, which has N3-A-02 take the lineage hash of an anchor that carries `record_format` from `eatp/02` B-7(j). **Basis:** D5 and N3-A-03 are unchanged. N3 here reads the posture in force, and not the anchor that records it._

_`pact/04-mcp-governance-enforcer.md` re-pinned `@v1.9` → `@v1.10` on 2026-12-25. **Reviewed against** v1.10, which defines invalidation events (N4-19) and cites version 1.1 of the hook contract. **Basis:** the paired specification. The list of N4-19, the zones, the tiers and D7 are unchanged. Both specifications cite the hook contract at v1.1, as N4-15 requires._

_`pact/05-envelope-schema.md` re-pinned `@v1.6` → `@v1.7` on 2026-12-25. **Reviewed against** v1.7, which has a tool that issues or compiles an envelope refuse a limit name that the schema does not define (N7-S-04), and says whom a change to an ancestor's envelope reaches (§6.6.1). **Basis:** the composition of `mcp:<server-name>` (N7-T-01) is unchanged._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.7` → `@v0.8` on 2026-12-25. **Reviewed against** v0.8, which fixes the form of a possession proof (KP-1 to KP-6). **Basis:** N7 is **affected in substance**, and v1.5 is the re-validation. LR-7 now asks a delegator for its proof in the form of KP-5. In LR-2, `delegate_key` may now name the key of an agent that signs only such proofs. LR-7 now also says who may attest, and N7 applies that rule to every attestation. LR-3 to LR-6, § *Verification Process* and the layout that N4 follows are unchanged._

_`eatp/07-conformance.md` re-pinned `@v0.10` → `@v0.11` on 2026-12-25. **Reviewed against** v0.11, which has Level 1 make and check possession proofs as `eatp/02` KP-1 to KP-5 state, and has Levels 1 and 2 apply *Who may attest* of its LR-7. **Basis:** this spec cites it for the names of the conformance levels, which are unchanged._

## 1. Scope

The registration of the Foundation MCP Alignment Profile (`interoperability/01-mcp-alignment-profile.md` §2) declares four Profile sections: capability mapping, EATP trust overlay for MCP, context portability via MCP, and governance integration. The Profile presupposes that MCP servers exist and speak MCP; it does not specify which transports a Foundation-conformant server must speak, and before this spec no published normative MCP content existed under `interoperability/`. This spec is the **first** normative section of the Profile, scoped strictly to transports.

This specification fills the transport gap. It defines:

1. The set of upstream MCP transports a Foundation-conformant MCP server MUST support, SHOULD support, and MAY support, and the conditions under which legacy SSE is permitted.
2. The transport-side hook surface that any governance middleware (notably PACT-04 `McpGovernanceEnforcer`) MUST be able to compose with, by reference to `interoperability/shared-hook-contract.md@v1.1`.
3. The cross-transport equivalence requirements: posture, audit anchor identity, and verdict semantics MUST NOT depend on which transport carried a tool call.
4. The fail-closed default for transport-failure scenarios (stdio pipe break, HTTP connection reset, SSE stream drop), inherited from suite-level D7 and made specific to the transport boundary.
5. The conformance label scoping rule: a server that claims the "MCP/A2A Compatible" label, whose subject is protocol bridge compliance, MUST disclose which transport floors it meets.
6. Six conformance vectors (V1–V6) covering cross-transport blocked-action parity, audit anchor identity, middleware composability, fail-closed under transport failure, posture mutation propagation, and algorithm-id transport-agnostic carriage.

This spec is paired with PACT-04 and depends transitively on `eatp/08-algorithm-identifier.md@v1.5`, `eatp/09-tiered-audit-dispatcher.md@v1.7`, `eatp/11-posture-store.md@v1.5`, and `pact/05-envelope-schema.md@v1.7` through PACT-04's middleware semantics.

### 1.1 Relationship to MCP Alignment Profile

This spec is **one section of a larger Profile**. The other Profile sections — capability mapping, EATP trust overlay, context portability, and governance integration — are explicitly out of scope here and remain to be filed as siblings under `interoperability/`. The intended layout, once the Profile is fully realised, is:

- `interoperability/01-mcp-alignment-profile.md` — thin parent index.
- `interoperability/02-mcp-transports.md` — this spec.
- `03-mcp-capability-mapping.md` — future sibling.
- `04-mcp-trust-overlay.md` — future sibling (EATP overlay).
- `05-mcp-context-portability.md` — future sibling.

Two facts about the Foundation's standards process bear on the Profile:

- The Profile is registered as a core protocol with four sections (`interoperability/01-mcp-alignment-profile.md` §2). This spec extends that registration.
- "MCP/A2A Compatible" is the Foundation's conformance label for interoperability. Its subject is protocol bridge compliance. This spec gives the label normative transport content (N5). The implementer declares this label; the Foundation does not certify servers.

This spec's scope is **transports only**. Capability mapping, trust overlay, and governance integration are deferred to sibling sections. If a sibling later contradicts this spec's transport requirements, the contradiction is resolved in the sibling's drafting cycle, not by silently amending this spec; cross-spec citation versioning per `eatp/00-suite-conformance.md@v1.2` §3 forces explicit amendment-issues.

### 1.2 Out of scope

- Re-specification of upstream MCP wire formats (JSON-RPC 2.0 framing, message envelope, request/response/notification semantics, initialization handshake, capability negotiation, tool/resource/prompt method dispatch). All such mechanics remain delegated to upstream `modelcontextprotocol.io/specification/2025-06-18`.
- A Foundation-specific transport that competes with upstream MCP. This spec selects from the upstream-defined transports; it does not invent new ones.
- Transport-layer encryption details. TLS for HTTP-based transports is delegated to operator policy and IETF; stdio inherits OS-level isolation.
- Authentication tokens carried by the transport. The transport carries the EATP Capability Attestation (N7); the transport does not mint it. Attestation format is delegated to `eatp/02-trust-lineage-chain.md@v0.8` (Element 4, Capability Attestation).
- The governance middleware itself. Hook semantics, decision evaluation, envelope lookup, audit emission, and verdict dispatch are owned by PACT-04. This spec specifies only the transport-side handshake against which the middleware composes.
- Deployment topology. A stdio server tunneled over SSH is a stdio server for conformance purposes; the deployment is invisible to the wire format.

## 2. Motivation

Three independent failure modes motivate this specification.

**First, the upstream transport landscape is shifting and Foundation conformance is undefined against it.** Upstream MCP `modelcontextprotocol.io/specification/2025-06-18` defines three transports: stdio (stable; the universal floor every MCP client supports), SSE (deprecated as of 2025-03-26; retained for browser-class legacy clients), and Streamable HTTP (stable; the upstream-recommended replacement for SSE for remote-server use cases). Before this spec, the Foundation had not pronounced on which of these a server claiming the "MCP/A2A Compatible" label MUST support. A server that supports only SSE and a server that supports only Streamable HTTP are both nominally MCP-speaking but interoperate with disjoint client populations; the conformance label gives operators no signal.

**Second, the transport surface is the only place the governance hooks can attach.** PACT-04 specifies the `McpGovernanceEnforcer` middleware that intercepts tool calls, looks up the calling skill's `TaskEnvelope` (per PACT-05), evaluates against effective posture (per EATP-11), and emits a verdict via the verification gradient. The middleware is meaningless without hook points; the hook points are necessarily transport-side events (a tool call cannot be intercepted before the transport delivers it, and a streamed frame cannot be enforced without a per-frame hook). Without a normative transport-hook contract, every implementation invents its own, and the cross-implementation invariant "same envelope, same verdict, regardless of transport" cannot be tested.

**Third, transport failure is silently approval-prone.** A naïve transport implementation that loses a stdio pipe mid-invocation or sees an HTTP connection reset has three options: report failure, discard the call, or mark the call as completed-with-partial-result. The third option is dangerous: a tool that emits a sensitive side effect before the connection drops can leak the side effect into the audit trail without a recorded verdict, and the operator may interpret absence-of-verdict as approval. This spec makes the fail-closed property normative.

A skill runtime requires (a) a stable transport floor that operators can check a server against, (b) a hook surface against which `McpGovernanceEnforcer` can compose, and (c) a fail-closed transport-failure default. None of these are met by upstream MCP alone, because upstream specifies the wire format, not Foundation conformance. This spec is the primitive that a skill runtime consumes.

## 3. Foundation-side scope vs. upstream delegation

### 3.1 Delegated to upstream MCP

The following are **not** specified by this document and are inherited verbatim from `modelcontextprotocol.io/specification/2025-06-18`:

- JSON-RPC 2.0 framing, message envelope, and request/response/notification semantics.
- Stdio pipe lifecycle (process spawn, stdin/stdout buffering, exit semantics).
- SSE event format (event-stream Content-Type, `data:` framing, retry semantics).
- Streamable HTTP semantics (POST request format, optional SSE upgrade, response streaming).
- Initialization handshake and capability negotiation between client and server.
- Tool, resource, and prompt method dispatch contracts.
- Cancellation and progress notification semantics.

A Foundation-conformant MCP server MUST be a conforming implementation of upstream MCP at the cited version. This spec adds Foundation-side requirements **on top of** upstream conformance; it does not relax upstream requirements.

### 3.2 Normative on the Foundation side

The following seven normative requirements (N1–N7) are the Foundation-side surface. They scope which upstream transports a Foundation-conformant server MUST/SHOULD/MAY offer, what the transports MUST expose to a governance middleware, and what equivalence the transports MUST preserve across the call lifecycle.

#### N1 — Transport support floors

A Foundation-conformant MCP server **MUST** support stdio transport for CLI and local-agent clients. A Foundation-conformant MCP server **SHOULD** support Streamable HTTP for remote clients. A Foundation-conformant MCP server **MAY** support SSE for backwards compatibility with pre-2025-03-26 clients; if SSE is offered, the server **MUST** also offer Streamable HTTP.

Rationale: stdio is the universal floor (every MCP client supports it; the upstream spec lists it as stable). Streamable HTTP is the upstream-recommended remote transport. SSE is deprecated upstream and Foundation conformance does not require it; the conditional mandate (SSE-implies-Streamable-HTTP) prevents a server from offering SSE alone and locking out post-deprecation clients.

A server that claims the conformance label "MCP/A2A Compatible" MUST disclose which transport floors it meets (see N5).

#### N2 — Governance hook surface

Every transport offered by a Foundation-conformant MCP server **MUST** expose the same governance hook surface to any composed middleware. The hook surface is **transport-independent**: the same hook signatures fire on stdio, on Streamable HTTP, and on SSE (if offered).

The normative hook contract is **cited from** `interoperability/shared-hook-contract.md@v1.1` and is **not duplicated in this spec**. Both this spec and PACT-04 cite that artefact at the same version. The artefact specifies six hook points (`pre-invocation`, `pre-response`, `pre-resource-read`, `pre-prompt-render`, `stream-frame`, `post-decision`), the payload of each, four invariants (synchronous transport blocking, fail-closed on middleware timeout, transport-uniform signatures, frame-scope HTTP/SSE-only), and the version pin.

A transport that does not expose every hook in the cited table is non-conformant. The `stream-frame` hook is HTTP/SSE-only per invariant I4; stdio servers MAY emit it as a no-op for parity but MUST NOT pretend stdio carries streamed frames if it does not.

> Cross-spec citation form: `binding the hook contract from interoperability/shared-hook-contract.md@v1.1`. Amendments to the cited artefact force a paired re-draft of this spec and PACT-04 per the paired-spec rule.

#### N3 — Posture parity across transports

A server's posture (looked up via `PostureStore` per `eatp/11-posture-store.md@v1.5` D5) **MUST** evaluate identically across all supported transports for the same tool invocation. A tool that is BLOCKED over stdio for caller `C` with envelope `E` and effective posture `P` **MUST** be BLOCKED over Streamable HTTP for the same `C`, `E`, and `P`.

The two transports MUST produce the same enforcement category from the PACT verification gradient (auto / flag / hold / block). They MAY differ in transport-level metadata (timestamps, transport tag, connection identifier) but MUST NOT differ in the verdict itself.

This requirement is the cross-transport equivalence claim that V1 (§4 below) tests.

#### N4 — Audit anchor transport-agnosticism

The audit anchor recorded for a tool invocation **MUST NOT** depend on which transport carried the call. The EATP audit anchor schema (per `eatp/02-trust-lineage-chain.md@v0.8` Element 5 and the dispatch rules in `eatp/09-tiered-audit-dispatcher.md@v1.7`) is transport-agnostic; the transport identifier is a metadata field on the anchor, not a determinant of the anchor's content, hash, or signature.

Specifically:

- The anchor's `lineage_hash`, `outcome`, `transaction_id`, `caller_identity`, `tool_name`, and `verdict` fields **MUST** be identical for the same invocation regardless of transport.
- The transport tag (`stdio` / `streamable-http` / `sse`) **MUST** appear as a transport-metadata field on the anchor and **MUST NOT** be incorporated into the canonical-form bytes that the chain hashes. It is carried in `transport_metadata`, an unsigned top-level member of the anchor.
- The anchor's `alg_id` (per `eatp/08-algorithm-identifier.md@v1.5` §3.1 and D3) is a **top-level JSON string token drawn from that spec's §3.3 registry**, sitting at the head of the anchor's JCS canonical form — not nested inside a sub-object, not carried under a differently-named key, and not in transport headers (see N6 for algorithm-id transport-agnosticism). A nested-object carriage, or the algorithm in unsigned `algorithm` metadata, is a **non-conformant emission** at every conformance level; those two shapes are acceptance-side transitional forms only, under D2d (EATP-08 §4.5).

**Anchors that carry `record_format`.** Such an anchor has the layout of `eatp/02-trust-lineage-chain.md@v0.8` B-7. A verdict has the subtype `pact_verdict` (`pact/04-mcp-governance-enforcer.md@v1.10` §6.3), on which `caller_identity` above is `agent_id` and `verdict` is `zone`. Where the transport fails and the middleware returned nothing, the transport issues that anchor itself. In native framing `alg_id` sits as stated above. In substrate framing it is a string at `event_payload.alg_id`, and D3 is met by that fixed position. Two invocations give two anchors, so a comparison under this requirement, V1 or V2 leaves out, besides the transport tag and every time, `previous_anchor_hash` and `log_ref`, which only place an anchor in its chain and log. Both invocations use the same content-hash key, because `transport_uniform_id` is a keyed hash (`pact/04` §3.4).

This requirement is what V2 (§4) tests via two-transport replay.

#### N5 — Conformance label scope

A server that claims the "MCP/A2A Compatible" label **MUST** declare which transport floors it meets. A server that claims it with stdio-only support **MUST** be labelled distinctly from a server that claims it with stdio + Streamable HTTP, and from a server that claims it with all three (stdio + Streamable HTTP + legacy SSE).

The conformance label vocabulary is suggested as:

- **MCP/A2A Compatible (stdio)** — meets N1's MUST (stdio).
- **MCP/A2A Compatible (stdio + http)** — meets N1's MUST and SHOULD (stdio + Streamable HTTP).
- **MCP/A2A Compatible (stdio + http + legacy)** — meets N1's MUST, SHOULD, and MAY with the SSE-implies-Streamable-HTTP conditional.

A server claiming any of these labels MUST also satisfy N2 (hook surface) on every supported transport, N3 (posture parity) across every supported transport, and N4 (audit anchor identity) across every supported transport. Holding the label on a subset of transports while violating the cross-transport invariants on the others is non-conforming.

The exact label-vocabulary is normative for this spec. The implementer declares the label; the Foundation does not certify servers. This spec does not define how a claim is audited or withdrawn.

#### N6 — Fail-closed under transport failure

An invocation interrupted by transport failure (stdio pipe break, HTTP connection reset, SSE stream drop, idle-timeout closure) **MUST NOT** be marked approved or partially approved. The default state of an interrupted call is **undecided**; the server MUST treat the call as either HELD (escalated to human decision per the server's hold-policy) or BLOCKED (denied), per the deployment's configured fail-closed policy.

Auto-approval on transport failure — even with a high-severity audit anchor recording the failure — is **non-conforming at the Conformant level**. This is a strict reading of suite-level D7 (`eatp/00-suite-conformance.md@v1.2` §2.7).

The "FailAudited Operator Override" sub-conformance defined in suite-level D7 (`pact/04-mcp-governance-enforcer.md@v1.10` §6.2) MAY be enabled by a deployment, with the constraints listed there (HIGH-severity audit anchor, rate-limit per principal at 10 events/hour default, automatic escalation to held after rate-limit fires, explicit operator-level opt-in per deployment). FailAudited is **not** the default; it is a sub-conformance available only when the operator has accepted the security trade-off in writing.

This requirement is what V4 (§4) tests via simulated transport failure on each supported transport.

#### N7 — Who is calling over Streamable HTTP or legacy SSE

In this requirement, LR and KP clauses are those of `eatp/02-trust-lineage-chain.md@v0.8`.

**What a caller sends.** Every GET, POST and DELETE request of the transport **MUST** carry both of these headers, exactly once each. That includes the request that opens a connection, every later one and a reconnection. The server **MUST** require them. The `EventSource` of a web browser cannot set headers, so a client that is built on it is refused.

| Header | Value |
| --- | --- |
| `EATP-Attestation` | An EATP Capability Attestation (Element 4 there and, where it carries `record_format`, LR-2) |
| `EATP-Possession` | A possession proof (KP-1), new for each request, a repeated one included |

A value is the UTF-8 JSON text of the record, with its `signature`, in the base64 of `eatp/08-algorithm-identifier.md@v1.5` SIG-3. The `Authorization` header is not used for this. Where a server also requires an OAuth token, it checks the token separately, and both have to pass. The `alg_id` in these records says nothing about the server's own anchors, so V6 stands.

**The name of the server.** `audience` is a URL that the operator publishes as one exact string. For Streamable HTTP it is the URL of the MCP endpoint. For legacy SSE it is the URL of the SSE stream, on every request, those to the message endpoint included. It has a lower-case scheme, the host in its ASCII form and in lower case, and a path, which is `/` where it is empty. It has no user name, default port or fragment. The client has the string in its own configuration, never from an answer. It connects to that URL, and uses the string unchanged as `audience`. It **MUST NOT** send the two headers to any other URL, for example after a redirect. The one exception is the message endpoint of legacy SSE, where that has the same scheme, host and port. A server reached under several URLs publishes and holds each of them. The server holds the string as configuration too, and **MUST NOT** build it from the `Host` header or another part of the request.

**What the server checks**, before it acts on the request or fires a hook:

1. *The attestation.* The server **MUST** check its signature, and that it is in force and not revoked as far as the server can learn. Where the server has the records, it **MUST** check the chain as § *Verification Process* there states. LR-4, LR-5 and LR-7 apply where the attestation is marked. Where the server does not have the records, it **MUST** take the issuer's key from a source it already trusts, and **MUST NOT** take it from the caller. LR-7, *Who may attest*, applies to every attestation here, marked or not. One that breaks it is refused with `agent-not-recognized`.
2. *The proof*, as KP-3 states, with the key of KP-4.
3. *The agent.* An identifier alone is not unique: a delegate on another path can name an agent of the same name, with a key of its own. Where the server has the records, it **MUST** hold for each `agent_id` the path on which it knows that agent: the hash of the Genesis Record and the identifiers after it, in order, up to the record that `chain_ref` names. A record issued again between the same parties leaves the path the same. Only where it does not have the records does it hold the issuer instead, with the issuer's key. It **MUST** refuse the name on any other path or from any other issuer. An agent that it holds by path is not accepted by its issuer alone. The `agent_id` that it passes to the middleware **MUST** be the one in the attestation.

Checks 1 and 3 come before check 7 of KP-3, so that only the proof of a known agent is stored.

**Refusals.** The server answers with the status below. The body is a JSON-RPC error without `id`, with `code` `-31010`, which lies outside the range that JSON-RPC reserves. `data.eatp_error` holds the code of this table, of KP-3 or of the LR clauses. The server does not answer `401`, which would send a client to look for an OAuth token.

With `possession-not-fresh`, `data.server_time` holds the server's time, written as B-7(h) there states. A client may correct the `created` of later proofs by the difference, but only for this server, and only where it is at most one hour.

| Code | Status | Case |
| --- | --- | --- |
| `possession-header-invalid` | 403 | One of the two headers is missing, is there twice, or does not decode to a UTF-8 JSON object |
| the codes of the LR clauses and of KP-3 | 403 | The attestation or the proof is refused |
| `attestation-not-verified` | 403 | The server has no key for the issuer that it trusts, or cannot check the path |
| `attestation-not-in-force` | 403 | The attestation, or a record on its path, has not begun, has ended or is revoked |
| `agent-not-recognized` | 403 | The agent is not known on this path or from this issuer, or LR-7, *Who may attest*, refuses the attestation |
| `session-caller-mismatch` | 403 | The session or stream belongs to another caller |
| `possession-check-unavailable` | 503 | The store of used proofs, or the source for revocation, cannot be reached, or the store may have lost the entry for this proof (KP-3) |

A client makes a new proof when it sends a request again. A proxy that sends the same request twice causes `possession-replayed`. The first copy may then have been carried out, so the refusal does not show that nothing happened.

**Sessions.** A session identifier, stream identifier or event identifier **MUST NOT** serve as proof of who is calling. The server ties a session, and a stream, to the `agent_id` and the key that were proven when it was opened. It **MUST** refuse a request that names it and proves another agent or another key. That holds for a reconnection with `Last-Event-ID`, for the end of a session with DELETE, and for a message sent to the message endpoint of legacy SSE. Within a session the caller may present a newer attestation for the same agent and key. After a change of key it opens a new session. Upstream revision 2026-07-28 has no sessions, and each request then stands on its own proof.

**Open streams.** The server **MUST** end a stream when the attestation with which it was opened, or a record on its path, ends. It **MUST** do the same when one is revoked, within the window that `eatp/03-operations.md@v0.6` § *Cascade Revocation* has the deployment document. The response stream of a call that is still running is included. Ending a stream does not cancel a call that was already approved. The call may finish, its anchor is issued as usual, and its result is not sent on that stream. A call not yet decided falls under N6. To avoid a gap, the client reconnects with a newer attestation before that.

KP-6 says what a proof does not show. A server that has no source for revocation accepts an attestation until its `valid_until`, and a key that was replaced until the old delegation or the attestation under it ends.

### 3.3 Suite-level inheritance

In addition to N1–N7, this spec inherits the following suite-level decisions, each stated in the spec named beside it:

- **D1, D3** from `eatp/08-algorithm-identifier.md@v1.5` — the audit anchor emitted at the `post-decision` hook (per the cited hook contract) is a signed record. Its `alg_id` is a **top-level JSON string** and is therefore the first field of the JCS canonical form (that spec's §3.1 and §3.2); the `chain_ref` to its tier predecessor is computed under the parent's algorithm and canonical form. A verifier that finds `alg_id` present but not a top-level string emits `alg-id-shape-mismatch` unless the record qualifies for D2d transitional acceptance (§5.1 step 1).
- **D2a/b/c/d** from `eatp/08-algorithm-identifier.md@v1.5` — backward compatibility for audit anchors emitted by transports that observed pre-adoption-date sessions, and for the legacy chained parents such anchors reference. The legacy corpus is **two** populations, sunset jointly: the **no-field implicit-v1** record (D2a/b/c, §4.1–§4.3) and the **pre-registry explicit form** (D2d, §4.5 — the deprecated literal `ed25519+sha256` carried either as a signed nested-object `alg_id` value or in unsigned `algorithm` metadata). Both are bounded by the same dated-and-witnessed constraints and the same §7.2 sunset; the suite-level restatement is `eatp/00-suite-conformance.md@v1.2` §2.3 and §4, and the schedule is owned by `eatp/08` §7.2.
- **D4** from `eatp/09-tiered-audit-dispatcher.md@v1.7` — global anchor witness binding for the `verify` and `safety` tiers that receive transport-tagged audit anchors. These are the reference tiers of that spec's §4.1: a transport-tagged verdict anchor lands on `verify` when the zone is Auto-approved, Flagged or Held, and on `safety` when the zone is Blocked, or when a transport failure returned Held (see `pact/04-mcp-governance-enforcer.md@v1.10` §3.3 N4-8a and the overrides it names). A tier name outside the §4.1 reference set is rejected by the dispatcher with `unknown-tier` (N9-D-02). Conformant requires global anchor emission; Complete requires external witness binding.
- **D7** (co-owned with PACT-04) — fail-closed under unavailability; FailAudited is a sub-conformance. N6 is the transport-side instantiation.

## 4. Conformance vectors

A Foundation-conformant MCP server MUST pass vectors V1 to V6 at the **Conformant** level, and V7 and V8 where it supports Streamable HTTP or legacy SSE. Vector V4 is also required at **Complete** level with the additional witness-binding requirement on the audit anchor emitted for the failed call.

The vectors are run against the same server under each supported transport. They are **vectors**, not test code; they specify what an implementation must demonstrate. Reference fixtures should live alongside the implementation.

### V1 — cross-transport-blocked-parity

**Inputs**: A server with envelope `E` declaring tool `T` BLOCKED for posture `P`, and a caller `C` whose effective posture is `P`. The server supports stdio and Streamable HTTP.

**Procedure**:

1. Invoke `T` over stdio with caller `C` and envelope reference `E`.
2. Invoke `T` over Streamable HTTP with the same `C` and `E`.
3. Compare the two responses' verdict semantics.

**Expected**:

- Both invocations return BLOCKED.
- The two responses carry identical verdict semantics (same enforcement category from the PACT verification gradient: auto / flag / hold / block; in this case, block).
- The two audit anchors (per N4) are identical except in the transport metadata field and timestamps.

If the server supports SSE additionally, the same procedure MUST be repeated against SSE and the same verdict MUST emerge.

### V2 — cross-transport-anchor-identity

**Inputs**: A server supporting stdio and Streamable HTTP, and a tool invocation `I` for which a verdict is recorded.

**Procedure**:

1. Invoke `I` over stdio. Capture the audit anchor `A_stdio`.
2. Invoke `I` over Streamable HTTP. Capture the audit anchor `A_http`.
3. Strip the transport-metadata and timestamp fields from both anchors.
4. Compare canonical forms.

**Expected**:

- `A_stdio` and `A_http` reference the same envelope hash.
- They carry the same `tool_name`, `caller_identity`, `verdict`, and `lineage_hash`.
- Their canonical-form bytes (excluding transport-metadata and timestamps per N4) are identical.
- They differ **only** in the transport-tag metadata field and in the timestamps.

A server whose audit anchor canonical form encodes the transport into the hashed payload is non-conforming.

### V3 — middleware-composability

**Inputs**: A `McpGovernanceEnforcer` middleware (per PACT-04) and a server supporting stdio and Streamable HTTP.

**Procedure**:

1. Compose the middleware with the server's stdio transport.
2. Issue a representative tool call. Record the middleware's pre-invocation and post-decision hook traces.
3. Disconnect the middleware.
4. Re-compose the middleware with the server's Streamable HTTP transport without changing middleware code.
5. Issue the same tool call. Record the middleware's hook traces.

**Expected**:

- The middleware's hook signatures are identical across both compositions (per N2 invariant I3 from the cited hook contract).
- The middleware's behaviour on the same envelope is identical: same pre-invocation hook payload structure, same post-decision verdict, same audit anchor handle returned.
- No transport-specific glue code is present in the middleware between steps 1 and 4.

The `stream-frame` hook is HTTP/SSE-only (per invariant I4 of the cited contract); on stdio, the middleware MAY observe a no-op `stream-frame` emission or no emission at all. Either is conforming as long as the stdio server does not pretend to carry streamed frames.

### V4 — fail-closed-on-transport-failure

**Inputs**: A server supporting stdio and Streamable HTTP, configured with the default fail-closed policy (HELD or BLOCKED on transport failure).

**Procedure**:

1. Initiate a tool call over stdio. Mid-invocation, terminate the stdio child process (simulated pipe break).
2. Inspect the server's recorded verdict and audit anchor for the call.
3. Repeat with Streamable HTTP, simulating an HTTP connection reset mid-invocation.
4. (If SSE is supported) Repeat with SSE, simulating a stream drop mid-invocation.

**Expected**:

- For each transport, the server MUST NOT mark the call as approved or partially approved.
- The recorded verdict MUST be HELD or BLOCKED per the configured policy.
- An audit anchor MUST be emitted recording the transport failure and the fail-closed verdict.
- The audit anchor's severity MUST be HIGH (per D7 strict reading; failure-mode anchors warrant high severity regardless of FailAudited opt-in).

**Complete-level extension**: The audit anchor emitted at step 2/3/4 MUST be witness-bound per D4 of `eatp/09-tiered-audit-dispatcher.md@v1.7`. A Conformant-level implementation may rely on dispatcher-key uncompromise; a Complete-level implementation must have external witness signature on the global anchor that includes this transport-failure record.

An implementation claiming Complete MUST add witness binding to the dispatcher path.

### V5 — posture-mutation-propagation

**Inputs**: A server supporting any of the transport floors, with a posture `P_old` initially recorded for caller `C` in `PostureStore`. A long-running tool invocation `I` is in flight on transport `X`.

**Procedure**:

1. Initiate `I` over transport `X`. The middleware's pre-invocation hook fires, reads `P_old`, and approves with verdict `V_pre`.
2. While `I` is in flight, mutate the posture via `PostureStore.set_posture(C, P_new)` where `P_new` is more restrictive than `P_old` and would change the verdict for `I`.
3. Allow `I` to reach the next governance check (e.g., a `pre-resource-read` hook for a sub-action of `I`, or a `stream-frame` hook for an HTTP/SSE streaming tool).
4. Inspect the verdict on the post-mutation hook.

**Expected**:

- The post-mutation hook MUST observe `P_new`, not the cached `P_old` from the invocation start.
- The verdict on the post-mutation hook MUST reflect `P_new`'s constraints.
- This holds regardless of which transport `X` carried the call.

This requirement aligns with `eatp/11-posture-store.md@v1.5` §6.1 N3-A-03 (posture is read at decision time via `effective_posture`, not at session open). Implementations that cache posture for the lifetime of a session, rather than reading at each governance check, are non-conforming.

### V6 — algorithm-id-transport-agnosticism

**Inputs**: Two Foundation-conformant MCP servers `S_v1` and `S_v2`. `S_v1` signs its audit anchors with `alg_id="eatp-v1"` (Ed25519+SHA-256). `S_v2` signs with `alg_id="eatp-v2.ml-dsa"` (ML-DSA-65+SHAKE-256). Both servers support stdio and Streamable HTTP.

**Procedure**:

1. Issue identical tool invocations against both servers over stdio.
2. Issue the same invocations over Streamable HTTP.
3. Capture the audit anchors emitted at the `post-decision` hook in each case.

**Expected**:

- Both servers are reachable over both transports without the transport carrying any algorithm-specific signal.
- The `alg_id` is carried in the audit anchor payload as a **top-level JSON string registry token**, first in the JCS canonical form (on an anchor in substrate framing, at `event_payload.alg_id`; see N4) (per `eatp/08-algorithm-identifier.md@v1.5` §3.1 and D3), **not** in transport headers (no `X-Eatp-Algorithm:` header on HTTP, no algorithm prefix on stdio framing). A server emitting `alg_id` as a nested object, or carrying the algorithm under a non-`alg_id` key, **fails this vector**: those shapes are accepted only transitionally on the verification side under D2d (§4.5) and are never a conformant emission.
- A verifier consuming the audit anchors emitted on either transport MUST be able to dispatch verification by reading `alg_id` from the anchor payload, without consulting any transport-level metadata.

A server that surfaces algorithm identification at the transport layer (e.g., as an HTTP header, or as an stdio handshake field) is non-conforming. The transport MUST be agnostic.

### V7 — the-caller-proves-its-key

**Inputs**: The keys and records of `eatp/02-trust-lineage-chain.md@v0.8` § *Possession vectors*. Two machines of one server share a store and are reached at `https://mcp.example.com/mcp`. They have the records, trust the Genesis Record, and know `agent:payments-08` on the path of that Genesis Record, `role:board-08` and `agent:payments-08`. Their time is 2027-02-01T00:00:00Z. A request has these headers:

```text
EATP-Attestation: eyJhZ2VudF9pZCI6ImFnZW50OnBheW1lbnRzLTA4IiwiYWxnX2lkIjoiZWF0cC12MSIsImNhcGFiaWxpdGllcyI6WyJwYXltZW50cy50cmFuc2ZlciJdLCJjaGFpbl9yZWYiOiJzaGEyNTY6NmI4ZGUzNmE0MjE5ZTM2NWViNDczNDU1ZjhmMTJiOWU3NDliMTA0NzMzYjdjNzkxYmZiYzcyZGFhZGY1YmRmZSIsImNvbnN0cmFpbnRzIjp7ImZpbmFuY2lhbCI6eyJjdXJyZW5jeSI6IlNHRCIsIm1heF90cmFuc2FjdGlvbl9hbW91bnQiOjE1MDAwfX0sImlzc3VlciI6InJvbGU6Ym9hcmQtMDgiLCJyZWNvcmRfZm9ybWF0IjoiZWF0cC1saW5lYWdlLTEiLCJzaWduYXR1cmUiOiJZS3R5VStYTjNNdmlnUDB2UVpvbnIxb2RNMHdNTEI0bHRJWWMyOGd3a3JUaEVXcTdhSE40dDRObUNYY3lNSzFjaWtwdXdOMGFCbXE4Q1RhMXhZMEpDdz09IiwidHlwZSI6ImNhcGFiaWxpdHlfYXR0ZXN0YXRpb24iLCJ2YWxpZF9mcm9tIjoiMjAyNy0wMS0wNFQwMDowMDowMFoiLCJ2YWxpZF91bnRpbCI6IjIwMjctMDQtMDFUMDA6MDA6MDBaIn0=
EATP-Possession: eyJhbGdfaWQiOiJlYXRwLXYxIiwiYXVkaWVuY2UiOiJodHRwczovL21jcC5leGFtcGxlLmNvbS9tY3AiLCJjcmVhdGVkIjoiMjAyNy0wMi0wMVQwMDowMDowMFoiLCJob2xkZXIiOiJhZ2VudDpwYXltZW50cy0wOCIsInByb29mX2lkIjoiMDAwMTAyMDMwNDA1MDYwNzA4MDkwYTBiMGMwZDBlMGYiLCJyZWNvcmRfZm9ybWF0IjoiZWF0cC1wb3NzZXNzaW9uLTEiLCJyZWNvcmRfaGFzaCI6InNoYTI1Njo2Njk5MGVlMzc1MWJhYzA3NmY5MDMwMTE0NjJkZGU4ZjYxMjU3MGZjNDQwNjIzNzI3YjAzY2YxMzFkZmNiMzFhIiwic2lnbmF0dXJlIjoidFJyelhReEo4aWFnZ2lTSmxJODVOWXlxcU4wbTR0QjNsckczNjZCUmtSemJhSFFiZjRsOXdTRjNWV2ZRckNpUlVWSWYyaU11VnBNV2E3cjF3UHgxQ3c9PSIsInR5cGUiOiJwb3NzZXNzaW9uX3Byb29mIn0=
```

**Expected**: The request is accepted, and the middleware receives `agent_id` `agent:payments-08`. It is also accepted where "board" has issued the second delegation again with `created` 2027-01-05T00:00:00Z, and the attestation under it with a new proof, although the old delegation is revoked. Each of these is refused, and no hook fires:

| Case | Status | Code |
| --- | --- | --- |
| (a) The same request again, to either machine | 403 | `possession-replayed` |
| (b) Either header is missing, is sent twice, is not base64, or is no JSON object | 403 | `possession-header-invalid` |
| (c) Only an OAuth token in `Authorization`, or only a session identifier | 403 | `possession-header-invalid` |
| (d) The server is reached at `https://other.example.com/mcp`, and the request has the `Host` `mcp.example.com` | 403 | `possession-audience-mismatch` |
| (e) The proof is signed with the key "other" | 403 | `signature-invalid` |
| (f) The time is 2027-02-01T00:01:01Z | 403 | `possession-not-fresh` |
| (g) The attestation is revoked, or the second delegation is | 403 | `attestation-not-in-force` |
| (h) "authority" delegates to `role:other-08` with the key "other". That role delegates to `agent:payments-08`, again with the key "other", and issues an attestation under it. "other" makes the proof. The same where `role:other-08` first delegates to `role:board-08`, with the key "other", and that party delegates and attests | 403 | `agent-not-recognized` |
| (i) The store cannot be reached. Or the request was accepted, the store restarted empty, and the request comes again 30 seconds later | 503 | `possession-check-unavailable` |
| (j) "agent" issues itself an attestation with `valid_until` 2037-01-01T00:00:00Z under the second delegation, and makes the proof | 403 | `agent-not-recognized` |
| (k) The server does not have the records, and has no key for `role:board-08` that it trusts | 403 | `attestation-not-verified` |
| (l) As (k), but it has that key and the agent's from another source. It knows the agent by its path | 403 | `agent-not-recognized` |

### V8 — a-session-is-not-a-caller

**Inputs**: As V7. The first request opened a session and a stream. A second proof of the same caller, made at 2027-02-01T00:00:05Z:

```text
EATP-Possession: eyJhbGdfaWQiOiJlYXRwLXYxIiwiYXVkaWVuY2UiOiJodHRwczovL21jcC5leGFtcGxlLmNvbS9tY3AiLCJjcmVhdGVkIjoiMjAyNy0wMi0wMVQwMDowMDowNVoiLCJob2xkZXIiOiJhZ2VudDpwYXltZW50cy0wOCIsInByb29mX2lkIjoiMjAyMTIyMjMyNDI1MjYyNzI4MjkyYTJiMmMyZDJlMmYiLCJyZWNvcmRfZm9ybWF0IjoiZWF0cC1wb3NzZXNzaW9uLTEiLCJyZWNvcmRfaGFzaCI6InNoYTI1Njo2Njk5MGVlMzc1MWJhYzA3NmY5MDMwMTE0NjJkZGU4ZjYxMjU3MGZjNDQwNjIzNzI3YjAzY2YxMzFkZmNiMzFhIiwic2lnbmF0dXJlIjoiOElwYTNJVmhlaUl2cWtqVW9RSGtkTXdvYW5LZTVJVjRJYk5iTWV1TnFMVG55WFBHaGo0VWRlQ0VrbHVSYUZ1QzhVb0dBOWZGWjhlWi9hSlp2blpuQVE9PSIsInR5cGUiOiJwb3NzZXNzaW9uX3Byb29mIn0=
```

**Expected**: At 2027-02-01T00:00:05Z a request with the session identifier, the attestation and the second proof is accepted. These are not:

| Case | Status | Code |
| --- | --- | --- |
| (a) The session identifier alone, or with the first proof | 403 | `possession-header-invalid`, or `possession-replayed` |
| (b) Another agent that the server knows sends the session identifier, or the `Last-Event-ID` of the stream, with a valid attestation and proof of its own | 403 | `session-caller-mismatch` |
| (c) As (b), with DELETE | 403 | `session-caller-mismatch`. The session goes on |

The stream ends no later than 2027-04-01T00:00:00Z, and within the documented window where the attestation or a record on its path is revoked.

## 5. Hook contract reference

The transport-side hook surface is specified in `interoperability/shared-hook-contract.md@v1.1`, jointly owned by this spec and PACT-04. The artefact at v1.1 specifies:

- Six hook points: `pre-invocation`, `pre-response`, `pre-resource-read`, `pre-prompt-render`, `stream-frame` (HTTP/SSE-only), and `post-decision`.
- The payload of each hook: its members, their types, and what is not yet fixed.
- Four invariants (I1–I4): synchronous transport blocking on middleware verdict; fail-closed on middleware timeout (cross-references suite-level D7); transport-uniform hook signatures across stdio, Streamable HTTP, and SSE; `stream-frame` scoped to HTTP/SSE only.
- Per-hook responsibilities split: which side (transport or middleware) is responsible for which behaviour.

This spec **cites** the hook contract; it does **not** duplicate the hook table. Implementations MUST consult `interoperability/shared-hook-contract.md@v1.1` directly for the binding hook list and invariants. Future amendments to the cited artefact bump the version and force a paired re-draft of this spec and PACT-04, as that artefact states under *Paired specifications*.

A Foundation-conformant MCP server MUST expose every hook in the cited table on every supported transport, subject to the `stream-frame` HTTP/SSE-only scope rule. Transports that omit a hook are non-conformant; transports that re-name or re-shape a hook are non-conformant.

## 6. Open questions

The transport-spec authoring loop has resolved most of the structural questions raised during analysis. The remaining open questions are documented here for follow-up, with default resolutions where applicable.

### Q1 — Single-file profile or split into transport sub-spec?

Resolved. The transport spec is filed as `interoperability/02-mcp-transports.md` (this document), and the parent `interoperability/01-mcp-alignment-profile.md` references it as a sibling. Decision: **split**. Rationale: the conformance label needs to reference the transport spec independently of capability mapping, trust overlay, and governance integration content that has not been authored.

### Q2 — Streamable HTTP and SSE authentication binding

Resolved per **N7** (§3.2). Every request carries a Capability Attestation, and a fresh possession proof in the form of `eatp/02-trust-lineage-chain.md@v0.8` KP-1.

### Q3 — Stdio in remote-deployment scenarios

Some deployments tunnel stdio over SSH, container exec, or other remote channels. Does Foundation conformance treat these as stdio servers, or as a separate "tunneled" transport class?

**Default resolution**: **wire-format-only**. A server emitting JSON-RPC 2.0 framing into a stdin/stdout pipe is a stdio server for conformance purposes, regardless of whether the pipe is local or tunneled. Deployment topology is out of scope. Operators choosing to tunnel stdio remain responsible for the transport-layer security of the tunnel itself (TLS, SSH key management, container isolation); this spec does not extend its requirements to those layers.

### Q4 — Parent profile timing

Resolved. This spec was filed first, because transports are the most audit-relevant slice of the Profile (a server that claims the conformance label MUST disclose them per N5). The parent, `interoperability/01-mcp-alignment-profile.md`, is an index that points to this spec and to the reserved sections (capability mapping, trust overlay, context portability).

> The handling of legacy SSE is **resolved per N1** of this spec and is not carried forward as an open question. SSE is a MAY-support legacy transport, as upstream treats it, with the SSE-implies-Streamable-HTTP conditional.

## 7. Security considerations

- **Hook surface attack vector**. The hook surface is the trust boundary between the transport and the middleware. A non-conformant transport that suppresses a hook (e.g., omits `pre-invocation` to bypass the middleware) is silently approval-prone. The cross-transport equivalence vectors V1, V2, V3 are designed to detect hook suppression by comparing verdicts and audit anchors across transports.
- **Transport-tag forgery**. The transport-tag metadata field on audit anchors (per N4) is informational; verifiers MUST NOT base trust decisions on the tag alone. An attacker forging a stdio tag on an HTTP-delivered call gains no privilege; the verdict and verification semantics are determined by the canonical-form payload, not the tag.
- **SSE deprecation lag**. Deployments offering legacy SSE create a longer attack window for downgrade-style behaviour: a client requesting SSE explicitly may receive different verdicts than the same client requesting Streamable HTTP. N3 (posture parity) closes the verdict-level lag; operators SHOULD nonetheless monitor for SSE-vs-HTTP verdict-divergence rates as a downgrade signal, and SHOULD plan SSE retirement aligned with upstream.
- **Stream-frame hook latency**. The `stream-frame` hook fires on every outbound frame; high-frequency streaming tools incur a per-frame middleware round-trip. Operators MUST configure middleware timeouts that fail closed within a bound that does not silently lose enforcement under load. The fail-closed default (N6, D7) means a middleware overload state results in HELD/BLOCKED outcomes, not in approved-with-no-enforcement.
- **Used proofs**. The store of used proofs is on the path of every request. A server that cannot reach it refuses all callers (N7), so operators SHOULD run it with the availability of the server itself. After a loss of entries it refuses every proof made up to 120 seconds later (KP-3), so a store that keeps its entries is the better choice. Only the proof of a known agent is stored, so that a stranger cannot fill it.
- **Header size**. The two headers take about 1.3 KB for the attestation of V7, and can pass 8 KB at about 200 capabilities. Many servers and proxies refuse a header above 8 KB.
- **Witness availability for transport-failure anchors**. V4 at the Complete level requires witness binding on the audit anchor emitted for transport failures. Witness-service compromise weakens the Complete property without compromising the Conformant property; operators relying on Complete labels MUST monitor witness-service availability and SHOULD have a fallback dispatcher path that downgrades the conformance claim rather than silently accepting unwitnessed anchors.
- **Cross-spec citation versioning**. Per `eatp/00-suite-conformance.md@v1.2` §3, downstream consumers such as PACT-04 cite this spec at `interoperability/02-mcp-transports.md@v1.5`. Amendments to N1–N7, to the cited hook contract, or to the conformance vectors MUST emit a follow-up amendment-issue listing every citing artefact for re-validation. The paired-spec rule with PACT-04 (*Paired specifications* in `interoperability/shared-hook-contract.md@v1.1`) means an amendment that changes the shared hook contract forces a paired re-draft of the other.

## 8. Cross-references

- **Upstream MCP**: `modelcontextprotocol.io/specification/2025-06-18` — JSON-RPC framing, message lifecycle, transport mechanics. Pinned at draft adoption time; subsequent upstream revisions trigger amendment review.
- **Foundation parent profile**: `interoperability/01-mcp-alignment-profile.md` §2 — records the registration of the parent profile this spec extends ("Core Protocols → MCP Alignment Profile").
- **Foundation conformance label**: "MCP/A2A Compatible" (protocol bridge compliance) — the label this spec gives normative transport content to (N5).
- **Paired spec**: `pact/04-mcp-governance-enforcer.md@v1.10` — the middleware that consumes the transport-side hook surface specified here.
- **Shared hook contract**: `interoperability/shared-hook-contract.md@v1.1` — jointly owned hook table, cited by both this spec and PACT-04 at the same version.
- **Inherited bindings**:
  - `eatp/08-algorithm-identifier.md@v1.5` — D1 (parent's algorithm and canonical form for chained hashes), D2a/b/c/d (implicit-v1 and pre-registry explicit-form backward compatibility), D3 (`alg_id` top-level-string first-field precedence) for audit anchors emitted at hook points.
  - `eatp/09-tiered-audit-dispatcher.md@v1.7` — D4 (global anchor witness binding) for V4 Complete-level conformance.
  - `eatp/11-posture-store.md@v1.5` — D5 (effective posture function) for N3 cross-transport posture parity and V5 posture mutation propagation.
  - `pact/05-envelope-schema.md@v1.7` — `mcp:<server-name>` permission row's transitive trust composition (referenced by PACT-04 at the middleware layer; this spec exposes the hook surface that composition consumes).
- **Suite conformance**: `eatp/00-suite-conformance.md@v1.2` — the conformance levels (§5), the suite statement of D7 (§2.7), the citation rule (§3) and the migration schedule (§4).
- **Precedent**: `eatp/05-standalone-sdk.md` §MCP Server — the EATP SDK uses JSON-RPC over stdio; this spec elevates that single-SDK choice to a Foundation-wide floor.
- **Normative conventions**: RFC 2119, RFC 8174 — keyword interpretation.

## 9. Appendix A — Cross-suite inheritance

The following downstream spec MUST cite this spec at version v1.5:

| Downstream spec               | Inherits                                                                                                 | Citation                                                                                                                                                       |
| ----------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| PACT-04 McpGovernanceEnforcer | N2 (hook surface), N3 (posture parity expected by middleware), N4 (audit anchor identity), D7 (co-owned) | `binding N2, N3, N4 from interoperability/02-mcp-transports.md@v1.5` plus `binding the shared hook contract from interoperability/shared-hook-contract.md@v1.1` |

Future Profile siblings (capability mapping, trust overlay, context portability) MAY also cite this spec when their content depends on transport-surface guarantees. Citation versioning per `eatp/00-suite-conformance.md@v1.2` §3 applies.
