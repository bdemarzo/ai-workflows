# Review Round Rules

Use this reference from review-stage skills when collecting reviewer input and writing official review rounds.

## Common Requirements

- derive `slug` from the workflow dossier
- preserve source artifacts; review rounds do not edit or overwrite them
- write the next review round to `./docs/workflows/{slug}/reviews/{phase}/round-XX.md`
- create a new zero-padded round file for each pass
- state the exact reviewed artifact paths in the review artifact
- link the immediately prior same-phase review round when one exists and summarize what changed since that round
- validate that each official reviewer matches the resolved role binding from `workflow-run`
- identify each reviewer with persona, concrete agent name, and display name when the runtime exposes one
- keep the reviewer roster explicit in the saved artifact
- omit empty boilerplate sections from the saved artifact when they would only say `None`

## Synthesized Output Only

Official review rounds are synthesized orchestrator outputs, not reviewer transcripts.

- merge overlapping findings across reviewers
- preserve only one-sentence reviewer synopses
- do not paste full reviewer reports, prompt text, chat excerpts, or rationale already captured in source artifacts
- do not repeat the same critique reviewer by reviewer
- preserve only disagreements that materially affect the recommendation, reroute, or user decision
- summarize validation or test concerns as actionable gaps instead of log transcripts
- keep saved rounds compact unless material findings require more
- record markdown-artifact handoff gaps as findings when they would block restartability

## Reviewer Input Budget

Ask each reviewer for:
- up to three consequential findings
- one explicit recommendation
- only the rationale needed to support that recommendation
- required artifact edits or unresolved blockers

For focused re-reviews, ask reviewers to inspect only the prior finding, current artifact or diff/evidence, and changed area.
