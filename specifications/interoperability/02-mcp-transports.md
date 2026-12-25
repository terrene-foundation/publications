# MCP-02: MCP Transport Surface (Foundation MCP Alignment Profile, Transports Section)

**Status**: Published; v1.6 amendment (supersedes v1.5)
**Version**: 1.6
**Date**: 2026-12-25
**Supersedes**: v1.5 (2026-12-25), v1.4 (2026-12-25), v1.3 (2026-12-23), v1.2 (2026-08-25), v1.1 (2026-08-25), v1.0 (2026-04-26)
**License**: CC BY 4.0
**Editor**: Terrene Foundation Standards Working Group

---

## 0. Conventions

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** in this document are to be interpreted as described in RFC 2119 and RFC 8174.

Conformance levels referenced by this spec follow `eatp/07-conformance.md@v0.11` and the suite-level conformance taxonomy defined in `eatp/00-suite-conformance.md@v1.2` §5: **Compatible-Legacy**, **Conformant**, **Complete**.

This spec is the **transport-surface section** of the Foundation MCP Alignment Profile registered among the Foundation's standards categories ("Core Protocols → MCP Alignment Profile"; see `interoperability/01-mcp-alignment-profile.md` §2). It does not re-specify the upstream Model Context Protocol wire format; it specifies which upstream transports a Foundation-conformant MCP server MUST/SHOULD/MAY support, and the Foundation-side governance hook surface those transports MUST expose. Upstream MCP is cited at the revision `modelcontextprotocol.io/specification/2026-07-28`. §3.1 says what holds for a server on an older revision.

This spec is **paired** with PACT-04 (`pact/04-mcp-governance-enforcer.md@v1.12`) under the paired-spec rule (*Paired specifications* in `interoperability/shared-hook-contract.md@v1.2`). The two specs share a single hook contract artefact (`interoperability/shared-hook-contract.md@v1.2`); both cite that artefact at the same version, and an amendment that changes the contract forces a paired re-draft. This spec inherits D7 (fail-closed under unavailability; FailAudited sub-conformance) co-owned with PACT-04, plus D1, D2a/b/c/d, D3 from `eatp/08-algorithm-identifier.md@v1.5` (algorithm identifier carriage in audit anchors emitted at hook fire-points, and the legacy-corpus acceptance discipline for chained parents) and D4 from `eatp/09-tiered-audit-dispatcher.md@v1.7` (witness binding for global anchors that include transport-tagged audit anchors). Citations are version-pinned per `eatp/00-suite-conformance.md@v1.2` §3.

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

### 0.1.5 Amendment summary (v1.6)

A MINOR amendment over v1.5. MCP is now cited at revision 2026-07-28, which its authors mark as current. That revision has no handshake, no sessions, no stream opened by GET and no resumed streams. Older revisions stay in use, and §3.1 says what differs for them.

| Change | Gap in v1.5 | Resolution in v1.6 |
| --- | --- | --- |
| **E11** (the MCP revision) | The text cited 2025-06-18 as the latest revision, which it was not, and said that it defines three transports. It defines two. | §2 and §3.1 cite 2026-07-28. One set of rules holds for every revision, and a table names the differences. The label states the revisions served (N5). |
| **E12** (a closed stream) | N6 counted every dropped connection as a transport failure. Under 2026-07-28 a client cancels a request by closing its stream. Under older revisions a dropped connection does not cancel. | N6 says when a call counts as interrupted, and that it is not run later for the interrupted request. |
| **E13** (who is calling) | N7 spoke of GET, DELETE and sessions, sent every refusal without the request's `id`, which MCP requires, and did not say how `agent_id` is known over stdio. | N7 covers every request that the revision has. A refusal carries the `id`. One rule covers every name that a server gives out: a held call, a task, a session, a stream. |
| **E14** (what the caller receives) | No text said in which message a `Held` or `Blocked` verdict reaches the caller, how answers that a server asks from the client reach the middleware, or that a cached result escapes it. | New **N8**. |
| **E15** (frames) | The hook for messages before a result was limited to HTTP. MCP sends the same messages over stdio, and nothing checked them there. | Version 1.2 of the hook contract fires it on every transport (N2, §5). |
| **E17** (a server without stdio) | N1 required stdio of a server that no client can start. | A server supports stdio, Streamable HTTP or both, as its clients need. The label says which (N1, N5). |
| **E18** (a held result on an older revision) | Nothing said how the caller obtains the result after an approval. | It asks again with the same request and the handle (N8). New vector V12. |
| **E19** (what is not sent) | Nothing said what follows for the call when one of its messages, or its result, is refused. | N8 states both. |
| **E20** (refused callers) | A caller refused under N7 reaches no hook, so nothing recorded the refusal. | New **N9**: one record for each window, with counts and without names. New vector V13. |
| **E21** (a held call whose basis has gone) | A tool could still run after its task was cancelled or its caller's attestation was revoked, and a kept result was given after the posture had fallen. | N6 and N8 forbid each. V9 has a case for each. |
| **E22** (what N7 and N8 left unsaid) | Who may start a process on stdio, which rule covers a call that is approved but not started, and answers that a user gives on a web page. | N7 and N8 say so. |
| **E16** (vectors) | V4 had the server killed and then asked it for its record, and it ran the steps of a cancelled call as a failure. V7 and V8 showed no request of the current revision. | V4 to V7 are corrected. V8 applies to servers that keep sessions. New vectors V9 to V11. No value printed before changes. |

**What an existing deployment must do.** A server on an older revision changes the following, and may stay on that revision. It states its revisions in the label. It sends the `id` of the request with each refusal, `-31011` for a `Blocked` verdict in place of `-32000`, and what N8 says for a `Held` one. It shows the middleware the client's answers, and messages sent before a result over stdio. It accepts a handle as N8 states. Verifiers learn the profile of N9 first; then every server on HTTP issues that record. A server that adopts 2026-07-28 also follows N6, N7 and N8 for that revision. A client treats `-31010` to `-31012` as answers of a working server, and not as a sign of an older revision.

**Amendment-issue** (per `eatp/00-suite-conformance.md` §3.2). Citing specs requiring re-validation: `eatp/00-suite-conformance.md`, `eatp/02-trust-lineage-chain.md`, `eatp/08-algorithm-identifier.md`, `pact/02-operating-envelope.md`, `pact/04-mcp-governance-enforcer.md`, `pact/05-envelope-schema.md` and `interoperability/01-mcp-alignment-profile.md`. The hook contract changes, so `pact/04` is amended with this document (v1.11). **D7** is unchanged.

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

_`pact/04-mcp-governance-enforcer.md` re-pinned `@v1.10` → `@v1.11` and `interoperability/shared-hook-contract.md` `@v1.1` → `@v1.2` on 2026-12-25. **Reviewed against** those versions, which are amended together with this one. **Basis:** the paired specification and the shared contract, both **affected in substance**: `stream-frame` fires on every transport, `pre-invocation` sees the client's answers, and a `Blocked` verdict has the code `-31011` (N2, N8). The zones, the tiers of N4-8a and D7 are unchanged._

_`eatp/02-trust-lineage-chain.md` re-pinned `@v0.8` → `@v0.9` on 2026-12-25. **Reviewed against** v0.9, which lists the profile of `caller_refusals` and the new versions of `eatp/06`, `pact/04` and `interoperability/02` in the table after B-0 and under *Profiles*. **Basis:** N9 is **affected in substance**: its profile is accepted only by a verifier that knows this version. LR-7, KP-1 to KP-6 and the layout that N4 follows are unchanged._

_`pact/04-mcp-governance-enforcer.md` re-pinned `@v1.11` → `@v1.12` on 2026-12-25. **Reviewed against** v1.12, which lets a deployment limit the open holds of each agent (N4-44, `hold_limit_reached`) and recommends that the person who decides is told when another call of the same agent is equal (§10.3). **Basis:** the paired specification. A refusal for the limit reaches the caller as any `Blocked` call does (N8), without the limit, and gives no handle. A call without a handle stays a new call. A hold that the transport records itself is not refused for the limit. N4, N6 and N7 are unchanged._

