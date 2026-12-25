# Shared Schemas

Canonical JSON Schema definitions shared across CARE, EATP, and CO specifications. These schemas define the data interchange formats that enable interoperability between the three frameworks.

## Schemas

| Schema                                                             | Version | Purpose                                                                                                                   |
| ------------------------------------------------------------------ | ------- | ------------------------------------------------------------------------------------------------------------------------- |
| [constraint-envelope.schema.json](constraint-envelope.schema.json) | 1.1     | Five-dimensional constraint envelope used by EATP (Element 3), CARE (Trust Plane boundaries), and CO (Layer 3 guardrails) |
| [reasoning-trace.schema.json](reasoning-trace.schema.json)         | 1.0     | Structured rationale for trust decisions, attachable to Delegation Records and Audit Anchors (EATP Section 6)             |

## The Five Canonical Constraint Dimensions

All three frameworks share the same five constraint dimensions for governing agent behavior:

| Dimension         | Governs                | Examples                                                      |
| ----------------- | ---------------------- | ------------------------------------------------------------- |
| **Financial**     | Monetary boundaries    | Transaction limits, budget thresholds, approval above amount  |
| **Operational**   | Process boundaries     | Allowed/denied operations, scope, resource limits, escalation |
| **Temporal**      | Time boundaries        | Operating hours, deadlines, rate limits, cooldown periods     |
| **Data Access**   | Information boundaries | Classification levels, data sources, PII handling, residency  |
| **Communication** | Messaging boundaries   | Channels, external approval, disclaimers, recipients          |

## Usage Across Frameworks

### EATP

The constraint envelope is Element 3 of the Trust Lineage Chain. It wraps runtime constraints around specific operations, enabling dynamic trust adjustment. The `chain_ref` field links to the authorizing Genesis Record, Delegation Record or Capability Attestation.

### CARE

CARE's Trust Plane defines the boundaries within which the Execution Plane operates. The constraint envelope schema provides the formal representation of these boundaries in machine-enforceable form.

### CO

CO's Layer 3 (Guardrails) enforces organizational rules deterministically. The constraint envelope schema provides the canonical format for expressing what the guardrails enforce — translating organizational rules into structured, evaluable constraints.

## Extensibility

The schema supports domain-specific extensions via `additionalProperties` on the `dimensions` object. Domain applications may define additional constraint dimensions beyond the five canonical ones. The name of an extension starts with the publishing organization's domain in reverse order, to avoid collisions (e.g., `com.example.healthcare_records`). The rule is N7-S-03 in `pact/05-envelope-schema.md`.

The schema accepts names it does not define, so it does not find a misspelt limit. A tool that issues or compiles an envelope checks for one (N7-S-04).

## License

Published under CC BY 4.0 by the Terrene Foundation.
