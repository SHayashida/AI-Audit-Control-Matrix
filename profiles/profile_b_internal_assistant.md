# Profile Positioning

The internal generative AI assistant worked example should be read as a `Profile B: Low-Observability / Startup-Constrained` implementation.

## Why This Positioning Is Appropriate

The example includes meaningful controls, approval records, repeated monitoring, targeted retesting, and explicit residual-risk logic. At the same time, it does not rely on rich telemetry, exhaustive behavioral logging, or strong third-party transparency. That makes it a good example of a bounded but still serious auditability package under low-observability conditions.

## What This Example Demonstrates

- auditability can still be structured even when telemetry is partial
- approval, testing, monitoring, and change review can be separated cleanly
- retrieval governance and user-boundary artifacts matter in ordinary internal AI systems
- repeated monitoring and targeted retesting can keep evidence live over time

## What This Example Does Not Yet Demonstrate

- rich behavioral telemetry tied directly to user reliance
- strong vendor-level transparency over external model changes
- high-granularity rollback or release instrumentation
- Profile A-style direct observation of more of the operating environment

## How Richer Observability Would Change The Evidence Model

Under a higher-observability implementation profile, the package would likely include:

- richer telemetry linked to reviewed assertions,
- stronger release and rollback evidence,
- more direct evidence of user pathways and exception handling in practice,
- and deeper time-series monitoring beyond sampled review.

That would strengthen some assurance claims, but it would not eliminate the need for approval logic, residual-risk notes, or explicit assurance boundaries.
