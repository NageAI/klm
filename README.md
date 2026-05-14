# KLM — Knowledge Layer Model

KLM (Knowledge Layer Model) is the **open standard for epistemic-grade AI output** developed within the Nage AI ecosystem. Every artefact produced by a KLM-conformant system carries a measurable epistemic vector (γ), categorical label (EpiLabel), audit identifier, and (in KLM v1.1+) a measured energy + carbon footprint (ε).

**Status:** Charter (this repo's `KLM-CHARTER.md`) is the scoping document. KLM v1.0 specification full text is a follow-up slice; see [`KLM-CHARTER.md`](./KLM-CHARTER.md) §5 "Roadmap" for the writing plan.

**License:** Apache-2.0. KLM is an open standard — anyone may implement it. External implementers are welcome to file issues + RFCs.

## What KLM is

- **A content shape**, not a protocol. KLM defines the field layout of γ, the EpiLabel enum, audit_id format, intent vocabulary, and ε integration. Protocols (e.g. RILL) carry KLM-shaped payloads.
- **Auditable by construction.** Every output gets a stable `audit_id`. Every score is in `[0, 1]`. Every label is in a closed enum.
- **Sustainability-aware (v1.1+).** Per the Nage foundation, "ölçülmüş enerji + karbon, tahmin değil." Measured, not estimated.

## What KLM is NOT

- **Not a protocol.** RILL (Resonance-Informed Layered Language) is the protocol. KLM rides on RILL's `Frame.gamma` field.
- **Not a runtime.** NUCLEUS is the production runtime that stores + serves KLM-shaped knowledge units.
- **Not a storage system.** KLM data persists in pgvector-on-Postgres (per RFC-0004 in the `nageai-os` ecosystem).

## See also

- [`KLM-CHARTER.md`](./KLM-CHARTER.md) — scope, components, EpiLabel reconciliation issue, v1.0 spec roadmap.
- RILL Spec 03 §3 (γ vector definition) — the canonical wire-format reference.
- RILL Spec 03 §3a + RFC-0003 (ε vector) — sustainability dimension.
- Foundation v1.0 §22.1 — the original KLM commitment.

## Repository layout

```
KLM/
├── README.md           # this file
├── KLM-CHARTER.md      # v0 charter; v1.0 spec follows
├── LICENSE             # Apache-2.0
└── (spec, reference impls, rfcs to follow)
```

## Stewardship

KLM is stewarded by Nage AI. Governance is intentionally light — the spec evolves through RFC pull requests against this repository, the same pattern as the RILL spec in `nageai-os`.

KLM v1.0 spec is the immediate priority. Until that lands, this charter is the scoping document anyone can cite when implementing or extending KLM-compatible systems.
