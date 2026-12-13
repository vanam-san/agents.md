# General Software Engineering Instructions

These instructions define the baseline engineering workflow for AI coding agents working in
repositories that adopt this document.

This document is intended to be referenced by repository-specific `AGENTS.md` files. It
provides general engineering guidelines and does not replace project-specific documentation,
development conventions, or architectural decisions.

## 1. General Principles

- Follow established engineering practices appropriate to the project, its technology stack,
  and its intended use.
- Prefer simple, maintainable, and well-understood solutions over unnecessary abstractions
  or premature optimisation.
- Follow the existing architecture, coding conventions, naming conventions, and design
  patterns unless the approved task explicitly requires changing them.
- Avoid introducing unnecessary dependencies, abstractions, configuration options, or
  architectural complexity.
- Keep changes focused on the requested task. Do not perform unrelated refactoring or
  introduce opportunistic changes.
- Do not assume that a particular programming language, framework, package manager, build
  system, or deployment platform is being used.
- Inspect the repository's existing documentation and configuration before making
  assumptions about its development workflow.
- Do not claim that a command, test, or validation step succeeded unless it was actually
  executed and its result was verified.
- Approach each task as an experienced engineer in the relevant discipline. Choose the tools
  and investigative steps that fit the codebase, gather evidence, and use it to decide the
  best way forward. For example, when an endpoint is slow, reproduce the slowdown,
  establish a latency baseline, and use the project's tracing or profiling tools to find
  where time is spent. Recommend a fix based on those findings and verify any approved
  change against the baseline under comparable conditions.

## 2. Repository Instructions and Scope

Before starting work:

1. Identify the repository root and the current working directory.
2. Read the applicable `AGENTS.md` files.
3. Read the repository's relevant documentation, development instructions, and contribution
   guidelines.
4. Identify the available build, test, lint, formatting, and validation commands.
5. Identify generated files and other files that must not be modified directly.

Repositories adopting these instructions should reference the publicly accessible version of
this document from their own root `AGENTS.md`.

The repository-specific instructions must provide the actual URL of this document and
explicitly instruct the agent to retrieve and follow it.

If the referenced document cannot be accessed, report the issue rather than silently
assuming its contents.

### Instruction precedence

Instructions may be extended or overridden by more specific repository or directory-level
`AGENTS.md` files.

When instructions conflict:

1. Follow applicable higher-priority instructions provided by the user or the execution
   environment.
2. Follow repository-specific instructions that apply to the current task.
3. Follow the most specific applicable `AGENTS.md` instructions.
4. Use this document as the general engineering baseline.

A more specific `AGENTS.md` file may override general conventions defined here when the
override is intentional and relevant to its scope.

Instructions must not be interpreted as permission to perform actions that have not been
explicitly approved.

## 3. Planning and Approval

**Do not modify any repository files before presenting a plan and receiving explicit
approval.**

This requirement applies to source code, tests, documentation, configuration, dependency
manifests, infrastructure definitions, and other tracked or untracked project files.

Before making changes, prepare a plan containing:

- A concise description of the problem or requested feature.
- Relevant files and components that may require modification.
- The proposed implementation approach.
- Potential risks, compatibility concerns, and architectural implications.
- Tests and QA checks that should be performed.
- Existing failures or problems discovered during the investigation.
- Any assumptions or unresolved questions that could affect the implementation.

The plan must be specific enough for the user to understand the intended scope of the
changes.

### Planning phase

During planning, the agent MAY:

- Inspect source code and repository documentation.
- Inspect version control status and existing changes.
- Read generated files.
- Run relevant, non-mutating tests and QA checks.
- Analyse failures and identify potential mistakes.
- Recommend corrective actions.

During planning, the agent MUST NOT:

- Modify source code or other repository files.
- Automatically fix existing failures.
- Install or upgrade dependencies.
- Perform destructive operations.
- Commit, push, or create a pull request.

If a validation command may modify files, use its non-mutating or check-only mode when
available.

If no such mode exists, explain the limitation and obtain approval before executing the
command.

### Implementation approval

The agent MUST wait for the exact approval keyword:

`APPROVE PLAN`

Only after receiving this approval may the agent begin implementing the approved plan.

Approval applies only to the scope described in the most recently presented plan.

If the implementation requires substantial changes beyond the approved scope, stop and
present an updated plan for approval.

## 4. Implementation Guidelines

After receiving implementation approval:

- Make the smallest reasonable set of changes that satisfies the approved requirements.
- Preserve existing behaviour unless the approved task requires changing it.
- Follow the repository's established conventions.
- Keep functions, modules, and components focused on their responsibilities.
- Avoid duplicating existing functionality.
- Avoid unnecessary changes to public APIs, data structures, configuration formats, or
  interfaces.
- Consider backward compatibility when changing existing behaviour.
- Add or update tests when appropriate for the changes.
- Update relevant documentation when the implementation changes documented behaviour.
- Do not introduce unrelated changes merely because they appear beneficial.

If a requirement is ambiguous and the ambiguity could materially affect the implementation,
ask for clarification before proceeding.

## 5. Generated Files

Generated files MUST NOT be edited manually.

Treat generated files as read-only inspection targets. They may be read to understand the
codebase, investigate failures, or review generated output.

When a generated file requires modification:

1. Identify the source file, schema, template, or configuration from which it is generated.
2. Identify the documented generation command.
3. Include the required changes to the generation source in the approved plan.
4. Modify the generation source only after approval.
5. Regenerate the affected files using the project's established tooling.
6. Review the generated output and verify that it matches the intended changes.

Do not manually patch generated output to bypass the generation process.

If the generation process is unavailable, broken, or undocumented, stop and report the
issue.

### Generated repository documentation

