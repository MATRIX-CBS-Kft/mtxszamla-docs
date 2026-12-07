<!-- Generált fájl — forrás: mtxszamla.hu 0.41.3. Ne szerkessze kézzel. -->

# mtxszamla — MCP integration: invoicing from an AI agent

> DRAFT — chapter headings and one summary sentence per chapter only. The full
> English translation of `docs/api/mcp-integracio.md` (the Hungarian original is
> canonical) is produced by the translation step; it translates and proofreads,
> it does not add content. Keep the Hungarian legal terms in parentheses on first
> use, for example "fulfillment date (teljesítés dátuma)".

## 1. What MCP is and what the MTX Számla MCP server offers

A hosted Streamable HTTP MCP server at `https://<domain>/mcp` provides fourteen tools backed by the existing REST API. Authentication uses a company-bound Bearer MCP key (created on the MCP tab of the API connections page; a REST key returns `403 key-kind-mismatch`).

## 2. Prerequisites

Available to companies, sole traders, private individuals with a tax number, other tax-numbered organisations and co-ownership communities (not to condominiums: `403 api-not-available-for-legal-form`). A company administrator switches the MCP server on and off on the MCP tab of the API connections page (`mcp_enabled`, off by default; a superadmin can do the same); while it is off, `/mcp` answers `403 mcp-disabled` and existing MCP keys are kept. The key's IP allowlist applies unchanged.

## 3. Scopes and the tool-to-scope mapping

The MCP server uses the REST API scopes plus the new `invoice:send-email` scope; the table maps every tool and resource to its scope.

## 4. The tools

