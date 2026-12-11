# Project Map

This repository is organized as a compact public release for Representative Work 1.

## Entry Layer

- `README.md`
  Public-facing introduction and reading order.
- `PROJECT_MAP.md`
  Short navigation guide for external readers.
- `CHANGELOG.md`
  Version history for public releases.
- `CITATION.cff`
  Citation metadata for this release surface.

## Conceptual Architecture Layer

- `architecture/auditability_thesis.md`
  Minimum viable theory of what makes an AI system auditable in this project.
- `architecture/evidence_hierarchy.md`
  Practical distinctions between primary, supporting, indirect, asserted, and missing evidence.
- `architecture/assurance_boundaries.md`
  Bounded-assurance note for incomplete observability.

## Implementation Profile Layer

- `profiles/implementation_profiles.md`
  Defines Profile A and Profile B as observability conditions rather than maturity rankings.
- `profiles/profile_b_internal_assistant.md`
  Positions the worked example explicitly as a Profile B instantiation.

## Control-Matrix Architecture Layer

- `artifacts/control_matrix_architecture.md`
  Explains how the control matrix translates theory into review structures.
- `artifacts/v0_1_completion_criteria.md`
  Defines what counts as a disciplined v0.1 milestone.
- `artifacts/field_standardization_note.md`
  Records which control fields matter enough to stabilize repo-wide.
- `artifacts/v0_1_readiness_review.md`
  Hard-nosed review of readiness for a legitimate v0.1 release.
- `artifacts/v0_1_release_note.md`
  Claims, support, and limits for Representative Work 1.
- `artifacts/internal_genai_assistant_priority_controls.json`
  Current structured set of 24 priority controls with test criteria, failure responses and assurance limits.
- `docs/control_sources.md`
  Dated source register, legal applicability checks and references used by the matrix.

## Worked Example Layer

- `worked-example/README.md`
  Guide to the curated worked-example materials.
- `worked-example/internal-genai-assistant/README.md`
  Overview of the internal employee-facing assistant.
- `worked-example/internal-genai-assistant/profile_positioning.md`
  Why the example is a Profile B instance.
- `worked-example/internal-genai-assistant/control_to_evidence_traceability.csv`
  Control-to-evidence mapping for the worked example.
- `worked-example/internal-genai-assistant/evidence-pack/`
  Selected evidence artifacts supporting the worked example's claims.

## Release Context Layer

- `docs/representative_work_1_overview.md`
  Compact overview of the contribution and release boundary.
- `docs/curation_note.md`
  Why this repository is intentionally narrower than the source project.
- `docs/provenance.md`
  Provenance and adaptation note from the broader AI Auditability Architect project.
- `releases/v0.1.0.md`
  Public release summary for the first curated version.
- `releases/v0.2.0.md`
  Current release summary and adoption steps.

## Lightweight Structured Support

- `schemas/worked_example_control_entry.schema.json`
  Schema for the strengthened worked-example control entries.
- `schemas/system_inventory.schema.json`
  Schema for the structured system-inventory artifact used in the worked example.

## What Is Deliberately Not Here

This repository excludes most development-layer planning files, broad monorepo operating notes, method-paper scaffolding, and validation tooling. Those remain in the broader source project.
