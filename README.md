# ai-workflows

Unified AI work catalog for reusable portable skills, guided workflow-stage skills, optional runtime adapters, and plugin/marketplace package templates.

One part of the catalog is a guided product and engineering workflow where the active AI session is the orchestrator and subagents act as operators and reviewers. It moves through idea, spec, plan, implementation, implementation review, final review, and docs close-out with explicit user gates between major phases.

## What Ships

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

Saved review rounds should be concise and findings-first:

- keep reviewer rosters visible
- record concrete agent id and display name when the runtime exposes them
- keep reviewer inputs to up to three consequential findings, one recommendation, and only necessary rationale
- preserve one-sentence reviewer synopses without transcript-style detail
- merge overlapping findings
- omit empty boilerplate sections such as `Meaningful Disagreements`, `Suggested Revisions`, or `Outstanding Dissent`
- keep review rounds compact unless material findings require more
- for focused re-reviews, inspect only the prior finding, current artifact, and changed area
- record markdown-artifact handoff gaps as findings when they would block restartability
- for enhancement work, record greenfield drift, missing baseline evidence, mixed current/changed/preserved behavior, or acceptance criteria that miss the actual delta as findings
- for plan reviews, record loose task-list steps, broken intermediate states, or missing per-milestone build/test checks as findings
- use review rounds for meaningful decision trees, rejected options, and changes since the prior round; do not copy that history into the source artifacts after a decision is accepted

Before docs close-out, run a drift sweep across the idea, spec, plan, execution evidence when present, and latest review rounds. Fix stale wording where later accepted decisions superseded earlier artifact language.

## Runtime Adapters

The portable workflow contract lives in `workflow/skills/`; independent skill packages live in `skills/`. Runtime adapter source files live under `adapters/` so this repository does not accidentally behave like an already-installed Codex or Copilot target. The installer is responsible for writing real runtime directories such as `.codex/`, `.agents/`, and `.github/` into a target repository or user profile.

Registry `allowed_substitutions` entries are persona labels; paired `allowed_substitution_agents` entries are the concrete runtime agent IDs to use when that substitution is selected.

### Codex

Codex adapter source:

- `adapters/codex/agents/`: concrete persona agent definitions
- `adapters/codex/role-registry.toml`: stage-to-persona-to-agent bindings
- `adapters/codex/config.toml`: subagent runtime settings
- `adapters/codex/skill-metadata/`: optional Codex app metadata overlaid onto installed skills

Codex project-scope install destinations:

- target `.agents/skills/ai-workflows-*`: default repo-local Codex skill install location
- user `~/.codex/agents/ai-workflows-*.toml`: persona agent definitions required by Codex agent discovery
- target `.codex/ai-workflows/role-registry.toml` and `.codex/ai-workflows/config.toml`: runtime binding/config
- target `.codex/ai-workflows/manifest.json`: managed install manifest for upgrade and uninstall

Codex user-scope install destinations:

- user `~/.agents/skills/ai-workflows-*`: default user Codex skill install location
- user `~/.codex/agents/ai-workflows-*.toml`: persona agent definitions
- user `~/.codex/ai-workflows/role-registry.toml` and `~/.codex/ai-workflows/config.toml`: runtime binding/config
- user `~/.codex/ai-workflows/manifest.json`: managed install manifest for upgrade and uninstall

Official Codex workflow delegation must use the concrete `agent` value resolved from `.codex/ai-workflows/role-registry.toml`. Generic helpers such as `worker`, `explorer`, or `default` may support sidecar discovery, but prompt text alone does not make them official workflow operators or reviewers.

Codex persona agents generally inherit the current session model so newer models such as GPT-5.5 are used when selected and available. The documentation maintainer remains pinned to a smaller model for concise docs work.

Current Codex runtime note: Codex agent discovery requires persona agents under `~/.codex/agents`, so the Codex installer always writes agent definitions there. Project scope remains the default for skills, role registry, config, and manifest so the workflow package can still travel with the target repository.

Optional Codex approval review setting:

```toml
approval_policy = "on-request"
approvals_reviewer = "auto_review"
```

This pre-reviews eligible approval prompts when supported, but it does not replace workflow product/user gates. Teams may also configure Codex hooks to run `python scripts/check_workflow_artifacts.py --root .`; hooks are not enabled by default.

### GitHub Copilot

Copilot adapter source:

- `adapters/copilot/agents/*.agent.md`: concrete Copilot custom agent profiles for workflow personas
- `adapters/copilot/role-registry.toml`: stage-to-persona-to-agent bindings
- `adapters/copilot/config.toml`: runtime orchestration settings
- `adapters/copilot/copilot-instructions.md`: concise repository instructions for Copilot

Copilot project-scope install destinations:

- target `.github/skills/ai-workflows-*`: installed copies of canonical skill packages from `skills/`
- target `.github/agents/ai-workflows-*.agent.md`: concrete Copilot custom agent profiles
- target `.github/ai-workflows/role-registry.toml` and `.github/ai-workflows/config.toml`: project runtime binding/config
- target `.github/ai-workflows/copilot-instructions.md`: library Copilot instructions for teams to include or inspect
- target `.github/ai-workflows/manifest.json`: managed install manifest for upgrade and uninstall

Copilot user-scope install destinations:

- user `~/.github/skills/ai-workflows-*`: installed copies of canonical skill packages from `skills/`
- user `~/.github/agents/ai-workflows-*.agent.md`: concrete Copilot custom agent profiles
- user `~/.github/ai-workflows/role-registry.toml` and `~/.github/ai-workflows/config.toml`: runtime binding/config
- user `~/.github/ai-workflows/copilot-instructions.md`: library Copilot instructions for teams to include or inspect
- user `~/.github/ai-workflows/manifest.json`: managed install manifest for upgrade and uninstall

Official Copilot workflow delegation must use the concrete `agent` value resolved from `.github/ai-workflows/role-registry.toml`. The Copilot adapter defaults to project-local skill and custom-agent locations so it can travel with the target repository.

### Codex Plugin Templates

Plugin packaging source lives under `packages/codex-plugin/`, and local marketplace source lives under `marketplaces/codex-local/`. These are source templates, not active root-level Codex plugin installation files. Build or copy them into an actual marketplace root when testing plugin installation.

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

Manual install is also supported:

| Runtime | Project scope | User scope |
| --- | --- | --- |
| Codex | copy skills as `.agents/skills/ai-workflows-*`, overlay `adapters/codex/skill-metadata/`, copy agents as `~/.codex/agents/ai-workflows-*`, and copy config/registry/manifest into `.codex/ai-workflows/` | copy skills under `~/.agents/skills/` and agents/config/registry/manifest under `~/.codex/` |
| Copilot | copy skills as `.github/skills/ai-workflows-*`, agents as `.github/agents/ai-workflows-*`, and config/registry/instructions/manifest into `.github/ai-workflows/` | same layout under `~/.github/` |

For legacy Codex skill discovery, use `.codex/skills/` under the selected scope root instead of `.agents/skills/`.

To test this package as a local Codex plugin, build or copy the plugin template from `packages/codex-plugin/ai-workflows/` into an actual marketplace root that matches `marketplaces/codex-local/marketplace.json`. Do not add root-level `.codex-plugin/` or `.agents/plugins/` files to this source repository.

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
