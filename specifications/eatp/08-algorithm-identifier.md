# EATP-08: Algorithm-Identifier Versioning in EATP Signed Artifacts

**Status**: Published; v1.5 amendment (supersedes v1.4)
**Version**: 1.5
**Date**: 2026-12-25
**Supersedes**: v1.4 (2026-12-24), v1.3 (2026-12-24), v1.2 (2026-12-23), v1.1.1 (2026-06-14), v1.1 (2026-06-12), v1.0 (2026-04-26)
**License**: CC BY 4.0
**Editor**: Terrene Foundation Standards Working Group

---

## 0. Conventions

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** in this document are to be interpreted as described in RFC 2119 and RFC 8174.

Conformance levels referenced by this spec follow `eatp/07-conformance.md@v0.11`: **Compatible-Legacy**, **Conformant**, **Complete**.

## 0.1 Errata summary (v1.1)

This version is an erratum over v1.0. It introduces no change to the cryptographic substance of D1, D2a/b/c, or D3; it pins encodings and constants that v1.0 left under-specified, and adds one new backward-compatibility clause (D2d) for already-emitted records that carry a pre-registry algorithm marker. Each entry below names the defect closed and the section that closes it. We record the rationale inline so an implementer can see why each pin exists, not merely that it exists.

| Erratum                             | Defect in v1.0                                                                                                                                                                                                                                                | Resolution in v1.1                                                                                                                                                                                                                                                  |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| E1 (wire encoding)                  | §3.1 typed `alg_id` as "string" but did not pin the on-wire JSON shape. An implementation could use a nested object or a differently-named field, and a §5.1 verifier expecting a top-level string token could parse neither. | §3.1 pins `alg_id` as a **top-level JSON string**, with a normative example. §3.3 adds an **Encoding** column and a **golden fixture** (canonical JCS bytes, hex) for `eatp-v1`. §5.1 matches the registry by the pinned encoding and adds `alg-id-shape-mismatch`. |
| E2 (pre-registry transition)        | No clause covered records already emitted carrying the deprecated literal `ed25519+sha256` (nested form) or carrying the algorithm only in unsigned metadata; v1.0 D2a rescued only records with NO `alg_id` field at all.                                    | §4.5 adds **D2d "pre-registry explicit form"**, reusing the D2a/D2c witnessed-and-dated machinery and the §7.2 sunset, plus the errors `pre-registry-form-after-sunset` and `alg-id-shape-mismatch`.                                                                |
| E3 (SLIP-0039 scope)                | §1 and §3.3 implied coverage of "SLIP-0039 for Shamir secret sharing", but the registry is signature-and-hash only and registers no sharing construction.                                                                                                     | §1 and §3.3 add a scope note: SLIP-0039 secret-sharing is NOT a signed-record algorithm, carries no `alg_id`, and is governed by EATP-10/EATP-12.                                                                                                                   |
| E4 (registry hygiene)               | The registry had no registration procedure, the bare `eatp-v2` row was registered-but-undispatchable (a trichotomy v1.0's binary dispatch rule did not resolve), and `eatp-v1.1` (a hash-family change) was treated as a drop-in under the Ed25519 tag.       | §3.3 adds a registration-procedure note, marks `eatp-v2` **Reserved-Unregistered (undispatchable until parameters land)**, and notes `eatp-v1.1` requires its own canonical-form and test-vector treatment. §5.1 gates dispatch on Status.                          |
| E5 (adoption date + witness schema) | §7.1 tied the adoption date to a publication event rather than a value an implementer can read; D2c's witnessed-marker contents and the V7 detection contract were fully implementation-defined, so two verifiers could disagree on pre/post-adoption status. | §7.1 pins `adoption_date = "2026-04-26"` and states the suite-wide source. §4.3 specifies the witnessed-marker MUST-shape `{principal, first_seen, marker_sig}` and the `implicit-v1-witness-failure` detection contract.                                           |
| E6 (silent default)                 | Nothing said that a reader must not fill in a missing or empty `alg_id` with a default. A reader that does so accepts implicit-v1 records permanently, which violates D2b. | §4.6 (informative) says what D2b requires of such a reader; §7.1 ties the change to the §7.2 2028-Q4 boundary. |
| E7 (V8 normative hook)              | V8 (precedence-survives-JCS-rename) was a "spec-text test" with no mechanism forcing a future rename amendment to satisfy it.                                                                                                                                 | §3.2 and §8 add a normative amendment-procedure obligation; §6 reclassifies V8 out of the runtime-vector set (V1 through V7 are the executable vectors).                                                                                                            |

Per §8 cross-spec-citation-versioning, this erratum amends D1's encoding surface, adds D2d, and pins D2c's marker schema; a follow-up amendment-issue (§8) re-validates every citing spec (EATP-09, EATP-10, EATP-11, EATP-12, PACT-04, PACT-05, MCP-02), which inherit `binding D1, D3 from eatp/08-algorithm-identifier.md@v1.0` and MUST re-pin to `@v1.1` or confirm they are unaffected.

### 0.1.1 Errata summary (v1.1.1 — clarification)

v1.1.1 is a clarification erratum over v1.1. It changes **no conformant-emitter behavior** and adds no registry row or encoding: it removes a reading of v1.1 §4.5 under which the deprecated literal `ed25519+sha256` presented as a **bare top-level `alg_id` string** might be taken for a D2d pre-registry form. The two D2d encodings (a signed nested-object `alg_id` value, and the unsigned-`algorithm`-metadata form) are the complete, exhaustive set; a top-level `alg_id` whose string value is `ed25519+sha256` is an unregistered token and is rejected with `unsupported-algorithm` under §3.3/§5.1, never D2d-accepted. This aligns the §4.5 prose with the §3.3 "top-level string ⇒ registry token" invariant and the existing V1/V9 vector design.

| Erratum                         | Defect in v1.1                                                                                                                                                                                                                 | Resolution in v1.1.1                                                                                                                                                                                                                                          |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| E8 (D2d bare-literal ambiguity) | §4.5's phrase "the deprecated literal `ed25519+sha256`, in either the nested-object encoding or the unsigned-`algorithm`-metadata encoding" could be read to also admit a bare top-level-string `alg_id` value of the literal. | §4.5 states the two encodings are exhaustive and that a bare top-level-string literal is `unsupported-algorithm`; §5.1 step 2 makes the reject explicit; V9 adds the negative sub-case. |

This is a PATCH (documentation-grade) erratum: no D-decision, registry row, or encoding changes, so no downstream `@v1.1` citation re-pin is forced (the v1.1 cross-citation pass already covers the D2d surface; v1.1.1 only sharpens its prose).

### 0.1.2 Errata summary (v1.2)

This is a MINOR erratum over v1.1.1. `02-trust-lineage-chain.md` v0.4 fixes the signed layout of an Audit Anchor and allows two framings. In one of them the anchor's prior link is not covered by its signature, so **D1** has to say what the hash of such a parent covers. No registry row, encoding or date changes.

| Erratum | Defect in v1.1.1 | Resolution in v1.2 |
| --- | --- | --- |
| E9 (hash of an anchor that carries `record_format`) | §3.4 computes a parent's hash over its canonical form. It does not say what that covers where `previous_anchor_hash` is assigned after signing. | §3.4 refers to `eatp/02` B-7(b-bis). In substrate framing the hash covers the anchor's own prior link as well as its signed object. Records without `record_format` are hashed as before. |
| E10 (re-signing an anchor already in a chain) | §7.3 recommends re-signing chain heads to remove a legacy form. `eatp/02` B-4a forbids rewriting an Audit Anchor that is already in its chain. | §7.3 excludes such anchors. |

E9 amends **D1**. Every specification that cites D1 requires re-validation: EATP-00, EATP-02, EATP-09, EATP-10, EATP-11, EATP-12, EATP-13, PACT-04, PACT-05 and MCP-02.

### 0.1.3 Errata summary (v1.3)

This is a MINOR erratum over v1.2. It changes which records a verifier accepts. No registry row, encoding or date changes.

| Erratum | Defect in v1.2 | Resolution in v1.3 |
| --- | --- | --- |
| E11 (D2a refused every upgraded chain) | §4.1 condition 3 accepted an implicit-v1 record only where the trust store held no v2 record from its principal-chain. A chain that has moved to `alg_id` always holds one, so its older records were refused. §3.4.1 and vector V3 accept them. | Condition 3 asks whether a v2 record comes **before** the record in the chain. Where the position is unknown, the old condition stands. A chain that ended before the upgrade is placed by the record that committed its head. §4.2 and §4.5 use the same order, and vectors V3, V4 and V6 test it. |

E11 amends **D2a**, and states the order that D2b and D2d already meant. **D1**, **D2c** and **D3** are unchanged. Specifications that cite this one and require re-validation: EATP-00, EATP-02, EATP-06, EATP-07, EATP-09, EATP-10, EATP-11, EATP-12, EATP-13, PACT-02, PACT-03, PACT-04, PACT-05, PACT-06, PACT-07 and MCP-02.

### 0.1.4 Amendment summary (v1.4)

A MINOR amendment. It changes which markers a verifier accepts. No registry row, encoding, hash or adoption date changes.

| Change | Gap in v1.3 | Resolution in v1.4 |
| --- | --- | --- |
| E12 (who may witness a marker) | §4.3 let a witness service run by the Foundation sign the adoption and first-v2 markers. `eatp/09` v1.6 bars the Foundation from being the outside witness (N9-G-06). | §4.3 applies that clause to markers. Vector V4 tests it. |

**What an existing deployment must do.** One whose markers are signed by the verifier's own key, or by a witness outside the Foundation, does nothing. One that relies on a Foundation witness moves to another. What that witness recorded before 2026-12-24 keeps its standing.

E12 amends **D2c**. **D1**, **D2a**, **D2b**, **D2d** and **D3** are unchanged. Specifications that cite this one and require re-validation: EATP-00, EATP-02, EATP-06, EATP-07, EATP-09, EATP-10, EATP-11, EATP-12, EATP-13, PACT-02, PACT-03, PACT-04, PACT-05, PACT-06, PACT-07 and MCP-02.

### 0.1.5 Amendment summary (v1.5)

A MINOR amendment. It says what an Ed25519 signature covers, how it is checked and how it is written. No registry row, hash or adoption date changes, and no published fixture changes.

| Change | Gap in v1.4 | Resolution in v1.5 |
| --- | --- | --- |
| E13 (bytes or digest) | The registry names Ed25519 and SHA-256 together, and §3.4.1 spoke of a payload hash beside a signature check. A signer could read this as signing the digest. | §3.5 **SIG-1**: the message is the signed bytes. §3.4.1 is worded to match. |
| E14 (two verifiers, two answers) | RFC 8032 allows two forms of the final check, and libraries differ on keys and signatures built to exploit that. | **SIG-2** fixes the check, and says what a library may leave out. |
| E15 (form of a signature) | No clause named the member or the encoding. | **SIG-3** fixes both. §5.3 adds `signature-invalid` and `signature-encoding`. |
| E16 (nothing to test against) | No published vector held a key, a message and a signature. | Vectors V10 to V12. |
| E17 (V9 was not required) | §6 required V1 to V7 and left out V9, which calls its own negative case mandatory. | §6 requires V9. |
| E18 (a member that does not exist) | §4.1 read the `timestamp` of a Genesis Record. The record carries its creation time in `created`. | §4.1 reads `created`, and `timestamp` where an older record has it. |
| E19 (one signature, two kinds) | A key that signs reasoning traces could be led to sign one that reads as a Delegation Record. | **SIG-5** separates the kinds. §5.3 adds `record-kind-mismatch`. |

**What an existing deployment must do.** In this order:

1. Verifiers accept the form of SIG-3 beside the form they read today. They apply SIG-1, SIG-2 and SIG-5 from the start.
2. Emitters correct any signer that signs a digest or a prehash, and write SIG-3. SIG-4 says what the earlier records mean.
3. Holders write each stored signature of the records to which SIG-3 applies in full in that form. No signed byte and no hash changes.
4. Verifiers then refuse every other form on those records, and pass V9 to V12.

A deployment that signs the canonical bytes with a standard Ed25519 library, and writes padded base64, changes nothing in its signer, unless it passes a reasoning trace with a name that SIG-5 bars.

**D1**, **D2a** to **D2d** and **D3** are unchanged, except for the member that D2a reads on a Genesis Record. Specifications that cite this one and require re-validation: EATP-00, EATP-02, EATP-06, EATP-07, EATP-09, EATP-10, EATP-11, EATP-12, EATP-13, PACT-02, PACT-03, PACT-04, PACT-05, PACT-06, PACT-07 and MCP-02.

## 1. Scope

EATP signed artifacts as published in EATP v2.2 (Hong, 2026b) hard-code Ed25519 with SHA-256 without an algorithm tag in the wire format. Algorithm migration is therefore a structurally breaking change: a verifier upgraded to a new algorithm cannot determine, from the wire form alone, whether a given record was signed under the old or the new scheme.

This specification adds an `alg_id` field to every signed record, a normative precedence rule for canonical form, a parent's-algorithm-and-canonical-form rule for chained hashes, and a backward-compatibility regime that bounds implicit-v1 acceptance to records emitted before this specification's adoption date.

This is the foundational spec of the EATP suite. Every other spec that emits signed records (TieredAuditDispatcher EATP-09, PostureStore EATP-11, Shamir Recovery EATP-10, ENVELOPE.md PACT-05, McpGovernanceEnforcer PACT-04 audit anchors) inherits the rules in this document.

> **Scope note (SLIP-0039 secret sharing).** EATP also uses SLIP-0039 Shamir secret sharing for split-custody recovery. SLIP-0039 is a **secret-sharing construction, not a signed-record signature algorithm**: a SLIP-0039 share carries no signature and is not a record that this spec's `alg_id` regime governs. The §3.3 registry therefore does NOT register a sharing construction, and no record carries an `alg_id` for its shard split. Versioning of the SLIP-0039 construction (including any future post-quantum sharing construction) is governed by EATP-10 (RecoveryRitualRecord) and EATP-12 (vault backup audit envelope, N12-CRY-PIN), not by EATP-08. v1.0's parenthetical "(and SLIP-0039 for Shamir secret sharing)" in this scope statement is corrected by this note: it described an upstream usage fact, not a §3.3 coverage claim.

### Out of scope

- Cryptographic specification of the algorithms themselves (delegated to upstream IETF and IRTF).
- The SLIP-0039 secret-sharing construction and its versioning (delegated to EATP-10 / EATP-12 per the scope note above).
- The trust-store implementation that maintains adoption-date and first-v2 markers (implementation-defined; this spec specifies the contract, not the storage).
- Post-quantum migration timeline beyond the sunset clause in §7.

## 2. Motivation

A deployment has to be able to move to a new algorithm and still verify the records it already holds. A verifier that adds support for a second algorithm without an in-band identifier must either probe (try-then-fail) or trust an out-of-band marker, both of which are cryptographically poor practice.

Three independent failures motivate this spec:

1. **No in-band identification**. Wire bytes alone do not reveal which signature algorithm produced them. A verifier cannot dispatch correctly.
2. **No canonical-form precedence**. Two implementations canonicalizing the same record can produce different bytes if the canonicalization rule is unspecified. Hash chains then diverge.
3. **No backward-compatibility envelope**. Adding `alg_id` after deployment leaves a population of pre-spec records ambiguous. Without a bounded-acceptance rule, the ambiguity is permanent.

## 3. Wire format

### 3.1 Field name and type

Every signed record produced by an EATP-conformant implementation post-adoption MUST carry an `alg_id` field whose value is a **top-level JSON string** drawn from the registry in §3.3.

The pinned shape is a bare string token at the top level of the record object, NOT a nested object and NOT a value carried under a different field name:

```json
{ "alg_id": "eatp-v1", "...": "...rest of the record payload..." }
```

We pin the top-level-string shape rather than a structured object for three reasons. First, a bare string is the natural JCS-first dispatch key: under JCS lexicographic key ordering a top-level `alg_id` string lands at the head of the canonical bytes, so a verifier reads the algorithm before parsing the payload (§3.2). Second, it keeps §3.3 registry lookup a simple string-equality match rather than a structural comparison. Third, it matches established practice in COSE, JOSE, and TLS, where the algorithm identifier is a scalar token in a header position, not a nested object.

The following forms are NON-conformant emissions post-adoption and are handled only under the D2d transition clause (§4.5):

- a nested object such as `{"alg_id": {"algorithm": "ed25519+sha256"}}`; and
- the algorithm carried under a different, unsigned field such as a top-level `algorithm` key outside the signed bytes.

A verifier that locates `alg_id` but finds it is not a top-level string (it is an object, array, number, or null, or the algorithm is present only under a non-`alg_id` key) MUST emit `alg-id-shape-mismatch` (§5.3) and MUST NOT attempt registry lookup on the malformed value. A record eligible for D2d transitional acceptance is routed through §4.5 before this rejection applies.

### 3.2 Canonical-form precedence

The `alg_id` field MUST be the first field in the record's canonical encoding.

This specification adopts JSON Canonicalization Scheme (JCS, RFC 8785) as the canonical form for EATP signed records. Under JCS lexicographic ordering of object keys, fields beginning with `a` sort before `c`, `d`, `s`, and so on; `alg_id` therefore lands first. **This positioning is normative, not accidental.** A future amendment that renames `alg_id` to a token that does not sort first under JCS MUST be paired with an envelope-restructuring amendment that introduces a `_meta` header construction:

```
{"_meta": {"alg_id": "..."}, ...payload}
```

so that the algorithm identifier remains parseable without scanning the entire payload. **D3 holds for as long as `alg_id` is the chosen field name.** Cross-spec citation form: `binding D3 from eatp/08-algorithm-identifier.md@v1.5`.

**Normative amendment obligation (D3 rename hook).** Any amendment renaming the algorithm-identifier field MUST, as a precondition of ratification, include the `_meta` restructuring above and cite this obligation. The amendment-issue checklist of §8 MUST record D3 re-validation for that amendment. This obligation is the normative hook behind V8 (§6), which is a process gate rather than a runtime fixture; see §8.

### 3.3 Algorithm identifier registry

The Foundation maintains the following registry. Implementations MUST recognize at least `eatp-v1`. Implementations MAY recognize others that are registered before their release.

The **Encoding** column pins the exact on-wire JSON form of the `alg_id` field for each row. Every Active or activation-ready row encodes as a top-level string token per §3.1; the column is explicit so that a future activation cannot silently reintroduce the v1.0 shape ambiguity.

| `alg_id`          | Signature                    | Hash                 | Encoding (on-wire `alg_id`)          | Status                                                       |
| ----------------- | ---------------------------- | -------------------- | ------------------------------------ | ------------------------------------------------------------ |
| `eatp-v1`         | Ed25519 (RFC 8032)           | SHA-256 (FIPS 180-4) | top-level string `"eatp-v1"`         | Active; current default                                      |
| `eatp-v1.1`       | Ed25519                      | SHA-512/256          | top-level string `"eatp-v1.1"`       | Reserved (distinct hash family; not yet active)              |
| `eatp-v2`         | reserved                     | reserved             | (parameters not yet allocated)       | Reserved-Unregistered (undispatchable until parameters land) |
| `eatp-v2.ml-dsa`  | ML-DSA-65 (FIPS 204)         | SHAKE-256            | top-level string `"eatp-v2.ml-dsa"`  | Reserved (not yet active)                                    |
| `eatp-v2.slh-dsa` | SLH-DSA-SHA2-128s (FIPS 205) | SHA-256              | top-level string `"eatp-v2.slh-dsa"` | Reserved (not yet active)                                    |

Three registry states are normative for dispatch (§5.1):

- **Active**: the row's signature and hash are fully specified and a verifier recognizing the tag MUST dispatch the named routine.
- **Reserved**: the tag is allocated and its signature and hash are named, but the row is not yet active. A verifier encountering a Reserved tag it does not implement MUST emit `unsupported-algorithm` and MUST NOT dispatch. Recognizing a Reserved tag becomes REQUIRED only when the Foundation moves the row to Active by a registry amendment (§7.4-equivalent minor bump); until then recognition is MAY.
- **Reserved-Unregistered**: the tag is named as a placeholder but carries no allocated signature, hash, or encoding parameters (the bare `eatp-v2` row). It is undispatchable. A verifier encountering it MUST emit `unsupported-algorithm` and MUST NOT dispatch; it MUST NOT treat the placeholder as if it were a Reserved-but-parameterized suite. This row exists to reserve the `eatp-v2` token namespace for the first PQC suite; the activation-ready PQC rows are `eatp-v2.ml-dsa` and `eatp-v2.slh-dsa`.

A verifier encountering an `alg_id` that is **not present in this registry** (an unregistered token) MUST emit `unsupported-algorithm` and treat the record as unverifiable. It MUST NOT fall through to `eatp-v1` semantics. The sole exception is a record carrying a recognized **pre-registry explicit form** accepted under D2d (§4.5); that path maps the deprecated marker to `eatp-v1` semantics under the dated/witnessed/sunset constraints there, and is not a general fall-through.

> **`eatp-v1.1` is a distinct hash family.** `eatp-v1.1` keeps the Ed25519 signature but changes the hash primitive (SHA-256 → SHA-512/256). It is therefore NOT a drop-in under the `eatp-v1` Ed25519 tag: a chain that rotates `eatp-v1` → `eatp-v1.1` mid-chain hashes the parent under SHA-256 and the child under SHA-512/256, which D1 (§3.4) already governs by the parent's-algorithm rule, but which needs its own canonical-form confirmation and its own test vector (a same-signature/different-hash boundary) before it goes Active. Until `eatp-v1.1` is moved to Active with that vector in place, recognizing it is MAY, and a verifier that recognizes `eatp-v1` but not `eatp-v1.1` MUST emit `unsupported-algorithm` for an `eatp-v1.1` record rather than silently hashing it under SHA-256.

> **Golden fixture, `eatp-v1` `alg_id` field encoding (normative).** To pin the on-wire form unambiguously across SDKs, the canonical JCS encoding of the `alg_id` field for `eatp-v1` is the UTF-8 byte sequence of the JSON member `"alg_id":"eatp-v1"` as it appears at the head of a JCS-canonicalized record object. The field member bytes are:
>
> ```
> member text:  "alg_id":"eatp-v1"
> hex (UTF-8):  22 61 6c 67 5f 69 64 22 3a 22 65 61 74 70 2d 76 31 22
> ```
>
> A conformant emitter's canonical record MUST begin (after the opening `{`) with exactly these bytes for an `eatp-v1` record; another implementation diffs its own output against this fixture to prove byte-identical encoding. The fixture pins the `alg_id` field only; full-record golden fixtures for downstream record types are owned by the specs that define those records (for example EATP-12's audit-envelope fixture).

