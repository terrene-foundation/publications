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

The schema supports domain-specific extensions via `additionalProperties` on the `dimensions` object. Domain applications may define additional constraint dimensions beyond the five canonical ones. Extension dimensions should be namespaced to avoid collisions (e.g., `healthcare_hipaa`, `finance_mas`).

## License

Published under CC BY 4.0 by the Terrene Foundation.
