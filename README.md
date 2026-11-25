<p align="center"><img src="assets/logo.png" width="96" height="96" alt="DesignMD Pro"></p>

# DesignMD Pro MCP server

Distribution manifests for the hosted [DesignMD Pro](https://www.designmdpro.app) MCP
server, a curated library of `DESIGN.md` design-system specs extracted from real websites.
Your agent can search the library, read a site's colors, typography, spacing, radii and
component guidance, compare revisions, and extract a live site's color palette.

- Endpoint: `https://www.designmdpro.app/mcp` (Streamable HTTP)
- Authentication: none required; optional OAuth 2.1 or API key for Pro
- Docs: <https://www.designmdpro.app/integrations/mcp>

## Install

[![Install in Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=designmdpro&config=eyJ1cmwiOiJodHRwczovL3d3dy5kZXNpZ25tZHByby5hcHAvbWNwIn0=)
[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_MCP-0098FF?logo=visualstudiocode&logoColor=white)](https://insiders.vscode.dev/redirect/mcp/install?name=designmdpro&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A//www.designmdpro.app/mcp%22%7D)

### JSON config

Most clients accept this block (Cursor `~/.cursor/mcp.json`, Cline, and any client that
reads an `mcpServers` map with a remote `url`):

```json
{
  "mcpServers": {
    "designmdpro": {
      "url": "https://www.designmdpro.app/mcp"
    }
  }
}
```

Field names differ per client:

| Client | Config |
| --- | --- |
| Cursor | `~/.cursor/mcp.json`: `{ "mcpServers": { "designmdpro": { "url": "https://www.designmdpro.app/mcp" } } }` |
| VS Code | `.vscode/mcp.json`: `{ "servers": { "designmdpro": { "type": "http", "url": "https://www.designmdpro.app/mcp" } } }` |
| Windsurf | `~/.codeium/windsurf/mcp_config.json`: `{ "mcpServers": { "designmdpro": { "serverUrl": "https://www.designmdpro.app/mcp" } } }` |
| Cline | `cline_mcp_settings.json`: `{ "mcpServers": { "designmdpro": { "type": "streamableHttp", "url": "https://www.designmdpro.app/mcp" } } }` |
| Claude Desktop / claude.ai | Settings → Connectors → Add custom connector → URL `https://www.designmdpro.app/mcp` |
| Claude Code | `claude mcp add --transport http designmdpro https://www.designmdpro.app/mcp`, or `/plugin marketplace add designmdpro/mcp-manifest` then `/plugin install designmdpro@designmdpro` |
| Gemini CLI | `gemini extensions install https://github.com/designmdpro/mcp-manifest` |
| DesignMD Pro CLI | `npx designmdpro mcp install` (writes the config for your IDE) |

Always use the `www` host: the apex domain redirects, and OAuth tokens are bound to
`https://www.designmdpro.app/mcp`.

## Features

| Tool | What it does |
| --- | --- |
| `search_websites` | Search the library by name, domain, description, category or tags |
| `list_categories` | Categories with design-system counts |
| `list_tags` | Design and product tags with counts |
| `get_design_md` | A site's `DESIGN.md` by slug, as Markdown or structured JSON tokens, filtered by section or pinned to a version |
| `list_revisions` | Revision history of a site's `DESIGN.md` |
| `extract-color-palette` | Frequency-ranked, role-classified palette from a public website's HTML and CSS |

All library tools are read-only (`readOnlyHint: true`, `destructiveHint: false`). Only
`extract-color-palette` reaches outside the library (`openWorldHint: true`): DesignMD Pro's
servers fetch the public URL you pass; private and internal addresses are rejected.

The server also provides prompts (`style_like_site`, `compare_design_systems`,
`extract_site_palette`, `restyle_from_reference`, `explore_design_directions`) and Agent
Skills over the MCP Skills extension (`restyle-from-reference`, `design-direction-explorer`).

## Authentication and permissions

| Tier | How | What you get |
| --- | --- | --- |
| Anonymous | No credentials | Public library, public token previews, rate-limited per IP |
| Signed in (OAuth 2.1) | Your client opens the DesignMD Pro sign-in in the browser | Same as your account; Pro accounts get every token and revision |
| API key | `Authorization: Bearer dmdp_…` from [account/api-keys](https://www.designmdpro.app/account/api-keys) | Same as the key owner's account |

OAuth details:

- Protected resource metadata: `https://www.designmdpro.app/.well-known/oauth-protected-resource/mcp`
- Authorization server: `https://www.designmdpro.app/api/auth` (authorization code + PKCE,
  dynamic client registration and client ID metadata documents)
- The token only identifies your account so the server can apply your plan. Every tool is
  read-only: the server never changes your account or data, and it requests no access to
  your files, shell or other services.
- An invalid or expired token gets `401` with a `WWW-Authenticate` header; it is never
  silently treated as anonymous.

## Privacy and terms

- Privacy policy: <https://www.designmdpro.app/privacy>
- Terms of service: <https://www.designmdpro.app/terms>

## Feedback and support

- Issues: <https://github.com/designmdpro/mcp-manifest/issues>
- Email: support@designmdpro.app

## Files in this repository

| File | Used by |
| --- | --- |
| `server.json` | Official MCP Registry (and registries that mirror it, such as GitHub's) |
| `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json` | Claude Code plugins |
| `.cursor-plugin/plugin.json`, `.cursor-plugin/marketplace.json`, `mcp.json` | Cursor Marketplace |
| `gemini-extension.json` | Gemini CLI extensions |
| `llms-install.md` | Cline and other agents that install servers for you |

## License

MIT for the files in this repository. Use of the hosted service is governed by the
[DesignMD Pro terms](https://www.designmdpro.app/terms).
