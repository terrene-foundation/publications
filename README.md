# Terrene Foundation White Paper Series

Open publications from the [Terrene Foundation](https://terrene.foundation) — a Singapore Company Limited by Guarantee that publishes open standards for enterprise AI governance.

## Papers

| Paper                        | Version | PDF                                        | Source                                         |
| ---------------------------- | ------- | ------------------------------------------ | ---------------------------------------------- |
| CARE: A Core Thesis          | v2.2.2  | [PDF](CARE-Core-Thesis.pdf)                | [Markdown](CARE-Core-Thesis.md)                |
| EATP: A Core Thesis          | v2.3.2  | [PDF](EATP-Core-Thesis.pdf)                | [Markdown](EATP-Core-Thesis.md)                |
| CO: A Core Thesis            | v1.2.1  | [PDF](CO-Core-Thesis.pdf)                  | [Markdown](CO-Core-Thesis.md)                  |
| COC: A Core Thesis           | v1.1    | [PDF](COC-Core-Thesis.pdf)                 | [Markdown](COC-Core-Thesis.md)                 |
| The Constrained Organization | v1.1.1  | [PDF](Constrained-Organization-Thesis.pdf) | [Markdown](Constrained-Organization-Thesis.md) |
| PACT: A Core Thesis          | v1.0.2  | [PDF](PACT-Core-Thesis.pdf)                | [Markdown](PACT-Core-Thesis.md)                |
| The Expert Corpus            | v1.2    | [PDF](Expert-Corpus.pdf)                   | [Markdown](Expert-Corpus.md)                   |

**CARE** — Collaborative Autonomous Reflective Enterprise. Governance philosophy for enterprise AI. Dual Plane Model, Mirror Thesis, Human-on-the-Loop, Constrained Organization.

**EATP** — Enterprise Agent Trust Protocol. Cryptographic trust lineage from organizational authority to individual AI agent actions. Five elements, five constraint dimensions, five trust postures.

**CO** — Cognitive Orchestration. Domain-agnostic methodology for making institutional knowledge machine-readable. Seven principles, five-layer architecture, three failure modes.

**COC** — CO applied to software development. Reference implementation demonstrating the five-layer architecture.

**The Constrained Organization** — An organizational model for enterprise AI governance integrating CARE + EATP + CO. Case study of the Terrene Foundation.

**PACT** — Principled Architecture for Constrained Trust. Organizational grammar for accountability at institutional scale. D/T/R addressing, operating envelope delegation, knowledge clearance, verification gradient. Ratified Terrene Foundation standard (v1.0, promoted 2026-06-21; promotion record in Section 16).

**The Expert Corpus** — *From Decision to Control*. The Foundation's own body of expert principles on machine-enforceable governance: twenty-eight statements of what must be true of the layer beneath a board's decision, each carrying the test that a specification can fail. It sits one level above the ratified standards, which are written from it rather than described by it. In force as a Foundation anchor since 27 August 2026.

## Specifications

The numbered EATP, PACT and interoperability specifications, which say what an implementation has to do, are in [`specifications/`](specifications/README.md).

## Drafts for comment

These are working drafts. They are not Foundation standards and must not be cited as standards. They carry no citation key.

- **CARE Human Competency**, Working Draft 0.1 (23 December 2026): [PDF](drafts/CARE-Human-Competency-Draft.pdf) · [Markdown](drafts/CARE-Human-Competency-Draft.md). How an organisation could assess whether people are ready to oversee AI systems. It has not been tested. To comment, [open an issue](https://github.com/terrene-foundation/publications/issues).

## The Four Ratified Standards

The Foundation's four ratified standards form an integrated set, with PACT providing organizational structure:

- **CARE** (philosophy) — _what_ governance means
- **EATP** (protocol) — _how_ trust is verified
- **CO** (methodology) — _how_ institutional knowledge is structured
- **PACT** (architecture) — _how_ organizations structure accountability (ratified standard, v1.0)

## Licensing

All papers are published under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may share, adapt, and build upon this work for any purpose, including commercially, with attribution.

## Author

Dr. Jack Hong, Singapore Management University

## Citation

When citing these papers, please use the following format:

```
Hong, J. (2026). "[Paper Title]." White Paper Series, Version [X.Y]. Terrene Foundation.
https://github.com/terrene-foundation/publications
```

### Citation keys (canonical)

Because every thesis shares the same author and year, a per-thesis alphabetical suffix disambiguates short-form citations. These keys are **canonical and stable** — once assigned, a suffix never changes (it is an identifier, not a sort order). Any Foundation specification citing a thesis MUST use the suffix below.

| Key           | Thesis                                                | Source                                                                   |
| ------------- | ----------------------------------------------------- | ------------------------------------------------------------------------ |
| `Hong, 2026`  | Constraint Theater: Governance Without Wealth Effects | _foundational paper_                                                     |
| `Hong, 2026a` | CARE: A Core Thesis                                   | [CARE-Core-Thesis.md](CARE-Core-Thesis.md)                               |
| `Hong, 2026b` | EATP: A Core Thesis                                   | [EATP-Core-Thesis.md](EATP-Core-Thesis.md)                               |
| `Hong, 2026c` | CO: A Core Thesis                                     | [CO-Core-Thesis.md](CO-Core-Thesis.md)                                   |
| `Hong, 2026d` | COC: A Core Thesis                                    | [COC-Core-Thesis.md](COC-Core-Thesis.md)                                 |
| `Hong, 2026e` | The Constrained Organization                          | [Constrained-Organization-Thesis.md](Constrained-Organization-Thesis.md) |
| `Hong, 2026f` | PACT: A Core Thesis                                   | [PACT-Core-Thesis.md](PACT-Core-Thesis.md)                               |
| `Hong, 2026g` | The Expert Corpus: From Decision to Control           | [Expert-Corpus.md](Expert-Corpus.md)                                     |

New theses take the next free letter (`h`, `i`, …), allocated at publication. The normative authority for this table — including the order rule, stability guarantee, and allocation policy — is the Foundation's citation register (`CITATION-AUTHORITY.md`), which is not public. To ask about an entry, open an issue in this repository.

## Related Repositories

- [kailash-py](https://github.com/terrene-foundation/kailash-py) — Kailash Python SDK (Apache 2.0)
- [care](https://github.com/terrene-foundation/care) — CARE Platform (Apache 2.0)

## Contact

- Website: [terrene.foundation](https://terrene.foundation)
- GitHub: [github.com/terrene-foundation](https://github.com/terrene-foundation)
