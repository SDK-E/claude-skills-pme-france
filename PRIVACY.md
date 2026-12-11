# Privacy

This page covers the `pme-france` plugin and the skills in this repository, published by [SDK Enterprises](https://sdk.enterprises).

## The skills

The skills are instruction files that Claude reads. They collect nothing, send nothing and store nothing on their own.

## The two MCP servers the plugin adds

The Claude Code plugin also connects Claude to two public MCP servers run by SDK Enterprises. Each has its own privacy policy:

- France companies (Sirene and BODACC), `https://mcp-france.sdk.enterprises/mcp`: [privacy policy](https://github.com/SDK-E/mcp-france-entreprises/blob/main/PRIVACY.md).
- French public tenders (BOAMP and DECP), `https://mcp-marches.sdk.enterprises/mcp`: [privacy policy](https://github.com/SDK-E/mcp-marches-publics/blob/main/PRIVACY.md).

In short: tool calls are forwarded to the official open-data sources those servers read, the servers keep no requests or answers (no accounts, no cookies, no database), and the hosting platform may keep web server access logs for security.

## Contact

Questions or requests: hello@sdk.enterprises. You can also contact the CNIL (cnil.fr).
