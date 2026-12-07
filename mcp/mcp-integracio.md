<!-- Generált fájl — forrás: mtxszamla.hu 0.41.3. Ne szerkessze kézzel. -->

# mtxszamla — MCP-integráció: számlázás AI-ügynökből

> Ez a dokumentum az MTX Számla **MCP-szerverének** (Model Context Protocol)
> használatát ismerteti. Az MCP-szerver a meglévő REST API szolgáltatásrétegét
> csomagolja tizennégy eszközbe (tool), így AI-ügynök vagy MCP-képes fejlesztői
> eszköz (Claude Code, Codex, saját ügynök) is kiállíthat számlát — **ugyanazon a
> NAV-köteles úton**, ugyanazokkal a jogszabályi garanciákkal, mint a webes
> felület és a REST API. Új számlázási logika nincs: a sorszámozás, az Áfa tv.
> 169. § szerinti tartalmi ellenőrzés, a véglegesített számla módosíthatatlansága
> és az automatikus NAV-adatszolgáltatás itt is a megszokott módon működik.
>
> A REST API leírása: `../api/api-integracio.md` (a súgóban „API
> integrációs dokumentáció”). A két dokumentum azonos kulcsokat, scope-okat,
> üzemmódokat és IP-korlátot használ; ez a dokumentum csak az MCP-specifikus
> részeket írja le, a többire hivatkozik.
>
> **Két, egymástól független verzió:** az **MCP tool-séma verziója**
> (`mcp_version`, jelenleg `2.5.0`) minden válaszban és az `X-Mtx-Mcp-Version`
> fejlécben megjelenik; **ennek a dokumentumnak a kiadása** 2.6 (2026-11-30).
> Tool-mező elvétele vagy új kötelező mező kizárólag új főverzióval történik.
>
> **2.5.0 (program: 0.37.0):** **Más programban kiállított számlák:** három új eszköz érhető el: `list_external_invoices`, `get_external_invoice` (egy külső számla adatai és tételei) és `create_storno_invoice_draft`. A `create_correction_invoice_draft` két új bemeneti mezővel (`external_invoice_id`, `partner_id`) és egy új kimeneti mezővel (`external_base`) bővült (4.6/C). Új hibakód: `external-chain`. A meglévő mezők változatlanok; a kliensben nincs szükség módosításra, az eszközlista frissítése ajánlott.
>
> **2.4.1 (program: 0.32.1):** a helyesbítő sora az alapszámla egy tételére hivatkozhat
> (`original_line_id`, 4.6/A): az ÁFA-kulcs, az áralap és a tétel-hivatkozás az eredetiből
> jön, mennyiség és ár nélkül a sor a tétel teljes ellentételezése. A `get_invoice` (és minden
> számla-kimenet) sorai a `line_id`-t is hordozzák (4.7). Végszámla helyesbítésénél az
> előleg-levonás sorait is így kell megadni; előleg-jelölés nem kerül rájuk. Új, nem kötelező
> mező; meglévő mező nem változott, a kliensnek nincs teendője (a tool-lista frissítése ajánlott).
>
> **2.4.0 (program: 0.32.0):** két új tool: `create_correction_invoice_draft` (4.6/A) —
> helyesbítő számla piszkozata kiállított számlához, KÜLÖNBÖZET-sorokkal és fejléc-adatokkal;
> `update_invoice_draft` (4.6/B) — piszkozat fejlécének és tételeinek módosítása. A kiállítás a
> `finalize_invoice`-szal megy, előnézettel és jóváhagyással. Új prompt: `correct_invoice`
> (4.11). A `get_invoice` és a `list_invoices` a sztornón és a helyesbítőn jelöli az
> alapszámlát (`original_invoice`). Meglévő mező nem változott, a kliensnek nincs teendője.
>
> **2.3.0 (program: 0.31.0):** a szerver az MCP **2026-07-28**-as protokollját
> szolgálja ki (`server/discover`, munkamenet és `initialize` nélkül, a kérés
> `_meta` mezőjében a protokollverzióval), a régi `initialize`-os egyeztetést
> (2025-11-25, 2025-06-18, 2025-03-26) továbbra is elfogadja. A lista-válaszok
> (`tools/list`, `resources/list`, `resources/templates/list`, `prompts/list`)
> 5 perces, `private` gyorsítótár-jelzést kapnak (`ttlMs`, `cacheScope`); a
> `resources/read` nem gyorsítótárazható. A szerver ikont hirdet (512×512 PNG),
> három promptot (4.11) és egy skillt (4.12), a toolok leírása pedig kimondja a
> lapozási határokat és a formátumokat. Mező nem változott, a kliensnek nincs teendője.
>
> **2.2.0 (program: 0.18.0, ChatGPT-előkészítés):** minden toolon mind a négy
> jelölés explicit (`readOnlyHint`, `destructiveHint`, `idempotentHint`,
> `openWorldHint` — a `finalize_invoice`, a `send_invoice_email` és a
> `create_invoice_draft` „open world”, mert a NAV-ot, illetve a levelezést
> érinti; a piszkozat céges inline vevőnél a NAV adószám-ellenőrzését hívja), és
> minden tool részletes `outputSchema`-t hirdet (a gyökérszinten a három közös
> mező kötelező, a beágyazott objektumok teljes leírást kapnak). OAuth:
> a `resource` paraméter csak az `/mcp` lehet (RFC 8707, eltérésre
> `invalid_target`), az access token audience-e az `/mcp` erőforrást is
> tartalmazza, és minden engedélyezési válasz `iss` paramétert kap (RFC 9207).
> Mező nem változott; az 1 óránál régebben kiadott OAuth access tokent a kliens
> a szokásos refresh-sel cseréli.
>
> **2.1.0 (program: 0.15.0):** minden tool és resource címe egy sorban
> kétnyelvű („Cégadatok / Company context”), minden toolon explicit
> `readOnlyHint` vagy `destructiveHint` (a `send_invoice_email` romboló, a
> `create_invoice_draft` nem), a tool-leírások nem utasítanak más tool
> hívására (a munkafolyamatot a szerver `instructions` szövege adja), és a
> szerver az `Origin` fejlécet ellenőrzi (12. fejezet, 11. pont). Mező nem
> változott, a kliensnek nincs teendője.
>
> **2.0.0 (program: 0.12.0, ÁSZF 6/A):** a `finalize_invoice` `confirm: true`
> hívása kötelezően viszi az előnézet `preview_hash`-ét (4.6); hiánya
> `confirmation-required`, a piszkozat közbeni változása `preview-stale` hiba.
> Az 1.0.0-s kliens, amely hash nélkül erősít meg, ezért átállást igényel.
>
> Célközönség: a számlázóhoz AI-ügynököt vagy MCP-klienst csatlakoztató
> fejlesztők, valamint a cégadminok és a szuperadminok, akik a hozzáférést
> beállítják. Bemutató oldal: `/ai-szamlazas-mcp` (14. fejezet).

---

## 1. Mi az MCP, és mit tud az MTX Számla MCP-szervere

Az MCP egy nyílt protokoll, amellyel egy AI-ügynök (a „kliens”) eszközöket és
adatforrásokat érhet el. Az MTX Számla **hosted** (az üzemeltető által futtatott)
MCP-szervert nyújt: nem kell telepíteni semmit, a kliensnek csak a végpontot és
egy API-kulcsot kell megadnia.

| Jellemző | Érték |
|---|---|
| Végpont | `https://<domain>/mcp` (éles: `https://mtxszamla.hu/mcp`) |
| Átvitel | Streamable HTTP, JSON-RPC 2.0, `POST /mcp` |
| Hitelesítés | `Authorization: Bearer <API-kulcs>` — cég-kötött **MCP-kulcs** (az API-kapcsolatok oldal MCP fülén); REST-kulccsal `403 key-kind-mismatch` (0.14.0) |
| Szerver neve | `MTX Számla` |
| Eszközök | 14 tool (4. fejezet) |
| Erőforrások | 2 resource: `mtx://company/context`, `mtx://invoice/{id}/pdf` |
| Nyelv | minden tool-leírás és hiba kétnyelvű: **angol az első, magyar a második sor**; a tool- és resource-cím egy sorban „magyar / angol” (2.1.0) |

**Egy kulcs = egy cég.** A kulcs egyetlen céghez kötött; a toolok soha nem
kérnek cégazonosítót, és más cég adata a kulcs számára nem létezik. A kiállító
mindig a kulcs cége.

**Díj:** az MCP a meglévő API-hozzáférés része, külön díj nélkül, ugyanazzal a
kulccsal.

---

## 2. Előfeltételek

1. **Engedélyezett cégforma.** Az MCP-szerver, mint az API is, a társas
   vállalkozás (Kft., Bt., Zrt., Nyrt., szövetkezet stb.), az egyéni vállalkozó,
   az adószámos magánszemély, az egyéb adószámos szervezet (egyesület,
   alapítvány) és az adószámos tulajdonostársi közösség számára érhető el
   (0.30.0). Társasháznál a hívás `403` választ kap
   (`api-not-available-for-legal-form`), a kulcs érvényességétől függetlenül.
2. **A cég adminisztrátora bekapcsolja az MCP-szervert.** Az alapérték
   **kikapcsolva** (a cégadatlapon a `mcp_enabled` jelző). A cégadmin a
   *Rendszer → API-kapcsolatok* oldal **MCP** fülén kapcsolja be (megerősítéssel)
   és ki; ugyanezt a szuperadmin is megteheti a *Cégek* oldalon. A bekapcsolás és
   a kikapcsolás naplózott esemény (a napló jelöli, ki kapcsolt). Kikapcsoláskor
   a meglévő MCP-kulcsok megmaradnak, de a végpont `403` problem+json választ ad,
   gépi kóddal: `mcp-disabled`, kétnyelvű `detail` mezővel.
3. **API-kulcs** a cég *Rendszer → API-kapcsolatok* oldalán, a szükséges
   scope-okkal (3. fejezet). Projektenként és környezetenként külön kulcs
   javasolt; a kulcs értéke a kiadáskor egyetlen alkalommal jelenik meg.
4. **IP-korlát.** A kulcsra beállított IP-engedélylista az MCP-n is érvényes,
   változtatás nélkül: más címről érkező hívás `403 ip-not-allowed`
   (REST dokumentáció 3.2). Fontos: a **kliens kimenő IP-címét** kell
   bejelenteni. Ha az ügynök felhős szolgáltatónál fut, a kimenő cím változhat —
   ilyenkor tartományt (CIDR) érdemes megadni.
5. **NAV-kulcsok.** A cégnél a kulcs módjához illő NAV technikai kulcsoknak
   rögzítve kell lenniük (REST dokumentáció 2.1).

6. **OAuth-kapcsolat (bejelentkezéssel, 0.15.0).** Kulcs helyett a Claude
   bejelentkezéssel is kapcsolódhat (OAuth 2.0, 10. és 12. fejezet). Ehhez a
   hozzájáruló felhasználónak a cég **adminjának** kell lennie, és a fenti 1., 2. és
   5. feltétel ugyanígy érvényes. A kapcsolat a cég API-kapcsolatai között egy
   MCP-kulcsként jelenik meg, ugyanazokkal a korlátokkal és védelmekkel.

**Kapuk sorrendje** (az első elbukó dönt): Bearer-kulcs vagy OAuth-token (`401 invalid-api-key`, OAuth-on `401 invalid-token`) →
kulcsfajta (`403 key-kind-mismatch`) → cégforma (`403 api-not-available-for-legal-form`) → IP-korlát (`403
ip-not-allowed`) → MCP-kapcsoló (`403 mcp-disabled`). Mindegyik HTTP-szintű
`application/problem+json` válasz, még a tool meghívása előtt.

---

## 3. Scope-ok és tool → jogosultság megfeleltetés

Az MCP a REST API scope-jait használja; egy új scope került bele,
az `invoice:send-email`. A scope-okat a kulcs kiadásakor lehet kijelölni
(*Rendszer → API-kapcsolatok → Engedélyek*); az új scope felületi felirata
„Számla kiküldése e-mailben (MCP)”.

