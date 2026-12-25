# Terrene Foundation specifications

The numbered specifications of the Terrene Foundation: the rules that an implementation of EATP, PACT or the MCP profile has to meet. They are published under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Anyone may implement them.

The [papers](../README.md) explain why each standard exists. These files say what has to be built.

| Suite | Start with | What it covers |
| --- | --- | --- |
| [EATP](eatp/README.md) | [Suite conformance](eatp/00-suite-conformance.md) | How an action by an AI agent is traced to the person who authorised it: records, signatures, audit, recovery |
| [PACT](pact/README.md) | [Accountability grammar](pact/01-accountability-grammar.md) | Who may authorise what in an organisation, within which limits, and who may see what |
| [Interoperability](interoperability/README.md) | [MCP alignment profile](interoperability/01-mcp-alignment-profile.md) | How the rules apply to tool calls made over the Model Context Protocol |

## Before you build

- **Read the status line of each file.** Some are published, some are working drafts, and some only inform.
- **These versions are new.** Many files changed in December 2026. The Foundation knows of no product that implements the December versions. Expect errors, and please report them.
- **Cite a version.** A reference such as `eatp/08-algorithm-identifier.md@v1.5` names one version of one file. Each file says what changed and what an existing deployment has to do.
- **Conformance is declared by the implementer** against the levels in [EATP conformance](eatp/07-conformance.md). The Foundation does not certify products.
- **Known gaps.** A possession proof (EATP-02 v0.9, KP-1 to KP-6) does not cover the content of the request it comes with. No text limits how many held actions one agent may have open, or says how a transport learns which skill made a call. A client that ignores the handle of a held call and calls again can cause a second action. On MCP 2026-07-28 each answer to a tool's question counts as a call of its own, which can make the hold rate of PACT-06 look lower than it is. A verification bundle carries one path of delegation.

## Comments and errors

[Open an issue](https://github.com/terrene-foundation/publications/issues) and name the file, the version and the clause. Report a weakness that could be exploited in a running system privately, to security@terrene.foundation.

These files are copies of the Foundation's working source, checked to be identical to it. Changes are made in the source, so a pull request against this folder cannot be merged directly.
