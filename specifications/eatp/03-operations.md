# EATP Operations: ESTABLISH, DELEGATE, VERIFY, AUDIT

**Status**: Working Draft
**Version**: 0.6
**Date**: 2026-12-24
**License**: CC BY 4.0
**Editor**: Terrene Foundation Standards Working Group

---

## 0. Conventions

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** in this document are to be interpreted as described in BCP 14 [RFC 2119] [RFC 8174] when, and only when, they appear in all capitals, as shown here.

### 0.1 Version history

This document was first given a version identifier on 2026-08-22. No version number was
published before that date, so no citation can be bound to an earlier state. The table
records the substantive amendments.

The minor number counts them. It does not imply that every number below the first one
listed was ever published.

| Substantive amendment | Version | Date |
| --- | --- | --- |
| Time Bounding serialized field path pinned | before numbering | 2026-07-13 |
| HELD Timeout Guidance becomes a rule: approval by timeout is withdrawn and every hold must end | v0.3 | 2026-12-23 |
| Posture Transition Triggers point to the rule that a raise made on evidence ends with the evidence (EATP-11 v1.2) | v0.4 | 2026-12-23 |
| AUDIT gains the profiles of three Audit Anchors: `verify_outcome`, `verify_override` and `delegation_revoked`. The reason for a human override is recorded by reference, violations are codes, and an address in `resource` is reduced | v0.5 | 2026-12-23 |
| Posture Transition Triggers no longer let a pattern of behavior lower the posture of a principal known to be a person (EATP-11 v1.4, N3-S-10) | v0.6 | 2026-12-24 |

---

## Overview

EATP defines four primary operations that actors use to work with the Trust Lineage Chain. Each operation has specific semantics, participants, and outcomes.

## Operation 1: ESTABLISH

### Purpose

Create the foundational trust infrastructure for an agent ecosystem.

### Participants

- **Authority**: Organization or entity establishing trust root
- **Administrator**: Person or system executing establishment

### Inputs

- Governance policies
- Cryptographic key material
- Initial capability definitions

### Outputs

- Genesis Record
- Initial Capability Attestations

### Process

```
1. Generate key pair for authority
2. Define governance policies (human process)
3. Create Genesis Record
4. Self-sign Genesis Record
5. Publish to trust registry
6. Create initial Capability Attestations for base agents
7. Distribute trust anchors to participants
```

### When to Use

- Setting up new enterprise agent deployment
- Creating isolated trust domains
- Establishing multi-tenant environments

### Failure Modes

- Key compromise before establishment
- Governance policy conflicts
- Registry unavailability

## Operation 2: DELEGATE

### Purpose

Transfer trust from one entity to another within defined bounds.

### Participants

- **Delegator**: Entity with existing trust authority
- **Delegate**: Entity receiving delegated trust
- **Witness** (optional): Third party recording delegation

### Inputs

