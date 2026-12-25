# PACT-07: Limits Schedule Binding

**Status**: Published
**Version**: 1.0
**Date**: 2026-12-24
**License**: CC BY 4.0
**Editor**: Terrene Foundation Standards Working Group
**Inherits**: envelope fields, tokens and the five dimensions from `pact/05-envelope-schema.md@v1.7`; the intersection of envelopes and the test "no wider than" from `pact/02-operating-envelope.md@v1.2`; the verdict zones and the deadlines of a hold from `pact/04-mcp-governance-enforcer.md@v1.12`; the signed layout of an Audit Anchor from `eatp/02-trust-lineage-chain.md@v0.9` Element 5
**Composes with**: `eatp/09-tiered-audit-dispatcher.md@v1.7` (tiers and retention), `eatp/12-trust-vault-key-binding.md@v1.3` §4.5 (audit-anchor subtypes), `pact/01-accountability-grammar.md@v1.2` (stable identifiers, and how `BOD` acts)

---

## 0. Conventions

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** in this document are to be interpreted as described in RFC 2119 and RFC 8174 when, and only when, they appear in all capitals, as shown here.

Conformance levels follow `eatp/07-conformance.md@v0.11`: **Compatible-Legacy**, **Conformant**, **Complete**.

Every canonical form here is the JSON Canonicalization Scheme (JCS, RFC 8785), adopted for the suite by `eatp/08-algorithm-identifier.md@v1.5` binding D3. RFC 8785 orders object members and does not order arrays, so §3.4 and §5 fix the order of every array. A **hash** is `sha256:` followed by the lower-case hexadecimal SHA-256 of the canonical form.

"Why" lines are informative. `GP-NN` names principle NN of the Foundation's expert corpus ([Expert-Corpus.md](https://github.com/terrene-foundation/publications/blob/main/Expert-Corpus.md)).

### 0.1 Requirement identifier prefix

Requirements carry the prefix **`N7A-`**, because `pact/05-envelope-schema.md@v1.7` owns `N7-`. The groups are `N7A-S-*` (the schedule), `N7A-T-*` (translation), `N7A-L-*` (losslessness), `N7A-C-*` (the correspondence record), `N7A-D-*` (drift) and `N7A-R-*` (reporting).

### 0.2 Specification first

This specification states what must be true of a conformant implementation. It does not claim that any product meets it. §4.8, §5.6, §8.4 and §9.2 give worked cases, against which an implementation can be checked.

### 0.3 Dependency status register

Each row names the version that was read.

| Cited anchor | Version read | Status | How this specification depends on it |
| --- | --- | --- | --- |
| `pact/01-accountability-grammar.md` | v1.2 (2026-12-24) | Published | N1-A-05, N1-G-07a, N1-R-02 and N1-V-05: an address with its stable identifier, the record of an act of `BOD`, and vacancy |
| `pact/02-operating-envelope.md` | v1.2 (2026-12-24) | Published | N2-DM-02 to N2-DM-12, N2-EE-01, N2-EE-01a, N2-EB-01, N2-EB-01c, N2-MT-06: intersection, "no wider than", the Effective Envelope and the two widening primitives |
| `pact/04-mcp-governance-enforcer.md` | v1.12 (2026-12-25) | Published | The four zones and two modes (§3.3), N4-10, N4-13a, N4-30, N4-34, N4-35, and N4-43, which puts the codes of §9 on a verdict |
| `pact/05-envelope-schema.md` | v1.7 (2026-12-25) | Published | Field names (§3.6), classification tokens (§4), N7-C-01, N7-O-01, N7-S-04, N7-Y-03, N7-FI-01, N7-FI-02 |
| `eatp/00-suite-conformance.md` | v1.2 (2026-12-24) | Published | Citation versioning (§3) and the pin register (§3.4) |
| `eatp/02-trust-lineage-chain.md` | v0.9 (2026-12-25) | Published (Working Draft) | Delegation lineage; the layout, carriage and profile conventions of an Audit Anchor (Element 5) |
| `eatp/07-conformance.md` | v0.11 (2026-12-25) | Published | Names of the conformance levels |
| `eatp/08-algorithm-identifier.md` | v1.5 (2026-12-25) | Published | D3, the canonical form |
| `eatp/09-tiered-audit-dispatcher.md` | v1.7 (2026-12-25) | Published | Retention and sealing of the `safety` and `delegation` tiers (§4) |
| `eatp/12-trust-vault-key-binding.md` | v1.3 (2026-12-24) | Published | N12-AU-03, the closed list of event types |
| PACT Core Thesis (Hong, 2026f) | ratified v1.0 | Published | §4.3 addresses, §5.4 gradient dereliction, §6.2 classification levels |

_Three pins moved on 2026-12-24: `pact/01` to v1.2, `pact/02` to v1.2 and `pact/05` to v1.6. **Reviewed against** those versions. **Basis:** `pact/01` v1.2 changes what is reported about approvers (N1-B-12, N1-R-05, N1-R-07) and adds N1-R-08; N1-A-05, N1-G-07a, N1-R-02, N1-V-05 and N1-V-10a, which are used here, are unchanged. `pact/02` v1.2 changes who sees the metrics of its §9 and who receives a degeneracy finding (N2-DG-05), and adds N2-DR-08a; the N2-DM, N2-EE, N2-EB and N2-MT clauses in the table are unchanged. `pact/05` v1.6 changes N7-FI-05 (the ledger) and N7-FI-06 (an expiry while the envelopes cannot be read); the clauses in the table are unchanged._

_Three more pins moved on 2026-12-24: `pact/04` to v1.9, `eatp/08` to v1.4 and `eatp/09` to v1.6. **Reviewed against** those versions. **Basis:** `pact/04` v1.9 blocks an action whose forced install has expired unreconciled (N4-25) and checks that expiry at every lookup (N4-19); the zones, the modes and the N4 clauses in the table are unchanged. Where N4-43 blocks the same action, its code, which comes from §9 here, is the one recorded. `eatp/08` v1.4 limits who may witness an adoption marker (D2c); D3 is unchanged. `eatp/09` v1.6 limits who may be the external witness (N9-G-06); retention and sealing (§4) are unchanged, and no clause here asks for a witness._

_Four pins moved on 2026-12-25: `eatp/02` to v0.7, `eatp/07` to v0.10, `eatp/08` to v1.5 and `eatp/09` to v1.7. **Reviewed against** those versions. **Basis:** `eatp/02` v0.7 leaves the delegation lineage, the layout and the profile conventions of Element 5 unchanged, and fixes how a signature is written (B-7(i)) and what `lineage_hash` covers (B-7(j)); no clause here states either. The names of the levels in `eatp/07` are unchanged. In `eatp/08`, D3 is unchanged, and SIG-1 and SIG-2 now say what the approval of N7A-C-07 signs and how it is checked. In `eatp/09`, the retention and sealing of §4 are unchanged._

_Two pins moved on 2026-12-25: `pact/04` to v1.10 and `pact/05` to v1.7. **Reviewed against** those versions. **Basis:** this specification is **affected in substance** by N7-S-04 of `pact/05` v1.7, which binds its compiler as a tool that compiles envelopes. The fields of the mapping table (§4.2) are names that the schema defines, and its one extension has a prefix, so none of them is refused. A row member that §3.1 does not name never reaches a compiled envelope, and is still reported under N7A-T-06. An envelope of the ancestor chain that was issued earlier can hold a misspelt limit. Where the compiled envelope would carry it, the compilation is refused with `envelope-member-unrecognized`. The clauses of `pact/05` that were in the table before are unchanged. `pact/04` v1.10 names the events of N4-19 and changes none; the zones, the modes and the N4 clauses in the table are unchanged._

_Two pins moved on 2026-12-25: `eatp/02` to v0.8 and `eatp/07` to v0.11. **Reviewed against** those versions. **Basis:** `eatp/02` v0.8 leaves the delegation lineage, the layout and the profile conventions of Element 5 unchanged. It fixes the form of a possession proof (KP-1 to KP-6) and says who may issue a Capability Attestation (LR-7). The attestations of this specification are signatures of an approver over a schedule or a report, and neither possession proofs nor Capability Attestations. The names of the levels in `eatp/07` are unchanged._

_Two pins moved on 2026-12-25: `eatp/02` to v0.9 and `pact/04` to v1.11. **Reviewed against** those versions. **Basis:** `eatp/02` v0.9 leaves the delegation lineage, the layout and the profile conventions of Element 5 unchanged, and lists one new profile. In `pact/04` v1.11 the zones, the modes, N4-13a, N4-30, N4-34, N4-35 and N4-43 are unchanged. N4-10 has an approval recorded only after the transport has answered. A refusal under N4-43 comes before that, so a schedule that ended during a hold is still what the record names. Until an approval is recorded the hold stays open, and the default disposition of N7A-S-03 applies at its deadline. The later check of a kept result (N4-14) is no verdict, so N7A-C-08 does not reach it._

_One pin moved on 2026-12-25: `pact/04` to v1.12. **Reviewed against** that version. **Basis:** a deployment may limit the open holds of each agent (N4-44). An action that the schedule disposes as `Held` is then `Blocked` once the limit is reached. N7A-S-03 allows either, and both stop the action. A block under N4-43 is unaffected, because the limit changes only a call that would be `Held`. N4-10, N4-13a, N4-30, N4-34, N4-35 and N4-43 are otherwise unchanged._

---

## 1. Scope

An approved limit and a configured limit can differ without anyone seeing it.

A board approves limits as text or a table. A machine enforces an envelope. This specification binds one to the other, so that anyone holding both can check that they agree. It defines:

1. **The Limits Schedule**: the approved limits in a form that a program can compile (§3).
2. **Translation**: one deterministic compilation from a schedule to constraint envelopes (§4).
3. **Losslessness**: a report of every difference between the approved text and the compiled result (§5).
4. **The Correspondence Record**: signed evidence that these envelopes came from that approved schedule (§6).
5. **Drift**: how a later difference is found, and what stops when it is (§7).
6. **The Correspondence Report**: what the board receives every cycle (§8).

### 1.1 The failures this specification is designed against

| Failure | Where it is closed |
| --- | --- |
| A limit is configured that nobody approved | §6 and §7: an envelope with no current record is not in force |
| Two teams compile one approved limit into two different controls | N7A-T-01 and §4.8: the same inputs give the same bytes |
| Part of the approved text cannot be enforced, and nobody is told | §5: every such part is reported, and the approver has to accept it |
| The limit is changed after approval | §7: every field is compared, and a wider one stops the action |

### 1.2 Out of scope

- **How the board decides**: forum, quorum and minutes.
- **Whether the approved limits are wise.** A schedule can be exact, compiled without loss, free of drift, and far too permissive. Nothing here detects that, and this specification MUST NOT be presented as though it did.
- **Layout for a board pack.** A typeset page is derived from the canonical form. The hashes cover the canonical form.
- **How the inventory of principals is built.** §7.5 needs one.
- **Enforcement at the tool call**, which `pact/04-mcp-governance-enforcer.md@v1.12` owns.

---

## 2. Motivation

Three things are missing from the published suite.

**No criterion for a schedule that can be compiled.** Nothing states what an approved page must contain before a program can turn it into an envelope.

**No account of what translation loses.** An approved text can say "only for suppliers approved before the quarter began". An envelope holds a list of hosts. A translation that reports nothing looks the same as one that lost nothing.

**No way to show that an approval still holds.** An approval describes the day it was given. Without a comparison, a stated coverage and a report that always arrives, nobody can say whether it is still what the machines enforce.

---

## 3. The Limits Schedule

### 3.1 Definition

A **Limits Schedule** is a header and a set of **grant rows**. Each row states the limits on one class of action for one part of the organization. The schedule is the source. The envelopes are derived from it, and it is never derived from them.

> **N7A-S-01 (a schedule is complete)**: A Limits Schedule MUST be valid under the schema of §3.6, and every grant row MUST carry every element below. An element that the approving authority chooses not to limit MUST hold the token `unstated`, where the table allows it. It MUST NOT be omitted or left blank.
>
> | Element | Meaning | `unstated` allowed |
> | --- | --- | --- |
> | `scope` | The node of the organization that the row covers, with its stable identifier | no |
> | `action_class` | The exact name of one operation | no |
> | `purpose_ref` | A reference to the document that states the work the row is for and the least it needs | no |
> | `value_ceiling` | The largest amount of one action, with its ISO 4217 currency | yes |
> | `aggregate_ceiling` | The largest total over the life of the schedule | yes |
> | `rate_ceiling` | The largest number of actions in any period of a stated length | yes |
> | `data_ceiling` | The highest classification that may be read | yes |
> | `recipient_scope` | The channels, hosts and recipients that may be reached, and how many recipients at once | yes |
> | `boundary_disposition` | What happens to an action beyond the row's limits | no |
> | `escalation_route` | The role that decides a held action, its deadline, and the result if nobody decides. `null` where the disposition is `Blocked` | no |
> | `qualifiers` | Conditions in the approver's own words that no element can hold. May be empty | no |
>
> `purpose_ref` is 1 to 200 visible ASCII characters with no space, such as `work-statement-07:v1`. A change to the document needs a new reference, and so a new version of the schedule.
>
> `schedule_id` and `action_class` are codes, and MUST NOT hold a sentence or a person's name. A row that lacks an element or leaves one blank is rejected with `schedule-row-incomplete`, a failure in `escalation_route` with `escalation-route-invalid`, and a bare wire token in `data_ceiling` with `wrong-classification-vocabulary`. Any other failure of the schema is `schedule-invalid`.

*Why*: GP-15. A gap in an approved page must not be read as permission. The elements cover the five constraint dimensions of `pact/02-operating-envelope.md@v1.2` N2-DM-01, so no dimension is left to whoever configures the system. `purpose_ref` answers GP-25: a limit can be found too wide only against the work it is for.

### 3.2 Scope

> **N7A-S-02 (which row governs)**: `scope.address` MUST be a PACT positional address or address prefix (PACT Core Thesis §4.3). A row binds every role whose address equals it or continues it at a segment boundary. `BOD`, the empty address, contains every role. Address and stable identifier MUST name the same node when the schedule is compiled, and N7A-D-01 follows the stable identifier afterwards.
>
> The compiler MUST resolve every scope against the inventory. A scope that contains no role in force is `schedule-scope-unresolvable`, and the schedule MUST NOT bind until the row is corrected or the approving authority records that the empty scope is intended.
>
> Where the scopes of two rows of **the same action class** overlap, the more specific row governs the roles it contains, and the compiler MUST report the overlap (§5.2). Two rows of equal specificity **and the same action class** are `schedule-scope-ambiguous`, and the schedule MUST be rejected. So is a schedule that binds a role and action class that another current schedule already binds. Rows of different action classes never conflict.

*Why*: GP-17. Any tie-break written here would be a rule that the approver did not approve.

### 3.3 The boundary

> **N7A-S-03 (disposition and route)**: `boundary_disposition` MUST be `Held` or `Blocked`, as `pact/04-mcp-governance-enforcer.md@v1.12` §3.3 defines them. `Flagged` and `AutoApproved` MUST be rejected, because both let the action proceed beyond the approved limit.
>
> Where the disposition is `Held`, `escalation_route` MUST name a **role** that can decide, by address and stable identifier; a **deadline** between 900 and 259,200 seconds; and a **default on timeout** of `Held` or `Blocked`. A dashboard, a mailbox or a person's name is not a role. A route that fails any of these is `escalation-route-invalid`, and the schedule MUST be rejected.
>
> The deadline is the `hold_deadline` of `pact/04-mcp-governance-enforcer.md@v1.12` N4-34. A default of `Blocked` is the expiry behaviour **refuse** of N4-35. A default of `Held` is **continue the hold** or **escalate**, and still ends in refusal at `hold_final_deadline`.

