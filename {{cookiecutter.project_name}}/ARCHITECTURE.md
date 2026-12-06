# Architecture: {{ cookiecutter.project_name }}

{{ cookiecutter.project_description }}

## How to adapt this outline

This is an unfilled architecture outline, not a prescribed system design. Replace the
writing prompts below with verified facts about the project as it takes shape. Rename,
merge or remove sections that do not help readers navigate or safely change the system.
Do not introduce services, layers, databases or deployment infrastructure merely to
match this outline. A small project may need only a few paragraphs.

Inspired by [architecture.md](https://architecture.md), without its example topology.
Keep this document focused on the current system; label proposals separately and link
to their ADRs. Remove these adaptation instructions once the outline has been filled in.

## Purpose and boundaries

Describe what the system does, who or what uses it, and what is outside its scope.
Identify its entry points and important boundaries with other systems.

## Code map and responsibilities

Identify the major modules or functional areas, their responsibilities, important
paths and public interfaces. Explain dependency direction and ownership where these
are not obvious. Describe the organisation that actually exists, not a target layout.

## Execution and data flow

Trace the main workflow from input to output, including important calls, state changes
and failure boundaries. Add a small diagram only if it clarifies the interactions.

## State and external dependencies

If applicable, describe persistent data, ownership, lifecycle and external integrations.
Explain relevant contracts and failure handling. Omit this section if there are none.

## Runtime and deployment

Describe how the project actually runs and is deployed, including process boundaries
and configuration sources where relevant. Link to setup instructions rather than
copying them. Do not invent a hosting platform or deployment model.

## Constraints and security

Record invariants that changes must preserve, such as compatibility, trust boundaries,
authorisation, sensitive-data handling or performance requirements. Document verified
constraints, not aspirational guarantees.

## References and decisions

- [README.md](README.md): setup and usage.
- [AGENTS.md](AGENTS.md): repository working instructions and check commands.
- [docs/adr/](docs/adr/): significant decisions, alternatives and consequences.

Link individual ADRs as decisions are recorded. Link the project glossary if one exists.