| Tool | Cím (2.1.0) | Annotáció | Szükséges scope | Megjegyzés |
|---|---|---|---|---|
| `get_context` | Cégadatok / Company context | csak olvas | — (bármely érvényes, cég-kötött kulcs) | az első hívás minden munkamenetben |
| `search_partners` | Partnerkeresés / Search partners | csak olvas | `partner:read` | csak olvas |
| `search_products` | Termékkeresés / Search products | csak olvas | `product:read` | csak olvas |
| `create_partner` | Új partner / Create partner | ír, nem romboló | `partner:write` | kliens-tesztmódú (csak piszkozat) kulccsal is hívható |
| `create_invoice_draft` | Számla-piszkozat / Invoice draft | ír, nem romboló, idempotens, open world (NAV adószám-ellenőrzés) | `invoice:create` | sorszám és NAV-adatszolgáltatás nélkül |
| `create_correction_invoice_draft` | Helyesbítő piszkozat / Correction draft | ír, nem romboló, idempotens | `invoice:create` | sorszám és NAV-adatszolgáltatás nélkül; kliens-tesztmódú kulccsal is hívható |
| `create_storno_invoice_draft` | Sztornó piszkozat / Storno draft | ír, nem romboló | `invoice:create` | Piszkozat MTX-ben kiállított vagy külső (`external_invoice_id`) számlához, sorszám és NAV-adatszolgáltatás nélkül; kliens-tesztmódú kulccsal is hívható. |
| `list_external_invoices` | Külső számlák / External invoices | csak olvas | `invoice:read` | Más programban kiállított, NAV-ból letöltött kimenő számlák; csak éles kulccsal érhetők el. |
| `get_external_invoice` | Külső számla / External invoice | csak olvas | `invoice:read` | Egy külső számla adatai és tételei (a helyesbítő különbözetének kiszámításához); csak éles kulccsal érhető el. |
| `update_invoice_draft` | Piszkozat módosítása / Update draft | ír, nem romboló, idempotens | `invoice:create` | csak piszkozat; a korábbi `preview_hash` érvénytelen lesz |
| `finalize_invoice` | Számla kiállítása / Finalize invoice | romboló (visszafordíthatatlan) | `invoice:create` | nem kliens-tesztmódú kulcs; `confirm` kapu |
| `get_invoice` | Számla lekérése / Get invoice | csak olvas | `invoice:read` | csak olvas |
| `list_invoices` | Számlalista / List invoices | csak olvas | `invoice:read` | csak olvas |
| `send_invoice_email` | Számla e-mailben / Email invoice | romboló (a levél nem vonható vissza), külső hatás | `invoice:send-email` | külön scope, mert a levélküldés külső, nem visszavonható hatás; `confirm` kapu |
| resource `mtx://invoice/{id}/pdf` | Számla PDF / Invoice PDF | — | `invoice:read` |  |
| resource `mtx://company/context` | Cégadatok / Company context | — | — | azonos a `get_context` adatával |

A scope-ok **egymást nem helyettesítik**: az `invoice:create` nem jogosít
e-mail-küldésre, az `invoice:read` nem jogosít kiállításra. Hiányzó scope esetén a
tool `forbidden-scope` hibát ad, a `required_ability` mezőben a hiányzó scope
nevével.

**Javasolt minimális kulcsok:** egy „csak olvasó” ügynöknek `invoice:read` +
`partner:read` + `product:read`; egy kiállító ügynöknek ezeken felül
`partner:write` + `invoice:create`; az e-mail-küldés csak akkor, ha az ügynök
valóban küldjön levelet.

---

## 4. Az eszközök (toolok)

Minden eszköz **structured** (géppel olvasható) eredményt ad, amely a saját
mezői mellett mindig tartalmazza ezt a három mezőt:

| Mező | Jelentés |
|---|---|
| `test_mode` | `true`, ha a bizonylatok a NAV **TESZT** rendszerébe kerülnek |
| `environment` | `test` vagy `production` — az effektív üzemmód |
| `mcp_version` | a tool-séma verziója (`2.1.0`) |

Az eredmény szöveges része rövid összefoglaló sorral kezdődik, utána a JSON
tükör áll. **Pénzösszeg és mennyiség mindenhol decimális string** (pl.
`"12500.00"`), soha nem szám — a kliens se alakítsa lebegőpontossá.

A hiba is tool-eredmény (`isError: true`), nem protokollhiba, hogy a modell lássa és
javítani tudja a bemenetét (formátuma: 8. fejezet).

Minden tool **`outputSchema`**-t hirdet a `tools/list`-ben (2.2.0-tól). A
gyökérszinten a fenti három mező kötelező; a tool saját mezői és a hibaág
mezői (`code`, `message_en`, `message_hu`, `errors`, `detail`,
`required_ability`, `retry_after_seconds`) opcionálisak, mert ágtól függnek
(előnézet, jóváhagyásra vár, kiállítva, hiba). A beágyazott objektumok —
összegek (`totals`), tételek (`lines`), vevő, partner, termék, teljes számla,
jóváhagyás, előfizetési keret — teljes leírást kapnak: a mindig jelen lévő
kulcsok kötelezők, a pénzösszegek decimális stringek, a dátumok `date` vagy
`date-time` formátumúak. További mező a sémától függetlenül megjelenhet, ezért
a kliens ne tiltsa a többletmezőt.

### 4.1 `get_context` — a cég és a megengedett értékek

Mindig ezt hívja először az ügynök. **Bemenet:** nincs. **Kimenet:**

- `company` — `name`, `legal_name`, `tax_number`, `eu_tax_number`,
  `seller_ready` (a kiállító cég azonosítói rendben vannak-e) és `seller_issues`
  (mezőnként a hiányosságok; a javítás a számlázó alkalmazásban történik);
- `numbering` — `invoice_prefix`, `proforma_prefix`, `test_mode` esetén
  `test_number_prefix`, és `invoice_number_example` (minta, a számláló nem lép);
- `currencies` — `default` és `allowed` (ISO 4217 kódok);
- `vat_rates` — soronként `code`, `rate_percent` (string, mentességnél `null`),
  `label_en`, `label_hu`;
- `payment_methods`, `invoice_languages` (`hu`, `hu-en`);
- `subscription` — `status` (`trial`, `active`, `locked`, `dormant`, `exempt`) és
  `document_quota` (`used`, `limit`, `percent`, `reserve_only`, `starts_on`,
  `ends_on`; mentes cégnél `null`). Tartalék-sávban csak sztornó / helyesbítő
  állítható ki, kimerült keretnél a kiállítás elutasított;
- `api_key` — `name`, `scopes`, `draft_only` (az **effektív** kliens-tesztmód) és
  `draft_only_configured`.

Titok (SMTP-jelszó, NAV-kulcs, a kulcs értéke) a kimenetben soha nem szerepel.
Az ügynök a későbbi hívásokban csak innen vett értékeket használjon (áfakód,
pénznem, fizetési mód).

### 4.2 `search_partners` — partner keresése

**Bemenet:** `query` (kötelező, legfeljebb 100 karakter: a név vagy rövid név
részlete, illetve az adószám eleje — legalább 4 számjegy, kötőjellel vagy
anélkül; csoportazonosítóra is keres), `limit` (alapérték 20, legfeljebb 50;
fölötte 50-re vág, a válasz `limit` mezője a tényleges érték).

**Kimenet:** `partners[]`, `count`, `limit`. Csak **aktív** partnert ad; a `%` és az
`_` jel szó szerint értendő. Egy partner mezői: `id`, `type`, `name`,
`short_name`, `tax_number`, `group_member_tax_number`, `eu_tax_number`,
`third_country_tax_id`, `address` (12 mezős objektum), `email`,
`default_payment_method`, `default_payment_days`, `default_language`,
`default_currency`, `is_active`. Bankszámlaszám, megjegyzés, telefon,
kapcsolattartó és időbélyeg nincs a kimenetben. Csak olvas, idempotens.

### 4.3 `search_products` — termék keresése

**Bemenet:** `query` (kötelező, legfeljebb 100 karakter: a magyar vagy angol név
részlete, vagy a pontos cikkszám — `sku`), `limit` (mint fent). **Kimenet:**
`products[]`, `count`, `limit`; a termék egységára string, az áfakulcs kódja a
`vat_rate` mezőben. Csak aktív termék. Csak olvas, idempotens.

### 4.4 `create_partner` — új partner felvétele

**Bemenet:** `type` (`COMPANY` | `PRIVATE_PERSON`) és `name` kötelező; opcionális:
`short_name`, `contact_name`, `tax_number` (8-1-2 alak), `group_member_tax_number`
(csoportazonosító, 5-ös áfakód), `eu_tax_number`, `third_country_tax_id`, `email`,
`phone`, `address` (12 mezős objektum), `default_payment_method`,
`default_payment_days` (0–365), `default_language`, `default_currency`.

**Nem fogadott:** `bank_account` és `notes` (a modell ne írhasson pénzügyi
azonosítót és szabad szöveget a törzsbe); `company_id` (figyelmen kívül marad,
mindig a kulcs cége).

**Szabályok** (azonosak a REST `POST /partners` és a webes felület szabályaival):
érvényes ellenőrző számjegyű magyar adószám; belföldi cégnél adószám vagy
csoportazonosító kötelező; az 5-ös áfakódú szám a csoportmezőbe kerül;
magánszemélynél az adószám-mezők üresek; cégenként egyedi adószám (a kötőjeltől
függetlenül); a közösségi adószám (`eu_tax_number`) formátuma, tagállama és —
magyar cégnél — a törzsszám-egyezés ellenőrzött; az országkód nagybetű. A
NAV-lekérdezés (queryTaxpayer) a partner-felvételnél nincs.

**Kimenet:** `created: true`, `partner` (mint a 4.2-ben). Hibára
`validation-failed`, mezőnkénti sorokkal, egy körben az összes hibával. Nem
idempotens: **előbb keressen** (`search_partners`), és csak találat nélkül
hozzon létre. Naplózott esemény: `mcp.partner_created` (partner azonosítója, neve,
cég). A partnertörzs **üzemmódtól független**: a teszt módú kulccsal vagy kapcsolattal
felvett partner is a cég közös törzsébe kerül, és éles módban is látszik (az
üzemmód-szétválasztás a bizonylatokra és a sorszámkörökre vonatkozik).

### 4.5 `create_invoice_draft` — számla-piszkozat

Piszkozatot hoz létre **sorszám és NAV-adatszolgáltatás nélkül**. A validáció
azonos a REST `POST /invoices` kérésével.

**Bemenet (kiemelve):**

| Mező | Szabály |
|---|---|
| `external_reference` | **kötelező**, legfeljebb 100 karakter; idempotencia-kulcs (6. fejezet) |
| `partner_id` **vagy** `buyer` | a vevő: meglévő partner, vagy inline objektum (`type`: `company` \| `private_person` \| `foreign`; `name`; `tax_number`; `group_member_tax_number`; `eu_tax_number`; `third_country_tax_id`; `email`; `address{country_code, postal_code, city, street_name, public_place_category, number, building, staircase, floor, door, address_line1, address_line2}`) |
| `fulfillment_date` | kötelező, ÉÉÉÉ-HH-NN — a teljesítés dátuma |
| `payment_due_date` | fizetési határidő |
| `payment_method` | `TRANSFER`, `CARD`, `CASH`, `VOUCHER`, `OTHER` |
| `paid_on_issue` | „A számla fizetve!” opció (alapértelmezés `false`): FIZETVE-sáv a számlaképen, és a véglegesítés automatikusan rögzíti a teljes összeg kiegyenlítését a kiállítás napjával (forrás `AUTO`; készpénznél a készpénzes kiegyenlítés szabályai szerint). Csak akkor adja meg, ha a vevő a teljes összeget már kifizette; ilyenkor fizetési határidő nélkül is kiállítható — azonos a REST mezőjével |
| `currency` | kötelező, 3 betűs ISO-kód a `get_context` értékei közül |
| `exchange_rate` | devizás számlánál opcionális decimális string; elhagyva véglegesítéskor az MNB-árfolyam töltődik be |
| `language` | `hu` \| `hu-en` |
| `notes`, `payment_notes` | megjegyzés (legfeljebb 5000), illetve fizetési megjegyzés (legfeljebb 2000) |
| `lines[]` | 1–200 tétel: `product_id`, `description`, `quantity` (kötelező, string), `unit`, `net_unit_price` **vagy** `gross_unit_price` (a kettő együtt nem adható), `vat_rate_code`, `is_intermediated_service` |
| `expected_gross_total` | opcionális: a várt bruttó végösszeg; eltérésnél `expected-total-mismatch` hiba, a piszkozat nem jön létre, a `computed` mező a számolt összegeket adja (REST 5.1) |

**Kedvezmény:** negatív egységár és mennyiség normál számlán nem véglegesíthető
(a `finalize_invoice` `validation-failed` hibát ad). A kedvezményt egy soron adja
meg: mennyiség 1, `gross_unit_price` = a kedvezményes teljes bruttó, a kupon a tétel
megnevezésében (REST 5.1 „Kedvezmény, kupon”).

