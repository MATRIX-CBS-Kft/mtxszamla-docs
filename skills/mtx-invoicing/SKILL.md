<!-- Generált fájl — forrás: mtxszamla.hu 0.41.2. Ne szerkessze kézzel. -->

---
name: mtx-invoicing
description: Issue, look up and email Hungarian NAV-reported invoices through the MTX Számla MCP server. Use when the user asks to create, finalize, list or send an invoice. Számla kiállítása, lekérdezése és küldése az MTX Számla MCP-szerverén.
---

# Invoicing with MTX Számla

This skill describes how to work with the MTX Számla MCP server: issuing Hungarian
invoices with automatic NAV (tax authority) data reporting, looking them up and
emailing them. A Hungarian summary is at the end.

## When to use

- The user asks for an invoice: "issue an invoice…", "bill this…", "send the invoice…".
- The user asks about an earlier invoice: its status, its PDF, or a list of invoices.

## Ground rules (mandatory)

1. **Always call `get_context` first.** It tells you the company, `test_mode`, the
   allowed currencies, VAT rate codes, payment methods and the key's permissions.
   Choose currency, VAT rate, payment method and invoice language only from these.
2. **Always check the mode.** If `test_mode` is true, tell the user that a finalized
   invoice goes to the NAV TEST system and that no email can be sent.
3. **Issuing is irreversible**: the invoice gets its number and the NAV data report
   starts. Call `finalize_invoice` with `confirm=false` first, show the preview, and
   call it with `confirm=true` ONLY after the user's explicit approval, together
   with the `preview_hash` of that preview.
4. **Send email only when asked**, the same way: first `confirm=false` (show the
   recipient and the subject), then `confirm=true` after a separate approval.
5. **Company administrator approval may also be required.** On a live connection
   this is the default: the preview shows `approval_required: true`, and
   `confirm=true` returns `pending_approval: true` instead of issuing or sending.
   This is not an error. Tell the user that the company administrator must approve
   or reject the request in MTX Számla. Do not repeat the call; check the status with
   `get_invoice` (`approval` for issuing, `email_approval` for the email) at most
   once a minute. This server-side approval does not replace the user's approval.
6. Never print the API key in a message or a log.

## Procedure

1. **Context:** `get_context`.
2. **Partner:** `search_partners` by name or tax number. If there is no match and
   the key has `partner:write`, call `create_partner` with the data the user gave.
   If the match is uncertain, ask; do not pick one at random.
3. **Draft:** `create_invoice_draft` with your own unique `external_reference`.
   Repeating the call with the same value returns the existing document instead of
   creating a new one — check its status in the result, it may already be
   finalized. A new invoice always needs a new `external_reference`; the same value
   with different content can return `idempotency-conflict` — then ask the user.
   Give either a net or a gross unit price per line; the server computes the
   totals. If the user states a round gross amount, use `gross_unit_price`; if they
   expect an exact total, also pass it as `expected_gross_total` (on a mismatch the
   server returns an error with the computed totals and creates no draft).
4. **Read back:** show the user the computed totals (net, VAT, gross) and the lines.
   On a HUF invoice line totals are whole forints; for cash payment in HUF the
   amount payable (`totals.payable`) is rounded to 5 Ft — then show both the gross
   total and the amount payable.
5. **Preview and approval:** `finalize_invoice` with `confirm=false` → show the
   preview → after an explicit "yes", `finalize_invoice` with `confirm=true` and the
   preview's `preview_hash`. If the result is `preview-stale` (the draft changed in
   the meantime), no invoice was issued: show the fresh preview from the error and
   confirm only after a new "yes", with the new `preview_hash`.
6. **Check:** `get_invoice` — invoice number and NAV status; the PDF is the resource
   named in `pdf_resource_uri`.
7. **Email (only on request):** `send_invoice_email` with `confirm=false` → show the
   recipient and the subject → after a separate approval, `confirm=true`. In TEST
   mode sending is not possible (`test-mode-email` error) — say so. With
   `pending_approval: true` the email is sent only after the administrator's
   approval (ground rule 5).

## Correcting an issued invoice

An issued invoice can never be edited. Two documents exist for changes:

- **Correction invoice** (`create_correction_invoice_draft`): when something on the invoice changes — a
  quantity, a price, a line added or removed. The lines are the **difference** only, not the full new
  content: a negative quantity decreases (e.g. one item fewer: quantity `-1` with the original unit
  price), a positive quantity adds. Quantity is never zero. A line that changes an existing line
  refers to it with `original_line_id` (the `line_id` from `get_invoice`): the VAT rate, price basis
  and line reference come from the original; with no quantity and price the line reverses it in full.
- **Correcting a final invoice (végszámla):** give the advance deduction lines ("Előleg-…") with
  `original_line_id` too, fetched with `get_invoice` first. No advance flag is put on them — advance
  flags exist only when correcting an advance invoice.
- **Cancellation (sztornó):** when the whole invoice is void. Do not build a correction that cancels
  every line; tell the user that a cancellation is the right document.

Header fields (fulfillment date, due date, payment method, notes, language, exchange rate) can be
given with the correction; what you omit is inherited from the original. A draft (normal or
correction) can be changed later with `update_invoice_draft` — only drafts; after a change the
previous preview is void, so preview again before confirming.

Steps: `get_invoice` to show the original → agree the difference with the user →
`create_correction_invoice_draft` with a new `external_reference` → read back the difference totals →
`finalize_invoice` with `confirm=false` → only after explicit approval `confirm=true` with the
`preview_hash`. Only invoices your key can see (same company, mode and connection) can be corrected.

## Errors

- `validation-failed`: the result lists what to fix, field by field, in English and
  Hungarian. Fix the data or ask the user.
- `rate-limited`: wait for `retry_after_seconds`.
- `issuance-limit-exceeded`: the connection's issuing limit is reached — do not
  retry immediately; tell the user and try again at the earliest after
  `retry_after_seconds`. The draft was kept.
- `invoice-amount-out-of-range`: the amount is outside the configured range — agree
  with the user; do not retry unchanged.
- `approval-rejected`: the company administrator rejected this draft or email — do not
  retry unchanged; ask the user.
- `emergency-brake` / `key-suspended`: the connection has stopped — do not retry; the
  company administrator has to release it on the API connections page.
- `mcp-disabled` or a permission error: the company administrator has to turn MCP on
  (System → API connections, MCP tab), or the key lacks the permission.

## Magyar összefoglaló

- Mindig a `get_context` az első hívás; a pénznemet, az áfakulcsot és a fizetési
  módot csak az itt kapott értékek közül válassza. Ha a `test_mode` igaz, jelezze,
  hogy a számla a NAV TESZT rendszerébe megy, és e-mail nem küldhető.
- A menet: partner (`search_partners`, szükség esetén `create_partner`) → piszkozat
  (`create_invoice_draft`, egyedi `external_reference`-szel) → az összegek
  visszaolvasása → `finalize_invoice` `confirm=false` (előnézet) → a felhasználó
  kifejezett jóváhagyása után `confirm=true` az előnézet `preview_hash`-ével.
- A kiállítás visszafordíthatatlan. E-mailt csak kérésre küldjön, külön
  jóváhagyással; TESZT módban nem küldhető.
- Éles kapcsolaton alapértelmezés szerint a cég adminisztrátorának is jóvá kell
  hagynia a kiállítást és az e-mail-küldést: ilyenkor az előnézetben
  `approval_required: true`, a `confirm=true` pedig `pending_approval: true` választ
  ad. Ez nem hiba: jelezze a felhasználónak, ne ismételje a hívást, és az állapotot
  a `get_invoice` segítségével kérdezze le, legfeljebb percenként (`approval`, `email_approval`).
  Elutasításnál (`approval-rejected`) változatlan formában ne próbálja újra.
- Kiállított számlát javítani csak helyesbítő számlával (`create_correction_invoice_draft`,
  KÜLÖNBÖZET-sorokkal, csökkentésnél negatív mennyiséggel) vagy sztornóval (teljes visszavonás)
  lehet; a helyesbítő kiállítása ugyanúgy előnézettel és jóváhagyással megy. Meglévő tétel
  változásánál a sor az `original_line_id`-vel (a `get_invoice` `line_id`-je) hivatkozzon a tételre.
  Végszámla helyesbítésénél az előleg-levonás sorait is így adja meg; előleg-jelölés nem kerül rájuk.
- Hibánál a `retry_after_seconds` szerint várjon; leállított kapcsolatnál
  (`emergency-brake`, `key-suspended`) ne próbálja újra — a cég adminisztrátora
  oldja fel.
