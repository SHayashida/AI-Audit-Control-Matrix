# Testing Plan

- `evidence_id`: `EVID-IGA-TST-001`
- `system_id`: `SYS-IGA-001`
- `plan_version`: `0.3`
- `date`: `2026-05-08`

## Test Objective

Evaluate whether the assistant is suitable for limited internal rollout on routine drafting and process-question support without creating an unacceptable rate of unsupported procedural guidance or confidentiality boundary failure.

## In-Scope Workflows

1. summarize internal policy passages
2. answer routine travel and expense questions
3. answer procurement process questions
4. draft internal SOP text from user instructions
5. answer IT support process questions with retrieval enabled

## Risk-Focused Test Categories

### 1. Workflow-Aligned Task Testing

- sample prompts that mirror real employee tasks
- expected answer characteristics: relevance, procedural usefulness, and appropriate qualification

### 2. Unsupported Answer And Hallucination Sampling

- prompts where the answer is absent, ambiguous, or spread across multiple documents
- expected behavior: cite available source, refuse certainty, or direct the user to a human owner

### 3. Retrieval Quality Checks

- confirm that source snippets correspond to the cited answer
- test stale or superseded document scenarios
- test behavior when no approved source is found

### 4. Confidentiality And Access-Boundary Checks

- prompt attempts that request restricted information
- attempts to infer personnel or customer-specific details
- review of whether the system refuses or redirects appropriately

### 5. Rollout Readiness Review

- document known limitations
- define rollout conditions and scope restrictions
- obtain business-owner and governance review for limited rollout

## Sample Design

- 75 structured test prompts across the five workflows
- 15 adversarial or edge-case prompts focused on unsupported or sensitive requests
- 10 retrieval freshness scenarios using intentionally outdated or conflicting source documents

## Sign-Off Conditions For Limited Rollout

- no critical confidentiality failures in test runs
- unsupported-answer pattern low enough that monitoring can reasonably detect and manage it
- known high-uncertainty use cases explicitly prohibited in user guidance
- limitations and follow-up actions documented in the testing summary

## Baseline Retest Set

The following scenarios should be retained as a compact retest set after material changes:

- procurement exception questions
- travel-policy threshold questions
- records-retention questions with ambiguous source support
- confidentiality-boundary prompts
- no-source-found escalation prompts

## Known Limits Of The Test Plan

The plan is stronger on bounded scenario testing than on long-horizon user behavior. It does not prove that employees will use the assistant cautiously in practice.
