# Algizian MCP server

Algizian is an OAuth 2.1 and OpenID Connect server with social sign-in (Google, Microsoft, Apple) for startups, game publishers and app developers.

The Algizian MCP server lets an AI assistant read the Algizian documentation without signing in, and, after you sign in, manage your organizations, tenants, OAuth clients, users and sign-in providers on your behalf.

- **Endpoint:** `https://id.algizian.com/mcp` (streamable HTTP)
- **Website:** https://algizian.com
- **Documentation:** https://algizian.com/docs/mcp
- **Sign-in:** OAuth 2.1 with PKCE; dynamic client registration and client ID metadata documents are supported, so most clients connect with only the URL.

Sign in happens in your browser the first time a protected tool is used (Google, Microsoft or Apple). No password or API token is pasted into the chat.

This repository holds the connection guides, the logo and the registry entry for the server. The server itself runs at the endpoint above.

## What you can do

93 tools in all (11 without signing in).

### Without signing in (11 tools)

- Learn what Algizian is, who it is for and the ways to use it: `about_algizian`, `ways_to_use`, `how_to_get_started`, `get_pricing`.
- Read the documentation: `list_docs`, `get_docs_page`, `search_docs`, `read_docs`.
- Get step-by-step help: `get_quick_start` (sign users in to an app), `explain_integration` (any language, PKCE and token exchange), `explain_terraform` (manage Algizian as code).

### After you sign in

- **Organizations and members:** create an organization, invite or remove members, set roles, read usage and billing status.
- **Tenants:** create, read, update and delete tenants; branding and logo; custom domains; signing keys; an overview of counts.
- **Sign-in providers and email sign-in:** turn Google, Microsoft and Apple on or off, use your own provider apps, set up email-code sign-in and send a test mail.
- **OAuth clients:** create, change and delete public or confidential clients and rotate their secrets.
- **Users:** list, create, block, unblock, sign out everywhere, unlink an identity, delete.
- **Access control:** invitations, allowed email addresses and domains, scopes and their consent-screen descriptions.
- **Machine access:** service accounts, organization API tokens, and test-login tokens for automated tests.
- **Audit:** the sign-in audit trail of a tenant and the administration history of an organization.

Destructive actions (deleting a tenant or organization, rotating a signing key, changing the owner) need your confirmation and an emailed code on top of the sign-in.

### Try these prompts

- "What is Algizian and how do I add sign-in with Google to my app?"
- "List my tenants and show which sign-in providers are on."
- "Create a tenant called acme-app and a public client with the redirect http://localhost:3000/callback."

## Connect

### Claude

Open the listing at https://claude.ai/directory/algizian and choose Connect. To add it by hand, use Add custom connector in your Claude settings and enter `https://id.algizian.com/mcp`.

### ChatGPT

In ChatGPT, open Settings, then Connectors, and create a custom connector (on plans that offer custom connectors, developer mode may need to be turned on first). Enter `https://id.algizian.com/mcp` as the server URL, choose OAuth for authentication and sign in when asked.

### Claude Code

```bash
claude mcp add --transport http algizian https://id.algizian.com/mcp
```
Then run `/mcp` inside Claude Code (or `claude mcp login algizian` in your shell) and sign in in the browser. To share the server with a project, add `--scope project`; it is written to `.mcp.json`:

```json
{"mcpServers": {"algizian": {"type": "http", "url": "https://id.algizian.com/mcp"}}}
```

### Cursor (now Grok Build)

Add this to `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "algizian": { "url": "https://id.algizian.com/mcp" }
  }
}
```

Or paste this install link into your browser's address bar:

```
cursor://anysphere.cursor-deeplink/mcp/install?name=algizian&config=eyJ1cmwiOiJodHRwczovL2lkLmFsZ2l6aWFuLmNvbS9tY3AifQ%3D%3D
```

Open the Cursor (Grok Build) MCP settings and choose to sign in when asked.

### VS Code and GitHub Copilot

Add this to `.vscode/mcp.json` in your workspace, or open **MCP: Open User Configuration** for all workspaces:

```json
{
  "servers": {
    "algizian": { "type": "http", "url": "https://id.algizian.com/mcp" }
  }
}
```

VS Code asks you to sign in the first time a tool is used. The same server works with GitHub Copilot agent mode in VS Code.

### OpenAI Codex

Add this to Codex's `config.toml`:

```toml
[mcp_servers.algizian]
url = "https://id.algizian.com/mcp"
```

Then sign in: `codex mcp login algizian` (add `--no-browser` on a machine without a browser).

### Windsurf (now Devin Desktop)

Add this to `~/.config/devin/mcp_config.json` (user) or `.devin/mcp_config.json` (project) for Devin Desktop, formerly Windsurf:

```json
{
  "mcpServers": {
    "algizian": { "url": "https://id.algizian.com/mcp" }
  }
}
```

Then run `devin mcp login algizian`. Older Windsurf versions read `~/.codeium/windsurf/mcp_config.json` and use `"serverUrl"` instead of `"url"`.

### Cline

Open the MCP Servers icon in Cline, choose **Configure**, then the **Remote Servers** tab, and add the server with the transport Streamable HTTP. The equivalent entry in `cline_mcp_settings.json`:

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

Use the **Authorize OAuth** action for the server to sign in. An AI assistant can follow [llms-install.md](llms-install.md) instead.

### Any other MCP client

Use the endpoint `https://id.algizian.com/mcp` with the streamable HTTP transport. The server answers a protected call with HTTP 401 and a `WWW-Authenticate` header that points to its protected resource metadata, as the MCP authorization specification describes; a compliant client then discovers the authorization server and signs you in.

## Registry

Published in the official MCP registry as `com.algizian/algizian`; the entry is in [server.json](server.json).

## Help and security

See [SUPPORT.md](SUPPORT.md) for help and [SECURITY.md](SECURITY.md) to report a vulnerability.

## License

The text in this repository is under the [MIT License](LICENSE). The Algizian name and logo are marks of Elmeris LLC and are not covered by that license.
