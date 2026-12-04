# Architecture

Generated from the shared rules, adoption guide, and repository configuration.

```mermaid
flowchart TD
    Shared["vanam-san/agents.md shared rules"] --> Agent["Coding agent"]
    Guide["README adoption guide"] --> Project["Adopting repository AGENTS.md"]
    Project --> Agent
    History["Git history and commit diffs"] --> Agent
    Config["Repository files and tool configuration"] --> Agent
    Agent --> Docs["Generated doc/"]
    Config --> Checks["Development checks and formatting"]
```

The root `AGENTS.md` in `vanam-san/agents.md` defines the shared engineering workflow. An adopting repository
directs its agent to the shared rules and supplies project-specific context. For this
repository, the agent uses the tracked Markdown, Git history, and tool configuration to
refresh the generated documentation.