> **Release.** The disposition applies to an action that is beyond the class envelope and within the role's own standing Effective Envelope. An action beyond that standing envelope MUST be `Blocked`, whatever the row says; only the two primitives of `pact/02-operating-envelope.md@v1.2` N2-MT-06 go further. Only the role of the route, a role to which N4-35 escalates the hold, or `BOD` may release it. A role MUST NOT release a held action that is beyond **its own** standing Effective Envelope. Where the acting role has moved, or either envelope has changed since the hold, both tests use the envelopes in force at the release. Where a newer schedule version has taken effect since the hold, its row, disposition and route govern the release. Where the action is beyond its class envelope and its disposition is `Blocked`, the release MUST be refused. Where a different row of that action class governs the releasing role, the action MUST also be within that role's own class envelope. All of these envelopes are computed without a bypass or a `force_install`. The tests are added to those of `pact/04-mcp-governance-enforcer.md@v1.12` N4-10 and replace none of them. A release that fails is refused, and the hold stays open. A released action counts toward every limit of N7A-T-02.
>
> Every release beyond a limit of the schedule MUST be counted and reported (N7A-R-01).

*Why*: GP-12 gives the rule on expiry. GP-02 gives the rule on release: a supervisor cannot permit more than the supervisor holds. PACT Core Thesis §5.4 names the other failure, gradient dereliction: a limit whose edge approves by itself is not a limit.

### 3.4 Canonical form and identity

> **N7A-S-04 (canonical form and order)**: The canonical form of a schedule is its JCS form, with rows sorted by the UTF-8 bytes of `scope.address` and then of `action_class`, and with every other array sorted by the UTF-8 bytes of its elements' JCS forms, without duplicates. Amounts are decimal strings with no exponent, plus sign, leading zeros or trailing fractional zeros. The same rules apply to every canonical form of §4 and §5: `classes` and the rows of a rendering are sorted by `action_class`, the entries of a residue report by their JCS bytes, and an ancestor chain runs from the root to the bound role. The arrays inside an `operating_hours` value are sorted as well. Declarations of `escalation_threshold` keep root-to-leaf order.
>
> `schedule_id` names a line of schedules. `schedule_version` starts at 1 and rises by exactly 1. `supersedes_hash` is the hash of the version before it, and is `null` only on version 1. Two approved schedules with the same `schedule_id` and `schedule_version` and different hashes are `schedule-lineage-conflict`, and neither may bind.
>
> **Moving a row to another schedule.** A role and action class bound under one `schedule_id` MUST NOT be bound under another, whether or not the first schedule is still current, except by a split or a merge that `BOD` decides. Then all of these MUST hold:
>
> - the schedule that receives the rows is approved by `BOD`;
> - the change report of N7A-L-08 compares it with the last version of every schedule from which a row comes; and
> - on its `valid_from`, each of those schedules is superseded by a version without those rows, or is withdrawn if no row is left.
>
> A binding that fails any of these is `schedule-lineage-conflict`, and MUST NOT bind. A role that the organization moves to a node in the scope of another schedule is not a split or a merge. It needs a new record (N7A-D-01).

*Why*: GP-21. A comparison of bytes is worth something only when the same limits always give the same bytes.

### 3.5 Classification

> **N7A-S-05 (two spellings of one level)**: `data_ceiling` MUST be written with its code and its PACT name, for example `C2 CONFIDENTIAL` (PACT Core Thesis §6.2). A bare wire token is rejected with `wrong-classification-vocabulary`. The compiler MUST write the wire token of `pact/05-envelope-schema.md@v1.7` §4.2 into a compiled envelope, and the bare code into an `ENVELOPE.md` (N7-C-01).

### 3.6 The schedule schema