- Delegator's credentials
- Delegate's identity
- Scope of delegation
- Constraint specifications
- Reasoning trace _(optional)_: Structured rationale for why this delegation is being made (see [02-trust-lineage-chain.md@v0.8, Section 6](./02-trust-lineage-chain.md#section-6-reasoning-traces))

### Outputs

- Delegation Record (with optional reasoning trace, reasoning trace hash, and reasoning signature)
- Updated trust chain

### Process

```
1. Delegator authenticates
2. Verify delegator has authority to delegate requested scope
3. Define delegation scope and constraints
4. Create Delegation Record
5. If reasoning_trace provided:
   a. Compute reasoning_trace_hash (SHA-256 of JCS (RFC 8785)-canonicalized reasoning trace)
   b. Create reasoning_signature using delegator's key over the canonical reasoning trace
   c. Attach reasoning_trace, reasoning_trace_hash, and reasoning_signature to Delegation Record
   Otherwise, set reasoning_trace_hash to null.
6. Sign with delegator's key (signing payload includes reasoning_trace_hash — either the hash value or null)
7. Update delegate's capability set
8. Publish Delegation Record
```

The reasoning signature is computed by the delegator using the same key that signs the Delegation Record. The confidentiality level is included in the signed content, making downgrade attacks cryptographically detectable.

### Constraint Types

- **Scope Narrowing**: Delegate cannot exceed delegator's scope
- **Time Bounding**: Delegation valid for a limited period. **Serialized field path (normative):** the time bound is carried under the delegation's `constraints.temporal` object as `valid_from` / `valid_until` (RFC 3339 / ISO-8601 UTC timestamps), the same `temporal_constraints` shape defined in the shared constraint-envelope schema (`../interoperability/schemas/constraint-envelope.schema.json`, `$defs/temporal_constraints`) and mirroring the Capability Attestation's `valid_from` / `valid_until` (Element 4). Either bound MAY be omitted (open-ended in that direction). A delegation is **in force** at time `t` when `valid_from` is absent or `≤ t` **and** `valid_until` is absent or `> t`; an elapsed `valid_until` is the "Expired parent delegation" failure. This pins the field path that issuance-time in-force checks depend on (see `02-trust-lineage-chain.md@v0.8` § Issuance Preconditions).
- **Transaction Limits**: Caps on individual or aggregate actions
- **Approval Requirements**: Human-in-loop for certain actions
- **Geographic Limits**: Restrict to certain jurisdictions
- **Data Classification**: Restrict access by data sensitivity
- **Reasoning Required**: Mandates that the delegate must provide a reasoning trace when exercising delegated authority. Inherited by all children in the delegation chain (constraints can only tighten). See [02-trust-lineage-chain.md@v0.8, Section 6](./02-trust-lineage-chain.md#reasoning_required-constraint) for verification behavior.

### Dimension-Scoped Delegation

Delegations MAY be scoped to specific constraint dimensions. A delegator with authority across all five dimensions (Financial, Operational, Temporal, Data Access, Communication) MAY delegate authority over only a subset:

```
Project Owner (all dimensions)
  ├── Delegate A: Senior Dev (operational, data_access)
  ├── Delegate B: Security Lead (communication)
  └── Delegate C: Finance Manager (financial, temporal)
```

Dimension-scoped delegation follows the same monotonic tightening rule: a sub-delegate MUST receive a subset of their parent delegate's dimensions, never a superset. A delegate authorized for `[operational, data_access]` can sub-delegate `[operational]` but not `[operational, financial]`.

### Delegation Depth Limits

Implementations SHOULD enforce a maximum delegation chain depth to prevent unbounded delegation chains. Deep chains increase verification latency, expand the attack surface, and make trust reasoning harder for humans.

Implementations SHOULD set a configurable depth limit. The reference implementation defaults to a maximum depth of 10. A delegation that would exceed the depth limit MUST be rejected.

Depth is measured from the genesis authority: depth 0 is a delegation directly from the genesis authority, depth 1 is a sub-delegation from a depth-0 delegate, and so on.

### Cascade Revocation

When trust is revoked at any delegation level, all downstream delegations MUST be automatically invalidated. No orphaned agents may continue operating after their authority source is removed.

```
If REVOKE(Delegate-A):
  1. Mark Delegate-A as revoked
  2. Find all delegations where delegated_by = Delegate-A
  3. Recursively REVOKE each downstream delegate
  4. Record Audit Anchor for each revocation
```

**Propagation latency**: "Immediate and atomic" cascade revocation is an architectural goal. In distributed systems, propagation has latency. Implementations SHOULD mitigate propagation delay through:

- Short-lived credentials (e.g., 5-minute validity) so stale delegations expire quickly
- Push-based revocation notifications to downstream systems
- Action idempotency so that in-flight actions from revoked delegates do not cause inconsistent state

Implementations MUST invalidate all downstream delegations within a bounded propagation window. The specification does not mandate a specific time bound --- this is deployment-dependent --- but implementations MUST document their propagation guarantee.

### When to Use

- Hierarchical authorization (manager → subordinate agent)
- Cross-system integration (system A trusts system B's agents)
- Temporary capability grants
- Multi-stakeholder oversight (different reviewers for different constraint dimensions)

### Failure Modes

- Delegator exceeds own authority
- Circular delegation chains
- Expired parent delegation
- Delegation depth limit exceeded
- Dimension scope exceeds delegator's authorized dimensions

## Operation 3: VERIFY

### Purpose

Confirm that an agent has authority to perform a specific action at runtime.

### Participants

- **Verifier**: System checking authorization
- **Subject**: Agent requesting action
- **Resource**: System or data being accessed

### Inputs

- Subject's credentials
- Requested action
- Resource context
- Current timestamp

### Outputs

- Verification result on a four-level gradient:
  - **Auto-approved**: Within all constraints — execute and log
  - **Flagged**: Near constraint boundary — execute and highlight for review
  - **Held**: Soft limit exceeded — queue for human approval
  - **Blocked**: Hard limit violated — reject with explanation
- Constraint Envelope (if auto-approved or flagged)

### Process

```
1. Extract subject credentials
2. Retrieve subject's capability chain
3. Walk chain to Genesis Record
4. Verify all signatures in chain
5. Check all constraints at each level
6. If REASONING_REQUIRED constraint active: check reasoning trace presence
7. If FULL level and reasoning traces present: verify reasoning_trace_hash and reasoning_signature
8. Evaluate runtime context
9. Generate Constraint Envelope for operation
10. Return authorization decision
```

### Verification Layers

1. **Cryptographic**: Signatures valid and unexpired
2. **Semantic**: Requested action within capability scope
3. **Constraint**: All bounds satisfied (limits, time, etc.)
4. **Context**: Runtime conditions met (location, network, etc.)
5. **Reasoning**: At STANDARD level, if `REASONING_REQUIRED` constraint is active, presence of a reasoning trace is checked (valid with warning if absent, recorded in violations list). At FULL level, if `REASONING_REQUIRED` is active and no reasoning trace is present, verification fails. When a reasoning trace is present at FULL level, hash and signature integrity are verified.

### When to Use

- Every agent action requiring authorization
- Before accessing protected resources
- Before executing business operations

### Failure Modes

- Chain cannot be resolved
- Signature verification fails
- Constraint violated
- Clock skew (timestamp issues)

### Graceful Degradation

When VERIFY fails, the framework must provide human fallback:

```
If VERIFY fails:
  1. Log failure reason
  2. Notify appropriate human(s)
  3. Provide human override mechanism (with separate audit)
  4. Queue action for later retry (if appropriate)
```

The override of step 3 is recorded by an Audit Anchor of subtype `verify_override`. The record carries a reference to the document that justifies the override. The reference MUST NOT be prose, and the document MUST be kept outside the record for as long as the record.

### Posture Transition Triggers

Trust postures (Pseudo-Agent, Supervised, Shared Planning, Continuous Insight, Delegated) may transition in response to three categories of trigger:

1. **Trust violation**: A constraint breach, verification failure, or anomalous behavior pattern. This SHOULD trigger an immediate posture downgrade.
2. **Manual request**: An authorized human explicitly upgrades or downgrades an agent's posture. Upgrades SHOULD be based on demonstrated performance over a defined period. An upgrade made on such evidence ends when the evidence does: at its end date, when the evidence is withdrawn, or when a different configuration, such as a new model, is registered (`eatp/11-posture-store.md@v1.5` N3-EP-08).
3. **Environmental condition**: Changes in the operating environment that affect the viability of the current posture. Environmental conditions include but are not limited to:
   - **Reviewer unavailability**: No authorized human reviewer is available to approve HELD actions. A Supervised or Shared Planning posture that requires human approval MAY be downgraded to Pseudo-Agent (blocking new autonomous actions) or the system MAY hold all actions pending reviewer availability, within the limits of HELD Timeout below.
   - **Network partition**: The trust store or verification infrastructure is unreachable. Implementations SHOULD downgrade to the most restrictive posture that can operate with cached credentials, or block new actions until connectivity is restored.
   - **Time-critical context**: An action is time-sensitive and the current posture's review latency would cause the action to expire. This does NOT justify auto-approving a HELD action (see HELD Timeout in the Enforcement Model section below). It MAY justify routing the action to an alternative reviewer or expanding the reviewer pool.

**Exception for a person.** Where the principal is known to be a person, a pattern of behavior MUST NOT lower the posture. `eatp/11-posture-store.md@v1.5` N3-S-10 says what may lower it, what applies while nothing shows whether a principal is a person or software, and how evidence for a raise is gathered.

Environmental degradation is a valid trigger category because trust postures represent the relationship between agent autonomy and human oversight. When environmental conditions make that oversight relationship unviable, the posture SHOULD adapt rather than silently operating outside its design assumptions.

### Verification Levels

VERIFY supports three levels that trade off speed for thoroughness:

| Level        | Latency | Checks                                               | Reasoning Trace                                                                                                                                                                              |
| ------------ | ------- | ---------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **QUICK**    | ~1ms    | Hash and expiration check only                       | Ignored                                                                                                                                                                                      |
| **STANDARD** | ~5ms    | Capability and constraint validation                 | Presence check if `REASONING_REQUIRED` constraint active (valid with warning if absent)                                                                                                      |
| **FULL**     | ~50ms   | Cryptographic signature verification of entire chain | If `REASONING_REQUIRED` active and no trace present: verification **fails**. When trace present: hash verification (`reasoning_trace_hash`) + signature verification (`reasoning_signature`) |

Implementations should default to STANDARD for routine operations and use FULL for high-stakes actions or periodic deep checks. At FULL level: if a `REASONING_REQUIRED` constraint is active and no reasoning trace is present, the verification result is invalid; if a reasoning trace is present, both the `reasoning_trace_hash` and `reasoning_signature` are verified, and if either check fails, the verification result is invalid. See [02-trust-lineage-chain.md@v0.8, Section 6](./02-trust-lineage-chain.md#section-6-reasoning-traces) for the complete reasoning trace verification model.

### Trust Scoring

VERIFY output includes a trust score computed across five weighted factors:

| Factor              | Weight | Description                                                 |
| ------------------- | ------ | ----------------------------------------------------------- |
| Chain completeness  | 30%    | Has genesis, capabilities, constraint envelope              |
| Delegation depth    | 15%    | Deeper chains score lower (more intermediaries = more risk) |
| Constraint coverage | 25%    | More constraints score higher (well-governed agent)         |
| Posture level       | 20%    | Stricter posture scores higher                              |
| Chain recency       | 10%    | Recent updates score higher                                 |

Scores map to letter grades: A (90--100), B (80--89), C (70--79), D (60--69), F (0--59). The score provides a quantitative input for policy decisions (e.g., "auto-approve only for agents with grade B or above").

### Enforcement Model

VERIFY produces a `VerificationResult`; enforcement is a separate concern. The specification separates the Policy Decision Point (PDP) from the Policy Enforcement Point (PEP):

```
  ┌─────────────────────────┐
  │  TrustOperations.verify │   PDP: Produces VerificationResult
  └────────────┬────────────┘
               │
               ▼
  ┌─────────────────────────┐
  │  Enforcer.enforce       │   PEP: Takes action based on result
  └─────────────────────────┘
```

**StrictEnforcer** (production): Classifies results into four verdicts and takes action.

| Verdict       | Trigger                      | Behavior                       |
| ------------- | ---------------------------- | ------------------------------ |
| AUTO_APPROVED | Valid, no violations         | Proceed                        |
| FLAGGED       | Valid, minor violations      | Proceed, highlight for review  |
| HELD          | Violation count >= threshold | Queue for human review         |
| BLOCKED       | Verification failed          | Reject with `EATPBlockedError` |

HELD behavior is configurable: raise an exception, add to a review queue, or invoke a callback.

**HELD Timeout**: A HELD action MUST NOT be approved because time has passed, and an implementation MUST NOT offer a setting that does so. The HELD verdict exists because an action exceeded a soft limit and requires human judgment; approving it after a timer defeats that purpose. Every HELD action MUST carry a deadline and a final limit. When the deadline passes, the implementation MUST deny the action, escalate it to another reviewer who has authority to decline, or continue to hold it with the agent's trust posture downgraded. When the final limit passes, it MUST deny the action. Each expiry MUST be recorded in an Audit Anchor carrying the time the action was held and the original HELD reason, and MUST NOT name a person as having decided. The limits for MCP enforcement are set by PACT-04 §3.8.

_Changed in v0.3._ Earlier versions said HELD actions SHOULD NOT auto-approve and allowed an implementation to do so if it recorded the fact. A record of a missing decision is not a decision.

**ShadowEnforcer** (observation): Runs the same classification but never blocks execution. Logs what _would_ have happened under strict enforcement and collects metrics (block rate, hold rate, pass rate, per-agent breakdowns). Designed for gradual rollout:

```
Phase 1: Deploy ShadowEnforcer, collect metrics
Phase 2: Review shadow report, tune thresholds
Phase 3: Switch to StrictEnforcer
```

### Decorator Integration

For framework integration, the reference implementation provides decorators that wrap VERIFY and AUDIT into function annotations:

```python
from kailash.trust.enforce import verified, audited, shadow

# Pre-action verification
@verified(agent_id="agent-001", action="read_data")
async def read_sensitive_data(query: str) -> dict:
    return await db.execute(query)

# Post-action audit trail
@audited(agent_id="agent-001")
async def process_data(data: dict) -> dict:
    return transform(data)

# Shadow mode: log without blocking
@shadow(agent_id="agent-001", action="read_data")
async def read_data_gradual_rollout():
    return await fetch()
```

Both sync and async functions are supported. `TrustOperations` can be bound at decoration time or deferred via `set_ops()`.

## Operation 4: AUDIT

### Purpose

Create immutable records of trust chain operations for compliance and investigation.

### Participants

- **Auditor**: System or person reviewing records
- **Subject**: Entity whose actions are audited
- **Witness**: Systems providing immutable storage

### Inputs

- Transaction identifier
- Complete trust lineage
- Operation outcome
- Relevant context for the operation
- Reasoning trace _(optional)_: Structured rationale for why the agent chose this action (see [02-trust-lineage-chain.md@v0.8, Section 6](./02-trust-lineage-chain.md#section-6-reasoning-traces))

### Outputs

- Audit Anchor (with optional reasoning trace, reasoning trace hash, and reasoning signature)
- Log entries in immutable storage

### Process

```
1. Collect complete trust lineage for operation
2. Hash lineage data
3. Create Audit Anchor record
4. If reasoning_trace provided:
   a. Compute reasoning_trace_hash (SHA-256 of JCS (RFC 8785)-canonicalized reasoning trace)
   b. Create reasoning_signature using the key of the entity creating the Audit Anchor
   c. Attach reasoning_trace, reasoning_trace_hash, and reasoning_signature to Audit Anchor
   Otherwise, set reasoning_trace_hash to null.
5. Sign Audit Anchor (signing payload includes reasoning_trace_hash — either the hash value or null)
6. Submit to immutable log (witnesses)
7. Verify log acceptance
8. Return audit reference
```

The reasoning signature is created by the entity that creates the Audit Anchor — typically the agent performing the action, but in architectures with centralized audit services, it may be the audit service signing on behalf of the agent. The signing key is the same key used to sign the Audit Anchor record itself, consistent with the general rule that the record's signer signs its reasoning trace.

### Audit Anchor profiles

These are the profiles (`02-trust-lineage-chain.md@v0.8` B-7(c)) of the anchors this document requires. They use the notation of `eatp/02` § *Profile conventions*. In this section `eatp/02` is cited at v0.8, `eatp/09` at `09-tiered-audit-dispatcher.md@v1.7` and `pact/04` at `04-mcp-governance-enforcer.md@v1.10`.

| Subtype | Owner | Tier | Severity | `outcome` status / result |
| --- | --- | --- | --- | --- |
| `verify_outcome` | AUDIT, after every VERIFY; `eatp/09` §4.1 | `verify`; `safety` where the verdict is `BLOCKED` | null | `approved`, `flagged`, `held` or `refused` / the verdict |
| `verify_override` | Graceful Degradation | `safety` | null | `approved` / `human_override` |
| `delegation_revoked` | Cascade Revocation | `delegation` | null | `completed` / `delegation_revoked` |

| Subtype | Always | Conditional |
| --- | --- | --- |
| `verify_outcome` | `agent_id` `s?`, `null` where unresolved; `action` `s`; `resource` `s?`, `null` where none is named, with an address reduced as `eatp/02`, *Names of people*, states; `verdict` `s`: `AUTO_APPROVED`, `FLAGGED`, `HELD`, `BLOCKED`; `violations` `[s]`, codes, empty where none; `mode` `s`: `Strict` or `Shadow`; `envelope_hash` `h?`, `null` where no envelope was in force | where `verdict` is `HELD`: `hold_deadline` `t`; `hold_final_deadline` `t`; `reason` `obj`, `gradient_owner` `s?` and `gradient_owner_stable_id` `s?`, as on `pact_verdict` (`pact/04` §6.3). `envelope_hash` is then not `null` |
| `verify_override` | `verdict_anchor_hash` `h`, the failed verification; `overriding_principal` `s`; `justification` `s`, a reference to a document held outside the record and never prose | none |
| `delegation_revoked` | `delegation_record_hash` `h`; `delegate` `s`; `cascaded_from` `h?`, the revocation anchor of the parent, `null` on the first revocation | none |

- A missing `REASONING_REQUIRED` trace at STANDARD is listed in `violations` (`eatp/02` § *Verification Interaction*).
- **One verdict record per decision.** Where the enforcer is a PACT-04 middleware, `pact_verdict` is the record of the verification, and `verify_outcome` is not also issued for it.
- **Holds on any surface.** An expiry that HELD Timeout requires to be recorded uses `pact_hold_escalated` when the hold goes on and `pact_held_resolved` when it ends (`pact/04` §6.3 and B-8). Outside MCP, `verdict_anchor_hash` names the `verify_outcome` anchor, which carries on a hold the members those two subtypes copy.
- `verify_override` never releases a hold. HELD Timeout and `pact/04` §3.8 govern holds.

#### Fixtures

Each row pins the bytes for one fixed input (B-3(d)). The text below the table is the native signed object in JCS form, so its UTF-8 bytes are the expected signed bytes, and their SHA-256 is also the anchor's hash. The substrate object holds the same values, placed as `eatp/02` B-7(b) states, with `event_type` `external_side_effect`. The hash of a substrate anchor covers `{"previous_anchor_hash": …, "signed": …}`. An implementation MUST reproduce every value in the framing it uses. Identifiers and repeated-digit hashes are illustrative.

| Subtype | Native bytes | Native SHA-256 | Substrate bytes | Substrate SHA-256 | Substrate anchor hash |
| --- | --- | --- | --- | --- | --- |
| `verify_outcome` | 1225 | `99b41c65ed3b9c0a63a7a0cda93592990252aa83641cae4f8b101a37c80ff48e` | 1153 | `e3986dd70b4fe2e61d7405d4191141c28c0cb64a28d41144188411c6b5eda4ee` | `da135beeeef7572e6bec2874ddf004131eea3c5cc4274cb3d312ac2c49391fc2` |
| `verify_override` | 902 | `eef5fac84edfbae2a903e866867c29fccf38cdd815d55f669cdf84719bc6fbd5` | 830 | `f7317c0329a03f9b6acce1eac8598a65426fe12eb26db35d3dd19465e89a6e2a` | `224e9f160b15f7ee26a71a420dd815774c4246c98e2714b6e2016a5f27f416ed` |
| `delegation_revoked` | 881 | `500bcd43e4559b5d30bc026bba08c490de85b5278af5ebafb6ff6238bc05a625` | 809 | `932d81fb6185948729124285f46f7f5836743185fef764153f27de6cdc7839c2` | `4880e8aa65c28be0d9cf87c325221b1739c20c348c795be7d6995ea3ad26bd44` |

`verify_outcome`:

```json
{"alg_id":"eatp-v1","event_payload":{"action":"payments.transfer","agent_id":"agent:payments-07","envelope_hash":"sha256:1111111111111111111111111111111111111111111111111111111111111111","gradient_owner":"D1-R1-D1-R1","gradient_owner_stable_id":"role-0104","hold_deadline":"2027-01-15T18:32:00Z","hold_final_deadline":"2027-01-18T14:32:00Z","mode":"Strict","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","reason":{"bounds":[{"dimension":"financial","value":"5000"}],"code":"approval_threshold_exceeded"},"record_format":"eatp-record-1","resource":"account:operating-01","severity":null,"subtype":"verify_outcome","tier":"verify","verdict":"HELD","verification_level":"STANDARD","violations":["approval_threshold_exceeded"]},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"HELD","status":"held"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`verify_override`:

```json
{"alg_id":"eatp-v1","event_payload":{"justification":"override-memo-01:v1","overriding_principal":"delegate:duty-manager-01","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","severity":null,"subtype":"verify_override","tier":"safety","verdict_anchor_hash":"sha256:2222222222222222222222222222222222222222222222222222222222222222","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"human_override","status":"approved"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

`delegation_revoked`:

```json
{"alg_id":"eatp-v1","event_payload":{"cascaded_from":null,"delegate":"agent:payments-07","delegation_record_hash":"sha256:6666666666666666666666666666666666666666666666666666666666666666","principal_ref":"genesis:example-00/delegation:board-01/delegation:ops-07","record_format":"eatp-record-1","severity":null,"subtype":"delegation_revoked","tier":"delegation","verification_level":null},"lineage_hash":"sha256:3333333333333333333333333333333333333333333333333333333333333333","log_ref":"audit-log://example.org/2027/01/15/00001","outcome":{"result":"delegation_revoked","status":"completed"},"previous_anchor_hash":"sha256:4444444444444444444444444444444444444444444444444444444444444444","reasoning_trace_hash":null,"signer_delegate_id":"delegate:example-signer-00","timestamp":"2027-01-15T14:32:00Z","transaction_id":"txn-2027-01-15-00001","type":"audit_anchor","witnesses":[]}
```

### Audit Query Types

- **Lineage Query**: Show complete trust chain for action
- **Actor Query**: Show all actions by specific agent
- **Time Range Query**: Actions within time period
- **Exception Query**: Failed or escalated actions
- **Compliance Query**: Actions matching regulatory criteria

### Retention Requirements

- Enterprise policies
- Regulatory requirements (varies by jurisdiction)
- Legal hold considerations

### When to Use

- After every VERIFY operation (success or failure)
- Periodic compliance reporting
- Incident investigation
- Performance analysis

### Failure Modes

- Log service unavailable
- Hash collision (extremely rare)
- Storage capacity exceeded

## Operation Interactions

```
┌─────────────────────────────────────────────────────────────────┐
│                    OPERATION LIFECYCLE                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌──────────┐                                                  │
│   │ESTABLISH │ ─────────────────────────────────────┐           │
│   └──────────┘                                      │           │
│        │                                            │           │
│        │ creates foundation                         │           │
│        ▼                                            │           │
│   ┌──────────┐                                      │           │
│   │ DELEGATE │ ◄───────────────────────┐           │           │
│   └──────────┘                         │           │           │
│        │                               │           │           │
│        │ extends trust                 │ chain     │ records   │
│        ▼                               │ feeds     │           │
│   ┌──────────┐                         │           │           │
│   │  VERIFY  │ ────────────────────────┴───────────┤           │
│   └──────────┘                                     │           │
│        │                                           │           │
│        │ produces decisions                        ▼           │
│        │                                      ┌──────────┐     │
│        └─────────────────────────────────────►│  AUDIT   │     │
│                                               └──────────┘     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## Reasoning Trace Backward Compatibility

Reasoning trace content fields (`reasoning_trace`, `reasoning_signature`) are optional with a default of absent. The `reasoning_trace_hash` is always included in the signing payload (`null` when no reasoning trace is present). This is a breaking change for pre-v2.2 signing payloads: all pre-v2.2 Delegation Records and Audit Anchors must be re-signed to include `reasoning_trace_hash` in their signing payload. An Audit Anchor that is already in a chain when the emitter adopts `02-trust-lineage-chain.md@v0.8` is not re-signed. It keeps the layout it was signed under (`eatp/02` B-4a, B-7(e)).

- DELEGATE without `reasoning_trace`: Creates a Delegation Record with `reasoning_trace_hash: null` in the signing payload. The signing payload structure is deterministic.
- AUDIT without `reasoning_trace`: Creates an Audit Anchor with `reasoning_trace_hash: null` in the signing payload.
- VERIFY on records without reasoning traces: All verification levels skip reasoning content checks. The `reasoning_trace_hash: null` in the signing payload is verified as part of standard signature verification.
- VERIFY on records with reasoning traces at QUICK level: Reasoning traces are ignored. No performance impact.

## Implementation Considerations

For community initiative:

1. **Standard operation semantics**: Implementations must agree on exact behavior
2. **Interoperability testing**: Operations across different implementations
3. **Performance requirements**: VERIFY must be fast (sub-100ms typical)
4. **Failure handling**: Consistent behavior when operations fail
5. **Versioning**: Operations may evolve while maintaining compatibility
