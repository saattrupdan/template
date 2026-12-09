# {{ cookiecutter.project_name | replace("_", " ") | title }}

{{ cookiecutter.project_description }}

## Working in this repository

- Read [ARCHITECTURE.md](ARCHITECTURE.md) and relevant records in [docs/adr/](docs/adr/)
  before substantive planning or code changes. If the architecture document is still
  an outline, inspect the implementation rather than treating prompts as constraints.
- Keep this file specific to the project as it evolves. Use it for working instructions,
  not architecture narratives or duplicated setup guides.
- Follow [README.md](README.md) for setup and usage.
- Read [docs/tasks.md](docs/tasks.md) before starting work. Keep its long-term goals
  and current subtasks up to date as scope, progress or blockers change. Remove
  completed tasks; do not keep checked-off items or a completion log. Record
  significant architectural decisions in new ADRs when relevant, not routine task
  completions.
{% if cookiecutter.open_source == 'y' -%}
- Follow [CONTRIBUTING.md](CONTRIBUTING.md) for contribution procedures.
{% endif %}
## Environment and commands

- Use Python {{ cookiecutter.python_version }} or newer, within the supported range in
  `pyproject.toml`. Use `uv run` for Python commands and scripts.
- Install dependencies with `uv sync --all-extras --all-groups`.
- Add dependencies with `uv add <package>` or `uv add --group=dev <package>`.
- Run `make check` for formatters, linters and type checks. It can modify files and
  stages all changes before resetting the index. Inspect the diff afterwards.
- Run `uv run pytest` for tests without the commit side effect of `make test`.
- Rulecast is installed automatically by pre-commit in an isolated environment.
  `.rulecast-config.yaml` starts with no rules; add agreed rules there as needed.
- `make test` also updates the coverage badge, stages `README.md` and creates a commit.
  Include generated badge changes when using this target.
{% if cookiecutter.include_frontend == 'y' -%}
- Install frontend dependencies with `npm install`. Run `npm run check` for frontend
  checks; `make check` also runs them.
{% endif %}
## Code conventions

- Keep modules focused and cohesive; do not split them to meet arbitrary size targets
  or introduce layers without a demonstrated need.
- Put importable Python code in `src/{{ cookiecutter.project_name }}/`, executable
  Python scripts in `src/scripts/`, and tests in `tests/`.
- Prefer relative imports within the package and absolute imports in scripts and tests.
- Keep imports at the top unless avoiding a demonstrated circular import.
- Use the existing formatters and an 88-character line-length target.
- Type function and method signatures and meaningful data structures. Use modern syntax
  such as `list[T]`, `X | Y` and `X | None`; use `None` for normal no-value returns and
  `t.Never` for functions that never return normally.
- Use `import typing as t` and `import collections.abc as c` for their respective types.
  Do not use `Any` or unconstrained type variables to hide unknown data; validate or
  narrow it at boundaries.
- Prefer keyword arguments, f-strings and a leading underscore for private helpers.
- Use logging for diagnostics; reserve `print` for intentional command-line output.
- Do not add code comments. Put design rationale in ADRs; use Google-style docstrings
  for meaningful API contracts, not to restate names or types.

## Testing and safety

- Test observable behaviour through public interfaces, not private helpers or source
  text. Prefer real dependencies; necessary doubles must model the exercised contract.
- Run relevant tests against the final changes and report commands, results and any
  checks not run. Preserve useful coverage during refactors.
- Never commit secrets, local environment files or runtime data. Use `.env.example`
  for configuration names and safe example values.
- Inspect automation before running it: `make install` configures Git and can create
  an initial commit; `make docker` invokes installation first.

## Architecture and decisions

- Keep `ARCHITECTURE.md` a concise map of the implemented system. Adapt its outline to
  this project; remove irrelevant sections instead of adding components to fill them.
- Update architecture documentation in the same change when structure, interfaces,
  data flows or constraints change. Pass relevant constraints to delegated agents.
- Record significant architectural choices and durable tradeoffs in `docs/adr/`, not
  routine implementation details. Use `0001-short-decision-title.md`, then the next
  available number, unless existing records establish another convention.
- Include status, date, context, options considered, decision and consequences. Mark
  unresolved choices Proposed, not Accepted.
- Preserve accepted rationale as history. When replacing a decision, add a new record,
  mark the old one Superseded, and link both ways. Link relevant records from
  `ARCHITECTURE.md`.