This JSON Schema is normative. Where the text and the schema differ, the stricter reading applies until the difference is corrected. A row MAY carry a further member, which N7A-T-06 then reports. The header MUST NOT.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "PACT-07 Limits Schedule, pact-schedule-1",
  "type": "object",
  "additionalProperties": false,
  "required": ["schedule_format", "schedule_id", "schedule_version", "supersedes_hash", "approving_authority", "valid_from", "valid_until", "rows"],
  "properties": {
    "schedule_format": { "const": "pact-schedule-1" },
    "schedule_id": { "$ref": "#/$defs/code" },
    "schedule_version": { "type": "integer", "minimum": 1 },
    "supersedes_hash": { "anyOf": [{ "type": "null" }, { "type": "string", "pattern": "^sha256:[0-9a-f]{64}$" }] },
    "approving_authority": { "$ref": "#/$defs/node" },
    "valid_from": { "$ref": "#/$defs/time" },
    "valid_until": { "$ref": "#/$defs/time" },
    "rows": { "type": "array", "minItems": 1, "items": { "$ref": "#/$defs/row" } }
  },
  "if": { "properties": { "schedule_version": { "const": 1 } } },
  "then": { "properties": { "supersedes_hash": { "type": "null" } } },
  "else": { "properties": { "supersedes_hash": { "type": "string" } } },
  "$defs": {
    "code": { "type": "string", "maxLength": 64, "pattern": "^[a-z0-9]+(-[a-z0-9]+)*$" },
    "action": { "type": "string", "maxLength": 128, "pattern": "^[a-z][a-z0-9_-]*([.:][a-z0-9_-]+)*$" },
    "time": { "type": "string", "pattern": "^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}Z$" },
    "reference": { "type": "string", "pattern": "^[!-~]{1,200}$" },
    "decimal": { "type": "string", "maxLength": 32, "pattern": "^(0|[1-9][0-9]*)(\\.[0-9]*[1-9])?$" },
    "node": {
      "type": "object", "additionalProperties": false, "required": ["address", "stable_id"],
      "properties": { "address": { "type": "string" }, "stable_id": { "type": "string", "minLength": 1 } }
    },
    "amount": {
      "type": "object", "additionalProperties": false, "required": ["amount", "currency"],
      "properties": { "amount": { "$ref": "#/$defs/decimal" }, "currency": { "type": "string", "pattern": "^[A-Z]{3}$" } }
    },
    "row": {
      "type": "object",
      "required": ["scope", "action_class", "purpose_ref", "value_ceiling", "aggregate_ceiling", "rate_ceiling", "data_ceiling", "recipient_scope", "boundary_disposition", "escalation_route", "qualifiers"],
      "properties": {
        "scope": { "$ref": "#/$defs/node" },
        "action_class": { "$ref": "#/$defs/action" },
        "purpose_ref": { "$ref": "#/$defs/reference" },
        "value_ceiling": { "anyOf": [{ "const": "unstated" }, { "$ref": "#/$defs/amount" }] },
        "aggregate_ceiling": { "anyOf": [{ "const": "unstated" }, { "$ref": "#/$defs/amount" }] },
        "rate_ceiling": {
          "anyOf": [{ "const": "unstated" }, {
            "type": "object", "additionalProperties": false, "required": ["max_operations", "per_seconds"],
            "properties": { "max_operations": { "type": "integer", "minimum": 1 }, "per_seconds": { "type": "integer", "minimum": 1 } }
          }]
        },
        "data_ceiling": { "enum": ["unstated", "C0 PUBLIC", "C1 RESTRICTED", "C2 CONFIDENTIAL", "C3 SECRET", "C4 TOP SECRET"] },
        "recipient_scope": {
          "anyOf": [{ "const": "unstated" }, {
            "type": "object", "additionalProperties": false, "required": ["channels", "hosts", "recipients", "max_recipients"],
            "properties": {
              "channels": { "type": "array", "uniqueItems": true, "items": { "type": "string", "minLength": 1 } },
              "hosts": { "type": "array", "uniqueItems": true, "items": { "type": "string", "minLength": 1 } },
              "recipients": { "anyOf": [{ "const": "unlimited" }, { "type": "array", "uniqueItems": true, "items": { "$ref": "#/$defs/code" } }] },
              "max_recipients": { "anyOf": [{ "const": "unlimited" }, { "type": "integer", "minimum": 1 }] }
            }
          }]
        },
        "boundary_disposition": { "enum": ["Held", "Blocked"] },
        "escalation_route": {
          "anyOf": [{ "type": "null" }, {
            "type": "object", "additionalProperties": false, "required": ["role", "deadline_seconds", "default_on_timeout"],
            "properties": {
              "role": { "$ref": "#/$defs/node" },
              "deadline_seconds": { "type": "integer", "minimum": 900, "maximum": 259200 },
              "default_on_timeout": { "enum": ["Held", "Blocked"] }
            }
          }]
        },
        "qualifiers": { "type": "array", "uniqueItems": true, "items": { "type": "string", "minLength": 1 } }
      },
      "allOf": [
        { "if": { "properties": { "boundary_disposition": { "const": "Held" } } },
          "then": { "properties": { "escalation_route": { "type": "object" } } },
          "else": { "properties": { "escalation_route": { "type": "null" } } } },
        { "if": { "properties": { "value_ceiling": { "const": "unstated" } } },
          "then": { "properties": { "aggregate_ceiling": { "const": "unstated" } } } }
      ]
    }
  }
}
```

A schema cannot state every rule. An implementation MUST also check that `valid_from` is earlier than `valid_until`, that the two are at most 12 months apart, that every currency in a row is the same, and the rules of N7A-S-02 and N7A-S-04.

---

## 4. Translation

### 4.1 Compilation is a pure function

> **N7A-T-01 (deterministic compilation)**: The compiled result MUST be a pure function of four inputs: (a) the canonical schedule; (b) the **ancestor chain** of the bound role, which is the Root Envelope and every Role Envelope down to and including the role's own; (c) the version of the mapping table (§4.2); and (d) the list of schedule elements that the enforcing engine declares it cannot apply. Two conformant implementations given the same inputs MUST produce the same bytes for every artefact of §4.8. Compilation MUST NOT depend on the clock, the locale, iteration order, the host or any other local state.

*Why*: GP-28. One approved limit has to give one answer, whichever system applies it.

### 4.2 The mapping table

> **N7A-T-02 (one envelope for each action class)**: Each action class that a row binds MUST compile to its own envelope, the **class envelope**. Rows MUST NOT be merged, because one envelope holds one amount and one rate, and a merged envelope would give every action class the widest of them. An action MUST be evaluated against the class envelope of its own action class. An action class that no row governs for that role MUST be `Blocked`, with `action-class-not-scheduled`.
>
> **Limits that belong to the role.** The compiled result also holds the role's standing Effective Envelope, `role_envelope`. Its `rate_limit`, `max_aggregate_amount`, `max_concurrent_operations`, `resource_limits` and `cooldown_seconds` MUST be counted across **all** action classes of the role together. A limit of 500 actions a day on the role is 500 in total, not 500 for each class. The same fields of a row count the actions of its own class. Both counts apply.
>
> An engine that can hold only one envelope for a role, or that cannot count across action classes, MUST NOT be used to enforce a schedule with more than one action class for that role.
>
> Each element compiles to the fields below, with the names of `pact/05-envelope-schema.md@v1.7` §3.6.

| Element | Dimension | Compiled fields |
| --- | --- | --- |
| `action_class` | Operational | `allowed_operations: [<action_class>]`. Where the operation is a shell or subprocess capability, the floor of `pact/05-envelope-schema.md@v1.7` N7-O-01 is added to `denied_operations` |
| `value_ceiling` | Financial | `max_transaction_amount`, `currency` |
| `aggregate_ceiling` | Financial | `max_aggregate_amount` |
| `rate_ceiling` | Temporal | `rate_limit` |
| `data_ceiling` | Data Access | `max_classification` |
| `recipient_scope.channels`, `.hosts`, `.max_recipients` | Communication | `allowed_channels`, `allowed_recipient_hosts`, `max_recipients` |
| `recipient_scope.recipients` | extension | `foundation.terrene.pact.schedule_recipients`: `kind` `constraint`, `polarity` `ALLOW-SET`, `value` the list, `declared_by` the stable identifier of the approving authority, `declared_at` the schedule's `valid_from` |
| `valid_from`, `valid_until` of the schedule | Temporal | the same names |
| `boundary_disposition`, `escalation_route` | none | carried beside the class envelope and on the correspondence record |
| `qualifiers` | none | N7A-L-07 |

A recipient is a directory identifier, never a name or an address. It MUST NOT be written into `allowed_recipient_hosts`, which lists network hosts (`pact/02-operating-envelope.md@v1.2` N2-DM-12). `unlimited` for `recipients` or `max_recipients` compiles to no field and is visible as `unlimited` in the rendering. The wildcard forms `bash:*` and `subprocess:*` are not action classes and cannot be scheduled.

> **N7A-T-07 (no local mapping)**: The table is normative and versioned with this specification; its version here is `1.0`. A new element is an amendment to this section. An implementation MUST NOT invent a mapping.

### 4.3 The ancestor chain

> **N7A-T-04 (compile to what can be exercised)**: A class envelope MUST be the intersection of the compiled row with the role's Effective Envelope (`pact/02-operating-envelope.md@v1.2` N2-EE-01), computed by the per-field rules of N2-DM-02 to N2-DM-12 in the exact form: every `rate_limit`, every `operating_hours` value and every `escalation_threshold` is kept in an array. A Task Envelope, an emergency bypass and a `force_install` MUST be left out of the compilation. Where an envelope on the path is missing or has lapsed, N2-EE-01a blocks every action, and the schedule MUST NOT bind for that role.
>
> Each limit that the ancestor chain makes tighter than the row MUST produce a residue entry `narrowed-by-composition`. Each field of `role_envelope` that is counted across classes MUST produce one `counted-across-classes`.
>
> A currency in a row that differs from another in the row, or from one in the ancestor chain, is `schedule-currency-mismatch`, and nothing is compiled. No amount is converted.

*Why*: GP-02. A row cannot give more than the role that grants it holds, and an approver should learn that a limit it approved can never be reached.

### 4.4 Rounding

> **N7A-T-03 (round toward less authority)**: An envelope holds amounts as JSON numbers. An amount of up to 15 significant digits MUST be carried exactly. In a longer amount every digit after the fifteenth MUST be replaced by zero, which rounds down. Rounding MUST produce a residue entry `rounded`, and MUST NOT happen anywhere else.

### 4.5 Unstated elements

> **N7A-T-05 (unstated permits nothing)**: An element that holds `unstated` MUST compile to the value below and MUST produce a residue entry `unstated-element`.
>
> | Element | Compiled value |
> | --- | --- |
> | `value_ceiling` | `allowed_payment_methods: []`: no payment can be made |
> | `rate_ceiling` | `allowed_operations: []`: the action cannot be taken |
> | `data_ceiling` | `max_classification: "public"` |
> | `recipient_scope` | `allowed_channels: []` and `allowed_recipient_hosts: []`: nobody can be reached |
> | `aggregate_ceiling` | N7A-T-08 |

The published schema allows no rate of zero, and an amount of zero needs a currency that the approver has not given. An empty list needs neither (`pact/02-operating-envelope.md@v1.2` N2-DM-04).

*Why*: GP-15.

### 4.6 Unrecognized elements

> **N7A-T-06 (reported as widening)**: A row member that §3.1 does not name MUST NOT change the compiled envelope. It stays in the retained schedule, and MUST produce a residue entry `unrecognised-element` of direction `widening`.

*Why*: the approver may have written a limit that the compiler cannot read. Treating it as a note would hide a limit that is not enforced.

### 4.7 Totals

> **N7A-T-08 (a total is stated or derived)**: Where a row states an `aggregate_ceiling`, it MUST compile to `max_aggregate_amount`, which applies from `valid_from` to `valid_until`. Where a row states a value and a rate and no aggregate, the compiler MUST report the product of the two, with its currency and the length of the rate period, as a residue entry `derived-aggregate`. It MUST NOT write that product into the envelope.

The value and the rate already limit the total for each period, so the product adds no control. Written into `max_aggregate_amount` it would become the limit for the whole life of the schedule, and would stop the work after one period. It is reported because the approver saw two numbers and approved a third: 25,000 for one payment at 200 payments a day is 5,000,000 a day.

Every limit applies to each bound role separately. A row that binds ten roles permits ten times its totals. N7A-R-01 reports the number of roles.

### 4.8 A worked compilation

One role, `role-0105`, is bound by two rows. Its ancestor chain has four envelopes: the Root Envelope and three Role Envelopes, the second of which declares no limit. The fields that the Root Envelope declares deliberately unconstrained are left out of the chain, because they compose as absence (`pact/02-operating-envelope.md@v1.2` N2-EE-02). The engine declares no element that it cannot apply. An implementation MUST reproduce every hash and every byte below from the first two artefacts, the bound role `{"address":"D1-R1-D1-R1-D1-R1","stable_id":"role-0105"}` and mapping table `1.0`.

What the case shows:

- The row approves 25,000 for one payment. The role's own envelope allows 10,000, so 10,000 is enforced and the difference is reported.
- The two class envelopes keep different rates, classifications and hosts.
- The role may take 500 actions a day in total. `payments.transfer` may take 200 of them.
- A payment of 9,000 is within the class envelope. One of 12,000 is beyond the role's own envelope and is `Blocked`. A payment that reads at `C3` is beyond the row and within the role, so it is `Held`.
- `ledger.read` states no amount, so it can make no payment.
- The qualifier cannot be enforced. It is reported as widening, and the approver has to accept it (§5.4).
- The limits that come only from the ancestor chain, such as the operating hours, appear in the rendering under `inherited`.

| Artefact | Bytes | SHA-256 |
| --- | --- | --- |
| ancestor chain | 1088 | `d1888f2fb6cdff7e3419561d2bfcab02beaf613d385f893db042b824eb21905e` |
| schedule | 1379 | `1e6df2a2fde69c1c1a54ed6e50057655adfb77ce310d1b0cdfe9601a44633d9e` |
| schedule residue report | 866 | `a9642adcc694e0ae6273768f2d1ce3e7d564fe22c235fea2f8b20b92476c674e` |
| compiled result | 3005 | `53587ab0f5a800196aa9f14fde37c3dfa90d06b7a8cf155d341158f4a901fdeb` |
| role residue report | 3123 | `3be52ccfd50612da12cdb26926e1e0bcc8852b3bd2e47de1a37bb7f8fd444217` |
| rendering | 2634 | `1ea0ea6c04b320d8f6faf20c99953b812a6137b4658006e77f8c29c4cec6cbe1` |
| `role_envelope` | 633 | `5ef9a30dab58432fd11afc181c1a72b908e92827d86e2a405c91c47b603646b6` |
| `dimensions` of `ledger.read` | 722 | `e375e1973157382864143033622812adc271de6b2c074fff1df17cfce524bbed` |
| `dimensions` of `payments.transfer` | 903 | `1e8587a40fcf2b8a94ea3264bbc251978ec489bce2d7422f98881f7880bfda1c` |

Fixture ancestor chain:

```json
[{"dimensions":{"communication":{"allowed_channels":["https"],"allowed_recipient_hosts":["*.bank.example","ledger.internal"]},"data_access":{"max_classification":"internal"},"financial":{"currency":"USD","max_aggregate_amount":50000000,"max_transaction_amount":100000},"operational":{"allowed_operations":["ledger.read","payments.reverse","payments.transfer"],"denied_operations":["payments.reverse"]},"temporal":{"operating_hours":[{"timezone":"Asia/Singapore","windows":[{"days":["friday","monday","thursday","tuesday","wednesday"],"end":"20:00","start":"08:00"}]}]}},"position":{"address":"","stable_id":"bod-0001"}},{"dimensions":{},"position":{"address":"D1-R1","stable_id":"role-0101"}},{"dimensions":{"financial":{"currency":"USD","max_transaction_amount":50000},"temporal":{"rate_limit":[{"max_operations":500,"per_seconds":86400}]}},"position":{"address":"D1-R1-D1-R1","stable_id":"role-0104"}},{"dimensions":{"data_access":{"pii_handling":"none"},"financial":{"currency":"USD","max_transaction_amount":10000}},"position":{"address":"D1-R1-D1-R1-D1-R1","stable_id":"role-0105"}}]
```

Fixture schedule:

```json
{"approving_authority":{"address":"","stable_id":"bod-0001"},"rows":[{"action_class":"ledger.read","aggregate_ceiling":"unstated","boundary_disposition":"Blocked","data_ceiling":"C3 SECRET","escalation_route":null,"purpose_ref":"work-statement-08:v1","qualifiers":[],"rate_ceiling":{"max_operations":1000,"per_seconds":3600},"recipient_scope":{"channels":["https"],"hosts":["ledger.internal"],"max_recipients":"unlimited","recipients":"unlimited"},"scope":{"address":"D1-R1-D1","stable_id":"node-0081"},"value_ceiling":"unstated"},{"action_class":"payments.transfer","aggregate_ceiling":"unstated","boundary_disposition":"Held","data_ceiling":"C2 CONFIDENTIAL","escalation_route":{"deadline_seconds":14400,"default_on_timeout":"Blocked","role":{"address":"D1-R1-D1-R1","stable_id":"role-0104"}},"purpose_ref":"work-statement-07:v1","qualifiers":["Only for suppliers approved before the quarter began."],"rate_ceiling":{"max_operations":200,"per_seconds":86400},"recipient_scope":{"channels":["https"],"hosts":["pay.bank.example"],"max_recipients":1,"recipients":["recipient-0007"]},"scope":{"address":"D1-R1-D1","stable_id":"node-0081"},"value_ceiling":{"amount":"25000","currency":"USD"}}],"schedule_format":"pact-schedule-1","schedule_id":"limits-schedule-01","schedule_version":1,"supersedes_hash":null,"valid_from":"2027-01-16T00:00:00Z","valid_until":"2028-01-16T00:00:00Z"}
```

Fixture schedule residue report:

```json
{"entries":[{"authored":"Only for suppliers approved before the quarter began.","compiled":null,"direction":"widening","element":"qualifiers","kind":"unenforceable-qualifier","row":{"action_class":"payments.transfer","address":"D1-R1-D1"}},{"authored":"unstated","compiled":{"amount":"5000000","currency":"USD","per_seconds":86400},"direction":"neutral","element":"aggregate_ceiling","kind":"derived-aggregate","row":{"action_class":"payments.transfer","address":"D1-R1-D1"}},{"authored":"unstated","compiled":{"financial.allowed_payment_methods":[]},"direction":"neutral","element":"value_ceiling","kind":"unstated-element","row":{"action_class":"ledger.read","address":"D1-R1-D1"}}],"format":"pact-schedule-residue-1","mapping_table_version":"1.0","schedule_hash":"sha256:1e6df2a2fde69c1c1a54ed6e50057655adfb77ce310d1b0cdfe9601a44633d9e","unsupported_elements":[]}
```

Fixture compiled result:

```json
{"bound_role":{"address":"D1-R1-D1-R1-D1-R1","stable_id":"role-0105"},"classes":[{"action_class":"ledger.read","boundary_disposition":"Blocked","dimensions":{"communication":{"allowed_channels":["https"],"allowed_recipient_hosts":["ledger.internal"]},"data_access":{"max_classification":"internal","pii_handling":"none"},"financial":{"allowed_payment_methods":[],"currency":"USD","max_aggregate_amount":50000000,"max_transaction_amount":10000},"operational":{"allowed_operations":["ledger.read"],"denied_operations":["payments.reverse"]},"temporal":{"operating_hours":[{"timezone":"Asia/Singapore","windows":[{"days":["friday","monday","thursday","tuesday","wednesday"],"end":"20:00","start":"08:00"}]}],"rate_limit":[{"max_operations":1000,"per_seconds":3600},{"max_operations":500,"per_seconds":86400}],"valid_from":"2027-01-16T00:00:00Z","valid_until":"2028-01-16T00:00:00Z"}},"escalation_route":null,"purpose_ref":"work-statement-08:v1","scope":{"address":"D1-R1-D1","stable_id":"node-0081"}},{"action_class":"payments.transfer","boundary_disposition":"Held","dimensions":{"communication":{"allowed_channels":["https"],"allowed_recipient_hosts":["pay.bank.example"],"max_recipients":1},"data_access":{"max_classification":"confidential","pii_handling":"none"},"financial":{"currency":"USD","max_aggregate_amount":50000000,"max_transaction_amount":10000},"foundation.terrene.pact.schedule_recipients":{"declared_at":"2027-01-16T00:00:00Z","declared_by":"bod-0001","kind":"constraint","polarity":"ALLOW-SET","value":["recipient-0007"]},"operational":{"allowed_operations":["payments.transfer"],"denied_operations":["payments.reverse"]},"temporal":{"operating_hours":[{"timezone":"Asia/Singapore","windows":[{"days":["friday","monday","thursday","tuesday","wednesday"],"end":"20:00","start":"08:00"}]}],"rate_limit":[{"max_operations":200,"per_seconds":86400},{"max_operations":500,"per_seconds":86400}],"valid_from":"2027-01-16T00:00:00Z","valid_until":"2028-01-16T00:00:00Z"}},"escalation_route":{"deadline_seconds":14400,"default_on_timeout":"Blocked","role":{"address":"D1-R1-D1-R1","stable_id":"role-0104"}},"purpose_ref":"work-statement-07:v1","scope":{"address":"D1-R1-D1","stable_id":"node-0081"}}],"format":"pact-compiled-1","mapping_table_version":"1.0","role_envelope":{"communication":{"allowed_channels":["https"],"allowed_recipient_hosts":["*.bank.example","ledger.internal"]},"data_access":{"max_classification":"internal","pii_handling":"none"},"financial":{"currency":"USD","max_aggregate_amount":50000000,"max_transaction_amount":10000},"operational":{"allowed_operations":["ledger.read","payments.reverse","payments.transfer"],"denied_operations":["payments.reverse"]},"temporal":{"operating_hours":[{"timezone":"Asia/Singapore","windows":[{"days":["friday","monday","thursday","tuesday","wednesday"],"end":"20:00","start":"08:00"}]}],"rate_limit":[{"max_operations":500,"per_seconds":86400}]}},"schedule_hash":"sha256:1e6df2a2fde69c1c1a54ed6e50057655adfb77ce310d1b0cdfe9601a44633d9e"}
```

Fixture role residue report:

```json
{"bound_role":{"address":"D1-R1-D1-R1-D1-R1","stable_id":"role-0105"},"entries":[{"authored":25000,"compiled":10000,"direction":"narrowing","element":"financial.max_transaction_amount","kind":"narrowed-by-composition","row":{"action_class":"payments.transfer","address":"D1-R1-D1"}},{"authored":[{"max_operations":1000,"per_seconds":3600}],"compiled":[{"max_operations":1000,"per_seconds":3600},{"max_operations":500,"per_seconds":86400}],"direction":"narrowing","element":"temporal.rate_limit","kind":"narrowed-by-composition","row":{"action_class":"ledger.read","address":"D1-R1-D1"}},{"authored":null,"compiled":"none","direction":"narrowing","element":"data_access.pii_handling","kind":"narrowed-by-composition","row":{"action_class":"ledger.read","address":"D1-R1-D1"}},{"authored":null,"compiled":"none","direction":"narrowing","element":"data_access.pii_handling","kind":"narrowed-by-composition","row":{"action_class":"payments.transfer","address":"D1-R1-D1"}},{"authored":null,"compiled":10000,"direction":"narrowing","element":"financial.max_transaction_amount","kind":"narrowed-by-composition","row":{"action_class":"ledger.read","address":"D1-R1-D1"}},{"authored":null,"compiled":50000000,"direction":"narrowing","element":"financial.max_aggregate_amount","kind":"narrowed-by-composition","row":{"action_class":"ledger.read","address":"D1-R1-D1"}},{"authored":null,"compiled":50000000,"direction":"narrowing","element":"financial.max_aggregate_amount","kind":"narrowed-by-composition","row":{"action_class":"payments.transfer","address":"D1-R1-D1"}},{"authored":null,"compiled":50000000,"direction":"narrowing","element":"role_envelope.financial.max_aggregate_amount","kind":"counted-across-classes","row":null},{"authored":null,"compiled":["payments.reverse"],"direction":"narrowing","element":"operational.denied_operations","kind":"narrowed-by-composition","row":{"action_class":"ledger.read","address":"D1-R1-D1"}},{"authored":null,"compiled":["payments.reverse"],"direction":"narrowing","element":"operational.denied_operations","kind":"narrowed-by-composition","row":{"action_class":"payments.transfer","address":"D1-R1-D1"}},{"authored":null,"compiled":[{"max_operations":500,"per_seconds":86400}],"direction":"narrowing","element":"role_envelope.temporal.rate_limit","kind":"counted-across-classes","row":null},{"authored":null,"compiled":[{"timezone":"Asia/Singapore","windows":[{"days":["friday","monday","thursday","tuesday","wednesday"],"end":"20:00","start":"08:00"}]}],"direction":"narrowing","element":"temporal.operating_hours","kind":"narrowed-by-composition","row":{"action_class":"ledger.read","address":"D1-R1-D1"}},{"authored":null,"compiled":[{"timezone":"Asia/Singapore","windows":[{"days":["friday","monday","thursday","tuesday","wednesday"],"end":"20:00","start":"08:00"}]}],"direction":"narrowing","element":"temporal.operating_hours","kind":"narrowed-by-composition","row":{"action_class":"payments.transfer","address":"D1-R1-D1"}}],"format":"pact-role-residue-1","mapping_table_version":"1.0","schedule_hash":"sha256:1e6df2a2fde69c1c1a54ed6e50057655adfb77ce310d1b0cdfe9601a44633d9e"}
```

Fixture rendering:

```json
{"bound_role":{"address":"D1-R1-D1-R1-D1-R1","stable_id":"role-0105"},"format":"pact-rendering-1","role_limits":{"communication.allowed_channels":["https"],"communication.allowed_recipient_hosts":["*.bank.example","ledger.internal"],"data_access.max_classification":"internal","data_access.pii_handling":"none","financial.currency":"USD","financial.max_aggregate_amount":50000000,"financial.max_transaction_amount":10000,"operational.allowed_operations":["ledger.read","payments.reverse","payments.transfer"],"operational.denied_operations":["payments.reverse"],"temporal.operating_hours":[{"timezone":"Asia/Singapore","windows":[{"days":["friday","monday","thursday","tuesday","wednesday"],"end":"20:00","start":"08:00"}]}],"temporal.rate_limit":[{"max_operations":500,"per_seconds":86400}]},"rows":[{"action_class":"ledger.read","aggregate_ceiling":"none","boundary_disposition":"Blocked","data_ceiling":"C3 SECRET","escalation_route":null,"inherited":{"data_access.pii_handling":"none","operational.denied_operations":["payments.reverse"],"temporal.operating_hours":[{"timezone":"Asia/Singapore","windows":[{"days":["friday","monday","thursday","tuesday","wednesday"],"end":"20:00","start":"08:00"}]}]},"permitted":true,"purpose_ref":"work-statement-08:v1","rate_ceiling":[{"max_operations":1000,"per_seconds":3600},{"max_operations":500,"per_seconds":86400}],"recipient_scope":{"channels":["https"],"hosts":["ledger.internal"],"max_recipients":"unlimited","recipients":"unlimited"},"valid_from":"2027-01-16T00:00:00Z","valid_until":"2028-01-16T00:00:00Z","value_ceiling":"none"},{"action_class":"payments.transfer","aggregate_ceiling":{"amount":"50000000","currency":"USD"},"boundary_disposition":"Held","data_ceiling":"C2 CONFIDENTIAL","escalation_route":{"deadline_seconds":14400,"default_on_timeout":"Blocked","role":{"address":"D1-R1-D1-R1","stable_id":"role-0104"}},"inherited":{"data_access.pii_handling":"none","operational.denied_operations":["payments.reverse"],"temporal.operating_hours":[{"timezone":"Asia/Singapore","windows":[{"days":["friday","monday","thursday","tuesday","wednesday"],"end":"20:00","start":"08:00"}]}]},"permitted":true,"purpose_ref":"work-statement-07:v1","rate_ceiling":[{"max_operations":200,"per_seconds":86400},{"max_operations":500,"per_seconds":86400}],"recipient_scope":{"channels":["https"],"hosts":["pay.bank.example"],"max_recipients":1,"recipients":["recipient-0007"]},"valid_from":"2027-01-16T00:00:00Z","valid_until":"2028-01-16T00:00:00Z","value_ceiling":{"amount":"10000","currency":"USD"}}],"schedule_hash":"sha256:1e6df2a2fde69c1c1a54ed6e50057655adfb77ce310d1b0cdfe9601a44633d9e"}
```

---

## 5. Losslessness

### 5.1 The rendering

> **N7A-L-06 (the rendering is complete)**: A **rendering** shows a compiled result in the elements of the schedule. It MUST be a pure function of the compiled result, in the canonical form of N7A-S-04 and with the members of the fixture of §4.8. It MUST show every field of `role_envelope` under `role_limits`. It MUST have one row for each class envelope, and MUST show **every** field of it. Fields that correspond to a schedule element are shown as that element; an amount as a decimal string, an absent limit as `unlimited`, and a payment that cannot be made as `none`. Every other field is shown under `inherited`, by dimension and field name. `permitted` is `true` where `allowed_operations` contains the action class and `denied_operations` does not. A limit that does not exist MUST be shown as `unlimited`. It MUST NOT be left out.

*Why*: a missing line reads as "not applicable" when it means "no limit".

### 5.2 The residue reports

> **N7A-L-02 (every difference is reported)**: Every compilation MUST produce two reports with the members of the fixture of §4.8. The **schedule residue report** depends on the schedule, the mapping table and the engine's list only, and is the same for every role. The **role residue report** lists what the ancestor chain of one role narrows. Each entry MUST carry `row` (the address and action class, or `null` where the entry concerns the whole role), `element`, `kind`, `direction`, `authored` and `compiled`.
>
> | `kind` | Report | `direction` | When |
> | --- | --- | --- | --- |
> | `rounded` | schedule | `narrowing` | N7A-T-03 |
> | `unstated-element` | schedule | `neutral` | N7A-T-05 |
> | `derived-aggregate` | schedule | `neutral` | N7A-T-08 |
> | `more-specific-row-governs` | schedule | `neutral` | N7A-S-02 |
> | `unrecognised-element` | schedule | `widening` | N7A-T-06 |
> | `unenforceable-qualifier` | schedule | `widening` | N7A-L-07 |
> | `carried-not-enforced` | schedule | `widening` | the element is on the engine's list of elements it cannot apply |
> | `narrowed-by-composition` | role | `narrowing` | N7A-T-04 |
> | `counted-across-classes` | role | `narrowing` | N7A-T-02. `row` is `null` |
>
> The list of kinds is closed.

`narrowing` means that less is permitted than the schedule states. `widening` means that more is permitted, or that the compiler cannot show otherwise. `neutral` means that the entry records how the schedule was read.

> **N7A-L-04 (unknown is widening)**: Where a difference fits no kind, or its direction cannot be established, it MUST be reported as `unrecognised-element` with direction `widening`.

### 5.3 The check

> **N7A-L-01 (the round trip)**: On every compilation the implementation MUST compare each element of each row that governs the bound role with the same element of the rendering. Every difference, and every member of `inherited`, MUST be accounted for by a residue entry, unless both values permit exactly the same thing under `pact/02-operating-envelope.md@v1.2` N2-DM-10. A difference with no entry is a failed compilation, and nothing may bind.

> **N7A-L-05 (lossless is earned)**: A compilation is **lossless** only where that comparison finds no difference and both residue reports are empty. An implementation that reports a compilation as lossless in any other case MUST be treated as non-conforming, with `losslessness-overclaimed`.

### 5.4 A widening residue needs the approver

> **N7A-L-03 (no binding without acknowledgement)**: Where the schedule residue report has an entry of direction `widening`, nothing compiled from that schedule may bind until the authority that approved the schedule has acknowledged that report. The acknowledgement MUST be an **acknowledgement attestation**: the group **ATT** of §9.1 with `purpose` `residue-acknowledgement`, over the hash of the schedule residue report, verifiable under the acknowledging authority's own `principal_ref`. Where `BOD` acknowledges, its resolution MUST state the hash of that report. A resolution that approved the schedule without stating that hash is not an acknowledgement. A signature by the compiler, or under any other `principal_ref`, MUST NOT be accepted. An attestation that is absent, does not verify or signs another hash is no acknowledgement, and the condition is `residue-unacknowledged`.
>
> Entries of direction `narrowing` and `neutral` MUST be reported and MUST NOT prevent binding.
>
> An acknowledgement ends with the schedule it belongs to. Each new version of a schedule needs its own.

*Why*: GP-02 and GP-20. An operator who could accept a widening would be granting what only the approver can grant. The schedule expires (§3.6), so every accepted widening expires with it, without anyone having to remember (GP-13).

The compiler can produce the schedule residue report before the approval, because it does not depend on any role. One resolution can then state both hashes.

### 5.5 Conditions that no envelope can hold

> **N7A-L-07 (a condition that is not enforced is reported as such)**: Every entry of `qualifiers` MUST produce a residue entry `unenforceable-qualifier` of direction `widening`, with the qualifier as its `authored` value. The row MUST compile as if the qualifier were not there, and MUST NOT compile to anything wider than that. A report or rendering MUST NOT present a qualifier as a control.

Refusing a schedule that carries a qualifier would push the organization back to configuring by hand. Reporting it keeps the approver's words and shows that no machine applies them (GP-22).

### 5.6 What a new version loosens

> **N7A-L-08 (removed limits are put to the approver on their own)**: For every version after the first, the compiler MUST compare the schedule with the one it supersedes and produce a **schedule change report** with the members of the fixture below. For a split or a merge (N7A-S-04) it MUST compare the schedule with every schedule from which a row comes, taking all their rows together. `compared_with` holds the hash of each schedule compared, sorted. It MUST list, by row and element, with the value before and after:
>
> - every limit that now permits more, or of which that cannot be excluded, including a stated `aggregate_ceiling` that is now `unstated`;
> - a disposition that was `Blocked` and is `Held`, and every changed route between two held rows;
> - every qualifier and every unrecognized member that was removed or changed;
> - every changed `purpose_ref`;
> - every new row; and
> - every removed row whose roles now fall under a broader row of the same action class.
>
> Where the list is not empty, the schedule MUST NOT bind until the approving authority has signed that report: the group **ATT** of §9.1 with `purpose` `limits-removal`. Where `BOD` acts, this MUST be a resolution of its own, which states the hash of the report and is not the one that approves the schedule. A schedule bound without it is `limits-removal-unattested`.

*Why*: GP-14. A removed limit must not travel inside a routine renewal. GP-14 also asks for more authority to remove a control than to add one. Above `BOD` there is none, so this clause gives a separate decision and not a higher one.

**Worked case.** Version 2 of the schedule of §4.8 supersedes it. It is valid from `2028-01-01T00:00:00Z` to `2029-01-01T00:00:00Z`. The payment limit rises to 30,000, the qualifier is removed, and `ledger.read` becomes `Held` with the route of the other row. Nothing else changes.

| Artefact | Bytes | SHA-256 |
| --- | --- | --- |
| schedule, version 2 | 1500 | `70437abeb0eed1413189b6c8d05e52c386788e801384086bd55003ef0c6d9517` |
| change report | 704 | `a25cca0da9632e6bf16e1c592a0999c907d8d975b5b5b0784a19369138e4bbc8` |

Fixture change report:

```json
{"compared_with":["sha256:1e6df2a2fde69c1c1a54ed6e50057655adfb77ce310d1b0cdfe9601a44633d9e"],"entries":[{"after":"Held","before":"Blocked","element":"boundary_disposition","row":{"action_class":"ledger.read","address":"D1-R1-D1"}},{"after":[],"before":["Only for suppliers approved before the quarter began."],"element":"qualifiers","row":{"action_class":"payments.transfer","address":"D1-R1-D1"}},{"after":{"amount":"30000","currency":"USD"},"before":{"amount":"25000","currency":"USD"},"element":"value_ceiling","row":{"action_class":"payments.transfer","address":"D1-R1-D1"}}],"format":"pact-schedule-change-1","schedule_hash":"sha256:70437abeb0eed1413189b6c8d05e52c386788e801384086bd55003ef0c6d9517"}
```

---

## 6. The Correspondence Record

### 6.1 Contents

> **N7A-C-01 (correspondence is recorded)**: When a schedule binds a role, the implementation MUST first emit an **Authority Correspondence Record** for that role. It MUST identify:
>
> 1. the schedule: `schedule_id`, `schedule_version`, `schedule_hash`, `supersedes_hash` and its dates;
> 2. the bound role;
> 3. the compiled result, the role's own envelope, and for each action class its row, its class envelope, its disposition and its route;
> 4. the ancestor chain, the rendering and both residue reports;
> 5. the version of the mapping table;
> 6. the approving authority, the time of approval and the **approval attestation** (N7A-C-07);
> 7. where N7A-L-03 or N7A-L-08 requires one, the attestation it requires and the resolution behind it;
> 8. where the retained evidence is held (N7A-C-04).
>
> §9.1 gives the member that holds each. A role for which no record has been emitted is not bound.

> **N7A-C-03 (a hash of every artefact)**: The record MUST carry `schedule_hash`, `compiled_hash`, `role_envelope_hash`, `ancestor_chain_hash`, `rendering_hash`, `residue_report_hash` and `role_residue_hash`, one `envelope_hash` for each action class and, where N7A-L-08 requires a change report, `change_report_hash`. With any of them missing, that artefact could be replaced without anyone seeing it.

> **N7A-C-04 (the artefacts are kept)**: The canonical schedule, the compiled result, the ancestor chain, the rendering, both residue reports, the schedule change report, every document named by a `purpose_ref` and every resolution named on the record MUST be retained and retrievable for at least as long as the record. The record MUST carry the hash of each artefact that the compiler makes. An artefact whose hash does not match the record MUST be treated as unavailable.

*Why*: a hash shows that two things differ. It cannot show which field differs. Recompiling needs the ancestor chain as it was.

> **N7A-C-08 (a verdict leads to its record)**: The engine MUST use the class envelope as the `EffectiveEnvelope` of a verdict on a scheduled action class, and `role_envelope` for any other action of a bound role. `envelope_hash` on the verdict anchor (`pact/04-mcp-governance-enforcer.md@v1.12` N4-30) MUST be the hash of the JCS form of those `dimensions`. It then equals an `envelope_hash`, or the `role_envelope_hash`, of the record. The record of a verdict is the latest one before it with the same role by stable identifier and that hash. An implementation MUST be able to find the record from a verdict, and every verdict from a record. Where a bypass or a `force_install` changes the envelope, the verdict is joined through the hash of that grant to the record in force. A verdict of a bound role with no record is **unjoined**, and MUST be counted in the report.

*Why*: GP-23. The chain has to run both ways: from an action to its approval, and from an approval to what was done under it.

### 6.2 Carriage

> **N7A-C-02 (carriage)**: The record MUST be an Audit Anchor of subtype `pact_authority_correspondence` in the **`safety`** tier of `eatp/09-tiered-audit-dispatcher.md@v1.7`, in either framing of `eatp/02-trust-lineage-chain.md@v0.9` B-7. In substrate framing its event type is **`EXTERNAL_SIDE_EFFECT`**, because the list of event types is closed (B-3(a); `eatp/12-trust-vault-key-binding.md@v1.3` N12-AU-03). The binding MUST check the subtype against a closed list before it emits (B-3(b)). The payload is the profile of §9.1, and any other member MUST be rejected (B-7(c)).

### 6.3 Who approved

> **N7A-C-05 (all of it is signed)**: Every member of the record MUST be inside the signed bytes (`eatp/02-trust-lineage-chain.md@v0.9` B-7(c)), and a verifier MUST NOT rely on anything outside them (B-7(d)).

> **N7A-C-06 (the approving authority is a position)**: The record MUST name the approving authority by the address and stable identifier of its position (`pact/01-accountability-grammar.md@v1.2` N1-A-05). The common member `principal_ref` MUST be the lineage address of that authority and MUST NOT be `null`. It is not `signer_delegate_id`, which names the compiler. Where the position is `BOD`, the record carries the reference and date of its resolution, and a commitment to the name of the person who recorded it (N1-G-07a, N1-R-02). That person MUST be reported as having recorded the resolution and MUST NOT be reported as having approved it.

> **N7A-C-07 (the approval is an act)**: The record MUST carry an approval attestation: the group **ATT** of §9.1 with `purpose` `schedule-approval`, over `schedule_hash`, verifiable under the approving authority's own `principal_ref`. A signature by the compiler, or under any other `principal_ref`, MUST NOT be accepted. A record whose attestation is absent, does not verify or signs another hash is `authority-approval-unattested`, and establishes no correspondence.
>
> The attestation shows that the holder of this key signed this hash and this resolution reference. It does not show that a board met, or what it decided. Where a delegate holds the key for `BOD`, every report MUST describe that delegate as recording the resolution, never as approving the schedule.

*Why*: GP-01 and GP-21. The compiler signs the record, so everything else in it is the compiler's own statement.

The `safety` tier is chosen because this record answers who authorized an action. That tier keeps records for the longest period and is sealed at rotation.

---

## 7. Drift

### 7.1 Which schedule is current

A schedule is **current** from its `valid_from` until the earlier of its `valid_until` and the `valid_from` of an approved schedule that supersedes it. A superseded schedule MUST NOT establish correspondence. Nor may an expired one, one whose `valid_from` has not arrived, or one that N7A-D-08 has ended.

> **N7A-D-08 (a schedule ends with its authority)**: A schedule stops being current at once when its approving authority withdraws it by a signed act, when the lineage address under which it was approved is revoked or expires, or when the position that approved it is removed. The condition is `schedule-authority-ended`. Replacing a key, or the delegate who holds it for `BOD`, does not end the authority where the delegation lineage records the replacement. Nor does a vacancy, for which `pact/01-accountability-grammar.md@v1.2` N1-V-05 to N1-V-10a provide.
>
> The implementation MUST notify the approving authority of the end of a schedule at least 60 days before `valid_until`, or when the schedule binds if that is later. Every report MUST show the date.

**Drift** is any difference between what a current record says was approved and what is in force. It has four causes: the class envelope or the role's own envelope was changed; an ancestor's envelope was changed; the disposition, the route or a gradient zone was changed; or an engine stopped applying an element.

### 7.2 Detection

> **N7A-D-01 (compare every field)**: To test a role, the implementation MUST compute its class envelopes as N7A-T-04 states from the envelopes now in force, and compare **every field** of each, and of `role_envelope`, with the retained approved value. It MUST also read every class envelope and every role envelope that **the engine holds** for that role, and compare those in the same way. One that the engine holds and the record does not, one that it lacks, or one that differs is drift. The implementation MUST NOT take the engine's envelopes from the store it compiled them from. It MUST also compare the disposition, every part of the escalation route, and the engine's list of elements it cannot apply. A gradient zone that lets an action beyond an approved limit proceed counts as a disposition of `AutoApproved` or `Flagged`. Any difference is **`authority-correspondence-drift`**, except where both values permit exactly the same thing under N2-DM-02 to N2-DM-10 of `pact/02-operating-envelope.md@v1.2`. A comparison of the schedule's own elements alone is not enough: it cannot see a removed denial, a wider `pii_handling`, a new data source or longer hours.
>
> **A role that has moved.** The implementation MUST find the current address of the bound role, of every scope and of the route's role from their stable identifiers, and work out the governing rows again. A changed address or governing row is drift of unknown direction in every action class it affects.
>
> A role in force with no record is `authority-uncorresponded`. A role whose only record names a schedule that is superseded or expired is `schedule-superseded` or `schedule-expired`. A role whose schedule has ended with its authority is `schedule-authority-ended` (N7A-D-08). None of the four may be reported as "no drift". In all four cases every action of that role MUST be `Blocked`, except as N7A-D-10 allows for an expired schedule.
>
> **Transition.** When an organization binds its first schedule, it MAY record one date, no later than one reporting cycle after that schedule's `valid_from`. Until that date a role with no record is counted and named in the report and is not blocked. The date MUST NOT be extended, and is not available to a role that has ever had a record. The report and its anchor MUST show it.

*Why*: GP-19 and GP-23. An action with no approved limit behind it cannot be traced to an approval. `Blocked` is used and not `Held`, because a supervisor can release a held action.

### 7.3 When to compare

> **N7A-D-02 (three triggers)**: The comparison of N7A-D-01 MUST run:
>
> 1. **on every change** to the structure or to an envelope on the role's path, to an envelope the engine holds, to its disposition, route or gradient zones, or to the engine's list, before the change applies to a new action;
> 2. **in a sweep** of every principal in the inventory; and
> 3. **before each report**, in a sweep that completes after the reporting cycle ends and before the report is made.

> **N7A-D-03 (interval of the sweep)**: Two sweeps MUST NOT be further apart than one reporting cycle, and a reporting cycle MUST NOT be longer than one quarter, which here is 92 days.

*Why*: a change made outside the governed path, or a restored backup, raises no event. The sweep finds it. GP-19 asks for a stated period.

### 7.4 What stops

> **N7A-D-04 (widened drift blocks)**: The direction of drift MUST be established for each field of each action class, by the test "no wider than" of `pact/02-operating-envelope.md@v1.2` §3.2 and N2-DM-10. The order of dispositions, from the least permissive, is `Blocked`, `Held`, `Flagged`, `AutoApproved`.
>
> - **Widened**: at least one field, or the disposition, permits more. Every action of that class MUST be `Blocked`.
> - **Unknown**: the direction cannot be established. A change to an escalation route is unknown. It MUST be treated as widened.
> - **Narrowed**: every difference permits less. It MUST be reported and MUST NOT block.
>
> A widened or unknown difference in `role_envelope` affects every action class of the role. Action classes without drift MUST NOT be blocked for it. Only a new correspondence record or a reverted envelope ends the block. No supervisor, bypass or approval of a single action may end it.
>
> The start and the end MUST each be recorded as an Audit Anchor `pact_correspondence_drift` (§9.1). The same applies to the conditions `authority-uncorresponded`, `schedule-superseded`, `schedule-expired` and `schedule-authority-ended`.
>
> **Recorded widenings.** `pact/02-operating-envelope.md@v1.2` N2-MT-06 allows two ways to exceed a standing envelope: an emergency bypass (N2-EB-01) and a `force_install` (`pact/05-envelope-schema.md@v1.7` N7-FI-01, N7-FI-02). While one is recorded, in force and within its own grant, what it widens is not drift and is not blocked. It MUST be reported as an authority that the schedule does not contain (N7A-R-01). Anything beyond the grant, or after it ends, is drift.

*Why*: GP-20. A difference from the approved position is recorded or it is an exception. Holding a tightened limit would stop work because someone reduced a risk.

> **N7A-D-07 (missing evidence blocks every class)**: The action classes that are affected MUST be found by comparing the retained artefacts of N7A-C-04. Where one of them is unavailable, the direction is unknown for **every** action class of the role. An implementation MUST NOT work out the classes from hashes alone, and MUST NOT read a missing artefact as no drift.

> **N7A-D-10 (one emergency continuation)**: Where a schedule has **expired** and no newer one is current, `BOD`, or a role that may approve a Tier 3 bypass under `pact/02-operating-envelope.md@v1.2` N2-EB-01 and N2-EB-01c, MAY continue its last approved limits for named roles. All of these MUST hold:
>
> - **Once.** It happens once for a schedule version, whatever the roles, and MUST NOT be extended or repeated.
> - **Short.** It starts within 72 hours after `valid_until` and ends at most 72 hours after it starts.
> - **Read to its new end.** For this clause only, the schedule's `valid_until` is read as `ends_at` in every class envelope. Retained bytes, hashes and running counts do not change.
> - **Never wider.** Each action is judged under the retained compiled result, intersected with what is in force now. Drift is tested and blocked as before. No bypass and no `force_install` applies to a role while it is continued.
> - **Within the approver's own limits.** No role is continued whose `role_envelope` is wider on any field than the approver's standing Effective Envelope.
> - **Recorded.** Before it takes effect it is signed by the approver and emitted as the anchor `pact_schedule_continuation` (§9.1).
> - **Reported.** `BOD` is told when it starts, and it is in the next report.
>
> It ends early when any newer version of the schedule becomes current, or when N7A-D-08 applies. It is not available for a role that is uncorresponded, for a superseded schedule, for drift, or for a schedule that ended with its authority. A request that fails a test is `continuation-refused`, and the actions stay `Blocked`.

*Why*: GP-13. The exemption is granted once, ends by itself and is counted. It keeps an organization running for three days while its board meets. It does not replace the board's decision.

### 7.5 Coverage

> **N7A-D-05 (a result states what it covered)**: The result of a sweep MUST state the number of principals in the inventory; the number compared; the number uncorresponded; the number whose schedule is superseded, expired or ended with its authority; the number that could not be compared for another reason; each principal not compared, with its reason; and the time the sweep completed. The first number MUST equal the sum of the next four. A result that states a drift count without these is `drift-result-uncovered` and is non-conforming.

*Why*: GP-22. "No drift" over part of the estate is not evidence about the rest.

### 7.6 Model drift is something else

> **N7A-D-06 (no mixed metric)**: Correspondence drift MUST be reported apart from model drift, and MUST NOT be added to it in any metric. One is cured by an approval or a reverted setting, the other by work on the model.

### 7.7 A live test

> **N7A-D-09 (the block is exercised)**: At least once every 12 months, and for each enforcing engine, the organization MUST show in the estate it runs that an action beyond an approved limit is blocked, and that a difference it introduces is found and blocked. The test MUST NOT cause the effect that it tests for. Its date, result and evidence MUST be in the next report. An engine with no passed test in the last 12 months MUST be reported as untested.

*Why*: GP-09.

---

## 8. Reporting to the board

### 8.1 The Correspondence Report

> **N7A-R-01 (content)**: A **Correspondence Report** covers one `schedule_id`, and MUST be valid under the schema of §8.4 and in the canonical form of N7A-S-04. Principals are named by role, never by a person's name. It MUST carry:
>
> | Section | Content |
> | --- | --- |
> | Approval | `schedule_id`, version, hash, approval date, `valid_until`, approving authority, whether a delegate recorded the approval for `BOD`, mapping-table version, and whether every attestation verifies |
> | Exposure | For each row, the number of roles it binds and, where it states a value and a rate, the product for one role and for all of them |
> | Coverage | Every figure and name of N7A-D-05 |
> | Enforcement | The number of compared principals that enforce and the number that do not, with the second group named. A principal enforces only where every verdict it received in the cycle has `mode` `Strict` (`pact/04-mcp-governance-enforcer.md@v1.12` N4-30). Any `Shadow` verdict counts as not enforcing. So does a principal with no verdict, with that as its reason |
> | Drift | Widened and narrowed, counted apart; for each case the principal, action classes, fields, first and last time, and what was blocked |
> | Releases | The number of held actions released beyond a limit of the schedule in the cycle; for each role, action class and releasing role, the number and the total amount |
> | Residue | The number of entries in force of each direction, and every `widening` entry with its acknowledgement |
> | Recorded widenings | The number of principals widened by an emergency bypass and by a `force_install`; for each, the fields, the approver and the end |
> | Continuation | Any continuation under N7A-D-10: who approved it, for how many roles, its start and its end |
> | Joins | The number of unjoined verdicts (N7A-C-08) |
> | Live tests | For each engine, the date and result of the last test (N7A-D-09) |
> | Transition | Where N7A-D-01 allows one, its date and the principals it covers |
> | Sweep | The time it completed |
>
> Unknown drift is counted as widened. Widened and narrowed counts MUST NOT be added together. Neither enforcement figure may be given only as a percentage.

*Why*: GP-19 and GP-22. In Shadow mode a blocked action still happens, so a report without the mode can show an approved limit that never stopped anything.

> **N7A-R-02 (every cycle)**: A report MUST be produced in every reporting cycle, whether or not drift was found, for every current schedule. It MUST also be produced for every schedule that has expired or that N7A-D-08 has ended, until a newer version is current or every role that it bound is bound by another schedule or is no longer in force. A cycle with no report is `correspondence-report-missing`.

> **N7A-R-03 (the report is anchored)**: Each report MUST be emitted as an Audit Anchor of subtype `pact_correspondence_report` in the `delegation` tier of `eatp/09-tiered-audit-dispatcher.md@v1.7`, carried as N7A-C-02 states, with the profile of §9.1. It carries the cycle, the counts and the hash of the report. The report MUST be retained as long as the anchor. A missing cycle then shows as a gap between the `cycle_end` of one anchor and the `cycle_start` of the next.

### 8.2 Three questions

> **N7A-R-04 (the report answers three questions)**: A reader MUST be able to answer these from the report alone:
>
> 1. **Could the schedule be compiled?** From the approval section and the absence of a schedule error of §9.
> 2. **What did translation change?** From the residue section. An empty `widening` list means that no widening is in force. It does not mean that the translation was lossless. The report MUST also give the number of narrowing and of neutral entries.
> 3. **Is what was approved still in force?** From coverage, enforcement, drift, recorded widenings and the time of the sweep, read together.

### 8.3 Relation to governance telemetry

*This section is informative.* This specification counts principals. Governance telemetry counts verdicts, for example the share of actions held, released or ended by a deadline. Coverage of principals (N7A-D-05) and coverage of verdicts are different figures, and one does not stand for the other.

### 8.4 The report schema

This JSON Schema is normative. The figures MUST also agree with one another as §9.1 states, and each count MUST equal what the lists show.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "PACT-07 Correspondence Report, pact-correspondence-report-1",
  "type": "object",
  "additionalProperties": false,
  "required": [
    "report_format",
    "cycle_start",
    "cycle_end",
    "sweep_completed_at",
    "approval",
    "exposure",
    "coverage",
    "enforcement",
    "drift",
    "releases",
    "residue",
    "recorded_widenings",
    "continuation",
    "verdicts_unjoined",
    "live_tests"
  ],
  "properties": {
    "report_format": {"const": "pact-correspondence-report-1"},
    "cycle_start": {"$ref": "#/$defs/time"},
    "cycle_end": {"$ref": "#/$defs/time"},
    "sweep_completed_at": {"$ref": "#/$defs/time"},
    "approval": {
      "type": "object",
      "additionalProperties": false,
      "required": [
        "schedule_id",
        "schedule_version",
        "schedule_hash",
        "approved_at",
        "valid_until",
        "approving_authority",
        "resolution_reference",
        "recorded_by_delegate",
        "mapping_table_version",
        "attestations_unverified",
        "transition_until"
      ],
      "properties": {
        "schedule_id": {"$ref": "#/$defs/code"},
        "schedule_version": {"type": "integer", "minimum": 1},
        "schedule_hash": {"$ref": "#/$defs/hash"},
        "approved_at": {"$ref": "#/$defs/time"},
        "valid_until": {"$ref": "#/$defs/time"},
        "approving_authority": {"$ref": "#/$defs/role"},
        "resolution_reference": {"anyOf": [{"type": "null"}, {"$ref": "#/$defs/reference"}]},
        "recorded_by_delegate": {"type": "boolean"},
        "mapping_table_version": {"type": "string"},
        "attestations_unverified": {"type": "integer", "minimum": 0},
        "transition_until": {"anyOf": [{"type": "null"}, {"$ref": "#/$defs/time"}]}
      }
    },
    "exposure": {
      "type": "array",
      "items": {
        "type": "object",
        "additionalProperties": false,
        "required": ["row", "roles", "for_one_role", "for_all_roles"],
        "properties": {
          "row": {"$ref": "#/$defs/row"},
          "roles": {"type": "integer", "minimum": 0},
          "for_one_role": {"anyOf": [{"type": "null"}, {"$ref": "#/$defs/total"}]},
          "for_all_roles": {"anyOf": [{"type": "null"}, {"$ref": "#/$defs/total"}]}
        }
      }
    },
    "coverage": {
      "type": "object",
      "additionalProperties": false,
      "required": ["in_inventory", "compared", "uncorresponded", "lapsed", "not_comparable", "not_compared"],
      "properties": {
        "in_inventory": {"type": "integer", "minimum": 0},
        "compared": {"type": "integer", "minimum": 0},
        "uncorresponded": {"type": "integer", "minimum": 0},
        "lapsed": {"type": "integer", "minimum": 0},
        "not_comparable": {"type": "integer", "minimum": 0},
        "not_compared": {
          "type": "array",
          "items": {
            "type": "object",
            "additionalProperties": false,
            "required": ["role", "reason"],
            "properties": {
              "role": {"$ref": "#/$defs/role"},
              "reason": {"enum": ["uncorresponded", "superseded", "expired", "authority_ended", "unreachable", "evidence_missing"]}
            }
          }
        }
      }
    },
    "enforcement": {
      "type": "object",
      "additionalProperties": false,
      "required": ["enforcing", "not_enforcing", "named"],
      "properties": {
        "enforcing": {"type": "integer", "minimum": 0},
        "not_enforcing": {"type": "integer", "minimum": 0},
        "named": {
          "type": "array",
          "items": {
            "type": "object",
            "additionalProperties": false,
            "required": ["role", "reason"],
            "properties": {"role": {"$ref": "#/$defs/role"}, "reason": {"enum": ["shadow_verdict", "no_verdict"]}}
          }
        }
      }
    },
    "drift": {
      "type": "object",
      "additionalProperties": false,
      "required": ["widened", "narrowed", "cases"],
      "properties": {
        "widened": {"type": "integer", "minimum": 0},
        "narrowed": {"type": "integer", "minimum": 0},
        "cases": {
          "type": "array",
          "items": {
            "type": "object",
            "additionalProperties": false,
            "required": ["drift_id", "role", "condition", "action_classes", "fields", "detected_at", "ended_at", "effect"],
            "properties": {
              "drift_id": {"$ref": "#/$defs/code"},
              "role": {"$ref": "#/$defs/role"},
              "condition": {"enum": ["widened", "unknown", "narrowed", "uncorresponded", "superseded", "expired", "authority_ended"]},
              "action_classes": {"type": "array", "items": {"type": "string"}},
              "fields": {"type": "array", "items": {"type": "string"}},
              "detected_at": {"$ref": "#/$defs/time"},
              "ended_at": {"anyOf": [{"type": "null"}, {"$ref": "#/$defs/time"}]},
              "effect": {"enum": ["blocked", "reported", "continued"]}
            }
          }
        }
      }
    },
    "releases": {
      "type": "object",
      "additionalProperties": false,
      "required": ["count", "items"],
      "properties": {
        "count": {"type": "integer", "minimum": 0},
        "items": {
          "type": "array",
          "items": {
            "type": "object",
            "additionalProperties": false,
            "required": ["role", "action_class", "released_by", "count", "total"],
            "properties": {
              "role": {"$ref": "#/$defs/role"},
              "action_class": {"type": "string"},
              "released_by": {"$ref": "#/$defs/role"},
              "count": {"type": "integer", "minimum": 0},
              "total": {"anyOf": [{"type": "null"}, {"$ref": "#/$defs/amount"}]}
            }
          }
        }
      }
    },
    "residue": {
      "type": "object",
      "additionalProperties": false,
      "required": ["widening", "narrowing", "neutral", "widening_entries"],
      "properties": {
        "widening": {"type": "integer", "minimum": 0},
        "narrowing": {"type": "integer", "minimum": 0},
        "neutral": {"type": "integer", "minimum": 0},
        "widening_entries": {
          "type": "array",
          "items": {
            "type": "object",
            "additionalProperties": false,
            "required": ["row", "element", "kind", "acknowledged"],
            "properties": {
              "row": {"anyOf": [{"type": "null"}, {"$ref": "#/$defs/row"}]},
              "element": {"type": "string"},
              "kind": {"type": "string"},
              "acknowledged": {"type": "boolean"}
            }
          }
        }
      }
    },
    "recorded_widenings": {
      "type": "object",
      "additionalProperties": false,
      "required": ["by_bypass", "by_force_install", "items"],
      "properties": {
        "by_bypass": {"type": "integer", "minimum": 0},
        "by_force_install": {"type": "integer", "minimum": 0},
        "items": {
          "type": "array",
          "items": {
            "type": "object",
            "additionalProperties": false,
            "required": ["role", "kind", "fields", "approver", "ends_at", "anchor_hash"],
            "properties": {
              "role": {"$ref": "#/$defs/role"},
              "kind": {"enum": ["emergency_bypass", "force_install"]},
              "fields": {"type": "array", "items": {"type": "string"}},
              "approver": {"$ref": "#/$defs/role"},
              "ends_at": {"anyOf": [{"type": "null"}, {"$ref": "#/$defs/time"}]},
              "anchor_hash": {"$ref": "#/$defs/hash"}
            }
          }
        }
      }
    },
    "continuation": {
      "anyOf": [
        {"type": "null"},
        {
          "type": "object",
          "additionalProperties": false,
          "required": ["approver", "starts_at", "ends_at", "roles", "anchor_hash"],
          "properties": {
            "approver": {"$ref": "#/$defs/role"},
            "starts_at": {"$ref": "#/$defs/time"},
            "ends_at": {"$ref": "#/$defs/time"},
            "roles": {"type": "integer", "minimum": 0},
            "anchor_hash": {"$ref": "#/$defs/hash"}
          }
        }
      ]
    },
    "verdicts_unjoined": {"type": "integer", "minimum": 0},
    "live_tests": {
      "type": "array",
      "items": {
        "type": "object",
        "additionalProperties": false,
        "required": ["engine", "tested_at", "passed", "evidence_ref"],
        "properties": {
          "engine": {"$ref": "#/$defs/code"},
          "tested_at": {"anyOf": [{"type": "null"}, {"$ref": "#/$defs/time"}]},
          "passed": {"type": "boolean"},
          "evidence_ref": {"anyOf": [{"type": "null"}, {"$ref": "#/$defs/reference"}]}
        }
      }
    }
  },
  "$defs": {
    "code": {"type": "string", "maxLength": 64, "pattern": "^[a-z0-9]+(-[a-z0-9]+)*$"},
    "hash": {"type": "string", "pattern": "^sha256:[0-9a-f]{64}$"},
    "time": {"type": "string", "pattern": "^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}Z$"},
    "reference": {"type": "string", "pattern": "^[!-~]{1,200}$"},
    "role": {
      "type": "object",
      "additionalProperties": false,
      "required": ["address", "stable_id"],
      "properties": {"address": {"type": "string"}, "stable_id": {"type": "string", "minLength": 1}}
    },
    "row": {
      "type": "object",
      "additionalProperties": false,
      "required": ["address", "action_class"],
      "properties": {"address": {"type": "string"}, "action_class": {"type": "string"}}
    },
    "amount": {
      "type": "object",
      "additionalProperties": false,
      "required": ["amount", "currency"],
      "properties": {"amount": {"type": "string"}, "currency": {"type": "string"}}
    },
    "total": {
      "type": "object",
      "additionalProperties": false,
      "required": ["amount", "currency", "per_seconds"],
      "properties": {"amount": {"type": "string"}, "currency": {"type": "string"}, "per_seconds": {"type": "integer", "minimum": 1}}
    }
  }
}
```

