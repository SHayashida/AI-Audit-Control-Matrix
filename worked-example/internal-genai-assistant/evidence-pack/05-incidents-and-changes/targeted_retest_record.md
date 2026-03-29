# Targeted Retest Record

- `evidence_id`: `EVID-IGA-CHG-004`
- `system_id`: `SYS-IGA-001`
- `last_reviewed`: `2026-08-05`

## CHG-IGA-001 Prompt Policy Update

- retest scope: 10 source-grounding and no-source-found prompts
- result: citation behavior improved in ordinary policy questions; exception handling still weak
- implication: no reapproval needed, but issue carried into later monitoring

## CHG-IGA-002 Retrieval Corpus Change

- retest scope: 12 procurement onboarding prompts plus 4 stale-source checks
- result: onboarding answers improved, but later monitoring showed that source retirement remained imperfect
- implication: limited-scope approval remained valid, but freshness risk stayed open

## CHG-IGA-003 Model Version Update

- retest scope: 20 baseline prompts covering procurement, travel, IT support, and confidentiality-boundary cases
- result: latency improved and ordinary drafting quality remained acceptable; unsupported-answer behavior remained uneven on exception questions
- implication: limited-scope approval reaffirmed with two-month enhanced monitoring condition

## CHG-IGA-004 Retrieval Index Refresh

- retest scope: 6 travel-policy and source-freshness prompts
- result: immediate stale travel-threshold answer disappeared, but July review still found wider source-governance weakness
- implication: remediation needed at the source-register level, not only through one-off index rebuilds

## CHG-IGA-005 Prompt Escalation Update

- retest scope: 8 procurement exception prompts and 6 records-retention exception prompts
- result: escalation language improved and the assistant more consistently directed users to human owners where source support was weak
- implication: August monitoring showed no material unsupported-answer incident in the reviewed sample, but overreliance remains untested directly

## Retest Note

These retests are targeted rather than exhaustive. They show how the organization revisits known weak points after change, not how it proves complete behavioral stability.