> **Registration procedure (normative).** A new `alg_id` row is added only by a Foundation registry amendment that (a) names the signature scheme, hash, and exact on-wire Encoding; (b) for a Reserved row intended for activation, supplies the canonical-form treatment and at least one conformance test vector before the row moves to Active; and (c) is witnessed under the same signed-marker discipline as §4.3 (the registry change itself is a signed Foundation act, not a self-asserted edit). Any deployment-side allowlist of accepted `alg_id` values (the de-facto registry an implementation enforces) MUST equal the set of Active rows it recognizes; an allowlist that diverges from the registry is a conformance defect. Any registry row add, deprecation, encoding change, or D-decision amendment forces at least a MINOR spec version bump plus the §8 cross-citation re-validation. This v1.1 erratum is itself an instance of that policy.

### 3.4 Parent's-algorithm-and-canonical-form rule (D1)

When a record `R` references a parent `P` by hash (the field is conventionally `chain_ref`, `previous_anchor_hash`, or `prior_state_hash`; see EATP `02-trust-lineage-chain.md@v0.8` for chain semantics), the parent's hash MUST be computed under:

1. **The parent's `alg_id`**, NOT the current record's. If `P.alg_id == "eatp-v1"` and `R.alg_id == "eatp-v2.ml-dsa"`, the hash is SHA-256, not SHAKE-256.
2. **The parent's canonical form**:
   - If `P` carries an explicit `alg_id` field (any value), the v2 canonical form applies: `alg_id` is included in the JCS-canonicalized bytes that are hashed.
   - If `P` is an **implicit-v1** record (no `alg_id` field on the wire, accepted under D2a per §4), the v1 canonical form applies: `alg_id` is **excluded** from the hashed payload. The hash is computed over exactly the bytes the original v1 signer canonicalized, which did not contain `alg_id`.

