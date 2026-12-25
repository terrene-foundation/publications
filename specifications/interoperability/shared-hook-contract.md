# Shared Hook Contract — PACT-04 and MCP-02

**Status**: Published; jointly owned by `pact/04-mcp-governance-enforcer.md` and `interoperability/02-mcp-transports.md`
**Version**: 1.1
**Date**: 2026-12-25
**Supersedes**: v1.0 (2026-04-25)
**License**: CC BY 4.0
**Editor**: Terrene Foundation Standards Working Group
**Maintained by**: Terrene Foundation

---

## Amendment summary (v1.1)

| Change | Gap in v1.0 | Resolution in v1.1 |
| --- | --- | --- |
| **P1** (payloads) | I3 promises the same signatures on every transport, and no signature was given. | *Payloads* gives the members and types of each hook, and says what is not fixed. |

**What an existing deployment must do.** Pass the named members with the names and types given here, `null` for a caller, role
address or posture that is unresolved, and `{}` for absent arguments. The hooks, the
invariants and the responsibilities are unchanged.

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

## Payloads

A transport MUST pass each member marked *yes*, under the name and with the type given. The types are those of JSON. A
row in *italics* is information that the hook shows and for which no name, or no type, is fixed yet. A transport and a
middleware agree on such a row between them. A member is not added to a payload under a name that this contract uses for
something else.

`agent_context` is an object. It appears in several hooks and has these members:

| Member | Type | Required | Content |
| --- | --- | --- | --- |
| `agent_id` | string | yes | The caller. MCP-02 N4 calls it `caller_identity` |
| `task_id` | string | no | The task, where there is one |
| *role address* | string | yes | The caller's positional address |
| *per-dimension posture* | *not fixed* | yes | The posture in force in each of the five dimensions |
| `transport_metadata` | object | yes | The transport tag (`stdio`, `streamable-http` or `sse`) and the session, request or channel identifier. The names of its members are not fixed. For audit only: it MUST NOT affect a verdict (PACT-04 §4.2) |

Where the caller, its role address or its posture is unresolved, the transport passes that member as `null`, whatever its
type above. The middleware then refuses the call and records it (PACT-04 N4-2).

**`pre-invocation`** (PACT-04 §3.1):

| Member | Type | Required | Content |
| --- | --- | --- | --- |
| `tool_name` | string | yes | The MCP tool method |
| `tool_arguments` | object | yes | The tool's inputs. `{}` where the call has none |
| `agent_context` | object | yes | As above |
| `transport_metadata` | object | yes | The same object as in `agent_context` |
| *declared envelope reference* | *not fixed* | *not fixed* | PACT-04 N4-1 finds the envelope from `agent_id` and `task_id`, not from this reference |

**`pre-resource-read`** and **`pre-prompt-render`** (PACT-04 §4.1):

| Hook | Member | Type | Required | Content |
| --- | --- | --- | --- | --- |
| both | `agent_context` | object | yes | As above |
| `pre-resource-read` | *resource URI* | string | yes | The resource to be read |
| `pre-prompt-render` | *prompt name* | string | yes | The prompt to be rendered |
| `pre-prompt-render` | *prompt arguments* | object | yes | Its arguments. `{}` where there are none |

**`stream-frame`** (PACT-04 §4.1 and §6.3.1):

| Member | Type | Required | Content |
| --- | --- | --- | --- |
| *frame payload* | *not fixed* | yes | The frame about to be sent |
| *parent call* | *not fixed* | yes | What identifies the call the frame belongs to. The anchor of the frame carries the hash of that call's verdict anchor |

**`pre-response`** (PACT-04 N4-11):

| Member | Type | Required | Content |
| --- | --- | --- | --- |
| *result* | any JSON value | one of the two | The result of the tool |
| *error* | *not fixed* | one of the two | The error, where the handler failed |
| *decision* | object, a `Decision` | where one was recorded | The verdict on the call |

**`post-decision`** carries a `Decision`. A `Decision` is also what the middleware returns from `pre-invocation`,
`pre-resource-read`, `pre-prompt-render` and `stream-frame`:

| Member | Type | Required | Content |
| --- | --- | --- | --- |
| `zone` | string | yes | `AutoApproved`, `Flagged`, `Held` or `Blocked` |
| `reason` | string | yes | The reason code |
| `audit_anchor_id` | string | yes | The handle of the verdict anchor. Where the anchor could not be stored, the handle under which the middleware tried to store it |
| `pending_action_handle` | *not fixed* | where `zone` is `Held` | The handle through which a person decides the held action |

**Also not fixed**: how `pre-response` is matched to the call it answers, and what the middleware returns from it; which
member tells the middleware the skill that made a call; and how a transport learns that a `Held` or `Blocked` decision
was given in Shadow mode, where the call is forwarded (PACT-04 §3.3).

## Invariants

- **I1 (synchronous)**: The transport blocks on the middleware verdict before forwarding. Asynchronous fire-and-forget is non-conforming.
- **I2 (fail-closed)**: If middleware does not return within the configured timeout, the transport MUST treat the invocation as HELD or BLOCKED per the server's hold-policy. Auto-approval on middleware timeout is non-conforming. Cross-references D7.
- **I3 (transport-uniform)**: The same hook signatures fire on stdio and on Streamable HTTP. Middleware code is unaware of which transport carried the call.
- **I4 (frame scope)**: `stream-frame` is HTTP/SSE-only. Stdio servers MAY emit it as a no-op for parity; MUST NOT pretend stdio carries streamed frames if it does not.

## Versioning

This contract is at **v1.1** as of 2026-12-25. Amendments bump the version; both PACT-04 and MCP-02 MUST cite the same version.

## License

This document is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). © Terrene Foundation.
