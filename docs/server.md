# The server

**Not live yet.** Address: `https://peptidesfor.dog/api/mcp/` (Streamable HTTP, read-only, no sign-in). Keep the last slash.

| Lookup | Send | Returns |
|---|---|---|
| `check_pet_peptide_seller` | `seller` (name or address), `animal` if known | Seven checks, what its lab reports cover, and a shop link marked paid or not paid |
| `list_pet_peptide_sellers` | `animal`, `peptide` if known | Sellers, ordered by how many checks each passes |
| `look_up_pet_peptide` | `peptide`, `animal` | What is known, risks and sources |
| `look_up_pet_condition` | `condition`, `animal` | Warning signs, what vets do, and the full page |

`animal` is `dog`, `cat` or `horse`.

Every lookup is marked read-only. When a name is not found, the answer lists names that would work.

## Where the answers come from

The server runs inside our websites and reads the same facts as the pages, so a correction changes the page and the answer together. Its code is not in this repository.

## For registries

`server.json` is our entry for the [official MCP registry](https://registry.modelcontextprotocol.io). It is not submitted yet.
