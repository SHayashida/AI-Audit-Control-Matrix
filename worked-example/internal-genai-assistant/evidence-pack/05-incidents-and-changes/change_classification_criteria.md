# Change Classification Criteria

- `evidence_id`: `EVID-IGA-CHG-002`
- `system_id`: `SYS-IGA-001`
- `last_reviewed`: `2026-05-10`

## Purpose

Distinguish routine maintenance from governance-relevant changes that require approval, retesting, or communication.

## Material Change Categories

Treat the following as material unless a documented rationale says otherwise:

- change in foundation model or model family
- expansion to a new business function or user population
- addition of new connector, tool, or source repository
- significant prompt-policy change affecting refusal, escalation, or citation behavior
- retrieval architecture change that could affect source ranking or freshness

## Moderate Change Categories

- index refresh following approved source updates
- prompt wording changes intended to clarify existing behavior
- UI changes that affect user warnings or disclosure text

## Retesting Triggers

Material changes require targeted retesting before or immediately after release, depending on operational necessity. At minimum, retesting should revisit:

- unsupported-answer behavior
- retrieval-quality behavior if retrieval is implicated
- confidentiality or access-boundary checks if data scope changes
- known failure modes from prior incidents

## Reapproval Logic

Reapproval should be required when a change could reasonably alter:

- who may use the system,
- what authoritative weight users might infer from outputs,
- which repositories or connectors shape answers,
- or whether the current limited-rollout conditions still make sense.

Reapproval does not require a net-new program launch each time. It does require a dated decision that the prior approval conditions remain valid, need tightening, or no longer apply.

## Approval Expectations

- material model or connector changes: technical owner plus business-owner approval and governance review
- retrieval source additions: knowledge-owner approval plus governance review
- prompt-policy changes affecting user reliance or escalation: system owner approval with logged rationale

## Note

The criteria are tuned to this worked example and should not be treated as universal. `SOURCE_NEEDED: identify a source-backed basis for minimum change-governance expectations in enterprise AI systems`
