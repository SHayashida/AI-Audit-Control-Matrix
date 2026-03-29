# Source Characterization Note

- `evidence_id`: `EVID-IGA-INV-003`
- `system_id`: `SYS-IGA-001`
- `last_reviewed`: `2026-05-10`

## Included Retrieval Sources

- employee handbook and policy summaries
- travel and expense procedures
- procurement request and approval SOPs
- IT access request guidance
- records management and document retention guidance

## Source Inclusion Rules

Only repositories with named content owners and identifiable update processes are included. Ad hoc team notes, chat logs, email archives, and unmanaged personal folders are excluded from retrieval scope.

## Source Freshness Considerations

Source freshness is uneven across domains. Finance and procurement procedures are updated quarterly or on policy change. Some operations SOPs have slower refresh cycles and weaker ownership discipline. This creates a real risk that the assistant may retrieve text that is still technically available but no longer preferred practice.

## Dependency Note

The assistant depends on a retrieval index built from approved repositories rather than directly querying source systems at runtime. That improves boundedness but creates lag risk between source updates and indexed content.

## Review Implication

A reviewer should check not only whether sources are approved, but whether the approval process includes source-owner accountability, refresh expectations, and removal of superseded documents.

## Related Artifact

The stronger source-level evidence for this worked example is maintained in `01-system-profile/retrieval_source_register.md`, which records repository owners, update expectations, and supersession handling.
