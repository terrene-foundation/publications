# EATP Standalone SDK

**Status**: Informative (implementation documentation)
**Version**: not versioned — see note below
**Date**: 2026-12-23
**License**: CC BY 4.0
**Editor**: Terrene Foundation Standards Working Group

---

> **This document is informative.** It records rationale and context; it owns no
> normative decision and defines no conformance requirement. Per
> `00-suite-conformance.md` §3.1 the version-pinning rule binds *normative citations of
> an owned decision* — because this document owns none, citations of it do not carry a
> version pin, and none is assigned.

---

## Purpose

The Python reference implementation of EATP is the module `kailash.trust`, part of the package `kailash`. It can be used on its own, without the rest of that package. It is open source under Apache 2.0, published by the Terrene Foundation.

This page describes `kailash` 2.65.0. The specifications in this directory define EATP; the package does not. Where the two differ, the specifications govern.

## Installation

```bash
pip install "kailash[trust]"
```

Requires Python 3.11+. The extra `trust` installs the cryptographic libraries that signing and verification need. There is no separate package named `eatp`; `eatp` is the name of the command that this package installs.

## Quick Start

From install to first VERIFY:

```python
import asyncio
from kailash.trust import TrustOperations, TrustKeyManager, CapabilityRequest
from kailash.trust.chain import AuthorityType, CapabilityType
from kailash.trust.signing.crypto import generate_keypair
from kailash.trust.chain_store.memory import InMemoryTrustStore
from kailash.trust.authority import OrganizationalAuthority, AuthorityPermission

async def main():
    # 1. Setup store and keys
    store = InMemoryTrustStore()
    await store.initialize()
    key_mgr = TrustKeyManager()
    priv_key, pub_key = generate_keypair()
    key_mgr.register_key("key-org", priv_key)

    # 2. Register authority
    authority = OrganizationalAuthority(
        id="org-acme", name="ACME Corp",
        authority_type=AuthorityType.ORGANIZATION,
        public_key=pub_key, signing_key_id="key-org",
        permissions=[AuthorityPermission.CREATE_AGENTS],
    )

    # 3. Minimal registry (in production, use a real registry)
    class Registry:
        async def initialize(self): pass
        async def get_authority(self, aid, include_inactive=False):
            return authority

    # 4. ESTABLISH trust
    ops = TrustOperations(
        authority_registry=Registry(),
        key_manager=key_mgr,
        trust_store=store,
    )
    chain = await ops.establish(
        agent_id="agent-001",
        authority_id="org-acme",
        capabilities=[
            CapabilityRequest(capability="analyze_data", capability_type=CapabilityType.ACTION),
        ],
    )

    # 5. VERIFY before acting
    result = await ops.verify(agent_id="agent-001", action="analyze_data")
    print(f"Verified: {result.valid}")  # True

asyncio.run(main())
```

## CLI

The `eatp` command manages the trust lifecycle from the terminal. All commands use the `FilesystemStore` for persistent local storage, with automatic fallback to `InMemoryTrustStore`.

### Core Commands

| Command          | Description                                 |
| ---------------- | ------------------------------------------- |
| `eatp init`      | Create authority keypair and genesis record |
| `eatp establish` | Establish trust for a new agent             |
| `eatp delegate`  | Delegate capabilities to another agent      |
| `eatp verify`    | Verify an agent's trust for an action       |
| `eatp revoke`    | Revoke a delegation                         |
| `eatp status`    | Show agent trust chain status               |
| `eatp version`   | Show SDK version                            |

### Utility Commands

| Command             | Description                              |
| ------------------- | ---------------------------------------- |
| `eatp audit`        | Query the audit trail                    |
| `eatp export`       | Export trust chain as JSON               |
| `eatp verify-chain` | Cryptographically verify an entire chain |
| `eatp scan`         | Scan a directory for EATP configuration  |

### Usage Examples

