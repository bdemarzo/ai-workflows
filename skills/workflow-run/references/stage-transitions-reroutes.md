# Stage Transitions And Reroutes

Read this before advancing stages, rerouting, remediating, closing/releasing subagents, or closing the workflow.

## Stage Transitions

- before each stage transition, re-ground on `run.md` and the source artifacts for the next stage
- do not advance when repo markdown artifacts are insufficient for the next stage to continue without chat history
- do not advance when accepted user feedback or accepted review outcomes still live only in chat context
- after a subagent's output has been captured in the relevant markdown artifact, close or release that subagent when the runtime supports it
- do not keep completed reviewers or operators alive across user gates unless they are actively needed for the next delegated task
- at each new stage, spawn fresh official subagents from the resolved role registry
- keep prior-stage subagents only for active bounded work that remains inside the current stage and does not block stage transition

## Advancement Rules

- do not advance from idea until the idea is specific enough to support spec creation
- do not advance from spec until the contract is specific enough to support planning
- do not advance from plan until the implementation approach is specific enough to support engineering execution
- do not leave implementation review until architecture, security, and QA all recommend proceeding
- do not close the workflow until final-review gaps are resolved, required repo documentation is updated, and the user gives final approval
- prefer revising the current phase over advancing with unresolved material defects

## Reroute Rules

- if a later phase exposes an earlier-phase contract problem, reroute to the earliest broken phase
- if implementation reveals a needed contract change, update the spec before resuming implementation
- if implementation review fails, rerun `implement-plan` and then rerun `implementation-review`
- if final review finds fidelity gaps, route fixes back to the operator who owns the affected work
- after any reroute, remediation cycle, or direction-changing user feedback, update the relevant repo markdown artifacts before delegating more work
- if later accepted decisions make earlier artifacts stale, route a concise correction to that artifact's owning operator before closure

## Close-Out

- before docs close-out, run a drift sweep across `idea.md`, `spec.md`, `plan.md`, `execution.md` when present, and latest reviews to catch stale wording after later decisions
- source artifacts should show the official current state, while review rounds preserve history
- delegate docs close-out to the documentation maintainer
- verify docs close-out, re-ground on final markdown artifacts, ask for final approval, and close the workflow
