# AI Audit Control Matrix 1.0 (v0.1)

日本語版: [README.ja.md](README.ja.md)

A bounded AI auditability architecture for low-observability environments.

This repository presents Representative Work 1 from the broader `AI Auditability Architect` project as a standalone public release. It is designed for readers who need a serious, inspectable account of how AI auditability can be structured when organizations do not start with rich telemetry, full control instrumentation, or mature AI governance infrastructure.

The core contribution is a bounded architecture that connects an auditability thesis, a control architecture, implementation profiles, and a worked example. The central question is not whether an organization can describe its AI system in general terms. The question is whether governance-relevant claims about that system can be examined through identifiable controls, reviewable evidence, test procedures, approval logic, monitoring, retest logic, and explicit assurance limits.

In practice, `low-observability` means conditions such as partial logging, limited direct evidence of user reliance, incomplete visibility into vendor-controlled model changes, and dependence on sampled review rather than exhaustive operational observation. This release is built for those conditions. It does not treat them as ideal, but it does treat them as common and governable.

What you will find here is a compact architecture with four linked layers:

1. an auditability thesis
2. a reference control architecture
3. bounded implementation profiles under different observability conditions
4. a real `Profile B` worked example for an internal employee-facing generative AI assistant

`Profile B` is the low-observability implementation mode in this release. It is valid, bounded, and useful. It is not presented as a deficient imitation of a richer package. Its role is to show how serious review structures can still exist when evidence is mixed, monitoring is sampled, and assurance ceilings must remain explicit.

This v0.1 release does not claim to be a complete AI audit standard, a full legal or regulatory crosswalk, a fully built higher-observability package, or a basis for strong assurance claims beyond what the evidence supports. It is a disciplined public release for readers who want a practical and method-aware starting point for AI auditability work in constrained real-world settings.

## Where To Start

1. [`docs/representative_work_1_overview.md`](docs/representative_work_1_overview.md)
2. [`architecture/auditability_thesis.md`](architecture/auditability_thesis.md)
3. [`profiles/implementation_profiles.md`](profiles/implementation_profiles.md)
4. [`artifacts/control_matrix_architecture.md`](artifacts/control_matrix_architecture.md)
5. [`releases/v0.1.0.md`](releases/v0.1.0.md)
6. [`worked-example/internal-genai-assistant/README.md`](worked-example/internal-genai-assistant/README.md)

## Who This Is For

- practitioners building AI governance in constrained operating environments
- internal audit, risk, control, and governance professionals evaluating AI systems that are important but not fully instrumented
- researchers interested in auditability as an evidence and assurance architecture problem
- collaborators assessing whether the profile-based design is a credible foundation for later expansion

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
- [`releases/zenodo_description_v0_1_0.md`](releases/zenodo_description_v0_1_0.md)

## Scope Discipline

This is a v0.1 release surface, not a complete AI audit standard. It is intentionally compact so that an external reader can understand the contribution, the evidence model, the implementation profile logic, and the worked example without wading through the broader development scaffolding.
