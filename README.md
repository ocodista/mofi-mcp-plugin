# Mofi MCP plugin

Connect Claude, ChatGPT, Cursor, or another remote MCP client to Mofi, a Brazilian personal finance app. Mofi lets you ask about accounts, cards, transactions, spending, recurring charges, and monthly outlooks.

## What it does

- Connects to Mofi's hosted MCP server over Streamable HTTP.
- Uses OAuth 2.1 with PKCE. The client opens Mofi's sign-in and consent flow; no API key or manual authorization header is needed.
- Scopes account data to the Mofi user who approves the connection.
- Keeps linked bank data read-only. Mofi can also request a provider sync and save a personal category override; it cannot move money or change records at the bank.

An active paid Mofi subscription is required to call tools.

## Install in Cursor

Install **Mofi** from the Cursor Marketplace. Sign in to Mofi when prompted and approve the connection. Cursor discovers OAuth settings from the server.

For local development, place this repository in `~/.cursor/plugins/local/mofi`, then restart Cursor or run **Developer: Reload Window**. Confirm that `plugin-mofi-mofi` appears in MCP settings and complete the OAuth flow.

## Connect in Grok Bot

Add a remote MCP server with this URL:

```text
https://omofi.com.br/api/mcp
```

Sign in to Mofi and approve the OAuth request.

## Connect in Claude

Claude adds Mofi as a custom connector (Claude.ai web, desktop, and mobile; custom connectors need a plan that allows them, and on Team or Enterprise an owner may need to add it first).

1. Open **Settings → Connectors** and choose **Add custom connector**.
2. Name it `Mofi` and enter this URL:

   ```text
   https://omofi.com.br/api/mcp
   ```

3. Leave **OAuth Client ID** and **Client Secret** empty. Mofi supports dynamic client registration, so Claude registers itself.
4. Click **Add**, then **Connect**. Sign in to Mofi and approve the requested scopes (`mcp:read`, and `mcp:sync` for provider syncs).
5. In a chat, enable Mofi from the tools menu and ask about your spending.

## Connect in ChatGPT

ChatGPT connects to remote MCP servers through developer mode (availability depends on your plan and workspace settings).

1. Open **Settings → Apps & Connectors → Advanced settings** and turn on **Developer mode**.
2. In **Apps & Connectors**, choose **Create**.
3. Name it `Mofi`, set **MCP Server URL** to `https://omofi.com.br/api/mcp`, and set **Authentication** to **OAuth**. No client ID or secret is needed.
4. Confirm you trust the app, click **Create**, then sign in to Mofi and approve the connection.
5. In a new chat, add Mofi from the **+** menu (Developer mode) and ask about your accounts.

### OAuth details

Both clients discover these automatically:

- Protected resource metadata: `https://omofi.com.br/.well-known/oauth-protected-resource/api/mcp`
- Authorization server metadata: `https://omofi.com.br/.well-known/oauth-authorization-server`
- Authorization code with PKCE (`S256`), public clients (no secret), dynamic registration at `https://omofi.com.br/oauth/register`
- Scopes: `mcp:read`, `mcp:sync`

## Try it

With an active paid Mofi subscription and OAuth connected:

1. Call `mofi_accounts_get` with `mode: "list"`.
2. Call `mofi_spending_summary_get` with `where.startDate`, `where.endDate`, and an IANA `where.timezone`, such as `America/Sao_Paulo`.
3. Confirm the answer only includes data from the account that approved access.

The server also exposes card, statement, connection, transaction, recurring-charge, classification, and monthly outlook tools. See the [Mofi MCP guide](https://omofi.com.br/docs/mcp) for the full contract and privacy details.

## Testing instructions

Connect the plugin in Cursor or add the remote MCP URL in Grok Bot. Sign in to a Mofi account with an active subscription, approve OAuth, then call `mofi_accounts_get` and `mofi_spending_summary_get` with an explicit date range and timezone. Verify results belong to the authorized account.

## Safety

Review the tool list and each tool's description before approving use. Do not share access tokens, bank credentials, statements, or account identifiers in issue reports. For support, send the request ID shown by Mofi.
