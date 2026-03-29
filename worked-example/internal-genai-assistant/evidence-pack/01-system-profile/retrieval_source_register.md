# Retrieval Source Register

- `evidence_id`: `EVID-IGA-INV-004`
- `system_id`: `SYS-IGA-001`
- `last_reviewed`: `2026-07-22`

## Approved Repositories

| Source ID | Repository | Content owner role | Expected update pattern | Index refresh expectation | Supersession / retirement handling | Key constraints |
| --- | --- | --- | --- | --- | --- | --- |
| `SRC-001` | Employee handbook and policy summaries | HR policy manager | quarterly and on policy change | within 5 business days of approved update | superseded documents removed from retrieval set after source-owner confirmation | no personnel-case attachments |
| `SRC-002` | Travel and expense procedures | Finance operations manager | quarterly and on threshold change | within 3 business days for threshold or approval-rule change | retired versions marked inactive and excluded at next index rebuild | no reimbursement records or employee submissions |
| `SRC-003` | Procurement request and approval SOPs | Procurement operations lead | monthly or on workflow change | within 5 business days | old onboarding and exception guides retired by source-owner ticket | excludes vendor contracts and negotiation files |
| `SRC-004` | IT access request guidance | IT service management lead | monthly | within 5 business days | prior versions retained in source repo but excluded from retrieval after approval | excludes tickets, secrets, and account data |
| `SRC-005` | Records management guidance | Compliance operations manager | semiannual and on policy update | within 5 business days | superseded retention schedules require explicit retirement ticket | excludes live case files and legal matter documents |

## Inclusion Rules

- a repository must have a named business owner before retrieval inclusion
- update expectations must be knowable enough that stale-content risk can be discussed honestly
- unmanaged team folders, chat exports, mailboxes, and personal drives are excluded

## Retirement And Supersession Workflow

1. Source owner identifies approved update or retirement.
2. Knowledge Management Lead opens a source-change ticket.
3. Retrieval index is refreshed and the retired material is marked inactive.
4. Monthly monitoring checks whether stale content still appears in sampled outputs.

## Review Note

This register does not prove content correctness. It makes repository ownership, refresh expectations, and supersession handling inspectable so that stale-source risk can be governed rather than merely described.
