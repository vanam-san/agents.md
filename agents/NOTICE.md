# Notice

The guardians in this folder are adapted from the projects below. The text was rewritten and
shortened for any project and coding agent, so none of the originals is responsible for it.

| Guardian      | Adapted from                                                                                         |
| ------------- | ---------------------------------------------------------------------------------------------------- |
| Code Review   | PR Review Toolkit (`code-reviewer`, `silent-failure-hunter`); Superpowers (`requesting-code-review`) |
| Security      | Sentry skills (`security-review`, `gha-security-review`); Agent Skills (`security-auditor`)          |
| Privacy       | Awesome Copilot (`gdpr-compliant`)                                                                   |
| QA            | PR Review Toolkit (`pr-test-analyzer`); Agent Skills (`test-engineer`)                               |
| Platform      | Awesome Copilot (`platform-sre-kubernetes`, `terraform-iac-reviewer`)                                |
| Delivery      | Agent Skills (`shipping-and-launch`)                                                                 |
| Product Owner | Agent Skills (`interview-me`, `spec-driven-development`)                                             |
| Developer     | Agent Skills (`ci-cd-and-automation`); Superpowers (`verification-before-completion`)                |
| Documentation | Agent Skills (`documentation-and-adrs`)                                                              |

## Sources and licences

| Project                                                                                                                     | Commit                                     | Licence                                   |
| --------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------ | ----------------------------------------- |
| [PR Review Toolkit](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/pr-review-toolkit) by Anthropic | `c9308d8f85c0dd11919e9c9620743e5246980241` | [Apache-2.0](./licenses/apache-2.0.txt)   |
| [Superpowers](https://github.com/obra/superpowers) by Jesse Vincent                                                         | `522986dabe61efd8bee711a6ffe30df679cf6195` | [MIT](./licenses/superpowers-mit.txt)     |
| [Sentry skills](https://github.com/getsentry/skills) by Sentry                                                              | `6bc9c0e69772c3511c424a063e78f396566927dd` | [Apache-2.0](./licenses/apache-2.0.txt)   |
| [Agent Skills](https://github.com/addyosmani/agent-skills) by Addy Osmani                                                   | `702dac3bb2282d8c88c003acb15070e21331cd08` | [MIT](./licenses/agent-skills-mit.txt)    |
| [Awesome Copilot](https://github.com/github/awesome-copilot) by GitHub and contributors                                     | `72b50b3a8e3730d0d4f715cb8202740894414f74` | [MIT](./licenses/awesome-copilot-mit.txt) |

## Security reference library

The guides in [`references/security/`](./references/security/) are unmodified copies from
Sentry skills at the commit above. Only their folders changed. Do not edit or reformat them.

- `application/` is derived from the
  [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) and licensed under
  [CC BY-SA 4.0](./references/security/application/LICENSE). An edited version must keep
  that licence and say what changed.
- `github-actions/` is licensed under
  [Apache-2.0](./references/security/github-actions/LICENSE).

The Sentry `security-review` skill itself refers to the CC BY-SA 4.0 licence as well, so
treat the parts of the Security guardian adapted from it as available under those terms too.

## Changes from the sources

- Bound to the approval rules in [AGENTS.md](../AGENTS.md). Guardians cannot commit, push,
  open issues or pull requests, or call each other, and work only in temporary copies. Only
  Documentation may leave files in a project.
- Made independent of `CLAUDE.md`, particular frameworks, and fixed file locations.
- Uncertain findings go in a separate "To verify" list instead of being dropped.
- Security: signed-in users count as possible attackers, and the `script:` input of
  `actions/github-script` counts as code.
- Privacy: retention periods are left to the project.
- Developer: weighs parallel jobs against their repeated setup, and never recommends
  dropping a check only to save time.

The guardian names and the split into roles follow
[SDLC Guardian Agents](https://github.com/vbomfim/sdlc-guardian-agents) by
[vbomfim](https://github.com/vbomfim).
