# AI software delivery workflow

A guided process for turning an idea or requested change into reviewed software. Specialized AI agents draft, implement, and review each stage, while a human approves key decisions and the active session orchestrates the work.

From a target repository, install the workflow and its runtime adapter with:

```powershell
python C:\path\to\ai-workflows\workflows\install.py --runtime codex
```

Use `--runtime copilot` for GitHub Copilot, `--global` for a user-wide install, or `--uninstall` to remove the workflow. Run `python C:\path\to\ai-workflows\workflows\install.py --help` for options.

## Core Model

- The active session is always the orchestrator.
- Operators and reviewers are always subagents.
- Agents define durable persona behavior.
- Skills define stage procedure, inputs, outputs, and artifact boundaries.
- Operators own source artifacts, accepted revisions, implementation work, and remediation work.
- Reviewers provide findings and recommendations; they do not own source artifacts.
- The orchestrator writes official consolidated review rounds and owns stage advancement.
- At each stage transition, close or release stage-specific subagents after their outputs are captured in repo markdown artifacts, then spawn fresh subagents for the next stage from the role registry.
- Do not carry prior-stage subagents into a new stage except for active bounded work that remains inside the current stage and does not block stage transition.
- Every operator, reviewer, and helper subagent must be delegated with the standard packet: `Task`, `Persona/lens`, `Read first`, `Scope`, `Return only`, and `Token budget`.
- If an official operator appears stalled, the orchestrator asks that subagent for progress before changing ownership.
- User approval is required after idea review resolution, spec review resolution, plan review resolution, implementation-review resolution, and final-review gap resolution plus docs close-out.

## Workflow

Canonical phase order:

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

`workflow-run` is the orchestrator, not a stage.

At startup, the orchestrator classifies the work as `new capability`, `enhancement to existing behavior`, `bug fix`, `refactor / technical change`, or `docs / process`. Prompts that reference existing functionality default to enhancement work unless the user explicitly asks for a greenfield capability. Enhancement, bug-fix, and refactor workflows must ground the existing surface, current behavior, requested delta, preserved behavior, and evidence or unknowns before source artifacts are drafted.

## Stage Ownership

| Stage | Operator | Reviewers |
| --- | --- | --- |
| `idea-create` / `idea-review` | Product Strategist | Stakeholder Advocate, Product Designer or Domain Expert, Skeptic |
| `spec-create` / `spec-review` | Product Manager | Software Architect, Stakeholder Advocate or Product Designer, Skeptic |
| `plan-create` / `plan-review` | Software Architect | Software Architect, Software Engineer, Skeptic |
| `implement-plan` | Software Engineer | n/a |
| `implementation-review` | n/a | Software Architect, Security Engineer, QA Engineer |
| `final-review` | Orchestrator synthesis | Product Manager or Product Strategist, Software Architect, QA Engineer |
| docs close-out (`docs-closeout` binding) | Documentation Maintainer | n/a |

For `idea`, `spec`, and `plan`, reviews use exactly two substantive reviewers plus one skeptic. `implementation-review` always uses architecture, security, and QA / product correctness.

## Workflow Dossier

Each workflow lives under one dossier:

```text
docs/workflows/{slug}/
  run.md
  idea.md
  spec.md
  plan.md
  execution.md
  reviews/
    idea/round-01.md
    spec/round-01.md
    plan/round-01.md
    implementation/round-01.md
    final/round-01.md
```

Create a new zero-padded review round for each pass. Do not overwrite older review files.

Source artifacts use slugged H1 titles:

- `# Run - {slug}`
- `# Idea - {slug}`
- `# Spec - {slug}`
- `# Plan - {slug}`
- `# Execution - {slug}` when `execution.md` is used

## Artifact Ownership

- `run.md` is the compact restart ledger. Use current-state summaries instead of chronology, and do not add `Validation Evidence`.
- `idea.md` owns the current opportunity, value, risks, and intentionally deferred questions.
- `spec.md` owns the current user-visible contract, acceptance behavior, privacy/business rules, and scope boundaries.
- `plan.md` owns the current implementation decisions, sequencing, interfaces, validation plan, idempotence, and recovery. Each implementation step should be a concrete milestone that leaves the codebase buildable and testable before the next step begins.
- `execution.md` owns concise implementation evidence, checks run, changed areas, remediation history, and deviations during multi-step work.
- Review rounds own reviewer findings, recommendations, brief reviewer synopses, decision branches, and what changed between rounds.

The repo markdown artifacts must be sufficient for another operator or orchestrator to resume without chat history. Accepted decisions and review outcomes should be folded into the owning source artifact as the official current state before later work depends on them. Do not preserve stale alternatives, dated revision history, or superseded rationale in `idea.md`, `spec.md`, or `plan.md`; that history belongs in review rounds, `run.md` decision pointers, or `execution.md` evidence when relevant.

Source artifacts should be decision-complete, not explanation-complete. Omit any section that does not carry a current decision, material uncertainty, validation expectation, recovery note, or blocker. Before saving `idea.md`, `spec.md`, or `plan.md`, delete placeholder or `None` / `TBD` filler, merge overlapping bullets, remove repeated rationale from prior artifacts, and keep only the shortest context needed for the next human or operator decision.

For enhancement work, source artifacts should be delta-first. `idea.md` should distinguish existing baseline, desired change, preserved behavior, and value of the delta. `spec.md` should define current behavior, changed behavior, preserved behavior, and acceptance for both the change and regression protection. Do not describe existing functionality as if it is newly proposed.

## Stalled Operator Recovery

When an official operator subagent appears stalled, blocked, or materially slower than expected, the orchestrator first asks the subagent for a bounded progress report. If the operator is unresponsive or cannot provide a useful handoff, the orchestrator asks the user whether to wait and check again, replace the operator, take over directly, or follow custom direction. The decision, cleanup, substitution, takeover, and implementation evidence state are recorded in `run.md` and `execution.md` when applicable.

## Review Output Rules

Review rounds are concise and findings-first. Record the reviewer roster, concrete agent identities when available, each reviewer's synopsis, actionable findings, meaningful disagreements, and the recommendation. Merge overlapping findings and omit empty sections. Focus re-reviews on the prior finding and changed area. Record handoff gaps, missing baseline evidence, and milestones that cannot be independently validated as findings.

Before docs close-out, check the source artifacts and latest review rounds for wording superseded by accepted decisions.

## Runtime Adapters

The workflow uses the concrete agent bindings in the selected runtime's role registry. Adapters contain persona definitions and runtime configuration, while workflow procedures live in `workflows/skills/`. Codex discovers persona agents under `~/.codex/agents`, including for project-scope installs. Copilot installs its custom agents under `.github/agents/` in the selected scope.

The Codex plugin and marketplace files are templates under `workflows/packages/codex-plugin/` and `workflows/marketplaces/codex-local/`. Copy them into an actual marketplace root when testing a plugin installation.

