<!-- Generált fájl — forrás: mtxszamla.hu 0.31.0. Ne szerkessze kézzel. -->

# Változásnapló / Changelog

A tárhely két, egymástól független verziót követ: az **MCP tool-sémát**
(`mcp_version`) és a **REST API** leírását. Zárójelben a programverzió, amellyel
a változás megjelent. A REST API főverziója változatlanul `v1`.

The repository follows two independent versions: the **MCP tool schema**
(`mcp_version`) and the **REST API** description. The program version that
shipped each change is in brackets. The REST API major version is still `v1`.

## MCP tool-séma / MCP tool schema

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
