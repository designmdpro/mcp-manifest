# DesignMD Pro Copilot Plugin

Connect GitHub Copilot to the public [DesignMD Pro](https://www.designmdpro.app/mcp) MCP server and three design-system Agent Skills based on the `DESIGN.md` format (`google-labs-code/design.md`).

- **MCP endpoint**: `https://www.designmdpro.app/mcp` (Streamable HTTP, stateless)
- **Authentication**: Optional. Anonymous access is enabled with per-IP rate limits for the public tier. OAuth 2.1 (PKCE S256 + Dynamic Client Registration) or a user-configured `dmdp_` API key unlocks Pro content.
- **License**: MIT (plugin manifest and bundled skills)

## Installation

Install from the Awesome Copilot marketplace:

```bash
copilot plugin install designmdpro@awesome-copilot
```

## Bundled Skills

| Skill | Purpose |
| --- | --- |
| `bootstrap-design-system` | Create a project `DESIGN.md` and page overrides from a product brief, then implement the theme layer after confirmation. |
| `design-direction-explorer` | Present visual directions and palettes for review before modifying project files. |
| `restyle-from-reference` | Restyle an existing project from a chosen site's `DESIGN.md` and audit for leftover styles. |

## MCP Tools

All catalog tools are read-only (`readOnlyHint: true`, `destructiveHint: false`). Only `extract_color_palette` fetches an external public URL (`openWorldHint: true`); private and internal network addresses are rejected by the server.

| Tool | Description | Access |
| --- | --- | --- |
| `search_websites` | Search the library by name, domain, description, category, or tags; filter by Free or Pro. | Anonymous / Free / Pro |
| `list_categories` | List design-system categories with item counts. | Anonymous / Free / Pro |
| `list_tags` | List controlled style and trait tags with item counts. | Anonymous / Free / Pro |
| `get_design_md` | Fetch a site's `DESIGN.md` by slug (full or selected sections, Markdown or structured JSON, latest or historical version). | Anonymous / Free (Pro sites return prose + token preview); Pro (full tokens and archived versions) |
| `export_design_mds` | Export multiple `DESIGN.md` entries in a single request. | Anonymous / Free / Pro (follows site tier rules) |
| `list_revisions` | List published revision history and metadata for a site's `DESIGN.md`. | Anonymous / Free (archived changelogs of Pro sites require Pro) |
| `compare_design_systems` | Compare 2–4 sites side by side across colors, typography, radii, spacing, and components. | Anonymous / Free / Pro (follows site tier rules) |
| `find_industry_design_system` | Build a starting `DESIGN.md` from a product description or industry with reference sites. | Anonymous / Free / Pro |
| `extract_color_palette` | Extract a frequency-ranked, role-classified palette from a public URL via static HTML/CSS analysis. | Pro only |

## Authentication and Tier Limits

This plugin does not store credentials or API keys in `mcp.json`.

- **Anonymous (default)**: Works immediately without an account. Rate-limited per IP and scoped to public-tier design systems and previews.
- **OAuth 2.1**: Supported via standard MCP discovery (`https://www.designmdpro.app/.well-known/oauth-protected-resource/mcp`) for clients that support OAuth sign-in.
- **API key fallback**: Clients without OAuth can configure an `Authorization: Bearer dmdp_…` header locally in their MCP client settings using a key from [designmdpro.app/account/api-keys](https://www.designmdpro.app/account/api-keys).

## Documentation

- MCP integration reference: <https://www.designmdpro.app/mcp>
- Public manifest repository: <https://github.com/designmdpro/mcp-manifest>
