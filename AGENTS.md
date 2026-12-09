# Template repository

This repository maintains a Cookiecutter template for Python data science projects.
Read [README.md](README.md) for usage and root development checks.

## Scope and layout

- Edit `{{cookiecutter.project_name}}/` to change generated projects. Its `AGENTS.md`
  describes generated-project conventions; it is not the root development guide.
- Use `cookiecutter.json` for template inputs and pinned tool versions, `hooks/` for
  generation hooks, and `tests/` for template-generation regression tests.
- Keep root tooling separate from generated-project tooling. Run root checks from
  this directory, not the template directory.

## Commands and validation

- Use Python 3.12+ and `uv`. Install root dependencies with `uv sync`.
- Run `uv run ruff check tests`.
- Run `uv run pytest tests/test_template_generation.py` against the final changes.
- For changes to conditional template content, generate projects in a temporary
  directory and check the affected frontend, database and visibility combinations.
- Validate rendered output, not raw Jinja templates, for generated-project behaviour.
  Preserve Jinja syntax and GitHub Actions expressions when editing templates.
- Do not run generated-project installation or Make targets in the template directory;
  they can configure Git, create commits or modify the environment.

## Documentation and design

- Keep generated `ARCHITECTURE.md` adaptable. Do not prescribe services, layers or
  infrastructure merely to fill the outline.
- Keep generated ADRs in `docs/adr/` and preserve its `.gitkeep` in new projects.
- Keep generated `docs/tasks.md` focused on long-term goals and active subtasks.
  Remove completed tasks; record significant decisions in new ADRs when relevant.
- Keep the generated Rulecast hook self-installing through `rulecast-pre-commit`;
  projects must not need a global install or a `package.json` to run it.
- Read applicable architecture documents and ADRs before substantive changes; update
  them alongside changes that make them stale.
- Do not add code comments. Put significant design rationale in ADRs.
- Never commit secrets, runtime state, generated sample projects or local caches.

## Git workflow

- Always work directly on `main`. Do not create feature branches or worktrees.
- After completing changes and validation, always commit and push to `origin main`.
- Use concise Conventional Commit messages. Include required check-generated fixes.
- Stage only intended changes; preserve unrelated user work. Never force-push.