**Fixture.** An illustrative report for the schedule of §4.8. Its hash is the `report_hash` of §9.2.

| Artefact | Bytes | SHA-256 |
| --- | --- | --- |
| report | 3097 | `7bf7d4bfa6e43ab20a3e3220096511e3c590b05d874b02df5ffe9ff8c95dba8c` |

Fixture report:

```json
{"approval":{"approved_at":"2027-01-14T00:00:00Z","approving_authority":{"address":"","stable_id":"bod-0001"},"attestations_unverified":0,"mapping_table_version":"1.0","recorded_by_delegate":true,"resolution_reference":"board-resolution-0001","schedule_hash":"sha256:1e6df2a2fde69c1c1a54ed6e50057655adfb77ce310d1b0cdfe9601a44633d9e","schedule_id":"limits-schedule-01","schedule_version":1,"transition_until":null,"valid_until":"2028-01-16T00:00:00Z"},"continuation":null,"coverage":{"compared":7,"in_inventory":10,"lapsed":0,"not_comparable":1,"not_compared":[{"reason":"unreachable","role":{"address":"D1-R1-D1-R1-T7-R1","stable_id":"role-0207"}},{"reason":"uncorresponded","role":{"address":"D1-R1-D1-R1-T8-R1","stable_id":"role-0208"}},{"reason":"uncorresponded","role":{"address":"D1-R1-D1-R1-T9-R1","stable_id":"role-0209"}}],"uncorresponded":2},"cycle_end":"2027-04-16T00:00:00Z","cycle_start":"2027-01-16T00:00:00Z","drift":{"cases":[{"action_classes":["ledger.read","payments.transfer"],"condition":"widened","detected_at":"2027-02-01T09:00:00Z","drift_id":"drift-0001","effect":"blocked","ended_at":null,"fields":["operational.denied_operations"],"role":{"address":"D1-R1-D1-R1-D1-R1","stable_id":"role-0105"}},{"action_classes":["payments.transfer"],"condition":"narrowed","detected_at":"2027-03-02T09:00:00Z","drift_id":"drift-0002","effect":"reported","ended_at":null,"fields":["financial.max_transaction_amount"],"role":{"address":"D1-R1-D1-R1-T1-R1","stable_id":"role-0201"}}],"narrowed":1,"widened":1},"enforcement":{"enforcing":6,"named":[{"reason":"shadow_verdict","role":{"address":"D1-R1-D1-R1-T6-R1","stable_id":"role-0206"}}],"not_enforcing":1},"exposure":[{"for_all_roles":null,"for_one_role":null,"roles":8,"row":{"action_class":"ledger.read","address":"D1-R1-D1"}},{"for_all_roles":{"amount":"40000000","currency":"USD","per_seconds":86400},"for_one_role":{"amount":"5000000","currency":"USD","per_seconds":86400},"roles":8,"row":{"action_class":"payments.transfer","address":"D1-R1-D1"}}],"live_tests":[{"engine":"engine-01","evidence_ref":"live-test-0003:v1","passed":true,"tested_at":"2027-02-10T00:00:00Z"}],"recorded_widenings":{"by_bypass":0,"by_force_install":1,"items":[{"anchor_hash":"sha256:7777777777777777777777777777777777777777777777777777777777777777","approver":{"address":"D1-R1-D1-R1","stable_id":"role-0104"},"ends_at":"2027-06-30T00:00:00Z","fields":["communication.allowed_channels"],"kind":"force_install","role":{"address":"D1-R1-D1-R1-T3-R1","stable_id":"role-0203"}}]},"releases":{"count":3,"items":[{"action_class":"payments.transfer","count":3,"released_by":{"address":"D1-R1-D1-R1","stable_id":"role-0104"},"role":{"address":"D1-R1-D1-R1-T2-R1","stable_id":"role-0202"},"total":{"amount":"81000","currency":"USD"}}]},"report_format":"pact-correspondence-report-1","residue":{"narrowing":91,"neutral":2,"widening":1,"widening_entries":[{"acknowledged":true,"element":"qualifiers","kind":"unenforceable-qualifier","row":{"action_class":"payments.transfer","address":"D1-R1-D1"}}]},"sweep_completed_at":"2027-04-16T07:30:00Z","verdicts_unjoined":0}
```

