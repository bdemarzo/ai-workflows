# Delegation And Token Budget

Read this before delegating to subagents, preparing review prompts, handling focused re-reviews, or operating under token/host pressure.

## Delegation

- every operator, reviewer, and helper subagent prompt must use the standard delegation packet below
- delegate with exact artifact paths, the assigned persona/lens, and the specific decision or artifact needed next
- instruct subagents to read named markdown artifacts first and treat them as primary context
- delegate with artifact paths instead of pasted artifact contents whenever files are available in the workspace
- do not include long chat-history summaries when `run.md` and source artifacts contain the needed context
- ask subagents to return only decisions, findings, edits made, and unresolved blockers
- prohibit long restatements of artifacts, chat history, reviewer transcripts, or rationale already captured in source artifacts
- for focused re-reviews, ask reviewers to inspect only the prior finding, current artifact, and changed area
- idea, spec, and plan reviews should normally inspect only `run.md` plus the relevant workflow artifacts
- for enhancement, bug-fix, or refactor work, allow narrow pre-spec discovery of named docs, routes, UI surfaces, tests, files, symbols, or prior artifacts needed to establish current behavior
- codebase inspection should otherwise be targeted and usually reserved for implementation, implementation-review, final-review fidelity checks, or a specific blocking question
- generic helper agents may be used only for narrow blocking questions with named paths, symbols, or terms

## Context Budget

- start with the required operator or reviewer set for the current phase
- do not spawn sidecar agents unless a specific blocker or unknown must be resolved
- if token or host pressure is high, run reviewers sequentially and avoid optional sidecars
- expand the reviewer or helper set only when the added agent has a distinct question that materially affects the next gate
- keep saved review rounds compact unless material findings require more
- keep source artifacts concise by omitting empty sections, stale alternatives, repeated rationale, and history that belongs in review rounds
- before saving `idea.md`, `spec.md`, or `plan.md`, run a compression pass: delete sections with no decision signal, merge duplicate bullets, remove placeholders and `None` / `TBD` filler, and keep only the shortest rationale needed for the next human decision

## Delegation Packet

Use this compact shape when prompting operators, reviewers, or helpers. Do not delegate official workflow work without it.

```md
Task:
Persona/lens:
Read first:
Scope:
Return only:
Token budget:
```

Field requirements:
- `Task`: the concrete artifact, review, implementation, remediation, or support question
- `Persona/lens`: the resolved official persona and concrete agent, or helper role when not official
- `Read first`: exact repo artifact paths or narrow file/symbol references; avoid pasted artifact bodies when files are available
- `Scope`: what is in bounds and what must not be scanned or changed
- `Return only`: allowed output shape, usually decisions, findings, edits made, and unresolved blockers
- `Token budget`: concise word or bullet budget appropriate to the stage

Recommended defaults:
- operator source-artifact draft or revision: concise artifact, no process narrative
- reviewer response: up to three consequential findings, one recommendation, and only necessary rationale
- focused re-review: prior finding, changed area, current recommendation, and unresolved blocker only
- helper sidecar: answer the narrow question only; no broad scan unless requested
