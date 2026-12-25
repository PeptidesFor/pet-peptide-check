# Pet peptide check

Helps Claude with two jobs for owners who read about peptides for a dog, cat or horse: checking what a shop shows about its products, and preparing for the talk with the vet. It adds two skills and one read-only server.

## What is inside

- **Skill `check-pet-peptide-seller`:** seven checks for any shop that sells peptides for dogs, cats or horses, and how to read a lab report.
- **Skill `prepare-pet-peptide-vet-visit`:** a one-page note for the vet, with what the owner is considering or already giving and what to ask.
- **Server `peptides-for-pets`** (`https://peptidesfor.dog/api/mcp/`, no sign-in), with four lookups: check a seller, list sellers, look up a peptide, look up a condition.

## What it sends and fetches

Claude sends the server only what a lookup needs: a shop, peptide or condition name, and the animal. The note for the vet stays in the conversation. The server returns text from peptidesfor.dog, peptidesfor.cat and peptidesfor.horse, with links to those pages. It records which lookup was used, the animal and whether there was an answer. It does not record what was typed. For a shop we have not checked, the skill asks Claude to open that shop's own pages and the FDA's site.

## What it does not do

It gives no doses, amounts or schedules, does not claim that any peptide works, and does not replace a vet. No peptide sold for pets is FDA-approved or officially tested in them.

A seller answer links to the shop. Some of those links pay us a commission, and each one says whether it does. Payment changes neither the checks nor the order.

## Install

**Status, 25 December 2026:** the server is not live yet, so the lookups below work only after it is released.

**Claude Code**, for people who can open this repository:

```
/plugin install pet-peptide-check --marketplace IvanZidov/pet-peptide-check
```

**Claude app or claude.ai**, the lookups only: [add the connector](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Peptides%20For%20Pets&connectorUrl=https%3A%2F%2Fpeptidesfor.dog%2Fapi%2Fmcp%2F).

## What is where

| Path | What it is |
|---|---|
| `plugins/pet-peptide-check/` | The plugin: both skills, the server connection and the icon |
| `.claude-plugin/marketplace.json` | Lets Claude Code install the plugin from this repository |
| `server.json` | The entry for the public MCP registry, not submitted yet |
| `docs/server.md` | The four lookups and where the server's code is |
| `evals/evals.json` | Test questions for the skills, with what a good answer does |

## Before a release

1. Run `claude plugin validate .` and `claude plugin validate plugins/pet-peptide-check`.
2. Ask Claude the questions in `evals/evals.json` with the plugin installed.
3. Raise `version` in `plugins/pet-peptide-check/.claude-plugin/plugin.json`.

A public listing also needs a licence, which has not been chosen.
