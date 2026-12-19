# AI skills

Independent portable skills for software development.

## What's Included

- [yagni](skills/yagni/SKILL.md) evaluates complexity and guides simplification.
- [plan-and-delegate](skills/plan-and-delegate/SKILL.md) plans and delegates implementation work.
- [code-health](skills/code-health/SKILL.md) identifies maintainability improvements.

The [coordinated workflow](workflows/README.md) provides a separate guided product and engineering process with runtime adapters.

## Install

From the target repository, install all three skills for Codex or Copilot:

```powershell
python C:\path\to\ai-workflows\install.py --runtime codex
python C:\path\to\ai-workflows\install.py --runtime copilot
```

Select individual skills by repeating `--skill`, for example `--skill yagni --skill code-health`. Skills install without workflow adapters. Add `--scope user` for a user-wide install, `--dry-run` to preview, or `--uninstall` to remove the selected skills. Installed names use the `ai-workflows-` prefix by default. Run `python install.py --help` for additional options.

Run `python scripts/check_workflow_artifacts.py --root .` to check the catalog and workflow packages.
