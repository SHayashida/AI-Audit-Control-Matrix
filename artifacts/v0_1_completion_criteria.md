# Representative Work 1 v0.1 Completion Criteria

This document defines what counts as `AI Audit Control Matrix 1.0` reaching a disciplined v0.1 milestone.

## v0.1 Is Complete Enough When

### 1. The Upper-Layer Architecture Exists

- the auditability thesis is documented
- evidence hierarchy is documented
- assurance boundaries are documented
- implementation profiles are documented

### 2. The Control-Matrix Architecture Is Defined

- control-matrix architecture note exists
- control-entry field set is intentionally chosen rather than ad hoc
- approval and retest logic are visible in the architecture

### 3. At Least One Bounded Implementation Profile Is Instantiated

- Profile B is explicitly defined
- the internal employee assistant is clearly positioned as a Profile B implementation
- the worked example is no longer implicitly treated as the whole framework

### 4. The Worked Example Is Reviewable

- control set exists for the priority domains
- worked-example evidence subset exists
- control-to-evidence traceability exists
- approval logic is explicit
- material-change retest logic is explicit
- repeated monitoring evidence exists

### 5. Non-Claims And Gaps Are Visible

- assurance boundaries are stated
- weakly evidenced areas remain identifiable
- source-dependent external mappings are marked with `SOURCE_NEEDED`

### 6. The Repo Spine Reflects The Architecture

- README and project map describe theory, architecture, profiles, example, and release boundary

## What v0.1 Does Not Require

- full framework-by-framework source-backed crosswalks
- a second fully built implementation profile
- exhaustive control coverage across every domain
- mature tooling for automated exports or scoring
- publication of the broader method paper

## Why This Matters

These criteria are intended to stop uncontrolled expansion. v0.1 is a bounded milestone: strong enough to be legible as serious representative work, but not a claim of completeness.
