# EATP Integration with MCP and A2A Protocols

**Status**: Informative (non-normative positioning)
**Version**: not versioned — see note below
**Date**: 2026-08-22
**License**: CC BY 4.0
**Editor**: Terrene Foundation Standards Working Group

---

> **This document is informative.** It records rationale and context; it owns no
> normative decision and defines no conformance requirement. Per
> `00-suite-conformance.md` §3.1 the version-pinning rule binds *normative citations of
> an owned decision* — because this document owns none, citations of it do not carry a
> version pin, and none is assigned.

---

## Protocol Landscape

### Model Context Protocol (MCP)

- **Source**: Anthropic
- **Purpose**: Connect AI systems to enterprise context (data, tools, knowledge)
- **Focus**: Context retrieval and injection

### Agent2Agent Protocol (A2A)

- **Source**: Google
- **Purpose**: Enable agent-to-agent communication and coordination
- **Focus**: Agent discovery, task delegation, result sharing

### Enterprise Agent Trust Protocol (EATP)

- **Source**: Terrene Foundation
- **Purpose**: Establish, verify, and audit trust for enterprise agents
- **Focus**: Trust, authorization, governance

## Complementary Roles

```
┌─────────────────────────────────────────────────────────────────┐
│                    PROTOCOL STACK                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│                    APPLICATION LAYER                            │
│                    (Business Logic)                             │
│                                                                 │
│  ─────────────────────────────────────────────────────────────  │
│                                                                 │
│                      ┌──────────┐                               │
│                      │   MCP    │    Context Layer              │
│                      │          │    "What the agent knows"     │
│                      └──────────┘                               │
│                                                                 │
│                      ┌──────────┐                               │
│                      │   A2A    │    Communication Layer        │
│                      │          │    "How agents coordinate"    │
│                      └──────────┘                               │
│                                                                 │
│                      ┌──────────┐                               │
│                      │  EATP    │    Trust Layer                │
│                      │          │    "Who is authorized"        │
│                      └──────────┘                               │
│                                                                 │
│  ─────────────────────────────────────────────────────────────  │
│                                                                 │
│                    INFRASTRUCTURE LAYER                         │
│                    (Networks, Compute, Storage)                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## Integration Pattern: MCP + EATP

### Challenge

MCP provides context access but does not address:

- Who authorized context access?
- What constraints govern context usage?
- How is context access audited?

### Integration Approach

```
┌────────────────────────────────────────────────────────────────┐
│                  MCP WITH EATP INTEGRATION                     │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│   Agent                    MCP Server          Enterprise      │
│     │                          │               Context         │
│     │                          │                  │            │
│     │ 1. MCP Request           │                  │            │
│     │    + EATP Credentials    │                  │            │
│     │─────────────────────────►│                  │            │
│     │                          │                  │            │
│     │                          │ 2. EATP VERIFY   │            │
│     │                          │────────────────► │            │
│     │                          │                  │            │
│     │                          │ 3. Auth Decision │            │
│     │                          │◄──────────────── │            │
│     │                          │                  │            │
│     │                          │ 4. If ALLOW,     │            │
│     │                          │    Fetch Context │            │
│     │                          │◄────────────────►│            │
│     │                          │                  │            │
│     │ 5. Context Response      │                  │            │
│     │    + EATP Audit Anchor   │                  │            │
│     │◄─────────────────────────│                  │            │
│     │                          │                  │            │
│     │ 6. EATP AUDIT            │                  │            │
│     │─────────────────────────────────────────────────────────►│
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

### Specific Integration Points

1. **MCP Tool Call**: Before executing any MCP tool, verify EATP authorization
2. **MCP Resource Access**: Context access requires EATP capability attestation
3. **MCP Server Registration**: MCP servers carry EATP capability attestations
4. **Audit Trail**: Every MCP operation generates EATP audit anchor

## Integration Pattern: A2A + EATP

### Challenge

A2A enables agent coordination but does not address:

- How do agents trust each other?
- How is authority delegated across agent boundaries?
- Who is accountable for cross-agent actions?

### Integration Approach