Fourteen tools and two resources: purpose, input, output, error codes and the `confirm` gate of `finalize_invoice` and `send_invoice_email`. Since schema 2.1.0 every tool and resource has a one-line bilingual title ("Cégadatok / Company context") and every tool carries an explicit `readOnlyHint` or `destructiveHint` (`send_invoice_email` and `finalize_invoice` are destructive, `create_invoice_draft` is not). Since schema 2.2.0 all four hints (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`) are explicit on every tool, `finalize_invoice`, `send_invoice_email` and `create_invoice_draft` are open world (NAV, e-mail, and the NAV tax number check of an inline company buyer), every tool publishes a detailed `outputSchema` (at the root the three shared fields are required and the rest depend on the branch; nested objects such as totals, lines, partner, product, invoice and approval are fully described, amounts as decimal strings), OAuth access tokens carry the `/mcp` resource as audience (RFC 8707; a foreign `resource` gets `invalid_target`), and every authorization response includes `iss` (RFC 9207).

Since 0.37.0, `list_external_invoices` lists outgoing invoices issued in another invoicing program using the company’s downloaded NAV data (live mode only). The `get_external_invoice` tool retrieves one of these invoices with its lines, without calling NAV. The lines belong to the selected document and do not represent the effective state of the invoice chain. If only summary data is available, `lines = null` and `lines_available = false`.

The `create_correction_invoice_draft` tool also accepts `external_invoice_id` instead of `invoice_id` for an external invoice, without `original_line_id`. The `create_storno_invoice_draft` tool creates a storno invoice draft for either an invoice issued in MTX Számla or an external invoice. The `get_invoice` and `list_invoices` tools return external base invoice details in `external_base` (null when there is no external base invoice). Issuing a draft still requires confirmation through `finalize_invoice`.

## 5. Operating modes: test and live

A TEST key always yields TEST documents (`TESZT-` number prefix, `DEV-` on the development server) that go to the NAV test system only and are never emailed; the client test mode (draft-only) key can create drafts but not issue invoices.

## 6. Idempotency: `external_reference`

`create_invoice_draft` requires an `external_reference`; repeating it with the same content returns the existing draft with `duplicate: true` (formatting such as `"10000"` vs `"10000.00"` is not a difference). With different content, strict idempotency (switchable per company, off by default) returns an `idempotency-conflict` error with `existing_invoice_id`; when off, the response stays `duplicate: true` and only the request log records the difference.

## 7. Rate limits

60 requests per minute per connection, and 30 emails per hour (only queued sends count).

Since 0.13.0 issuing on MCP is guarded before an invoice number is assigned (not on the REST API): by default at most 10 successful issuances per hour and 50 per 24 hours per connection (`issuance-limit-exceeded`, with `retry_after_seconds`), a gross range of 0 – 1,000,000 HUF equivalent per invoice (`invoice-amount-out-of-range`; storno and correction exempt), automatic suspension after 3 consecutive breaches within 10 minutes, and an emergency brake at 100 per hour / 300 per day (`emergency-brake`, the connection is suspended). A suspended connection gets HTTP `403 key-suspended` for writing tools; reading tools keep working, and the company admin lifts the suspension. A stopped issuance keeps the draft, uses no number and sends nothing to NAV. Do not retry these errors immediately. Every successful issuance of the connection counts toward its limits. Since 0.14.0 the MCP server only accepts an MCP key (created on the MCP tab of the API connections page) and the REST API rejects MCP keys (`403 key-kind-mismatch`). Two optional protections (off by default) can be enabled per connection: a partner allowlist (`partner-not-allowed`) and a source check on the self-declared client name in `params._meta["io.modelcontextprotocol/clientInfo"].name` (`source-not-allowed`; with the check on, the company admin is also alerted about `/mcp` requests from a disallowed IP). The client name is self-declared, so the source check protects against mistakes, not attackers. The `finalize_invoice` preview warns in advance (`warnings[].code`) when a confirmation would be refused. A third protection is **approval by the company admin** for issuing and emailing invoices. Since 0.41.0, this is on by default for live connections and off for test connections. When approval is required, previews for `finalize_invoice` and `send_invoice_email` return `approval_required: true`. After confirmation in the client, the call with `confirm: true` returns a non-error response with `pending_approval: true` and an `approval` object (`id`, `status`, `requested_at`, `expires_at`, `decided_at`, `poll_after_seconds: 60`). The invoice remains a draft, or the email remains unsent, while the request is pending. The company admin can approve or reject the request in the MTX Számla web interface within 24 hours. Poll `get_invoice` no more frequently than specified by `poll_after_seconds`: check `invoice.approval` for issuance and `invoice.email_approval` for email. The combination of `invoice.is_finalized: true` and `approval.status: "approved"` indicates that the invoice has been issued; an approved email request means the email was sent. Resubmitting a rejected, unchanged request returns `approval-rejected`. All protections run again at the time of approval. The model's `confirm: true` is not a safety gate on its own. If the company admin explicitly switches approval off, the company admins receive an email notification whenever an invoice is issued or emailed without approval on a live connection. These notifications can be switched off.

## 8. Error handling

Tool errors are `isError` results shaped `{code, message_en, message_hu, errors}` with the English line first and the Hungarian line second per field; HTTP-level errors are problem+json.

## 9. The four-step sample flow

`get_context`, then `search_partners` or `create_partner`, then `create_invoice_draft`, then `finalize_invoice` (preview first, then `confirm: true` with the preview's `preview_hash` after human approval; if the draft changed after the preview, `preview-stale` returns the fresh preview and hash, and no invoice number is used) and optionally `send_invoice_email`.

## 10. Connecting a client

Ready-made samples for Claude Code, Codex and the Claude Agent SDK live in `examples/mcp/`; none of them contains a key.

**Claude (claude.ai, desktop and mobile apps) — signing in (OAuth 2.0), the primary way.** Add the MTX Számla connector in Claude (from the Connectors Directory, or as a custom connector with URL `https://mtxszamla.hu/mcp` and Authentication **Sign in**) and choose *Connect*. MTX Számla opens in the browser; after signing in (two-factor authentication included) the consent page shows the requesting client and the return host (`claude.ai`), a company picker (only companies where the user is a company admin, the legal form may use the API and MCP is enabled), the mode (test by default; live only for a company in live mode, with the Terms 6/A acceptance when required) and the permissions (the five basic scopes are required, `invoice:send-email` is a separate checkbox, off by default; "Drafts only in live mode"). After approval Claude receives a 1-hour access token and a 30-day refresh token that rotates on use; the token carries only the approved scopes, and approval never adds scopes the client did not request. The connection appears on the MCP tab of the API connections page with an **OAuth** badge and the client name, and can be revoked there (afterwards: `401` on `/mcp`, `invalid_grant` on refresh). It cannot be rotated or switched to another mode; connect again for another mode or permissions. Every connection goes through the consent page; `prompt=none` returns `consent_required`.

**Claude — custom connector with an API key (alternative).** URL `https://mtxszamla.hu/mcp`; Authentication **No sign-in**; Request headers: name `X-API-Key`, value the full key, without `Bearer`.

**Claude Code** uses its own Client ID Metadata Document, which is not supported — use an API key with the `claude-code.mcp.json` sample.

## 11. Logging and traceability

Every `/mcp` call appears in the request log with Source and Tool columns; the preview and the confirmation of `finalize_invoice` both record the `preview_hash`; every response carries the `X-Mtx-Mcp-Version` header.

## 12. Security

**All brakes in one place.** The server enforces every layer of protection. The agent can neither see nor change the settings.

| Layer | How it works | Default | Response when blocked |
|---|---|---|---|
| Authentication and key type | only an MCP key or OAuth token on `/mcp`; a REST key cannot be used here, nor an MCP key on REST | always | `401`, `403 key-kind-mismatch` |
| Scopes and company isolation | the connection sees one company's data, with the granted scopes | always | `forbidden-scope`, `not-found` |
| Mode separation | a test connection sees and issues test documents only; no cross-submission to NAV | always | `not-found` |
| Draft first | other tools read data, add partners or create drafts; only `finalize_invoice` and `send_invoice_email` are irreversible | always | — |
| Preview + `confirm` + `preview_hash` | both actions begin with a preview; invoices can only be issued with the confirmed preview content | always | `preview-stale` |
| Administrator approval | issuing and emailing invoices require a company administrator's approval, confirmed with a password or hardware key; a request is valid for 24 hours; issuance requests expire if the draft changes, email requests if the invoice or recipient changes | live: on, test: off | `pending_approval: true` |
| Automated issuance safeguards (7) | issuance limit, gross amount range, automatic suspension, emergency brake — BEFORE the invoice number is assigned | 10/hour, 50/24 hours; HUF 0–1,000,000; 3 breaches / 10 min; 100/hour, 300/24 hours | `issuance-limit-exceeded`, `invoice-amount-out-of-range`, `key-suspended`, `emergency-brake` |
| Partner allowlist, source check (7) | invoices only for allowed partners; source check uses the client’s self-reported name and is not authentication | off | `partner-not-allowed`, `source-not-allowed` |
| Sending email | only the partner's stored email address can be used; test documents cannot be sent; hourly limit | 30/hour per connection | `rate-limited` |
| IP restriction, Origin check, failed authentication | network restriction; 10 failed attempts / 10 min → 30-minute IP block | IP list: empty; Origin: `report` | `403`, `429` |
| Notifications and log | email to admins: live issuance or email without approval, stopped issuance, approval switched off, unusual traffic; every call is in the request log | on | — |
| Suspension, revocation | the admin can stop the connection at once; a suspended connection allows read-only operations | — | `403 key-suspended`, `401` |

A tool permission given in the client (Claude, ChatGPT, an agent) and the model's `confirm: true` are **not** security gates. This is why server-side administrator approval is needed.

The key is the company; secrets never appear in responses; minimal scopes; recipients cannot be chosen.

The machine issuance protections (section 7) run only on MCP. The company admin manages them on the API connections page (company defaults on the MCP tab, custom values when editing a key); the agent can neither see nor change them. They do not run on the REST API, so give AI agents an MCP key.

Origin check (2.1.0): a browser request's `Origin` header is compared with the allowed list (`https://claude.ai`, `https://claude.com`, since 2.2.0 `https://chatgpt.com`, and the service's own URL); requests without `Origin` always pass. `MCP_ORIGIN_MODE=report` (default) only measures; `enforce` answers a foreign `Origin` with `403` and a JSON-RPC error (`-32600`, no `id`), logged as `origin_mismatch`.