```bash
# Initialize an authority
eatp init --name "Acme Corp" --type organization

# Establish trust for two agents (use the authority ID that init printed)
eatp establish agent-001 --authority auth-abc123 \
    --capabilities analyze_data,read_reports
eatp establish agent-002 --authority auth-abc123 \
    --capabilities read_reports

# Verify before acting
eatp verify agent-001 --action analyze_data

# Delegate to another agent with constraint tightening
eatp delegate --from agent-001 --to agent-002 \
    --capabilities analyze_data --constraints no_pii_export

# Check status
eatp status agent-001

# Query audit trail
eatp audit agent-001 --limit 20

# Export as JSON
eatp export agent-001

# Cryptographic verification of entire chain
eatp verify-chain agent-001
```

## MCP Server

The package includes an MCP server (`kailash.trust.mcp.server`) that exposes trust operations as MCP tools and trust data as MCP resources. This enables AI agent frameworks to interact with EATP via the Model Context Protocol.

The MCP server uses JSON-RPC over stdio transport and implements the MCP specification directly without depending on an external MCP SDK.

### Starting the Server

```bash
python -c "import asyncio; from kailash.trust.mcp.server import run_server; asyncio.run(run_server())"
```

Pass `trust_store` and `trust_ops` to `run_server` to serve an existing store. Delegation and revocation need `trust_ops`.

### MCP Tools

| Tool               | Description                                                |
| ------------------ | ---------------------------------------------------------- |
| `eatp_verify`      | Check action authorization (verdict + details)             |
| `eatp_status`      | Get trust state (score, posture, delegations, constraints) |
| `eatp_audit_query` | Query audit trail with filters                             |
| `eatp_delegate`    | Delegate capabilities between agents                       |
| `eatp_revoke`      | Revoke a delegation                                        |

### MCP Resources

| URI                             | Description                         |
| ------------------------------- | ----------------------------------- |
| `eatp://authorities`            | List all organizational authorities |
| `eatp://agents/{id}`            | Agent details with trust posture    |
| `eatp://chains/{authority_id}`  | Delegation chain visualization      |
| `eatp://constraints/{agent_id}` | Active constraint envelope          |

See [04-integration.md](./04-integration.md) for full MCP tool schemas and integration patterns.

## Enforcement Utilities

The `kailash.trust.enforce` module provides three ways to integrate EATP trust verification into application code.

### StrictEnforcer

Production enforcement. Classifies VERIFY results into four verdicts and takes action:

| Verdict         | Behavior                                                                |
| --------------- | ----------------------------------------------------------------------- |
| `AUTO_APPROVED` | Valid, no issues -- proceed                                             |
| `FLAGGED`       | Valid with warnings (near constraint boundary) -- proceed and highlight |
| `HELD`          | Soft limit exceeded -- queue for human review                           |
| `BLOCKED`       | Hard limit violated -- reject with `EATPBlockedError`                   |

```python
from kailash.trust.enforce.strict import StrictEnforcer, HeldBehavior

enforcer = StrictEnforcer(on_held=HeldBehavior.RAISE)

result = await ops.verify(agent_id="agent-001", action="read_data")
verdict = enforcer.enforce(
    agent_id="agent-001",
    action="read_data",
    result=result,
)
# Raises EATPBlockedError if blocked, EATPHeldError if held
```

The `HeldBehavior` enum controls what happens when a verdict is HELD:

- `RAISE`: Raise `EATPHeldError` (default)
- `QUEUE`: Add to internal review queue
- `CALLBACK`: Invoke user-provided callback that returns `True` (allow) or `False` (deny)

### ShadowEnforcer

Observation mode for gradual rollout. Runs the same classification logic as `StrictEnforcer` but never blocks execution. Logs all verdicts and collects metrics.

```python
from kailash.trust.enforce.shadow import ShadowEnforcer

shadow = ShadowEnforcer()

# Run verification without blocking
verdict = shadow.check(
    agent_id="agent-001",
    action="read_data",
    result=verify_result,
)
# Execution always proceeds regardless of verdict

# After collecting data
print(shadow.report())
# EATP Shadow Enforcement Report
# ========================================
# Total checks:     1234
# Auto-approved:    1100 (89.1% pass rate)
# Flagged:          50
# Would hold:       34 (2.8%)
# Would block:      50 (4.1%)
```

