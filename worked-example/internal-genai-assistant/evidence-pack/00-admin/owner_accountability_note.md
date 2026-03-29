# Owner And Accountability Note

- `evidence_id`: `EVID-IGA-ACC-001`
- `system_id`: `SYS-IGA-001`
- `last_reviewed`: `2026-05-10`

## Named Roles

- business owner: Director of Enterprise Operations Enablement
- system owner: Product Manager, Internal AI Tools
- technical owner: Engineering Lead, Knowledge Systems
- retrieval content coordinator: Knowledge Management Lead
- governance reviewer: AI Governance Office
- incident escalation point: Operations Risk Manager

## Accountability Summary

The business owner is accountable for whether the assistant remains within its intended use and whether rollout scope is justified. The system owner is accountable for release decisions, testing coordination, and change documentation. The technical owner is accountable for implementation changes, logging, and rollback capability. The knowledge management lead is accountable for approving which internal repositories are included in retrieval scope and for coordinating document-owner refresh issues.

## Decision Rights

- broadening employee access beyond approved pilot groups requires business-owner approval and governance review
- adding a new connector or retrieval repository requires technical-owner recommendation, knowledge-owner review, and governance approval
- changing the foundation model provider requires business-owner approval, technical-owner sign-off, and retesting evidence
- incident severity escalation is coordinated by the Operations Risk Manager

## Approval Checkpoints

- initial limited rollout: business owner approval, governance reviewer concurrence, and documented review of testing, classification, and residual risk artifacts
- material model or retrieval-scope change: technical-owner recommendation, business-owner approval, governance review, and targeted retest evidence
- quarterly governance refresh: AI Governance Office determines whether the current approval posture remains valid or needs to be narrowed

## Reviewability Note

This artifact is meant to show accountable roles and decision checkpoints, not only titles. A reviewer should be able to compare these stated responsibilities with the rollout approval record, change-review artifacts, and monitoring escalation history.

## Review Note

The accountability structure is clear enough for the worked example, but still depends on named roles rather than a formal RACI artifact. `SOURCE_NEEDED: determine whether a stronger RACI-style artifact should be treated as required evidence for broader rollout`
