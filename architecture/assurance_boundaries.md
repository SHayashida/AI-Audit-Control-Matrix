# Assurance Boundaries

This note explains how the repository treats bounded assurance under incomplete observability.

## Core Position

An AI system can be meaningfully reviewable even when it is not fully observable. The relevant question is not whether perfect assurance is possible, but what level of assurance is supportable from the available evidence architecture.

## What Low-Observability Packages Can Support

Under low-observability conditions, a package may still support claims such as:

- the system has a defined scope and ownership structure
- approval decisions are visible and bounded
- material changes trigger review and targeted retesting
- recurring monitoring exists and can reopen assumptions
- known limits and residual uncertainties are explicitly recorded

These are limited but important claims.

## What Low-Observability Packages Usually Cannot Support Strongly

- exhaustive statements about user reliance in practice
- exhaustive statements about all harmful or low-quality outputs
- strong claims about external model behavior where vendor visibility is partial
- claims that repeated sampling is equivalent to comprehensive monitoring

Those should usually remain outside the assurance boundary unless richer evidence becomes available.

## Why Limited Assurance Is Still Useful

Limited assurance is useful because it changes vague governance rhetoric into a reviewable package with explicit boundaries. It allows a serious reader to distinguish:

- what has been evidenced,
- what has only been partially evidenced,
- and what remains too weakly observable for strong claims.

That is preferable to either false confidence or abandoning review entirely.

## Non-Claims

When observability is incomplete, non-claims should be stated plainly. Good non-claims often sound like:

- this package does not establish exhaustive behavioral coverage
- this package does not eliminate third-party opacity
- this package does not prove that users follow escalation guidance consistently
- this package supports limited internal assurance, not universal assurance

## How Assurance Quality Can Increase

Assurance quality can improve when the system gains:

- richer telemetry tied to reviewed assertions
- better logging of user pathways and escalation behavior
- clearer source-version and retirement controls
- stronger vendor-change visibility
- longer-run monitoring records that can be interpreted as a time series rather than as isolated snapshots

The repository should therefore be read as profile-sensitive. Different observability conditions justify different assurance ceilings.