**Kerekítés (0.11.0):** HUF-on a tételösszeg egész forint, készpénznél a
fizetendő 5 Ft-ra kerekül; a szerver számol, a kliens alkalmazkodik. A
`totals.payable` a fizetendő, a `totals.rounding_difference` a különbözet.

**A kelt nem adható meg:** a kiállítás napja a véglegesítés napja lesz (REST 5.1/A).

**Belföldi céges inline vevőnél** a program a NAV-nál szinkron ellenőrzi az
adószámot (queryTaxpayer, időkorláttal); a NAV átmeneti kiesésekor a hívás
átengedi, érvénytelen adószámra `invalid-tax-number` hibát ad. Demó cégnél ez a
NAV-ellenőrzés elmarad (a bizonylat NAV-hoz nem jut); a formátum-ellenőrzés marad.

**Az MCP v1-ben nem érhető el** (a séma nem kínálja, a tool nem adja tovább):
`proforma_id`, `advance_invoice_ids`, `settles_proforma_id`, `finalize`,
`online_payment`, `send_email`, `email_template_id`. Ha egy ilyen
mező mégis megérkezik, figyelmen kívül marad.

**Kimenet:** `invoice_id`, `invoice_number` (piszkozaton `null`), `status`
(`draft`), `type`, `external_reference`, a dátumok, `payment_method`, `currency`,
`exchange_rate`, `language`, `buyer{partner_id, name, tax_number}`,
`totals{net, vat, gross, payable, rounding_difference, net_huf, vat_huf, gross_huf}`, `lines[]`, `duplicate`,
`draft_only`, `warnings[]` (`{message_en, message_hu}` — a véglegesítés előtti,
nem blokkoló figyelmeztetések).

### 4.6 `finalize_invoice` — kiállítás (`confirm` kapuval)

A piszkozatot **kiállítja**: sorszámot kap, a program tárolja a számlaképet, és
automatikusan elindul a NAV-adatszolgáltatás (aszinkron, a háttérsoron). A
művelet **visszafordíthatatlan**; hiba csak sztornóval vagy helyesbítő
számlával javítható, amit az MCP v1 nem tud kiállítani.

**Bemenet:** `invoice_id` (kötelező), `confirm` (opcionális, alapérték `false`),
`preview_hash` (a `confirm: true` mellett kötelező).

- **`confirm` nélkül** (vagy `false` értékkel) a tool **csak előnézetet** ad:
  `preview: true`, `confirmation_required: true`, a számla összesítője
  (a 4.5 kimenetével azonos mezők), `preview_hash`, `draft_only`, `warnings[]`.
  A piszkozat változatlan marad, **sorszám nem fogy**, a korlátba nem számít bele.
- **`confirm: true`** mellett lefut a véglegesítés. Az ügynök ezt **csak a
  felhasználó kifejezett jóváhagyása után** hívja — ez a `confirm` kapu célja —,
  és visszaküldi a jóváhagyott előnézet **`preview_hash`** értékét. Hash nélkül
  (vagy hibás alakúval) a válasz `confirmation-required` hiba.
- **Előnézethez kötött kiállítás (ÁSZF 6/A.3).** A `preview_hash` a piszkozat
  tárolt adatállapotának lenyomata (fejléc, tételek, végösszegek, vevőadat). Ha a
  piszkozat az előnézet óta megváltozott (például a felületen szerkesztették), a
  hívás `preview-stale` hibát ad: a számla nem jön létre, sorszám nem fogy, a hiba
  pedig a friss előnézetet (`preview`) és az új `preview_hash`-t hozza. Az
  ügynök ezt mutassa meg a felhasználónak, és új jóváhagyás után az új hash-sel
  erősítsen meg. Devizás számlán a lenyomat a számla pénznemében tárolt adatokra
  szól; a kiállítás napjára feloldott MNB-árfolyamból számolt forintértékek
  eltérése nem `preview-stale`.

**Kimenet kiállítás után:** a 4.5 mezői, valamint `invoice_number`, `status:
finalized`, `already_finalized`, `nav_status` (a legutóbbi NAV-tranzakció állapota,
vagy `QUEUED`, amíg a beküldés sorban áll; demó cégnél `null`, mert ott NAV-adatszolgáltatás
nincs), `pdf_url` és `pdf_resource_uri` (mindkettő értéke
`mtx://invoice/{id}/pdf`). Az MCP-kliens a PDF-et a `resources/read` hívással
olvashatja be. A 0.41.3-as verzió előtt a `pdf_url` a REST-végpontra mutatott,
amely MCP-kulccsal nem érhető el.

**Idempotens:** már kiállított bizonylatra ugyanaz a válasz érkezik
(`already_finalized: true`), nem hiba — a REST ilyenkor `409`-et ad. Párhuzamos
hívásnál is ez az eredmény.

**Eltérések a REST-től (szándékosak):**

- kliens-tesztmódú (csak piszkozat) kulccsal a `confirm: true` hívás **`draft-only`
  hibát** ad (a REST ilyenkor sikeres választ ad a piszkozattal) — az ügynöknek
  egyértelmű jelzés kell, hogy számla nem keletkezett;
- a kliens-tesztmódban készült piszkozat a kapcsoló kikapcsolása után sem
  véglegesíthető API-n vagy MCP-n: `draft-only-artifact`;
- óránkénti korlát (7. fejezet).

A NAV-adatszolgáltatás eredménye később a `get_invoice` `nav` mezőjéből követhető.

**Jóváhagyás (0.14.0; 0.41.0 óta éles kapcsolaton alapértelmezés).** Éles
üzemmódú kapcsolaton a kiállítás alapértelmezés szerint a cég adminjának
jóváhagyására vár; teszt üzemmódban alapértelmezés szerint nincs ilyen követelmény. A cég adminja ezt cégszinten
(Automatikus / Mindig / Kikapcsolva) és kapcsolatonként állíthatja; a
kikapcsoláshoz a következmények tudomásulvétele szükséges, és minden aktív cégadminisztrátor e-mailt kap róla. Az
előnézet `approval_required` mezője előre jelzi, hogy a megerősítés jóváhagyásra
fog várni. Ilyenkor a `confirm: true` hívás **nem hiba**, hanem jóváhagyásra váró
választ ad; a piszkozat megmarad, nem kap sorszámot:

```json
{"invoice_id": 812, "status": "draft", "pending_approval": true,
 "approval": {"id": 55, "status": "pending", "requested_at": "…", "expires_at": "…",
              "decided_at": null, "poll_after_seconds": 60},
 "already_finalized": false}
```

A cég adminja e-mailt (és ha bekapcsolta, böngésző-értesítést) kap, és a felületen
megerősítés (hardverkulcs, kulcs nélkül jelszó) után jóváhagyja vagy elutasítja. A kérés **24 óráig** érvényes. Az ügynök a `get_invoice`-szal kérdezzen
rá, legfeljebb a `poll_after_seconds` gyakorisággal: a kész állapotot az
`invoice.is_finalized: true` és az `invoice.approval.status: "approved"` jelzi.
Ugyanarra a piszkozat-állapotra az ismételt `confirm: true` ugyanazt a kérést adja.
Elutasítás után a **változatlan** piszkozatra `approval-rejected` hiba jön; a
módosított piszkozat új kérést indít. A jóváhagyás pillanatában minden védelem
(korlát, vészfék, sáv, felfüggesztés, forrás, partner) újra lefut — ha valamelyik
megállítja, a kérés jóváhagyásra vár tovább.

Ha a jóváhagyás ki van kapcsolva, és éles kapcsolaton jóváhagyás nélkül készül
számla, a cég adminisztrátorai alapértelmezés szerint e-mailt kapnak róla.
Az értesítés a cégszintű alapbeállításoknál kapcsolható ki.

### 4.6/A `create_correction_invoice_draft` — helyesbítő számla piszkozata (0.32.0)

Kiállított számla nem módosítható; a változás helyesbítő számlával (NAV: MODIFY,
`modificationIndex`) vagy sztornóval rögzíthető. A tool a helyesbítő **piszkozatát**
hozza létre — ugyanazon az úton, mint a webes számlaszerkesztő, ugyanazzal a
szabálykönyvvel.

**Bemenet:** `invoice_id` (a helyesbítendő, véglegesített MTX-számla azonosítója) vagy `external_invoice_id` (a más programban kiállított számla azonosítója, 4.6/C). A két mező közül pontosan egyet kell megadni. További mezők: `external_reference` (kötelező, idempotencia-kulcs; a helyesbítők saját névterében —
egy azonos referenciájú normál piszkozattal nem ütközik), `lines` (kötelező, 1–200
**különbözet-sor**, a `create_invoice_draft` sor-mezőivel), `modification_reason`
(nem kötelező; üresen a kiállításkor töltődik ki), `expected_gross_total` (nem
kötelező; a különbözet bruttója, csökkentésnél negatív).

**Fejléc-adatok (nem kötelező):** `fulfillment_date`, `payment_due_date`, `payment_method`,
`paid_on_issue`, `notes`, `payment_notes`, `language`, `exchange_rate` — ugyanaz a kör, mint a
számlaszerkesztő helyesbítő módjában. A meg nem adott mező az alapszámlából öröklődik (a
teljesítés, a határidő, a fizetési mód, a pénznem, az árfolyam, a nyelv, a megjegyzés és a
vevő adatai). A kelt nem állítható (a kiállítás napja lesz); a pénznemet és a vevőt a
szabálykönyv köti.

**Különbözet-sor:** a sor azt írja le, **mennyivel változik** az alapszámla, nem a
teljes új tartalmat. Csökkentésnél a mennyiség negatív (`"-1"`), növelésnél pozitív;
**nulla mennyiség nem adható meg** (`validation-failed`). Az egységár pozitív marad;
az előjel a mennyiségen van (kanonikus alak).

**Hivatkozás az eredeti tételre (`original_line_id`, 0.32.1):** a különbözet-sor megadhatja
az alapszámla egy tételének azonosítóját (a `get_invoice` sorainak `line_id`-je). Ez a
számlaszerkesztő „tétel lehozása” funkciójával azonos:

- az **ÁFA-kulcs**, az **áralap** (nettó vagy bruttó), a termék, a VTSZ és a tétel-megjegyzés
  az eredeti tételből jön; `vat_rate_code` és `product_id` ilyenkor nem adható meg
  (`validation-failed`);
- a megnevezés, az egység, a mennyiség és az egységár elhagyható. **Mennyiség és ár nélkül**
  a sor az eredeti tétel **teljes ellentételezése** (negált mennyiség, az eredeti tárolt
  összegének pontos negáltja); megadott mennyiséggel vagy árral részleges különbözet;
- nettó alapú tételre `gross_unit_price`, bruttó alapúra `net_unit_price` nem adható;
- csak a helyesbített számla **saját** tétele hivatkozható; más számla (vagy nem létező)
  tétele `validation-failed` a `lines.<n>.original_line_id` mezőn.

**Előleg-jelölés:** a kliens nem adhatja meg (`advance_indicator`, `advance_source_invoice_id`:
`validation-failed`). A szerkesztővel azonosan **csak előlegszámla helyesbítőjén** kerül a
sorokra — ott minden sorra. **Végszámla helyesbítésénél** az előleg-levonás („Előleg-…”)
sorait is `original_line_id`-vel adja meg, előbb a `get_invoice`-szal lekérve; a helyesbítőn
ezek jelöletlen különbözet-sorok, és a NAV-adatszolgáltatásban sincs rajtuk előleg-adat
(`advanceData`), ugyanúgy, mint a szerkesztőben készült végszámla-helyesbítőn.

**Kapuk:** `invoice:create` scope; az alapszámla csak a kulcs cégén, üzemmódjában és
— kapcsolat-kötött kulcsnál — a saját kapcsolatán belül látszik (egyébként
`not-found`). Piszkozat, sztornó és díjbekérő nem helyesbíthető; a szabálykönyv
blokkoló szabályai (például párhuzamos helyesbítő-piszkozat, sztornózott alapszámla)
`modification-rule` hibát adnak a szabálykódok listájával (`errors.rules`). A
kliens-tesztmódú kulcs is létrehozhatja a piszkozatot; kiállítani nem tudja.

**Kimenet:** a piszkozat összesítője (`type: CORRECTION`) + `original_invoice_id`,
`original_invoice_number`, `modification_index` (a kiállításkor kap értéket),
`duplicate`, `draft_only`, `warnings`.

