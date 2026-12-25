# Shared Hook Contract — PACT-04 and MCP-02

**Status**: Published; jointly owned by `pact/04-mcp-governance-enforcer.md` and `interoperability/02-mcp-transports.md`
**Version**: 1.2
**Date**: 2026-12-25
**Supersedes**: v1.1 (2026-12-25), v1.0 (2026-04-25)
**License**: CC BY 4.0
**Editor**: Terrene Foundation Standards Working Group
**Maintained by**: Terrene Foundation

---

## Amendment summary (v1.2)

MCP is read at revision 2026-07-28. MCP-02 §3.1 says what differs on older revisions.

| Change | Gap in v1.1 | Resolution in v1.2 |
| --- | --- | --- |
| **P2** (messages before a result) | I4 limited `stream-frame` to HTTP. MCP sends the same progress and log messages over stdio, where nothing checked them, against I3. | It fires for each such message on every transport. A frame is one JSON-RPC message. |
| **P3** (the client's answers) | A server can ask the client for input during a call. No hook saw the answers. | `pre-invocation`, `pre-resource-read` and `pre-prompt-render` receive them as `input_responses`. |
| **P4** (subscriptions) | A notice that a resource has changed came from no call that a verdict covers. | `pre-resource-read` fires for each resource named in a subscription, and its verdict covers the notices. |
| **P5** (sessions) | `transport_metadata` named a session, which revision 2026-07-28 does not have. | It names the `id` of the request. |
| **P6** (members without a name or type) | Some members had no fixed name or type, so a transport and a middleware from different sources could not work together. | Each now has both. The declared envelope reference is withdrawn, because nothing reads it. |
| **P7** (what `pre-response` returns) | Nothing said what the middleware returns, or to which call a result belongs. | It returns `release`. `decision` names the call. |
| **P8** (the end of a hold) | The transport could not say that a hold must end, and was not told that a person had approved. | Three calls, under *The end of a hold*. |

**What an existing deployment must do.** Fire `stream-frame` over stdio as over HTTP, and evaluate it. Pass the client's answers to the hook before the handler sees them. Fire `pre-resource-read` for a subscription to a resource. Use the names and types of *Payloads*, where a transport and a middleware agreed on others between them.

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

| Hook point | When fired | Middleware sees | Transport responsibility |
| --- | --- | --- | --- |
| `pre-invocation` | Tool call received, before dispatch to handler. Also when the client's answers to questions about the call arrive | Caller identity, tool name, arguments, the client's answers | Block on middleware verdict |
| `pre-response` | The handler has returned a result, an error or a question to the client, before any of it is sent. For a held call or a task, each time the result is given | Result payload, error if any, decision verdict | Block on middleware verdict |
| `pre-resource-read` | Resource read request received. Also for each resource that a subscription names, before the subscription is confirmed | Resource URI, caller identity | Block on middleware verdict. A subscription leaves out a resource whose verdict is `Held` or `Blocked`, and such a hold ends as `withdrawn` |
| `pre-prompt-render` | Prompt template render request received | Prompt name, arguments, caller identity | Block on middleware verdict |
| `stream-frame` | Each message that the server sends for a request before its result, and each notice about a subscribed resource, before it is sent | Frame payload | Block on middleware verdict per frame |
| `post-decision` | After middleware emits a verdict | Verdict, audit anchor handle (for chaining) | Pass-through; no block needed |

**What no hook covers.** Requests that list tools, resources, resource templates or prompts, `completion/complete` and `server/discover` fire no hook, and neither do their answers. They can show names and values of things that the caller may not use. The server has to limit them itself.

## Payloads

A transport MUST pass each member marked *yes*, under the name and with the type given. The types are those of JSON. A
member is not added to a payload under a name that this contract uses for something else.

`agent_context` is an object. It appears in several hooks and has these members:

| Member | Type | Required | Content |
| --- | --- | --- | --- |
| `agent_id` | string | yes | The caller. MCP-02 N4 calls it `caller_identity` |
| `task_id` | string | no | The task, where there is one |
| `role_address`, `role_stable_id` | string | yes | The positional address and the stable identifier of the caller's role, resolved together (PACT-04 N4-30) |
| `posture_at_call_time` | object | yes | The posture in force: exactly the members `financial`, `operational`, `temporal`, `data_access` and `communication`, each a string as in PACT-04 §6.3 |
| `skill_id` | string or `null` | yes | The skill that made the call. `null` where none did (PACT-04 §3.4). A transport that cannot tell whether a skill made the call MUST say so in its documentation, and MUST NOT serve skills |
| `transport_metadata` | object | yes | `transport`, a string: `stdio`, `streamable-http` or `sse`. `request_id`, the JSON-RPC `id` of the request, a string or an integer. `session_id`, a string, only on an older MCP revision that has a session. For audit only: it MUST NOT affect a verdict (PACT-04 §4.2) |

Where the caller or its role is unresolved, the transport passes `agent_id`, or both role members, as `null`, whatever the
type above. A posture that is unresolved is `null` inside `posture_at_call_time`. The middleware then refuses the call and
records it (PACT-04 N4-2).

**`pre-invocation`** (PACT-04 §3.1):

| Member | Type | Required | Content |
| --- | --- | --- | --- |
| `tool_name` | string | yes | The name of the tool: `params.name` in the body of the request, never a header |
| `tool_arguments` | object | yes | The tool's inputs: `params.arguments`. `{}` where the call has none |
| `input_responses` | array of objects | where the client has given answers | What the client answered during this call. One MCP `inputResponses` object for each round, in order (MCP-02 N8) |
| `agent_context` | object | yes | As above |
| `transport_metadata` | object | yes | The same object as in `agent_context` |

**`pre-resource-read`** and **`pre-prompt-render`** (PACT-04 §4.1):

| Hook | Member | Type | Required | Content |
| --- | --- | --- | --- | --- |
| both | `agent_context` | object | yes | As above |
| both | `input_responses` | array of objects | where the client has given answers | As for `pre-invocation` |
| `pre-resource-read` | `resource_uri` | string | yes | The resource to be read, `params.uri` |
| `pre-prompt-render` | `prompt_name` | string | yes | The prompt to be rendered, `params.name` |
| `pre-prompt-render` | `prompt_arguments` | object | yes | Its arguments, `params.arguments`. `{}` where there are none |

**`stream-frame`** (PACT-04 §4.1 and §6.3.1):

| Member | Type | Required | Content |
| --- | --- | --- | --- |
| `frame` | object | yes | The JSON-RPC message about to be sent |
| `parent_audit_anchor_id` | string | yes | The `audit_anchor_id` of the verdict on the call that the message belongs to. For a notice about a subscribed resource it is that of the verdict on the resource, or on the subscribed resource that it belongs to. The middleware finds the anchor by it, and writes its hash as `parent_verdict_anchor_hash` |

**`pre-response`** (PACT-04 N4-11):

| Member | Type | Required | Content |
| --- | --- | --- | --- |
| `result` | any JSON value | one of the two | The result of the tool, or the interim result in which it asks the client for input |
| `error` | object | one of the two | The JSON-RPC `error` object that the transport is about to send, where the handler failed |
| `decision` | object, a `Decision` | yes | The verdict on the call, and the latest where there are several. Its `audit_anchor_id` says to which call the result belongs |
| `agent_context` | object | yes | As above, with the posture in force when this hook fires |

The middleware returns an object with one member, `release`, a boolean. It is not a `Decision`, and no verdict anchor follows.
`release` is `false` where the middleware could not store the result record, where PACT-04 N4-14 says so of a result that is
given later, and in any further case that the deployment sets. No answer in time (I2) counts as `false`. The transport then
does not send the result, and answers as MCP-02 N8 says.

**`post-decision`** carries a `Decision`. A `Decision` is also what the middleware returns from `pre-invocation`,
`pre-resource-read`, `pre-prompt-render` and `stream-frame`:

| Member | Type | Required | Content |
| --- | --- | --- | --- |
| `zone` | string | yes | `AutoApproved`, `Flagged`, `Held` or `Blocked` |
| `reason` | string | yes | The reason code |
| `audit_anchor_id` | string | yes | The handle of the verdict anchor. Where the anchor could not be stored, the handle under which the middleware tried to store it |
| `mode` | string | yes | `Strict` or `Shadow` (PACT-04 §3.3). In `Shadow` the transport forwards the call, message, resource or prompt whatever the zone |
| `pending_action_handle` | string | where `zone` is `Held` and `mode` is `Strict` | The handle through which a person decides the held action |

**Not fixed**: how a transport learns `skill_id`. A name in a request is a claim that nobody has verified, so a transport MUST NOT
take it from there.

## The end of a hold

Three calls pass between the transport and the middleware. They are no hooks. Each carries `pending_action_handle`, a string.

| Call | From | When | Answer |
| --- | --- | --- | --- |
| `withdraw_hold` | The transport | The hold has to end (MCP-02 N6 and N8) | `resolution`: how the hold has ended, a value of PACT-04 N4-13a. The middleware ends an open hold as `withdrawn`. It does not change one that has ended |
| `check_hold` | The middleware | A person has approved or confirmed the action, every check of PACT-04 has passed, and nothing is recorded yet | `state`: `ready`, `withdrawn` or `unknown`. The transport makes the check of MCP-02 N8. Over stdio it answers `ready`, unless the call has been cancelled |
| `hold_ended` | The middleware | A resolution is recorded. It carries `resolution` | None but a receipt. The middleware repeats the call until it has one, also after a restart |

On `ready` the middleware records the approval, if the deadlines of PACT-04 N4-38 still allow it. On `withdrawn` it records that
resolution instead. On `unknown`, or without an answer in time, it records none. The hold stays open, its deadlines do not
change, and the person has to approve again.

Only after `hold_ended` with `approved` does the transport run the tool, and only once, however often the call comes and also after
a restart. It stores durably that the hold has ended before it gives the receipt, and that the tool is starting before it starts it.
After a restart it runs a tool that had not started. It does not run again one that may have started: without a result, the result
record has `tool_error`. It does not run the tool where the call has been cancelled since (MCP-02 N6). Over HTTP it makes the check of
MCP-02 N8 again when `hold_ended` arrives. Where that check fails, the tool does not run. Where it cannot be made, the transport gives
no receipt yet, and the call comes again. For a handle that it does not know, it gives the receipt and runs nothing. None of the three calls approves anything: `ready` is an answer to the
approval of a person, and no approval follows from it alone.

## Invariants

- **I1 (synchronous)**: The transport blocks on the middleware verdict before forwarding. Asynchronous fire-and-forget is non-conforming.
- **I2 (fail-closed)**: If middleware does not return within the configured timeout, the transport MUST treat the invocation as HELD or BLOCKED per the server's hold-policy. Auto-approval on middleware timeout is non-conforming. Cross-references D7.
- **I3 (transport-uniform)**: The same hook signatures fire on stdio and on Streamable HTTP. Middleware code is unaware of which transport carried the call.
- **I4 (frame scope)**: A frame is one JSON-RPC message, a notification or, on an older MCP revision, a request from the server. `stream-frame` fires for it on every transport. The final result goes to `pre-response` and is no frame. Neither are a comment line or an empty event of an SSE stream, the confirmation of a subscription, and a notice that a list has changed, because they carry no content. A server that sends no frame fires none.

## Versioning

This contract is at **v1.2** as of 2026-12-25. Amendments bump the version; both PACT-04 and MCP-02 MUST cite the same version.

## License

This document is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). © Terrene Foundation.
