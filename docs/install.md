# Install guide

The server's address is `https://peptidesfor.dog/api/mcp/`. Keep the last slash. It needs no account or key.

## Claude Code

Skills and server together:

```
/plugin install pet-peptide-check --marketplace PeptidesFor/pet-peptide-check
```

The server alone:

```
claude mcp add --transport http peptides-for-pets https://peptidesfor.dog/api/mcp/
```

## Claude on the web or phone

1. Open [this link](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Peptides%20For%20Pets&connectorUrl=https%3A%2F%2Fpeptidesfor.dog%2Fapi%2Fmcp%2F), or go to Settings, Connectors, Add custom connector.
2. Check that the address is the one above, and add it.
3. Ask: "Use Peptides For Pets to check a shop for my dog."

This adds the lookups. The two skills come with the plugin.

## Another app that takes MCP servers

Most apps read a file with this shape. Your app's own guide says where the file goes.

```json
{
  "mcpServers": {
    "peptides-for-pets": {
      "type": "http",
      "url": "https://peptidesfor.dog/api/mcp/"
    }
  }
}
```

**Gemini CLI**, the lookups only:

```
gemini extensions install https://github.com/PeptidesFor/pet-peptide-check
```

## An app that reads skills but not plugins

Copy the two folders in `plugins/pet-peptide-check/skills/` into your app's skills folder. Each holds one `SKILL.md`. Without the server, they read the shop's own pages instead.

## If something goes wrong

| You see | Try |
|---|---|
| "Not found" or no connection | Check the last slash. |
| The skill does not start | Name it: "Use the check-pet-peptide-seller skill" |
| A shop is not covered | The assistant gets the seven checks to do by hand |