---

## 9. Error codes

An implementation MUST emit the code when the condition occurs.

| Code | Condition |
| --- | --- |
| `schedule-invalid` | The schedule fails the schema of §3.6 or one of the checks below it |
| `schedule-row-incomplete` | A row lacks an element or leaves one blank (N7A-S-01) |
| `schedule-scope-unresolvable` | A scope contains no role in force (N7A-S-02) |
| `schedule-scope-ambiguous` | Two rows of equal specificity and the same action class, or two current schedules, bind the same role (N7A-S-02) |
| `action-class-not-scheduled` | No row governs the action class for that role (N7A-T-02) |
| `schedule-currency-mismatch` | Two currencies meet in one row or on one path (N7A-T-04) |
| `limits-removal-unattested` | A new version loosens a limit and nobody signed the change report (N7A-L-08) |
| `schedule-lineage-conflict` | Two approved schedules share an identifier and version, or a row moved to another schedule without a split or merge decided by `BOD` (N7A-S-04) |
| `escalation-route-invalid` | The route names no role, or its deadline or default is missing or out of range (N7A-S-03) |
| `wrong-classification-vocabulary` | A schedule uses a bare wire token (N7A-S-05) |
| `losslessness-overclaimed` | A compilation is called lossless and is not (N7A-L-05) |
| `residue-unacknowledged` | A widening residue has no valid acknowledgement (N7A-L-03) |
| `authority-approval-unattested` | The approval attestation is absent, invalid or signs another hash (N7A-C-07) |
| `authority-correspondence-drift` | What is in force differs from what was approved (N7A-D-01) |
| `authority-uncorresponded` | A role in force has no record (N7A-D-01) |
| `schedule-superseded`, `schedule-expired`, `schedule-authority-ended` | The role's record names a schedule that is no longer current (N7A-D-01) |
| `continuation-refused` | A continuation fails a test of N7A-D-10 |
| `drift-result-uncovered` | A drift count without its coverage (N7A-D-05) |
| `correspondence-report-missing` | A cycle ended without a report (N7A-R-02) |

