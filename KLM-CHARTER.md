# KLM Charter — v0

- **Status:** Charter, pre-v1.0. Foundation §22.1 commitment fulfilled by this repository's existence; the v1.0 full specification is a follow-up slice (see §5).
- **Owner:** Nage AI (steward); external contributors welcome via RFC.
- **Created:** 2026-05-14.
- **License:** Apache-2.0.

This charter scopes what KLM is, what it covers, and how its specification will evolve. It is **non-normative** — the canonical KLM v1.0 specification will replace it once written.

## 1. What KLM standardises

KLM (Knowledge Layer Model) is the **content shape** for epistemic-grade AI outputs. A KLM-conformant artefact carries five-and-a-bit dimensions of metadata that make its epistemic and sustainability claims auditable:

| Component | Brief | Cross-reference |
|---|---|---|
| **γ vector** — four bounded scores | `evidence_score`, `freshness_score`, `coherence_score`, `confidence`, each in `[0, 1]` | RILL Spec 03 §3 (locked in proto schema) |
| **EpiLabel** — categorical | One of six values; **reconciliation pending** (see §3) | RILL Spec 03 §3.1 |
| **Tensions** — optional | Inter-source disagreement records | RILL Spec 03 §3.2 |
| **Audit ID** — required | Stable identifier per output, format `aud_<year>_<month>_<hash>` | Foundation §22.1 |
| **Intent enum** — optional | One of six values (EXPLAIN, DECIDE, SYNTHESIZE, RECALL, CLASSIFY, EVALUATE) | RILL Spec 03 §4.2 |
| **ε vector** — KLM v1.1+ | Measured energy + carbon footprint | RFC-0003 (in `nageai-os`) |

The bulk of KLM is already locked at the wire level: the RILL `.proto` schemas (`proto/nage/rill/v0/frame.proto` in the `nageai-os` repo) freeze the field layout. KLM v1.0 spec turns those bytes into normative prose, validation rules, intent vocabulary, audit_id specification, and conformance criteria.

## 2. What KLM is NOT

To prevent scope creep — these are intentional non-goals:

- **Not a protocol.** RILL is the protocol. KLM rides inside `RILL.Frame.gamma`.
- **Not a runtime.** NUCLEUS (forthcoming production component) is the KLM runtime.
- **Not a storage system.** Production stores KLM data in pgvector-on-Postgres (per RFC-0004 in `nageai-os/rfcs/`).
- **Not a model.** KLM is the *output shape* of any model that wishes to be epistemic-grade; how the model produces those values is out of KLM scope.
- **Not a UI.** OUTCROP (forthcoming) visualises KLM data; the visualisation choices are not part of the spec.

## 3. EpiLabel reconciliation — **resolved by RFC-0005** (2026-05-14)

Two distinct six-value vocabularies for `EpiLabel` exist in the Nage corpus:

| Source | Six values |
|---|---|
| RILL Spec 03 §3.1 (locked) | `STABLE`, `PROBABLE`, `UNCERTAIN`, `CONTESTED`, `OUTDATED`, `SPECULATIVE` |
| Foundation `NAGE_ECOSYSTEM.md` §"4. 6 Epistemic Labels" | `empirical_high`, `empirical_medium`, `empirical_low`, `synthetic_high`, `synthetic_medium`, `expert_curated` |

These describe **different conceptual dimensions**, not synonymous lists. RFC-0005 (`nageai-os/rfcs/RFC-0005-epilabel-reconciliation.md`, Accepted 2026-05-14) resolves the relationship:

1. **RILL Spec 03 §3.1 is the canonical wire-level vocabulary** for `Gamma.epistemic_label` (state — current epistemic status of knowledge). No proto change.
2. **Foundation vocabulary is narrative-shorthand-only** (origin + grade — provenance + confidence band). It does not denote wire-level values. A v0.2 emitter sending `"empirical_high"` produces an invalid frame.
3. **A future provenance field, if needed, ships separately** — sketch `Gamma.origin_label` in a later RFC, not as competing values for `epistemic_label`.
4. **Translation table** for prose migration is in RFC-0005 §"Translation guidance for legacy prose".

KLM v1.0 spec inherits this resolution: documents only the six RILL values for `epistemic_label`; carries a short narrative-note subsection citing RFC-0005 + the translation table.

## 4. Reference implementations

KLM bindings exist as part of the RILL reference implementations:

- **TypeScript** (`@nage/rill` in `nageai-os/packages/core/`): `Gamma` type, `EPI_LABELS` const, `newGamma`, `validateGamma`, `Epsilon` (RFC-0003), `validateEpsilon`.
- **Python** (`nage-rill` in `nageai-os/packages/python-rill/`): `Gamma` dataclass, `validate_gamma`, `new_gamma`, `Epsilon`, `validate_epsilon`.

Standalone KLM reference implementations (separated from RILL's transport concerns) are a **post-v1.0 deliverable** — once the spec is written, language-specific libraries that consume + emit KLM-shaped data without the full RILL stack become useful (e.g. for systems that don't speak RILL but want to produce KLM-tagged JSON outputs).

## 5. Roadmap

| Stage | Deliverable | Where it lives |
|---|---|---|
| **Now** (this commit) | Charter + repo namespace claim | This repo |
| **RFC-0005** (next) | EpiLabel reconciliation | `nageai-os/rfcs/` |
| **KLM v1.0 spec** | Full normative text — γ fields, EpiLabel enum, tensions, audit_id format, intent vocabulary, ε integration, conformance levels | This repo (`spec/klm-v1.0.md`) |
| **KLM v1.0 conformance suite** | Validation harness consumable by any KLM emitter | This repo (`conformance/`) |
| **Standalone bindings** | TypeScript + Python libs that consume KLM JSON without RILL dependency | This repo (`packages/`) |

The KLM v1.0 spec writing is a substantial slice (~500-800 lines of normative text + examples). Per the `nageai-os/docs/ecosystem-roadmap.md` plan it sits in Faz A, but its quality demands a dedicated session with full Foundation + NUCLEUS + RILL cross-reference synthesis.

## 6. Open standard governance

KLM is intentionally open — Apache-2.0, public from day one. External implementers can:

- Read this charter + (once written) the v1.0 spec, and emit KLM-conformant outputs from any system.
- File issues against this repo for ambiguities.
- Propose RFCs against `nageai-os/rfcs/` for cross-component issues, or against this repo's `rfcs/` (when created) for KLM-only issues.

Nage AI stewards the spec for the v1.0 timeline; community co-stewardship is a v2.0 conversation.

## 7. Cross-reference summary

- **`NageAI/nageai-os`** — RILL spec + reference implementations + 13-component ecosystem stubs + cross-cutting RFCs. This is where the wire-level KLM truth lives until v1.0 spec is extracted.
- **RILL Spec 03 §3** — γ vector wire layout.
- **RILL Spec 03 §3a** — ε vector wire layout (RFC-0003).
- **RILL Spec 03 §3.1** — current EpiLabel enum (locked, awaiting RFC-0005 reconciliation).
- **RILL Spec 03 §4.2** — intent enum.
- **Foundation v1.0 §22.1** — original KLM commitment ("KLM açık standart").

— end of charter v0 —
