# Implementation Profiles

This document defines bounded implementation modes for the control matrix and evidence-pack architecture.

The purpose is to prevent two bad readings:

1. that the current worked example is the whole framework
2. that lower-observability packages are merely ad hoc compromises

Instead, the repository treats implementation packages as profile-specific realizations under different observability conditions.

## Profile A: Higher-Observability / Richer Telemetry

### Typical Environment

- more mature enterprise environment
- stronger instrumentation and event logging
- clearer release controls
- richer source and version metadata
- more visible operational pathways from output to user action

### Likely Evidence Sources

- structured telemetry and event logs
- workflow-linked monitoring outputs
- richer model and retrieval diagnostics
- stronger release and rollback records
- more direct evidence of user interaction patterns

### Control Strengths

- stronger link between controls and direct operational evidence
- better time-series monitoring
- richer change-to-impact traceability
- lower dependence on narrative or indirect evidence

### Control Weaknesses

- telemetry can still be an imperfect proxy for underlying quality or reliance
- richer instrumentation can create interpretation complexity rather than clarity

### Monitoring Possibilities

- deeper trend analysis
- more targeted anomaly detection
- more direct linkage between changes and observed output patterns

### Approval And Retest Expectations

- approvals can rely on more direct operational evidence
- retests can be compared against richer baselines
- post-release observation can be more explicit and less inferential

### Assurance Limitations

- richer telemetry does not eliminate contested metrics or vendor opacity
- evidence abundance can still conceal poor evidence selection

## Profile B: Low-Observability / Startup-Constrained

### Typical Environment

- leaner operating environment
- weaker direct telemetry
- bounded logging and review capacity
- partial external dependency visibility
- more reliance on sampled review and disciplined documentation

### Likely Evidence Sources

- structured inventory and approval records
- focused testing and retest artifacts
- sampled monitoring reviews
- incident logs
- repository ownership notes and source registers
- user-boundary and escalation artifacts

### Control Strengths

- can still produce a serious, reviewable package if scope is bounded and limits are explicit
- approval logic, change review, and residual risk can remain visible even with weaker telemetry

### Control Weaknesses

- more dependence on sampled review and indirect indicators
- less direct evidence of user reliance and behavior in practice
- greater exposure to vendor opacity and limited rollback evidence

### Monitoring Possibilities

- recurring sampled review
- feedback and incident intake
- modest trend tracking
- event-driven governance refresh

### Approval And Retest Expectations

- approvals should remain tightly bounded
- retests should be targeted rather than exhaustive
- reapproval logic should be explicit when material changes affect system behavior or use scope

### Assurance Limitations

- cannot credibly support exhaustive claims about operational behavior
- must state non-claims clearly
- should treat evidence hierarchy and assurance boundaries as central, not optional

## Current Worked Example Mapping

The internal employee-facing generative AI assistant should be read as a `Profile B` implementation.

That means:

- it is a valid bounded implementation under weaker observability conditions
- it demonstrates how a serious package can still exist without rich telemetry
- and it should not be judged as if it were attempting to make Profile A-level claims

## Profile Discipline

Profiles are not maturity rankings. Profile B is not a second-rate workaround. It is a different operating condition with a different assurance ceiling.

The key question is not which profile sounds better. The key question is whether the claims being made match the profile's evidence conditions.
