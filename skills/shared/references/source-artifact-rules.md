# Source Artifact Rules

Use this reference from create-stage skills when drafting or revising `idea.md`, `spec.md`, or `plan.md`.

## Common Requirements

- derive `slug` from the prompt, workflow dossier, or source artifact
- preserve the dossier slug unless the workflow intentionally splits into a new dossier
- update the existing source artifact in place rather than creating duplicates
- keep the source artifact self-contained enough for the next stage to proceed without chat history
- keep source artifacts current-state, not revision history
- fold accepted user feedback and accepted review outcomes into the owning source artifact
- replace superseded wording instead of appending dated rationale
- keep permanent artifacts concise and skimmable by default
- include local tracking sections only when they carry signal
- do not review or approve your own work

## Boundaries

- `idea.md` owns opportunity, expected value, high-level direction, material risks, and deferred questions
- `spec.md` owns exact user-visible behavior, scope boundaries, privacy/business rules, edge cases, and observable acceptance
- `plan.md` owns engineering decisions, sequencing, interfaces, validation, idempotence, recovery, and implementation control
- `execution.md` owns implementation evidence, checks run, changed areas, remediation history, and deviations after implementation starts

## Compression Pass

Before finalizing a source artifact:
- delete sections that carry no decision, material uncertainty, validation expectation, recovery note, or blocker
- remove placeholders and weak `None` / `TBD` style content
- merge overlapping bullets
- remove stale alternatives, duplicated rationale, repeated examples, and superseded wording
- keep only the shortest rationale needed for the next human or operator decision
- move chronology, transcripts, checks already run, and implementation evidence out of source artifacts
