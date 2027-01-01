# Working on this repository

| Path | What it is |
|---|---|
| `plugins/pet-peptide-check/` | The plugin: both skills, the server connection and the icon |
| `.claude-plugin/marketplace.json` | Lets Claude Code install the plugin from this repository |
| `server.json` | The entry for the public MCP registry |
| `evals/evals.json` | Test questions for the skills, with what a good answer does |
| `docs/` | The guides |

## Before a release

1. Run `claude plugin validate .` and `claude plugin validate plugins/pet-peptide-check`.
2. Ask Claude the questions in `evals/evals.json` with the plugin installed.
3. Raise `version` in `plugins/pet-peptide-check/.claude-plugin/plugin.json` and add a line to `CHANGELOG.md`.

The content rules are in [how to help](https://github.com/peptidesfor/.github/blob/main/CONTRIBUTING.md#rules-for-the-content).
