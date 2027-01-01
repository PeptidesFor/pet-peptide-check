# The server

The server's address is `https://peptidesfor.dog/api/mcp/`. Keep the last slash. It uses Streamable HTTP, is read-only and needs no sign-in.

| Lookup | Send | Returns |
|---|---|---|
| `check_pet_peptide_seller` | `seller` (name or address), `animal` if known | Seven checks, what its lab reports cover, and a shop link marked paid or not paid |
| `list_pet_peptide_sellers` | `animal`, `peptide` if known | Shops, ordered by how many checks each passes |
| `look_up_pet_peptide` | `peptide`, `animal` | What is known, risks and sources |
| `look_up_pet_condition` | `condition`, `animal` | Warning signs, what vets do, and the full page |

`animal` is `dog`, `cat` or `horse`.

Every lookup is marked read-only. When a name is not found, the answer lists names that would work.

## Where the answers come from

The server runs inside our websites and reads the same facts as the pages, so a correction changes the page and the answer together. Its code is not in this repository.

## For registries

The server is in the [official MCP registry](https://registry.modelcontextprotocol.io) as [`dog.peptidesfor/pet-peptide-check`](https://registry.modelcontextprotocol.io/v0/servers?search=dog.peptidesfor). `server.json` is that entry.
