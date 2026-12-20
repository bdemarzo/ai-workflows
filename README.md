# AI Workflows

Independent portable skills and workflows for using AI in software development.

## What's Included

### Skills

- [yagni](skills/yagni/SKILL.md) evaluates complexity and guides simplification.
- [plan-and-delegate](skills/plan-and-delegate/SKILL.md) plans and delegates implementation work.
- [code-health](skills/code-health/SKILL.md) identifies maintainability improvements.

From your project directory, install an individual skill from GitHub:

```powershell
npx skills add bdemarzo/ai-workflows --skill yagni
```

Replace `yagni` with `plan-and-delegate` or `code-health`. Add `--global` for a user-wide install, or repeat `--skill` to select multiple skills. Run `npx skills add bdemarzo/ai-workflows --list` to inspect available skills.

### Workflows

A [software delivery workflow](workflows/README.md) provides a coordinated workflow cycling between agents acting in different roles to scope and implement changes.