## 1. Scope

The registration of the Foundation MCP Alignment Profile (`interoperability/01-mcp-alignment-profile.md` §2) declares four Profile sections: capability mapping, EATP trust overlay for MCP, context portability via MCP, and governance integration. The Profile presupposes that MCP servers exist and speak MCP; it does not specify which transports a Foundation-conformant server must speak, and before this spec no published normative MCP content existed under `interoperability/`. This spec is the **first** normative section of the Profile, scoped strictly to transports.

This specification fills the transport gap. It defines:

1. The set of upstream MCP transports a Foundation-conformant MCP server MUST support, SHOULD support, and MAY support, and the conditions under which legacy SSE is permitted.
2. The transport-side hook surface that any governance middleware (notably PACT-04 `McpGovernanceEnforcer`) MUST be able to compose with, by reference to `interoperability/shared-hook-contract.md@v1.2`.
3. The cross-transport equivalence requirements: posture, audit anchor identity, and verdict semantics MUST NOT depend on which transport carried a tool call.
4. The fail-closed default for transport-failure scenarios (stdio pipe break, HTTP connection reset, SSE stream drop), inherited from suite-level D7 and made specific to the transport boundary.
5. The conformance label scoping rule: a server that claims the "MCP/A2A Compatible" label, whose subject is protocol bridge compliance, MUST disclose which transport floors it meets.
6. Thirteen conformance vectors (V1–V13) covering cross-transport blocked-action parity, audit anchor identity, middleware composability, fail-closed under transport failure, posture mutation propagation, algorithm-id transport-agnostic carriage, the caller's proof, what the caller receives, and the record of refused callers.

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

- Re-specification of upstream MCP wire formats (JSON-RPC 2.0 framing, message envelope, request/response/notification semantics, version selection, capabilities, tool/resource/prompt method dispatch). All such mechanics remain delegated to upstream (§3.1).
- A Foundation-specific transport that competes with upstream MCP. This spec selects from the upstream-defined transports; it does not invent new ones.
- Transport-layer encryption details. TLS for HTTP-based transports is delegated to operator policy and IETF; stdio inherits OS-level isolation.
- Authentication tokens carried by the transport. The transport carries the EATP Capability Attestation (N7); the transport does not mint it. Attestation format is delegated to `eatp/02-trust-lineage-chain.md@v0.9` (Element 4, Capability Attestation).
- The governance middleware itself. Hook semantics, decision evaluation, envelope lookup, audit emission, and verdict dispatch are owned by PACT-04. This spec specifies only the transport-side handshake against which the middleware composes.
- Deployment topology. A stdio server tunneled over SSH is a stdio server for conformance purposes; the deployment is invisible to the wire format.

## 2. Motivation

Three independent failure modes motivate this specification.

**First, the upstream transport landscape is shifting and Foundation conformance is undefined against it.** MCP revision 2026-07-28 defines two standard transports: stdio, and Streamable HTTP for remote servers. A third, HTTP+SSE of revision 2024-11-05, called legacy SSE here, has been deprecated since 2025-03-26, and a later revision may remove it. Before this spec, the Foundation had not pronounced on which of these a server claiming the "MCP/A2A Compatible" label MUST support. A server that supports only legacy SSE and a server that supports only Streamable HTTP are both nominally MCP-speaking but interoperate with disjoint client populations; the conformance label gives operators no signal.

**Second, the transport surface is the only place the governance hooks can attach.** PACT-04 specifies the `McpGovernanceEnforcer` middleware that intercepts tool calls, looks up the calling skill's `TaskEnvelope` (per PACT-05), evaluates against effective posture (per EATP-11), and emits a verdict via the verification gradient. The middleware is meaningless without hook points; the hook points are necessarily transport-side events (a tool call cannot be intercepted before the transport delivers it, and a streamed frame cannot be enforced without a per-frame hook). Without a normative transport-hook contract, every implementation invents its own, and the cross-implementation invariant "same envelope, same verdict, regardless of transport" cannot be tested.

**Third, transport failure is silently approval-prone.** A naïve transport implementation that loses a stdio pipe mid-invocation or sees an HTTP connection reset has three options: report failure, discard the call, or mark the call as completed-with-partial-result. The third option is dangerous: a tool that emits a sensitive side effect before the connection drops can leak the side effect into the audit trail without a recorded verdict, and the operator may interpret absence-of-verdict as approval. This spec makes the fail-closed property normative.

A skill runtime requires (a) a stable transport floor that operators can check a server against, (b) a hook surface against which `McpGovernanceEnforcer` can compose, and (c) a fail-closed transport-failure default. None of these are met by upstream MCP alone, because upstream specifies the wire format, not Foundation conformance. This spec is the primitive that a skill runtime consumes.

## 3. Foundation-side scope vs. upstream delegation

### 3.1 Delegated to upstream MCP

The following are **not** specified by this document and are inherited from the MCP revision that a request uses. Where this text cites MCP without a revision, it means `modelcontextprotocol.io/specification/2026-07-28`.

- JSON-RPC 2.0 framing, message envelope, and request/response/notification semantics.
- The stdio and Streamable HTTP bindings, the request metadata in `_meta` and its HTTP headers, and the event format of a response stream.
- Protocol version selection, discovery and capabilities.
- Tool, resource, and prompt method dispatch contracts, and requests that a server answers by asking for more input (multi round-trip requests).
- Cancellation, progress notification and subscription semantics.

A Foundation-conformant MCP server MUST be a conforming implementation of each MCP revision that it serves. It SHOULD serve 2026-07-28, and MAY serve older ones beside it or instead. This spec adds Foundation-side requirements **on top of** upstream conformance; it does not relax upstream requirements.

**On an older revision.** The requirements below hold on every revision. In this document an older revision is 2025-03-26, 2025-06-18 or 2025-11-25, and 2024-11-05 over stdio or legacy SSE. The table names what differs:

| Subject | 2026-07-28 | Older revisions |
| --- | --- | --- |
| The requests that N7 covers | Every POST, `server/discover` included | Every POST, GET and DELETE, `initialize` included |
| Names that a server gives out (N7) | `requestState`, task identifiers | Session, stream and event identifiers, task identifiers |
| The client closes the response stream (N6) | The request is cancelled | Not a cancellation. The client may resume the stream where the server allows it |
| A `Held` verdict (N8) | An interim result with `requestState` | An error with `-31012` and a handle |
| Asking about a held call (N8) | The same request with `requestState` | The same request with the handle in `_meta` |
| Several calls in one POST | MCP does not have it | Only on 2025-03-26. One proof covers the POST, and `pre-invocation` fires for each call |
| The client's answers during a call (N8) | In a new request | In a response, while the call is open |
| Keeping a result (N8) | `cacheScope` and `ttlMs` | MCP has no such members |

A server that serves both kinds follows the column of the revision that the request uses.

### 3.2 Normative on the Foundation side

The following nine normative requirements (N1–N9) are the Foundation-side surface. They scope which upstream transports a Foundation-conformant server MUST/SHOULD/MAY offer, what the transports MUST expose to a governance middleware, and what equivalence the transports MUST preserve across the call lifecycle.

#### N1 — Transport support floors

A Foundation-conformant MCP server **MUST** support stdio, Streamable HTTP or both: stdio where a client starts it as a local process, Streamable HTTP where it is reached over a network. A Foundation-conformant MCP server **MAY** support SSE for backwards compatibility with pre-2025-03-26 clients; if SSE is offered, the server **MUST** also offer Streamable HTTP.

Rationale: a client can start a server on stdio without a network. A remote client cannot start the server, and stdio proves no caller (N7), so stdio on a remote server would only add a weaker way in. Streamable HTTP is the upstream transport for remote servers. Legacy SSE is deprecated upstream and Foundation conformance does not require it; the conditional mandate (SSE-implies-Streamable-HTTP) prevents a server from offering SSE alone and locking out current clients.

A server that claims the conformance label "MCP/A2A Compatible" MUST disclose which transport floors it meets (see N5).

#### N2 — Governance hook surface