OAuth 2.0 (0.15.0): only pre-registered clients can connect (the confidential client held by Anthropic and the operator's test clients); there is no dynamic client registration and no Client ID Metadata Document. PKCE (`S256`) is required on every request and the redirect URI must match exactly. Access tokens live 1 hour, refresh tokens 30 days and rotate on every use. A token carries only the approved scopes and never more than the connection's stored permissions. Every refresh re-checks the connection (revoked, expired, inactive user or company → `invalid_grant`); suspension and the Terms state block writes, not refresh. OAuth tokens are accepted only on `/mcp`, never on the REST API. Claude Code uses its own Client ID Metadata Document, which is not supported — use an API key there.

## 13. Limitations in version 1.0

No tools for pro forma invoices, advance invoices or payments. Cancellation invoice drafts are supported through `create_storno_invoice_draft` since 0.37.0; issuing requires confirmation through `finalize_invoice`. There is no later payment recording (`paid_on_issue` at issue is supported), no OAuth sign-in from Claude Code (it uses a Client ID Metadata Document; use an API key). Sole traders and private individuals with a tax number can use MCP too; the MCP connection must be enabled separately for each company.

## 14. Related pages and documents

The marketing page at `/en/ai-invoicing-mcp`, the REST API guide, the user documentation chapters on the external API and API connections, and the samples.
