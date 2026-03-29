# Dependency And Vendor Review Note

- `evidence_id`: `EVID-IGA-TPD-001`
- `dependency_id`: `DEP-IGA-001`
- `vendor_or_provider`: `Hosted foundation model provider`
- `service_or_model`: `Third-party text generation API`
- `system_id`: `SYS-IGA-001`
- `review_date`: `2026-05-10`

## What The Organization Relies On

The system relies on a third-party hosted language model for response generation. Internal orchestration, prompt policy, retrieval, and logging are managed by the organization, but underlying model weights, most training history, and some behavior changes remain external.

## Available Evidence

- vendor technical documentation reviewed internally
- internal testing results from the worked example test plan
- contract summary indicating enterprise access controls and service commitments
- vendor release notes used for model-version change review

## Assurance Limits

The organization cannot directly inspect model training data, full model-change rationale, or all behavior changes introduced by vendor updates. As a result, internal testing and monitoring must carry part of the assurance burden that would otherwise depend on direct technical inspection.

## Governance Questions

- What model changes are announced in advance and with what level of detail?
- What evidence exists for access segregation and data handling in the hosted service?
- How quickly can the organization freeze or roll back a model-version change if answer quality degrades?

## Current Visibility Assessment

- vendor release notes provide partial visibility into model-version changes
- internal testing and post-change monitoring remain necessary because external evidence is incomplete
- the organization can pin or revert model versions only within a bounded operational window, not indefinitely

## Review Outcome

Conditionally acceptable for the bounded internal use case, provided that model-version changes remain logged and trigger targeted retesting. This dependency remains a structural limit on full auditability rather than a problem that can be documented away.