Every transport offered by a Foundation-conformant MCP server **MUST** expose the same governance hook surface to any composed middleware. The hook surface is **transport-independent**: the same hook signatures fire on stdio, on Streamable HTTP, and on SSE (if offered).

The normative hook contract is **cited from** `interoperability/shared-hook-contract.md@v1.2` and is **not duplicated in this spec**. Both this spec and PACT-04 cite that artefact at the same version. The artefact specifies six hook points (`pre-invocation`, `pre-response`, `pre-resource-read`, `pre-prompt-render`, `stream-frame`, `post-decision`), the payload of each, four invariants (synchronous transport blocking, fail-closed on middleware timeout, transport-uniform signatures, frame scope), and the version pin.

A transport that does not expose every hook in the cited table is non-conformant. The `stream-frame` hook fires for every message that a server sends for a request before its result, on stdio as on HTTP (invariant I4). A server that sends no such message fires none.

> Cross-spec citation form: `binding the hook contract from interoperability/shared-hook-contract.md@v1.2`. Amendments to the cited artefact force a paired re-draft of this spec and PACT-04 per the paired-spec rule.

#### N3 — Posture parity across transports

A server's posture (looked up via `PostureStore` per `eatp/11-posture-store.md@v1.5` D5) **MUST** evaluate identically across all supported transports for the same tool invocation. A tool that is BLOCKED over stdio for caller `C` with envelope `E` and effective posture `P` **MUST** be BLOCKED over Streamable HTTP for the same `C`, `E`, and `P`.

The two transports MUST produce the same enforcement category from the PACT verification gradient (auto / flag / hold / block). They MAY differ in transport-level metadata (timestamps, transport tag, connection identifier) but MUST NOT differ in the verdict itself.

This requirement is the cross-transport equivalence claim that V1 (§4 below) tests.

#### N4 — Audit anchor transport-agnosticism

The audit anchor recorded for a tool invocation **MUST NOT** depend on which transport carried the call. The EATP audit anchor schema (per `eatp/02-trust-lineage-chain.md@v0.9` Element 5 and the dispatch rules in `eatp/09-tiered-audit-dispatcher.md@v1.7`) is transport-agnostic; the transport identifier is a metadata field on the anchor, not a determinant of the anchor's content, hash, or signature.

Specifically:

- The anchor's `lineage_hash`, `outcome`, `transaction_id`, `caller_identity`, `tool_name`, and `verdict` fields **MUST** be identical for the same invocation regardless of transport.
- The transport tag (`stdio` / `streamable-http` / `sse`) **MUST** appear as a transport-metadata field on the anchor and **MUST NOT** be incorporated into the canonical-form bytes that the chain hashes. It is carried in `transport_metadata`, an unsigned top-level member of the anchor.
- The anchor's `alg_id` (per `eatp/08-algorithm-identifier.md@v1.5` §3.1 and D3) is a **top-level JSON string token drawn from that spec's §3.3 registry**, sitting at the head of the anchor's JCS canonical form — not nested inside a sub-object, not carried under a differently-named key, and not in transport headers (see N6 for algorithm-id transport-agnosticism). A nested-object carriage, or the algorithm in unsigned `algorithm` metadata, is a **non-conformant emission** at every conformance level; those two shapes are acceptance-side transitional forms only, under D2d (EATP-08 §4.5).

**Anchors that carry `record_format`.** Such an anchor has the layout of `eatp/02-trust-lineage-chain.md@v0.9` B-7. A verdict has the subtype `pact_verdict` (`pact/04-mcp-governance-enforcer.md@v1.12` §6.3), on which `caller_identity` above is `agent_id` and `verdict` is `zone`. Where the transport fails and the middleware returned nothing, the transport issues that anchor itself. In native framing `alg_id` sits as stated above. In substrate framing it is a string at `event_payload.alg_id`, and D3 is met by that fixed position. Two invocations give two anchors, so a comparison under this requirement, V1 or V2 leaves out, besides the transport tag and every time, `previous_anchor_hash` and `log_ref`, which only place an anchor in its chain and log. Both invocations use the same content-hash key, because `transport_uniform_id` is a keyed hash (`pact/04` §3.4).

This requirement is what V2 (§4) tests via two-transport replay.

#### N5 — Conformance label scope

A server that claims the "MCP/A2A Compatible" label **MUST** declare which transport floors it meets. The label **MUST** name every transport that the server supports, and no other.

The conformance label vocabulary is suggested as:

- **MCP/A2A Compatible (stdio)** — for a server that clients start as a local process.
- **MCP/A2A Compatible (stdio + http)** — for a server used in both ways.
- **MCP/A2A Compatible (http)** — for a server that is only reached over a network. No client can use it over stdio.
- **MCP/A2A Compatible (http + legacy)** — as the line above, with legacy SSE beside Streamable HTTP.
- **MCP/A2A Compatible (stdio + http + legacy)** — for a server used in both ways, with legacy SSE as well.

The label MUST also state the MCP revisions that the server serves, for example **MCP/A2A Compatible (stdio + http), MCP 2026-07-28 and 2025-11-25**. On 2026-07-28 these are the `supportedVersions` that `server/discover` returns.

A server claiming any of these labels MUST also satisfy N2 (hook surface) on every supported transport, N3 (posture parity) across every supported transport, and N4 (audit anchor identity) across every supported transport. Holding the label on a subset of transports while violating the cross-transport invariants on the others is non-conforming.

The exact label-vocabulary is normative for this spec. The implementer declares the label; the Foundation does not certify servers. This spec does not define how a claim is audited or withdrawn.

#### N6 — Fail-closed under transport failure

