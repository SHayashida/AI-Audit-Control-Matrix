# Internal Generative AI Assistant

This worked example instantiates the release around a realistic hypothetical system: a company-internal generative AI assistant used by employees across multiple functions.

It should be read as a `Profile B: Low-Observability / Startup-Constrained` implementation, not as the whole framework.

## Using the v0.2 matrix with this example

The [v0.2.0 controls](../../artifacts/internal_genai_assistant_priority_controls.json) define the current review procedures. The [traceability table](control_to_evidence_traceability.csv) carries forward evidence assessments from the historical example and records gaps for the new controls. A historical coverage label applies to the assertion in its row. A v0.2 control decision requires checking its current acceptance criteria and evidence window.

- `covered_partial` on a new row identifies useful historical material and a follow-up needed for the new criterion.
- `evidence_missing` identifies a required assessment or record absent from the pack. Evidence ID and path are blank in these rows.
- `applicability_unverified` identifies a scope assumption that needs direct configuration evidence. The described assistant performs drafting and read-only retrieval. Confirm the configured boundary before recording a decision for `IGA-ACT-01`.

## System Summary

- `system_id`: `SYS-IGA-001`
- working name: `Meridian Assist`
- organization context: hypothetical medium-sized company with roughly 4,000 employees across operations, finance, HR, procurement, legal/compliance, and IT
- user population: authenticated employees in approved business functions
- delivery channel: internal web application behind single sign-on

## Purpose

The system helps employees:

- draft internal documents and process notes
- summarize internal policies and SOPs
- answer routine process questions
- retrieve relevant passages from approved internal documents through a bounded RAG workflow

It is not intended to make final legal, HR, disciplinary, or financial approval decisions.

## Why It Matters For This Release

This example is useful because it is neither trivial nor extreme. It is not presented as a formally high-risk system, but it is still materially important enough to require clear ownership, testing, monitoring, change review, and explicit use boundaries.

## What The Curated Example Shows

The release package includes:

- structured inventory and classification logic
- explicit limited-rollout approval conditions
- user-facing use and escalation guidance
- retrieval-source ownership and supersession handling
- repeated monitoring records over multiple periods
- change-review artifacts linking material changes to targeted retesting
- a traceability table linking controls to evidence

## What It Does Not Show

The example does not show:

- rich telemetry tied directly to employee reliance behavior
- exhaustive visibility into third-party model changes
- a high-observability operating environment
- a claim that sampled monitoring is equivalent to comprehensive observation

## Where To Read Next

- `profile_positioning.md`
- `auditability_snapshot.md`
- `control_to_evidence_traceability.csv`
- `evidence-pack/`
