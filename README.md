![Pet peptide check, by Peptidesfor](assets/social-preview.png)

# Pet peptide check

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-peptidesfor-pet-peptide-check-ca63eb64/badge.svg)](https://www.tensorblock.co/mcp/servers/github-peptidesfor-pet-peptide-check-ca63eb64)

Two skills and one server that let Claude check a shop selling peptides for dogs, cats or horses, and help you get ready to talk to your vet. They give no doses.

> The server is live. The skills also run without it: then they check a shop by reading the shop's own pages. Steps for each app are on [peptidesfor.dog/ai](https://peptidesfor.dog/ai/).

## What you can ask

- "Is this shop that sells BPC-157 for dogs legit?"
- "Read this lab report. Is it for the product I would get?"
- "Which shops for cats show a lab report?"
- "My dog has a torn ACL and I'm thinking about a peptide. What do I ask the vet?"

More in [examples](docs/examples.md).

![An example answer: VetBiologix passes 5 of 7 checks](assets/example-answer.png)

## Install

**Claude Code**, skills and server together:

```
/plugin install pet-peptide-check --marketplace PeptidesFor/pet-peptide-check
```

**Claude on the web or phone**, the lookups only: [add the connector](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Peptides%20For%20Pets&connectorUrl=https%3A%2F%2Fpeptidesfor.dog%2Fapi%2Fmcp%2F).

Other apps are in the [install guide](docs/install.md).

## What is inside

| Part | What it does |
|---|---|
| Skill [`check-pet-peptide-seller`](plugins/pet-peptide-check/skills/check-pet-peptide-seller/SKILL.md) | Runs seven checks on a shop and reads a lab report |
| Skill [`prepare-pet-peptide-vet-visit`](plugins/pet-peptide-check/skills/prepare-pet-peptide-vet-visit/SKILL.md) | Writes a one-page note for the vet |
| Server `peptides-for-pets` | Four read-only lookups: one shop, a list of shops, a peptide, a condition |

## What it will not do

- Give a dose, amount, schedule or mixing instructions.
- Say that a peptide works, helps or is safe. None of the peptides these shops sell is FDA-approved or officially tested in pets.
- Call a shop a scam. It says what the shop does not show.
- Replace your vet. If your animal is suddenly much worse, phone one now.

## Paid links

A shop answer from the server links to that shop. Some of those links pay us a commission, and each one says "Paid link" or "Not a paid link". Payment changes neither the checks nor the order. [How we make money](https://peptidesfor.dog/about/how-we-make-money/)

## Documentation

- [Install guide](docs/install.md)
- [Examples](docs/examples.md)
- [The server and its four lookups](docs/server.md)
- [The seven checks](docs/seven-checks.md)
- [Privacy](docs/privacy.md)
- [Working on this repository](docs/development.md)
- [Changes](CHANGELOG.md)

## Licence

The code and text here are under the [MIT licence](LICENSE). The Peptidesfor name, logo and animal drawings are not.

## Help and corrections

Found a wrong fact? [Tell us](https://peptidesfor.dog/about/corrections/) or open an issue. To take part, read [how to help](https://github.com/PeptidesFor/.github/blob/main/CONTRIBUTING.md).

Made by [Peptidesfor](https://github.com/PeptidesFor): [peptidesfor.dog](https://peptidesfor.dog), [peptidesfor.cat](https://peptidesfor.cat) and [peptidesfor.horse](https://peptidesfor.horse).
