# Decisions

## 2026-12-27: Guardians review, recommend, and leave

- **Reason:** reviewers need a shell and real tools to test their findings, but projects
  should not collect their files or installations. All their work is temporary; only
  approved documents stay.
- **Rejected:** read-only guardians without tools, guardians that add tests, and a Developer
  guardian that builds, because the main agent already does that within an approved plan.
  Developer now checks CI and tests instead.

## 2026-12-27: Call guardians only when a trigger matches

- **Reason:** reviews by a fresh agent catch more, but running every guardian on every task
  costs time and tokens for little gain.
- **Rejected:** the fixed pipeline used by the source project, which runs four reviewers
  after every implementation.

## 2026-12-27: Replace the generated `doc/` folder with `codemap/`

- **Reason:** `doc/` was easily confused with `docs/`, and regenerating every file for each
  change repeated Git and went stale. One guardian now updates only what a change affects.
- **Rejected:** dropping the technology stack, log, and release files, and logging every
  commit.

## 2026-12-27: Adapt established agents instead of installing them

- **Reason:** the published originals conflict with the approval rules or assume one tool or
  framework. Fixed copies also cannot change without review. The cost is that improvements
  must be brought in by hand.
- **Rejected:** installing the original plugins, and basing the guardians on SDLC Guardian
  Agents, which is little used and has no licence file.
