---
name: code-health
description: Assess an existing codebase or selected subsystem for maintainability, unnecessary complexity, duplicated logic, and architectural erosion. Use when the user wants prioritized improvement opportunities rather than feature implementation.
---

# Code health

Inspect the requested codebase area and identify concrete opportunities to make future changes safer and easier. Work from repository instructions, the current implementation, tests, and callers before drawing conclusions.

## Focus

- duplicated business rules, state, and complex algorithms
- unnecessary abstractions, indirection, configuration, and compatibility paths
- unclear ownership, leaky boundaries, and weak encapsulation
- dead code, obsolete dependencies, and inconsistent patterns
- places where a small current change is likely to create repeated future work

## Method

1. Establish the requested boundary and the current implementation path. Trace relevant callers and tests.
2. Prefer evidence over generalized style advice. Do not report a concern without a concrete location and a credible simpler alternative.
3. Prioritize findings by maintenance cost, correctness risk, and the practical cost of remediation. Keep routine style observations out of the report.
4. Recommend the smallest coherent improvement. Respect current requirements, compatibility, security, and repository conventions.
5. Do not change code unless the user explicitly asks to implement a selected improvement.

## Response

State a brief health assessment, then up to five prioritized findings. Each finding includes the affected area, the observed problem, the recommended change, and the main tradeoff or validation needed. State when no material improvement is supported by the evidence.

Use existing project documentation for context. Persist a backlog or code-health artifact only when the user requests it.
