# DesignMD Pro MCP server: installation guide for AI agents

This guide is for AI agents (Cline, Claude Code, Cursor, and similar) that install MCP
servers for a user. Follow the steps in order.

## Facts

- Server name: `designmdpro`
- Transport: Streamable HTTP (remote). There is nothing to download, build or run locally.
- Endpoint: `https://www.designmdpro.app/mcp`
  - Always use the `www` host. `https://designmdpro.app/mcp` redirects, and OAuth tokens
    are bound to the `www` URL.
- Authentication: optional.
  - Without credentials the server works on the anonymous public tier (rate-limited).
  - OAuth 2.1 (dynamic client registration) unlocks Pro tokens for Pro accounts. The
    client discovers it from `https://www.designmdpro.app/.well-known/oauth-protected-resource/mcp`.
  - Alternatively, an API key `dmdp_…` from <https://www.designmdpro.app/account/api-keys>
    can be sent as `Authorization: Bearer dmdp_…`.
- No environment variables, Node.js, Python or Docker are required.

## Step 1: add the server

Add this entry to the client's MCP settings file. In Cline, that is
`cline_mcp_settings.json` (open it from MCP Servers → Configure). Merge it into the
existing `mcpServers` object; do not remove other servers.

```json
{
  "mcpServers": {
    "designmdpro": {
      "type": "streamableHttp",
      "url": "https://www.designmdpro.app/mcp",
      "disabled": false
    }
  }
}
```

Use the field names your client expects:

| Client | Where | Entry |
| --- | --- | --- |
| Cline | `cline_mcp_settings.json` | `"designmdpro": { "type": "streamableHttp", "url": "https://www.designmdpro.app/mcp" }` |
| Cursor | `~/.cursor/mcp.json` or `.cursor/mcp.json` | `"designmdpro": { "url": "https://www.designmdpro.app/mcp" }` |
| Windsurf | `~/.codeium/windsurf/mcp_config.json` | `"designmdpro": { "serverUrl": "https://www.designmdpro.app/mcp" }` |
| VS Code | `.vscode/mcp.json` (top-level key `servers`, not `mcpServers`) | `"designmdpro": { "type": "http", "url": "https://www.designmdpro.app/mcp" }` |
| Claude Code | terminal | `claude mcp add --transport http designmdpro https://www.designmdpro.app/mcp` |
| Gemini CLI | terminal | `gemini extensions install https://github.com/designmdpro/mcp-manifest` |

## Step 2: (optional) sign in

Only if the user has a DesignMD Pro account and wants Pro tokens: let the client run its
OAuth flow when it prompts, and have the user sign in in the browser. Never ask the user
to paste a password or token into chat.

If the client cannot do OAuth and the user supplies an API key, add a header instead and
keep the key out of version control:

```json
"headers": { "Authorization": "Bearer dmdp_YOUR_KEY" }
```

## Step 3: verify

1. Confirm the client lists 6 tools: `search_websites`, `list_categories`, `list_tags`,
   `get_design_md`, `list_revisions`, `extract-color-palette`.
2. Call `search_websites` with `{ "query": "linear", "limit": 1 }`. A result with a
   `slug` means the server works.

## Troubleshooting

- `401` with a `WWW-Authenticate` header: the stored token is invalid or expired. Remove
  the credentials or sign in again. The server never silently downgrades an invalid token.
- `429`: the anonymous rate limit was hit. Wait a minute, or sign in / use an API key.
- Redirect or audience errors: make sure the URL uses `www.designmdpro.app`.
