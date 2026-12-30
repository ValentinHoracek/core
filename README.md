# core

My shared building blocks for .NET projects: the rules, tools and AI skills I want to write once and use everywhere.
Each part is its own repository. This one brings them together in one workspace as git submodules.

| Repository | What it is for | Status |
|---|---|---|
| [core-agentic](https://github.com/ValentinHoracek/core-agentic) | Claude Code skills that plan, build and review software | In use |
| [core-architecture](https://github.com/ValentinHoracek/core-architecture) | Architecture rules for .NET, checked by unit tests | Alpha, tested |
| [core-devops](https://github.com/ValentinHoracek/core-devops) | Reusable CI/CD pipeline templates | Planned |
| [core-qa](https://github.com/ValentinHoracek/core-qa) | Shared testing tools | Planned |
| [core-docs](https://github.com/ValentinHoracek/core-docs) | Documentation generated from code | Planned |

The parts do not depend on each other, and no application depends on this repository.
A project takes only the part it needs.

## Get everything

```bash
git clone --recurse-submodules https://github.com/ValentinHoracek/core.git
```

To update all parts to their latest `main`:

```bash
git submodule update --remote
```

[AGENTS.md](AGENTS.md) holds the working rules for AI coding agents, and is useful for people too.
