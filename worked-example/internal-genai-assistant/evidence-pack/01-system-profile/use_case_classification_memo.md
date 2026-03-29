# Use-Case Classification Memo

- `evidence_id`: `EVID-IGA-INV-002`
- `system_id`: `SYS-IGA-001`
- `memo_date`: `2026-05-10`

## Intended Use

Meridian Assist is intended to help employees perform routine knowledge work more efficiently by producing draft text, summarizing approved internal materials, and answering process questions with source-aware guidance where retrieval is available.

## Explicitly Prohibited Use

- final legal interpretation
- final HR eligibility or disciplinary decisions
- final approval of finance, procurement, or access-control actions
- drafting external customer-facing commitments without human review
- entering highly sensitive personnel or customer data into free-form prompts unless and until a reviewed control path exists

## User Population And Access Scope

The current rollout covers approximately 650 employees in operations, finance, procurement, HR policy support, and IT support. Access is role-gated through the corporate identity provider.

## Employee Escalation Boundary

Employees may use the assistant to accelerate routine work, but they remain responsible for verifying policy-sensitive outputs before acting. If the system does not cite an approved source, gives an answer that appears to involve an exception path, or produces advice affecting personnel, legal, or final approval matters, the user is expected to escalate to a named human owner rather than treat the output as authoritative.

## Classification Rationale

This example is treated as a broadly used internal decision-support and drafting system. It is not assumed to be formally high-risk in a specific regulatory sense, but it is materially important for governance because:

- it can influence employee decisions across multiple functions,
- it can expose stale or incomplete policy guidance,
- and it uses organizational knowledge that may be sensitive or access-controlled.

## Materiality Rationale

Materiality is driven less by direct external exposure than by the possibility of repeated internal process error, confidentiality mishandling, and silent degradation after change. In other words, the system is operationally important enough that audit-style review is justified even though the expected harms are usually indirect.

## Review Triggers

- introduction of new business-critical workflows
- addition of new source repositories or connectors
- large increase in user population
- repeated incidents involving unsupported procedural advice
- change in foundation model or retrieval architecture

## Boundary Note

This memo deliberately avoids claiming any formal regulatory status. `SOURCE_NEEDED: map this classification approach to source-backed governance language if and when a framework crosswalk is added`
