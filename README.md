# Shared AI Coding Agent Instructions

A central, reusable set of software engineering instructions for AI coding agents.

This repository maintains a standardised [`AGENTS.md`](./AGENTS.md) that I use across my
personal and company projects to establish consistent engineering practices, implementation
workflows, and approval boundaries.

## About

With agentic coding tools becoming a regular part of software development, I have been
looking for a practical way to make them follow the same engineering expectations across
different repositories.

At [Weburz](https://weburz.com), we have been increasingly using agentic coding tools as
part of our engineering workflow. While these tools can help us move faster, their
effectiveness still depends heavily on the instructions they receive, the context they
understand, and the boundaries within which they operate. I wanted to establish a common set
of instructions that could be shared across our repositories without having to maintain
separate copies of the same guidelines.

That is the motivation behind this repository.

The central [`AGENTS.md`](./AGENTS.md) is intentionally generalised. It does not prescribe a
particular programming language, framework, architecture, or development environment.
Instead, it establishes a baseline for how an agent should approach software engineering
tasks, regardless of the technology stack involved.

The instructions cover:

- General software engineering principles.
- Repository inspection and instruction precedence.
- Planning and explicit approval before making changes.
- Implementation and scope management.
- Handling generated files.
- Testing and quality assurance.
- Failure handling and retry limits.
- Conventional Commit messages.
- Pull request titles, descriptions, and approval.
- External and destructive actions.
- Completion reporting.
- Specialist guardian agents, called only when a task needs them.

### Why maintain a public repository for `AGENTS.md`?

I wanted these instructions to be useful beyond a single repository or organisation. A
central public reference makes it easier to share the same engineering expectations across
personal projects, company repositories, and other projects that may find them useful.

Without a shared reference, similar instructions tend to be copied into multiple
repositories. Over time, these copies can become inconsistent, making it difficult to
maintain the same engineering expectations across projects.

Maintaining a public reference helps address this problem by:

- Providing a common baseline for AI-assisted software development.
- Reducing duplication across repositories.
- Making engineering expectations transparent to human contributors.
- Allowing improvements to be made centrally and adopted by individual projects.
- Encouraging consistent planning, implementation, testing, and review workflows.
- Making the instructions available to developers and organisations that may find them
  useful.

The repository is not intended to replace project documentation or dictate every engineering
decision. It provides a general standard that individual repositories can extend with their
own requirements.

## Usage

The central `AGENTS.md` is intended to be referenced by a project-specific `AGENTS.md` file.

You should not blindly copy the entire central document into every repository. Instead,
create a concise project-specific instruction file that references the central document and
provides the additional context required by the project.

This approach keeps the general engineering instructions in one place while allowing each
repository to maintain its own architecture, development commands, conventions, and
constraints.

### 1. Create a project-specific `AGENTS.md`

Create an `AGENTS.md` file at the root of the repository where you intend to use these
instructions.

If the repository already has an `AGENTS.md`, review and extend the existing instructions
rather than replacing them blindly.

### 2. Reference the central instructions

Reference the shared `AGENTS.md` from the `vanam-san/agents.md` fork to use its modified
workflow:

<https://raw.githubusercontent.com/vanam-san/agents.md/refs/heads/main/AGENTS.md>

Your project-specific file should explicitly instruct the coding agent to retrieve and read
the central document before beginning a task.

A simple reference is not sufficient for every coding agent. Some agents may not
automatically retrieve remote documents, so make the retrieval requirement explicit.

For example:

```markdown
# Project Instructions

Before beginning any task, retrieve and read the shared engineering instructions available
at:

https://raw.githubusercontent.com/vanam-san/agents.md/refs/heads/main/AGENTS.md

Follow those instructions together with the project-specific requirements defined in this
file.

If the shared instructions cannot be retrieved, report the issue before proceeding.
```

### 3. Name the project sheet

The project sheet is the document that holds the project's purpose, requirements, stack,
commands, and constraints. Name it in the project's root `AGENTS.md` with one line, so
agents read it first:

```markdown
Project sheet: `<path>`
```

The project's `AGENTS.md` takes precedence over the sheet, and the sheet takes precedence
over the shared instructions. Neither can remove the approval steps. If the project has no
sheet, write `Project sheet: none`.

Keep each fact in one place. If the sheet covers the purpose, stack, commands, or
constraints, leave those sections out of `AGENTS.md`, because a stale copy there would
override the sheet.

### 4. Add project-specific context

The project-specific `AGENTS.md` should contain information that is relevant to the
repository and cannot be reasonably inferred from the central instructions.

Depending on the project, this may include:

- A brief overview of the project and its purpose.
- The primary programming languages and frameworks.
- Important architectural decisions.
- Repository structure and important directories.
- Build, development, and test commands.
- Coding conventions and naming requirements.
- Database, API, or infrastructure constraints.
- Security considerations.
- Common mistakes and non-obvious implementation details.
- Project-specific contribution and review guidelines.

Keep the instructions concise and actionable. Prefer referencing existing documentation over
duplicating large sections of it.

### 5. Example project-specific `AGENTS.md`

The following is a starting point for a project-specific instruction file.

Replace the example content with details that accurately describe your repository.

```markdown
# Project Instructions

## Shared Engineering Instructions

Before beginning any task, retrieve and read the shared engineering instructions available
at:

https://raw.githubusercontent.com/vanam-san/agents.md/refs/heads/main/AGENTS.md

Follow those instructions together with the project-specific requirements defined in this
file.

If the shared instructions cannot be retrieved, report the issue before proceeding.

## Project Sheet

Project sheet: `<path>`

## Project Overview

Describe the purpose of this project and its primary responsibilities.

## Technology Stack

Describe the relevant programming languages, frameworks, libraries, and development tools.

## Repository Structure

Explain the important directories and their responsibilities.

## Development

Document the commands required to install dependencies, run the development environment, and
build the project.

## Testing and Quality Assurance

Document the commands required to run tests, linters, formatters, static analysis, and other
relevant checks.

## Architecture and Constraints

Document important architectural decisions, domain rules, security requirements, and
implementation constraints.

## Project-Specific Conventions

Describe conventions that are unique to this repository and are not already covered by the
shared instructions.
```

The example above is deliberately generic. A useful project-specific `AGENTS.md` should
reflect the actual repository rather than contain sections that do not apply.

### 6. Use directory-level instructions when necessary

For larger repositories or monorepos, you may add additional `AGENTS.md` files inside
specific directories.

For example:

```console
.
├── AGENTS.md
├── README.md
├── backend/
│   ├── AGENTS.md
│   └── ...
├── frontend/
│   ├── AGENTS.md
│   └── ...
└── infrastructure/
    ├── AGENTS.md
    └── ...
```

The root file provides the shared instructions and general repository context.
Directory-level files provide additional requirements for the areas they cover.

Follow the instruction precedence rules defined in the central document when multiple
`AGENTS.md` files apply to the same task.

### 7. Keep the instructions maintainable

The central `AGENTS.md` should remain the source of truth for general engineering practices.

Avoid copying its entire contents into project-specific files. Doing so creates unnecessary
duplication and makes it harder to adopt future improvements.

When the central instructions change, review the affected repositories and update their
local instructions only when necessary.

## Generating a project-specific `AGENTS.md` using an AI agent

You can use your preferred coding agent to inspect an existing repository and generate a
project-specific `AGENTS.md`.

This is particularly useful when working with an unfamiliar codebase or when a repository
has accumulated undocumented conventions and architectural decisions.

The agent should inspect the repository before proposing the instructions. It should not
invent build commands, architectural details, or development conventions based on
assumptions.

### Recommended workflow

1. Open the repository using your preferred AI coding agent.
2. Provide the agent with access to the central `AGENTS.md`.
3. Ask it to inspect the repository's structure, documentation, configuration, and existing
   development workflow.
4. Ask it to identify the project-specific instructions that should be included.
5. Review the proposed `AGENTS.md` and correct any inaccurate assumptions.
6. Approve the proposed changes before allowing the agent to create or modify the file.

### Prompt for your coding agent

You can use the following prompt to initialise a repository:

```text
I want to create a project-specific AGENTS.md for this repository.

First, retrieve and read the shared engineering instructions from:

https://raw.githubusercontent.com/vanam-san/agents.md/refs/heads/main/AGENTS.md

Follow those instructions throughout this task.

Inspect the repository to understand its purpose, architecture,
technology stack, development workflow, testing commands,
coding conventions, and important implementation constraints.

Use the existing documentation and configuration as the source
of truth. Do not invent commands, architectural decisions,
or conventions that cannot be verified.

The project-specific AGENTS.md should:

1. Reference the shared engineering instructions and explicitly
   instruct coding agents to retrieve and follow them.

2. Name the project sheet with a line such as
   "Project sheet: `<path>`", or "Project sheet: none".
   Do not repeat what the sheet already covers.

3. Provide concise project-specific context that is not already
   covered by the shared instructions.

4. Document relevant development, build, test, lint, and
   formatting commands.

5. Document important architectural decisions, domain rules,
   security considerations, and implementation constraints.

6. Avoid duplicating the entire shared AGENTS.md.

7. Include only instructions that are relevant and useful
   for future work in this repository.

During this investigation, do not modify any repository files.

First, present a plan and a proposed project-specific AGENTS.md
for review.

Wait for my explicit approval using the keyword:

APPROVE PLAN

Only after receiving that approval may you create or modify
the project-specific AGENTS.md.

Do not commit, push, or create a pull request unless
separately authorised.
```

This workflow allows the agent to do most of the repository analysis while keeping the final
instructions under your control.

## Guardian agents

The [`agents/`](./agents/) folder holds specialist agents that review or support a task in a
separate context. Agents check the triggers in [`AGENTS.md`](./AGENTS.md#11-guardian-agents)
on every task and call only the guardians that match. A typo fix calls none.

| Guardian                                            | Focus                                                    |
| --------------------------------------------------- | -------------------------------------------------------- |
| [Code Review](./agents/code-review-guardian.md)     | Correctness, design, tests, and better approaches        |
| [Security](./agents/security-guardian.md)           | Attack paths, secrets, and dependencies                  |
| [Privacy](./agents/privacy-guardian.md)             | Personal, financial, and health data                     |
| [QA](./agents/qa-guardian.md)                       | Integration, contract, end-to-end, and performance tests |
| [Platform](./agents/platform-guardian.md)           | Kubernetes and infrastructure as code                    |
| [Delivery](./agents/delivery-guardian.md)           | Releases, monitoring, and recovery                       |
| [Product Owner](./agents/product-owner-guardian.md) | Specifications and project sheets                        |
| [Developer](./agents/developer-guardian.md)         | CI and test checks, and keeping the CI slim              |
| [Documentation](./agents/documentation-guardian.md) | Stack, architecture, change log, releases, and decisions |

Guardians review, recommend, and leave. They can use any tool and install what a review
needs, but only in a temporary folder or container outside the project, which they delete
afterwards. Only Documentation may leave files in a project, in `codemap/` and within an
approved plan. Guardians never commit, push, deploy, or approve anything.

To call them yourself, enter:

> Review this project with the guardians that apply, give me their findings and
> recommendations, and don't change any files.

### Installing the guardians

Install guardians once in your user folder, never in a project. Copy the files from a clone
of this repository, and copy them again when they change. Then start a new session, because
a running one keeps the versions it loaded:

| Tool        | Copy                   | To                                |
| ----------- | ---------------------- | --------------------------------- |
| Claude Code | `agents/*-guardian.md` | `~/.claude/agents/`               |
| Claude Code | `agents/references/`   | `~/.claude/guardians/references/` |
| Codex       | `agents/*-guardian.md` | `~/.codex/guardians/`             |
| Codex       | `agents/references/`   | `~/.codex/guardians/references/`  |
| Codex       | `agents/codex/*.toml`  | `~/.codex/agents/`                |

Replace the `references/` folder rather than copying into an existing one, or the new guides
end up nested inside the old folder. Codex and Claude Code do not read `agents/NOTICE.md`;
keep it, and `agents/licenses/`, with any copy you share with others.

Where your user folder is not available, such as in a cloud session, agents read the
definitions from GitHub instead, as `AGENTS.md` describes.

Codex agent files do not set a sandbox, so guardians run with the permissions of the session
that calls them. In every tool, working only in temporary folders depends on the guardian
following its instructions. It is not a technical lock.

The guardians are adapted from widely used agents and skills published by Anthropic, Sentry,
GitHub, Superpowers, and Addy Osmani. Security also uses a reference library that is copied
unchanged and has its own licences. See the [notice](./agents/NOTICE.md) for versions,
licences, and changes.

## Repository map

The shared instructions ask agents to keep a `codemap/` folder that records how the project
is built. The Documentation guardian updates only the files that a change affects:

- [Architecture map](./codemap/README.md)
- [Technology stack](./codemap/technology-stack.md)
- [Technical log](./codemap/technical-log.md)
- [Releases](./codemap/releases.md)
- [Decisions](./codemap/decisions.md)

Purpose, requirements, commands, constraints, and the intended stack stay in each project's
own project sheet.

## Contributing

Contributions that improve the clarity, correctness, and usefulness of the shared
engineering instructions are welcome.

When proposing changes, keep the following in mind:

- Prefer general engineering principles over language- or framework-specific rules.
- Avoid adding instructions that are already adequately covered.
- Keep approval boundaries explicit and unambiguous.
- Ensure that new instructions do not conflict with existing requirements.
- Prefer concise, actionable wording over lengthy explanations.
- Consider how the proposed change affects repositories that adopt these instructions.

The goal is to maintain a useful and practical reference rather than an exhaustive
collection of every possible engineering convention.

## License

This repository's written content, including the shared `AGENTS.md` and documentation, is
licensed under the **Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA
4.0)** license.

You are free to share and adapt the material, including for commercial purposes, provided
that you give appropriate attribution, include a link to the license, and indicate whether
changes were made.

If you distribute adaptations of this material, you must license your contributions under
the same license or a compatible license, in accordance with the terms of CC BY-SA 4.0.

For the complete terms, see the
[Creative Commons Attribution-ShareAlike 4.0 International license](https://creativecommons.org/licenses/by-sa/4.0/).

The license applies to the repository's documentation and instruction files. It does not
automatically apply to third-party materials that may be included in the repository.
