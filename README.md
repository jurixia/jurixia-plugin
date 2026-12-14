# Jurixia Plugin

Official plugin bundle for **[Jurixia AI](https://jurixia.com/ai)** (`https://jurixia.com/mcp`) — connecting AI coding agents and chat assistants to exact, dated, section-by-section Swedish statutes, upcoming amendments, preparatory works (*förarbeten*), Swedish court rulings, EU directives/case law, and citation validation.

## Included Capabilities

- **Remote MCP Server (`https://jurixia.com/mcp`)** — Streamable HTTP with OAuth 2.0 (`/oauth/authorize`, `/oauth/token`) and Bearer API key support (`/anslut`):
  - **Swedish Law & Amendments:** `search_law`, `get_law`, `get_paragraphs`, `list_amendments`, `laws_in_force`, `get_proposition`
  - **Swedish Case Law:** `find_rulings`, `search_rulings`, `get_ruling`
  - **EU Law & Case Law:** `eu_directives`, `search_eu`, `get_eu_act`, `get_eu_case`
  - **Citation Checking & Monitoring:** `validate_citations`, `list_watches`, `watch`, `unwatch`, `connection_status`
- **Skill (`skills/jurixia-swedish-law/SKILL.md`)** — Guides AI agents to ground Swedish/EU legal analysis in dated primary sources and preserve section-level citation links.

## Requirements

- An active **Jurixia subscription**: <https://jurixia.com/subscription>
- Sign in via OAuth 2.0 when prompted by your client (valid for 30 days), or generate a Bearer API key at <https://jurixia.com/anslut> for clients that do not support OAuth.

## Installation

### Google Antigravity
Install locally for testing:
```bash
agy plugin validate --strict .
agy plugin install .
```
Or install from the Antigravity Marketplace once published.

### Claude Code / Claude Directory
- Remote MCP Connector URL: `https://jurixia.com/mcp`
- CLI:
  ```bash
  claude mcp add --transport http jurixia https://jurixia.com/mcp
  ```
- Plugin manifest included at `.claude-plugin/plugin.json` and `.mcp.json`.

### Cursor
- Plugin manifest included at `.cursor-plugin/plugin.json`.

### Official MCP Registry
- Registry metadata included at `server.json` (`npx mcp-publisher publish server.json`).

## Links

- AI Integration Docs: <https://jurixia.com/ai> (English: <https://jurixia.com/ai?lang=en>)
- Agent-readable docs: <https://jurixia.com/ai.md> · <https://jurixia.com/llms.txt>
- Contact: <mailto:info@jurixia.com>