**Kiállítás:** `finalize_invoice` — `confirm=false` előnézet, majd a felhasználó
kifejezett jóváhagyása után `confirm=true` az előnézet `preview_hash`-ével, mint a
normál számlánál. A helyesbítő a kulcs üzemmódját követi: teszt-kapcsolattal készült
piszkozatból nem lesz éles számla.

**Helyesbítő vagy sztornó?** Ha a számla egészében érvénytelen, a sztornó a megfelelő
bizonylat; ne készítsen minden sort kioltó helyesbítőt.

### 4.6/C Más programban kiállított számlák helyesbítése és sztornózása: `list_external_invoices`, `get_external_invoice`, `external_invoice_id`, `create_storno_invoice_draft`

A NAV-ból letöltött, más számlázóprogramban kiállított kimenő számlákhoz MCP-n keresztül is készíthető helyesbítő és sztornó számla.

**Feltételek és működés**

- Csak éles kulccsal, éles környezetű cégnél használható. TESZT kulccsal a lista üres, hivatkozott számla esetén a hibakód `not-found`.
- Csak normál kategóriájú, forintban kiállított alapszámla módosítható.
- A számlalánc adatai a NAV-ból származnak (`queryInvoiceChainDigest`). A `finalize_invoice` a kiállítás előtt frissíti őket. NAV-hiba esetén a hibakód `external-chain`, a bizonylat nem kap sorszámot. Ha a számlalánc adatai 15 percnél régebbiek, a kiállítás nem lehetséges (`modification-rule`, szabálykód: `EXT-02`).
- Egy számlalánchoz legfeljebb 1000 módosító okirat tartozhat (`EXT-05`).
- A másik számlázóprogram nem értesül az MTX Számlában kiállított okiratról.

**`list_external_invoices`** (scope: `invoice:read`; csak olvasás)

A cég más programban kiállított, NAV-ból letöltött kimenő számláinak listája. Opcionális bemenetek: `invoice_number`, `from`, `to` (kelt, ÉÉÉÉ-HH-NN).

Kimenet: `external_invoices` (legfeljebb 50 elem: `id`, `invoice_number`, `operation`, `original_invoice_number`, `modification_index`, `issue_date`, `fulfillment_date`, `category`, `currency`, `customer_name`, `customer_tax_number`, `gross_total`) és `count`. Az `id` értékét `external_invoice_id` néven adja meg a külső számlát használó eszközöknek.

**`get_external_invoice`** (scope: `invoice:read`; csak olvasás)

Egy külső számla adatait és tételeit adja vissza, amelyek alapján kiszámítható a helyesbítő számlán szereplő különbözet. Bemenet: `external_invoice_id` (kötelező).

Kimenet: `external_invoice` — a REST `GET /external-invoices/{id}` válaszával azonos szerkezet (lásd az API-dokumentáció 5.15 szakaszát): `id`, `invoice_number`, `operation`, `original_invoice_number`, `modification_index`, `issue_date`, `fulfillment_date`, `category`, `currency`, `customer` (`name`, `tax_number` — a listától eltérően objektumban), `net_total`, `gross_total`, valamint `lines_available` és `lines` (`line_number`, `description`, `quantity`, `unit`, `net_unit_price`, `net_amount`, `vat_amount`, `gross_amount`, `vat_rate`, `advance_indicator`, `line_operation`).

A tételek a kiválasztott okirathoz tartoznak, nem a számlalánc hatályos állapotát mutatják. A lánc további tagjait a `list_external_invoices` segítségével keresse meg (`original_invoice_number`), majd kérje le őket egyenként.

Ha csak kivonatszintű adat érhető el, `lines = null`, `lines_available = false`. Az eszköz nem végez NAV-hívást; más céghez tartozó számla vagy tesztkulcs esetén `not-found` hibakódot ad.

**`create_correction_invoice_draft` külső alapszámlához**

Az `invoice_id` helyett az `external_invoice_id` mezőt adja meg. Megadható a `partner_id`, ha a NAV-adatokból nem azonosítható a vevő; az `original_line_id` tiltott, mert az MTX Számlában kiállított számlák tételeire hivatkozik.

A kimenet az `external_base` objektumot tartalmazza (`invoice_number`, `issue_date`, `external_invoice_id`); az `original_invoice_id` értéke ilyenkor `null`. A tételek mezőit, az idempotenciát és a kiállítás menetét a 4.6/A szakasz ismerteti.

**`create_storno_invoice_draft`** (scope: `invoice:create`; kliens-tesztmódú kulccsal is hívható)

Sztornó számla piszkozatát készíti el. Bemenet: `invoice_id` vagy `external_invoice_id` (pontosan egy kötelező), opcionális `partner_id` (csak külső alapszámlánál).

Külső alapszámla esetén a sztornó számla az alapszámla és a lánc minden hatályos módosító okirata összes tételét ellentétes előjellel tartalmazza. Ha a lánc tételmódosítást (MODIFY) tartalmaz, a sztornó automatikusan nem készíthető el.

Kimenet: a piszkozat összesítője, valamint `original_invoice_number`, `external_base`, `draft_only`, `warnings`.

Az eszköz nem állít ki számlát. A kiállítás a `finalize_invoice` eszközzel, előnézet után, a felhasználó kifejezett jóváhagyásával történik (`confirm`).

**Hibák:**

- `external-chain` — a számlalánc nem kérhető le vagy nem használható (például a NAV nem érhető el, az alapszámlát még nem töltötték le, vagy a környezet nem éles). Ez a hibakód jelenik meg a `finalize_invoice` hívásakor akkor is, ha a számlalánc a piszkozat létrehozása óta új okirattal bővült. Utóbbi esetben a kiállítás leáll, a bizonylat nem kap sorszámot, a számlalánc adatai frissülnek; sztornó piszkozatnál a tételek is. Ellenőrizze a piszkozatot, majd kérjen új előnézetet és jóváhagyást; ezt követően próbálja újra a kiállítást.
- `modification-rule` — a módosítás nem felel meg a számlázási szabályoknak (`errors.rules`; például `EXT-08`: az alapszámla előlegszámla; `EXT-11`: sztornózáskor a számlalánc előlegtételt tartalmaz; `EXT-09`: egy korábban kiállított okirat még nem szerepel a NAV-ból lekért láncban).
- `not-found` — más céghez tartozó számla vagy nem éles környezet.

### 4.6/B `update_invoice_draft` — piszkozat módosítása (0.32.0)

Egy **piszkozat** (normál vagy helyesbítő) fejlécének és/vagy tételeinek módosítása, a
számlaszerkesztő mentésével azonos úton.

**Bemenet:** `invoice_id` (kötelező); a fejléc-adatok közül bármelyik (lásd 4.6/A);
`modification_reason` (csak helyesbítőn és sztornón hat); `lines` (nem kötelező — megadva a
**teljes** tétellistát cseréli). Normál piszkozaton a mennyiség pozitív; helyesbítő
piszkozaton előjeles különbözet, nulla nélkül, és a sor hivatkozhat az eredeti tételre
(`original_line_id`, mint a 4.6/A-ban); normál piszkozaton ez a mező `validation-failed`.
Csak a megadott mezők változnak.

**Nem módosítható:** kiállított számla (`conflict` — javítása helyesbítővel vagy sztornóval),
a kelt, a pénznem és a vevő. Idegen cég, más üzemmód vagy más kapcsolat piszkozata
`not-found`. Helyesbítő piszkozaton a szabálykönyv a mentéskor fut (`modification-rule`). A sztornó számla tételeit, a NAV-ból átvett összegű tételeket és a külső előleget levonó tételeket a teljes tétellista küldésekor változatlanul kell visszaküldeni; módosításuk vagy törlésük esetén a rendszer hibát ad.

**Előnézet:** a tartalom változásával a korábbi előnézet `preview_hash`-e érvénytelen; a
`finalize_invoice` ilyenkor `preview-stale` hibát ad. Módosítás után kérjen új előnézetet,
és azt hagyassa jóvá.

### 4.7 `get_invoice` — egy számla lekérdezése

**Bemenet:** **pontosan az egyik**: `invoice_id` vagy `invoice_number` (pontos
egyezés); mindkettő vagy egyik sem: `validation-failed`. **Kimenet:** `invoice`
(a REST `GET /invoices/{id}` válaszával azonos mezőkészlet: fej, tételek,
fizetettség, NAV-állapot) és `pdf_resource_uri` (piszkozatnál `null`). Az MCP-n
az `invoice` többlete az `approval` és az `email_approval` mező, valamint a sorok `line_id`-je (lásd lent). Az `approval`: a kiállítás legutóbbi jóváhagyási kérése
(`id`, `status`: `pending` | `approved` | `rejected` | `expired`, `requested_at`,
`expires_at`, `decided_at`, `poll_after_seconds`), kérés nélkül `null`. Az
`email_approval` (0.41.0) ugyanilyen szerkezetben a számlalevél küldésére vonatkozó
legutóbbi jóváhagyási kérést tartalmazza (4.9). A tételsorok
az MCP-n a `line_id`-t is hordozzák (0.32.1) — a helyesbítő `original_line_id`-je erre
hivatkozik; a sor `advance_indicator` és `advance_source_invoice_id` mezője a végszámla
előleg-levonás sorait jelöli.

A `partner` blokk piszkozaton a partnertörzs aktuális, a kiállításkor várható adatait
adja (a számlán megjelenő név, adóazonosító, cím, e-mail); a kiállított számlán a
kiállításkor rögzített adatokat, amelyekre a törzs későbbi módosítása nem hat. A
`list_invoices` és a REST számla-végpontok ugyanígy működnek.

Sztornón és helyesbítőn az `original_invoice` (`invoice_id`, `invoice_number`) az
alapszámlát jelöli (0.32.0); más bizonylaton `null`.

**Láthatóság:** csak a kulcs saját cégének, **üzemmódjának** és **kapcsolatának**
bizonylata. Idegen cég, a másik üzemmód vagy másik kapcsolat bizonylata
`not-found` — a létezése sem derül ki. Díjbekérő-jellegű bizonylat szintén
`not-found`.

### 4.8 `list_invoices` — számlák listázása

**Bemenet (mind opcionális):** `partner_id`; `from`, `to` (a **kiállítás**
dátuma, ÉÉÉÉ-HH-NN, a határnapok beleesnek); `status` (`draft` | `finalized` |
`stornoed` — életciklus); `payment_status` (`UNPAID` | `PARTIAL` | `PAID` |
`OVERPAID`); `limit` (alapérték 20, legfeljebb 50); `cursor`.

A teljes, 50 elemes oldal hosszú nevekkel nagy válasz lehet (a Claude Code kb.
10 000 token fölött figyelmeztet); ha csak néhány elem kell, kérjen kisebb oldalt.
A válaszméretet a három lapozó toolra (`list_invoices`, `search_partners`,
`search_products`) teszt őrzi: reális adatokkal a figyelmeztetési határ alatt marad.

**Kimenet:** `invoices[]`, `count`, `has_more`, `next_cursor`. A lista az
`id` szerint csökkenő (legújabb elöl). A `next_cursor` **átlátszatlan** érték:
a következő hívás `cursor` mezőjébe kell másolni, változtatás nélkül; az utolsó
oldalon `null`. Hibás kurzorra `validation-failed`. Egy listaelem tömör (tételsor
nélkül; a partnerből `id`, `name`, `tax_number`), és tartalmazza a
`pdf_resource_uri`-t, az `email_delivery` mezőt (a legutóbbi elküldött vevői levél
kézbesítése, `null`, ha nincs követési adat) és — sztornón és helyesbítőn — az
`original_invoice` alapszámla-jelölést. A teljes bizonylatot a `get_invoice` adja.

### 4.9 `send_invoice_email` — számla küldése e-mailben (`confirm` kapuval)

A véglegesített számla **tárolt PDF-jét** e-mailben elküldi a partner **rögzített**
címére, a cég saját SMTP-fiókjáról, a meglévő levélküldési úton (a levél
naplózott, az *E-mail napló* sorában `QUEUED` állapotban jelenik meg).

**Bemenet:** `invoice_id` (kötelező), `confirm` (alapérték `false`). **Címzett-paraméter
nincs:** a `to` és a `cc` figyelmen kívül marad — így egy félrevezetett modell sem
küldhet számlát idegen címre.

- **`confirm` nélkül** előnézet: `sent: false`, `confirmation_required: true`,
  `recipient`, `subject`, `invoice_number`, `sendable`, `customer_emailed_at` (a
  korábbi küldés ideje — így elkerülhető a dupla küldés) és `email_delivery` (a korábbi
  levél kézbesítése). Nem küld, a korlátba nem
  számít bele.
