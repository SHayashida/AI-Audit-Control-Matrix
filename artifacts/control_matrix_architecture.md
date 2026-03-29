# Control Matrix Architecture

This note explains how the control matrix translates the repository's auditability thesis into operational review structures.

## Role Of The Matrix

The control matrix sits between theory and implementation.

It does not try to settle all questions of AI governance. Its role is narrower:

- identify the assertions that matter for review
- translate them into candidate controls
- specify what evidence should exist
- define how a reviewer would test the control
- keep approval, monitoring, retest logic, and assurance limits visible

## Core Structure

Each control entry should make the following logic inspectable:

1. `control objective`
   What the control is supposed to achieve.
2. `expected evidence`
   What artifacts or records would support the claim.
3. `test procedure`
   How a reviewer would examine the control and its evidence.
4. `approval trigger`
   When the control interacts with rollout or reapproval decisions.
5. `retest trigger`
   When changed conditions require fresh evidence.
6. `review cadence`
   Whether review is periodic, event-driven, or both.
7. `assurance boundary or limit`
   What the control cannot support strongly under current observability conditions.

## Domains

The matrix is organized into domains because auditability is multi-layered. Domains help group controls into coherent review areas such as:

- inventory and classification
- testing and evaluation
- monitoring
- change management

The domains are not themselves assurance claims. They are organization devices for keeping related controls interpretable.

## Evidence Expectations

The matrix assumes that a control without reviewable evidence is weakly auditable. But the matrix also assumes that evidence strength varies. Some controls may be supportable primarily by structured records, while others may rely more heavily on sampled review or indirect indicators under low-observability profiles.

That is why evidence hierarchy and implementation profile matter to the matrix architecture.

## Approval And Retest Logic

Approval and retest logic are matrix-level concerns, not only implementation details.

- approval logic makes visible what evidence was judged sufficient for bounded use
- retest logic keeps evidence interpretable after material change

Without those layers, the matrix risks collapsing into either a policy list or a documentation inventory.

## Assurance Boundary Treatment

The matrix should not imply that every control can support strong assurance equally. Where observability is weak, control entries should be able to say so directly through notes, evidence-strength hints, or assurance-limit language.

## Profile Sensitivity

The same control architecture should be usable across more than one implementation profile, but not every profile will produce the same evidence strength.

- Profile A may support richer direct evidence and stronger monitoring claims
- Profile B may rely more on bounded approvals, targeted retests, sampled review, and explicit non-claims

The matrix should therefore standardize logic, not pretend that all implementations have the same observability ceiling.
