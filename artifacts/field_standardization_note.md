# Field Standardization Note

This note records which strengthened worked-example control fields should migrate into the broader control-matrix architecture.

## Keep These Fields

- `control_id`
- `domain`
- `control_title`
- `control_objective`
- `rationale`
- `expected_evidence`
- `test_procedure`
- `frequency`
- `owner`
- `dependencies`
- `notes`
- `source_status`
- `source_needed`

These remain core because they define the minimum control/evidence/test structure.

## Add These Architecture-Level Fields

- `approval_trigger`
  Reason: makes rollout and reapproval logic visible rather than implied.
- `retest_trigger`
  Reason: preserves interpretability of evidence after material change.
- `evidence_strength_hint`
  Reason: helps the matrix acknowledge evidence hierarchy without forcing a numeric score.
- `control_failure_consequence`
  Reason: clarifies why the control matters in business-facing review terms.
- `review_cadence_note`
  Reason: distinguishes simple frequency from how review should actually be interpreted.

## Defer For Now

- `observability_note`
- `assurance_limit_note`

These are useful concepts, but for v0.1 they can usually be handled through `notes`, `source_status`, and the higher-layer profile documents. Adding too many fields now risks making the matrix harder to maintain before the field set stabilizes.

## Standardization Rule

The broader matrix should absorb only fields that materially improve reviewability across profiles. Worked-example-specific narrative fields should remain local unless they clearly generalize.
