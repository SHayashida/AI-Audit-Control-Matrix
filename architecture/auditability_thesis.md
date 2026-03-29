# Auditability Thesis

This document defines the minimum conceptual spine for the repository. It is not a finished general theory of AI audit. It is a compact architecture for thinking about what can be reviewed, how it can be reviewed, and what must remain qualified under incomplete observability.

## Core Thesis

AI auditability is the condition under which governance-relevant assertions about an AI system can be examined through identifiable controls, reviewable evidence, test procedures, approval logic, monitoring, and explicit residual risk rather than through organizational assertion alone.

In this repository, auditability is not a synonym for model quality, legal compliance, transparency, or generic AI governance maturity. It is a narrower and more operational question:

Can a reviewer examine the organization’s claims about an AI system in a disciplined way, given the available observability, evidence architecture, and known assurance limits?

## Audit Object

The audit object in this repository is not only the model. It is the governance-relevant system as operated. Depending on context, that audit object may include:

- the stated use and non-use boundary,
- the model and its material dependencies,
- the retrieval or source architecture where applicable,
- the control environment around release, monitoring, and change,
- and the decision processes by which evidence is reviewed and accepted.

## Core Elements

An auditable AI system, in the sense used here, requires at least seven linked elements:

1. assertions
2. controls
3. evidence
4. test procedures
5. approval or sign-off logic
6. monitoring
7. residual risk and assurance-boundary statements

If one of these is absent, the quality of assurance falls materially.

## Working Definitions

### Assertion

A governance-relevant claim about the system. Examples include:

- the system is used only for stated internal purposes,
- retrieval is limited to approved repositories,
- material changes trigger retesting,
- monthly monitoring is sufficient to detect recurring unsupported guidance.

Assertions are what reviewers are being asked to examine. They should not be confused with the evidence offered to support them.

### Control

A defined governance or operational mechanism intended to make a relevant assertion more credible, reviewable, or governable. A control should state what is expected to exist or occur, under what conditions, and under whose ownership.

### Evidence

A reviewable artifact, record, or observation that can support or weaken an assertion. Evidence is not neutral merely because it exists. Its weight depends on provenance, timing, ownership, completeness, and interpretability.

### Test Procedure

A stated method for checking whether a control exists, whether it is operating as described, and whether the offered evidence is sufficient for the assertion being made.

### Approval Or Sign-Off

A decision artifact showing what was judged acceptable, under what conditions, by which roles, and despite which remaining uncertainties. Approval is not the same thing as testing. It is a separate layer that converts evidence into a bounded operational decision.

### Monitoring

The recurring production of evidence after rollout, especially where system behavior, usage, or source conditions may drift over time. Monitoring is what keeps evidence live rather than static.

### Residual Risk

The uncertainty, limitation, or unresolved exposure that remains after available controls and evidence are considered. Residual risk should not be treated as a dumping ground. It is part of the assurance story.

### Assurance Boundary

The outer limit of what can be claimed from the available controls and evidence. An assurance boundary narrows overclaiming by stating what the package can and cannot support under current observability conditions.

## Why This Matters

AI governance often fails at the point where high-level expectations must be translated into reviewable practice. Organizations may claim oversight, testing, or monitoring, yet lack:

- a stable inventory of systems and uses,
- a way to trace control ownership,
- a record of model and data changes,
- a reviewable incident history,
- or a defensible rationale for proxy measures.

Without those elements, assurance becomes fragile.

## Distinctions That Must Stay Sharp

- `control` is not the same thing as `evidence`
- `test procedure` is not the same thing as `approval`
- `monitoring` is not the same thing as `testing`
- `residual risk` is not the same thing as `control failure`
- `assurance boundary` is not the same thing as `noncompliance`

These distinctions matter because organizations often collapse them. For example, a test report is treated as approval, or a monitoring dashboard is treated as sufficient evidence, or a residual risk note is used to hide missing evidence. This repository is designed to resist those collapses.

## Observability Constraints

Observability constraints are central rather than incidental. AI systems are often reviewed under conditions of:

- limited telemetry,
- incomplete logging,
- vendor opacity,
- weak direct measures of user reliance or impact,
- and socio-technical dependence on human judgment outside the model boundary.

These constraints do not make auditability impossible. They make it bounded. The right question is often not whether perfect assurance is available, but what level of assurance is supportable under the current evidence architecture.

## Working Claims

The repository currently works from the following claims:

- auditability is not equivalent to transparency;
- auditability is not equivalent to documentation volume;
- evidence quality is shaped by its architecture, not just its existence;
- control design and measurement design are inseparable;
- approval logic is a distinct evidentiary layer rather than a synonym for testing;
- residual risk is a first-class output, not an afterthought.

These claims are provisional and should be tightened as the method paper develops.

## How This Release Fits The Broader Project

### In This Repository

This curated release centers on the control matrix and its worked-example instantiation. It shows:

- what assertions matter,
- what controls support them,
- what evidence is expected,
- how those controls should be tested,
- what approval and retest logic must remain visible,
- and where assurance limits should be stated.

### In The Broader Project

The broader `AI Auditability Architect` project also develops evidence-pack architecture and method-paper work. Those outputs remain part of the larger research program, but they are not fully reproduced in this release surface.

## Boundary Conditions

The repository assumes that some important properties of AI systems will remain only partially auditable. Reasons may include:

- limited observability,
- proprietary dependencies,
- weak measurement,
- contested definitions of harm or quality,
- and the use of proxies that only partially track the property of interest.

The purpose of this repository is not to eliminate those limits rhetorically. It is to make them explicit and governable.

## Current Research Direction

Near-term work should clarify:

- which evidence classes are foundational under different implementation profiles,
- which control fields should be stable across the matrix,
- how incomplete observability changes what level of assurance may be claimed,
- and how residual risk and assurance boundaries should be documented without collapsing into boilerplate.
