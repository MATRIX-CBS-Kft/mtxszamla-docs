<!-- Generált fájl — forrás: mtxszamla.hu 0.41.3. Ne szerkessze kézzel. -->

# Connecting to MCP step by step

[Magyar](csatlakozas.md) · Full description: [mcp-integration.en.md](mcp-integration.en.md)

This guide shows how to connect an AI agent (Claude, Claude Code or another MCP
client) to the MTX Számla MCP server. The endpoint is always:

```
https://mtxszamla.hu/mcp
```

## Prerequisites

1. **A legal form with a tax number.** The server is available to every legal
   form with a Hungarian tax number (companies, sole traders, private persons with
   a tax number, other organizations with a tax number, co-ownership communities
   with a tax number). Condominiums receive `403`.
2. **The company administrator turns MCP on** on the **MCP** tab of the *System →
   API connections* page. It is off by default.
3. **The machine-access part of the Terms of Service.** For a live-mode
   connection the company administrator has to accept it (the interface asks).
4. **Use a TEST key** or test mode for the first try: with a live key, issuing
   starts a real NAV data report.

## 1. Claude — sign in (recommended)

MTX Számla is listed in the Claude Directory:
<https://claude.ai/directory/mtx-szamla>. From there, you can connect without entering a URL.
Claude Code can also use the connection with the same Claude account.

1. In Claude, click *Connect* on the directory page, or go to *Settings → Connectors → Add custom
   connector*, URL `https://mtxszamla.hu/mcp`, Authentication: **Sign in**, then *Connect*.
2. Sign in to MTX Számla (two-factor authentication works too) and on the consent
   page choose the company, the mode (test by default) and the permissions.
3. After approval Claude connects without a key. The connection is listed on the
   MCP tab of the API connections page and can be revoked there at any time.

Only a company administrator can give consent.

## 2. Claude — with an API key

If sign-in cannot be used:

1. Create an **MCP key** on the MCP tab of the API connections page (TEST by default).
2. *Add custom connector*: URL `https://mtxszamla.hu/mcp`, Authentication:
   **No sign-in**.
3. *Request headers*: name `X-API-Key`, value the full key (`mtx_test_…`),
   without `Bearer`.

## 3. Claude Code

**With the plugin (the simplest option):** instead of using `claude mcp add`,
run the following two commands in order:

```text
/plugin marketplace add MATRIX-CBS-Kft/mtxszamla-claude-plugin
/plugin install mtx-szamla@mtxszamla
```

When the plugin is enabled, Claude Code asks for your MCP key. Use a **TEST key**
for your first trial. For a live key, we recommend enabling “Client test mode
(draft invoices only)”. Claude Code keeps the key in its secure credential store;
it is not saved in the plugin files or repository, or included in the
conversation. The plugin also includes an invoicing guide (skill)
(`/mtx-szamla:mtx-invoicing`). Source:
<https://github.com/MATRIX-CBS-Kft/mtxszamla-claude-plugin>.

**Without the plugin:** Claude Code needs an MCP key. Keep the key in an
environment variable, not in a file:

```bash
export MTX_API_KEY="mtx_test_xxxxxxxx…"   # your own key
claude mcp add --transport http mtxszamla https://mtxszamla.hu/mcp \
  --header "Authorization: Bearer ${MTX_API_KEY}"
```

Or per project, in a `.mcp.json` file:

```json
{
  "mcpServers": {
    "mtxszamla": {
      "type": "http",
      "url": "https://mtxszamla.hu/mcp",
      "headers": { "Authorization": "Bearer ${MTX_API_KEY}" }
    }
  }
}
```

The `/mcp` command shows whether the fourteen tools are available. The four ready-made
commands (prompts) are in the `/` menu: `issue_invoice`, `monthly_invoice_list`,
`resend_invoice`, `correct_invoice`.

## 4. ChatGPT (dedicated client)

ChatGPT connects as a custom MCP connection with a dedicated OAuth client; you can
request it at info@mtxszamla.hu. The submission to the ChatGPT app directory is
still in progress.

- A live connection can only be created for a company in live mode, and **live** mode
  must be chosen on the consent page (test by default). A draft made with a test
  connection never becomes a live invoice, and a test connection cannot see live invoices.
- The safer setting is "Drafts only in live mode": the agent prepares live drafts and
  issuing happens in the app.

## 5. Other MCP clients

Any MCP client that supports the **Streamable HTTP** transport can connect:

- URL: `https://mtxszamla.hu/mcp` (`POST` only)
- Header: `Authorization: Bearer <MCP key>` or `X-API-Key: <MCP key>`
- Protocol: MCP 2026-07-28 (`server/discover`, without a session); the older
  `initialize` handshake (2025-11-25, 2025-06-18, 2025-03-26) also works.

## The first call

Ask the agent: "Call `get_context`." The result shows the company data, the
allowed currencies, VAT rates and payment methods, and the `test_mode` flag
(`true` for a TEST key).

The flow of one invoice: `get_context` → `search_partners` (or `create_partner`) →
`create_invoice_draft` → `finalize_invoice` with `confirm=false` (preview) → after
the user's approval, `finalize_invoice` with `confirm=true` and the preview's
`preview_hash`. Issuing is irreversible. By default, live connections also require the company
administrator’s approval to issue invoices and send invoice emails. In that case,
`confirm=true` returns `pending_approval: true`, and the invoice is issued or the
email is sent after approval.

## Troubleshooting

| Response | Cause | What to do |
|---|---|---|
| `401 invalid-api-key` | missing or invalid key | check the header and the key |
| `401 invalid-token` | expired or revoked sign-in | connect again |
| `403 key-kind-mismatch` | a REST key on MCP | use an MCP key |
| `403 api-not-available-for-legal-form` | the legal form is not eligible | — |
| `403 ip-not-allowed` | the key's IP restriction allows another address | add the caller's outgoing IP address |
| `403 mcp-disabled` | MCP is off for the company | the company administrator turns it on |
| `429` | request limit | wait as `Retry-After` says |

Limits: <https://mtxszamla.hu/en/machine-access>.
