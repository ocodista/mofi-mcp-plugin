# Mofi MCP plugin

Connect Cursor or another remote MCP client to Mofi, a Brazilian personal finance app. Mofi lets you ask about accounts, cards, transactions, spending, recurring charges, and monthly outlooks.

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
