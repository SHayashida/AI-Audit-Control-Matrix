# Control Matrix Architecture

This note explains how the control matrix translates the repository's auditability thesis into operational review structures.

The [v0.2.0 matrix](internal_genai_assistant_priority_controls.json) provides 24 priority controls. The [source register](../docs/control_sources.md) resolves the source IDs and records the version and authority of each publication as of 2026-12-12.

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

## Review and decision

1. **Identify the assessed configuration.** Record the system, approved workflows, deployment and role, configuration identifiers or version gaps, owner, and evidence window. Review legal applicability through `IGA-GOV-01`. For a conditional control, record the factual basis and date of the applicability decision. An unknown configuration boundary requires investigation.
2. **Plan the review.** Set workflow-specific thresholds, stop criteria, sample frames and review periods before collecting results. Record selection methods and excluded channels. Keep targeted exception samples separate from routine samples. Use only the evidence that can be collected and retained under the approved data rules.
3. **Decide against the acceptance criteria.** Use a dated result for each applicable control, with evidence IDs and the tested configuration and period. A pass requires sufficient evidence for all applicable criteria. Record a failed criterion as a failure and unavailable or stale evidence as unevidenced. For conditional controls, substantiate a non-applicability decision with current scope evidence and a trigger for reassessment.
4. **Apply the approval and failure rules.** Hold, isolate, or suspend the affected scope when a critical control fails, a mandatory obligation is unresolved, or critical evidence is missing. For accepted noncritical gaps, record the restriction, approver, owner, corrective action, and expiry or review date. Restore affected scope through targeted retest and the applicable reapproval path.

For Profile B, a dated configuration export, a signed decision, a redacted test record or sample, and a witnessed handoff or fallback exercise can support specific claims. Where data is unavailable, state the resulting limit and base approval on the evidenced scope. The [worked example](../worked-example/internal-genai-assistant/README.md) illustrates this boundary.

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
