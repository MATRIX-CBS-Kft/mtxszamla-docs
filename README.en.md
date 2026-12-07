<!-- Generált fájl — forrás: mtxszamla.hu 0.41.3. Ne szerkessze kézzel. -->

# MTX Számla — developer documentation

[Magyar változat](README.md) · The Hungarian version is canonical.

**MTX Számla** (<https://mtxszamla.hu/en>) is a Hungarian online invoicing service
with NAV (Hungarian tax authority) real-time reporting. This repository holds the
public description of the **REST API** for external systems and of the **MCP
server** for AI agents. The program source code is not public; this repository
contains documentation and the OpenAPI description only.

## How access works

- **Who can use it:** every legal form with a Hungarian tax number (companies,
  sole traders, private persons with a tax number, other organizations with a tax
  number, co-ownership communities with a tax number). Condominiums cannot.
- **Who turns it on:** the company administrator, on the *System → API
  connections* page. The MCP server has its own switch and is off by default.
- **One key = one company:** a key is bound to a single company and can only be
  used with the permissions (scopes) granted to it. The key value is shown once,
  when it is issued.
- **Test and live mode:** documents issued with a test key go to the NAV test
  environment, with a separate numbering sequence; documents issued with a live
  key start a real NAV data report.
- **Client test mode:** a live company can also issue a key that may only create
  drafts, so an integration can be tried on the live system without risk.
- **IP restriction:** a key can be limited to the outgoing IP address (or range)
  of the calling server.

## REST API in brief

- Base URL: `https://mtxszamla.hu/api/v1`
- Authentication: `Authorization: Bearer <API key>`
- Format: JSON, UTF-8; errors as `application/problem+json` with a machine code.

| Endpoint group | Purpose |
|---|---|
| `/invoices` | invoice draft, issuing, lookup, cancellation (storno), PDF, payment |
| `/proformas` | pro forma invoice: create, look up, mark as paid, void |
| `/advance-invoices` | advance invoice |
| `/partners` | partner register: search, add, correct |
| `/products` | product register |
| `/exchange-rates` | MNB (central bank) exchange rate |
| `/taxpayers`, `/vat-numbers` | NAV tax number and EU VAT number check |
| `/ping` | connection test, with the installed program version |

The full API description is currently available in Hungarian:
[api/api-integracio.md](api/api-integracio.md) · OpenAPI:
[api/openapi.yaml](api/openapi.yaml) (also from the running system:
`GET https://mtxszamla.hu/api/v1/openapi.yaml`).

## MCP in brief

- Endpoint: `https://mtxszamla.hu/mcp` (Streamable HTTP; MCP 2026-07-28, the older
  `initialize` handshake also works).
- Sign-in: **with your account** (OAuth 2.0: Claude; ChatGPT with a dedicated client) or with an **MCP key**
  (`Authorization: Bearer` or `X-API-Key` header).
- Claude Code plugin: [MATRIX-CBS-Kft/mtxszamla-claude-plugin](https://github.com/MATRIX-CBS-Kft/mtxszamla-claude-plugin)
  (installation: [mcp/mcp/connect.en.md](mcp/mcp/connect.en.md), section 3).
- **Confirmation gate:** the first call of issuing and of sending an email only
  returns a preview; to execute, `confirm=true` is needed after the user's explicit
  approval, and issuing also needs the preview's `preview_hash`.
- **Administrator approval (0.41.0):** by default, live connections also require the
  company administrator's approval to issue invoices and send invoice emails. In that case,
  `confirm=true` returns `pending_approval: true`, and `get_invoice` shows the state.
- **Security brakes:** enforced by the server, so the agent cannot bypass them.
  Access requires an MCP key or OAuth authentication and is restricted to one company
  and the granted scopes. REST and MCP keys are not interchangeable. Test and live
  modes are separate. Invoicing begins with a draft; only issuing and emailing
  invoices are irreversible. Before an invoice number is assigned, safeguards apply:
  an issuance limit, a gross amount range, automatic suspension and an emergency brake.
  Optional restrictions include a partner allowlist, source check and IP restriction.
  Invoices can only be emailed to the partner's stored address. Administrators receive
  notifications, and every call is recorded in the request log. Overview table:
  [mcp/mcp-integration.en.md](mcp/mcp-integration.en.md), section 12.

| Tool | What it does |
|---|---|
| `get_context` | company data, currencies, VAT rates, payment methods, mode |
| `search_partners` | find a partner by name or tax number |
| `search_products` | find a product by name or SKU |
| `create_partner` | add a new partner |
| `create_invoice_draft` | invoice draft (idempotent with `external_reference`) |
| `create_correction_invoice_draft` | correction invoice draft for an issued invoice, with difference lines |
| `create_storno_invoice_draft` | storno invoice draft for an issued invoice or one issued by another program |
| `update_invoice_draft` | change the header and lines of a draft (an issued invoice cannot be changed) |
| `finalize_invoice` | issuing: preview, then after approval invoice number and NAV data report |
| `get_invoice` | full data of one invoice |
| `list_invoices` | paginated invoice list |
| `list_external_invoices` | outbound invoices issued by another program, downloaded from NAV |
| `get_external_invoice` | external invoice details and lines (to calculate the correction difference) |
| `send_invoice_email` | email an invoice, after a preview and approval |

| Prompt | What it does |
|---|---|
| `issue_invoice` | step-by-step invoice issuing with approval |
| `monthly_invoice_list` | read-only summary of one month's invoices |
| `resend_invoice` | email an invoice again, with approval |
| `correct_invoice` | correct an issued invoice, agreeing the difference and with approval |

Connecting step by step: [mcp/mcp/connect.en.md](mcp/mcp/connect.en.md) ·
Full description: [mcp/mcp-integration.en.md](mcp/mcp-integration.en.md) (a fuller
English version is in progress; the Hungarian [mcp/mcp-integracio.md](mcp/mcp-integracio.md)
is complete) · Product page: <https://mtxszamla.hu/en/ai-invoicing-mcp>

## Limits and guarantees

The limits of machine access (per-minute request limit, issuing and email limits)
and its guarantees are on <https://mtxszamla.hu/en/machine-access>. Even through
machines, only a legally compliant document can be created: numbering, content
validation, the immutability of issued invoices and the NAV data report are the
same as in the web application.

## Versions

| What | Where it shows |
|---|---|
| Program version | the `software_version` field of `/ping`, the OpenAPI `info.version` |
| REST API major version | `v1` (in the path) |
| MCP tool schema | `mcp_version` in every MCP result, `X-Mtx-Mcp-Version` header |
| MCP protocol | 2026-07-28 (and the older `initialize` path) |

Releases: [CHANGELOG.md](CHANGELOG.md).

## Contact and issues

- Questions or documentation errors: open an **Issue** in this repository. Do not
  include secrets, API keys or invoice data. Pull requests are not accepted: the
  content is generated from the program source.
- Security issues: [SECURITY.md](SECURITY.md).
- Customer service: info@mtxszamla.hu
- Sign-up: <https://mtxszamla.hu/regisztracio> · For companies:
  <https://mtxszamla.hu/en/for-companies>

## License

The text is licensed under [CC BY 4.0](LICENSE), the OpenAPI description and the
code samples under [MIT](LICENSE-CODE). Copyright holder: MATRIX CBS Kft.