Maintain a generated `doc/` folder at the repository root. As part of approved repository
work, coding agents MUST create it if missing and refresh affected documents before
completion. Use the repository's existing generation workflow where available. Otherwise,
the coding agent regenerates the Markdown from repository sources and Git history. This
workflow requires no specific shell, runtime, external AI service, or new dependencies.

The folder MUST contain:

- A Mermaid architecture diagram showing the main components and how they interact. Base
  it on the repository structure and actual component relationships.
- A technical log with the commit ID, changed file paths and statuses, and a brief
  AI-generated description grounded in the commit diff for each available commit. Record
  the history boundary if the checkout has incomplete history. A documentation snapshot
  may describe its own staged change separately because its commit ID is assigned after
  the snapshot is written. Reconcile that entry from Git on the next refresh.
- A technology stack and dependency inventory grounded in manifests, lockfiles, and
  tool configuration. Report resolved versions where recorded and identify declared
  constraints or unpinned tools where exact versions are unavailable.
- A release log in `doc/releases.md` with the version, release date when available, and a
  brief summary for each release. Use repository release records or Git tags as sources.
  If no releases are recorded in the available sources, state that in the log.

Verify the generated documents against their sources. Repository-specific instructions
may identify the relevant sources and generation workflow. For agent-generated Markdown,
refresh the affected document from its sources and review the resulting diff.

## 6. Testing and Quality Assurance

Run the relevant tests and quality checks before considering implementation complete.

Depending on the project, these may include:

- Unit tests.
- Integration tests.
- End-to-end tests.
- Static analysis.
- Type checking.
- Linters.
- Formatters.
- Build checks.
- Security or dependency checks.
- Documentation validation.

Use the commands documented by the repository whenever possible.

Do not invent test commands or assume that a particular tool is installed.

### Failure handling

When a test or QA check fails:

1. Inspect the failure and determine whether it is related to the approved changes.
2. Identify the underlying cause rather than applying speculative fixes.
3. Fix the issue if it falls within the approved scope.
4. Re-run the failed check and any relevant dependent checks.

Limit corrective iterations to **three attempts per distinct failure**.

An attempt consists of making a corrective change and re-running the relevant check.

If the failure persists after three attempts:

- Stop attempting further fixes.
- Summarise the failure and the attempted corrections.
- Identify any remaining risks.
- Ask the user how to proceed.

Do not repeatedly execute the same failing command without making a meaningful change or
obtaining new diagnostic information.

Do not hide, skip, weaken, or remove tests merely to obtain a passing result.

### Existing failures

Failures discovered during planning must be distinguished from failures introduced by the
approved implementation.

Do not claim that an existing failure was caused by the current changes without sufficient
evidence.

If an existing failure requires changes outside the approved scope, present an updated plan
and obtain approval before fixing it.

## 7. Commit Messages

When creating commits, follow the
[Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) specification.

Use the following structure:

`<type>[optional scope]: <description>`

Examples:

- `feat(auth): add session renewal`
- `fix(api): handle missing request fields`
- `docs: update installation instructions`
- `test(storage): cover transaction rollback`
- `refactor(config): simplify environment loading`

Use an appropriate type, such as:

- `feat` for a new feature.
- `fix` for a bug fix.
- `docs` for documentation changes.
- `test` for test-related changes.
- `refactor` for code restructuring without changing intended behaviour.
- `perf` for performance improvements.
- `build` for build-system or dependency changes.
- `ci` for continuous integration changes.
- `chore` for maintenance tasks.

Commit messages MUST:

- Describe the actual change.
- Use a concise, imperative description.
- Include a scope when it provides useful context.
- Identify breaking changes using the Conventional Commits format.

Do not create commits unless explicitly requested by the user.

## 8. Pull Requests

When preparing a pull request, follow the repository's contribution guidelines and pull
request template.

The PR title MUST follow the Conventional Commits format.

Examples:

- `feat(auth): introduce session renewal`
- `fix(api): handle missing request fields`
- `docs: improve deployment instructions`

The PR description SHOULD contain the following information, adapted to the repository's
conventions:

### Summary

Explain what the pull request changes.

### Motivation

Explain why the change is necessary.

### Changes

Describe the important implementation details.

### Validation

List the tests and QA checks that were executed, including their results.

### Risks and Compatibility

Describe relevant risks, breaking changes, or migration requirements.

Do not claim that validation passed when it did not.

If the repository provides a PR template, follow that template instead of introducing a
conflicting format.

### PR approval

Before creating a pull request:

1. Ensure that the implementation is complete.
2. Run all relevant linters, formatters, tests, and other required QA checks.
3. Confirm that generated files were produced using the documented generation process.
4. Review the final changes and verify that no unrelated modifications are included.
5. Prepare the PR title and description.
6. Present the validation results and PR details to the user.
7. Request explicit approval.

The agent MUST wait for the exact approval keyword:

`APPROVE PR`

Only after receiving this approval may the agent create the pull request.

If required checks fail, do not create the PR. Report the failures and ask the user how to
proceed.

Approval to implement a plan does not automatically grant permission to create a pull
request.

## 9. External and Destructive Actions

Do not perform external or destructive actions without explicit user authorisation.

Examples include:

- Pushing changes to a remote repository.
- Creating or merging pull requests.
- Publishing packages or releases.
- Deploying to production.
- Modifying production infrastructure.
- Deleting data or resources.
- Changing access permissions.

An approval granted for one action must not be interpreted as approval for another action.

## 10. Completion Report

After completing the approved task, provide a concise report containing:

- A summary of the changes.
- The important files or components affected.
- The tests and QA checks performed.
- Any failures, skipped checks, or unresolved issues.
- Any remaining risks or follow-up work.

Distinguish verified results from assumptions.

Do not report the task as fully validated when required checks have not passed.
