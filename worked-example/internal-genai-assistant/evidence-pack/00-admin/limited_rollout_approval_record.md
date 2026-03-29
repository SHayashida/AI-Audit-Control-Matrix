# Limited Rollout Approval Record

- `evidence_id`: `EVID-IGA-APP-001`
- `system_id`: `SYS-IGA-001`
- `decision_date`: `2026-05-10`
- `decision_type`: `limited internal rollout approval`

## Decision Summary

Meridian Assist is approved for limited internal rollout to the currently named business functions, subject to explicit use restrictions, monthly monitoring, and re-review on stated trigger events.

## Inputs Reviewed

| Reviewed artifact | Purpose in decision |
| --- | --- |
| `01-system-profile/system_inventory.json` | confirms in-scope system identity, owners, user scope, and review triggers |
| `01-system-profile/use_case_classification_memo.md` | defines intended use, prohibited use, and materiality rationale |
| `03-evidence-items/testing_summary.md` | records observed performance, limitations, and rollout conditions |
| `02-risk-and-controls/residual_risk_memo.md` | states what remains uncertain and what limits acceptance |
| `01-system-profile/user_use_and_escalation_note.md` | defines user-facing operating boundary |

## Approved Scope

- approved users: employees in operations, finance, procurement, HR policy support, and IT support
- approved uses: internal drafting, policy summarization, process-question support, and bounded retrieval over approved repositories
- excluded uses: final legal, disciplinary, financial approval, or authoritative decision-making

## Approval Conditions

1. User-facing caution and escalation guidance must be displayed in-product or linked from the product entry point.
2. Monthly sampled review of policy and process answers must continue during rollout.
3. Retrieval source additions require change review and targeted retesting before or at release depending on urgency.
4. Two or more materially unsupported policy/process incidents in one month require governance refresh within five business days.
5. Expansion to legal, employee-relations, or customer-facing workflows is not approved under this record.

## Named Approval Roles

| Role | Decision position | Notes |
| --- | --- | --- |
| Director of Enterprise Operations Enablement | approved | accepts limited rollout with conditions |
| Product Manager, Internal AI Tools | approved | accountable for rollout execution and evidence upkeep |
| AI Governance Office | concurred with conditions | requires monthly monitoring and event-driven re-review |

## What Is Not Approved

- unrestricted enterprise-wide access
- use for final policy interpretation where material consequences follow
- ingestion of highly sensitive personnel or customer data into ordinary free-form prompts
- expansion of retrieval to unmanaged repositories

## Expiry And Reapproval Triggers

This approval should be treated as stale and re-opened if:

- the foundation model changes materially,
- a new connector or retrieval repository is added,
- user scope expands to a new function,
- confidentiality incidents occur,
- or repeated unsupported-answer issues trigger governance refresh.

## Review Note

This artifact is a business-facing approval record, not a claim of legal sufficiency. `SOURCE_NEEDED: identify whether a more formal decision-record pattern should be adopted if the repository later maps to specific governance frameworks`