Shadow metrics include `block_rate`, `hold_rate`, and `pass_rate` properties, plus per-agent breakdowns of blocked actions.

### Decorators

Three-line integration for any Python function:

```python
from kailash.trust.enforce import verified, audited, shadow

# Verify trust before execution
@verified(agent_id="agent-001", action="read_data")
async def read_sensitive_data(query: str) -> dict:
    return await db.execute(query)

# Record audit trail after execution
@audited(agent_id="agent-001")
async def process_data(data: dict) -> dict:
    return transform(data)

# Shadow mode: log verdicts without blocking
@shadow(agent_id="agent-001", action="read_data")
async def read_data_with_shadow():
    return await fetch()
```

All decorators support deferred `TrustOperations` binding via `set_ops()`:

```python
@verified(agent_id="agent-001", action="read_data")
async def read_data():
    return await fetch()

# Configure TrustOperations later (e.g., at application startup)
read_data.set_ops(ops)
```

Both sync and async functions are supported. The decorators detect whether the wrapped function is a coroutine and use the appropriate execution strategy.

## Storage Backends

The package ships three storage backends, all implementing the `TrustStore` abstract base class.

### InMemoryTrustStore

In-memory storage for testing and development. Data is lost on process exit.

```python
from kailash.trust.chain_store.memory import InMemoryTrustStore

store = InMemoryTrustStore()
await store.initialize()
```

### FilesystemStore

File-based persistent storage. Chains are stored as JSON files in a configurable directory. Used by the CLI by default.

```python
from kailash.trust.chain_store.filesystem import FilesystemStore

store = FilesystemStore(base_dir="~/.eatp/chains")
await store.initialize()
```

### SqliteTrustStore

Persistent storage in a SQLite database file.

```python
from kailash.trust.chain_store.sqlite import SqliteTrustStore

store = SqliteTrustStore(db_path="trust.db")
await store.initialize()
```

All stores provide the same interface: `store_chain()`, `get_chain()`, `update_chain()`, `delete_chain()`, `list_chains()`, `count_chains()`, and `close()`.

### Transactional Operations

`InMemoryTrustStore` provides atomic updates across several chains:

```python
async with store.transaction() as tx:
    await tx.update_chain("agent-1", chain1)
    await tx.update_chain("agent-2", chain2)
    await tx.commit()  # Both updates applied atomically
```

If an exception occurs or `commit()` is not called, all changes are rolled back.

## Trust Scoring

The `kailash.trust.scoring` module computes deterministic trust scores (0--100) for agents based on five weighted factors:

| Factor              | Weight | Description                                      |
| ------------------- | ------ | ------------------------------------------------ |
| Chain completeness  | 30%    | Has genesis, capabilities, constraint envelope   |
| Delegation depth    | 15%    | Deeper chains score lower (more risk)            |
| Constraint coverage | 25%    | More constraints score higher (well-constrained) |
| Posture level       | 20%    | Stricter posture scores higher                   |
| Chain recency       | 10%    | Recent updates score higher                      |

Scores map to letter grades: A (90--100), B (80--89), C (70--79), D (60--69), F (0--59).

```python
from kailash.trust.scoring import compute_trust_score, generate_trust_report

score = await compute_trust_score("agent-001", store)
print(f"Score: {score.score} ({score.grade})")
print(f"Breakdown: {score.breakdown}")

report = await generate_trust_report("agent-001", store)
for risk in report.risk_indicators:
    print(f"  Risk: {risk}")
for rec in report.recommendations:
    print(f"  Recommendation: {rec}")
```

## Trust Postures

The `kailash.trust.posture.postures` module defines a five-level state machine governing how much autonomy an agent has:

| Posture in this suite | `TrustPosture` member | Autonomy | Human Role                                        |
| --------------------- | --------------------- | -------- | ------------------------------------------------- |
| Pseudo-Agent          | `PSEUDO`              | None     | Human in-the-loop; agent is interface only        |
| Supervised            | `TOOL`                | Low      | Human in-the-loop; agent proposes, human approves |
| Shared Planning       | `SUPERVISED`          | Medium   | Human on-the-loop; human and agent co-plan        |
| Continuous Insight    | `DELEGATING`          | High     | Human on-the-loop; agent executes, human monitors |
| Delegated             | `AUTONOMOUS`          | Full     | Human over-the-loop; remote monitoring            |

