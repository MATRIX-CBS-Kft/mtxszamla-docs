<!-- Generált fájl — forrás: mtxszamla.hu 0.41.0. Ne szerkessze kézzel. -->

# Változásnapló / Changelog

A tárhely két, egymástól független verziót követ: az **MCP tool-sémát**
(`mcp_version`) és a **REST API** leírását. Zárójelben a programverzió, amellyel
a változás megjelent. A REST API főverziója változatlanul `v1`.

The repository follows two independent versions: the **MCP tool schema**
(`mcp_version`) and the **REST API** description. The program version that
shipped each change is in brackets. The REST API major version is still `v1`.

## MCP tool-séma / MCP tool schema

### 2.6.0 (0.41.0)

- HU: éles kapcsolaton a `finalize_invoice` és a `send_invoice_email` `confirm=true`
  hívása alapértelmezés szerint a cég adminisztrátorának jóváhagyására vár: a válasz
  `pending_approval: true` és `approval` (nem hiba). Új kimeneti mezők: `approval_required`
  mindkét eszköz előnézetén, `pending_approval` és `approval` a `send_invoice_email`-en,
  `email_approval` a `get_invoice` számláján. Elutasított levélküldési kérés esetén a hibakód `approval-rejected`.
  A meglévő mezők változatlanok, új kötelező bemeneti mező nincs.
- EN: on a live connection, calls to `finalize_invoice` and
  `send_invoice_email` with `confirm=true` wait for the company administrator's approval by default: the
  response is `pending_approval: true` with `approval` (not an error). New output fields:
  `approval_required` on the preview of both tools, `pending_approval` and `approval` on
  `send_invoice_email`, and `email_approval` on the invoice returned by `get_invoice`. A
  rejected email request returns `approval-rejected`. Existing fields are unchanged, and there are
  no new required input fields.

### 2.5.0 (0.37.0)

- HU: három új eszköz (összesen 14): `list_external_invoices`, `get_external_invoice` és
  `create_storno_invoice_draft`; a `create_correction_invoice_draft` két új, nem kötelező
  bemeneti mezővel (`external_invoice_id`, `partner_id`) és egy új kimeneti mezővel
  (`external_base`) bővült; új hibakód: `external-chain`. A meglévő mezők változatlanok,
  új kötelező mező nincs; a sémaverzió a 0.37.1-ben lépett 2.5.0-ra, további sémaváltozás nélkül.
- EN: three new tools (14 in total): `list_external_invoices`, `get_external_invoice`, and
  `create_storno_invoice_draft`; `create_correction_invoice_draft` has two new optional
  input fields (`external_invoice_id`, `partner_id`) and one new output field
  (`external_base`); new error code: `external-chain`. Existing fields are unchanged,
  and there are no new required fields; the schema version was bumped to 2.5.0 in 0.37.1,
  with no further schema changes.

### 2.4.1 (0.32.1)

- HU: a `create_correction_invoice_draft` (és helyesbítő piszkozaton az `update_invoice_draft`) sora
  az alapszámla egy tételére hivatkozhat (`original_line_id`): az ÁFA-kulcs, az áralap és a
  tétel-hivatkozás az eredetiből jön, mennyiség és ár nélkül a sor a tétel teljes ellentételezése.
  A `get_invoice` sorai a `line_id`-t is hordozzák. Végszámla helyesbítésénél az előleg-levonás
  sorait is így kell megadni; előleg-jelölés nem kerül rájuk. Új, nem kötelező mező; meglévő
  mező nem változott.
- EN: a line of `create_correction_invoice_draft` (and of `update_invoice_draft` on a correction
  draft) can refer to a line of the original invoice (`original_line_id`): the VAT rate, price
  basis and line reference come from the original; without quantity and price the line reverses
  it in full. `get_invoice` lines also carry `line_id`. When correcting a final invoice, give its
  advance deduction lines this way too; no advance flag is set on them. New optional field; no
  existing field changed.

### 2.4.0 (0.32.0)

- HU: két új tool: `create_correction_invoice_draft` — helyesbítő számla piszkozata kiállított számlához,
  különbözet-sorokkal (csökkentésnél negatív mennyiség) és fejléc-adatokkal; `update_invoice_draft` — piszkozat
  fejlécének és tételeinek módosítása; a kiállítás a `finalize_invoice`-szal megy,
  előnézettel és jóváhagyással. Új prompt: `correct_invoice`. A `get_invoice` és a `list_invoices` a
  sztornón és a helyesbítőn jelöli az alapszámlát (`original_invoice`). Meglévő mező nem változott.
- EN: two new tools: `create_correction_invoice_draft` — a correction invoice draft for an issued invoice, with
  difference lines (negative quantity to decrease) and header fields; `update_invoice_draft` — change the header
  and lines of a draft; issuing goes through `finalize_invoice` with preview and
  approval. New prompt: `correct_invoice`. `get_invoice` and `list_invoices` mark the original invoice of a
  cancellation or correction (`original_invoice`). No existing field changed.

### 2.3.0 (0.31.0)

- HU: az MCP 2026-07-28-as protokoll teljes támogatása (`server/discover`,
  munkamenet nélkül); a régi `initialize`-os út megmarad. Gyorsítótár-jelzés a
  listákon (5 perc, `private`), szerver-ikon, három prompt (`issue_invoice`,
  `monthly_invoice_list`, `resend_invoice`), pontosabb tool-leírások. Mező nem
  változott.
- EN: full support of the MCP 2026-07-28 protocol (`server/discover`, no
  session); the older `initialize` path remains. Cache hints on list results
  (5 minutes, `private`), a server icon, three prompts, more precise tool
  descriptions. No field changed.

### 2.2.0 (0.18.0)

- HU: mind a négy tool-jelölés explicit, részletes `outputSchema` minden toolon;
  OAuth: erőforráshoz kötött token, `iss` a válaszban.
- EN: all four tool annotations explicit, a detailed `outputSchema` on every
  tool; OAuth: resource-bound token, `iss` in the response.

### 2.1.0 (0.15.0)

- HU: kétnyelvű címek, explicit csak-olvasó / romboló jelölés, `Origin`-ellenőrzés,
  bejelentkezés OAuth 2.0-val.
- EN: bilingual titles, explicit read-only / destructive annotations, `Origin`
  check, sign-in with OAuth 2.0.

### 2.0.0 (0.12.0)

- HU: a `finalize_invoice` `confirm: true` hívása kötelezően viszi az előnézet
  `preview_hash`-ét. A hash nélkül megerősítő kliens átállást igényel.
- EN: `finalize_invoice` with `confirm: true` must carry the preview's
  `preview_hash`. Clients that confirm without the hash have to be updated.

## REST API

A REST API leírásának részletes változásjegyzéke az
[api/api-integracio.md](api/api-integracio.md) elején található.

The detailed changelog of the REST API description is at the beginning of
[api/api-integracio.md](api/api-integracio.md) (in Hungarian).
