# Jurixia Plugin

Official plugin bundle for **[Jurixia AI](https://jurixia.com/ai)** (`https://jurixia.com/mcp`) — connecting AI coding agents and chat assistants to exact, dated, section-by-section Swedish statutes, upcoming amendments, preparatory works (*förarbeten*), Swedish court rulings, EU directives/case law, and citation validation.

## Included Capabilities

- **Remote MCP Server (`https://jurixia.com/mcp`)** — Streamable HTTP with OAuth 2.0 (`/oauth/authorize`, `/oauth/token`, RFC 7591 Dynamic Client Registration) and Bearer API key support (`/anslut`):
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
```bash
agy plugin validate .
agy plugin install .
```

### Kimi Code (CLI / Desktop)
```text
/plugins install https://github.com/xiaohan-gif/jurixia-plugin
```

### Claude Code / Claude Directory
```bash
claude mcp add --transport http jurixia https://jurixia.com/mcp
```
Plugin manifest included at `.claude-plugin/plugin.json` and `.mcp.json`.

### Cursor
Plugin manifest included at `.cursor-plugin/plugin.json`.

### VS Code (GitHub Copilot) & Codex
- **Codex CLI:**
  ```bash
  codex mcp add jurixia --url https://jurixia.com/mcp
  codex mcp login jurixia
  ```
- **VS Code:** Add remote HTTP MCP server `https://jurixia.com/mcp` (`"type": "http"`).

### Windsurf, Zed & Continue
- **Windsurf (`mcp_config.json`):** `{"mcpServers":{"jurixia":{"serverUrl":"https://jurixia.com/mcp"}}}`
- **Zed (`context_servers`):** Add `https://jurixia.com/mcp` in settings.
- **Continue (`config.yaml`):**
  ```yaml
  mcpServers:
    - name: jurixia
      type: streamable-http
      url: https://jurixia.com/mcp
      requestOptions:
        headers:
          Authorization: Bearer ${{ secrets.JURIXIA_API_KEY }}
  ```

### Official MCP Registry
Registry metadata included at `server.json` (`io.github.xiaohan-gif/jurixia`).

## Links

- AI Integration Docs: <https://jurixia.com/ai> (English: <https://jurixia.com/ai?lang=en>)
- Connect / Manage Keys: <https://jurixia.com/anslut>
- Agent-readable docs: <https://jurixia.com/ai.md> · <https://jurixia.com/llms.txt>
- Contact: <mailto:info@jurixia.com>