- **`confirm: true`** (éles bizonylaton) a levelet sorba állítja: `sent: true`,
  `status: "queued"`, `recipient`, `subject`, `email_log_id`. A tényleges kézbesítés
  a háttérsoron történik.

**Jóváhagyás (0.41.0).** Ha a kapcsolaton jóváhagyás szükséges (éles kapcsolaton
ez az alapértelmezés, lásd 4.6), az előnézet `approval_required: true` értéket ad,
és a `confirm: true` hívás **nem küldi el a levelet**: jóváhagyási kérést rögzít, és `sent: false`,
`pending_approval: true`, `approval` választ ad (nem hibát). A levél csak azután
megy ki, hogy a cég adminja a felületen jóváhagyta; az állapotot a `get_invoice`
`invoice.email_approval` mezője adja. A kérés arra a levélre vonatkozik, amelyet az
adminisztrátor az oldalon lát: ha közben a partner e-mail-címe megváltozik, vagy a számla más úton
kimegy, a kérés lejár, és a rendszer nem küldi el a levelet. Ugyanarra a levélre az ismételt
`confirm: true` ugyanazt a kérést adja; jóváhagyott kérés esetén a válasz `sent: true`, újabb
levél küldése nélkül. Elutasítás után ugyanarra a címre `approval-rejected` hibát ad.
Kikapcsolt jóváhagyásnál a jóváhagyás nélkül kiment éles levélről a cég adminjai
e-mailt kapnak (kikapcsolható).

**TESZT bizonylat nem megy e-mailben.** TESZT üzemmódú bizonylatot (TESZT kulccsal
vagy teszt módú cégnél) az MCP és a REST API nem küld el, mert a levél a partner
valódi címére menne egy nem valódi számláról. Az előnézet ilyenkor `sendable:
false` értéket ad, a `confirm: true` hívás `test-mode-email` hibát. (A webes
felületről teszt módban is küldhető levél.) Tesztmódban tehát a négylépéses
folyamat (9. fejezet) 4. lépése csak előnézet.

### 4.10 Erőforrások (resource)

- **`mtx://company/context`** (`application/json`) — a `get_context` adata
  csak olvasható dokumentumként, a `test_mode`/`environment`/`mcp_version`
  mezőkkel.
- **`mtx://invoice/{id}/pdf`** (`application/pdf`, base64 `blob`) — a
  számla **a véglegesítéskor tárolt** PDF-je. A rendszer a bizonylatmegőrzés
  érdekében soha nem generálja újra. A REST-kliens továbbra is a saját REST-kulcsával a
  `GET /api/v1/invoices/{id}/pdf` végpontot használja. Scope:
  `invoice:read`. Hiba esetén a resource JSON-RPC hibát ad, a gépi kód az
  `error.message` elején: `[not-found]` (idegen vagy nem látható bizonylat),
  `[pdf-not-available]` (piszkozat vagy hiányzó fájl), `[forbidden-scope]`.

A PDF személyes adatot tartalmaz: az ügynök ne továbbítsa kontroll nélkül
harmadik félnek.

### 4.11 Promptok (kész parancsok)

A szerver négy promptot hirdet (`prompts/list`, `prompts/get`). A Claude Code a
`/` menüben perjeles parancsként mutatja őket. A prompt **csak szöveget ad** a
modellnek: adatot nem olvas, jogkört nem ad; a toolok kapui (scope, ÁSZF,
korlátok, előnézet és jóváhagyás) változatlanul érvényesek. A szöveg angol, a
végén azzal a kéréssel, hogy a modell a felhasználó nyelvén válaszoljon; a cím
és a leírás kétnyelvű.

| Prompt | Argumentum | Mit csinál |
|---|---|---|
| `issue_invoice` | `buyer` (kötelező), `items`, `payment_method` | a 9. fejezet munkamenete: `get_context` → vevő → piszkozat → előnézet (`confirm=false`) → kiállítás csak kifejezett jóváhagyás után |
| `monthly_invoice_list` | `month` (`ÉÉÉÉ-HH`, alapból az aktuális hónap) | a hónap számlái lapozva, összesítve pénznemenként, NAV- és fizetési állapot szerint; csak olvas |
| `resend_invoice` | `invoice_number` (kötelező) | `get_invoice` → `send_invoice_email` előnézet → küldés külön jóváhagyás után; TESZT módban nem küld |
| `correct_invoice` | `invoice_number` (kötelező) | `get_invoice` → ha nincs találat: `list_external_invoices` → a módosítás egyeztetése → helyesbítés: `create_correction_invoice_draft` (csak a különbözet; MTX-számla meglévő tételeinél, az előleglevonási sorokat is beleértve, `original_line_id`-vel; külső számlánál `external_invoice_id`-vel, `original_line_id` nélkül), teljes visszavonás: `create_storno_invoice_draft` → előnézet → kiállítás (`finalize_invoice`) csak kifejezett jóváhagyás után |

Az argumentum értéke idézett adatként, egy sorban, legfeljebb 500 karakterig
kerül a szövegbe. Hiányzó kötelező vagy hibás alakú argumentumra a válasz
JSON-RPC `-32602` hiba. A prompt-hívás is a kérés-naplóba kerül (`operation =
prompts/get`), kulcs nélkül `401`.

### 4.12 Skill (`mtx-invoicing`)

A szerver egy **skillt** is ad az MCP Skills-kiterjesztés szerint
(`io.modelcontextprotocol/skills`, SEP-2640): `skill://mtx-invoicing/../skills/mtx-invoicing/SKILL.md`. A
skill a számlázás munkamenetét és szabályait írja le (angol törzs, magyar
összefoglalóval) — ugyanazt, amit a szerver-instrukció és az `issue_invoice`
prompt, részletesebben, hibakódonkénti teendőkkel. Szkriptet vagy futtatható
tartalmat nem tartalmaz.

- A kiterjesztést ismerő kliens (pl. a Claude Code) telepítés nélkül betölti; a
  Claude Code a `/` menüben `<szervernév>:mtx-invoicing` néven mutatja.
- A kiterjesztést nem ismerő kliens a `resources/list`-ben közönséges
  `text/markdown` erőforrásként látja, és `resources/read`-del olvashatja.
- A `skills/list` a fájlt SHA-256-tal (`digest`) és mérettel (`size`) sorolja fel,
  a `skills/get` ismeretlen URI-ra `-32602`-t ad.
- Kliensoldali kapcsoló nincs; a szolgáltatás oldalán a skill kapcsoló mögött van
  (bevezetéskor alapból ki). Kikapcsolva a kiterjesztés nem hirdetődik.
- A skill szövege a nyilvános doksi-repóban is megtalálható.

---

## 5. Üzemmódok: teszt és éles

Az MCP az API üzemmód-szabályait követi (REST dokumentáció 4. fejezet); az
eredményben a `test_mode` és az `environment` mindig megmondja, hova megy a
bizonylat.

- **TESZT-kulcs** (`mtx_test_…`) mindig TESZT üzemmódot ad, éles módú cégen is.
  A bizonylat sorszáma külön sorszámkörből, **megkülönböztető előtaggal** készül
  (`TESZT-`; a fejlesztői kiszolgálón `DEV-`), a számlakép „TESZT” vízjeles, és a
  NAV-adatszolgáltatás kizárólag a NAV **teszt** rendszerébe megy. Az előtagot a
  `get_context` `numbering.test_number_prefix` mezője adja.
- **Éles kulcs** a cég aktuális üzemmódját követi; teszt módú cégnél az éles
  kulcs is TESZT bizonylatot állít ki.
- **Keresztbeküldés kizárt.** A TESZT-kulcs az éles bizonylatot nem látja
  (`not-found`), és az éles bizonylat sosem kerül a teszt NAV-ba, ill. fordítva.
- **TESZT bizonylat nem megy e-mailben** (4.9).
- Az MCP-szerver éles használata előtt javasolt a teljes folyamatot TESZT-kulccsal
  végigpróbálni: a tesztbizonylatoknak nincs jogi következményük.

### 5.1 Kliens-tesztmód („csak piszkozat”) kulcs

A kulcson (kapcsolaton) bekapcsolható a **kliens-tesztmód**: éles üzem mellett
is biztonságosan tesztelhető az integráció. Hatása az MCP-n:

- a `create_invoice_draft` és a `create_partner` működik, a `get_context`
  `api_key.draft_only` értéke `true`;
- a `finalize_invoice` `confirm: true` mellett és a `send_invoice_email`
  **`draft-only` hibát** ad; számla, sorszám, NAV-küldés, levél nincs;
- a kapcsoló **csak éles effektív módban hatásos**; TESZT üzemmódban a bizonylat
  amúgy is TESZT-számla, ott nincs további hatása.

A teszt végén a kapcsolót kikapcsolva ugyanaz a kulcs, csere nélkül, élesben számláz.

---

## 6. Idempotencia: `external_reference`

A `create_invoice_draft` **kötelezően** kér `external_reference` értéket (legfeljebb
100 karakter) — az ügynök saját rendszerének egyedi azonosítóját az adott
számlához (pl. rendelésszám).

- **Azonos érték ismételt hívásra a meglévő bizonylatot** adja vissza
  (`duplicate: true`), új nem keletkezik. Időkorlát/hálózati hiba után tehát
  biztonságosan újrapróbálható ugyanazzal az értékkel — **ugyanazzal a
  tartalommal**. Ha az ismételt hívás tartalma eltér (a formázás, például
  `"10000"` és `"10000.00"`, nem eltérés), a cégenként bekapcsolható szigorú
  ismétlésvédelem mellett `idempotency-conflict` hiba jön a meglévő bizonylat
  azonosítójával (`existing_invoice_id`); kikapcsolt módban (ez az alapállapot)
  a válasz `duplicate: true`, az eltérést csak a kérés-napló rögzíti. A
  szabályt a REST dokumentáció 4.2 fejezete részletezi.
- Az érték a kérés-naplóban is megjelenik (*Hivatkozás* oszlop), így az MCP-ből
  indult bizonylat visszakereshető.
- A `finalize_invoice` természetesen idempotens (4.6); a `send_invoice_email` és a
  `create_partner` **nem** az: azok ismétlése második levelet, illetve ütközést
  eredményez — az előnézet (`customer_emailed_at`), illetve a keresés a védelem.

---

## 7. Korlátok (rate limit)

| Korlát | Érték | Hatókör |
|---|---|---|
| Általános kéréskorlát | alapértelmezés **60 kérés / perc** (kapcsolatonként felülírható) | az `/mcp` minden JSON-RPC kérése (a `tools/list`, `initialize` is); túllépésnél HTTP `429` + `Retry-After` |
| Kiállítás (0.13.0) | alapértelmezés **10 / óra és 50 / 24 óra** sikeres kiállítás | kapcsolatonként és üzemmódonként (a TESZT-forgalom az éles korlátba nem számít); gördülő ablak; **csak a sikeres kiállítás** számít, az előnézet és a megállított kísérlet nem. A cég adminja kapcsolatonként módosíthatja |
| E-mail-küldés | **30 / óra** (`MCP_EMAIL_PER_HOUR`) | kapcsolatonként; **csak a sorba állított küldés** számít, az előnézet nem |

A korlátok kulcsa a kapcsolat gyökér-azonossága, így a kulcs rotálása nem
nullázza őket. Az e-mail korlátjának túllépésekor a tool `rate-limited` hibát ad a
`retry_after_seconds` mezővel.

### 7.1 Gépi kiállítás védelmei (0.13.0, csak MCP)

A `finalize_invoice` kiállítását a sorszám kiosztása ELŐTT négy védelem
vizsgálja. Megállításnál a piszkozat változatlan marad, sorszám nem fogy, a
NAV-hoz semmi nem megy, és a cég adminja e-mailt kap (óránként legfeljebb egyet).
**A REST API-ra ezek a védelmek nem vonatkoznak** — AI-ügynöknek MCP-kulcsot
adjon.

| Védelem | Alapérték | Hibakód |
|---|---|---|
| Kiállítási korlát | 10 / óra, 50 / 24 óra | `issuance-limit-exceeded` (`window`, `max`, `used`, `retry_after_seconds`) |
| Bruttó-sáv | 0 – 1 000 000 Ft (HUF-egyenérték; devizánál a teljesítés napjára vonatkozó árfolyammal); a sztornó és a helyesbítő mentes | `invoice-amount-out-of-range` (`gross_huf`, `min_huf`, `max_huf`) |
| Automatikus felfüggesztés | 3 egymást követő korlát- vagy sáv-túllépés 10 percen belül (sikeres kiállítás nulláz) | utána `key-suspended` |
| Vészfék | 100 / óra, 300 / 24 óra (platform-küszöb, kapcsolatonként csak csökkenthető) | `emergency-brake`, a kapcsolat felfüggesztődik |

