# Install the Algizian MCP server (instructions for an AI assistant)

You are asked to connect the Algizian MCP server. It is a remote server: there is nothing to clone, build or run locally. You only register its URL with the MCP client you run in, and the person signs in once in a browser.

## Facts

- Server name to use: `algizian`
- URL: `https://id.algizian.com/mcp`
- Transport: streamable HTTP (not SSE, not stdio)
- Authentication: OAuth 2.1 with PKCE. The client registers itself (dynamic client registration or a client ID metadata document). No API key, no environment variable and no token is needed.
- Documentation: https://algizian.com/docs/mcp

## Steps

1. Do not ask the person for a password, token or API key; none is used. Never write a secret into a configuration file.
2. Add the server to your client's MCP configuration with the server name `algizian` and the URL `https://id.algizian.com/mcp`.
   - Cline: edit `cline_mcp_settings.json` (MCP Servers icon, Configure, Remote Servers) and add exactly this entry, keeping the other servers:

```json
{
  "mcpServers": {
    "algizian": {
      "type": "streamableHttp",
      "url": "https://id.algizian.com/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

   - Other clients: the same entry in their own format is in [README.md](README.md) (Claude Code, Cursor, VS Code, Codex, Windsurf).
3. The `type` must be `streamableHttp` (Cline) or `http` (Claude Code, VS Code). A missing type may be read as the older SSE transport, which this server does not use.
4. Tell the person that the first call to a protected tool opens a browser window for sign-in, and ask them to complete it. Use the client's own sign-in action (in Cline, Authorize OAuth for the server).
5. Check the connection with a tool that needs no sign-in: call `about_algizian`. It returns a short description of Algizian. Then call `list_docs` to see the documentation topics.
6. After sign-in, call `whoami`: it shows which account the assistant acts for.

## If something fails

- HTTP 401 on a protected tool before sign-in is expected; it starts the sign-in.
- If the client reports that it cannot register itself, check that it supports OAuth for remote HTTP servers; update the client.
- If sign-in loops, remove the server entry, add it again and sign in once more.
- Do not retry in a loop; report the exact error text to the person.

## What the server offers

The Algizian MCP server lets an AI assistant read the Algizian documentation without signing in, and, after you sign in, manage your organizations, tenants, OAuth clients, users and sign-in providers on your behalf.

Tools that need no sign-in:

- Learn what Algizian is, who it is for and the ways to use it: `about_algizian`, `ways_to_use`, `how_to_get_started`, `get_pricing`.
- Read the documentation: `list_docs`, `get_docs_page`, `search_docs`, `read_docs`.
- Get step-by-step help: `get_quick_start` (sign users in to an app), `explain_integration` (any language, PKCE and token exchange), `explain_terraform` (manage Algizian as code).
