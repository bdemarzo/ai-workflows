# ai-workflows

Unified AI work catalog for reusable portable skills, guided workflow-stage skills, optional runtime adapters, and plugin/marketplace package templates.

One part of the catalog is a guided product and engineering workflow where the active AI session is the orchestrator and subagents act as operators and reviewers. It moves through idea, spec, plan, implementation, implementation review, final review, and docs close-out with explicit user gates between major phases.

## What's Included

### Independent skills

- `yagni`: evaluates whether complexity is justified and guides simplification.
- `plan-and-delegate`: orchestrates planning and delegation for implementation work.
- `code-health`: assesses codebases for evidence-based maintainability improvements.

These skills are standalone packages in `skills/`. They are not workflow stages or role-registry entries, and can be installed individually.

### Workflow-stage skills

- `workflow-run`: orchestrates the full workflow.
- Create-stage skills:
  - `idea-create`
  - `spec-create`
  - `plan-create`
  - `implement-plan`
- Review-stage skills:
  - `idea-review`
  - `spec-review`
  - `plan-review`
  - `implementation-review`
  - `final-review`
- `skeptical-review`: optional manual pressure-test outside the main workflow.

Workflow skills live together in `workflow/skills/`. Their phase order, stage names, registry bindings, and runtime adapter behavior remain the contract described below.

### Runtime adapters

- `adapters/codex/`: source files for the optional Codex adapter.
- `adapters/copilot/`: source files for the optional GitHub Copilot adapter.

### Package templates

- `packages/codex-plugin/` and `marketplaces/codex-local/`: source templates for Codex plugin packaging and local marketplace metadata.

### Repository tooling

- `scripts/check_workflow_artifacts.py`: lightweight consistency checker for skill packages and concise workflow dossiers.

## Install

From a target repository root:

```powershell
python C:\path\to\ai-workflows\install.py --runtime codex
python C:\path\to\ai-workflows\install.py --runtime copilot
```

Install independent skills without the workflow bundle or runtime adapter:

```powershell
python C:\path\to\ai-workflows\install.py --runtime codex --skill yagni
python C:\path\to\ai-workflows\install.py --runtime copilot --skill plan-and-delegate --skill code-health
```

By default, installation deploys the coordinated workflow bundle and its runtime adapter. For Codex, this installs:

- namespaced skill packages into `.agents/skills/ai-workflows-*`
- namespaced persona agents into `~/.codex/agents/ai-workflows-*`
- role registry, runtime config, and manifest into `.codex/ai-workflows/`

For Copilot, this installs:

- namespaced skill packages into `.github/skills/ai-workflows-*`
- namespaced custom agent profiles into `.github/agents/ai-workflows-*`
- role registry, runtime config, library instructions, and manifest into `.github/ai-workflows/`

Useful installer options:

- `--runtime codex`: install the Codex adapter
- `--runtime copilot`: install the GitHub Copilot adapter
- `--scope project`: install into the target repository; this is the default
- `--scope user`: install into the current user's profile for the selected runtime
- `--dry-run`: show planned changes without writing files
- `--force`: compatibility option; installs overwrite ai-workflows target files by default
- `--legacy-codex-skills`: for Codex only, install skills to `.codex/skills` for project scope or `~/.codex/skills` for user scope
- `--namespace <name>`: prefix deployed skills and agents; defaults to `ai-workflows`
- `--legacy-names`: preserve the older flat deployed names instead of namespace-prefixed names
- `--uninstall`: remove files recorded in the selected runtime/scope manifest
- `--skill <name>`: install or uninstall an independent skill. Repeat for `yagni`, `plan-and-delegate`, and `code-health`. A standalone selection never installs an adapter.
- `--no-adapter`: install only skills
- `--no-skills`: install only the adapter
- `--target <path>`: install into a specific existing directory

By default, installed files are namespace-prefixed so they are easy to distinguish from project-local skills and agents. The installer rewrites deployed skill frontmatter, deployed agent names, and the installed role registry so official bindings point at the namespaced agents. It writes one manifest under the runtime's `ai-workflows` directory and retains entries for independently selected packages across workflow bundle upgrades. `--uninstall` without `--skill` removes the workflow bundle while preserving independent skills. `--uninstall --skill <name>` removes only the selected independent skill. For Codex project-scope installs, the manifest may include absolute managed entries under `~/.codex/agents` because Codex discovers agents from the user profile.

For manual installation, copy the desired skill folders into the runtime's skill directory. Workflow installations also require the corresponding adapter agents, registry, and configuration. Run `python install.py --help` for all installer options.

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

The workflow uses the concrete agent bindings in the selected runtime's role registry. Adapters contain persona definitions and runtime configuration, while workflow procedures live in `workflow/skills/`. Codex discovers persona agents under `~/.codex/agents`, including for project-scope installs. Copilot installs its custom agents under `.github/agents/` in the selected scope.

The Codex plugin and marketplace files are templates under `packages/codex-plugin/` and `marketplaces/codex-local/`. Copy them into an actual marketplace root when testing a plugin installation.

## Consistency Checker

Run the checker from this repository root:

```powershell
python scripts/check_workflow_artifacts.py --root .
```

Check a workflow dossier:

```powershell
python scripts/check_workflow_artifacts.py --root . --dossier C:\path\to\repo\docs\workflows\my-slug --stale-term per-band
```

The checker fails on structural errors such as missing skill files, mismatched skill names, invalid plugin templates, adapter registries that reference missing agents, Copilot custom agents with missing frontmatter, or invalid artifact H1s. It reports warnings for source-artifact history sections, forbidden `run.md` sections, missing latest-review references, template placeholders, excessive section counts, weak empty/TBD-style sections, and configured stale terms.

## Repository Layout

- `skills/`: canonical independent portable skill packages
- `workflow/skills/`: canonical coordinated workflow skill packages
- `adapters/`: optional runtime adapter source files
- `packages/`: optional package source templates
- `marketplaces/`: optional marketplace source templates
- `scripts/`: lightweight repository and workflow checks
- `README.md`: human-facing workflow overview and install guidance