```
┌────────────────────────────────────────────────────────────────┐
│                  A2A WITH EATP INTEGRATION                     │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│   Agent A                 A2A Protocol              Agent B    │
│     │                          │                       │       │
│     │ 1. A2A Task Request      │                       │       │
│     │    + EATP Delegation     │                       │       │
│     │─────────────────────────►│                       │       │
│     │                          │                       │       │
│     │                          │ 2. A2A Forward Task   │       │
│     │                          │    + EATP Delegation  │       │
│     │                          │──────────────────────►│       │
│     │                          │                       │       │
│     │                          │    3. EATP VERIFY     │       │
│     │                          │    (Validate chain    │       │
│     │                          │     from Agent A)     │       │
│     │                          │                       │       │
│     │                          │ 4. Execute Task       │       │
│     │                          │    (Within constraints)│      │
│     │                          │                       │       │
│     │                          │ 5. A2A Result         │       │
│     │                          │    + EATP Audit       │       │
│     │                          │◄──────────────────────│       │
│     │                          │                       │       │
│     │ 6. A2A Result            │                       │       │
│     │    + EATP Audit Chain    │                       │       │
│     │◄─────────────────────────│                       │       │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

### Specific Integration Points

1. **Agent Discovery**: A2A agent cards include EATP capability attestations
2. **Task Delegation**: A2A task requests carry EATP delegation records
3. **Cross-Agent Authorization**: Receiving agent verifies EATP chain before acting
4. **Composite Audit**: A2A interactions produce linked EATP audit chains

## Combined Integration: MCP + A2A + EATP

### Scenario: Multi-Agent Enterprise Workflow

```
┌────────────────────────────────────────────────────────────────┐
│             COMPLETE PROTOCOL INTEGRATION                      │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│   User Request: "Generate quarterly finance report"            │
│                                                                │
│   ┌──────────────────────────────────────────────────────────┐ │
│   │ ORCHESTRATOR AGENT                                        │ │
│   │   - EATP Capability: report_generation, agent_delegation │ │
│   └──────────────────────────────────────────────────────────┘ │
│                │                                               │
│                │ A2A + EATP Delegation                         │
│                ▼                                               │
│   ┌──────────────────────────────────────────────────────────┐ │
│   │ DATA AGENT                                                │ │
│   │   - EATP Capability: data_query (constrained)            │ │
│   │   - MCP + EATP: Access financial database                │ │
│   │   - Audit: All queries logged with EATP anchor           │ │
│   └──────────────────────────────────────────────────────────┘ │
│                │                                               │
│                │ A2A Result + EATP Audit                       │
│                ▼                                               │
│   ┌──────────────────────────────────────────────────────────┐ │
│   │ ANALYSIS AGENT                                            │ │
│   │   - EATP Capability: data_analysis (constrained)         │ │
│   │   - MCP + EATP: Access analysis tools                    │ │
│   │   - Audit: Analysis operations logged                    │ │
│   └──────────────────────────────────────────────────────────┘ │
│                │                                               │
│                │ A2A Result + EATP Audit                       │
│                ▼                                               │
│   ┌──────────────────────────────────────────────────────────┐ │
│   │ REPORT AGENT                                              │ │
│   │   - EATP Capability: report_formatting                   │ │
│   │   - MCP + EATP: Access templates                         │ │
│   │   - Audit: Report generation logged                      │ │
│   └──────────────────────────────────────────────────────────┘ │
│                │                                               │
│                │ Complete EATP Audit Chain                     │
│                ▼                                               │
│   ┌──────────────────────────────────────────────────────────┐ │
│   │ FINAL OUTPUT                                              │ │
│   │   - Report with complete audit trail                     │ │
│   │   - Every data access, analysis, and generation logged   │ │
│   │   - Human can trace any output back to source            │ │
│   └──────────────────────────────────────────────────────────┘ │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

## EATP MCP Server

The Python reference implementation (`pip install "kailash[trust]"`) ships an MCP server (`kailash.trust.mcp.server`) that exposes EATP trust operations as MCP tools and trust data as MCP resources. This is the reference implementation of MCP+EATP integration, enabling any MCP-compatible AI agent framework to perform trust verification, delegation, and audit through standard MCP tool calls.

The server implements the MCP JSON-RPC protocol directly over stdio transport, without depending on an external MCP SDK.

### Starting the Server

```python
import asyncio

from kailash.trust.mcp.server import EATPMCPServer
from kailash.trust.chain_store.memory import InMemoryTrustStore

store = InMemoryTrustStore()
server = EATPMCPServer(trust_store=store)
asyncio.run(server.serve_stdio())
```

`eatp_delegate` and `eatp_revoke` also need a `TrustOperations` object, passed as `trust_ops`.

### MCP Tools

The server exposes five tools:

#### `eatp_verify`

Check whether an agent is authorized to perform an action. Returns a verdict with details.

**Input Schema:**

```json
{
  "type": "object",
  "properties": {
    "agent_id": {
      "type": "string",
      "description": "The agent requesting authorization"
    },
    "action": { "type": "string", "description": "The action to authorize" },
    "resource": {
      "type": "string",
      "description": "The resource being accessed (optional)"
    }
  },
  "required": ["agent_id", "action"]
}
```

**Output:** Verdict (`AUTO_APPROVED`, `FLAGGED`, `HELD`, `BLOCKED`), trust score, verification details, and violation list.

#### `eatp_status`

