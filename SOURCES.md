# Sources and provenance

Checked on 2026-09-14.

## Google Ads connector

- [Google's official Google Ads MCP repository](https://github.com/googleads/google-ads-mcp)
- Snapshot reviewed: `7a40eae9655194a84d5291c63af817bb20d02ea8`
- The server's published tool surface at this snapshot is `search`, `get_resource_metadata`, and `list_accessible_customers`.
- [Google Ads API developer token guide](https://developers.google.com/google-ads/api/docs/get-started/dev-token)
- [Google Ads API access levels](https://developers.google.com/google-ads/api/docs/access-levels)

## PPC skills

- [PPC AI Skills](https://github.com/fourteenwm/ppc-ai-skills) by Kurt Henninger
- Snapshot bundled: `90f0e419f2d820789d5e50eee1237ab9fd14dfc6`
- License: MIT. See `third-party/PPC-AI-SKILLS-LICENSE.txt`.

## Codex setup

- [Official OpenAI skill documentation](https://developers.openai.com/codex/skills)
- [Official OpenAI MCP documentation](https://developers.openai.com/codex/mcp)

Codex discovers repository skills under `.agents/skills`. Its local MCP clients share configuration through `config.toml`, including project-scoped `.codex/config.toml` for trusted projects.
