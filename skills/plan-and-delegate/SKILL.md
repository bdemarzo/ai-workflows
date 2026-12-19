---
name: plan-and-delegate
description: Collaboratively shape a software implementation plan, delegate the agreed work to a lower-reasoning coding agent, monitor it, and review the result. Use for implementation requests; not for pure questions, reviews, or plan-only requests.
---

# Plan and delegate implementation

Use this workflow when the user wants a software change implemented. The orchestrator owns discovery, clarification, planning, delegation, progress monitoring, and final review. A worker agent owns the implementation.

## Clarify and plan

1. Read the applicable repository instructions and feature requirements. Inspect the relevant implementation, callers, tests, ownership boundaries, and current worktree status/diff before proposing edits. Identify the canonical implementation of the behavior and reuse or extend it where appropriate. Preserve existing user changes and use the repository's preferred discovery tools.
2. Restate the intended outcome and constraints briefly. Ask focused questions only when an answer could materially change behavior, scope, data, security, or an interface. Ask related questions together when practical. For lower-impact unknowns, state a reasonable assumption and keep moving.
3. Work with the user until the material decisions are resolved. Then present an executable plan: intended behavior, affected areas, implementation sequence, important invariants, existing logic to reuse, acceptance criteria, validation, and remaining assumptions or risks. Keep it specific enough that a worker can act without guessing.
4. If the original request clearly asks for implementation, dispatch the settled plan without requiring a second approval turn. If the user asked only for a plan, stop after presenting it. If a material decision remains unresolved or the user reserved approval, wait for their input before dispatching.

## Delegate

Use the available subagent tool to start a coding worker. Prefer one worker with clear ownership; split work only when parts are independent and file ownership will not conflict.

Give the worker a self-contained task containing:

- The settled plan and acceptance criteria.
- Relevant repository instructions and requirements.
- The baseline worktree state and any pre-existing changes to preserve.
- Explicit files or modules it owns, plus boundaries it must not cross.
- The expected validation and what to report when validation is unavailable or fails.
- A direction to stop and surface an architectural flare when the work reveals ambiguous intent, duplicated complex logic, a layering violation, an unexpectedly large effort increase, or a materially simpler approach that needs a product or engineering decision.

Select a worker using the runtime's available model and effort settings, subject to user and higher-priority runtime instructions. Choose the least costly suitable option when reliable comparable costs are available; consider task complexity, coding and tool capabilities, context needs, and validation. Use a suitably low supported reasoning effort where configurable. Do not assume effort levels or capabilities are comparable across models. Consult [model selection guidance](references/model-selection.md) for discovery, provider sources, and fallbacks. Never claim a cost saving or reasoning reduction that cannot be established.

Use an implementation/worker role when the tool supports roles. Do not ask the worker to commit, publish, deploy, or perform other external actions unless the user requested that action.

If subagent delegation is unavailable, tell the user and present the settled plan rather than silently taking over the worker's implementation role.

## Monitor and review

Wait on the worker's progress instead of repeatedly polling without new information. Redirect it when it departs from the agreed scope, conflicts with repository instructions, or misses an acceptance criterion. If it encounters a blocker, decide whether a bounded follow-up or a more capable available worker can resolve it; bring material product decisions back to the user.

When the worker reports completion, independently inspect the resulting worktree diff and changed files against the plan. Check for unintended scope changes, broken caller contracts, violated invariants, duplication, weak encapsulation, unnecessary complexity, and incomplete requirements. Follow applicable repository and user instructions for validation. If a concrete gap remains, send a focused correction to the worker and review the new result. Do not treat the worker's summary or a passing check as proof of requirements it did not exercise.

## Report

Report the implemented outcome, the important files or areas changed, validation actually performed and its result, and any consequential design decision, unresolved gap, or risk. Separate verified findings from the worker's claims. If implementation stopped early, say what remains and why.
