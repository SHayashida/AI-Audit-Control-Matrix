# Auditability Snapshot

- `evidence_id`: `EVID-IGA-ASR-001`
- `system_id`: `SYS-IGA-001`
- `snapshot_date`: `2026-08-31`

This is the historical Profile B snapshot. Use the [traceability table](control_to_evidence_traceability.csv) to identify evidence and coverage gaps for review under v0.2.0.

## What Is Currently Well Supported

- the system is identifiable in inventory and has named owners
- intended use, prohibited use, and user escalation boundaries are explicit
- testing, approval, and residual risk artifacts can be read as a connected package
- monitoring now has repeated monthly review evidence rather than a single sample
- material changes are linked to approval and targeted retesting artifacts

## What Is Only Partially Supported

- evidence of real employee reliance behavior
- confidence that retrieval freshness issues are always caught before employees see stale guidance
- assurance over third-party model changes beyond internal retesting and monitoring
- evidence that approval conditions are enforced uniformly across all teams over time

## What A Reviewer Could Reasonably Conclude

The assistant is auditable enough to support a serious limited-scope governance or internal-audit-style review. A reviewer can trace claims about scope, use constraints, rollout approval, monitoring, and change handling to concrete artifacts. The system is still only partially auditable in a stronger sense because key questions about overreliance, third-party transparency, and long-run source freshness remain only partially evidenced.

## Immediate Improvement Priorities

- keep building longitudinal monitoring evidence beyond the first quarter
- convert approval-condition compliance into more direct operational evidence
- improve visibility into vendor change notices and rollback limits
