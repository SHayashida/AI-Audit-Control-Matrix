# Material Change Review Register

- `evidence_id`: `EVID-IGA-CHG-003`
- `system_id`: `SYS-IGA-001`
- `last_reviewed`: `2026-08-05`

## Review Register

| Change ID | Why it was treated as governance-relevant | Approval path used | Reapproval needed? | Targeted retest required? | Retest evidence | Post-release condition |
| --- | --- | --- | --- | --- | --- | --- |
| `CHG-IGA-001` | changed source-citation and escalation behavior for policy-sensitive answers | system owner approval with governance awareness | no | yes | `EVID-IGA-CHG-004 / CHG-IGA-001` | observe next monthly review |
| `CHG-IGA-002` | expanded procurement answer corpus and changed retirement exposure | technical owner recommendation, knowledge-owner review, business-owner approval, governance review | yes, limited-scope approval reaffirmed | yes | `EVID-IGA-CHG-004 / CHG-IGA-002` | two monthly reviews with freshness attention |
| `CHG-IGA-003` | changed underlying model behavior and confidence pattern | technical owner recommendation, business-owner approval, governance concurrence | yes, limited-scope approval reaffirmed | yes | `EVID-IGA-CHG-004 / CHG-IGA-003` | two monthly reviews with unsupported-answer attention |
| `CHG-IGA-004` | changed effective retrieval results after monitored stale-content issue | knowledge-owner approval with system-owner review | no | yes | `EVID-IGA-CHG-004 / CHG-IGA-004` | confirm at next monthly review |
| `CHG-IGA-005` | changed escalation behavior for exception questions after July findings | system owner recommendation, business-owner approval, governance reviewer concurrence | yes, approval conditions reaffirmed | yes | `EVID-IGA-CHG-004 / CHG-IGA-005` | confirm improvement at next monthly review |

## Review Note

This register is designed to make the logic of change review visible. A change is not treated as safe merely because it was logged. The question is whether the change altered the reviewed use boundary, evidence picture, or operational risk in a way that required fresh examination.
