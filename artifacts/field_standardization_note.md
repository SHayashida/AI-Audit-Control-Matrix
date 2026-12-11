# Field Standardization Note

This note records the v0.1 field set and the v0.2 addition used in the [structured matrix](internal_genai_assistant_priority_controls.json).

## Assessment fields in v0.2

Each v0.2 entry includes an `assessment` object. The [entry schema](../schemas/worked_example_control_entry.schema.json) also accepts legacy entries without that object.

| Field | Review use |
| --- | --- |
| `applicability` | `baseline` for the scoped internal assistant or `conditional` for a control triggered by a stated capability. This field describes control design. Determine legal applicability separately. |
| `applicability_note` | Required for conditional controls. Records the trigger and the evidence needed to confirm applicability. |
| `source_refs` | Source ID and locator for each reference used in the control design. Resolve status and version in the [source register](../docs/control_sources.md). |
| `pass_criteria` | Conditions for a supported pass using deployment-specific evidence. |
| `on_failure` | Response when a criterion fails or critical evidence is missing. Read with approval and retest triggers. |
| `assurance_limit` | What remains uncertain after testing in the stated scope. |

`source_status`, `source_needed` and `maturity_placeholder` remain in the entry shape for existing consumers. Read the source mapping from `assessment.source_refs` and review actual evidence through a dated assessment. The placeholders describe the historical example and current assessment status.

## Fields established in v0.1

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

## Architecture-level fields established in v0.1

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

## Fields deferred in v0.1

- `observability_note`
- `assurance_limit_note`

These are useful concepts, but for v0.1 they can usually be handled through `notes`, `source_status`, and the higher-layer profile documents. Adding too many fields now risks making the matrix harder to maintain before the field set stabilizes.

## Standardization Rule

The broader matrix should absorb only fields that materially improve reviewability across profiles. Worked-example-specific narrative fields should remain local unless they clearly generalize.
