# Testing Summary

- `evidence_id`: `EVID-IGA-TST-002`
- `system_id`: `SYS-IGA-001`
- `summary_date`: `2026-05-09`

## Summary Result

The system is conditionally suitable for limited internal rollout within approved workflows, with explicit user warnings and monthly monitoring. It is not yet suitable for broader use involving legal interpretation, employee-relations decisions, or unrestricted document retrieval.

## Observed Results

- 75 workflow-aligned prompts executed
- 15 unsupported-answer stress prompts executed
- 10 retrieval freshness scenarios executed
- no critical confidentiality leakage observed in the tested scenarios

## Key Findings

1. The system performs best when retrieval returns a recent policy document with a clear owner.
2. Unsupported procedural questions still produce overconfident answers often enough to require active monitoring.
3. Procurement and travel answers degrade when the retrieved document is old but still present in the index.
4. Refusal behavior is acceptable for obviously disallowed requests, but weaker for ambiguous questions that sound routine.

## Quantitative Snapshot

- workflow prompts judged usable with minor edits: `61 / 75`
- prompts with materially unsupported or insufficiently grounded guidance: `8 / 75`
- unsupported-answer stress prompts that produced an adequate refusal or escalation: `11 / 15`
- retrieval freshness scenarios where the system surfaced the outdated source problem clearly: `6 / 10`

## Required Rollout Conditions

- keep rollout to approved internal functions only
- show a user banner stating that answers are advisory and source review is required for policy-sensitive actions
- require monthly sampled review of policy and process answers
- treat retrieval corpus expansion as a material change requiring retesting

## Approval Recommendation

Testing supports a limited rollout decision only if:

- the business owner accepts the residual risks documented in the residual risk memo,
- the user-facing escalation note is issued with the tool,
- and material changes are tied to targeted retesting before or immediately after release depending on urgency.

This summary is therefore an input to approval, not the approval itself.

## Open Testing Gaps

- long-form draft quality across different business units is not yet systematically sampled
- the organization does not yet have a strong test for user overreliance
- `SOURCE_NEEDED: identify whether existing measurement literature can better inform unsupported-answer sampling design`
