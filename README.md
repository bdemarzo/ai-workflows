# AI skills

Independent portable skills for software development.

## What's Included

- [yagni](skills/yagni/SKILL.md) evaluates complexity and guides simplification.
- [plan-and-delegate](skills/plan-and-delegate/SKILL.md) plans and delegates implementation work.
- [code-health](skills/code-health/SKILL.md) identifies maintainability improvements.

The [coordinated workflow](workflows/README.md) provides a separate guided product and engineering process with runtime adapters.

## Install

From your project directory, install an individual skill from GitHub:

```powershell
npx skills add bdemarzo/ai-workflows --skill yagni
```

Replace `yagni` with `plan-and-delegate` or `code-health`. Add `--global` for a user-wide install, or repeat `--skill` to select multiple skills. Run `npx skills add bdemarzo/ai-workflows --list` to inspect available skills.

Run `python scripts/check_workflow_artifacts.py --root .` to check the catalog and workflow packages.
