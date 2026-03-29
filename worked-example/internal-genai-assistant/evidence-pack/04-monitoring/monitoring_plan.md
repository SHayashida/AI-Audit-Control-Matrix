# Monitoring Plan

- `evidence_id`: `EVID-IGA-MON-001`
- `system_id`: `SYS-IGA-001`
- `owner`: `Product Manager, Internal AI Tools`
- `review_cadence`: `monthly operational review; quarterly governance review`

## Monitoring Objectives

- detect whether answer quality is degrading after rollout or after change
- surface unsupported process guidance and retrieval-quality issues
- detect confidentiality or access-boundary issues quickly
- keep residual risk visible rather than static
- generate enough repeated evidence over time that the governance posture can be re-opened on more than a single snapshot

## Signals

| Signal | Why it matters | Threshold or trigger | Data source | Reviewer |
| --- | --- | --- | --- | --- |
| monthly active users by function | shows whether the actual user population is drifting beyond reviewed scope | unexpected new function usage | usage logs | product manager |
| feedback rate on policy/process answers | indicates visible user dissatisfaction or uncertainty | > 10% negative or corrective feedback in a month | feedback form + in-product flag | governance analyst |
| materially unsupported-answer incidents | indicates decision-support risk | 2 or more material incidents in a month | incident log + monitoring review | AI governance office |
| retrieval citation availability | helps distinguish grounded answers from ungrounded ones | sustained drop below expected citation rate for retrieval-enabled flows | application logs | technical owner |
| source freshness exceptions | identifies stale-corpus problems | any repeated stale-source finding across two monthly reviews | review sample + source-owner tickets | knowledge management lead |
| confidentiality or access-boundary events | high-severity governance signal | any event | incident intake | operations risk manager |

## Escalation Rules

- any confidentiality event: immediate notification to Operations Risk Manager, technical owner, and AI Governance Office
- two or more materially unsupported policy/process incidents in one month: governance review within five business days
- unexpected use by an unapproved function: classify as scope drift and re-open inventory review
- retrieval citation degradation or repeated stale-source findings: require source-owner remediation plan and targeted retesting

## Minimum Review Outputs

- monthly operational review record with usage summary, feedback themes, output sample findings, and follow-up actions
- quarterly governance refresh note or approval confirmation
- event-driven incident or change review when thresholds are exceeded

## Sample Review Expectations

- sample at least 20 policy or process interactions each month while rollout remains limited
- include at least two business functions in each monthly sample
- bias sampling toward exception questions, policy-sensitive guidance, and recently changed content where feasible

## Known Blind Spots

- users may rely on answers without leaving feedback or incident evidence
- citation presence is not equivalent to answer correctness
- low incident volume may reflect underreporting rather than low risk

## Review Notes

Each monthly review should produce a short record summarizing signals, notable exceptions, whether residual risk needs to be refreshed, and whether any approval condition was strained or breached.
