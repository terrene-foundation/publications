# MCP Alignment Profile (Index)

**Status**: Published (profile parent index; the Profile itself is in Active Development — see §3)
**Version**: 1.1
**Date**: 2026-12-25
**Supersedes**: v1.0 (2026-06-15)
**License**: CC BY 4.0
**Editor**: Terrene Foundation Standards Working Group

---

> **Namespace note.** The `*-mcp-*` infix namespaces the Profile's sub-documents as a cohesive set within the interoperability directory: this index and its section specs (`02-mcp-transports.md`, `03-mcp-capability-mapping.md`, and the rest) carry the infix to mark them as members of one Profile, distinct from the directory's other interoperability standards. Cross-reference paths and the §3 sibling-section numbering are aligned to the published `02-mcp-transports.md` §1.1.

## Amendment summary (v1.1)

The pin of §5 moves from MCP revision 2025-06-18 to 2026-07-28, and §4 says that the label names the revisions served. **What an existing deployment must do**: state the revisions in its label, and read `02-mcp-transports.md` §3.1 for what holds on an older one.

## 1. Purpose

This is the **index** for the Foundation MCP Alignment Profile. It names the Profile's scope, enumerates its sections, and points to the section specifications where the normative content lives.

This index is a **thin profile parent**. It imposes **no new normative requirements** of its own. Every normative requirement of the Profile is stated in a section specification; this document only registers the Profile's structure and routes readers to the correct section. Where this index and a section specification appear to differ, the section specification governs.

## 2. Registration

The Profile is registered among the Foundation's standards categories ("Core Protocols → MCP Alignment Profile") with Status **Active Development**. Its purpose is to define how Terrene standards align with Anthropic's Model Context Protocol. That registration declares four sections:

1. MCP capability mapping
2. EATP trust overlay for MCP
3. Context portability via MCP
4. Governance integration

The transport surface — the first normative section to be filed — is realized in addition to the four registered sections and provides the substrate the capability mapping (section 1) builds on.

## 3. Section Map and Realization Status

Each registered section maps to a section specification. Current realization status:

| #   | Registered Section          | Section Spec                                              | Status                                      |
| --- | --------------------------- | --------------------------------------------------------- | ------------------------------------------- |
| —   | MCP Transport Surface       | [`02-mcp-transports.md`](./02-mcp-transports.md) (MCP-02) | **FILED** — Published |
| 1   | MCP capability mapping      | `03-mcp-capability-mapping.md`                            | Pending (future)                            |
| 2   | EATP trust overlay for MCP  | `04-mcp-trust-overlay.md`                                 | Pending (future)                            |
| 3   | Context portability via MCP | `05-mcp-context-portability.md`                           | Pending (future)                            |
| 4   | Governance integration      | (to be assigned)                                          | Pending (future)                            |

Section-spec numbers (`03-`/`04-`/`05-`) follow the future-sibling layout declared in the published [`02-mcp-transports.md`](./02-mcp-transports.md) §1.1. Where this index and a section specification differ on numbering, the section specification governs (§1). Governance integration is left unnumbered here because the published layout does not yet assign it.

### 3.1 Filed: Transport Surface

[`02-mcp-transports.md`](./02-mcp-transports.md) ("MCP-02: MCP Transport Surface", Published) is the first normative section of the Profile, scoped strictly to transports. It is the only Profile section currently in force. The remaining sections are declared here for structure and will be drafted in their own specifications.

## 4. Conformance label

Conformance to the Profile is declared under the **"MCP/A2A Compatible"** conformance label. Its subject is protocol bridge compliance. The implementer declares this label; the Foundation does not certify servers.

The transport surface section carries a disclosure obligation tied to that label: [`02-mcp-transports.md`](./02-mcp-transports.md) **N5** (§3.2; scope summary at §1 item 5) requires a server that claims the label to disclose which transport floors it meets and which MCP revisions it serves. This index does not restate or extend that rule — it lives in the transport section and is cited here only for navigation.

## 5. Upstream Version Pin

The Profile takes the Model Context Protocol at this dated revision as its base:

> `modelcontextprotocol.io/specification/2026-07-28`

A server may serve older revisions. [`02-mcp-transports.md`](./02-mcp-transports.md) §3.1 says what then differs.

Section specifications cite the same pin. Movement of the upstream revision does not silently re-scope this Profile; a change of pin is a Profile-level decision recorded through the standards process.

## 6. How to Use This Index

- To implement transports, go to [`02-mcp-transports.md`](./02-mcp-transports.md).
- To check the conformance label and the transport-floor disclosure rule, see §4 and `02-mcp-transports.md` N5 (§3.2).
- To confirm the Profile's registered scope, see §2.
- For the upstream baseline, use the pin in §5.
- For the directory's view of where this index and its siblings sit, see the interoperability [`README.md`](./README.md), which lists this parent index and cites `02-mcp-transports.md` §1.1 for the section layout.

## 7. License

This document is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). © Terrene Foundation.
