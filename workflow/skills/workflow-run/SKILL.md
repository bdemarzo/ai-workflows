---
name: workflow-run
description: Coordinate the full workflow from idea through close-out using the active session as orchestrator, subagents as operators and reviewers, and explicit user gates between major phases. Use when the user wants guided orchestration rather than a one-shot stage run.
---

# Workflow Run

Use this skill to coordinate the full workflow from a starting prompt. The active session is the orchestrator: it asks clarifying questions, delegates to official operator/reviewer subagents, consolidates outputs, manages user gates, and advances or reroutes from repo markdown artifacts.

Use these stage skills in order:
1. `idea-create`
2. `idea-review`
3. user gate
4. `spec-create`
5. `spec-review`
6. user gate
7. `plan-create`
8. `plan-review`
9. user gate
10. `implement-plan`
11. `implementation-review`
12. user gate
13. `final-review`
14. resolve final gaps with the user
15. docs close-out
16. final user approval and workflow closure

## Read References Only When Needed

- Use [assets/run-template.md](./assets/run-template.md) as the default `run.md` skeleton when creating a workflow dossier.
- Read [references/run-ledger.md](./references/run-ledger.md) only when creating or updating `run.md`, resuming a workflow, resolving a user gate, or handling a reroute/remediation loop.
- Read [references/startup-grounding.md](./references/startup-grounding.md) before starting a new workflow or when clarification/grounding is needed.
- Read [references/delegation-token-budget.md](./references/delegation-token-budget.md) before delegating to subagents, preparing review prompts, or operating under token pressure.
- Read [references/stage-transitions-reroutes.md](./references/stage-transitions-reroutes.md) before advancing, rerouting, remediating, closing/releasing subagents, or closing the workflow.
- Read [references/operator-recovery.md](./references/operator-recovery.md) only when an official operator appears stalled, blocked, or too slow to hand off.

## Core Contract

- agents define durable persona behavior; skills define stage procedure and artifact contract
- the active session is always the orchestrator
- operators and reviewers are always subagents
- operators own source-artifact drafting, accepted source-artifact revisions, implementation work, and implementation remediations for their phase
- reviewers provide findings and recommendations but do not own source artifacts
- the orchestrator owns clarifying questions, stage transitions, user gates, official review-round files, run-ledger updates, and reroute decisions
- if the runtime does not support subagents well enough to run this model, stop and tell the user instead of silently degrading into a different workflow

## Artifact Contract

- derive one canonical `slug` from the starting prompt and keep the workflow dossier under `./docs/workflows/{slug}/`
- treat `./docs/workflows/{slug}/run.md` as the source of truth for workflow state, artifact paths, role bindings, approvals, blockers, and resume context
- start `run.md` with the exact H1 `# Run - {slug}`
- keep fixed dossier file names: `idea.md`, `spec.md`, `plan.md`, and optional `execution.md`
- keep `run.md` as a compact restart ledger; never add `Validation Evidence`
- create new zero-padded review rounds under `reviews/{phase}/round-XX.md`; do not overwrite old rounds
- keep repo markdown artifacts sufficient for another operator or orchestrator to resume without chat history
- keep `idea.md`, `spec.md`, and `plan.md` as current-state source artifacts; use review rounds for decision trees, changed recommendations, rejected options, and reviewer disagreement

## Phase Ownership

- `idea-create`: operator `Product Strategist`; reviewers `Stakeholder Advocate`, `Product Designer` or `Domain Expert`, and `Skeptic`
- `spec-create`: operator `Product Manager`; reviewers `Software Architect`, `Stakeholder Advocate` or `Product Designer`, and `Skeptic`
- `plan-create`: operator `Software Architect`; reviewers `Software Architect`, `Software Engineer`, and `Skeptic`
- `implement-plan`: operator `Software Engineer`
- `implementation-review`: reviewers `Software Architect`, `Security Engineer`, and `QA Engineer`
- `final-review`: reviewers `Product Manager` or `Product Strategist`, `Software Architect`, and `QA Engineer`
- docs close-out (`docs-closeout` binding): operator `Documentation Maintainer`

Reviewer-count rules:
- idea, spec, and plan reviews always use exactly two substantive reviewers plus one skeptic
- implementation review always uses exactly software architecture, security, and QA

## Role Binding

- when a runtime-specific registry exists, resolve each stage to the assigned personas, default concrete agent names, and allowed substitutions
- record stage-to-persona and persona-to-agent bindings in `run.md`
- official operators and reviewers must be spawned as the resolved concrete persona agent, or an explicitly allowed substitute, before output is treated as official workflow work
- for Codex, use the registry `agent` value from `.codex/ai-workflows/role-registry.toml` as the spawned subagent `agent_type`
- for GitHub Copilot, use the registry `agent` value from `.github/ai-workflows/role-registry.toml` as the selected or invoked custom agent
- prompt text alone does not turn a generic/default agent into an official workflow persona
- generic helper agents may be used only for sidecar discovery or bounded support work; record them separately from official operator/reviewer rosters
- if a required concrete binding is missing and there is no valid substitute, stop and tell the user instead of silently inventing a replacement

## Minimal Execution Loop

1. Confirm the workflow ask, work type, slug, constraints, role bindings, and required gates before `idea-create`.
2. Create or update `run.md`; record artifact paths and role bindings.
3. Re-ground on `run.md` plus current source artifacts before delegating each phase.
4. Delegate the current create, review, implementation, or helper task with the standard delegation packet and exact artifact paths.
5. Verify the created or updated source artifact before launching review.
6. Delegate the formal review stage to the resolved reviewers.
7. Write the consolidated official review round.
8. Route accepted revisions or remediations back to the owning operator.
9. Verify the updated artifact or implementation diff, then update `run.md`.
10. Present the result to the user at the required gate.
11. After the user gate, record feedback, write accepted changes into repo markdown artifacts, re-ground, and advance or reroute.
12. Close or release completed stage-specific subagents after their outputs are captured; spawn fresh subagents for the next stage from the role registry.
13. Before docs close-out, run a drift sweep across current artifacts and latest reviews.
14. Verify docs close-out, re-ground on final markdown artifacts, ask for final approval, and close the workflow.

Finish the workflow with final artifact paths, final workflow status, relevant operator/reviewer outcome, material assumptions, and any blockers or follow-up work that prevented full closure.
