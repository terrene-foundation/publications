# Enterprise Agent Trust Protocol (EATP) Specification

EATP provides a first-principles approach to establishing trust and governance for enterprise AI agents. Published under CC BY 4.0 by the Terrene Foundation.

## Position in Architecture

EATP is one of the four standards in the Terrene Foundation's governance architecture. CARE, EATP and CO are peers. PACT, the fourth, gives them organizational structure and joins them at runtime:

```
CARE (Philosophy: What is the human for?)
  |-- EATP (Trust Protocol: How do we trace human authority?)
  |-- CO (Methodology: How does the human structure AI's work?)
  |-- PACT (Organizational structure: Who may direct which agent, and within what limits?)
```

EATP defines the trust infrastructure — cryptographic trust chains, constraint envelopes, and audit anchors — that enables verifiable traceability for AI agent actions.

## Contents

0. [00-suite-conformance.md](./00-suite-conformance.md) - Suite rules: the seven suite-level invariants, citation pinning, the migration schedule and the conformance levels
1. [01-first-principles.md](./01-first-principles.md) - Three first principles of enterprise AI adoption
2. [02-trust-lineage-chain.md@v0.9](./02-trust-lineage-chain.md) - The five elements of Trust Lineage
3. [03-operations.md@v0.6](./03-operations.md) - ESTABLISH, DELEGATE, VERIFY, AUDIT operations
4. [04-integration.md](./04-integration.md) - Integration with MCP and A2A protocols
5. [05-standalone-sdk.md](./05-standalone-sdk.md) - The Python reference implementation: installation, CLI, enforcement, storage
6. [06-interoperability.md@v0.10](./06-interoperability.md) - Interoperability: JWT, W3C VC, DID, UCAN, SD-JWT, Biscuit, VerificationBundle
7. [07-conformance.md@v0.11](./07-conformance.md) - Conformance levels: EATP Compatible, EATP Conformant, EATP Complete
8. [08-algorithm-identifier.md](./08-algorithm-identifier.md) - Algorithm-identifier versioning in signed artifacts (`alg_id` field, canonical-form rule, parent's-algorithm rule, implicit-v1 sunset)
9. [09-tiered-audit-dispatcher.md](./09-tiered-audit-dispatcher.md) - TieredAuditDispatcher: tier model, dispatch contract, retention, global anchor inheritance
10. [10-shamir-recovery.md](./10-shamir-recovery.md) - Shamir 3-of-5 recovery ritual: generation, reconstruction, post-recovery posture (forced SUPERVISED + 7-day cooling-off)
11. [11-posture-store.md](./11-posture-store.md) - PostureStore and PostureEvidence: per-dimension posture state, evidence-based transitions, audit emission
12. [12-trust-vault-key-binding.md](./12-trust-vault-key-binding.md) - Trust Vault key-binding envelope: master-secret commitment, domain separation, stale-guard, cross-SDK byte parity
13. [13-origin-authentication.md](./13-origin-authentication.md) - Origin authentication (SAFR BH3): binds the originating instruction into the JCS signing pre-image so a swapped/grafted/stripped or fabricated origin is detectable at FULL verification

### Current versions

| Specification | Version | Date |
| --- | --- | --- |
| [00-suite-conformance.md](./00-suite-conformance.md) | v1.2 | 2026-12-24 |
| [02-trust-lineage-chain.md](./02-trust-lineage-chain.md) | v0.9 (Working Draft) | 2026-12-25 |
| [03-operations.md](./03-operations.md) | v0.6 (Working Draft) | 2026-12-24 |
| [06-interoperability.md](./06-interoperability.md) | v0.10 (Working Draft) | 2026-12-25 |
| [07-conformance.md](./07-conformance.md) | v0.11 (Working Draft) | 2026-12-25 |
| [08-algorithm-identifier.md](./08-algorithm-identifier.md) | v1.5 | 2026-12-25 |
| [09-tiered-audit-dispatcher.md](./09-tiered-audit-dispatcher.md) | v1.7 | 2026-12-25 |
| [10-shamir-recovery.md](./10-shamir-recovery.md) | v1.4 | 2026-12-23 |
| [11-posture-store.md](./11-posture-store.md) | v1.5 | 2026-12-25 |
| [12-trust-vault-key-binding.md](./12-trust-vault-key-binding.md) | v1.3 | 2026-12-24 |
| [13-origin-authentication.md](./13-origin-authentication.md) | v1.2 | 2026-12-25 |

`01`, `04` and `05` are informative and carry no version.

## Shared Schemas

Canonical JSON Schemas shared across CARE, EATP, and CO:

- [`../interoperability/schemas/constraint-envelope.schema.json`](../interoperability/schemas/constraint-envelope.schema.json) — Five-dimensional constraint envelope (EATP Element 3)
- [`../interoperability/schemas/reasoning-trace.schema.json`](../interoperability/schemas/reasoning-trace.schema.json) — Structured reasoning trace (EATP Section 6)

## Reference implementation

The Python reference implementation is the module `kailash.trust`, open source under Apache 2.0 and published by the Terrene Foundation:

```bash
pip install "kailash[trust]"
```

It includes a command, `eatp`, and an MCP server. [05-standalone-sdk.md](./05-standalone-sdk.md) describes both. The specifications define EATP; the implementation does not.

## Key Concepts

- **Trust as Primary Barrier**: Enterprise AI adoption is blocked by trust, not technology
- **PKI Analogy**: EATP does for agent trust what PKI did for web security
- **Trust Lineage Chain**: Cryptographically verifiable chain from governance to execution answering WHO, WHAT, WHEN, and optionally WHY
- **Five Trust Postures**: Graduated autonomy from Pseudo-Agent (human does everything) through Delegated (remote monitoring)
- **Verification Gradient**: Three levels (QUICK, STANDARD, FULL) trading off speed for thoroughness
- **Reasoning Traces** _(v2.2)_: Optional structured records of WHY trust decisions were made, with dual-binding cryptographic signing, five-level confidentiality classification (PUBLIC through TOP_SECRET), and SD-JWT selective disclosure
- **Graceful Degradation**: Human fallback when trust cannot be established
- **Composition Enabler**: EATP provides pre-engineered trust building blocks so users can compose trusted systems

## Related

- [EATP Core Thesis](https://github.com/terrene-foundation/publications/blob/main/EATP-Core-Thesis.md)
- [CARE Core Thesis](https://github.com/terrene-foundation/publications/blob/main/CARE-Core-Thesis.md)
- [CO Core Thesis](https://github.com/terrene-foundation/publications/blob/main/CO-Core-Thesis.md)
- [PACT specifications](../pact/README.md)
- [Interoperability specifications](../interoperability/README.md)