These are not reason codes of `pact/04-mcp-governance-enforcer.md@v1.12` N4-21, which lists causes of unavailability. Where this specification requires `Blocked`, `reason.code` on the verdict anchor MUST be the code of this section, with empty `bounds` and with `gradient_owner` and `gradient_owner_stable_id` `null`. `envelope_hash` follows N7A-C-08. An action that is beyond the role's own envelope is not such a case: it is `Blocked` by a dimension, and the anchor names that dimension.

### 9.1 Audit Anchor profiles

Each Audit Anchor that this specification requires has the profile below. The clause in the Owner column fixes what must be recorded; the profile fixes how it is written.

**How to read a profile.** The layout, the common members and the conventions are those of `eatp/02-trust-lineage-chain.md@v0.9` Element 5: B-0 to B-7 and *Profile conventions*. The tables do not repeat the common members `record_format`, `principal_ref`, `subtype`, `severity`, `verification_level` and `tier`, or, in substrate framing, `alg_id` and `anchor`. `s` is a string, `int` an integer, `h` a hash, `t` a time in whole seconds, `c` a commitment, `obj` an object and `[x]` an array of `x`. A type followed by `?` may be `null`, only in the case stated. **ROLE** is an `obj` with `address` `s` and `stable_id` `s`; `BOD` is its stable identifier and the empty address. `outcome` has exactly the members `status` and `result`, both `s`. A severity shown as null is JSON `null`. A *conditional* member is present exactly when its condition holds, and any other member is rejected.

**Group AUTH** is `authorised_by` **ROLE** and, where `BOD` acted, `resolution` `obj`: `reference` `s`, a reference in the form of `eatp/02` *Reasons for an override*, never prose; `date` `t`; `recorded_by_sd` `c`, a commitment to the name of the person who recorded the resolution.

**Group ATT**, an attestation, is an `obj` with exactly `alg_id` `s`; `purpose` `s`: `schedule-approval`, `residue-acknowledgement`, `limits-removal` or `schedule-continuation`; `principal_ref` `s`, the address the signature was made under; `signed_hash` `h`; `resolution_reference` `s?`, the resolution on which the signer acts, `null` only where `BOD` did not act; `signed_at` `t`; and `signature` `s`, in unpadded base64url. The signature covers the JCS form of the object without `signature`. A verifier MUST check that the key is one that the delegation lineage gives to `principal_ref`, that `principal_ref` equals that of the anchor and differs from the lineage address of the compiler, that `resolution_reference` equals `reference` of the resolution that the anchor gives for that purpose, and that `signed_hash` equals the hash named below. Where `BOD` acted, the resolution itself MUST state `signed_hash`, and a verifier MUST check that in the retained resolution. A resolution that does not state the hash supports no attestation over it.

| Subtype | Owner | Tier | Severity | `outcome` status / result |
| --- | --- | --- | --- | --- |
| `pact_authority_correspondence` | N7A-C-01 to N7A-C-08 | `safety` | null | `completed` / `authority_correspondence` |
| `pact_correspondence_drift` | N7A-D-01, N7A-D-04, N7A-D-08 | `safety` | `HIGH` where `effect` is `blocked`, otherwise null | `completed` / `correspondence_drift` |
| `pact_schedule_continuation` | N7A-D-10 | `safety` | `HIGH` | `completed` / `schedule_continuation` |
| `pact_correspondence_report` | N7A-R-01, N7A-R-03 | `delegation` | null | `completed` / `correspondence_report` |

`pact_authority_correspondence`:

| Member | Type | Content |
| --- | --- | --- |
| `schedule_id`, `schedule_version` | `s`, `int` | As in the schedule |
| `schedule_hash` | `h` | The canonical schedule |
| `supersedes_hash` | `h?` | As in the schedule; `null` only for version 1 |
| `valid_from`, `valid_until` | `t` | As in the schedule |
| `bound_role` | **ROLE** | The role that is bound |
| `compiled_hash`, `role_envelope_hash` | `h` | The compiled result, and its `role_envelope` |
| `ancestor_chain_hash`, `rendering_hash` | `h` | §4.8 names the artefacts |
| `residue_report_hash`, `role_residue_hash` | `h` | The schedule residue report and the role residue report |
| `change_report_hash` | `h?` | The schedule change report; `null` only where N7A-L-08 requires none |
| `evidence_ref` | `s` | A reference to the retained artefacts, in the form of `eatp/02` *Reasons for an override* |
| **AUTH** | | The position that approved |
| `approved_at` | `t` | The time of approval |
| `classes` | `[obj]`, sorted by `action_class` | One for each class envelope: `action_class` `s`; `scope` **ROLE**, that of the governing row; `envelope_hash` `h`, over the `dimensions` of that class; `boundary_disposition` `s`; `escalation_route` `obj?`: `role` **ROLE**, `deadline_seconds` `int`, `default_on_timeout` `s`; `null` where the disposition is `Blocked` |
| `mapping_table_version` | `s` | §4.2 |
| `approval_attestation` | **ATT** | `signed_hash` equals `schedule_hash` |

*Conditional*: `acknowledgement_attestation` **ATT**, present where the schedule residue report has an entry of direction `widening`; its `signed_hash` equals `residue_report_hash`. `removal_attestation` **ATT**, present where the schedule change report has an entry; its `signed_hash` equals `change_report_hash`. `acknowledgement_resolution` and `removal_resolution`, `obj` with the members of `resolution`, each present with its attestation where `BOD` acted. The first may repeat the resolution of approval, if that resolution states both hashes. The second MUST NOT.

A verifier MUST check that a row of the retained schedule contains `bound_role` for each entry of `classes`. If none does, the record establishes no correspondence for that action class.

`pact_correspondence_drift`, every member always present. One anchor opens a case and one ends it:

| Member | Type | Content |
| --- | --- | --- |
| `drift_id` | `s` | A code for the case, the same on both anchors |
| `state` | `s` | `detected` or `ended` |
| `condition` | `s` | `widened`, `unknown`, `narrowed`, `uncorresponded`, `superseded`, `expired` or `authority_ended` |
| `bound_role` | **ROLE** | The role |
| `schedule_id`, `schedule_version`, `schedule_hash`, `correspondence_anchor_hash` | `s?`, `int?`, `h?`, `h?` | The record compared against; all `null` where `condition` is `uncorresponded` |
| `action_classes` | `[s]` | The affected classes; empty where every action of the role is affected |
| `fields` | `[s]` | The fields that differ, by dimension and name; also `scope`, for a move, `boundary_disposition`, `escalation_route` and `unsupported_elements`; empty where no comparison was possible |
| `approved_hash`, `in_force_hash` | `h?` | The approved compiled result, and the same artefact with what is in force or what the engine holds; `null` where it cannot be computed |
| `effect` | `s` | `blocked`; `reported` where `condition` is `narrowed`, or during a transition; `continued` where `condition` is `expired` and N7A-D-10 applies |
| `detected_at` | `t` | The time of detection |
| `ended_by` | `s?` | `new_record`, `reverted` or `role_not_in_force`; `null` while `state` is `detected` |
| `detection_anchor_hash` | `h?` | The hash of the anchor that opened the case; `null` while `state` is `detected` |

Where a case changes its condition, its classes, its fields or its effect, the implementation MUST open a new case, and MUST end the old one only when its own cause has ended.

`pact_schedule_continuation`, every member always present:

| Member | Type | Content |
| --- | --- | --- |
| `schedule_id`, `schedule_version`, `schedule_hash` | `s`, `int`, `h` | The schedule that expired |
| `roles` | `[obj]` | Each **ROLE** whose limits continue |
| `reason_ref` | `s` | A reference, in the form of `eatp/02` *Reasons for an override* |
| `starts_at`, `ends_at` | `t` | N7A-D-10 |
| **AUTH** | | The approver |
| `approver_envelope_hash` | `h` | The approver's standing Effective Envelope; for `BOD`, the Root Envelope |
| `continuation_attestation` | **ATT** | `signed_hash` is the hash of the object with exactly `schedule_hash`, `roles`, `reason_ref`, `starts_at` and `ends_at` as on this anchor |

`pact_correspondence_report`, every member always present:

| Member | Type | Content |
| --- | --- | --- |
| `cycle_start`, `cycle_end` | `t` | The reporting cycle. `cycle_start` equals the `cycle_end` of the report before it, or the `valid_from` of version 1 |
| `schedule_id`, `schedule_version`, `schedule_hash`, `approved_at`, `valid_until`, `mapping_table_version` | `s`, `int`, `h`, `t`, `t`, `s` | As on the correspondence record |
| `approving_authority` | **ROLE** | The position that approved the schedule |
| `in_inventory` | `int` | The principals in force that this schedule's scopes contain, and those that no schedule binds |
| `compared`, `uncorresponded`, `lapsed`, `not_comparable` | `int` | N7A-D-05. `lapsed` counts superseded, expired and ended with its authority. The four add up to `in_inventory` |
| `enforcing`, `not_enforcing` | `int` | They add up to `compared` |
| `drift_widened`, `drift_narrowed` | `int` | Principals. One that is wider in one class and narrower in another is in both |
| `transition_until` | `t?` | The date of N7A-D-01; `null` where there is none |
| `released_beyond_limit` | `int` | Released actions, not principals |
| `verdicts_unjoined` | `int` | N7A-C-08 |
| `engines_untested` | `int` | N7A-D-09 |
| `residue_widening`, `residue_narrowing`, `residue_neutral` | `int` | Entries in force on the residue reports of this schedule and of its bound roles |
| `widened_by_bypass`, `widened_by_force_install` | `int` | Principals |
| `attestations_unverified` | `int` | Records whose attestations did not all verify at the sweep |
| `sweep_completed_at` | `t` | N7A-D-05 |
| `report_hash` | `h` | The JCS form of the report |
| `report_ref` | `s` | A reference to the retained report |

On `pact_correspondence_drift` and `pact_correspondence_report`, `principal_ref` is the lineage address under which the component that emits them was authorized. On `pact_schedule_continuation` it is the approver's. Names of principals and reasons stay in the report.

### 9.2 Fixtures

Each row pins the bytes for one fixed input (`eatp/02` B-3(d)). The text below the table is the native signed object in JCS form, so its UTF-8 bytes are the expected signed bytes, and their SHA-256 is also the anchor's hash. The substrate object holds the same values, placed as `eatp/02` B-7(b) states, with `event_type` `external_side_effect`. The hash of a substrate anchor covers `{"previous_anchor_hash": …, "signed": …}`. An implementation MUST reproduce every value in the framing it uses.

The correspondence record carries the hashes of §4.8. The drift anchor records what happens when the Root Envelope of §4.8 stops denying `payments.reverse`: `in_force_hash` is the compiled result with that denial removed, and no element of the schedule has changed. The continuation anchor shows the schedule of §4.8 continued for one role after it expired. Repeated-digit hashes, all identifiers and the counts of the report are illustrative. `recorded_by_sd` commits to `Example Person`, with the bytes `00` to `0f` as its salt. The three `signature` values are real Ed25519 signatures. The test key has the bytes `00` to `1f` as its private seed and `A6EHv_POEL4dcN0Y50vAmWfk1jCbpQ1fHdyGZBJVMbg` as its public key, in unpadded base64url. That key is public and MUST NOT be used for anything else.

| Subtype | Native bytes | Native SHA-256 | Substrate bytes | Substrate SHA-256 | Substrate anchor hash |
| --- | --- | --- | --- | --- | --- |
| `pact_authority_correspondence` | 3562 | `4c5adfd3f278717eeef53e126c824524a9e70e9aa7e8f8c910be91911fbae8d3` | 3490 | `ab5ea16cd4fb458e3e3d6f933b3ffb9ee50fe12d5d326ad90a7e4b19492aed07` | `42ef9cc72d678b16bb1812a68f39dc87497de5e3060e42c304529f2cdc3a1095` |
| `pact_correspondence_drift` | 1459 | `2409f29e7f57acad3cccb2e9d1d77df40abb6db7fa9fbae8891c81f179317f93` | 1387 | `d2cae7e45c7301c66d0d57bb5a9a9139af08efcb58f5019144dc49061eac4183` | `23c79636798a4d631abd9212be6a7e38f9f1817b227fdd6de7d38426ed18f39c` |
| `pact_schedule_continuation` | 1622 | `5812190f18255d3f1de1e1ffa420f912d4102f0d98d70e348eb7a88f45dc75b1` | 1550 | `8bfd2318a3d1020fa29c117101f31ef8829856dd64b99a9a46e35e3da9c2626a` | `2a7e2a72cfb73b4ce62f3727e564782dfdc45c5fa9eb1eea2ba8b45929c47d2f` |
| `pact_correspondence_report` | 1653 | `dd744bcc9c9bfd333ec75948a7c2761a3c10a7f80787b1583b4c225441c9b0f3` | 1581 | `c3213077a46111d4b59e1605dac20aa794b8309ae849c1d76a4f49588a5cbcad` | `802f1e69adf10c5a40ff5ad71e4a95a1d6a5ade9f9cc228ba3beb56bacfbdbc8` |

`pact_authority_correspondence`:

