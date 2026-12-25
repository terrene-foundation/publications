# PACT — Principled Architecture for Constrained Trust

PACT is a **ratified Terrene Foundation standard** for constrained AI agent systems. It provides organisational structure for the Trinity standards (CARE, EATP, CO) and specifies the runtime surfaces that bind their guarantees together. Published under CC BY 4.0 by the Terrene Foundation.

PACT is a ratified Terrene Foundation standard (v1.0, promoted 2026-06-21). The specifications under this directory are versioned and citable.

## Position in Architecture

PACT sits between CARE (philosophy), EATP (trust protocol), and CO (methodology) and the runtime surfaces that enforce them:

```
CARE (Philosophy: What is the human for?)
EATP (Trust Protocol: How do we trace human authority?)
CO (Methodology: How does the human structure AI's work?)
  |
  └── PACT (Standard: How do these meet at runtime?)
        ├── D/T/R grammar (Department, Team, Role)
        ├── Operating Envelope delegation
        ├── Knowledge Clearance
        ├── Verification Gradient
        └── Positional Addressing
```

The MCP-governance and ENVELOPE specs in this directory are the runtime surfaces where PACT meets the Model Context Protocol and the skill ingest path.

## Contents

1. [01-accountability-grammar.md](./01-accountability-grammar.md) — Accountability grammar and positional addressing (Department, Team and Role; occupancy and vacancy; bridges; stable identifiers)
2. [02-operating-envelope.md](./02-operating-envelope.md) — Operating envelope and delegation (how envelopes compose and tighten, emergency bypass, how current a computed envelope must be)
3. [03-knowledge-clearance.md](./03-knowledge-clearance.md) — Knowledge clearance and the verification gradient (who may know what, information barriers and bridges, how deeply a claim is checked)
4. [04-mcp-governance-enforcer.md](./04-mcp-governance-enforcer.md) — Runtime enforcement middleware for PACT-constrained MCP tool invocation (Strict-vs-Shadow modes, FailAudited operator override, hook surface paired with `interoperability/02-mcp-transports.md` through [shared-hook-contract.md](../interoperability/shared-hook-contract.md))
5. [05-envelope-schema.md](./05-envelope-schema.md) — `ENVELOPE.md` schema and permission-to-PACT-dimension mapping (skill-ingest authority binding, `force_install` ritual, ancestor delegation chain)
6. [06-governance-telemetry.md](./06-governance-telemetry.md) — Governance telemetry (the figures a board uses to see whether oversight is working, and what they may not be used for)
7. [07-limits-schedule-binding.md](./07-limits-schedule-binding.md) — Limits schedule binding (how an approved schedule of limits is bound to the limits in force)

### Current versions

| Specification | Version | Date |
| --- | --- | --- |
| [01-accountability-grammar.md](./01-accountability-grammar.md) | v1.2 | 2026-12-24 |
| [02-operating-envelope.md](./02-operating-envelope.md) | v1.2 | 2026-12-24 |
| [03-knowledge-clearance.md](./03-knowledge-clearance.md) | v1.1 | 2026-12-25 |
| [04-mcp-governance-enforcer.md](./04-mcp-governance-enforcer.md) | v1.11 | 2026-12-25 |
| [05-envelope-schema.md](./05-envelope-schema.md) | v1.7 | 2026-12-25 |
| [06-governance-telemetry.md](./06-governance-telemetry.md) | v1.1 | 2026-12-24 |
| [07-limits-schedule-binding.md](./07-limits-schedule-binding.md) | v1.0 | 2026-12-24 |

## Key Concepts

- **Operating Envelope**: the authority a principal carries into an action — dimensions, classification ceilings, and constraints inherited from the delegation chain. Specified in [PACT-02](./02-operating-envelope.md).
- **D/T/R grammar**: the accountability structure of an organisation as **D**epartment (a persistent knowledge container), **T**eam (a fluid one), and **R**ole (a person position, which is the accountability anchor and persists even when vacant). A containment node must be immediately followed by exactly one Role before further structure attaches, so no branch of the structure exists with no position answerable for it. Specified in [PACT-01](./01-accountability-grammar.md); derived from [PACT-Core-Thesis.md](https://github.com/terrene-foundation/publications/blob/main/PACT-Core-Thesis.md) §4.1–§4.2.
- **Strict vs Shadow**: PACT-04 specifies two enforcement modes; Shadow records what Strict would have done without affecting execution, enabling pre-Strict observability.
- **Permission-to-Dimension mapping**: PACT-05 fixes how skill-declared permissions resolve to one of the five constraint dimensions (Financial, Operational, Temporal, Data Access, Communication).

## Cross-references

- [EATP](../eatp/) — trust lineage chain consumed by PACT-04 and PACT-05
- [CARE](https://github.com/terrene-foundation/publications/blob/main/CARE-Core-Thesis.md) — Mirror Thesis and Human-on-the-Loop pattern that PACT operationalises
- [Interoperability — MCP Transports](../interoperability/02-mcp-transports.md) — paired transport surface for PACT-04