Felfüggesztett kapcsolaton az író tool (`create_partner`, `create_invoice_draft`,
`finalize_invoice`, `send_invoice_email`) HTTP `403 key-suspended` választ kap a
JSON-RPC előtt; az olvasó toolok működnek. A felfüggesztést a cég adminja oldja
fel az API-kapcsolatok oldal MCP fülén. A korlátokba és a vészfékbe a kapcsolat
**minden** sikeres kiállítása beleszámít. A kliens ezeknél a kódoknál **ne
próbálja újra** a kérést (a `issuance-limit-exceeded`-nél legkorábban
`retry_after_seconds` múlva).

**Kulcsfajta (0.14.0).** Az MCP-szerver csak az API-kapcsolatok oldal **MCP fülén**
létrehozott kulccsal használható; REST-kulccsal a `/mcp` HTTP `403 key-kind-mismatch`
választ ad. Fordítva is: MCP-kulccsal a REST API hívása `403 key-kind-mismatch`. Így egy
AI-ügynök REST-kulccsal nem kerülheti meg a védelmeket.

**További védelmek (0.14.0; az adminisztrátori jóváhagyás új alapbeállítása: 0.41.0).**
A cég adminisztrátora kapcsolatonként állíthatja be ezeket a védelmeket. A
partner-engedélylista és a forrás-ellenőrzés alapértelmezés szerint ki van kapcsolva;
a számla kiállításához és e-mailes küldéséhez szükséges adminisztrátori jóváhagyás
éles kapcsolaton alapértelmezés szerint be van kapcsolva, tesztkapcsolaton ki van kapcsolva:

| Védelem | Működés | Hibakód |
|---|---|---|
| Partner-engedélylista | a kapcsolat csak a listán szereplő partnereknek állíthat ki; üres lista = nincs korlátozás. Az inline vevő a piszkozatnál partnerré oldódik fel, így az új (listán nem szereplő) partner tiltott | `partner-not-allowed` |
| Kiállítás előtti jóváhagyás | éles kapcsolaton alapértelmezés (0.41.0): a számla kiállításához és e-mailes küldéséhez a cég adminisztrátorának jóváhagyása szükséges (4.6, 4.9); a megerősítés `pending_approval` választ ad, nem hibát | — |
| Forrás-ellenőrzés | a kérés `params._meta["io.modelcontextprotocol/clientInfo"].name` értéke (kis-nagybetűtől függetlenül) az engedélyezett kliensnevek között; a név nélküli (régi protokollú) kérés tiltott. Bekapcsolt ellenőrzésnél a listán kívüli IP-ről érkező `/mcp` kérésről a cég adminja e-mailt kap (óránként legfeljebb egyet) | `source-not-allowed` |

A kliensnév a kliens **önbevallása**: a forrás-ellenőrzés baleset-védelem (rossz
ügynök, rossz gép), nem hitelesítés. Egyik sem breach, felfüggesztést nem vált ki. A
`finalize_invoice` előnézete a `warnings` tömbben (`code` mezővel) előre jelzi, ha a
megerősítés ezek miatt elutasításra kerülne.

Óránkénti **árnyék-figyelés** is fut: ha egy kapcsolat forgalma a saját 90 napos
csúcsának ötszörösét (és a padlót: 10 / óra, 30 / nap, 2 000 000 Ft) meghaladja, a
cég adminja és a szolgáltató figyelmeztetést kap — ez nem állít meg semmit.

Sikertelen hitelesítésre a REST-tel azonos védelem él (10 hibás kísérlet / 10 perc
egy IP-ről → 30 perc IP-blokk, riasztás a cég adminjainak).

---

## 8. Hibakezelés

### 8.1 Tool-hibák

A tool-hiba `isError: true` tool-eredmény. A szöveges tartalom első sora
`[kód] angol üzenet`, a második a magyar üzenet, majd mezőnként a hibasorok. A
`structuredContent`:

```json
{
  "code": "validation-failed",
  "message_en": "The input is invalid. See the errors member for the fields to fix, then retry.",
  "message_hu": "A bemenet érvénytelen. A javítandó mezőket az errors tag sorolja fel, javítás után próbálja újra.",
  "errors": {
    "currency": [
      "The currency field must be 3 characters.",
      "A pénznem mező pontosan 3 karakter legyen."
    ]
  },
  "test_mode": true,
  "environment": "test",
  "mcp_version": "2.1.0"
}
```

- `code` — kebab-case gépi kód;
- `message_en`, `message_hu` — ugyanaz az üzenet két nyelven;
- `errors` — mezőnként egy lista, benne **előbb az angol, utána a magyar sor**
  (azonos szöveg csak egyszer); üres esetben `{}`;
- a hibatípustól függő kiegészítő mező: `required_ability` (`forbidden-scope`),
  `retry_after_seconds` (`rate-limited`), `detail`.

A validáció egy körben az **összes** hibás mezőt jelzi.

### 8.2 Hibakódok

| Kód | Mikor |
|---|---|
| `validation-failed` | érvénytelen bemenet (mezőnként az `errors`), hibás kurzor, az Áfa tv. 169. § szerinti tartalmi hiba, lezárt év, hiányzó árfolyam |
| `forbidden-scope` | a kulcsnak nincs meg a tool scope-ja (`required_ability`) |
| `not-found` | nem létező, vagy másik cég / kapcsolat / üzemmód bizonylata; díjbekérő |
| `not-finalized` | a művelet véglegesített bizonylatot igényel (`send_invoice_email`) |
| `no-recipient` | a partnernek nincs rögzített e-mail-címe |
| `pdf-not-available` | a tárolt számlakép nem érhető el |
| `test-mode-email` | TESZT bizonylat e-mailben nem küldhető |
| `draft-only` | a kulcs kliens-tesztmódú: számla nem állítható ki, levél nem küldhető |
| `draft-only-artifact` | kliens-tesztmódban készült piszkozat nem véglegesíthető |
| `invalid-tax-number` | a belföldi céges vevő adószáma a NAV szerint érvénytelen |
| `expected-total-mismatch` | a megadott `expected_gross_total` eltér a számolt bruttótól; a `computed` mező a számolt összegeket adja, piszkozat nem jön létre |
| `seller-identifiers-invalid` | a **kiállító cég** azonosítói hibásak — a javítás a számlázó alkalmazásban történik |
| `conflict` | a művelet ütközik a bizonylat állapotával |
| `confirmation-required` | `finalize_invoice` `confirm: true` mellett hiányzik a `preview_hash` (vagy hibás alakú) |
| `preview-stale` | a piszkozat az előnézet óta megváltozott; számla nem jött létre — a hiba a friss `preview`-t és `preview_hash`-t adja |
| `idempotency-conflict` | az `external_reference` már egy eltérő tartalmú bizonylathoz tartozik (szigorú ismétlésvédelem); `existing_invoice_id` a meglévő |
| `modification-rule` | módosítási szabály sérül (az `errors.rules` a szabálykódokat adja) |
| `external-chain` | Külső számla láncából nem készíthető okirat (4.6/C), például mert a NAV nem érhető el, az alapszámlát még nem töltötték le, a környezet nem éles, vagy a tétel nem vehető át. A `message_hu` és `message_en` lokalizált hibaüzeneteket tartalmaz; átmeneti NAV-hiba esetén próbálja újra később. |
| `rate-limited` | az e-mail-küldés óránkénti korlátja betelt (`retry_after_seconds`) |
| `issuance-limit-exceeded` | a kapcsolat kiállítási korlátja betelt (7.1); `retry_after_seconds` |
| `invoice-amount-out-of-range` | a bruttó összeg kívül esik a kapcsolat sávján (7.1) |
| `emergency-brake` | vészfék: a kapcsolat leállt és felfüggesztődött (7.1) — ne próbálja újra |
| `partner-not-allowed` | a számla partnere nincs a kapcsolat engedélyezett partnerei között (7.1) |
| `source-not-allowed` | a kliens neve nincs a kapcsolat engedélyezett kliensei között (7.1) |
| `approval-rejected` | a cég adminja ezt a (változatlan) piszkozatot vagy ugyanerre a címre szóló számlalevelet elutasította (4.6, 4.9) — ne próbálja újra változatlanul |
| `aszf-acceptance-required` | HTTP 403 a JSON-RPC előtt: éles módban az ÁSZF-módosítás türelmi ideje lejárt, a cég admin még nem fogadta el — CSAK az író tool (`create_partner`, `create_invoice_draft`, `finalize_invoice`, `send_invoice_email`) tiltott, az olvasó toolok működnek; ne próbálja újra, a cég adminja az API-kapcsolatok oldalon fogadja el. A türelmi idő alatt a tool-eredmény `structuredContent.warnings` tömbje `aszf-acceptance-pending` elemet tartalmaz (határidővel) |

### 8.3 HTTP-szintű hibák (a tool meghívása előtt)

| HTTP | `code` | Jelentés |
|---|---|---|
| 401 | `invalid-api-key` | hibás, visszavont vagy lejárt kulcs — **visszavont kulcs azonnal 401-et ad** |
| 401 | `invalid-token` | OAuth-token: a kapcsolat visszavont, lejárt, vagy a felhasználója / cége inaktív; illetve OAuth-token az `X-API-Key` fejlécben (csak `Authorization: Bearer` fogadott) |
| 403 | `mcp-disabled` | az MCP-szerver ennél a cégnél ki van kapcsolva (a cégadmin bekapcsolhatja) |
| 403 | `api-not-available-for-legal-form` | nem engedélyezett cégforma (társasház) |
| 403 | `ip-not-allowed` | nem a bejelentett kimenő IP-ről érkezett a hívás |
| 403 | `key-suspended` | a kapcsolat fel van függesztve (7.1) — csak író toolnál; az olvasás működik |
| 403 | `key-kind-mismatch` | REST-kulccsal hívta az MCP-szervert — MCP-kulcs kell (7.1) |
| 429 | `rate-limited` | az általános kéréskorlát; `Retry-After` fejléc |

Ezek `application/problem+json` válaszok, a `request_id` hibabejelentésnél
megadandó. A `401` válasz `WWW-Authenticate` fejléce 0.15.0 óta
`Bearer realm="mcp", resource_metadata="https://<domain>/.well-known/oauth-protected-resource/mcp"`
— az OAuth-képes kliens innen találja meg a bejelentkezés útját; a kulccsal
dolgozó kliensnek nincs teendője. A `401` részleteit (hibás kulcs vs. inaktív technikai fiók) a REST
dokumentáció 3. fejezete írja le.

---

## 9. A négylépéses minta-folyamat

Az MCP-szerver `instructions` szövege is ezt a menetet írja elő a kliensnek:

1. **`get_context`** — a cég, a sorszám-előtagok, az áfakódok, a pénznemek és a
   `test_mode`. Ha `company.seller_ready` értéke `false`, a kiállítás elbukna: a
   `seller_issues` alapján a számlázó alkalmazásban kell javítani.
2. **`search_partners`**, találat nélkül **`create_partner`** — a vevő
   `partner_id`-ja.
3. **`create_invoice_draft`** — piszkozat `external_reference`-szel. Az eredmény
   összegeit és `warnings` listáját az ügynök mutassa meg a felhasználónak.
4. **`finalize_invoice`** — előbb `confirm` nélkül (előnézet), majd **a
   felhasználó jóváhagyása után** `confirm: true` értékkel és az előnézet
   `preview_hash`-ével (`preview-stale` hibánál a friss előnézetet kell újra
   jóváhagyatni). Ezután opcionálisan
   **`send_invoice_email`** (ugyanígy: előnézet, majd jóváhagyás).
   **Tesztmódban a 4. lépés csak előnézet**, e-mail nem küldhető.

Példa (rövidítve; a hívások JSON-RPC `tools/call` kérések):

