# AI skills

Independent portable skills for software development.

## What's Included

- [yagni](skills/yagni/SKILL.md) evaluates complexity and guides simplification.
- [plan-and-delegate](skills/plan-and-delegate/SKILL.md) plans and delegates implementation work.
- [code-health](skills/code-health/SKILL.md) identifies maintainability improvements.

The [AI software delivery workflow](workflows/README.md) guides work from idea through specification, planning, implementation, review, and documentation, with human approval at key stages.

## Install

From your project directory, install an individual skill from GitHub:

```powershell
npx skills add bdemarzo/ai-workflows --skill yagni
```

Replace `yagni` with `plan-and-delegate` or `code-health`. Add `--global` for a user-wide install, or repeat `--skill` to select multiple skills. Run `npx skills add bdemarzo/ai-workflows --list` to inspect available skills.

Run `python scripts/check_workflow_artifacts.py --root .` to check the catalog and workflow packages.