The member names are the package's own. Map them by `autonomy_level` (1 to 5), as `11-posture-store.md` §3.3 numbers the postures. In particular the member `SUPERVISED` has level 3, which this suite calls Shared Planning. Records use the names of this suite.

Postures can be upgraded as trust builds through demonstrated performance and downgraded instantly if conditions change. They are transitioned programmatically via the `PostureStateMachine` and factored into trust scoring.

## Constraint System

The package has five constraint dimensions, seven constraint types, and six built-in templates.

### Constraint Dimensions

| Dimension         | Controls                                                       |
| ----------------- | -------------------------------------------------------------- |
| **Financial**     | Transaction limits, spending caps, cumulative budgets          |
| **Operational**   | Permitted and blocked actions, visibility level                |
| **Temporal**      | Operating hours, blackout periods, time-bounded authorizations |
| **Data Access**   | Classification ceiling, read-only mode, PII access             |
| **Communication** | Permitted channels, rate limits, external access               |

### Constraint Types

The `ConstraintType` enum has one member for each dimension above and two that apply across dimensions:

| Type                                                                    | Description                                                                     |
| ----------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `FINANCIAL`, `OPERATIONAL`, `TEMPORAL`, `DATA_ACCESS`, `COMMUNICATION`  | A bound in the dimension of that name                                           |
| `AUDIT_REQUIREMENT`                                                     | Mandates on what must be recorded                                               |
| `REASONING_REQUIRED`                                                    | Mandates that a reasoning trace must be present on the constrained operation. Enforcement escalates with the verification gradient: advisory at STANDARD, mandatory at FULL. See [02-trust-lineage-chain.md@v0.9, Section 6](./02-trust-lineage-chain.md#reasoning_required-constraint). |

### Built-in Templates

```python
from kailash.trust.templates import get_template, customize_template

# Load a built-in template
finance_constraints = get_template("finance")

# Customize it
custom = customize_template("finance", {"financial": {"max_amount": 50000}})
```

Available templates: `governance`, `finance`, `community`, `standards`, `audit`, `minimal`.

## Reasoning Traces

The package supports optional structured reasoning traces. Their current definition is in [02-trust-lineage-chain.md@v0.9, Section 6](./02-trust-lineage-chain.md#section-6-reasoning-traces). Reasoning traces attach to Delegation Records and Audit Anchors, documenting WHY a trust decision was made.

### Key Features

- **Structured fields**: `decision`, `rationale`, `confidentiality`, `alternatives_considered`, `evidence`, `methodology`, `confidence`, `timestamp`
- **Dual-binding signing**: The `reasoning_trace_hash` (SHA-256 of JCS-canonicalized content) is always included in the parent record's signing payload (`null` when no reasoning trace is present). A separate `reasoning_signature` enables independent content verification.
- **Confidentiality classification**: Five levels (PUBLIC, RESTRICTED, CONFIDENTIAL, SECRET, TOP_SECRET) govern disclosure, encryption, and retention. Confidentiality cannot be downgraded after signing.
- **SD-JWT selective disclosure**: Reasoning traces are disclosed or withheld in SD-JWT exports based on their confidentiality level. See [06-interoperability.md@v0.10](./06-interoperability.md#sd-jwt-selective-disclosure) for details.
- **Input validation**: `confidence` MUST be in range [0.0, 1.0]. Free-text fields have SHOULD-level maximum lengths.

For the full specification of reasoning trace structure, signing strategy, privacy model, verification interaction, and honest limitations, see [02-trust-lineage-chain.md@v0.9, Section 6](./02-trust-lineage-chain.md#section-6-reasoning-traces).

## Package Structure

```
kailash/trust/
    __init__.py          # Public API: TrustOperations, chain types, crypto
    authority.py         # OrganizationalAuthority, AuthorityPermission
    chain.py             # TrustLineageChain, 5 elements, verification types
    scoring.py           # Trust scoring engine (0-100 scores)
    operations/          # TrustOperations (ESTABLISH, DELEGATE, VERIFY, AUDIT)
    signing/
        crypto.py        # Ed25519 signing/verification via PyNaCl
    posture/
        postures.py      # 5-level trust posture state machine
    reasoning/
        traces.py        # ReasoningTrace, ConfidentialityLevel
    templates/           # Constraint dimension templates
    chain_store/
        __init__.py      # TrustStore ABC
        memory.py        # InMemoryTrustStore
        filesystem.py    # FilesystemStore
        sqlite.py        # SqliteTrustStore
    enforce/
        __init__.py      # Public API: verified, audited, shadow
        strict.py        # StrictEnforcer, Verdict, EATPBlockedError
        shadow.py        # ShadowEnforcer, ShadowMetrics
        decorators.py    # @verified, @audited, @shadow decorators
    interop/
        jwt.py           # JWT (RFC 7519) export/import
        w3c_vc.py        # W3C Verifiable Credentials
        did.py           # DID:key and DID:eatp identity
        ucan.py          # UCAN v0.10.0 delegation tokens
        sd_jwt.py        # SD-JWT selective disclosure
        biscuit.py       # Biscuit-inspired attenuation tokens
    mcp/
        server.py        # MCP server (JSON-RPC over stdio)
    cli/
        commands.py      # CLI command implementations
```

## Wire Format Mapping

The Python SDK uses implementation-specific field names that map to the protocol's abstract element definitions in [02-trust-lineage-chain.md@v0.9](./02-trust-lineage-chain.md). External implementations building interoperable EATP clients must map accordingly.

Rows marked with a dash (--) in the Spec Field column are SDK extensions not present in the abstract specification. The tables list only the fields for which the package has a name of its own. [02-trust-lineage-chain.md@v0.9](./02-trust-lineage-chain.md) holds the full list of fields.

### Genesis Record

| Spec Field   | SDK Field             | Notes                                                                       |
| ------------ | --------------------- | --------------------------------------------------------------------------- |
| authority_id | authority_id          | Same                                                                        |
| public_key   | (on Authority)        | SDK stores public key on OrganizationalAuthority, not on the genesis record |
| created      | created_at            | ISO 8601 datetime                                                           |
| signature    | signature             | Same                                                                        |
| --           | id                    | SDK extension: unique record identifier                                     |
| --           | agent_id              | SDK extension: identifies the agent being established                       |
| --           | authority_type        | SDK extension: enum (ORGANIZATION, SYSTEM, HUMAN)                           |
| --           | signature_algorithm   | SDK extension: defaults to "Ed25519"                                        |
| --           | expires_at            | SDK extension: optional expiry datetime                                     |
| --           | metadata              | SDK extension: arbitrary key-value pairs                                    |

### Delegation Record

| Spec Field           | SDK Field              | Notes                                                                      |
| -------------------- | ---------------------- | -------------------------------------------------------------------------- |
| delegator            | delegator_id           | Agent identifier                                                           |
| delegate             | delegatee_id           | Agent identifier                                                           |
| scope                | capabilities_delegated | List of capability strings                                                 |
| constraints          | constraint_subset      | SDK uses string list (capability IDs); spec uses object                    |
| dimension_scope      | dimension_scope        | Same (set of constraint dimensions; all five by default)                   |
| delegation_depth     | delegation_depth       | Distance from genesis authority (0 = direct); promoted from CARE extension |
| chain_ref            | parent_delegation_id   | Optional reference to parent delegation                                    |
| signature            | signature              | Same                                                                       |
| reasoning_trace      | reasoning_trace        | Same (optional ReasoningTrace)                                             |
| reasoning_trace_hash | reasoning_trace_hash   | Always present in signing payload; SHA-256 hash (`sha256:<hex>`) or `null` |
| reasoning_signature  | reasoning_signature    | Same (optional Ed25519 signature)                                          |
| --                   | id                     | SDK extension: unique record identifier                                    |
| --                   | task_id                | SDK extension: task context for delegation                                 |
| --                   | delegated_at           | SDK extension: ISO 8601 timestamp                                          |
| --                   | expires_at             | SDK extension: optional expiry                                             |
| --                   | human_origin           | CARE extension: stable identifier of the accountable human authority; never a name or contact |
| --                   | delegation_chain       | CARE extension: full path from human                                       |

### Capability Attestation

| Spec Field   | SDK Field       | Notes                                              |
| ------------ | --------------- | -------------------------------------------------- |
| capabilities | capability      | SDK uses singular (one attestation per capability) |
| constraints  | constraints     | Same                                               |
| issuer       | attester_id     | Entity that attested the capability                |
| valid_from   | attested_at     | ISO 8601 datetime                                  |
| valid_until  | expires_at      | ISO 8601 datetime (optional)                       |
| signature    | signature       | Same                                               |
| --           | id              | SDK extension: unique record identifier            |
| --           | capability_type | SDK extension: enum (ACCESS, ACTION, DELEGATION)   |
| --           | scope           | SDK extension: optional scope dict                 |

### Audit Anchor

| Spec Field           | SDK Field            | Notes                                                          |
| -------------------- | -------------------- | -------------------------------------------------------------- |
| transaction_id       | id                   | Unique record identifier                                       |
| lineage_hash         | trust_chain_hash     | SHA-256 hash of trust lineage                                  |
| outcome.status       | result               | SDK uses ActionResult enum (SUCCESS, FAILURE, DENIED, PARTIAL) |
| timestamp            | timestamp            | Same                                                           |
| reasoning_trace      | reasoning_trace      | Same                                                           |
| reasoning_trace_hash | reasoning_trace_hash | Same                                                           |
| reasoning_signature  | reasoning_signature  | Same                                                           |
| --                   | agent_id             | SDK extension: identifies the acting agent                     |
| --                   | action               | SDK extension: what action was performed                       |
| --                   | resource             | SDK extension: optional resource accessed                      |
| --                   | parent_anchor_id     | SDK extension: optional chain to previous anchor               |
| --                   | context              | SDK extension: arbitrary context dict                          |
| --                   | human_origin         | CARE extension: stable identifier of the accountable human authority; never a name or contact; not a member of an `eatp-record-1` anchor; use `principal_ref` |

This table describes an anchor without `record_format`. The signed layout of an anchor under `eatp-record-1`, and the closed list of its members, are in [02-trust-lineage-chain.md@v0.9, Element 5](./02-trust-lineage-chain.md#element-5-audit-anchor) (B-0 to B-7).

### Interoperability Notes

**SDK extensions are optional.** A compliant EATP implementation may omit all fields marked as SDK extensions. These fields exist to support operational concerns (unique IDs, timestamps, task context) that are useful in production but not required by the protocol.

**CARE extensions are from the CARE governance framework.** The fields `human_origin`, `delegation_chain`, and `delegation_depth` implement CARE's requirement that every agent action traces back to human authority. They are optional for EATP-only implementations and required only when CARE governance integration is active. On an Audit Anchor under `eatp-record-1`, `principal_ref` takes the place of `human_origin`, and an SDK extension field is a signed member only where the profile of the anchor's subtype lists it.

**Single capability per attestation.** The spec defines `capabilities` (plural) on CapabilityAttestation, allowing a single attestation to cover multiple capabilities. The SDK creates one CapabilityAttestation per capability, using the singular field name `capability`. This design enables finer-grained revocation -- revoking a single capability does not affect attestations for other capabilities held by the same agent. External implementations may use either approach; the VERIFY operation checks capability membership regardless of attestation granularity.

## Relationship to Kailash

`kailash.trust` is one module of the open source package `kailash`. The rest of that package, and the packages built on it, add orchestration, an agent registry and multi-agent coordination. None of them is needed to use `kailash.trust`.

All of it is open source under Apache 2.0, published by the Terrene Foundation. The implementation itself carries no higher conformance level by being the Foundation's: see [07-conformance.md](./07-conformance.md), § *Reference Implementation*.