Get the current trust state for an agent, including trust score, posture, active delegations, and constraints summary.

**Input Schema:**

```json
{
  "type": "object",
  "properties": {
    "agent_id": { "type": "string", "description": "The agent to query" }
  },
  "required": ["agent_id"]
}
```

**Output:** Trust score with breakdown, posture level, capability list, delegation count, and constraint summary.

#### `eatp_audit_query`

Query the audit trail for agent actions. Supports filtering by agent and action type.

**Input Schema:**

```json
{
  "type": "object",
  "properties": {
    "agent_id": {
      "type": "string",
      "description": "Filter by agent ID (optional)"
    },
    "action": {
      "type": "string",
      "description": "Filter by action type (optional)"
    },
    "limit": {
      "type": "integer",
      "description": "Maximum records to return (default: 10)"
    }
  },
  "required": []
}
```

**Output:** List of audit anchors with timestamps, actions, results, trust chain hashes, and reasoning traces (if present and classified `public` or `restricted`).

#### `eatp_delegate`

Delegate capabilities from one agent to another. This is a privileged operation that modifies trust chains.

**Input Schema:**

```json
{
  "type": "object",
  "properties": {
    "from_agent": {
      "type": "string",
      "description": "Agent delegating capabilities"
    },
    "to_agent": {
      "type": "string",
      "description": "Agent receiving capabilities"
    },
    "capabilities": {
      "type": "array",
      "items": { "type": "string" },
      "description": "List of capability names to delegate"
    },
    "constraints": {
      "type": "object",
      "description": "Additional constraints for the delegation (optional)"
    },
    "reasoning_decision": {
      "type": "string",
      "description": "What was decided, for the reasoning trace (optional)"
    },
    "reasoning_rationale": {
      "type": "string",
      "description": "Why it was decided, for the reasoning trace (optional)"
    },
    "reasoning_confidentiality": {
      "type": "string",
      "description": "Confidentiality level of the reasoning trace: public, restricted, confidential, secret or top_secret (optional, default restricted)"
    }
  },
  "required": ["from_agent", "to_agent", "capabilities"]
}
```

**Output:** Delegation record ID, confirmation of delegated capabilities, constraint summary, and the reasoning trace (if reasoning was provided).

#### `eatp_revoke`

Revoke a delegation, optionally with every delegation that depends on it. `03-operations.md`, *Cascade Revocation*, requires every downstream delegation to be invalidated, and the default does not do that. Pass `cascade: true`.

**Input Schema:**

```json
{
  "type": "object",
  "properties": {
    "delegation_id": {
      "type": "string",
      "description": "ID of the delegation to revoke"
    },
    "cascade": {
      "type": "boolean",
      "description": "Whether to revoke downstream delegations as well (default: false)"
    }
  },
  "required": ["delegation_id"]
}
```

**Output:** Revocation confirmation with affected delegation details.

### MCP Resources

The server provides four read-only resources:

| URI Pattern                     | Description                         | Content                                              |
| ------------------------------- | ----------------------------------- | ---------------------------------------------------- |
| `eatp://authorities`            | List all organizational authorities | Authority IDs, names, types, status                  |
| `eatp://agents/{id}`            | Agent details with trust posture    | Trust score, posture, capabilities, delegation count |
| `eatp://chains/{authority_id}`  | Delegation chain visualization      | Tree structure of all delegations from an authority  |
| `eatp://constraints/{agent_id}` | Active constraint envelope          | Constraint dimensions, values, and sources           |

### Protocol Flow

```
Client                           EATP MCP Server
  │                                    │
  │  initialize                        │
  │───────────────────────────────────►│
  │◄───────────────────────────────────│  capabilities (tools + resources)
  │                                    │
  │  tools/list                        │
  │───────────────────────────────────►│
  │◄───────────────────────────────────│  5 tool definitions
  │                                    │
  │  tools/call: eatp_verify           │
  │    {agent_id, action}              │
  │───────────────────────────────────►│
  │                                    │  -> TrustOperations.verify()
  │                                    │  -> StrictEnforcer.classify()
  │◄───────────────────────────────────│  {verdict, score, details}
  │                                    │
  │  resources/list                    │
  │───────────────────────────────────►│
  │◄───────────────────────────────────│  4 resource templates
  │                                    │
  │  resources/read: eatp://agents/001 │
  │───────────────────────────────────►│
  │◄───────────────────────────────────│  {trust_score, posture, caps...}
```

## Standalone SDK Integration Patterns

The module `kailash.trust` (`pip install "kailash[trust]"`) can be integrated into any Python application. The following patterns show framework-agnostic integration approaches.

### Pattern 1: Decorator Integration

The simplest integration path. Add EATP trust verification to existing functions with decorators:

```python
from kailash.trust.enforce import verified, audited

# Verify trust before execution
@verified(agent_id="agent-001", action="read_financial_data")
async def query_database(query: str) -> dict:
    return await db.execute(query)

# Bind TrustOperations at application startup
from kailash.trust import TrustOperations, TrustKeyManager
from kailash.trust.chain_store.memory import InMemoryTrustStore

store = InMemoryTrustStore()
await store.initialize()
ops = TrustOperations(authority_registry=registry, key_manager=key_mgr, trust_store=store)

query_database.set_ops(ops)
```

### Pattern 2: Middleware Integration

For web frameworks (FastAPI, Django, Flask), EATP verification can be implemented as middleware:

```python
from kailash.trust import TrustOperations
from kailash.trust.enforce.strict import StrictEnforcer, EATPBlockedError

class EATPMiddleware:
    def __init__(self, ops: TrustOperations):
        self.ops = ops
        self.enforcer = StrictEnforcer()

    async def verify_request(self, agent_id: str, action: str):
        result = await self.ops.verify(agent_id=agent_id, action=action)
        self.enforcer.enforce(agent_id=agent_id, action=action, result=result)
```

### Pattern 3: Shadow Mode Rollout

Deploy EATP in observation mode before enforcing, to understand what would be blocked:

```python
from kailash.trust.enforce.shadow import ShadowEnforcer

shadow = ShadowEnforcer()

async def handle_action(agent_id: str, action: str):
    result = await ops.verify(agent_id=agent_id, action=action)
    verdict = shadow.check(agent_id=agent_id, action=action, result=result)
    # Execution always proceeds; verdict is logged only

    # After sufficient observation:
    print(shadow.report())
    # Shows block rate, hold rate, pass rate, top blocked agents
```

### Pattern 4: Interop Token Exchange

For cross-system integration, export EATP trust chains as standard tokens:

```python
from kailash.trust.interop.jwt import export_chain_as_jwt
from kailash.trust.interop.w3c_vc import export_as_verifiable_credential
from kailash.trust.interop.ucan import to_ucan

# JWT for API authentication
jwt_token = export_chain_as_jwt(chain, signing_key)

# W3C VC for cross-organization trust
vc = export_as_verifiable_credential(chain, "did:eatp:org-acme", signing_key)

# UCAN for decentralized delegation
ucan_token = to_ucan(delegation, signing_key)
```

## Implementation Requirements

### For MCP Integration

- MCP servers must accept EATP credentials
- MCP protocol extensions for EATP headers
- EATP middleware for MCP proxies
- The module `kailash.trust` provides a reference MCP server (`kailash.trust.mcp.server`) as a starting point

### For A2A Integration

- A2A agent cards include EATP capability attestations
- A2A messages carry EATP delegation records
- A2A protocol extensions for cross-agent trust

### For Combined Scenarios

- Unified trust resolution across protocols
- Combined audit trail aggregation
- Performance optimization for multi-protocol verification

### For Standalone SDK Integration

- `pip install "kailash[trust]"` is sufficient
- Any Python web framework or agent framework can integrate via decorators, middleware, or direct API calls
- Storage backend is pluggable: in-memory for development, the filesystem for the CLI, or SQLite

## CARE Integration: The Accountability Chain

EATP is the trust infrastructure layer of the CARE governance framework. The Trust Lineage Chain answers the questions that the CARE Trust Plane requires:

| Question                                | Answer                     | EATP Element         |
| --------------------------------------- | -------------------------- | -------------------- |
| 1. What happened?                       | The action record          | Audit Anchor         |
| 2. Who authorized it?                   | The delegation chain       | Delegation Record(s) |
| 3. What boundaries applied?             | The constraints            | Constraint Envelope  |
| 4. Who set those boundaries?            | The trust governance       | Trust Plane records  |
| 5. Who accepts ultimate accountability? | The root authority         | Genesis Record       |
| 6. **Why was it authorized?**           | **The decision rationale** | **Reasoning Trace**  |

Question 6 is new. With reasoning traces, the CARE accountability chain is complete: every autonomous action can be traced not only to its authorizing human, but to the reasoning behind the authorization. This satisfies the CARE principle that human judgment must be traceable, not just human identity.

Reasoning traces are optional — not every action warrants documented reasoning. But for high-stakes delegations and regulated operations, reasoning traces close the gap between "we know who authorized it" and "we know why they authorized it."

## Community Initiative Implications

1. **Standards Work**: Define integration specifications for MCP+EATP and A2A+EATP
2. **Reference Implementations**: The module `kailash.trust` provides an open source reference implementation of MCP integration
3. **Conformance Testing**: Test interoperability across implementations
4. **Vendor Ecosystem**: Implementers declare their own conformance ([07-conformance.md](./07-conformance.md))
5. **Documentation**: Create integration guides and best practices
