# Repository Guidelines

## Project Purpose

This repository brings together the work involved in building the enterprise Agent platform (AgentOS). It currently holds early research, architecture decisions, and implementation plans. As development progresses, it will also collect code templates and other project resources. Code may live here or in separate repositories linked from the relevant document.

## Project Structure

- Start with [the architecture overview](docs/architecture/overview.md) for the five layers and their owners. The [offline architecture diagram](docs/AgentOS-Design.html) is the sole HTML entry under docs/ and contains both diagrams and module navigation.
- Add module designs under docs/architecture/ and link them from the overview. Keep tool execution in [the tools design](docs/architecture/tools/design.md) and resource registration in [the registry design](docs/architecture/shared-ai/registry.md).
- Record component choices, adoption status, and verification criteria in [the decision table](docs/decisions/agentos-decisions.md). Describe service responsibilities in [the shared AI services design](docs/architecture/shared-ai/overview.md).
- Put version-specific evidence and comparisons in `docs/research/` and the implementation roadmap in `docs/planning/`. Update [the deployment inventory](docs/deployment/agentos-components.md) when a decision changes what teams must install or integrate. Use `docs/archive/` for historical background.

## Writing and Naming

Write design and research prose in Chinese. Preserve product names and identifiers such as AgentScope, DSH, and OpenTelemetry. Use lowercase English Markdown filenames with hyphens, such as `agentos-platform-audit.md`. Link related documents with relative paths so links work in a local checkout.

Use the status terms defined above the decision table. For example, `已选待接入` means a component has been selected and still needs integration testing. When changing its status, update the affected design text and diagram, and link the evidence for the change.

## Local Preview and Validation

The documentation opens directly from a checkout. There is no configured build, formatter, linter, test suite, or coverage threshold. Run these commands from the repository root in PowerShell.

- `Start-Process ./docs/AgentOS-Design.html` opens the diagram locally. After visual edits, inspect the labels and follow the section links.
- `rg -n "OpenTelemetry" docs` finds references to a component across the design and research notes. Substitute the name you changed.
- `git diff --cached --check` checks staged edits for whitespace errors. Preview changed Markdown tables and follow any links you added or moved.

## Commits and Pull Requests

Recent commits use `docs:` followed by a short English imperative, for example `docs: clarify DSH as the agent development entry point`. In a pull request, explain which decision or document changed, why it changed, and how you checked it. Link the relevant issue or research when available. Include a screenshot when it helps reviewers inspect a diagram change.
