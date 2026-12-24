# Shared Hook Contract — PACT-04 and MCP-02

**Status**: Published; jointly owned by `pact/04-mcp-governance-enforcer.md` and `interoperability/02-mcp-transports.md`
**Version**: 1.0
**Date**: 2026-04-25
**License**: CC BY 4.0
**Editor**: Terrene Foundation Standards Working Group
**Maintained by**: Terrene Foundation

---

This contract lists the points at which a transport calls the governance middleware, and what both sides must hold to. PACT-04 specifies the middleware and MCP-02 specifies the transport.

**D7**, which invariant I2 refers to, is the suite's rule that enforcement fails closed when something it needs is unavailable. It is stated in PACT-04 §6, in MCP-02 N6 (§3.2) and, for the whole suite, in `eatp/00-suite-conformance.md` §2.7.

## Paired specifications

PACT-04 and MCP-02 are paired specifications. Neither simply depends on the other: if PACT-04 specifies a hook that the transport does not expose, MCP-02 MUST be updated to expose it. The two specifications co-evolve.

This contract is the canonical hook list. It is written once, and both specifications cite it. An amendment to either specification that changes a hook, an invariant or a responsibility listed here MUST update this contract, which then forces a paired re-draft. Any other amendment requires the other specification to be re-validated and re-pinned.

Either specification may amend this contract, but every amendment forces a paired re-draft of the other specification. Cross-reference review MUST verify that both specifications cite this contract at the same version.

## Hook table

| Hook point                     | When fired                                        | Middleware sees                                              | Transport responsibility              |
| ------------------------------ | ------------------------------------------------- | ------------------------------------------------------------ | ------------------------------------- |
| `pre-invocation`               | Tool call received, before dispatch to handler    | Caller identity, tool name, arguments, declared envelope ref | Block on middleware verdict           |
| `pre-response`                 | Handler completed, before response sent to client | Result payload, error if any, decision verdict if recorded   | Block on middleware verdict           |
| `pre-resource-read`            | Resource read request received                    | Resource URI, caller identity                                | Block on middleware verdict           |
| `pre-prompt-render`            | Prompt template render request received           | Prompt name, arguments, caller identity                      | Block on middleware verdict           |
| `stream-frame` (HTTP/SSE only) | Each SSE / Streamable HTTP frame, before emission | Frame payload (for outbound enforcement on streaming tools)  | Block on middleware verdict per frame |
| `post-decision`                | After middleware emits a verdict                  | Verdict, audit anchor handle (for chaining)                  | Pass-through; no block needed         |

## Invariants

- **I1 (synchronous)**: The transport blocks on the middleware verdict before forwarding. Asynchronous fire-and-forget is non-conforming.
- **I2 (fail-closed)**: If middleware does not return within the configured timeout, the transport MUST treat the invocation as HELD or BLOCKED per the server's hold-policy. Auto-approval on middleware timeout is non-conforming. Cross-references D7.
- **I3 (transport-uniform)**: The same hook signatures fire on stdio and on Streamable HTTP. Middleware code is unaware of which transport carried the call.
- **I4 (frame scope)**: `stream-frame` is HTTP/SSE-only. Stdio servers MAY emit it as a no-op for parity; MUST NOT pretend stdio carries streamed frames if it does not.

## Versioning

This contract is at **v1.0** as of 2026-04-25. Amendments bump the version; both PACT-04 and MCP-02 MUST cite the same version.

## License

This document is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). © Terrene Foundation.
