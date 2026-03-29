# Internal Generative AI Assistant

This worked example instantiates the release around a realistic hypothetical system: a company-internal generative AI assistant used by employees across multiple functions.

It should be read as a `Profile B: Low-Observability / Startup-Constrained` implementation, not as the whole framework.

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