```jsonc
// 1. get_context -> { "test_mode": true, "numbering": { "test_number_prefix": "TESZT-" }, "vat_rates": [ { "code": "27", ... } ], ... }

// 3. create_invoice_draft
{ "external_reference": "RENDELES-10234",
  "partner_id": 412,
  "fulfillment_date": "2026-10-19",
  "payment_due_date": "2026-10-27",
  "payment_method": "TRANSFER",
  "currency": "HUF",
  "language": "hu",
  "lines": [ { "description": "Havi karbantartási díj", "quantity": "1", "unit": "db",
               "net_unit_price": "100000.00", "vat_rate_code": "27" } ] }
// -> { "invoice_id": 9071, "invoice_number": null, "status": "draft", "duplicate": false,
//      "totals": { "net": "100000.00", "vat": "27000.00", "gross": "127000.00", ... }, "warnings": [] }

// 4a. finalize_invoice (előnézet)
{ "invoice_id": 9071 }
// -> { "preview": true, "confirmation_required": true, "preview_hash": "3f9c…e21a", ... }

// 4b. finalize_invoice (jóváhagyás után, az előnézet hash-ével)
{ "invoice_id": 9071, "confirm": true, "preview_hash": "3f9c…e21a" }
// -> { "status": "finalized", "invoice_number": "TESZT-...", "nav_status": "QUEUED",
//      "pdf_resource_uri": "mtx://invoice/9071/pdf", "already_finalized": false, ... }
```

A kliens-beállítási példák és egy működő Agent SDK-minta a `examples/mcp/`
mappában találhatók (10. fejezet).

---

## 10. Kliens bekötése

Az `examples/mcp/` mappa négy kész mintát és egy README-t tartalmaz; **kulcs
egyik fájlban sincs**: a Claude Code, a Codex és az Agent SDK mintája az
`MTX_API_KEY` környezeti változóból olvas, a Marveené a Marveen Vaultjából.

| Kliens | Minta |
|---|---|
| Claude Code | `claude-code.mcp.json` (projekt-szintű `.mcp.json`; a kulcsot a `${MTX_API_KEY}` környezeti változó adja) |
| Codex | `codex.config.toml` (`bearer_token_env_var = "MTX_API_KEY"`; a visszafordíthatatlan toolok jóváhagyást kérnek) |
| Marveen | `marveen.mcp.json` (a projekt `.mcp.json`-jába; `headers` NINCS — a kulcsot a Marveen Vaultja adja, lásd lent) |
| Claude Agent SDK | `agent-sdk-example.mjs` |

A legegyszerűbb út: az **API-kapcsolatok oldal MCP fülén** a *MCP-kulcs létrehozása*
gombbal előválogatott jogosultságú kulcs készül (TESZT alapból, domain- és IP-korlát
nélkül), és a kulcs egyszer, a Claude Code és a Codex mintájába kitöltve jelenik meg.

### Claude (claude.ai, asztali és mobil alkalmazás) — bejelentkezéssel (OAuth 2.0)

Ez az elsődleges út: a Claude OAuth 2.0-val (Authorization Code + PKCE S256)
kapcsolódik, kulcsot nem kell másolni.

1. A Claude-ban adja hozzá az MTX Számla connectort (a Connectors Directory-ból,
   vagy egyéni connectorként: *Beállítások → Connectors → Add custom connector*,
   URL `https://mtxszamla.hu/mcp`, Authentication: **Sign in**), és válassza a
   *Connect*-et.
2. A böngészőben megnyílik az MTX Számla; bejelentkezés után (2FA-val is) a
   **hozzájárulási oldal** jön: a kérő kliens neve és a visszatérési host
   (`claude.ai`) kiemelve, alatta a **cégválasztó** (csak azok a cégek, ahol a
   felhasználó cég-admin, a cégforma API-képes és az MCP be van kapcsolva), az
   **üzemmód** (teszt alapból; éles csak éles módú cégnél, szükség esetén az ÁSZF
   6/A elfogadásával együtt), a **jogkörök** (az öt alap-scope kötelező, a
   `invoice:send-email` külön jelölőnégyzet, alapból ki; „Éles módban csak
   piszkozat”), és a kapcsolat gépi védelmei.
3. A jóváhagyás után a Claude 1 órás access tokent és 30 napos, használatkor
   megújuló refresh tokent kap. A kiadott token scope-jai a jóváhagyott halmaz; a
   jóváhagyás a kliens kéréséhez képest nem bővíthet (ha egy alap-scope nincs a
   kérésben, a kapcsolat nem hagyható jóvá).
4. A kapcsolat az API-kapcsolatok oldal MCP fülén **OAuth** jelvénnyel és a kliens nevével
   látszik, és ott visszavonható: a visszavonás után az access token `401`, a
   refresh `invalid_grant`, a Claude-nak újra kell csatlakoznia. Rotáció és
   módváltás nincs (más módhoz vagy jogkörhöz új hozzájárulás kell).

A felfedezés automatikus: a kulcs nélküli kérésre adott `401` fejléce a
`/.well-known/oauth-protected-resource/mcp` metaadatra mutat, az pedig a
`/.well-known/oauth-authorization-server`-re. Minden kapcsolódás végigmegy a
hozzájárulási oldalon (a cég-kötés így mindig explicit); `prompt=none` kérésre a
válasz `consent_required`. A felhasználói lépések: felhasználói dokumentáció
16.9/C.

### Claude — egyéni connector API-kulccsal (alternatíva)

Ha a bejelentkezéses út nem használható, a *Beállítások → Connectors → Add custom
connector* űrlapon kulccsal is beköthető:

1. **URL:** `https://mtxszamla.hu/mcp`.
2. **Authentication:** **No sign-in**. A felület „Detected: Sign in now” jelzést mutathat
   — ez azért van, mert kulcs nélkül a szerver 401-et ad, és OAuth-ot hirdet; kulcsos
   bekötésnél figyelmen kívül hagyható, a kulcsot a következő pont adja.
3. **Request headers:** név `X-API-Key`, érték a teljes kulcs (`mtx_test_…`), **`Bearer`
   nélkül**. (Az `Authorization: Bearer …` fejlécet a claude.ai az OAuth-nak tartja
   fenn — kulcsnál az `X-API-Key` a biztos út, 0.10.1-től.)
4. Mentés után kapcsolja be a connectort a beszélgetésben, és kérje: „Hívd meg a
   `get_context`-et.” A válasz `test_mode` értéke TESZT-kulcsnál `true`.

Az első próbához TESZT-kulcs kell (az MCP fül *MCP-kulcs létrehozása* gombja ilyet ad);
éles kulccsal a véglegesítés valódi NAV-adatszolgáltatást indít. A fejlesztői
kiszolgáló nem nyilvános, ezért a próba az éles végponton, TESZT-kulccsal megy. Sikertelen hitelesítésnél a szerver
naplója a beérkezett fejléc **alakját** rögzíti (van-e `Authorization`/`X-API-Key`, a kulcs
előtagja) — a kulcs értékét soha.

### ChatGPT (egyéni MCP-kapcsolat, egyedi OAuth-klienssel)

A szerver a ChatGPT egyéni MCP-kapcsolatának hitelesítési elvárásait teljesíti
(erőforráshoz kötött token, `iss` a válaszban, S256, teljes tool-jelölés és
kimeneti séma). A ChatGPT egyedi, kérésre felvett OAuth-klienssel kapcsolódik; a
valódi ChatGPT-fiókkal végzett olvasó és partnerfelvételi hívások élesen sikeresek
(2026. november). A teljes kiállítási út (piszkozat → előnézet → kiállítás) átvétele
és a ChatGPT-alkalmazáskönyvtárba való beküldés még folyamatban van. A bekötés menete:

1. A ChatGPT kapcsolat-felületén egyéni MCP-szerver, URL `https://mtxszamla.hu/mcp`,
   hitelesítés: **OAuth**. A felület megadja a visszahívási címet (callback).
2. Az üzemeltető kérésre ehhez a pontos címhez külön OAuth-klienst vesz fel; a
   kapott kliensazonosítót és titkot csak a ChatGPT beállító felületére írja be.
3. A kapcsolódás a Claude-éval azonos hozzájárulási oldalon megy végig (cég,
   mód, jogkörök); a többi lépés a fenti Claude-szakasz 3–4. pontja szerint.

**Üzemmód:** éles kapcsolat csak éles módú cégnél hozható létre, és a hozzájárulási
oldalon az **éles** módot kell választani (alapból teszt, és cégváltáskor visszaáll
tesztre). Teszt-kapcsolattal készült piszkozatból nem lesz éles számla, és a
teszt-kapcsolat az éles számlákat nem látja. ChatGPT-hez a biztonságosabb beállítás
az „Éles módban csak piszkozat”: az ügynök éles piszkozatot készít, a kiállítás a
felületen történik.

Az átvételi menetet (olvasás, piszkozat + előnézet, megszakítás, jóváhagyás,
negatív esetek) teszt üzemű céggel kell végezni.

### Claude Code

A Claude Code a saját kliens-azonosítóját (Client ID Metadata Document) használja,
amelyet a szerver nem támogat — Claude Code-hoz **API-kulcs** kell (a fenti
`claude-code.mcp.json` minta szerint, `X-API-Key` vagy `Authorization: Bearer`
fejléccel).

### Marveen

