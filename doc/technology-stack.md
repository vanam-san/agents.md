# Technology stack and dependency versions

Generated from the tracked files and configuration.

## Technology Stack

| Technology | Version | Repository source |
| --- | --- | --- |
| Markdown | Unspecified | `AGENTS.md`, `README.md` |
| Mermaid | Unspecified | `doc/architecture.md` |
| Git | Unpinned | `.gitattributes`, `.gitignore` |

## Development Tools and Dependencies

| Tool or dependency | Version | Repository source |
| --- | --- | --- |
| EditorConfig | Unpinned | `.editorconfig` |
| Oxfmt | Unpinned | `.oxfmtrc.json` |
| pre-commit | Unpinned | `.pre-commit-config.yaml` |
| pre-commit-hooks | `v6.0.0` | `.pre-commit-config.yaml` |

## Additional Notes

This repository distributes Markdown instructions and has no application runtime or package
manifest. The pinned `pre-commit-hooks` revision provides checks for trailing whitespace,
final newlines, YAML validity, and large added files.
