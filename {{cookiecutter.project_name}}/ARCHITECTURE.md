# Architecture Overview

{{ cookiecutter.project_description }}

This template follows the sections in [architecture.md](https://architecture.md).
Replace bracketed fields and prompts with verified project details. Repeat component,
store and integration entries as needed; rename or remove irrelevant sections. Do not
add services, layers or infrastructure just to fill the template. Remove these
instructions once adapted, and update this document as the implementation evolves.

## 1. Project Structure

[Insert a concise directory tree or list of the important paths and responsibilities.]

Organise the map by the functional areas that actually exist. Identify entry points,
importable modules, scripts, tests and configuration where relevant; do not assume a
frontend/backend split or list every file.

## 2. High-Level System Diagram

[Insert a small system context or component diagram, or a clear text description.]

Show users or callers, major components, external systems and important boundaries.
Trace the main data flow from input to output, including significant state changes
and failure boundaries. A single-process project need not be drawn as services.

## 3. Core Components

Repeat the following entry for each significant module, application, pipeline or
service. Use the actual component names as subheadings, not prescribed layers.

### [Component Name]

- **Responsibility:** [Purpose and behaviour owned by this component.]
- **Location and entry points:** [Source paths and public interfaces.]
- **Technologies:** [Relevant languages, frameworks or libraries.]
- **Dependencies and interactions:** [Callers, collaborators and dependency direction.]
- **Execution or deployment:** [How and where this component runs, if applicable.]

## 4. Data Stores

[Describe persistent storage, or state that the project has none.]

Repeat for each relevant store:

- **Name and type:** [Store name and storage technology.]
- **Purpose and ownership:** [Data held and the component responsible for it.]
- **Key schemas or collections:** [Important entities, without a full schema dump.]
- **Lifecycle:** [Creation, migrations, retention and deletion where relevant.]

## 5. External Integrations / APIs

[Describe external dependencies, or state that the project has none.]

Repeat for each integration:

- **Service:** [External system or API name.]
- **Purpose:** [Why the project uses it.]
- **Integration method:** [Protocol, SDK and owning module.]
- **Contract and failure handling:** [Relevant limits, retries and failure behaviour.]

## 6. Deployment & Infrastructure

- **Runtime or hosting:** [Local execution, hosting platform or deployment environment.]
- **Key infrastructure:** [Processes, containers and managed resources actually used.]
- **Configuration:** [Configuration sources and secret delivery; never secret values.]
- **CI/CD pipeline:** [Workflow locations and build, release and deployment stages.]
- **Monitoring and logging:** [Operational signals and where they are collected.]

Mark non-applicable fields accordingly; do not invent a cloud deployment.

## 7. Security Considerations

- **Trust boundaries:** [Untrusted inputs and sensitive operations or data.]
- **Authentication:** [Identity mechanisms, if applicable.]
- **Authorisation:** [Access rules and where they are enforced.]
- **Data protection:** [Sensitive-data handling and encryption actually implemented.]
- **Invariants:** [Security and compatibility constraints changes must preserve.]

Document verified protections and known limitations, not aspirational guarantees.

## 8. Development & Testing Environment

- **Local setup:** See [README.md](README.md) for setup and usage.
- **Check commands:** See [AGENTS.md](AGENTS.md) for repository working instructions.
- **Testing frameworks:** [Frameworks and locations of relevant test suites.]
- **Code quality tools:** [Formatters, linters and type checkers actually configured.]
- **Environment constraints:** [Required runtimes, local services and test isolation.]

Link authoritative instructions rather than duplicating their procedures.

## 9. Future Considerations / Roadmap

[List known architectural debt or proposed changes, or state that none are recorded.]

Clearly distinguish proposals from the implemented architecture. Link significant
choices to records in [docs/adr/](docs/adr/), including their status, alternatives and
consequences. Do not treat roadmap items as accepted architectural constraints.

## 10. Project Identification

- **Project name:** {{ cookiecutter.project_name }}
- **Repository:** https://github.com/{{ cookiecutter.github_org }}/{{ cookiecutter.project_name }}
- **Primary contact/team:** {{ cookiecutter.author_name }}
- **Date of last update:** [YYYY-MM-DD]

## 11. Glossary / Acronyms

[Define project-specific terms and acronyms, or link the existing project glossary.]

- **[Term or acronym]:** [Meaning in this project.]
