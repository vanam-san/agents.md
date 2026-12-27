# Technical log

Notable changes, newest first. Earlier entries are not rewritten. Entries up to `1baaf2f`
come from the former generated log, which covered every commit on its branch. Later ones
cover notable changes only.

## 2026-12-27

- **Not committed yet:** gave guardians full tools for temporary work outside the project,
  and made them leave nothing behind except approved documents in `codemap/`. QA now
  recommends tests instead of adding them. Developer now checks CI and tests and recommends
  a slimmer CI instead of building. Removed project-level installation.
- `92e6d95`: added nine guardians in `agents/`, called only when a trigger in `AGENTS.md`
  matches, because reviews by a fresh agent catch more but cost time on every task. Added
  the security reference library and Codex wrappers.
- `92e6d95`: replaced `doc/` with `codemap/`, because the old name was easily confused with
  `docs/`. The Documentation guardian now maintains it.
- `92e6d95`: made `AGENTS.md` work alongside a project sheet, with a clear order of
  precedence, shorter plans for small changes, and defined limits for `APPROVE PLAN` and
  `APPROVE PR`.

## 2026-12-13

- `8b5235a`: added guidance to work from evidence, such as measuring a baseline before
  recommending a fix.

## 2026-12-04

- `ec8e090`: made the generated `doc/` folder a requirement again, reversing `914e8c3`, and
  pointed the README links to this fork so that adopters get its modified workflow.

## 2026-12-01

- `d6708c1`: added the `crisp` hook, which checks commit messages.

## Entries from the former log

- `1baaf2f` (2026-12-02): Removed the documentation guidance section from the README after
  review. Files: M `README.md`.
- `914e8c3` (2026-12-01): Made the shared documentation guidance optional, updated the
  README, and removed the generated documents. Files: M `AGENTS.md`, M `README.md`, D
  `doc/architecture.md`, D `doc/releases.md`, D `doc/technical-log.md`, D
  `doc/technology-stack.md`.
- `6ccbd7c` (2026-11-30): Added the release log and its references, reorganised the
  technology inventory, and refreshed the technical log. Files: M `AGENTS.md`, M
  `README.md`, A `doc/releases.md`, M `doc/technical-log.md`, M `doc/technology-stack.md`.
- `9b0722f` (2026-11-30): Added the shared documentation rule and generated the first
  architecture, commit history, and technology stack documents. Files: M `AGENTS.md`, M
  `README.md`, A `doc/architecture.md`, A `doc/technical-log.md`, A
  `doc/technology-stack.md`.
- `8fb95dd` (2026-11-30): Documented the purpose of the shared instructions and how other
  repositories can adopt them. Files: M `README.md`.
- `f2367bf` (2026-11-30): Added shared engineering rules for planning, approvals,
  implementation, validation, and reporting. Files: A `AGENTS.md`.
- `8f25f65` (2026-11-30): Configured Oxfmt to wrap prose at a print width of 92. Files: A
  `.oxfmtrc.json`.
- `b8ac5b9` (2026-11-30): Added two-space indentation settings for JSON files. Files: M
  `.editorconfig`.
- `e9c78d0` (2026-11-30): Cleaned up the hook configuration while retaining the pinned
  bundle and existing checks. Files: M `.pre-commit-config.yaml`.
- `fc7a75e` (2026-11-30): Added the repository license. Files: A `LICENSE`.
- `f1df642` (2026-11-30): Initialized repository documentation and development
  configuration. Files: A `.editorconfig`, A `.gitattributes`, A `.gitignore`, A
  `.pre-commit-config.yaml`, A `README.md`.

`A` means added, `M` modified, and `D` deleted. File names under `doc/` refer to the former
folder.