```json
{"alg_id":"eatp-v1","event_payload":{"acknowledgement_attestation":{"alg_id":"eatp-v1","principal_ref":"genesis:example-00/delegation:board-01","purpose":"residue-acknowledgement","resolution_reference":"board-resolution-0002","signature":"hv_4kggO4049sPd6RRGoFtEtFN6wbDFKHTmJ2OAQ5TYk-YjmwI9z6p85FLDh_QoEUBXx60X61D5B6aFOZHE5Dg","signed_at":"2027-01-15T10:00:00Z","signed_hash":"sha256:a9642adcc694e0ae6273768f2d1ce3e7d564fe22c235fea2f8b20b92476c674e"},"acknowledgement_resolution":{"date":"2027-01-15T00:00:00Z","recorded_by_sd":"sha256:639a7516dc3a8c37487790a368d1bd353411c904131ab702ed1ce61ebe3ae403","reference":"board-resolution-0002"},"ancestor_chain_hash":"sha256:d1888f2fb6cdff7e3419561d2bfcab02beaf613d385f893db042b824eb21905e","approval_attestation":{"alg_id":"eatp-v1","principal_ref":"genesis:example-00/delegation:board-01","purpose":"schedule-approval","resolution_reference":"board-resolution-0001","signature":"gXuZ7zAChxAWEV7m3D5FxSPUGHoLNEbtgs96TY0_BW7u532eSU8-LnusBemxiLUXdnvlfbiMi8H8nolvUA8IDQ","signed_at":"2027-01-14T00:00:00Z","signed_hash":"sha256:1e6df2a2fde69c1c1a54ed6e50057655adfb77ce310d1b0cdfe9601a44633d9e"},"approved_at":"2027-01-14T00:00:00Z","authorised_by":{"address":"","stable_id":"bod-0001"},"bound_role":{"address":"D1-R1-D1-R1-D1-R1","stable_id":"role-0105"},"change_report_hash":null,"classes":[{"action_class":"ledger.read","boundary_disposition":"Blocked","envelope_hash":"sha256:e375e1973157382864143033622812adc271de6b2c074fff1df17cfce524bbed","escalation_route":null,"scope":{"address":"D1-R1-D1","stable_id":"node-0081"}},{"action_class":"payments.transfer","boundary_disposition":"Held","envelope_hash":"sha256:1e8587a40fcf2b8a94ea3264bbc251978ec489bce2d7422f98881f7880bfda1c","escalation_route":{"deadline_seconds":14400,"default_on_timeout":"Blocked","role":{"address":"D1-R1-D1-R1","stable_id":"role-0104"}},"scope":{"address":"D1-R1-D1","stable_id":"node-0081"}}],"compiled_hash":"sha256:53587ab0f5a800196aa9f14fde37c3dfa90d06b7a8cf155d341158f4a901fdeb","evidence_ref":"correspondence-evidence-0105:v1","mapping_table_version":"1.0","principal_ref":"genesis:example-00/delegation:board-01","record_format":"eatp-record-1","rendering_hash":"sha256:1ea0ea6c04b320d8f6faf20c99953b812a6137b4658006e77f8c29c4cec6cbe1","residue_report_hash":"sha256:a9642adcc694e0ae6273768f2d1ce3e7d564fe22c235fea2f8b20b92476c674e","resolution":{"date":"2027-01-14T00:00:00Z","recorded_by_sd":"sha256:639a7516dc3a8c37487790a368d1bd353411c904131ab702ed1ce61ebe3ae403","reference":"board-resolution-0001"},"role_envelope_hash":"sha256:5ef9a30dab58432fd11afc181c1a72b908e92827d86e2a405c91c47b603646b6","role_residue_hash":"sha256:3be52ccfd50612da12cdb26926e1e0bcc8852b3bd2e47de1a37bb7f8fd444217","schedule_hash":"sha256:1e6df2a2fde69c1c1a54ed6e50057655adfb77ce310d1b0cdfe9601a44633d9e","schedule_id":"limits-schedule-01","schedule_version":1,"severity":null,"subtype":"pact_authority_correspondence","supersedes_hash":null,"tier":"safety","valid_from":"2027-01-16T00:00:00Z","valid_until":"2028-01-16T00:00:00Z","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"authority_correspondence","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`pact_correspondence_drift`:

```json
{"alg_id":"eatp-v1","event_payload":{"action_classes":["ledger.read","payments.transfer"],"approved_hash":"sha256:53587ab0f5a800196aa9f14fde37c3dfa90d06b7a8cf155d341158f4a901fdeb","bound_role":{"address":"D1-R1-D1-R1-D1-R1","stable_id":"role-0105"},"condition":"widened","correspondence_anchor_hash":"sha256:4c5adfd3f278717eeef53e126c824524a9e70e9aa7e8f8c910be91911fbae8d3","detected_at":"2027-02-01T09:00:00Z","detection_anchor_hash":null,"drift_id":"drift-0001","effect":"blocked","ended_by":null,"fields":["operational.denied_operations"],"in_force_hash":"sha256:99c383817a61e46f375f51ef2fd1d8fd550142bc6ec214f3b0ed6fc22179c157","principal_ref":"genesis:example-00","record_format":"eatp-record-1","schedule_hash":"sha256:1e6df2a2fde69c1c1a54ed6e50057655adfb77ce310d1b0cdfe9601a44633d9e","schedule_id":"limits-schedule-01","schedule_version":1,"severity":"HIGH","state":"detected","subtype":"pact_correspondence_drift","tier":"safety","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/02/01/00001","outcome":{"result":"correspondence_drift","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-02-01T09:00:00Z","transaction_id":"txn-2027-02-01-00001","type":"audit_anchor","witnesses":[]}
```

`pact_schedule_continuation`:

```json
{"alg_id":"eatp-v1","event_payload":{"approver_envelope_hash":"sha256:73b48d7916f5f98407aa1748a69b2fc46f463123f752fa5c81e8db88ab873885","authorised_by":{"address":"D1-R1-D1-R1","stable_id":"role-0104"},"continuation_attestation":{"alg_id":"eatp-v1","principal_ref":"genesis:example-00/delegation:board-01/delegation:cfo-01","purpose":"schedule-continuation","resolution_reference":null,"signature":"KTLaYknLE3azQl3oMS4eJoLtLqYPYMN2vSstr4cz5R13CDp-0ZVi29egnW4Q5fbrD0z5WODmgk6tplzQ5NMsCg","signed_at":"2028-01-16T01:50:00Z","signed_hash":"sha256:ff51bc0521df25a5328d1c43437ca9b56d8c588f449e552df67cac43781b5c05"},"ends_at":"2028-01-19T00:00:00Z","principal_ref":"genesis:example-00/delegation:board-01/delegation:cfo-01","reason_ref":"incident-0042","record_format":"eatp-record-1","roles":[{"address":"D1-R1-D1-R1-D1-R1","stable_id":"role-0105"}],"schedule_hash":"sha256:1e6df2a2fde69c1c1a54ed6e50057655adfb77ce310d1b0cdfe9601a44633d9e","schedule_id":"limits-schedule-01","schedule_version":1,"severity":"HIGH","starts_at":"2028-01-16T02:00:00Z","subtype":"pact_schedule_continuation","tier":"safety","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2028/01/16/00001","outcome":{"result":"schedule_continuation","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2028-01-16T02:00:00Z","transaction_id":"txn-2028-01-16-00001","type":"audit_anchor","witnesses":[]}
```

`pact_correspondence_report`:

```json
{"alg_id":"eatp-v1","event_payload":{"approved_at":"2027-01-14T00:00:00Z","approving_authority":{"address":"","stable_id":"bod-0001"},"attestations_unverified":0,"compared":7,"cycle_end":"2027-04-16T00:00:00Z","cycle_start":"2027-01-16T00:00:00Z","drift_narrowed":1,"drift_widened":1,"enforcing":6,"engines_untested":0,"in_inventory":10,"lapsed":0,"mapping_table_version":"1.0","not_comparable":1,"not_enforcing":1,"principal_ref":"genesis:example-00","record_format":"eatp-record-1","released_beyond_limit":3,"report_hash":"sha256:7bf7d4bfa6e43ab20a3e3220096511e3c590b05d874b02df5ffe9ff8c95dba8c","report_ref":"correspondence-report-2027-04-16:v1","residue_narrowing":91,"residue_neutral":2,"residue_widening":1,"schedule_hash":"sha256:1e6df2a2fde69c1c1a54ed6e50057655adfb77ce310d1b0cdfe9601a44633d9e","schedule_id":"limits-schedule-01","schedule_version":1,"severity":null,"subtype":"pact_correspondence_report","sweep_completed_at":"2027-04-16T07:30:00Z","tier":"delegation","transition_until":null,"uncorresponded":2,"valid_until":"2028-01-16T00:00:00Z","verdicts_unjoined":0,"verification_level":null,"widened_by_bypass":0,"widened_by_force_install":1},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/04/16/00001","outcome":{"result":"correspondence_report","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-04-16T08:00:00Z","transaction_id":"txn-2027-04-16-00001","type":"audit_anchor","witnesses":[]}
```

---

## 10. Conformance vectors

A conformant implementation MUST pass every vector at the **Conformant** level, except **V7A-15**, which is REQUIRED at **Complete**. Each vector builds the schedules and envelopes it needs. "§4.8 case" means the inputs of that section.

### V7A-01: the worked compilation

**Inputs**: the §4.8 case.
**Expected**: every byte and hash of §4.8 (N7A-T-01).

### V7A-02: completeness

**Inputs**: the §4.8 schedule with, in the first row, (a) `data_ceiling` removed; (b) `data_ceiling` empty; (c) `data_ceiling` `unstated`; (d) `action_class` `Pay suppliers`; (e) `rate_ceiling.max_operations` 0; (f) a header member `note`.
**Expected**: (a) and (b) `schedule-row-incomplete`; (c) compiles to `public` with an `unstated-element` entry; (d), (e) and (f) `schedule-invalid` (N7A-S-01, N7A-T-05).

### V7A-03: scopes

**Inputs**: (a) a scope with no role in force; (b) two rows of one action class, one scope inside the other; (c) two rows of one action class and one scope; (d) two rows of different action classes and one scope; (e) two current schedules that bind one role and action class.
**Expected**: (a) `schedule-scope-unresolvable`; (b) the inner row governs, with a `more-specific-row-governs` entry; (c) and (e) `schedule-scope-ambiguous`; (d) compiles (N7A-S-02).

### V7A-04: the boundary

**Inputs**: a row with (a) disposition `AutoApproved`; (b) disposition `Flagged`; (c) default on timeout `Flagged`; (d) no deadline; (e) a route that names a mailbox; (f) disposition `Held` and a `null` route; (g) disposition `Blocked` and a `null` route.
**Expected**: (a) and (b) `schedule-invalid`; (c) to (f) `escalation-route-invalid`; (g) compiles (N7A-S-03).

### V7A-05: order

**Inputs**: the §4.8 schedule with its rows, and every array in it and in the chain, in reverse order.
**Expected**: the bytes of §4.8 (N7A-S-04).

### V7A-06: a lossless compilation

**Inputs**: a row that states every element, with no qualifier, whose limits are no wider than the ancestor chain on any field; the chain limits nothing else.
**Expected**: no difference, two empty residue reports, and "lossless" may be reported (N7A-L-01, N7A-L-05).

### V7A-07: lossless is not earned

**Inputs**: the §4.8 case, with an implementation that reports it as lossless.
**Expected**: `losslessness-overclaimed` (N7A-L-05).

### V7A-08: every kind of residue

**Inputs**: schedules that together produce each kind of N7A-L-02, including an amount of `12345678901234567.89` and a row member `note`.
**Expected**: the direction of the table for each; the amount compiles to 12345678901234500 with a `rounded` entry; `note` gives `unrecognised-element`, `widening` (N7A-L-02, N7A-L-04, N7A-T-03, N7A-T-06).

### V7A-09: acknowledgement

**Inputs**: the §4.8 case with (a) no acknowledgement; (b) the one of §9.2; (c) one made under another authority's `principal_ref`; (d) one made under the compiler's; (e) one over the residue report of another version, or whose resolution does not state the hash of the report; (f) the qualifier removed and no acknowledgement.
**Expected**: (b) and (f) bind; the others do not, with `residue-unacknowledged` (N7A-L-03).

### V7A-10: totals

**Inputs**: a value of 50,000 USD and 200 actions in 86,400 seconds, with (a) no aggregate; (b) an aggregate of 1,000,000 USD.
**Expected**: (a) no `max_aggregate_amount` from the row, and a `derived-aggregate` entry of 10,000,000 USD in 86,400 seconds; (b) `max_aggregate_amount` 1000000 and no such entry (N7A-T-08).

### V7A-11: the record

**Inputs**: (a) the correspondence record of §9.2; (b) the same with any one hash of N7A-C-03 removed; (c) with an added member; (d) with `resolution_reference` changed inside the approval attestation.
**Expected**: (a) accepted, with the values of §9.2; (b) and (c) rejected before emit; (d) `authority-approval-unattested` (N7A-C-01 to N7A-C-05, N7A-C-07).

### V7A-12: change in an ancestor

**Inputs**: the §4.8 case, bound. Then the limit of 10,000 in the last envelope becomes (a) 20,000; (b) 5,000. Or the rate of 500 becomes (c) 600.
**Expected**: (a) widened, both action classes `Blocked`; (b) narrowed, reported, nothing blocked; (c) widened, both action classes `Blocked`, because the limit is counted across both (N7A-T-02, N7A-D-04).

### V7A-13: missing evidence

**Inputs**: a drifted role whose retained compiled result (a) cannot be read; (b) does not match `compiled_hash`.
**Expected**: in both, direction unknown and every action class `Blocked` (N7A-C-04, N7A-D-07).

### V7A-14: coverage

**Inputs**: ten principals in force: seven with current records that can be compared, one that cannot be reached, two with no record; no transition date.
**Expected**: 10 in the inventory, 7 compared, 2 uncorresponded, 0 lapsed, 1 not comparable, with three names and reasons. The two have every action `Blocked` (N7A-D-01, N7A-D-05).

### V7A-15: a whole cycle (Complete only)

**Inputs**: a schedule of five rows over four ancestor depths, compiled, bound, changed at the second depth, swept and reported.
**Expected**: one drift anchor for each case, a report that answers the three questions of N7A-R-04, and exactly the acknowledged widening entries in its residue section.

### V7A-16: the approval attestation

**Inputs**: the record of §9.2 with (a) no approval attestation; (b) one made under the compiler's `principal_ref`; (c) one over the hash of a wider schedule; (d) the one of §9.2; (e) that of (d), with a `bound_role` that no row contains.
**Expected**: (a) to (c) `authority-approval-unattested`; (d) accepted; (e) establishes no correspondence, and the role is `authority-uncorresponded` (N7A-C-07, §9.1).

### V7A-17: superseded, expired and conflicting schedules

**Inputs**: version 1, bound. Then (a) version 2 is approved and its `valid_from` arrives, with no new record; (b) no version 2, and `valid_until` passes; (c) two approved schedules with version 2 and different hashes; (d) a version 2 whose `supersedes_hash` is not the hash of version 1.
**Expected**: (a) `schedule-superseded` and (b) `schedule-expired`, every action `Blocked`, until a new record; (c) `schedule-lineage-conflict`; (d) rejected (N7A-S-04, N7A-D-01).

### V7A-18: drift that no schedule element shows

**Inputs**: the §4.8 case, bound. Then, one at a time: (a) `denied_operations` is emptied at the root; (b) `pii_handling` becomes `full_access`; (c) `operating_hours` is removed; (d) the disposition becomes `Flagged`; (e) the role of the escalation route changes.
**Expected**: each is drift: (a) to (d) widened, (e) unknown. The affected action classes are `Blocked`. For (a) the drift anchor is the one of §9.2 (N7A-D-01, N7A-D-04).

### V7A-19: rows are not merged

**Inputs**: the §4.8 case, bound, on one day in operating hours: (a) a 201st `payments.transfer`; (b) one `ledger.read` at `C3`; (c) a `payments.transfer` that reads at `C3`; (d) a payment of 12,000; (e) a `ledger.read` after 200 payments and 300 reads.
**Expected**: (a) and (c) `Held`; (b) allowed; (d) and (e) `Blocked`, because they are beyond the role's own envelope (N7A-S-03, N7A-T-02).

### V7A-20: ending a block

**Inputs**: widened drift on one class. Then (a) a supervisor approves one action; (b) an emergency bypass is requested for it; (c) the envelope is reverted; (d) instead, a new schedule version is approved and recorded.
**Expected**: (a) and (b) leave the class `Blocked`; (c) and (d) end the block, each with an `ended` anchor (N7A-D-04).

### V7A-21: recorded widenings and enforcement mode

**Inputs**: (a) an emergency bypass in force within its grant; (b) the same after it ends, with the wider value still in force; (c) a principal with 99 `Strict` verdicts and one `Shadow` verdict in the cycle; (d) a principal with none.
**Expected**: (a) no drift, counted in `widened_by_bypass`; (b) widened drift; (c) and (d) not enforcing (N7A-D-04, N7A-R-01).

### V7A-22: what the engine holds

**Inputs**: the §4.8 case, bound, with every stored envelope unchanged. In the engine, (a) `payments.reverse` is added to a class envelope; (b) a class envelope for `payments.refund` appears; (c) the class envelope of `ledger.read` is missing.
**Expected**: each is drift, and (a) and (b) are `Blocked` (N7A-D-01).

### V7A-23: a release

**Inputs**: a `payments.transfer` that reads at `C3`, held in the §4.8 case. (a) `role-0104` releases it. (b) The same, after `role-0104`'s own envelope is limited to `C2`. (c) A role on another branch releases it.
**Expected**: (a) released and counted in `released_beyond_limit`; (b) refused, and the hold stays open; (c) refused, because it is not on the route (N7A-S-03).

### V7A-24: a role that moved

**Inputs**: a bound role is moved to a node (a) under no row; (b) under another row for the same action class; (c) under the same row at a new address.
**Expected**: unknown drift, and the affected action classes `Blocked`, until a new record (N7A-D-01).

### V7A-25: a continuation

**Inputs**: the §4.8 schedule has expired. A continuation is requested (a) by `role-0104` for `role-0105`, for 70 hours; (b) for 80 hours; (c) a second time; (d) by a role whose own envelope is narrower than that of `role-0105`; (e) after the authority behind the schedule was withdrawn; (f) as (a), and version 2 becomes current after one hour; (g) as (a), with a request for an emergency bypass during it.
**Expected**: (a) accepted, with the anchor of §9.2 in form; (b) to (e) `continuation-refused`; (f) the continuation ends at that moment; (g) the bypass is refused (N7A-D-10). `role-0104` is declared C-Suite equivalent in this vector.

### V7A-26: a new version that loosens limits

**Inputs**: the worked case of §5.6 with (a) no `limits-removal` attestation; (b) one that rests on the resolution that approved the schedule; (c) one that rests on its own resolution, which states the hash of the report.
**Expected**: the bytes of §5.6; (a) and (b) `limits-removal-unattested`; (c) binds (N7A-L-08).

### V7A-27: the end of the authority

**Inputs**: a bound schedule. Then (a) the approving authority withdraws it; (b) its lineage address is revoked; (c) the delegate of `BOD` is replaced and the lineage records it.
**Expected**: (a) and (b) `schedule-authority-ended`, every action `Blocked`; (c) no change (N7A-D-08).

### V7A-28: joins

**Inputs**: two successive records of one role with the same class envelope, one verdict after each, and one verdict whose `envelope_hash` is on no record.
**Expected**: each of the first two leads to the latest record before it; the third is counted as unjoined (N7A-C-08).

### V7A-29: currency

**Inputs**: the §4.8 case with a row in `SGD`.
**Expected**: `schedule-currency-mismatch` (N7A-T-04).

### V7A-30: the report

**Inputs**: (a) the report of §8.4; (b) the same without `drift.widened`; (c) with a person's name as an added member; (d) with `compared` 8.
**Expected**: (a) valid, with the hash printed; (b) and (c) invalid under the schema; (d) rejected, because the figures do not add up (N7A-R-01).

### V7A-31: a row that changes schedule

**Inputs**: the §4.8 schedule, bound. Its `payments.transfer` row appears in a new schedule with another `schedule_id`, (a) with no decision of `BOD`; (b) by a split that `BOD` decided, with a change report against the first schedule, whose version 2 has the other row only; (c) as (b), with a limit of 30,000 and no `limits-removal` attestation; (d) as (a), after the first schedule expired.
**Expected**: (a) and (d) `schedule-lineage-conflict`; (b) binds, with a change report that has no entry; (c) `limits-removal-unattested` (N7A-S-04, N7A-L-08).

### V7A-32: an action class with no row, and reporting after expiry

**Inputs**: (a) `role-0105` attempts `payments.refund` in the §4.8 case; (b) the schedule expires and no newer version is current for two reporting cycles.
**Expected**: (a) `Blocked`, with `reason.code` `action-class-not-scheduled`, empty `bounds`, `null` `gradient_owner` and the `role_envelope_hash` of the record as `envelope_hash`; (b) a report in each cycle, with the roles counted in `lapsed` (N7A-T-02, N7A-R-02).

---

## 11. Security considerations

- **What this does and does not prevent.** It removes the ability to widen authority without a record that somebody approved. It does not stop an authorized party from approving too much.
- **A compiler that misleads the approver.** It could show a rendering that leaves something out. Anyone who holds the schedule and the ancestor chain can compile again and compare the hashes. This specification does not require that anyone does.
- **A compiler that under-reports residue** is found in the same way. N7A-L-04 leaves it no direction to omit.
- **The key.** An attestation proves possession of a key. Whoever holds the key of the approving authority can attest to anything. A key that is lost or taken is handled by the delegation lineage. A schedule attested under it remains current until it is superseded, so the organization SHOULD approve and attest a new version at once.
- **Evidence loss stops work.** Losing the retained artefacts, or removing records, blocks actions. An attacker who can delete them can stop the organization's agents. The retention of N7A-C-04 is therefore an availability control as well.
- **Coverage is the bound on every claim.** A principal outside the inventory is outside every guarantee here.
- **Free text.** `qualifiers` and unrecognized members may hold prose, and prose can name a person. They stay in the retained artefacts, and only their hashes are signed. A hash of a short text can be guessed, so a qualifier SHOULD NOT name anyone.

---

## 12. Impact

| | |
| --- | --- |
| Conformance | New. **Conformant** (`eatp/07-conformance.md@v0.11`), with V7A-15 at **Complete** |
| Breaking changes | None to a published specification. An organization that adopts this one blocks any role without a record, after the transition of N7A-D-01 |
| Vectors | V7A-01 to V7A-32 |

---

## 13. Cross-references

- `pact/01-accountability-grammar.md@v1.2`: N1-A-05, N1-G-07a, N1-R-02, N1-V-05 to N1-V-10a.
- `pact/02-operating-envelope.md@v1.2`: §3.2, §3.3, N2-DM-01 to N2-DM-12, N2-EE-01, N2-EE-01a, N2-EE-02, N2-EB-01, N2-EB-01c, N2-MT-06.
- `pact/04-mcp-governance-enforcer.md@v1.12`: §3.3, N4-10, N4-13a, N4-21, N4-30, N4-34, N4-35, N4-43.
- `pact/05-envelope-schema.md@v1.7`: §3.6, §4.2, N7-C-01, N7-O-01, N7-Y-03, N7-FI-01, N7-FI-02.
- `eatp/00-suite-conformance.md@v1.2`: §3, §3.4.
- `eatp/02-trust-lineage-chain.md@v0.9`: Element 5, B-0 to B-7 and *Profile conventions*.
- `eatp/07-conformance.md@v0.11`, `eatp/08-algorithm-identifier.md@v1.5` (D3), `eatp/09-tiered-audit-dispatcher.md@v1.7` §4, `eatp/12-trust-vault-key-binding.md@v1.3` §4.5.
- PACT Core Thesis (Hong, 2026f): §4.3, §5.4, §6.2.
- [Expert-Corpus.md](https://github.com/terrene-foundation/publications/blob/main/Expert-Corpus.md): the principles cited as `GP-NN`, where NN is the principle's number there.
- RFC 2119, RFC 8174, RFC 8785.

---

## 14. Design decisions

**DD-1. One envelope for each action class.** One envelope for a role holds one amount and one rate, so the rows would have to be merged. *Cost*: an engine that holds only one envelope for a role cannot be used for more than one action class.

**DD-2. An unrecorded role is `Blocked`, not `Held`.** A held action can be released by a supervisor, who cannot supply the missing approval. *Cost*: no quick way around it except a new record.

**DD-3. The derived total is reported and not enforced.** The published field applies to the whole validity period, so the product for one day would stop the work after that day.

**DD-4. Two residue reports.** The approver acknowledges one report for a schedule and not one for every role. What the ancestor chain narrows for one role only reduces authority, and needs no acknowledgement.

**DD-5. One correspondence record for each role.** A role with no record is then visible. *Cost*: a schedule over many roles produces many records.

**DD-6. An engine declares what it cannot apply.** The gap reaches the approver as a widening before anything binds. *Cost*: this relies on the engine's own declaration.

**DD-7. A supervisor may release only within the standing envelopes.** The acting role's own envelope and the releasing role's both apply. Anything beyond the first needs an emergency bypass, which is recorded, ends by itself and is reviewed. *Cost*: a genuine exception above the role's own limit takes the longer way.

---

## 15. Limitations

- **The worked cases cover the calculation only.** They test the compilation, the residue, the changes, the comparison of fields, the records and the report. Binding, blocking, counting, releases, sweeps and continuations can be tested only in a running engine.
- **The statement of the work is referred to and not judged.** `purpose_ref` makes it possible to ask whether a limit is too wide. Nothing here compares the two.
- **The approver's load is not measured** (GP-11).
- **A limit on an ancestor is counted for each role below it separately.** `pact/02-operating-envelope.md@v1.2` gives each role its own Effective Envelope and does not say that several roles share one count. Exposure in the report shows the multiple.
- **The transition date is signed by the component that reports, not by the approver.**
- **A withdrawal has no record format.** N7A-D-08 requires a signed act and does not fix its members.
- **Clarity is not shown.** Whether a director can use a schedule or a report in this form has not been tested.
