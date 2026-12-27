# Technology stack

This repository distributes Markdown instructions. It has no application runtime, package
manifest, or lockfile.

## Formats

| Technology        | Version     | Source                                          |
| ----------------- | ----------- | ----------------------------------------------- |
| Markdown          | Unspecified | `AGENTS.md`, `README.md`, `agents/`, `codemap/` |
| Mermaid           | Unspecified | `codemap/README.md`                             |
| YAML front matter | Unspecified | `agents/*-guardian.md`, for Claude Code         |
| TOML              | Unspecified | `agents/codex/*.toml`, for Codex                |

## Tools

| Tool             | Version  | Source                         |
| ---------------- | -------- | ------------------------------ |
| Git              | Unpinned | `.gitattributes`, `.gitignore` |
| EditorConfig     | Unpinned | `.editorconfig`                |
| Oxfmt            | Unpinned | `.oxfmtrc.json`                |
| pre-commit       | Unpinned | `.pre-commit-config.yaml`      |
| pre-commit-hooks | `v6.0.0` | `.pre-commit-config.yaml`      |
| crisp            | `v1.0.0` | `.pre-commit-config.yaml`      |

`pre-commit-hooks` checks trailing whitespace, final newlines, YAML validity, and large
added files. `crisp` checks commit messages.

## Included material

Guardians are adapted from other projects at fixed commits, listed in the
[notice](../agents/NOTICE.md). The security guides in `agents/references/security/` are
unmodified copies from Sentry skills at commit `6bc9c0e`.
