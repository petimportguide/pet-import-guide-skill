# Pet Import Guide skill

Helps answer international pet travel requirements, airline pet policies, and tracked rule changes. It instructs a compatible assistant to retrieve factual answers from Pet Import Guide's live interface rather than answering from memory, and to disclose unavailable or incomplete results.

## Install

```bash
npx skills add petimportguide/pet-import-guide-skill
```

Requires Node.js 22.20 or higher.

## How it works

This skill provides query instructions and example calls. It does not package route records or rule snapshots: the data stays on Pet Import Guide's servers (350 routes, each checked against official sources and dated), so answers always reflect the latest verified record.

Live requests contact a third-party service operated by this repository's publisher (Pet Import Guide). Only the public catalog identifiers needed for the lookup are sent (from_slug, to_slug, pet, or airline_slug), following the authorization and data-minimization rules in `skills/pet-import-guide/SKILL.md`.

Installing this skill does not automatically configure an MCP connection, grant network access, or provide credentials. Use a configured MCP client with credentials from your platform's secure integration settings (a free API key is optional until 2027-01-15 and required afterward; get one at https://petimportguide-mcp.pages.dev/key), or use the no-key REST fallback at https://petimportguide.com/api/v1/routes.json.

Quotes and transporter referrals happen outside this skill. Only when a user explicitly asks for one, the assistant may link https://petimportguide.com/get-a-quote/.

## Links

- Website: https://petimportguide.com
- MCP server: https://petimportguide-mcp.pages.dev/mcp
- REST API: https://petimportguide.com/api/
- Datasets (CC BY 4.0): GitHub `petimportguide/pet-import-guide-data`, Hugging Face `petimportguide/pet-import-rule-changes`, Zenodo DOI `10.5281/zenodo.24410640`

## License

MIT (this skill). The underlying data is CC BY 4.0.
