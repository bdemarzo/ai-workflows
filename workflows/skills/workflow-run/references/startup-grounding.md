# Startup And Grounding

Read this before starting a new workflow or when clarification, re-grounding, or baseline/delta discovery is needed.

## Startup

- treat startup as guided preflight, not as stage execution
- derive the slug, clarify goal/audience/constraints/success criteria whenever needed, and resolve role bindings
- classify the workflow ask before `idea-create` as one of: `new capability`, `enhancement to existing behavior`, `bug fix`, `refactor / technical change`, or `docs / process`
- when the prompt references existing product behavior, default to `enhancement to existing behavior` unless the user explicitly asks for a greenfield capability
- for enhancement, bug-fix, or refactor work, identify the existing surface, current behavior, desired delta, behavior to preserve, and any missing evidence before drafting source artifacts
- explain that the active session will orchestrate subagents through idea, spec, plan, implementation, implementation review, final review, and docs close-out
- explain that user approval is required after idea review resolution, spec review resolution, plan review resolution, implementation-review resolution, and final-review gap resolution plus docs close-out
- present one concise start confirmation before the first stage begins
- do not begin `idea-create` until the user confirms the startup summary

The startup confirmation should name the workflow ask, work type, slug, orchestrator, resolved core operators, required gates, and ask the user to reply `start` or provide changes.

## Grounding And Clarification

- ask questions whenever clarity is needed for correctness, scope, contract fidelity, or implementation safety
- do not defer material ambiguity simply to stay moving
- record resolved decisions and material clarifications in `run.md`
- for enhancement work, record a compact baseline/delta grounding before delegating `idea-create`: existing surface or workflow, observed current behavior, requested change, preserved behavior, and evidence source or unknowns
- treat repo markdown artifacts as authoritative and long chat history as convenience context only
- before each stage transition, re-read `run.md` and the source artifacts for the next stage
- after each user gate, reroute, or remediation loop, explicitly re-ground on the current markdown artifacts before making the next stage decision
- if chat context conflicts with repo markdown artifacts, prefer the artifacts and record the discrepancy in `run.md`
- if a Codex thread goal conflicts with repo markdown artifacts, update or ignore the thread goal and continue from the artifacts
- do not carry accepted decisions, constraints, or clarifications forward as chat-only context; write them into `run.md` or the relevant source artifact before relying on them
- do not duplicate the same accepted decision across every artifact; write it to the artifact that owns it and point other artifacts to that source when needed
- fold accepted review outcomes into the owning source artifact as current truth; remove superseded alternatives instead of appending revision history