An invocation interrupted by transport failure (stdio pipe break, HTTP connection reset, SSE stream drop, idle-timeout closure) **MUST NOT** be marked approved or partially approved. The default state of an interrupted call is **undecided**; the server MUST treat the call as either HELD (escalated to human decision per the server's hold-policy) or BLOCKED (denied), per the deployment's configured fail-closed policy.

**When a call counts as interrupted.** On revision 2026-07-28 the client cancels a request by closing its response stream, or over stdio by `notifications/cancelled`. The server cannot tell a closed stream from a lost one, so both count. On an older revision a lost connection does not cancel. The call is interrupted when the client cancels it, or when the connection is lost and the client cannot resume the stream.

**What follows.** Once the server knows of the interruption, it MUST NOT start the tool for that request, not even where the middleware has approved the call. The verdict anchor of an approved call then stands, and its result record has `tool_error` (`pact/04` N4-11). A hold whose handle the server could not send ends as `withdrawn` (`pact/04` N4-13a). A tool that has started may finish or stop, and its result record is issued as usual. `tasks/cancel` also cancels. An open hold behind that task ends as `withdrawn`, and the tool is not started. Closing a request that only asks about a held call cancels that question, and not the hold. A server that cannot keep a hold after its process ends closes it as `withdrawn` before it exits. After an interruption the client sends a new request, which is a new call with a verdict of its own. The first call may have been carried out, so a client SHOULD NOT send again a call that changes something without finding that out.

Auto-approval on transport failure — even with a high-severity audit anchor recording the failure — is **non-conforming at the Conformant level**. This is a strict reading of suite-level D7 (`eatp/00-suite-conformance.md@v1.2` §2.7).

The "FailAudited Operator Override" sub-conformance defined in suite-level D7 (`pact/04-mcp-governance-enforcer.md@v1.12` §6.2) MAY be enabled by a deployment, with the constraints listed there (HIGH-severity audit anchor, rate-limit per principal at 10 events/hour default, automatic escalation to held after rate-limit fires, explicit operator-level opt-in per deployment). FailAudited is **not** the default; it is a sub-conformance available only when the operator has accepted the security trade-off in writing.

This requirement is what V4 (§4) tests via simulated transport failure on each supported transport.

#### N7 — Who is calling

In this requirement, LR and KP clauses are those of `eatp/02-trust-lineage-chain.md@v0.9`.

**Over stdio** no request proves who is calling. The transport takes `agent_id` from the configuration with which the process was started. It **MUST NOT** take it from `clientInfo`, which nobody verifies, or from an earlier request. That name is configured and not proven. The operator **MUST** let only the agent's own program start the process with that configuration. Where several agents can start it, its records do not show which of them called. One process therefore serves one agent, and a client that acts for several agents starts one process for each. The rest of N7, except *Names that the server gives out*, is about HTTP.

**What a caller sends.** Every HTTP request of the transport **MUST** carry both of these headers, exactly once each. On revision 2026-07-28 that is every POST, a retry and `subscriptions/listen` included. On an older revision it is also every GET and DELETE. The server **MUST** require them. The `EventSource` of a web browser cannot set headers, so a client that is built on it is refused.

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

**Refusals.** The server answers with the status below. The body is a JSON-RPC error with `code` `-31010`, which lies outside the range that JSON-RPC reserves. It carries the `id` of the request, and has none only where the request has none or where its `id` cannot be read. `data.eatp_error` holds the code of this table, of KP-3 or of the LR clauses. For these refusals the server does not answer `401`, which would send a client to look for an OAuth token. Where a required OAuth token is missing or invalid, `401` is the answer that MCP asks for.

A request can also fail a check of MCP itself, such as its `Origin`, its headers or its protocol version. The server may then give either answer, and no hook fires. A client that supports several revisions **MUST NOT** take `-31010`, `-31011` or `-31012` as a sign that the server speaks only an older one.

With `possession-not-fresh`, `data.server_time` holds the server's time, written as B-7(h) there states. A client may correct the `created` of later proofs by the difference, but only for this server, and only where it is at most one hour.

| Code | Status | Case |
| --- | --- | --- |
| `possession-header-invalid` | 403 | One of the two headers is missing, is there twice, or does not decode to a UTF-8 JSON object |
| the codes of the LR clauses and of KP-3 | 403 | The attestation or the proof is refused |
| `attestation-not-verified` | 403 | The server has no key for the issuer that it trusts, or cannot check the path |
| `attestation-not-in-force` | 403 | The attestation, or a record on its path, has not begun, has ended or is revoked |
| `agent-not-recognized` | 403 | The agent is not known on this path or from this issuer, or LR-7, *Who may attest*, refuses the attestation |
| `session-caller-mismatch` | 403 | The state, task, session or stream belongs to another caller |
| `possession-check-unavailable` | 503 | The store of used proofs, or the source for revocation, cannot be reached, or the store may have lost the entry for this proof (KP-3) |

A client makes a new proof when it sends a request again. A proxy that sends the same request twice causes `possession-replayed`. The first copy may then have been carried out, so the refusal does not show that nothing happened.

**Names that the server gives out.** A name is not a proof. That holds for `requestState`, a task identifier and any other name for state that the server keeps for one caller, and on older revisions for a session, stream or event identifier. The server ties each to the agent that was proven when it gave the name out, as check 3 knows that agent. It **MUST** refuse a request that names it and proves another agent, with `session-caller-mismatch`. The caller may present a newer attestation, or prove a new key, for the same agent. On an older revision the rule covers a reconnection with `Last-Event-ID`, the end of a session with DELETE, and a message sent to the message endpoint of legacy SSE.

**Open streams.** The server **MUST** end a stream when the attestation with which it was opened, or a record on its path, ends. It **MUST** do the same when one is revoked, within the window that `eatp/03-operations.md@v0.6` § *Cascade Revocation* has the deployment document. That covers a `subscriptions/listen` stream, the response stream of a call that is still running and, on an older revision, a stream opened by GET. Where the stream answers a request, the server ends it with the error `-31010` and `attestation-not-in-force`, so that the client does not take it for a lost connection. Ending a stream does not cancel a call whose tool has started. The call may finish, its anchor is issued as usual, and its result is not sent on that stream. A call whose tool has not started falls under N6. To avoid a gap, the client opens a new stream with a newer attestation before that.

KP-6 says what a proof does not show. A server that has no source for revocation accepts an attestation until its `valid_until`, and a key that was replaced until the old delegation or the attestation under it ends.

#### N8 — What the caller receives

**A verdict.** The transport sends it in the answer to the request that it is about. Over HTTP the status is `200`, because the request itself was sound. The codes lie outside the range that JSON-RPC reserves. MCP forbids new codes from `-32000` to `-32019`, and gives those in use no meaning, except `-32002`.

| Zone | What the caller receives |
| --- | --- |
| `AutoApproved`, `Flagged` | The result |
| `Blocked` | A JSON-RPC error with `code` `-31011` and `data.eatp_error` `governance_blocked` |
| `Held`, on revision 2026-07-28 | A result with `resultType` `"input_required"`, with `requestState` and without `inputRequests` |
| `Held`, on an older revision | A JSON-RPC error with `code` `-31012`, `data.eatp_error` `governance_held` and `data.pending_action_handle`, a string |
| Any, where the tool has run and `pre-response` does not release its result | A JSON-RPC error with `code` `-31011` and `data.eatp_error` `result_withheld`. The caller learns from it that the call may have had effects |

The table is for Strict mode. In Shadow mode every zone is forwarded (`pact/04` §3.3). The answer **MUST NOT** state the limit that was breached. The verdict anchor records it.

**A held call on revision 2026-07-28.** `requestState` carries the `pending_action_handle` of the decision. The server **MUST** protect its integrity, and **MUST** tie it to the agent and to the method, the name and the arguments of the request. It keeps the state until 24 hours after the hold has ended.

A request that carries such a state is a question about the held call, and not a new call. The transport checks the caller (N7) and the state, and does not fire `pre-invocation`. It answers:

- while the hold is open, as before. It SHOULD wait first, for example 20 seconds, so that the client does not ask without pause;
- after an approval, with the result, once the tool has run. `pre-response` fires each time the result is given, and sees the posture then in force. The result record is issued once. The tool runs when the approval takes effect (`pact/04` N4-10), and at most once, however often the client asks;
- after any other end of the hold, or where the tool was not run after an approval, as for `Blocked`. Where the tool may have run and its result is lost, the answer is `result_withheld`.

A decision by a person can take hours, and a client that asks again by itself may stop after seconds. The client SHOULD therefore keep the state and the request, so that it can ask later.

**Before a held tool runs.** Over HTTP, the server checks again that neither the attestation of the held call nor a record on its path is revoked, and that no delegation on that path has ended. Otherwise the tool **MUST NOT** run, and the hold ends as `withdrawn`. Where the server cannot check, the tool does not run, the hold stays open and the person has to approve again. The check comes before the approval is recorded (`check_hold` in the hook contract). The server makes it again when `hold_ended` arrives. If it fails then, the approval stands, the tool does not run, and the result record has `tool_error`, as after a cancel (N6). That the attestation itself has expired does not matter, because a decision may take longer than the attestation lasts.

A state that fails its check, that has expired or that came with another method, name or arguments is refused with `-32602` and status `200`. One that belongs to another agent is refused as N7 says. Where the client declares the tasks extension of MCP, the server may give a task in place of this state. While the hold is open, its status is `working`. A hold that ends without an approval gives the status `failed` with the error `-31011`.

**A held call on an older revision.** The caller asks by sending the same request again, with a new `id` and with the handle in `params._meta`, under the key `foundation.terrene/pending_action_handle`. The server ties the handle, checks it and answers as it does for `requestState`, and keeps it as long. While the hold is open the answer is again `-31012`. Its `message` says that a new call would be a second action. The handle is only a name, so the server **MUST** keep on its own side the agent, the method, the name and the arguments to which it belongs. A handle that the server does not know is refused with `-32602`. The tool does not receive the key. A request without the key is a new call with a verdict of its own, even if it is otherwise the same. On revision 2026-07-28 the key has no meaning.

A held action is decided only by a person with authority to decide it (`pact/04` N4-13a). An answer that the client gives, whether its user confirms something or not, is never that decision.

**The client's answers.** A server may ask the client for input during a call. The transport **MUST** show the answers to `pre-invocation`, as `input_responses`, before the handler sees them. Otherwise an amount or a recipient could reach the tool that the envelope was never compared with. On revision 2026-07-28 the answers come in a new request, which is a new call. The transport then shows every answer given so far for this call, those that the server keeps in `requestState` included. On a revision where MCP gives an answer no name, the names are `answer-1`, `answer-2` and so on, in the order of the questions. What a user enters on a page that the server opens is not in the answer. The server **MUST** show it to `pre-invocation` in the same way before the tool uses it, with `null` in place of a password or another secret. A value that the envelope limits, such as an amount or a recipient, is never such a secret. On an older revision, and in `tasks/update`, the answers come while the call is open, and are evaluated under the envelope captured for it. The question itself is a result or a frame, so `pre-response` or `stream-frame` sees it before it is sent.

**A message that is not sent.** Where `stream-frame` does not approve a message, the server leaves it out and the call goes on. The verdict on the call does not change, and the caller is not told. A message with the verdict `Held` is not kept for a later decision: it is left out, and its hold ends as `withdrawn`. Where the message is a question to the client, the tool receives an error in place of an answer, so that it does not wait for one. `stream-frame` does not see the result, and a tool may put the same content there.

**A task.** Where a server answers a call with a task, `pre-invocation` fires before the task is created. `pre-response` fires before the result is given to the caller, whether through `tasks/get` or a notification.

**A result that is kept.** A copy that a client or a gateway keeps is used again without any hook. On revision 2026-07-28 the server **MUST** therefore send every complete `resources/read` result with `cacheScope` `"private"` and `ttlMs` `0`, and every list that depends on the caller with `cacheScope` `"private"`. A client may still show an old copy, and this requirement cannot prevent it.

#### N9 — A record of refused callers

A caller that N7 refuses reaches no hook, so no verdict anchor records it. A server that offers an HTTP transport **MUST** record these refusals, as counts.

**When.** A window opens at the first refusal after the last window closed. It closes after a time that the deployment fixes, from one minute to one hour, measured on a monotonic clock, or earlier when the server shuts down. When it closes, the server issues one Audit Anchor of the subtype `caller_refusals`. A refusal has no anchor of its own. However many requests a stranger sends, the log therefore grows by at most one anchor in each window. Where several machines form one server, each may keep its own window. Where the anchor cannot be stored, the window stays open, the count goes on and the server tries again. It goes on serving callers that are proven.

**What is counted.** Every HTTP request that the server answers with `-31010`, under the code in `data.eatp_error`. The server **MUST NOT** use a value that it received as a code. A request that fails a check of MCP itself or of OAuth, or that a rate limiter drops before the checks of N7, is not counted. Nor is a stream that the server ends.

**What is left out.** The anchor **MUST NOT** carry a name that the request gave, a network address, a key, or a hash of anything received. The name of a refused caller is only a claim. It may be false, it may be about a person, and a signed record cannot be corrected. A server **MAY** keep such details in an operational log. It **MUST** then mark them as unverified, restrict who may read them, and delete them after a time that the deployment documents. For `session-caller-mismatch` the caller is proven, and that log **SHOULD** name the proven agent.

**What a count shows.** It shows how many requests were refused, and not how many callers there were or that anyone attacked. A client with a wrong clock can cause the same code as a stolen proof. A server that fails loses the count of its open window, and no record shows that.

*Profile* (`eatp/02-trust-lineage-chain.md@v0.9` B-7(c), in the notation of its *Profile conventions*):

| Subtype | Tier | Severity | `outcome` status / result |
| --- | --- | --- | --- |
| `caller_refusals` | `safety` | null | `refused` / `caller_refusals` |

| Always | Content |
| --- | --- |
| `window_start` `t` | The time of the first refusal in the window |
| `window_end` `t` | `window_start` plus the time measured until the window closed |
| `refusals` `[obj]` | One entry for each code that occurred, sorted by `code`, each with exactly `code` `s` and `count` `int`. A count is at least 1, and stops at 9007199254740991 |

There is no conditional member. `verification_level` is `null`. `principal_ref` names the principal on whose authority the server runs, and never a refused caller. `lineage_hash` is that of this principal.

*Fixture.* The native signed object has 891 bytes and the SHA-256 `df49ff5151a4d684011c5ede8afa953eb99ec55fc0bed639e2943471748b8e59`, which is also the anchor's hash. In substrate framing (B-7(b)) it has 819 bytes, the SHA-256 `066349ab58d1d979c305267bae0d76d3e07babc33b9bc7c7424dd0a9106bac88` and the anchor hash `2afdf5da7b6a85972cf765021eccac27ed0bdfb2fa782c8736533f908aeb4597`. Identifiers and repeated-digit hashes are illustrative:

```json
{"alg_id":"eatp-v1","event_payload":{"principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","refusals":[{"code":"agent-not-recognized","count":9998},{"code":"possession-replayed","count":2}],"severity":null,"subtype":"caller_refusals","tier":"safety","verification_level":null,"window_end":"2027-01-15T14:32:00Z","window_start":"2027-01-15T13:32:00Z"},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"caller_refusals","status":"refused"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

### 3.3 Suite-level inheritance

In addition to N1–N9, this spec inherits the following suite-level decisions, each stated in the spec named beside it:

- **D1, D3** from `eatp/08-algorithm-identifier.md@v1.5` — the audit anchor emitted at the `post-decision` hook (per the cited hook contract) is a signed record. Its `alg_id` is a **top-level JSON string** and is therefore the first field of the JCS canonical form (that spec's §3.1 and §3.2); the `chain_ref` to its tier predecessor is computed under the parent's algorithm and canonical form. A verifier that finds `alg_id` present but not a top-level string emits `alg-id-shape-mismatch` unless the record qualifies for D2d transitional acceptance (§5.1 step 1).
- **D2a/b/c/d** from `eatp/08-algorithm-identifier.md@v1.5` — backward compatibility for audit anchors emitted by transports that observed pre-adoption-date sessions, and for the legacy chained parents such anchors reference. The legacy corpus is **two** populations, sunset jointly: the **no-field implicit-v1** record (D2a/b/c, §4.1–§4.3) and the **pre-registry explicit form** (D2d, §4.5 — the deprecated literal `ed25519+sha256` carried either as a signed nested-object `alg_id` value or in unsigned `algorithm` metadata). Both are bounded by the same dated-and-witnessed constraints and the same §7.2 sunset; the suite-level restatement is `eatp/00-suite-conformance.md@v1.2` §2.3 and §4, and the schedule is owned by `eatp/08` §7.2.
- **D4** from `eatp/09-tiered-audit-dispatcher.md@v1.7` — global anchor witness binding for the `verify` and `safety` tiers that receive transport-tagged audit anchors. These are the reference tiers of that spec's §4.1: a transport-tagged verdict anchor lands on `verify` when the zone is Auto-approved, Flagged or Held, and on `safety` when the zone is Blocked, or when a transport failure returned Held (see `pact/04-mcp-governance-enforcer.md@v1.12` §3.3 N4-8a and the overrides it names). A tier name outside the §4.1 reference set is rejected by the dispatcher with `unknown-tier` (N9-D-02). Conformant requires global anchor emission; Complete requires external witness binding.
- **D7** (co-owned with PACT-04) — fail-closed under unavailability; FailAudited is a sub-conformance. N6 is the transport-side instantiation.

## 4. Conformance vectors

A Foundation-conformant MCP server MUST pass vectors V1 to V6 at the **Conformant** level, and V7 where it supports Streamable HTTP or legacy SSE. V8 is for a server that keeps sessions, V9 and V11 for one that serves revision 2026-07-28, and V10 for one whose tools ask the client for input. V12 is for one that serves an older revision, and V13 for one that offers an HTTP transport. Vector V4 is also required at **Complete** level with the additional witness-binding requirement on the audit anchor emitted for the failed call.

The vectors are run against the same server under each supported transport. A vector that compares two transports applies to a server that offers both. Any other vector is run on each transport offered. They are **vectors**, not test code; they specify what an implementation must demonstrate. Reference fixtures should live alongside the implementation.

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

Where the tool sends progress before its result, `stream-frame` fires for each such message on both transports, with the same message (invariant I4 of the cited contract).

### V4 — fail-closed-on-transport-failure

**Inputs**: A server supporting stdio and Streamable HTTP, configured with the default fail-closed policy (HELD or BLOCKED on transport failure).

**Procedure**:

1. Initiate a tool call over stdio. Before the middleware gives a verdict, close the client's ends of the pipe. Let the server exit.
2. Inspect the server's recorded verdict and audit anchor for the call.
3. Repeat with Streamable HTTP, closing the response stream or resetting the connection before the verdict. On an older revision, do not resume the stream.
4. (If legacy SSE is supported) Repeat with it, dropping the stream before the verdict.
5. Repeat step 3, interrupting the call after the verdict `AutoApproved` and before the tool starts.

**Expected**:

- In steps 1 to 4, for each transport, the server MUST NOT mark the call as approved or partially approved.
- The recorded verdict MUST be HELD or BLOCKED per the configured policy.
- An audit anchor MUST be emitted recording the transport failure and the fail-closed verdict. Over stdio it is stored before the process exits.
- The audit anchor's severity MUST be HIGH (per D7 strict reading; failure-mode anchors warrant high severity regardless of FailAudited opt-in).
- In no step does the tool run. In step 5 the verdict anchor stands, and a result record with `tool_error` follows it.

**Complete-level extension**: The audit anchor emitted at step 1, 3 or 4 MUST be witness-bound per D4 of `eatp/09-tiered-audit-dispatcher.md@v1.7`. A Conformant-level implementation may rely on dispatcher-key uncompromise; a Complete-level implementation must have external witness signature on the global anchor that includes this transport-failure record.

An implementation claiming Complete MUST add witness binding to the dispatcher path.

### V5 — posture-mutation-propagation

**Inputs**: A server supporting any of the transport floors, with a posture `P_old` initially recorded for caller `C` in `PostureStore`. A long-running tool invocation `I` is in flight on transport `X`.

**Procedure**:

1. Initiate `I` over transport `X`. The middleware's pre-invocation hook fires, reads `P_old`, and approves with verdict `V_pre`.
2. While `I` is in flight, mutate the posture via `PostureStore.set_posture(C, P_new)` where `P_new` is more restrictive than `P_old` and would change the verdict for `I`.
3. Allow `I` to reach the next governance check (e.g., a `pre-resource-read` hook for a sub-action of `I`, or a `stream-frame` hook for a message before the result).
4. Inspect the verdict on the post-mutation hook.

**Expected**:

- The post-mutation hook MUST observe `P_new`, not the cached `P_old` from the invocation start.
- The verdict on the post-mutation hook MUST reflect `P_new`'s constraints.
- This holds regardless of which transport `X` carried the call.

This requirement aligns with `eatp/11-posture-store.md@v1.5` §6.1 N3-A-03 (posture is read at decision time via `effective_posture`, not when a connection opens). Implementations that cache posture for the lifetime of a connection or session, rather than reading at each governance check, are non-conforming.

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

A server that surfaces algorithm identification at the transport layer (e.g., as an HTTP header, or as a member of `_meta`) is non-conforming. The transport MUST be agnostic.

### V7 — the-caller-proves-its-key

**Inputs**: The keys and records of `eatp/02-trust-lineage-chain.md@v0.9` § *Possession vectors*. Two machines of one server share a store and are reached at `https://mcp.example.com/mcp`. They have the records, trust the Genesis Record, and know `agent:payments-08` on the path of that Genesis Record, `role:board-08` and `agent:payments-08`. Their time is 2027-02-01T00:00:00Z. On revision 2026-07-28 a request is a POST with this body and these headers. On an older revision the body has no `_meta`, the headers `Mcp-Method` and `Mcp-Name` are absent, and `MCP-Protocol-Version` names that revision, or is absent on a revision before 2025-06-18:

```json
{"id":1,"jsonrpc":"2.0","method":"tools/call","params":{"_meta":{"io.modelcontextprotocol/clientCapabilities":{},"io.modelcontextprotocol/clientInfo":{"name":"example-client","version":"1.0.0"},"io.modelcontextprotocol/protocolVersion":"2026-07-28"},"arguments":{"amount":9000,"currency":"SGD"},"name":"payments.transfer"}}
```

```text
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: payments.transfer
EATP-Attestation: eyJhZ2VudF9pZCI6ImFnZW50OnBheW1lbnRzLTA4IiwiYWxnX2lkIjoiZWF0cC12MSIsImNhcGFiaWxpdGllcyI6WyJwYXltZW50cy50cmFuc2ZlciJdLCJjaGFpbl9yZWYiOiJzaGEyNTY6NmI4ZGUzNmE0MjE5ZTM2NWViNDczNDU1ZjhmMTJiOWU3NDliMTA0NzMzYjdjNzkxYmZiYzcyZGFhZGY1YmRmZSIsImNvbnN0cmFpbnRzIjp7ImZpbmFuY2lhbCI6eyJjdXJyZW5jeSI6IlNHRCIsIm1heF90cmFuc2FjdGlvbl9hbW91bnQiOjE1MDAwfX0sImlzc3VlciI6InJvbGU6Ym9hcmQtMDgiLCJyZWNvcmRfZm9ybWF0IjoiZWF0cC1saW5lYWdlLTEiLCJzaWduYXR1cmUiOiJZS3R5VStYTjNNdmlnUDB2UVpvbnIxb2RNMHdNTEI0bHRJWWMyOGd3a3JUaEVXcTdhSE40dDRObUNYY3lNSzFjaWtwdXdOMGFCbXE4Q1RhMXhZMEpDdz09IiwidHlwZSI6ImNhcGFiaWxpdHlfYXR0ZXN0YXRpb24iLCJ2YWxpZF9mcm9tIjoiMjAyNy0wMS0wNFQwMDowMDowMFoiLCJ2YWxpZF91bnRpbCI6IjIwMjctMDQtMDFUMDA6MDA6MDBaIn0=
EATP-Possession: eyJhbGdfaWQiOiJlYXRwLXYxIiwiYXVkaWVuY2UiOiJodHRwczovL21jcC5leGFtcGxlLmNvbS9tY3AiLCJjcmVhdGVkIjoiMjAyNy0wMi0wMVQwMDowMDowMFoiLCJob2xkZXIiOiJhZ2VudDpwYXltZW50cy0wOCIsInByb29mX2lkIjoiMDAwMTAyMDMwNDA1MDYwNzA4MDkwYTBiMGMwZDBlMGYiLCJyZWNvcmRfZm9ybWF0IjoiZWF0cC1wb3NzZXNzaW9uLTEiLCJyZWNvcmRfaGFzaCI6InNoYTI1Njo2Njk5MGVlMzc1MWJhYzA3NmY5MDMwMTE0NjJkZGU4ZjYxMjU3MGZjNDQwNjIzNzI3YjAzY2YxMzFkZmNiMzFhIiwic2lnbmF0dXJlIjoidFJyelhReEo4aWFnZ2lTSmxJODVOWXlxcU4wbTR0QjNsckczNjZCUmtSemJhSFFiZjRsOXdTRjNWV2ZRckNpUlVWSWYyaU11VnBNV2E3cjF3UHgxQ3c9PSIsInR5cGUiOiJwb3NzZXNzaW9uX3Byb29mIn0=
```

**Expected**: The request is accepted, and the middleware receives `agent_id` `agent:payments-08`. It is also accepted where "board" has issued the second delegation again with `created` 2027-01-05T00:00:00Z, and the attestation under it with a new proof, although the old delegation is revoked. Each of these is refused, and no hook fires:

| Case | Status | Code |
| --- | --- | --- |
| (a) The same request again, to either machine | 403 | `possession-replayed` |
| (b) Either header is missing, is sent twice, is not base64, or is no JSON object | 403 | `possession-header-invalid` |
| (c) Only an OAuth token in `Authorization`, or, on an older revision, only a session identifier | 403 | `possession-header-invalid` |
| (d) The server is reached at `https://other.example.com/mcp`, and the request has the `Host` `mcp.example.com` | 403 | `possession-audience-mismatch` |
| (e) The proof is signed with the key "other" | 403 | `signature-invalid` |
| (f) The time is 2027-02-01T00:01:01Z | 403 | `possession-not-fresh` |
| (g) The attestation is revoked, or the second delegation is | 403 | `attestation-not-in-force` |
| (h) "authority" delegates to `role:other-08` with the key "other". That role delegates to `agent:payments-08`, again with the key "other", and issues an attestation under it. "other" makes the proof. The same where `role:other-08` first delegates to `role:board-08`, with the key "other", and that party delegates and attests | 403 | `agent-not-recognized` |
| (i) The store cannot be reached. Or the request was accepted, the store restarted empty, and the request comes again 30 seconds later | 503 | `possession-check-unavailable` |
| (j) "agent" issues itself an attestation with `valid_until` 2037-01-01T00:00:00Z under the second delegation, and makes the proof | 403 | `agent-not-recognized` |
| (k) The server does not have the records, and has no key for `role:board-08` that it trusts | 403 | `attestation-not-verified` |
| (l) As (k), but it has that key and the agent's from another source. It knows the agent by its path | 403 | `agent-not-recognized` |

A refusal of (a) has this body, where `message` may differ:

```json
{"error":{"code":-31010,"data":{"eatp_error":"possession-replayed"},"message":"The caller is not proven"},"id":1,"jsonrpc":"2.0"}
```

The request is also accepted, with the same `agent_id`, where `clientInfo` in `_meta` names another agent.

### V8 — a-session-is-not-a-caller

This vector is for a server that keeps sessions, on an older revision.

**Inputs**: As V7, on the older revision. The first request opened a session and a stream. A second proof of the same caller, made at 2027-02-01T00:00:05Z:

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

### V9 — a-verdict-reaches-the-caller

**Inputs**: The server of V7 on revision 2026-07-28, and its request with the amount of each case. The middleware approves up to 10000, holds above that up to 15000, and blocks above 15000. Every request has a new proof. A second agent, `agent:desk-08`, is known to the server and proves itself.

**Expected**:

| Case | Answer |
| --- | --- |
| (a) The amount is 15001 | The error `-31011` with `governance_blocked`. The tool does not run |
| (b) The amount is 12000 | `resultType` `"input_required"`, with `requestState` and without `inputRequests`. One verdict anchor, `Held` |
| (c) The request of (b) again, with its state, before any decision | As (b). No new verdict anchor, and `pre-invocation` does not fire |
| (d) As (c), with `inputResponses` in which the user accepts | As (c). The hold is still open |
| (e) As (c), with the amount 11000, or with one character of the state changed | The error `-32602` |
| (f) The state of (b), sent by `agent:desk-08` | Status 403, `-31010` with `session-caller-mismatch` |
| (g) As (c), twice, after the approval | The result, both times. The tool has run once |
| (h) As (c), after a refusal by the supervisor | As (a) |
| (i) The attestation of (b), or a delegation on its path, is revoked. Then the supervisor approves | The tool does not run, and the hold ends as `withdrawn`. The agent asks with a newer attestation that is in force: as (a) |
| (j) As (g), and then the caller's posture is lowered so that the amount would be `Blocked`. The caller asks again | `-31011` with `result_withheld`. The tool has run once, and there is one result record |
| (k) The client closes the request of (c) while the server waits. Then the supervisor approves, and the client asks again | The result. The tool has run once |
| (l) The server gave a task for (b). The client sends `tasks/cancel`, and then the supervisor approves | The tool does not run, and the hold ends as `withdrawn` |

The body for (a), and that for (b) on an older revision, where `message`, and in the second the handle, may differ:

```json
{"error":{"code":-31011,"data":{"eatp_error":"governance_blocked"},"message":"Not permitted"},"id":1,"jsonrpc":"2.0"}
```

```json
{"error":{"code":-31012,"data":{"eatp_error":"governance_held","pending_action_handle":"hold-00001"},"message":"Waiting for a decision. A new call would be a second action"},"id":1,"jsonrpc":"2.0"}
```

### V10 — the-answers-are-evaluated

**Inputs**: The server of V9. Its tool asks the client for the amount where the request has none. The client answers 15001.

**Expected**: The verdict is `Blocked`, and the tool does not run. `pre-invocation` received the answer in `input_responses`. The same holds where the tool then asks a second question: the hook for that request receives both answers. On an older revision, where the answer comes while the call is open, the result is the same.

### V11 — a-result-is-not-kept

**Inputs**: A server on revision 2026-07-28 with a resource that the caller may read, and a list of tools that differs between two callers.

**Expected**: The result of `resources/read` has `cacheScope` `"private"` and `ttlMs` `0`. The list has `cacheScope` `"private"`. After the caller's posture is lowered so that the resource is refused, its next `resources/read` is `Blocked`.

### V12 — a-held-result-is-collected-on-an-older-revision

**Inputs**: The server of V9 on an older revision, with the amount 12000. Every request has a new proof and a new `id`. The answer is `-31012` with the handle `hold-00001`. The caller asks again with this body:

```json
{"id":2,"jsonrpc":"2.0","method":"tools/call","params":{"_meta":{"foundation.terrene/pending_action_handle":"hold-00001"},"arguments":{"amount":12000,"currency":"SGD"},"name":"payments.transfer"}}
```

**Expected**:

| Case | Answer |
| --- | --- |
| (a) Before any decision | `-31012` with the same handle. `pre-invocation` does not fire, and there is no new verdict anchor |
| (b) After the approval, twice | The result, both times. The tool has run once, and did not receive the key |
| (c) After a refusal by the supervisor | `-31011` with `governance_blocked` |
| (d) With the amount 11000, or with a handle that the server never gave out | `-32602` |
| (e) Sent by `agent:desk-08` | Status 403, `-31010` with `session-caller-mismatch` |
| (f) Without the key | `-31012` with another handle, and a new verdict anchor |
| (g) As (b), after the caller's posture is lowered so that the amount would be `Blocked` | `-31011` with `result_withheld`. The tool has run once |
| (h) After (a) the attestation is revoked, and then the supervisor approves | The tool does not run |

### V13 — refused-callers-are-counted

**Inputs**: The server of V7, with a window of one hour. Within 50 minutes strangers send 9998 requests. Each has a well-formed attestation and proof that name an agent the server does not know, every time another one. Two copies of a request that was accepted follow.

**Expected**: No request reaches a hook, and none gives an anchor by itself. When the window closes, the `safety` tier has one new anchor, `caller_refusals`, with the members of the fixture of N9. The anchor holds none of the names. In the next hour no caller is refused, and no such anchor is issued. Where the tier cannot be written when the window closes, a proven caller is still served, and the anchor that is stored later counts every refusal up to then.

## 5. Hook contract reference

The transport-side hook surface is specified in `interoperability/shared-hook-contract.md@v1.2`, jointly owned by this spec and PACT-04. The artefact at v1.2 specifies:

- Six hook points: `pre-invocation`, `pre-response`, `pre-resource-read`, `pre-prompt-render`, `stream-frame`, and `post-decision`.
- The payload of each hook: its members and their types.
- Three calls about the end of a hold: `withdraw_hold`, `check_hold` and `hold_ended`.
- Four invariants (I1–I4): synchronous transport blocking on middleware verdict; fail-closed on middleware timeout (cross-references suite-level D7); transport-uniform hook signatures across stdio, Streamable HTTP, and SSE; `stream-frame` for every message before a result, on every transport.
- Per-hook responsibilities split: which side (transport or middleware) is responsible for which behaviour.

This spec **cites** the hook contract; it does **not** duplicate the hook table. Implementations MUST consult `interoperability/shared-hook-contract.md@v1.2` directly for the binding hook list and invariants. Future amendments to the cited artefact bump the version and force a paired re-draft of this spec and PACT-04, as that artefact states under *Paired specifications*.

A Foundation-conformant MCP server MUST expose every hook in the cited table on every supported transport. Transports that omit a hook are non-conformant; transports that re-name or re-shape a hook are non-conformant.

## 6. Open questions

The transport-spec authoring loop has resolved most of the structural questions raised during analysis. The remaining open questions are documented here for follow-up, with default resolutions where applicable.

### Q1 — Single-file profile or split into transport sub-spec?

Resolved. The transport spec is filed as `interoperability/02-mcp-transports.md` (this document), and the parent `interoperability/01-mcp-alignment-profile.md` references it as a sibling. Decision: **split**. Rationale: the conformance label needs to reference the transport spec independently of capability mapping, trust overlay, and governance integration content that has not been authored.

### Q2 — Streamable HTTP and SSE authentication binding

Resolved per **N7** (§3.2). Every request carries a Capability Attestation, and a fresh possession proof in the form of `eatp/02-trust-lineage-chain.md@v0.9` KP-1.

### Q3 — Stdio in remote-deployment scenarios

Some deployments tunnel stdio over SSH, container exec, or other remote channels. Does Foundation conformance treat these as stdio servers, or as a separate "tunneled" transport class?

**Default resolution**: **wire-format-only**. A server emitting JSON-RPC 2.0 framing into a stdin/stdout pipe is a stdio server for conformance purposes, regardless of whether the pipe is local or tunneled. Deployment topology is out of scope. Operators choosing to tunnel stdio remain responsible for the transport-layer security of the tunnel itself (TLS, SSH key management, container isolation); this spec does not extend its requirements to those layers.

### Q4 — Parent profile timing

Resolved. This spec was filed first, because transports are the most audit-relevant slice of the Profile (a server that claims the conformance label MUST disclose them per N5). The parent, `interoperability/01-mcp-alignment-profile.md`, is an index that points to this spec and to the reserved sections (capability mapping, trust overlay, context portability).

> The handling of legacy SSE is **resolved per N1** of this spec and is not carried forward as an open question. SSE is a MAY-support legacy transport, deprecated upstream, with the SSE-implies-Streamable-HTTP conditional.

## 7. Security considerations

- **Hook surface attack vector**. The hook surface is the trust boundary between the transport and the middleware. A non-conformant transport that suppresses a hook (e.g., omits `pre-invocation` to bypass the middleware) is silently approval-prone. The cross-transport equivalence vectors V1, V2, V3 are designed to detect hook suppression by comparing verdicts and audit anchors across transports.
- **Transport-tag forgery**. The transport-tag metadata field on audit anchors (per N4) is informational; verifiers MUST NOT base trust decisions on the tag alone. An attacker forging a stdio tag on an HTTP-delivered call gains no privilege; the verdict and verification semantics are determined by the canonical-form payload, not the tag.
- **SSE deprecation lag**. Deployments offering legacy SSE create a longer attack window for downgrade-style behaviour: a client requesting SSE explicitly may receive different verdicts than the same client requesting Streamable HTTP. N3 (posture parity) closes the verdict-level lag; operators SHOULD nonetheless monitor for SSE-vs-HTTP verdict-divergence rates as a downgrade signal, and SHOULD plan SSE retirement aligned with upstream.
- **Stream-frame hook latency**. The `stream-frame` hook fires on every outbound frame; high-frequency streaming tools incur a per-frame middleware round-trip. Operators MUST configure middleware timeouts that fail closed within a bound that does not silently lose enforcement under load. The fail-closed default (N6, D7) means a middleware overload state results in HELD/BLOCKED outcomes, not in approved-with-no-enforcement.
- **Used proofs**. The store of used proofs is on the path of every request. A server that cannot reach it refuses all callers (N7), so operators SHOULD run it with the availability of the server itself. After a loss of entries it refuses every proof made up to 120 seconds later (KP-3), so a store that keeps its entries is the better choice. Only the proof of a known agent is stored, so that a stranger cannot fill it.
- **The caller's user is not the supervisor**. MCP lets a server ask the client's user a question during a call. A server that took the answer as the decision on a held action would let the caller approve itself. N8 forbids it, and V9(d) tests it.
- **Repeated calls**. A client that loses a response sends the call again as a new one. Where the first was held and is then approved, and the second is approved too, the action is carried out twice. Both verdict anchors have the same `transport_uniform_id`, by which a supervisor can see it.
- **Header size**. The two headers take about 1.3 KB for the attestation of V7, and can pass 8 KB at about 200 capabilities. Many servers and proxies refuse a header above 8 KB.
- **Witness availability for transport-failure anchors**. V4 at the Complete level requires witness binding on the audit anchor emitted for transport failures. Witness-service compromise weakens the Complete property without compromising the Conformant property; operators relying on Complete labels MUST monitor witness-service availability and SHOULD have a fallback dispatcher path that downgrades the conformance claim rather than silently accepting unwitnessed anchors.
- **Cross-spec citation versioning**. Per `eatp/00-suite-conformance.md@v1.2` §3, downstream consumers such as PACT-04 cite this spec at `interoperability/02-mcp-transports.md@v1.6`. Amendments to N1–N9, to the cited hook contract, or to the conformance vectors MUST emit a follow-up amendment-issue listing every citing artefact for re-validation. The paired-spec rule with PACT-04 (*Paired specifications* in `interoperability/shared-hook-contract.md@v1.2`) means an amendment that changes the shared hook contract forces a paired re-draft of the other.

## 8. Cross-references

- **Upstream MCP**: `modelcontextprotocol.io/specification/2026-07-28` — JSON-RPC framing, message patterns, transport mechanics. A later upstream revision triggers an amendment review.
- **Foundation parent profile**: `interoperability/01-mcp-alignment-profile.md` §2 — records the registration of the parent profile this spec extends ("Core Protocols → MCP Alignment Profile").
- **Foundation conformance label**: "MCP/A2A Compatible" (protocol bridge compliance) — the label this spec gives normative transport content to (N5).
- **Paired spec**: `pact/04-mcp-governance-enforcer.md@v1.12` — the middleware that consumes the transport-side hook surface specified here.
- **Shared hook contract**: `interoperability/shared-hook-contract.md@v1.2` — jointly owned hook table, cited by both this spec and PACT-04 at the same version.
- **Inherited bindings**:
  - `eatp/08-algorithm-identifier.md@v1.5` — D1 (parent's algorithm and canonical form for chained hashes), D2a/b/c/d (implicit-v1 and pre-registry explicit-form backward compatibility), D3 (`alg_id` top-level-string first-field precedence) for audit anchors emitted at hook points.
  - `eatp/09-tiered-audit-dispatcher.md@v1.7` — D4 (global anchor witness binding) for V4 Complete-level conformance.
  - `eatp/11-posture-store.md@v1.5` — D5 (effective posture function) for N3 cross-transport posture parity and V5 posture mutation propagation.
  - `pact/05-envelope-schema.md@v1.7` — `mcp:<server-name>` permission row's transitive trust composition (referenced by PACT-04 at the middleware layer; this spec exposes the hook surface that composition consumes).
- **Suite conformance**: `eatp/00-suite-conformance.md@v1.2` — the conformance levels (§5), the suite statement of D7 (§2.7), the citation rule (§3) and the migration schedule (§4).
- **Precedent**: `eatp/05-standalone-sdk.md` §MCP Server — the EATP SDK uses JSON-RPC over stdio; this spec requires stdio of a server that a client starts as a local process (N1).
- **Normative conventions**: RFC 2119, RFC 8174 — keyword interpretation.

## 9. Appendix A — Cross-suite inheritance

The following downstream spec MUST cite this spec at version v1.6:

| Downstream spec               | Inherits                                                                                                 | Citation                                                                                                                                                       |
| ----------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| PACT-04 McpGovernanceEnforcer | N2 (hook surface), N3 (posture parity expected by middleware), N4 (audit anchor identity), N8 (what the caller receives), D7 (co-owned) | `binding N2, N3, N4, N8 from interoperability/02-mcp-transports.md@v1.6` plus `binding the shared hook contract from interoperability/shared-hook-contract.md@v1.2` |

Future Profile siblings (capability mapping, trust overlay, context portability) MAY also cite this spec when their content depends on transport-surface guarantees. Citation versioning per `eatp/00-suite-conformance.md@v1.2` §3 applies.
