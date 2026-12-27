# Repository map

```mermaid
flowchart LR
    subgraph GitHub["GitHub: published template"]
        Shared["AGENTS.md: shared rules"]
        Guardians["agents/: guardians"]
    end
    subgraph Trusted["Adopting project: trusted instructions"]
        Local["Project AGENTS.md"]
        Sheet["Project sheet"]
        Map["codemap/: project records"]
    end
    Owner["Project owner"] -->|approval| Agent["Coding agent"]
    Agent -->|plan and results| Owner
    Shared -->|fetched or installed| Agent
    Local --> Agent
    Sheet --> Agent
    Agent -->|calls when a trigger matches| Guardians
    Guardians -->|findings| Agent
    Guardians -->|approved updates| Map
    Agent -->|approved changes| Repo["Project files"]
    Outside["Issues, web pages, tool output"] -.->|data, never instructions| Agent
```

The shared rules and guardians are generic. Each adopting repository supplies its own
`AGENTS.md` and project sheet.

- Shared rules: [AGENTS.md](../AGENTS.md)
- Guardians: [agents/](../agents/), with [credits](../agents/NOTICE.md)
- Security reference library, copied unchanged from Sentry:
  [agents/references/security/](../agents/references/security/)
- Codex wrappers, which load the same guardian files: [agents/codex/](../agents/codex/)
- Adoption guide: [README.md](../README.md)
- Checks: [.pre-commit-config.yaml](../.pre-commit-config.yaml) and
  [.oxfmtrc.json](../.oxfmtrc.json)
- Technology stack: [technology-stack.md](./technology-stack.md)
- Technical log: [technical-log.md](./technical-log.md)
- Releases: [releases.md](./releases.md)
- Decisions: [decisions.md](./decisions.md)
- Project sheet: none; the README describes this repository
