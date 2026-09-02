# MCP Server

Biglins exposes an [MCP](https://modelcontextprotocol.io/) (Model Context Protocol) server so AI agents — Claude, or any MCP-compatible client — can work with your data directly: listing and creating customers, listing and creating estimations, listing and creating invoices, and sending an invoice or estimation by email.

There is no per-user tenancy in Biglins (see [Companies](Companies)): every tool except `list_companies` takes an explicit `company_id` argument, and any authenticated user or valid token can act on any company in the database, the same as a logged-in browser session can today.

## Available tools

| Tool | Description |
|---|---|
| `list_companies` | List the companies in the database, to find the `company_id` the other tools need |
| `list_customers` | List customers for a company, optionally filtered by name/email |
| `create_customer` | Create a customer |
| `list_estimations` | List estimations for a company |
| `create_estimation` | Create an estimation with line items |
| `list_invoices` | List invoices for a company |
| `create_invoice` | Create an invoice or credit note with line items |
| `send_invoice_email` | Email an existing invoice as a PDF attachment |
| `send_estimation_email` | Email an existing estimation |

Which transport you use depends on how Biglins is deployed.

## Desktop app (local, no authentication)

The desktop app (built with [NativePHP](https://nativephp.com/), see the [README](https://github.com/simonecosci/biglins/blob/main/README.md#desktop-app-nativephp)) is single-user and runs on your own machine, so the local transport needs no token — anyone who can run the command already has full access to your local database.

Start it directly with:

```bash
php artisan mcp:start biglins
```

Or point an MCP client (Claude Desktop, Claude Code, etc.) at it, using the app's installation directory as the working directory:

```json
{
  "mcpServers": {
    "biglins": {
      "command": "php",
      "args": ["artisan", "mcp:start", "biglins"],
      "cwd": "/path/to/biglins"
    }
  }
}
```

In Claude Code the equivalent one-liner is (use the absolute path to `artisan`, since the server inherits the directory Claude Code was started in):

```bash
claude mcp add biglins --scope user -- php /path/to/biglins/artisan mcp:start biglins
```

## Docker / web deployment (HTTP + API token)

A Docker deployment can be reachable over the internet, so the web transport is protected by a personal access token instead. The endpoint is:

```
https://your-domain.example/mcp/biglins
```

### 1. Create an API token

Log in, go to **Settings → API Tokens**, give the token a name (e.g. `agent-1`), and create it. The plaintext value is shown **once** — copy it immediately. Only its hash is stored, so it can't be retrieved again later; if you lose it, revoke it and create a new one.

### 2. Configure your MCP client

Send the token as a bearer token in the `Authorization` header:

```json
{
  "mcpServers": {
    "biglins": {
      "url": "https://your-domain.example/mcp/biglins",
      "headers": {
        "Authorization": "Bearer <your-api-token>"
      }
    }
  }
}
```

#### Claude Code

From a terminal, add the server with the `claude mcp` command instead of editing a file by hand:

```bash
claude mcp add --transport http biglins https://your-domain.example/mcp/biglins \
  --scope user \
  --header "Authorization: Bearer <your-api-token>"
```

- `--scope user` (`-s user`) makes the server available in every project on your machine. Use `--scope project` to write a `.mcp.json` in the current repository and share the configuration with your team — in that case do **not** commit the token, use `--header "Authorization: Bearer ${BIGLINS_MCP_TOKEN}"` and set the environment variable locally.
- Check the connection with `claude mcp list`, or with `/mcp` inside a Claude Code session.
- Remove it again with `claude mcp remove biglins`.

#### Claude Desktop

Claude Desktop reads the JSON above from its own configuration file: **Settings → Developer → Edit Config** (`claude_desktop_config.json`). Restart the app after saving.

### 3. Revoking a token

From the same **Settings → API Tokens** page, revoke any token at any time — revocation is immediate, and any agent using that token loses access on its next request.

### Rate limiting

The endpoint is throttled to 60 requests per minute per client.

## See also

- [Quick Start](Quick-Start) — local and Docker setup
- [Settings](Settings) — the rest of the user panel
- [Authentication and Security](Authentication-and-Security) — login, 2FA, passkeys
