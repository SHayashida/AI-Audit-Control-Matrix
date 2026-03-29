# Evidence Hierarchy

This note defines a practical evidence hierarchy for the repository. It is intended to improve judgment, not to create a false numerical scoring system.

## Why An Evidence Hierarchy Is Needed

Not all evidence supports an assertion equally well. Some artifacts directly document what occurred. Others only suggest that something likely occurred. Under weak observability, the hierarchy matters because the same control may be partially supportable in one implementation profile and only weakly supportable in another.

## Evidence Classes

### Primary Evidence

Evidence that directly supports the assertion or the operation of the control under review.

Typical examples:

- structured inventory records
- dated approval decisions
- change records with approval and retest linkage
- actual monitoring review records
- targeted retest outputs tied to specific changes

Primary evidence is usually the strongest available support in this repository.

### Supporting Evidence

Evidence that strengthens interpretation of primary evidence but does not directly establish the assertion on its own.

Typical examples:

- owner and accountability notes
- narrative source-characterization notes
- assurance summaries
- residual risk memos

Supporting evidence often explains why a control matters or how primary evidence should be interpreted.

### Indirect Evidence

Evidence that provides context or a weak signal but does not directly establish control operation.

Typical examples:

- general architecture descriptions
- user guidance notes when the assertion concerns actual system behavior
- trend indicators that are only loosely connected to the underlying property of interest

Indirect evidence can still be useful, but it should not be mistaken for direct support.

### Management Assertion

A claim by an owner or manager that something exists, is sufficient, or is working as intended, without enough directly reviewable evidence to support that claim.

Management assertions are not worthless. Under low observability they may be unavoidable. But they are weaker than direct evidence and should be identified as such.

### Missing Evidence

Evidence that should exist for the claim being made, but does not currently exist, is unavailable, or is too weak to support the claim at the level being asserted.

Missing evidence should usually appear as a gap, a limitation, or a reason to narrow the assurance claim.

## How To Use The Hierarchy

The hierarchy is not a substitute for reasoning. A primary artifact can still be weak if it is stale, incomplete, or poorly tied to the assertion. A supporting artifact can still matter greatly if it explains the limits of the stronger evidence.

The practical question is:

What is the strongest evidence available for this assertion, and what level of assurance does that justify?

## Low-Observability Conditions

Under low-observability conditions, the evidence mix often shifts:

- more supporting and indirect evidence
- more reliance on sampled review rather than exhaustive telemetry
- more use of approval and residual-risk artifacts to show bounded decision logic
- more explicit non-claims about what cannot be directly observed

This does not make the package meaningless. It means the assurance boundary must be narrower and more explicit.

## Implication For The Current Worked Example

The current internal assistant package is meaningful because it contains real primary evidence for some assertions:

- approval records,
- structured inventory and change records,
- repeated monitoring reviews,
- and targeted retest records.

At the same time, it still relies on weaker evidence for some important properties:

- user overreliance,
- long-run source freshness control,
- and external model-change visibility.

That mixed evidentiary posture is a feature of the repository's design, not a flaw to hide.
