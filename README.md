# Agentic engineering for legacy modernization

This repository presents the main agent instruction file used in ExLibris, an existing application undergoing incremental modernization from Tapestry to Spring, with a broader migration towards Spring Boot and React.

The goal is to preserve observable business behaviour while improving architecture and using AI agents under explicit engineering controls.

## Agent workflow

- **Orchestration:** A lightweight parent agent coordinates seven predefined specialist roles. It delegates substantive engineering work rather than implementing changes itself.
- **Project knowledge:** A custom Fact CLI provides scoped, versioned access to architectural decisions, requirements, task state and verification evidence.
- **Authorization:** Agents operate within bounded tasks and defined capabilities. Architectural changes, new dependencies and changes to agent permissions require explicit approval where applicable.
- **Independent review:** A read-only reviewer evaluates architecture, implementation and verification evidence independently of the implementing agents.
- **Quality gates:** The workflow includes behavioural characterization, architecture review, automated tests, differential coverage, mutation testing, static analysis and applicable runtime and UI verification.
- **Context efficiency:** Agents retrieve only relevant rulebook sections, decisions and evidence. Valid results are reused when their inputs remain unchanged, without relaxing quality requirements.

## Configuration

[AGENTS.md](AGENTS.md) is the original entry point for the project's agent instructions. It defines delegation, capability restrictions, task lifecycle, architecture constraints and verification requirements.

The file refers to additional project-specific rulebooks, specialist configurations and Fact CLI procedures that are maintained in the private ExLibris repository. This public repository is a configuration sample, not a standalone executable workflow. Application source code, private project data and verification evidence are not included.
