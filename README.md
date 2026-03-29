# AI Audit Control Matrix 1.0 (v0.1)

A bounded AI auditability architecture for low-observability environments.

This repository is the public-facing release surface for Representative Work 1 from the broader `AI Auditability Architect` project. It is intentionally narrower than the development repository. Its purpose is to make the control-matrix contribution legible, reviewable, and citable without requiring an external reader to navigate the full monorepo.

## What This Repository Is

`AI Audit Control Matrix 1.0 (v0.1)` is a disciplined architecture for reviewing AI systems through:

- governance-relevant assertions
- controls
- evidence
- test procedures
- approval and reapproval logic
- monitoring
- targeted retesting after material change
- residual risk and explicit assurance boundaries

The repository is strongest in the setting that is often underspecified in AI governance work: ordinary business environments where observability is incomplete, telemetry is limited, and third-party dependencies are only partially transparent.

## Why Low-Observability Environments Matter

Many real AI systems are not operated under ideal audit conditions. They may rely on:

- partial logging rather than rich event telemetry
- sampled review rather than exhaustive behavioral observation
- vendor release notes rather than full technical transparency
- socio-technical controls, approval discipline, and documented boundaries rather than direct measurement of every relevant property

That does not make auditability impossible. It changes what can be claimed. This release is built around that premise.

## What This Release Contributes

This v0.1 release provides four connected layers:

1. a compact auditability thesis
2. a reference control-matrix architecture
3. bounded implementation profiles under different observability conditions
4. one concrete `Profile B` worked example for an internal employee-facing generative AI assistant

The worked example is not the whole framework. It is the first bounded implementation instance used to show what a serious low-observability package can look like in practice.

## What Profile B Means

`Profile B` is the low-observability / startup-constrained implementation mode. It is not a failed version of a richer package. It is a valid bounded profile with a lower assurance ceiling and a different evidence mix.

In this release, Profile B relies more heavily on:

- explicit use boundaries
- structured inventory and approval records
- targeted testing and retesting
- sampled monitoring over time
- retrieval source ownership
- change review and reapproval logic
- explicit non-claims about what remains only partially observable

## What v0.1 Claims

This release claims that a bounded AI auditability architecture can be made reviewable even when telemetry and observability are limited, provided that:

- claims are converted into explicit controls
- evidence expectations and test procedures are visible
- approval and retest logic are not collapsed into generic documentation
- repeated monitoring exists
- and assurance limits remain explicit

## What v0.1 Does Not Claim

This release does not claim:

- a finished general theory of AI audit
- a complete legal or standards crosswalk
- exhaustive assurance over AI behavior under incomplete observability
- a full higher-observability implementation package
- that `Profile B` supports `Profile A`-level claims

## Where To Start Reading

1. [`docs/representative_work_1_overview.md`](docs/representative_work_1_overview.md)
2. [`architecture/auditability_thesis.md`](architecture/auditability_thesis.md)
3. [`architecture/evidence_hierarchy.md`](architecture/evidence_hierarchy.md)
4. [`architecture/assurance_boundaries.md`](architecture/assurance_boundaries.md)
5. [`profiles/implementation_profiles.md`](profiles/implementation_profiles.md)
6. [`artifacts/control_matrix_architecture.md`](artifacts/control_matrix_architecture.md)
7. [`artifacts/v0_1_release_note.md`](artifacts/v0_1_release_note.md)
8. [`worked-example/internal-genai-assistant/README.md`](worked-example/internal-genai-assistant/README.md)

## Repository Layout

- [`architecture/`](architecture/): thesis and conceptual architecture
- [`profiles/`](profiles/): implementation profile model and worked-example positioning
- [`artifacts/`](artifacts/): Representative Work 1 control-matrix architecture artifacts and structured control files
- [`worked-example/`](worked-example/): curated `Profile B` example and selected evidence-pack materials
- [`docs/`](docs/): overview, curation, and provenance notes
- [`schemas/`](schemas/): lightweight schemas for selected structured artifacts
- [`releases/`](releases/): public release summaries

## Relationship To The Broader Project

The broader `AI Auditability Architect` repository remains the development environment for cross-output research, evidence-pack design, and method-paper work. This repository is a curated extraction focused only on Representative Work 1.

See [`docs/curation_note.md`](docs/curation_note.md) and [`docs/provenance.md`](docs/provenance.md) for the relationship between the two repositories.

## Citation And Release Metadata

This repository includes:

- [`CITATION.cff`](CITATION.cff)
- [`.zenodo.json`](.zenodo.json)
- [`CHANGELOG.md`](CHANGELOG.md)
- [`releases/v0.1.0.md`](releases/v0.1.0.md)

## Scope Discipline

This is a v0.1 release surface, not a complete AI audit standard. It is intentionally compact so that an external reader can understand the contribution, the evidence model, the implementation profile logic, and the worked example without wading through the broader development scaffolding.
