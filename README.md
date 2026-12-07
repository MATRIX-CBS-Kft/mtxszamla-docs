<!-- Generált fájl — forrás: mtxszamla.hu 0.41.3. Ne szerkessze kézzel. -->

# MTX Számla — fejlesztői dokumentáció

[English version](README.en.md) · A magyar változat a kanonikus.

Az **MTX Számla** (<https://mtxszamla.hu>) magyar, NAV-kompatibilis online
számlázó. Ez a tárhely a külső rendszereknek szóló **REST API** és az AI-ügynököknek
szóló **MCP-szerver** nyilvános leírását tartalmazza. A program forráskódja nem
nyilvános; itt csak dokumentáció és az OpenAPI-leírás található.

## Hogyan működik a hozzáférés

- **Kinek érhető el:** minden adószámos cégformának (társas vállalkozás, egyéni
  vállalkozó, adószámos magánszemély, egyéb adószámos szervezet, adószámos
  tulajdonostársi közösség). Társasház nem használhatja.
- **Ki kapcsolja be:** a cég adminisztrátora, a *Rendszer → API-kapcsolatok*
  oldalon. Az MCP-szerver külön kapcsolóval, alapból kikapcsolva.
- **Egy kulcs = egy cég:** a kulcs egyetlen céghez kötött, és csak az ahhoz adott
  jogkörökkel (scope) használható. A kulcs értéke a kiadáskor egyszer látszik.
- **Teszt és éles üzemmód:** a teszt kulccsal kiállított bizonylat a NAV teszt
  környezetébe megy, külön sorszámkörrel; az éles kulccsal kiállított bizonylat
  valódi NAV-adatszolgáltatást indít.
- **Kliens-tesztmód:** éles cégnél is kérhető olyan kulcs, amely csak piszkozatot
  hozhat létre — az integráció így az éles rendszeren, kockázat nélkül próbálható.
- **IP-korlát:** a kulcshoz a hívó szerver kimenő IP-címe (vagy tartománya)
  rendelhető.

## REST API röviden

- Bázis-URL: `https://mtxszamla.hu/api/v1`
- Hitelesítés: `Authorization: Bearer <API-kulcs>`
- Formátum: JSON, UTF-8; hibák `application/problem+json` alakban, gépi kóddal.

| Végpontcsoport | Mire való |
|---|---|
| `/invoices` | számla piszkozata, kiállítása, lekérdezése, sztornója, PDF-je, kiegyenlítése |
| `/proformas` | díjbekérő létrehozása, lekérdezése, kiegyenlítettre állítása, érvénytelenítése |
| `/advance-invoices` | előlegszámla |
| `/partners` | partnertörzs keresése, felvétele, javítása |
| `/products` | terméktörzs |
| `/exchange-rates` | MNB-árfolyam |
| `/taxpayers`, `/vat-numbers` | NAV adószám- és közösségi adószám-ellenőrzés |
| `/ping` | kapcsolat-teszt, a telepített programverzióval |

Részletes leírás: [api/api-integracio.md](api/api-integracio.md) ·
OpenAPI: [api/openapi.yaml](api/openapi.yaml) (a futó rendszerből is:
`GET https://mtxszamla.hu/api/v1/openapi.yaml`).

## MCP röviden

- Végpont: `https://mtxszamla.hu/mcp` (Streamable HTTP; MCP 2026-07-28, a régebbi
  `initialize`-os egyeztetés is működik).
- Belépés: **bejelentkezéssel** (OAuth 2.0: Claude; ChatGPT egyedi klienssel) vagy **MCP-kulccsal**
  (`Authorization: Bearer` vagy `X-API-Key` fejléc).
- Claude Code-bővítmény: [MATRIX-CBS-Kft/mtxszamla-claude-plugin](https://github.com/MATRIX-CBS-Kft/mtxszamla-claude-plugin)
  (telepítés: [mcp/mcp/csatlakozas.md](mcp/mcp/csatlakozas.md), 3. pont).
- **Megerősítési kapu:** a kiállítás és a levélküldés első hívása csak előnézetet
  ad; a végrehajtáshoz a felhasználó kifejezett jóváhagyása után `confirm=true`
  kell, a kiállításnál az előnézet `preview_hash`-ével.
- **Adminisztrátori jóváhagyás (0.41.0):** éles kapcsolaton alapértelmezés szerint a
  kiállítás és a levélküldés a cég adminisztrátorának jóváhagyására is vár; ilyenkor a
  `confirm=true` `pending_approval: true` választ ad, az állapotot a `get_invoice`
  mutatja.
- **Biztonsági fékek:** a szerver érvényesíti őket, az ügynök nem kerülheti meg.
  A hozzáférés MCP-kulccsal vagy OAuth-hitelesítéssel, egyetlen cégre és meghatározott
  jogosultságokra korlátozva lehetséges. A REST- és MCP-kulcsok nem cserélhetők fel.
  A teszt- és éles üzemmód elkülönül. A számlázás piszkozattal indul; csak a kiállítás
  és az e-mailes küldés visszafordíthatatlan. A sorszám kiosztása előtt ellenőrzött
  kiállítási korlát, bruttóösszeg-sáv, automatikus felfüggesztés és vészfék védi a
  kiállítást. Választható a partner-engedélylista, a forrás-ellenőrzés és az IP-korlát.
  Számlalevél csak a partner rögzített címére küldhető. Az adminisztrátorok értesítést
  kapnak, és minden hívás szerepel a Kérés-naplóban. Áttekintő táblázat:
  [mcp/mcp-integracio.md](mcp/mcp-integracio.md), 12. fejezet.

| Tool | Mit csinál |
|---|---|
| `get_context` | a cég adatai, pénznemek, áfakulcsok, fizetési módok, üzemmód |
| `search_partners` | partner keresése név vagy adószám alapján |
| `search_products` | termék keresése név vagy cikkszám alapján |
| `create_partner` | új partner felvétele |
| `create_invoice_draft` | számla-piszkozat (idempotens `external_reference`-szel) |
| `create_correction_invoice_draft` | helyesbítő számla piszkozata kiállított számlához, különbözet-sorokkal |
| `create_storno_invoice_draft` | sztornó számla piszkozata kiállított vagy más programban kiállított számlához |
| `update_invoice_draft` | piszkozat fejlécének és tételeinek módosítása (kiállított számla nem módosítható) |
| `finalize_invoice` | kiállítás: előnézet, majd jóváhagyás után sorszám és NAV-adatszolgáltatás |
| `get_invoice` | egy számla teljes adata |
| `list_invoices` | számlák listája, lapozva |
| `list_external_invoices` | más programban kiállított, a NAV-ból letöltött kimenő számlák listája |
| `get_external_invoice` | egy külső számla adatai és tételei (a helyesbítő különbözetének kiszámításához) |
| `send_invoice_email` | számla küldése e-mailben, előnézet és jóváhagyás után |

| Prompt | Mit csinál |
|---|---|
| `issue_invoice` | lépésenkénti számlakiállítás jóváhagyással |
| `monthly_invoice_list` | egy hónap számláinak összesítése, csak olvas |
| `resend_invoice` | számla újraküldése e-mailben, jóváhagyással |
| `correct_invoice` | kiállított számla helyesbítése, a különbözet egyeztetésével és jóváhagyással |

Csatlakozás lépésről lépésre: [mcp/mcp/csatlakozas.md](mcp/mcp/csatlakozas.md) ·
Teljes leírás: [mcp/mcp-integracio.md](mcp/mcp-integracio.md) ·
Bemutató oldal: <https://mtxszamla.hu/ai-szamlazas-mcp>

## Korlátok és garanciák

A gépi hozzáférés korlátai (percenkénti kéréskorlát, kiállítási és levélküldési
korlátok) és garanciái a <https://mtxszamla.hu/gepi-hozzaferes> oldalon olvashatók.
Gépi úton is csak a jogszabálynak megfelelő bizonylat jöhet létre: a sorszámozás,
a tartalmi ellenőrzés, a kiállított számla módosíthatatlansága és a NAV-adatszolgáltatás
ugyanaz, mint a webes felületen.

## Verziók

| Mi | Hol látszik |
|---|---|
| Programverzió | a `/ping` válasz `software_version` mezője, az OpenAPI `info.version` |
| REST API főverzió | `v1` (az útvonalban) |
| MCP tool-séma | `mcp_version` minden MCP-válaszban, `X-Mtx-Mcp-Version` fejléc |
| MCP-protokoll | 2026-07-28 (és a régebbi `initialize`-os út) |

A kiadások: [CHANGELOG.md](CHANGELOG.md).

## Kapcsolat és hibajelentés

- Kérdés vagy dokumentációs hiba: nyisson **Issue**-t ebben a tárhelyben. Titkot,
  API-kulcsot vagy számlaadatot ne tegyen bele. Pull requestet nem fogadunk: a
  tartalom a program forrásából generálódik.
- Biztonsági hiba: [SECURITY.md](SECURITY.md).
- Ügyfélszolgálat: info@mtxszamla.hu
- Regisztráció: <https://mtxszamla.hu/regisztracio> · Cégeknek:
  <https://mtxszamla.hu/cegeknek#api>

## Licenc

A szöveg [CC BY 4.0](LICENSE), az OpenAPI-leírás és a kódminták [MIT](LICENSE-CODE)
licenc alatt használhatók. Jogtulajdonos: MATRIX CBS Kft.