A [Marveen](https://marveen.io) Claude Code-ra épülő, saját gépre telepíthető
ügynök-keretrendszer (Telegram, Slack vagy Discord csatornával). A titkokat
titkosított Vaultban tartja, a `.mcp.json`-ben nyers kulcs nem áll. Távoli (HTTP)
MCP-szervernél a Vault **fejléc-kötéssel** adja a kulcsot: a Marveen a szerver
bejegyzésébe egy `headersHelper` sort ír, amely kapcsolódáskor a Vaultból tölti be
az `Authorization` fejlécet (forrás: github.com/Szotasz/marveen,
`src/web/vault-bindings.ts`, `scripts/vault-headers-helper.mjs`, 2026-10-20).

1. Vegye fel a szervert a projekt `.mcp.json`-jába (`examples/mcp/marveen.mcp.json`):
   `"mtxszamla": { "type": "http", "url": "https://mtxszamla.hu/mcp" }` — `headers` nélkül.
2. A Marveen Vault-oldalán mentse a kulcsot `MTXSZAMLA_API_KEY` azonosítóval.
3. Kösse a titkot az `mtxszamla` szerverhez fejléc-kötésként: fejléc `Authorization`,
   séma `Bearer`. A Marveen ezután maga írja be a `headersHelper` sort, például:
   `"headersHelper": "<marveen>/scripts/vault-headers-helper.sh 'Authorization=Bearer:::MTXSZAMLA_API_KEY'"`.

> A `"Authorization": "Bearer vault:MTXSZAMLA_API_KEY"` alak **nem** működik: a
> Marveen a `vault:` hivatkozást csak `env` értékben (helyi szervernél) oldja fel,
> fejlécben nem — a szerver a szó szerinti szöveget kapná, és 401-et adna.

Skill-minta a Marveen-ügynökökhöz: `docs/api/marveen-skill/mtxszamla-szamlazas/../skills/mtx-invoicing/SKILL.md`
(a folyamat, az üzemmód ellenőrzése és a jóváhagyási szabály).

---

## 11. Naplózás és követhetőség

- **Kérés-napló.** Minden `/mcp` kérés bekerül az *API-kapcsolatok → Kérés-napló*
  fülre, a REST hívásokkal azonos módon. A naplólistán a **Forrás** oszlop (`API`
  vagy `MCP`) és a **Tool** oszlop mutatja a hívást: `tools/call` esetén a hívott
  tool nevét (pl. `finalize_invoice`), más JSON-RPC metódusnál a metódus nevét
  (`tools/list`, `resources/read`, `initialize`). A lista **Forrás** szerint
  szűrhető. A **Tool** oszlop üres marad, ha a név nem a megszokott alakú
  (betű, számjegy, `_`, `.`, `:`, `/`, `-`, legfeljebb 100 karakter), a törzs hibás
  vagy nem JSON, több kérés érkezik egyetlen törzsben (batch), vagy a `tools/call`
  név nélkül érkezik. A hitelesítetlen `/mcp` hívás is **MCP** forrású sort kap.
  A naplóba a törzsből **semmi más** nem kerül: sem argumentum, sem személyes
  adat, sem titok; a kulcsból csak az előtag.
- **Kliensnév.** MCP-hívásnál a sor a kliens önbevallott nevét is rögzíti
  (`params._meta["io.modelcontextprotocol/clientInfo"].name`, ha a kliens küldi):
  csak betű, számjegy, szóköz, `.`, `_`, `-`, legfeljebb 64 karakter; e-mail- vagy
  URL-szerű érték nem tárolódik. REST-hívásnál üres.
- **Eredmény és hibakód.** A tool-hiba HTTP `200` mellett, a tool-eredmény
  `isError: true` mezőjével jön — a napló ezért az **Eredmény** oszlopban
  `tool-hiba`-ként rögzíti, a `structuredContent.code` hibakóddal. A JSON-RPC
  protokollhiba (pl. ismeretlen metódus) *kérés-hiba*. Minden sor rögzíti a
  kérésazonosítót (`X-Request-Id`), a tényleges üzemmódot (TESZT/ÉLES), és azt,
  ha a kulcsot a kérés futása alatt visszavonták. Hibabejelentéskor az
  `X-Request-Id` értékét adja meg: a napló erre kereshető.
- **Hivatkozás.** Bizonylatot létrehozó vagy kiállító hívásnál a napló
  *Hivatkozás* oszlopa az `external_reference`.
- **Előnézet-azonosító.** A `finalize_invoice` előnézetének és megerősítésének
  naplósora egyaránt rögzíti a `preview_hash`-t, így a kérés, az előnézet és a
  kiállított bizonylat összekapcsolható. Ha az ismételt létrehozás tartalma
  eltér, de a szigorú ismétlésvédelem ki van kapcsolva, a sor hibakódja
  `idempotency-conflict-shadow` (az eredmény sikeres; tartalom nem kerül a naplóba).
- **Verzió-fejléc.** Minden `/mcp` válasz — a hibaválaszok (401/403/429) is —
  tartalmazza az `X-Mtx-Mcp-Version: 2.1.0` fejlécet, a törzs értelmezése nélkül
  is. Két kivétel van, ezeken nincs fejléc és naplósor sem: a protokoll-fejléc
  eltérése miatti `400` válasz (még a hitelesítés előtt), valamint a `GET` és
  `DELETE` kérésre adott `405` (az MCP-szerver csak `POST`-ot fogad).
- **Tevékenységnapló.** A partner-felvétel (`mcp.partner_created`), a számla
  kiállítása és a kulcs-kezelés a megszokott audit-naplóba kerül. Az
  MCP-kapcsoló átállítása (cégadmin vagy szuperadmin) szintén naplózott.
- **Bizonylat-megőrzés.** Az MCP-n kiállított számla ugyanúgy 8 évig megőrzött,
  és ugyanúgy az eredeti PDF-et adja vissza.

---

## 12. Biztonság

**A fékek egy helyen.** Minden védelmi réteget a szerver érvényesít. Az ügynök nem látja és nem
módosíthatja a beállításokat. A részleteket a hivatkozott szakaszok ismertetik.

| Réteg | Működés | Alapérték | Válasz elutasításkor |
|---|---|---|---|
| Hitelesítés és kulcsfajta | csak MCP-kulcs vagy OAuth-token az `/mcp`-n; REST-kulcs itt, MCP-kulcs a REST-en nem használható | mindig | `401`, `403 key-kind-mismatch` |
| Scope és cég-izoláció | a kapcsolat egy cég adatait látja, a megadott scope-okkal | mindig | `forbidden-scope`, `not-found` |
| Üzemmód-szétválasztás | tesztkapcsolat csak tesztbizonylatot lát és állít ki; nincs keresztbeküldés a NAV felé | mindig | `not-found` |
| Piszkozat először | a többi tool adatot olvas, partnert vagy piszkozatot hoz létre; visszafordíthatatlan csak a `finalize_invoice` és a `send_invoice_email` | mindig | — |
| Előnézet + `confirm` + `preview_hash` | mindkét művelet előnézettel indul; kiállítás csak a megerősített előnézetnek megfelelő tartalommal | mindig | `preview-stale` |
| Adminisztrátori jóváhagyás (4.6, 4.9) | a számla kiállítása és e-mailes küldése a cég adminisztrátorának jóváhagyására vár (jelszavas vagy hardverkulcsos megerősítés); a kérés 24 óráig érvényes; kiállításnál a piszkozat, küldésnél a számla vagy a címzett változásakor érvényét veszti | éles: BE, teszt: KI | `pending_approval: true` |
| Gépi kiállítás védelmei (7.1) | kiállítási korlát, bruttó-sáv, automatikus felfüggesztés, vészfék — a sorszám kiosztása ELŐTT | 10/óra, 50/24 óra; 0–1 000 000 Ft; 3 túllépés / 10 perc; 100/óra, 300/24 óra | `issuance-limit-exceeded`, `invoice-amount-out-of-range`, `key-suspended`, `emergency-brake` |
| Partner-engedélylista, forrás-ellenőrzés (7.1) | kiállítás csak az engedélyezett partnereknek; a forrás-ellenőrzés a kliens önbevallott nevét ellenőrzi, nem hitelesítés | KI | `partner-not-allowed`, `source-not-allowed` |
| Levélküldés (4.9) | a címzett csak a partner rögzített e-mail-címe lehet; tesztbizonylat nem küldhető; óránkénti korlát | 30/óra kapcsolatonként | `rate-limited` |
| IP-korlát, Origin-ellenőrzés, hibás hitelesítés | hálózati szűkítés; 10 hibás kísérlet / 10 perc → 30 perc IP-blokk | IP-lista: üres; Origin: `report` | `403`, `429` |
| Értesítés és napló | levél az adminoknak: jóváhagyás nélküli éles kiállítás vagy levél, megállítás, jóváhagyás kikapcsolása, szokatlan forgalom; minden hívás a Kérés-naplóban | BE | — |
| Felfüggesztés, visszavonás | az admin azonnal leállíthatja a kapcsolatot; felfüggesztve csak olvasás | — | `403 key-suspended`, `401` |

A kliensben (Claude, ChatGPT, ügynök) adott eszköz-engedély és a modell `confirm: true`-ja
**nem** biztonsági kapu. Ezért van szükség a szerveroldali adminisztrátori jóváhagyásra.

1. **A kulcs = a cég.** Aki a kulcsot birtokolja, a scope-jai szerint a cég nevében
   számlázik. A kulcs szerveroldali titok: ügynök-konfigurációban környezeti
   változóból olvasandó, repóba, logba, promptba nem kerülhet.
2. **Titok soha nincs a válaszban.** A toolok kimenete sem az API-kulcsot, sem a
   NAV-kulcsokat, sem az SMTP-jelszót nem tartalmazza.
3. **Minimális scope.** Csak azt a jogosultságot adja meg, amit az ügynök használ;
   az `invoice:send-email` külön engedély.
4. **Emberi jóváhagyás a visszafordíthatatlan lépésekhez.** A `confirm` kapu
   protokoll-szinten rögzíti, hogy a kiállítás és a levélküldés előnézet után,
   kifejezett megerősítéssel történjen. A `confirm: true`-t azonban maga a modell
   küldi, ezért ez önmagában nem biztonsági kapu: éles kapcsolaton 0.41.0 óta
   alapértelmezés szerint a szerver is a cég adminjának jóváhagyását várja a
   kiállítás és a levélküldés előtt (4.6, 4.9). Ezen felül az ügynök-kliens
   jóváhagyási beállítását (pl. eszköz-engedélyezés) is érdemes úgy megadni, hogy
   a `finalize_invoice` és a `send_invoice_email` hívása emberi jóváhagyást kérjen.
5. **Címzett nem adható.** Az e-mail kizárólag a partner rögzített címére mehet.
6. **Cég-izoláció.** Idegen cég, kapcsolat vagy üzemmód erőforrása `not-found`.
7. **Üzemmód-szétválasztás.** A TESZT-kulcs csak TESZT bizonylatot lát és állít
   ki; az éles bizonylat a teszt NAV-ba, a teszt bizonylat az éles NAV-ba nem
   kerülhet.
8. **Prompt-injekció.** A partnertörzs szabad szövegei (név, megjegyzés) és a
   külső források tartalma az ügynök számára adat, nem utasítás. A számla
   adatainak végső ellenőrzése a felhasználó feladata a `confirm` előtt.
9. **IP-korlát és visszavonás.** Az IP-engedélylista és az azonnali
   visszavonás/rotáció (REST 3. fejezet) az MCP-kulcsokra is él.
10. **Gépi kiállítás védelmei (csak MCP, 7.1).** A kiállítást a sorszám előtt korlát,
    bruttó-sáv, automatikus felfüggesztés és vészfék vizsgálja; kapcsolatonként
    bekapcsolható a partner-engedélylista és a forrás-ellenőrzés; a kiállításhoz és a
    levélküldéshez éles kapcsolaton alapértelmezés szerint jóváhagyás szükséges (4.6, 4.9). A beállításokat a cég adminja az API-kapcsolatok oldalon kezeli
    (cég-alap az MCP fülön, egyedi érték a kulcs szerkesztésekor); az ügynök ezeket nem
    látja és nem módosíthatja. A REST API-n a védelmek nem futnak — AI-ügynöknek ezért
    MCP-kulcsot adjon.
11. **Origin-ellenőrzés (2.1.0).** Böngészőből érkező kérésnél a szerver az `Origin`
    fejlécet összeveti az engedett listával (`https://claude.ai`, `https://claude.com`,
    2.2.0-tól `https://chatgpt.com`, és a szolgáltatás saját címe; séma, host és port pontos egyezése). Origin nélküli
    kérés (szerveroldali ügynök, Claude Code, SDK) mindig átmegy. A mód a
    `MCP_ORIGIN_MODE` beállítás: `report` (alap) csak mér — a kérés átmegy, a kérés-
    naplóban nem jelölődik gyanúsnak —, `enforce` módban idegen Originre `403` és
    JSON-RPC hiba (`error.code: -32600`, `id` nélkül), a kérés-naplóban
    `origin_mismatch` gyanúokkal. A `GET`/`DELETE /mcp` ugyanígy viselkedik.
12. **OAuth 2.0 (0.15.0).** Csak előre felvett kliens kapcsolódhat (az Anthropic
    által tartott, titkos „confidential” kliens és az üzemeltető teszt-kliensei);
    nyílt kliens-regisztráció (DCR) és Client ID Metadata Document nincs. Minden
    kérésen kötelező a PKCE (`S256`), a redirect URI pontosan egyezik. Az access token
    1 óráig, a refresh token 30 napig él, és minden használatkor cserélődik. Egy token
    csak a jóváhagyott scope-okat hordozza, és sosem kaphat több jogot, mint a
    kapcsolatnak a cégnél beállított jogköre. A refresh minden alkalommal újra
    ellenőrzi a kapcsolatot (visszavonva, lejárt, inaktív felhasználó vagy cég →
    `invalid_grant`); a felfüggesztés és az ÁSZF-állapot írás-tiltás, nem a refresh
    akadálya. Az OAuth-token kizárólag az `/mcp` végponton érvényes, a REST API-n nem:
    a JWT audience-e az `/mcp` erőforrás (RFC 8707), az ilyen audience nélküli token
    `401`-et kap; idegen `resource` kérésre `invalid_target` a válasz. Minden
    engedélyezési válasz (kód, elutasítás, hiba) `iss` paramétert hordoz (RFC 9207).
    Az authorization server és az erőforrás ugyanaz a szolgáltatás, ezért a
    `resource` paraméterrel történő audience-kötés (RFC 8707) nem szükséges. A kliens
    titka csak egyszer jelenik meg, és cserélhető (a régi 24 óráig érvényes).

---

## 13. Korlátok az 1.0 verzióban

Az MCP v1 szándékosan szűk, a számlázás gerincére szorítkozik. **Nincs**:

- díjbekérő-, előlegszámla- és beszámításos végszámla-tool;
- utólagos fizetés- vagy kiegyenlítés-rögzítés tool (a kiállításkor már
  kifizetett számlára a `paid_on_issue` opció használható, 4.5);
- online fizetési link, e-mail-sablon választás;
- partner módosítása és törlése;
- OAuth-bekötés Claude Code-ból: a Claude Code saját kliens-azonosítót (CIMD)
  használ, amelyet a szerver nem támogat — ott API-kulcs kell (10. fejezet);
- társasház számára az MCP nem érhető el.

A tool-séma bővítése visszafelé kompatibilis marad; mező elvétele csak új
főverzióval történik.

---

## 14. Kapcsolódó oldalak és dokumentumok

- **Bemutató oldal:** `/ai-szamlazas-mcp` (angolul: `/en/ai-invoicing-mcp`) —
  nem része a dokumentációnak; ez a fejezet a technikai referencia.
- **REST API:** `../api/api-integracio.md` (OpenAPI: `openapi.yaml`).
- **Felhasználói dokumentáció:** 12. fejezet (Külső API) és 16. fejezet
  (API-kapcsolatok: kulcs, scope, IP-korlát, kérés-napló).
- **Minták:** `examples/mcp/`.
