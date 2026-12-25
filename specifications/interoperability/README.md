# Interoperability Protocols

This directory holds the Terrene Foundation's **protocol-interoperability specifications** — the concrete specs that let Foundation-governed systems interoperate with external protocols and one another. It covers the MCP Alignment Profile and the shared schemas. A2A bridges and SPIFFE/SPIRE integration belong to the same category and are not yet specified here.

## Where Interoperability Sits in the Standards Landscape

```
┌─────────────────────────────────────────────────────────────────────────┐
│                       Terrene Standards Landscape                          │
├─────────────────────────────────────────────────────────────────────────┤
│   EATP (Enterprise Agent Trust Protocol)                                  │
│   CDI  (Competency Depth Index)                                           │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │              Interoperability Protocols  ◀── this directory       │   │
│   │       MCP alignment • A2A bridges • SPIFFE/SPIRE integration     │   │
│   └─────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
```

## Contents

### MCP Alignment Profile

The Foundation MCP Alignment Profile is registered among the Foundation's standards categories ("Core Protocols → MCP Alignment Profile"). Its concrete protocol sections live here:

- **[01-mcp-alignment-profile.md](./01-mcp-alignment-profile.md)** — The index of the Profile: its registered sections and which are filed.
- **[02-mcp-transports.md](./02-mcp-transports.md)** — Transport surface (which of stdio, Streamable HTTP and legacy SSE a server has to offer) and the governance hook contract, paired with [`../pact/04-mcp-governance-enforcer.md`](../pact/04-mcp-governance-enforcer.md). It scopes the "MCP/A2A Compatible" conformance label (N5). The implementer declares this label; the Foundation does not certify servers.
- **[shared-hook-contract.md](./shared-hook-contract.md)** — The hook points, their payloads and the invariants that the transport surface and the PACT-04 middleware share. Both specifications cite it at the same version.

Future Profile sections (capability mapping, EATP trust overlay, context portability) are reserved as siblings in this directory per the layout note in `02-mcp-transports.md` §1.1.

### Current versions

| Specification | Version | Date |
| --- | --- | --- |
| [01-mcp-alignment-profile.md](./01-mcp-alignment-profile.md) | v1.1 | 2026-12-25 |
| [02-mcp-transports.md](./02-mcp-transports.md) | v1.6 | 2026-12-25 |
| [shared-hook-contract.md](./shared-hook-contract.md) | v1.2 | 2026-12-25 |

### Schemas

- **[schemas/](./schemas/)** — Shared machine-readable schemas (e.g., the constraint-envelope JSON Schema).

## Key Principles

1. **Vendor Neutral** — interoperability never advantages a single vendor.
2. **Upstream-Faithful** — Foundation profiles add requirements _on top of_ upstream protocols (MCP, A2A) without relaxing or re-specifying their wire formats.
3. **Conformance-Labelled** — every interoperability claim maps to a conformance label. For the MCP transport surface it is "MCP/A2A Compatible", as [`02-mcp-transports.md`](./02-mcp-transports.md) N5 scopes it.
4. **Governance-Composable** — protocol surfaces expose the hook contracts that PACT governance middleware composes with.

## Related Documentation

- **MCP Governance Middleware**: [`../pact/04-mcp-governance-enforcer.md`](../pact/04-mcp-governance-enforcer.md) — paired enforcement spec for PACT-constrained MCP tool invocation
- **EATP Trust Protocol**: [`../eatp/`](../eatp/)
