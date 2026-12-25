# The server

Address: `https://peptidesfor.dog/api/mcp/` (Streamable HTTP, read-only, no sign-in). Keep the last slash.

| Lookup | Send | Returns |
|---|---|---|
| `check_pet_peptide_seller` | `seller` (name or address), `animal` if known | Seven checks, what its lab reports cover, and a shop link marked paid or not paid |
| `list_pet_peptide_sellers` | `animal`, `peptide` if known | Sellers, ordered by how many checks each passes |
| `look_up_pet_peptide` | `peptide`, `animal` | What is known, risks and sources |
| `look_up_pet_condition` | `condition`, `animal` | Warning signs, what vets do, and the full page |

`animal` is `dog`, `cat` or `horse`.

## Where its code is

The server runs inside the website, in the `peptides-for-pets` repository: `web/app/api/mcp/` and `web/lib/mcp/`, with notes in `web/MCP.md`. It reads the same data as the pages, so an update to a seller changes the page and the answer together. A copy here would go out of date.