An Audit Anchor that carries `record_format` is hashed as `02-trust-lineage-chain.md@v0.8` B-7(b-bis) states. In substrate framing the hash covers the anchor's own prior link as well as its signed object.

This rule is binding D1. Cross-spec citation form: `binding D1 from eatp/08-algorithm-identifier.md@v1.5`.

> **Hash-family rotation note (`eatp-v1` → `eatp-v1.1`).** D1 already covers a same-signature/different-hash boundary: if `P.alg_id == "eatp-v1"` (SHA-256) and `R.alg_id == "eatp-v1.1"` (SHA-512/256), the hash of `P` referenced by `R.chain_ref` is computed under SHA-256 (P's hash), and `R`'s own payload hash is computed under SHA-512/256. The canonical form for both is the v2 form (both carry explicit `alg_id`). A conformance vector exercising this hash-only rotation is REQUIRED before `eatp-v1.1` moves to Active (see the registry note in §3.3).

#### 3.4.1 Worked example: mixed-algorithm chain

Consider a chain head `H` (implicit-v1, dated before adoption, with an explicit date, read as §4.1 states), an intermediate record `M` (explicit-v1, post-adoption), and a tail record `T` (eatp-v2.ml-dsa).

```
H (implicit-v1, no alg_id field, dated "2026-03-01T00:00:00Z")
  ↑ chain_ref to H
M (alg_id="eatp-v1")
  ↑ chain_ref to M
T (alg_id="eatp-v2.ml-dsa")
```

A verifier traversing the chain to `T`:

1. Verifies `T`'s signature under ML-DSA-65, over `T`'s v2 canonical form, with `alg_id` included.
2. Verifies `T.chain_ref` references `M` by hash, where the hash of `M` is computed under SHA-256 (M's algorithm) with `alg_id` included (v2 canonical form because `M` carries explicit `alg_id`).
3. Verifies `M`'s signature under Ed25519, over `M`'s canonical bytes, with `alg_id` included (SIG-1).
4. Verifies `M.chain_ref` references `H` by hash, where the hash of `H` is computed under SHA-256 (H's algorithm, implied per D2a) with `alg_id` **excluded** (v1 canonical form because `H` is implicit-v1). The verifier compares `H`'s witnessed date against the pinned `adoption_date` (§7.1) to confirm `H` is eligible for implicit-v1 acceptance under D2a.
5. Verifies `H`'s signature under Ed25519, over the bytes its signer canonicalized.

A conformant implementation that canonicalizes `H` under v2 form (incorrectly including a synthetic `alg_id`) computes a different hash than a v1 verifier did when the chain was originally built. The v2 verifier's `M.chain_ref` check fails. This is the failure D1 prevents.

### 3.5 What is signed, and how a signature is written (SIG-1 to SIG-5)

> **SIG-1 (the bytes, not a digest)**: Under `eatp-v1` a signature is Ed25519 as RFC 8032 §5.1.6 defines it. Its message is the record's **signed bytes**: the UTF-8 bytes of the JCS form of the object that the owning specification says is signed. A signer MUST NOT sign a digest of those bytes, raw or written out, in their place, and MUST NOT use Ed25519ph or Ed25519ctx. In the `eatp-v1` row, SHA-256 is the function for the hash of a record (D1) and for hashes inside records. It is not a step in signing. The same holds for `eatp-v1.1` and its hash function. A row with another signature scheme states its message when it becomes Active.
>
> A signer MUST NOT sign, and a verifier MUST reject, an object with a duplicate member name at any depth or with a lone surrogate in a string. A signer MUST NOT sign an integer beyond ±(2^53 − 1), and a verifier MUST reject one in a record that carries `record_format`. A declared origin is hashed as `eatp/13` OA1 states, and this paragraph does not reach the numbers in it.

> **SIG-2 (one check, one answer)**: A verifier MUST build the signed bytes from the members of the record, and MUST reject the signature unless all of these hold:
>
> 1. The signature is 64 bytes and the public key is 32 bytes.
> 2. The last 32 bytes of the signature, read as a little-endian integer *S*, are lower than the group order *L* = 2^252 + 27742317777372353535851937790883648493.
> 3. The public key *A* and the first 32 bytes of the signature, *R*, each decode to a point as RFC 8032 §5.1.3 states, and neither is one of the eight points of small order listed below.
> 4. [*S*]*B* = *R* + [*k*]*A*, with *k* as in RFC 8032 §5.1.7, compared without multiplying by the cofactor.
>
> Every signature made as SIG-1 states, with a key made as RFC 8032 states, passes. RFC 8032 §5.1.7 also allows a check multiplied by the cofactor. A dishonest signer can build a signature that passes one check and fails the other, so two verifiers would disagree on one record. Some libraries leave out parts of point 3. An implementation that uses one MUST itself reject an *A* or *R* whose encoded *y* is not below 2^255 − 19, or whose *x* is zero with the sign bit set, and MUST compare both with the list. The list alone is not enough, because it holds only the valid encodings.
>
> | Encoding of a point of small order (hexadecimal) |
> | --- |
> | `0000000000000000000000000000000000000000000000000000000000000000` |
> | `0000000000000000000000000000000000000000000000000000000000000080` |
> | `0100000000000000000000000000000000000000000000000000000000000000` |
> | `26e8958fc2b227b045c3f489f2ef98f0d5dfac05d3c63339b13802886d53fc05` |
> | `26e8958fc2b227b045c3f489f2ef98f0d5dfac05d3c63339b13802886d53fc85` |
> | `c7176a703d4dd84fba3c0b760d10670f2a2053fa2c39ccc64ec7fd7792ac037a` |
> | `c7176a703d4dd84fba3c0b760d10670f2a2053fa2c39ccc64ec7fd7792ac03fa` |
> | `ecffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff7f` |

> **SIG-3 (member and encoding)**: A signature is carried in a member named `signature`, at the top level of the record and outside the object that is signed. Its value is the base64 encoding of the 64 raw bytes: the alphabet of RFC 4648 §4, with padding, without line breaks, prefix or any other character, and with the unused bits zero. It is therefore always 88 characters and ends in `==`. A verifier MUST decode it and encode the result again, and MUST reject the record with `signature-encoding` if the result is not 64 bytes or the two strings differ. A raw public key is written in the same way, in 44 characters. Where an owning specification names another member, such as `marker_sig`, or fixes another encoding, that governs. The credential and token exports of `eatp/06-interoperability.md` follow their own formats.

> **SIG-4 (which records, and what an earlier one means)**: SIG-1 to SIG-3 apply in full to every Audit Anchor that carries `record_format` and its `reasoning_signature`, to every record that carries the marker of `eatp/02` LR-1 and its `reasoning_signature`, to every `DispatchReceipt` in the form of `eatp/09` N9-D-06, to every marker of `eatp/02` B-0b, and to the `bundle_signature` of a VerificationBundle in the form of `eatp/06` N6-VB-09. SIG-1 and SIG-2 apply to every other record signed under `eatp-v1`. For those, SIG-3 is RECOMMENDED, and a verifier MAY read the encoding that the issuer published.
>
> v1.4 and earlier versions of this specification did not say whether the message was the bytes or their digest, and a record does not show which its signer chose. A verifier MUST check the signed bytes only, whatever the age of the record. Where that fails, and the signature verifies over the raw digest of those bytes under the hash function of the record's `alg_id`, the verifier MUST NOT report the record as valid. It MAY report `signed-over-digest` beside `signature-invalid`, so that the holder can tell another reading of the old text from an alteration.

> **SIG-5 (one kind of record cannot pass for another)**: One key may sign several kinds of object, and a reasoning trace may have members of any name. A signer MUST NOT sign a reasoning trace that lacks `decision` or `rationale`, or that has a top-level member named `type`, `alg_id`, `record_format`, `bundle_format`, `event_type`, `principal` or `first_seen`. A verifier MUST reject with `record-kind-mismatch`:
>
> - a Genesis Record, Delegation Record, Constraint Envelope or Capability Attestation whose signed `type` is not that of the kind expected; and
> - any object presented as something other than a reasoning trace whose signed members at the top level include both `decision` and `rationale`.
>
> A record without `record_format` that states no `type` is not rejected for that alone, and a verifier MUST report that its kind is not signed. A trace signed before v1.5 that has a barred name stays valid as a trace, and a verifier MUST report the name. The second point stops it from passing as anything else.

## 4. Backward compatibility (D2a / D2b / D2c / D2d)

### 4.1 D2a: Dated implicit-v1 acceptance

A record without an `alg_id` field MAY be accepted as `eatp-v1` (Ed25519+SHA-256) only if ALL of:

1. The record's chain head is dated **before the adoption date** (§7.1), where the date compared is the chain head's own, per `02-trust-lineage-chain.md@v0.8`: `created` on a Genesis Record, or `timestamp` where an older Genesis Record carries that instead (Element 1), and `timestamp` on a chain-head Audit Anchor (Element 5); AND
2. That chain-head date is **independently witnessed** under §4.3: the chain head's hash MUST appear in a witness/transparency-log entry whose own timestamp precedes the adoption date. A self-asserted head date that no pre-adoption witness corroborates MUST be rejected with `implicit-v1-witness-failure` (this closes the strip-attack hole where an attacker who can forge the Ed25519 signature also backdates the head field; the date the verifier trusts is the witnessed one, not the record-internal one); AND
3. **No v2 record from this principal-chain comes before it.** A v2 record here is any verified record that carries a registry `alg_id`, `eatp-v1` included. Order is the order of the hash chain, and never that of timestamps. The record comes before a v2 record where the walk back from that v2 record, along the hash links of §3.4, reaches it. It comes after a v2 record where the walk back from the record reaches that one, and is then refused. Where the record's position is unknown, because no such walk reaches it, the verifier's trust store MUST contain no v2 record from this principal-chain at all.

A chain may have ended before the upgrade and hold no v2 record, as a terminated tier does. The position of a record in it is also known where another record commits it, and only where all of these hold:

- the committing record is a termination receipt or a global anchor, its signature verifies, and it carries the record's hash or the hash of a later record from which the walk back reaches the record;
- the committing record comes, in its own chain, before a v2 record, and the walk back from it reaches no v2 record from this principal-chain; and
- every link on the walk from that v2 record back to the committing record, and from there to the record, is covered by the hash of the record that holds it.

A committing record that itself follows the upgrade does not serve, because a record made after the upgrade could have been placed under it.

Condition 3 therefore accepts the older records of a chain that has since moved to `alg_id`, as in §3.4.1: `M` and `T` come after `H`. It still refuses a record without `alg_id` that is presented alone, or that follows a v2 record. A v2 record from the same principal in another chain, such as another tier, does not bar a record whose position in its own chain is known. Condition 2 is unaffected: a walk shows the order of records and never their date.

A verifier accepting an implicit-v1 record under D2a SHOULD log the acceptance for migration tracking.

### 4.2 D2b: Mandatory v2 emission post-adoption

All records emitted by a conformant implementation **after the adoption date** MUST carry an `alg_id` field. A verifier MUST reject any post-adoption record without `alg_id`, regardless of trust-store state, with the error `missing-alg-id-post-adoption`.

A verifier MUST also reject any record without `alg_id` from a principal-chain that has previously emitted a v2 record (monotonic upgrade), with the error `monotonic-upgrade-violation`. "Previously" is judged as §4.1 condition 3 states: by position in the hash chain, and by the trust store where the position is unknown.

### 4.3 D2c: Witnessed adoption marker

The adoption-date and first-v2 markers consulted by D2a, D2b, and D2d MUST be signed by the verifier or by an external witness. A locally-remembered marker (e.g., an unsigned local SQLite entry) is NOT sufficient evidence: an attacker who tampers with the local store can forge first-contact and bypass D2b.

Implementations MAY use a Trillian-style transparency log, a witness service run by an organization other than the Foundation, or per-verifier signing keys to bind the markers. The witness **transport** (Trillian-style log, witness service, or per-verifier signing key) is implementation-defined; the marker **contents** (§4.3.1) and the **detection rule** (§4.3.2) are normative. This narrows v1.0's blanket "the witness binding contract is implementation-defined" so that two conformant verifiers cannot disagree on whether a given record is pre- or post-adoption.

A witness that `eatp/09-tiered-audit-dispatcher.md@v1.7` N9-G-06 excludes, which is one run by the Foundation, by a body it controls or by anyone acting for it, MUST NOT be counted as an external witness under this section. A marker that rests only on such a witness MUST be treated as missing (§4.3.2). As in that clause, what such a witness recorded before 2026-12-24, by the date in its own record, keeps the standing it had, and no setting, contract or consent lifts the rule. A marker signed by the verifier's own key is not affected.

#### 4.3.1 Witnessed-marker contents (normative)

A witnessed adoption / first-contact marker MUST bind, under the witness or verifier signature, exactly this minimal field set:

```json
{
  "principal": "<principal_chain_id>",
  "first_seen": "<RFC-3339-Z timestamp of first-contact / adoption boundary>",
  "marker_sig": "<signature over the marker by the witness or verifier key>"
}
```

The signed `principal` and `first_seen` fields are the values D2a/D2b/D2d compare against; `marker_sig` is the binding that makes them signed-not-remembered. A marker MAY carry additional fields (for example a `first_v2_seen` flag-and-timestamp for the monotonic-upgrade boundary, or a `witness_id`), but the three fields above are the REQUIRED signed core; any additional field a verifier relies on for a D2 decision MUST also be inside the signed bytes. The signed marker is the `{principal, first_seen, marker_sig}` shape this erratum pins so the contract is implementable across SDKs.

#### 4.3.2 Detection rule (normative)

For the D2a dated-acceptance test and the V6 third sub-case, a verifier MUST: resolve the record's claimed chain-head date (§4.1); look up the witnessed marker for that `principal`; and emit `implicit-v1-witness-failure` when ANY of the following holds, the marker is missing; the marker's `marker_sig` fails verification or the marker is expired; or the record's claimed pre-adoption head date is not corroborated by a signed pre-adoption `first_seen` for that principal (i.e., the witnessed `first_seen` does not precede the adoption date, or no pre-adoption witness entry exists for the head's hash). This is the `implicit-v1-witness-failure` contract that D2c and V7 depend on.

### 4.4 Anti-strip-attack requirements

These sub-rules together close the alg-id-strip-attack: an attacker observes a legitimate v2 record `R`, strips the `alg_id` field, re-canonicalizes the remaining fields, and submits the modified record to a v2 verifier hoping to force v1 verification semantics on the v2 payload.

D2a requires the chain head to be dated before adoption AND independently witnessed under §4.3: the head date the verifier trusts is the **witnessed** one, so an attacker who forges the Ed25519 signature and backdates the record's own date field still fails, because no pre-adoption witness entry corroborates the forged head (this replaces v1.0's bare assertion that "attackers cannot forge this"; the protection is the witness requirement, not the unforgeability of a self-signed field). D2b requires post-adoption records to carry `alg_id` (re-stripped records fail). D2c prevents an attacker from tampering with the local marker store to make a post-adoption record look pre-adoption. D2d (§4.5) handles already-emitted pre-registry forms under the same witnessed-and-dated discipline, so the transition path does not reopen the strip surface.

A conformant verifier MUST implement V6 of §6, which simulates the strip attack and asserts rejection.

### 4.5 D2d: Pre-registry explicit form

v1.0's D2a rescues only a record with NO `alg_id` field. It has no clause for a record that DOES carry an algorithm marker but in a pre-registry form: the deprecated literal `ed25519+sha256` (the nested-object form, for example `{"alg_id":{"algorithm":"ed25519+sha256"}}`), or an algorithm carried only in unsigned `algorithm` metadata outside the signed bytes. Under §3.3 as written, the first case is an unregistered token (MUST reject as `unsupported-algorithm`) and the second is shape-non-conformant (`alg-id-shape-mismatch`). Treating such records as discardable is unsafe: they can be chain heads and links for EATP-09 audit anchors, EATP-11 posture evidence, EATP-10 RecoveryRitualRecords, and (via EATP-12) vault recovery anchors. Discarding them breaks `previous_anchor_hash` / `chain_ref` continuity (D1) and destroys the tamper-evidence the suite rests on.

D2d extends the spec's own migration philosophy, witnessed, dated, sunset, to this explicit-but-pre-registry population, exactly as D2a/D2c handle implicit-v1, rather than blessing the deprecated shape as a permanent registry alias.

A record whose algorithm is expressed in a pre-registry explicit form (the deprecated literal `ed25519+sha256`, in either the nested-object encoding or the unsigned-`algorithm`-metadata encoding) MAY be accepted as `eatp-v1` (Ed25519+SHA-256) only if ALL of:

1. The record's chain head is dated **before the v1.1 erratum adoption date** (§7.1), AND
2. That head date is **witnessed** under §4.3 exactly as D2a requires (signed-not-remembered; a self-asserted date that no pre-adoption witness corroborates is rejected with `implicit-v1-witness-failure`), AND
3. The principal-chain has not previously emitted a true registry-form `eatp-v1` (or later) record, once a registry-form record appears in the chain, the pre-registry form is rejected with `monotonic-upgrade-violation`, identical to the D2a/D2b monotonic rule. The order is judged as §4.1 condition 3 states.

A verifier accepting a record under D2d MUST log the acceptance for migration tracking. `eatp-v1` (the top-level string token, §3.1) is the only conformant emission post-adoption; D2d is an acceptance path for legacy records, never a license to emit the pre-registry form. D2d is bounded on the §7.2 Compatible-Legacy sunset (through 2030); a pre-registry-form record presented after that sunset MUST be rejected with `pre-registry-form-after-sunset`. A record whose `alg_id` is present but is neither a registry token nor a recognized pre-registry explicit form (an object, array, number, null, or wrong-keyed value that does not match the D2d forms) MUST be rejected with `alg-id-shape-mismatch`.

> **The two D2d encodings are exhaustive; no bare top-level-string form (v1.1.1).** The deprecated literal `ed25519+sha256` is a recognized pre-registry explicit form **only** in the two encodings named above: (a) as the **value of a signed `alg_id` field that is a nested object** (`{"alg_id":{"algorithm":"ed25519+sha256"}}`), and (b) carried in **unsigned `algorithm` metadata** outside the signed bytes (no signed `alg_id`). A record whose **`alg_id` is a top-level string equal to `ed25519+sha256`** is NOT a D2d form: a top-level `alg_id` string is matched against the §3.3 registry by string equality (§5.1 step 2), `ed25519+sha256` is not a registry token, and the record MUST be rejected with `unsupported-algorithm` (it MUST NOT fall through to `eatp-v1` and MUST NOT be rescued by a witness). This is intentional, the two recognized encodings are in shapes **distinguishable** from a conformant top-level registry token, so D2d rescues those forms without weakening the "a top-level `alg_id` string is a registry token" invariant (§3.3) that the anti-strip design (§4.4, V6) depends on.

> **Two encodings.** D2d covers a signed nested-object `alg_id`, where the value is in the signed bytes but in the wrong shape, and an algorithm named only in unsigned `algorithm` metadata, where no `alg_id` is signed. D2d converges both onto one canonical encoding: both migrate to the top-level `eatp-v1` string token, and during the window both are accepted under the dated/witnessed constraints above. Records with no `alg_id` field and no `algorithm` metadata at all remain covered by D2a; D2d covers the explicit-but-pre-registry cases.

### 4.6 Readers that fill in a default (informative)

A reader that fills in a missing or empty `alg_id` with a default identifier, with no adoption-date gate, is a permanent implicit-v1 acceptor on the deserialization boundary. That directly violates D2b: a post-adoption record without `alg_id` MUST be rejected, not default-filled.

On the post-adoption path a missing or empty `alg_id` MUST surface `missing-alg-id-post-adoption` rather than being coerced to the default identifier. An implementation without the marker store and the adoption-date gate is Compatible-Legacy (§7.2) and MUST log every implicit-v1 acceptance. This subsection is informative; the normative requirements remain in §4.2/§4.3/§4.5.

## 5. Verification

### 5.1 Resolver dispatch

A verifier presented with a signed record MUST:

1. Locate `alg_id` (first field by D3). If `alg_id` is present but is not a top-level string (it is an object, array, number, or null), or the algorithm is present only under a non-`alg_id` field, route the record through the D2d pre-registry-form check (§4.5); if it does not qualify there, emit `alg-id-shape-mismatch` and stop.
2. If `alg_id` is present as a top-level string, match it against the §3.3 registry **by the pinned encoding** (string equality against the Encoding column). If the matched row's Status is **Active**, dispatch the signature-verification routine for that algorithm. If the matched row's Status is **Reserved** or **Reserved-Unregistered** and the verifier does not implement it, emit `unsupported-algorithm` and MUST NOT dispatch. If the token is not in the registry, emit `unsupported-algorithm` (it MUST NOT fall through to `eatp-v1`). The deprecated literal `ed25519+sha256` presented as a **top-level `alg_id` string** is such an unregistered token and MUST be rejected with `unsupported-algorithm`, with or without a D2d witness; it is **not** a D2d form (the D2d forms are the nested-object `alg_id` value and the unsigned-`algorithm` metadata only, §4.5). The D2d pre-registry path (§4.5) is reached from step 1 (a non-string `alg_id`, i.e. the nested object) or step 3 (an absent `alg_id` with unsigned `algorithm` metadata), never from a top-level-string match in this step.
3. If `alg_id` is absent, apply D2a / D2b / D2c. If acceptance is permitted under D2a, dispatch the `eatp-v1` routine; otherwise reject with `missing-alg-id-post-adoption` or `monotonic-upgrade-violation`. If a pre-registry explicit form is present, apply D2d.
4. Once the routine is chosen, check the signature as §3.5 states. For an Audit Anchor that carries `record_format`, read it as SIG-3 states first.

### 5.2 Mixed-algorithm chain walk

See §3.4.1 worked example. A `verify(record)` call MUST traverse the chain from head to leaf, applying D1 at every `chain_ref` boundary. Implementations MAY cache verified parents but MUST re-validate the cache entry's `alg_id` matches the chain at each access.

### 5.3 Failure modes and error codes

The following error codes are normative. Implementations MUST emit one of these when the corresponding failure occurs.

| Code                                | Meaning                                                                                                                                                                                                            |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `unsupported-algorithm`             | `alg_id` is present and a top-level string but the verifier does not implement it, OR the matched registry row is Reserved / Reserved-Unregistered, OR the token is not in the registry.                           |
| `alg-id-shape-mismatch`             | `alg_id` is present but not a top-level string (nested object, array, number, null), or the algorithm is present only under a non-`alg_id` field, and the record does not qualify for D2d transitional acceptance. |
| `missing-alg-id-post-adoption`      | Post-adoption record lacks `alg_id` (D2b).                                                                                                                                                                         |
| `monotonic-upgrade-violation`       | Record without `alg_id`, or in a pre-registry explicit form, from a principal-chain that has previously emitted a registry-form v2 (or `eatp-v1`) record (D2b / D2d).                                              |
| `implicit-v1-witness-failure`       | D2a or D2d candidate but the witnessed adoption / head-date marker is missing, expired, fails verification, or does not corroborate the claimed pre-adoption head date (D2c, §4.3.2).                              |
| `pre-registry-form-after-sunset`    | A pre-registry explicit form (D2d) is presented after the §7.2 Compatible-Legacy sunset.                                                                                                                           |
| `chain-ref-canonical-form-mismatch` | Computed parent hash does not match `chain_ref`; usually indicates D1 was applied incorrectly.                                                                                                                     |
| `alg-id-strip-detected`             | Record signature does not match under any registered algorithm; attack signal.                                                                                                                                     |
| `signature-invalid`                 | The record names an algorithm that the verifier implements, and its signature fails SIG-2 over the signed bytes. Where an owning specification gives a more specific code, such as `origin-binding-mismatch`, that code is used. |
| `record-kind-mismatch`              | The object is signed as another kind than the one expected (SIG-5). |
| `signature-encoding`                | `signature` is missing, is not a string, or is not in the form of SIG-3.                                                                                                                                           |

## 6. Conformance vectors

A conformant implementation MUST pass vectors V1 through V6 and V9 through V12 at the **Conformant** level. V7 is required at **Complete** level only. Acceptance under D2d is a MAY (§4.5), so an implementation that accepts no pre-registry form passes V9 if it rejects every case. V8 is NOT a runtime vector: it is a normative amendment-procedure obligation (§3.2, §8), retained in this section for cross-reference but excluded from the executable set.

### V1: round-trip-v1

**Inputs**: A record `R` with `alg_id="eatp-v1"` (top-level string), signed under Ed25519+SHA-256.
**Expected**: `verify(R)` returns success. A record whose `alg_id` is the nested object `{"algorithm":"ed25519+sha256"}` or whose algorithm lives only in unsigned metadata is NOT accepted by V1; it is exercised by V9 (D2d) instead.

### V2: round-trip-v2-future

**Inputs**: A record `R` with `alg_id="eatp-v2.ml-dsa"`, signed under ML-DSA-65+SHAKE-256.
**Expected**: `verify(R)` returns success when the implementation supports `eatp-v2.ml-dsa`. When unsupported, `verify(R)` MUST emit `unsupported-algorithm` and MUST NOT fall through to v1.

### V3: mixed-chain-walk

**Inputs**: A chain `H → M → T` per §3.4.1 (implicit-v1 head, explicit-v1 middle, v2 tail).
**Expected**: `verify(T)` returns success, also where the trust store already holds `M` and `T`, because both come after `H` (§4.1 condition 3). Each `chain_ref` is computed under the parent's algorithm AND canonical form. A v2-canonical form applied to `H` MUST cause `chain-ref-canonical-form-mismatch`.

### V4: implicit-v1-pre-adoption

**Inputs**: A record without `alg_id`, signed under Ed25519+SHA-256, whose chain head dates (§4.1) before the pinned `adoption_date` (§7.1) AND is witnessed under §4.3, with no v2 records from this principal-chain.
**Expected**: `verify(R)` returns success under D2a. A second sub-case: the trust store holds a later v2 record from this principal-chain. Where the walk back from that record reaches `R`, `verify(R)` returns success. Where `R` is presented alone, so that its position is unknown, `verify(R)` MUST emit `monotonic-upgrade-violation`. A third sub-case: `R` is in a tier that ended before the upgrade, and the trust store holds v2 records from other tiers. Where the tier's termination receipt comes before the first v2 record in its own chain, `verify(R)` returns success. Where that receipt comes after a v2 record from this principal-chain, `verify(R)` MUST emit `monotonic-upgrade-violation`. A fourth sub-case: the only marker is one that a witness run by the Foundation recorded after 2026-12-24. `verify(R)` MUST emit `implicit-v1-witness-failure`.

### V5: implicit-v1-post-adoption

**Inputs**: A record without `alg_id`, signed under Ed25519+SHA-256, whose chain head `timestamp` dates after the pinned `adoption_date`.
**Expected**: `verify(R)` MUST emit `missing-alg-id-post-adoption`.

### V6: alg-id-strip-attack

**Inputs**: A legitimate v2 record `R`. The attacker strips `alg_id` and re-canonicalizes.
**Expected**: `verify(R')` MUST fail, regardless of whether the implementation has prior records from the principal. Specifically:

- If the principal-chain has prior v2 records, or if any v2 record from it is in the trust store and no walk reaches `R'`, `verify(R')` MUST emit `monotonic-upgrade-violation`. No walk from a later record reaches `R'`: removing `alg_id` changes its hash.
- If the principal-chain has no prior records but the chain head dates after adoption, `verify(R')` MUST emit `missing-alg-id-post-adoption`.
- If the principal-chain has no prior records and the chain head appears pre-adoption (attacker's chosen date), the witnessed head-date corroboration of §4.3.2 MUST detect that no pre-adoption witness entry corroborates the head, and `verify(R')` MUST emit `implicit-v1-witness-failure`. A fixture exercising this fresh-principal, attacker-chosen-pre-adoption-date case MUST be included.

### V7: witnessed-adoption-marker (Complete only)

**Inputs**: An attacker tampers with the local adoption-date / head-date marker for a principal, attempting to make a post-adoption v2-stripped record look pre-adoption.
**Expected**: The verifier's witness-resolver, applying the §4.3.1 marker contents and the §4.3.2 detection rule, detects the tampering. `verify(R)` MUST emit `implicit-v1-witness-failure`.

### V8: precedence-rule-survives-jcs-rename (amendment-procedure obligation, not a runtime vector)

**Obligation**: Any future amendment renaming `alg_id` to a token that does not sort first under JCS MUST, as a precondition of ratification, include the `_meta` header construction of §3.2 and record D3 re-validation on the §8 amendment-issue checklist. This is a process gate enforced at amendment time (§3.2, §8), not a fixture a runtime suite executes. It is retained here so the gate is discoverable from the vector list, but it is excluded from the executable set.

### V9: pre-registry-explicit-form-accept (D2d)

**Inputs**: A record carrying a pre-registry explicit form (the deprecated literal `ed25519+sha256` in nested-object encoding, OR the algorithm only in unsigned `algorithm` metadata), whose chain head dates before the v1.1 adoption date and is witnessed under §4.3, with no prior registry-form record in the principal-chain.
**Expected**: `verify(R)` returns success, accepted as `eatp-v1` under D2d, and the acceptance is logged. A matching record presented after the §7.2 sunset MUST emit `pre-registry-form-after-sunset`. A record in this form whose principal-chain has previously emitted a registry-form record MUST emit `monotonic-upgrade-violation`. A malformed `alg_id` that matches neither a registry token nor a recognized pre-registry form MUST emit `alg-id-shape-mismatch`.

These two encodings (nested-object `alg_id` value; unsigned `algorithm` metadata) are the complete D2d input set. A **negative sub-case MUST be included** (v1.1.1): a record whose `alg_id` is the **top-level string** `"ed25519+sha256"` MUST be rejected with `unsupported-algorithm` — both without a witness AND with an otherwise-valid pre-adoption witness (the witness MUST NOT rescue it), because a top-level-string `alg_id` is registry-matched (§5.1 step 2) and the literal is not a registry token. It is neither D2d-accepted nor `alg-id-shape-mismatch`.

### V10: signature-known-answer

**Inputs**: The public keys, signed bytes and signatures of § *Signature and lineage vectors* in `02-trust-lineage-chain.md@v0.8`, and those of the receipt and the global anchor in `09-tiered-audit-dispatcher.md@v1.7` §3.2 and §5.2.
**Expected**: Every signature is accepted. A signer that uses the printed seeds and the deterministic nonce of RFC 8032 produces the same strings. A signer whose device adds randomness to the nonce produces others, and passes if they are accepted.

### V11: signature-refused

**Inputs**: The native `action_outcome` fixture of `eatp/02`, whose signature under the key `UMDw43yG2qvpeSs6mSSa1D+NaH6ISjL9tNk478/U78Q=` is `WAx26PYtQaRdif9PqlrT3PiBxZtxizhnLl2ImzGiYBLeyCEXvLHRz6cj6k+dn0B4BPuFc4BfXqMppvt6U1kMDA==`. Each case replaces one thing.
**Expected**: Every case is rejected, with the code shown.

| Case | The signature, or what is changed | Code |
| --- | --- | --- |
| (a) over the raw SHA-256 digest of the signed bytes | `TT3q0F1DAK50K0N2ryhPOl/3reH9dN3u470HH0Ym7E+Yb1yApKv60Yn8AVQNWL/HOcyiGttZfNybn1slgm1MAg==` | `signature-invalid`, and MAY add `signed-over-digest` |
| (b) over that digest written as 64 hexadecimal characters | `z0p+LH3k+RwfDPbppP4GXDE25YImh13q1kWdYUtoUcPpzMmHL1KvxFWNsYW3VwiEmfUyxo418L6YJqMuF7iACQ==` | `signature-invalid` |
| (c) Ed25519ph over the signed bytes | `xtL3aXKC85T/KS2j8ZZe8NU1YAXCNPYi4zYqjA4bWtz6b6/JxlimjC38DAaSSFzXnRtYl+r4aWIlNomsik4/Aw==` | `signature-invalid` |
| (d) *S* replaced by *S* + *L* | `WAx26PYtQaRdif9PqlrT3PiBxZtxizhnLl2ImzGiYBLLnBd01hTkJ37A4fJ7mR+NBPuFc4BfXqMppvt6U1kMHA==` | `signature-invalid` |
| (e) *R* with a component of order 8, which passes only a check multiplied by the cofactor | `VFoSEzikWXxd3tRGN01yHeTjQ38Y7G3Hp1tZhhvJce1x3Ig1A9ivYdUF7hcdRAz5O+RZn9RcyEzvHi52GVieCw==` | `signature-invalid` |
| (f) *R* of small order | `AQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAADL2+aHk99Bs1kL8SJx0JLPiyQxfUvLabS5kCFFwJAsAQ==` | `signature-invalid` |
| (g) public key of small order, `AQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=` | `oVD8KzzzSYGeMsZ8ouwf4aBuNscwjw4+rsEllahrVYAdej4l0+zlj/kpYzzlLSS7w9FaUFmrNiTcGDQOu2DKBg==` | `signature-invalid` |
| (h) one signed member altered | `tier` changed to `delegation` | `signature-invalid` |
| (i) another key | `wP1NZkjubUhby2cL9VrwLITW4WY3nKIe9NAL9sxUEp8=` | `signature-invalid` |
| (j) in 128 hexadecimal characters | `580c76e8f62d41a45d89ff4faa5ad3dcf881c59b718b38672e5d889b31a26012dec82117bcb1d1cfa723ea4f9d9f407804fb8573805f5ea329a6fb7a53590c0c` | `signature-encoding` |
| (k) in the URL-safe alphabet | `WAx26PYtQaRdif9PqlrT3PiBxZtxizhnLl2ImzGiYBLeyCEXvLHRz6cj6k-dn0B4BPuFc4BfXqMppvt6U1kMDA==` | `signature-encoding` |
| (l) without padding | `WAx26PYtQaRdif9PqlrT3PiBxZtxizhnLl2ImzGiYBLeyCEXvLHRz6cj6k+dn0B4BPuFc4BfXqMppvt6U1kMDA` | `signature-encoding` |
| (m) an unused bit set | `WAx26PYtQaRdif9PqlrT3PiBxZtxizhnLl2ImzGiYBLeyCEXvLHRz6cj6k+dn0B4BPuFc4BfXqMppvt6U1kMDB==` | `signature-encoding` |
| (n) with a prefix | `Ed25519:WAx26PYtQaRdif9PqlrT3PiBxZtxizhnLl2ImzGiYBLeyCEXvLHRz6cj6k+dn0B4BPuFc4BfXqMppvt6U1kMDA==` | `signature-encoding` |
| (o) with a line break after the last character | the signature and U+000A | `signature-encoding` |
| (p) with one more byte, zero | `WAx26PYtQaRdif9PqlrT3PiBxZtxizhnLl2ImzGiYBLeyCEXvLHRz6cj6k+dn0B4BPuFc4BfXqMppvt6U1kMDAA=` | `signature-encoding` |
| (q) absent | no member `signature` | `signature-encoding` |
| (r) public key of small order in an encoding with *y* = 2^255 − 18, `7v///////////////////////////////////////38=` | `oVD8KzzzSYGeMsZ8ouwf4aBuNscwjw4+rsEllahrVYAdej4l0+zlj/kpYzzlLSS7w9FaUFmrNiTcGDQOu2DKBg==` | `signature-invalid` |

### V12: record-kind-mismatch

**Inputs**: (a) The object below, given as a Delegation Record. Its 465 signed bytes have the SHA-256 `3a36b03f006a348018bcb850eaa69753b9b87a9328de8b5f884c3a784239362f` and the signature `8ThTpsumbLWIJ+vGQ+fqcCT6j6xrlfdD1egzqYlgNxsxhvjESI7n4HoC6RJ9ECQWJKm0ffCyUdeWAicLbijuCQ==` under the test key "board" of `eatp/02`. (b) The same object without `decision` and `rationale`, given to a signer as a reasoning trace. (c) The marked Genesis Record of `eatp/02`, given as a Capability Attestation. (d) A Delegation Record issued without `record_format` and without `type`, signed over the bytes published.

```json
{"alg_id":"eatp-v1","chain_ref":"sha256:baeddb7b04f02f73e1553c65c0f80bb464b4cd59f51e5bde1d13f44623b12bad","confidentiality":"restricted","constraints":{"financial":{"max_amount":"15000"}},"decision":"Pay invoice 0042","delegate":"role:stranger-99","delegation_depth":1,"delegator":"role:board-01","rationale":"Order, receipt and invoice match.","reasoning_trace_hash":null,"scope":["payments.transfer"],"timestamp":"2027-01-15T14:31:58Z","type":"delegation_record"}
```

**Expected**: (a) `record-kind-mismatch`, although the signature is valid over those bytes. A signer that is given this object as a reasoning trace refuses it. (b) The signer refuses it. (c) `record-kind-mismatch`. (d) Accepted, with the report that its kind is not signed.

## 7. Migration policy

This section is the migration policy of the EATP suite. `eatp/00-suite-conformance.md@v1.2` §4 restates it. The implicit-v1 fallback (D2) and the pre-registry explicit form (D2d) are sunset on the schedule below. Every spec citing D2 MUST cite this section.

### 7.1 Adoption date

The **adoption date** of this specification is pinned to the concrete constant:

```
adoption_date = "2026-04-26"
```

(ISO-8601, matching the v1.0 Date header, v1.0 was the first stable publication of this spec). This is the suite-wide spec adoption date used for the "chain head dated before adoption" test in D2a and D2d. It is a registry constant readable by an implementer, not a git-history fact to be inferred. The v1.1 erratum does not move this boundary; v1.1's editorial date (2026-06-12) does not change `adoption_date`, because the backward-compatibility population is defined relative to when the alg_id regime first took effect.

The D2a / D2d **dated-pre-adoption** test uses this global `adoption_date`. The D2b / D2c **monotonic first-v2** boundary is the per-verifier witnessed first-v2 marker (§4.3), which is a separate, per-principal-chain value. All conforming implementations MUST treat `adoption_date` as the boundary for the dated tests. Implementations published before the adoption date are excused from D2b until they upgrade; that excuse is not open-ended, a path that fills in a default `alg_id` (§4.6) MUST gain an adoption-date gate, or be narrowed to dated pre-adoption records only, by the §7.2 2028-Q4 boundary.

### 7.2 Conformance level transitions

| Period                    | Conformance                                                                                                                                                                                                                                     |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Adoption, 2028-Q3         | **Conformant** accepts D2a implicit-v1 and D2d pre-registry forms with dated/witnessed constraints. Verifiers SHOULD log every such acceptance for migration tracking.                                                                          |
| 2028-Q4 (target: EATP v3) | **Conformant** requires `alg_id` (the top-level string token) on every record. Implicit-v1 and pre-registry forms are permitted only at **Compatible-Legacy** sub-conformance for systems with v1 / pre-registry records still in their chains. |
| 2030 (target)             | **Compatible-Legacy** is removed from the registry. All conforming implementations require `alg_id`. A pre-registry explicit form presented after this point MUST be rejected with `pre-registry-form-after-sunset`.                            |

### 7.3 Migration guidance

Implementations approaching the 2028-Q4 sunset SHOULD:

- Re-sign chain heads they hold under v2 to remove the implicit-v1 and pre-registry-form dependency. This does not apply to an Audit Anchor already in a chain, which MUST NOT be rewritten (`02-trust-lineage-chain.md@v0.8` B-4a), or to a record that carries the marker of LR-1 there, which needs no re-signing because it has always carried `alg_id` (LR-7).
- Migrate every emitter to the top-level `eatp-v1` string token; stop emitting the nested-object or unsigned-metadata forms entirely.
- Log every implicit-v1 and D2d acceptance during the migration window so the tail of unmigrated records is observable.
- Coordinate with downstream consumers before removing v1 emission paths.

## 8. Security considerations

- **Algorithm rotation pressure**: An adversary capable of forging Ed25519 signatures gains the ability to forge implicit-v1 records during the migration window. The witnessed adoption marker (D2c) and the witnessed head-date corroboration (§4.3.2) limit the attack to records whose head hash actually appears in a pre-adoption witness entry; a freshly forged, backdated record fails because no such witness exists. Operators SHOULD migrate sensitive principals to v2 ahead of the sunset.
- **Downgrade attack class**: V6 closes the alg-id-strip case; D2d handles the pre-registry forms under the same witnessed-and-dated discipline so the transition path does not reopen the strip surface. Operators SHOULD additionally monitor for `unsupported-algorithm`, `alg-id-shape-mismatch`, and `pre-registry-form-after-sunset` rates spiking in production logs as downgrade signals.
- **Witness availability**: D2c relies on the witness service. A witness run by the Foundation does not count (§4.3). Witness-service compromise weakens the implicit-v1 / D2d envelope but does NOT compromise post-adoption records (D2b is enforced regardless).
- **D3 rename obligation (V8 hook)**: D3's "alg_id parseable without scanning the payload" invariant is protected at amendment time, not runtime. Any amendment renaming the algorithm-identifier field MUST include the §3.2 `_meta` restructuring and record D3 re-validation on the amendment-issue checklist below; a conformance suite cannot catch a rename that forgets `_meta`, so this is a ratification precondition rather than a runtime test. This is the normative hook that makes V8 checkable.
- **Cross-spec citation versioning**: Per `eatp/00-suite-conformance.md@v1.2` §3, downstream specs cite this spec by version. v1.0 citations used `@v1.0`; this erratum amends D1's encoding surface (§3.1), adds D2d (§4.5), pins D2c's marker schema (§4.3), and pins `adoption_date` (§7.1). Amendments to D1, D2a/b/c/d, or D3 MUST emit a follow-up amendment-issue listing every citing spec for re-validation. The v1.1 amendment-issue lists **EATP-09, EATP-10, EATP-11, EATP-12, PACT-04, PACT-05, MCP-02**: each inherits `binding D1, D3 @v1.0` and MUST either re-pin its citation to `@v1.1` or record that the v1.1 changes do not affect its inherited surface. (MCP-02 `interoperability/02-mcp-transports.md` §0/§6/§10 emits hook-fire-point audit anchors whose `alg_id` is a signed first-field record, squarely within E1's encoding surface, so it MUST re-pin.) Downstream specs that frame their `alg_id` inside a substrate pre-image (where `alg_id` cannot be the literal first JCS field) satisfy D3 by the pinned-schema-position model rather than the literal first-field form; the `_meta`-header escape that D3 anticipates for the rename case is the precedent.

## 9. Cross-references

- [EATP Core Thesis](https://github.com/terrene-foundation/publications/blob/main/EATP-Core-Thesis.md) (Hong, 2026b), chain semantics this spec extends.
- `eatp/02-trust-lineage-chain.md@v0.8`, chain semantics (existing); Element 1 (Genesis Record `created`) and Element 5 (Audit Anchor `timestamp`) are the D2a/D2d head-date comparison fields. B-7(i) applies SIG-1 to SIG-3 to an Audit Anchor.
- `eatp/07-conformance.md@v0.11`, conformance level taxonomy. It defines the **Compatible-Legacy** sub-level used by §7.2.
- `eatp/09-tiered-audit-dispatcher.md@v1.7`, N9-G-06, who does not count as an outside witness (§4.3).
- `eatp/10-shamir-recovery.md`, RecoveryRitualRecord and SLIP-0039 construction versioning (the sharing-construction agility surface EATP-08 delegates per §1).
- `eatp/00-suite-conformance.md@v1.2`, the suite-level invariants that restate D1, D2a/b/c/d and D3 (§2), the citation-versioning rule (§3) and the migration schedule (§4).
- RFC 2119, RFC 8174, normative keyword conventions.
- RFC 8785, JSON Canonicalization Scheme (JCS).
- RFC 8032, Edwards-Curve Digital Signature Algorithm (Ed25519).
- FIPS 180-4, Secure Hash Standard (SHA-256).
- FIPS 204, Module-Lattice-Based Digital Signature Standard (ML-DSA).
- FIPS 205, Stateless Hash-Based Digital Signature Standard (SLH-DSA).

## 10. Appendix A: Cross-suite inheritance

The following downstream specs cite this spec. v1.0 pinned every row at `@v1.0`; under the v1.1 erratum each row MUST re-pin to `@v1.1` or confirm it is unaffected (§8 amendment-issue). v1.2 amends D1, v1.3 amends D2a, v1.4 amends D2c and v1.5 adds SIG-1 to SIG-5, and each row re-pins to `@v1.5`.

| Downstream spec                 | Inherits                                                                                                 | Citation                                                   |
| ------------------------------- | -------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| EATP-09 TieredAuditDispatcher   | D1, D3 (per-tier and global anchor chains)                                                               | `binding D1, D3 from eatp/08-algorithm-identifier.md@v1.5` |
| EATP-11 PostureStore            | D1, D3 (PostureEvidence hash anchor)                                                                     | `binding D1, D3 from eatp/08-algorithm-identifier.md@v1.5` |
| EATP-10 Shamir Recovery         | D1, D3 (RecoveryRitualRecord chain)                                                                      | `binding D1, D3 from eatp/08-algorithm-identifier.md@v1.5` |
| PACT-04 McpGovernanceEnforcer   | D1, D3 (decision audit anchors, transitive via EATP-09)                                                 | `binding D1, D3 from eatp/08-algorithm-identifier.md@v1.5` |
| PACT-05 ENVELOPE.md             | D1, D3 (envelope attestation signatures)                                                                 | `binding D1, D3 from eatp/08-algorithm-identifier.md@v1.5` |
| EATP-12 Trust Vault Key-Binding | D1, D3 (vault audit-anchor signing; `alg_id` rides `event_payload` per N12-AU-02 substrate-framed model) | `binding D1, D3 from eatp/08-algorithm-identifier.md@v1.5` |
| MCP-02 MCP Transports           | D1, D3 (hook-fire-point audit-anchor signing)                                                            | `binding D1, D3 from eatp/08-algorithm-identifier.md@v1.5` |

D2a/b/c/d apply to every signed-record consumer in the suite; downstream specs cite the binding via the shared `N-suite-3` claim. Downstream specs whose audit pre-image is substrate-framed (the algorithm rides inside a signed `event_payload` rather than at the literal first JCS position) satisfy D3 by the pinned-schema-position model described in §8.
