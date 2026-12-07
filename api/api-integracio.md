<!-- Generált fájl — forrás: mtxszamla.hu 0.41.0. Ne szerkessze kézzel. -->

# mtxszamla — API-integrációs dokumentáció külső alkalmazásoknak

> Ez a dokumentum az MTX Számla külső REST API-jának használatát ismerteti. A
> mezők és válaszok géppel olvasható leírását az OpenAPI-dokumentum
> (`docs/api/openapi.yaml`; a futó rendszerből kulcs nélkül: `GET /api/v1/openapi.yaml`
> vagy `.json`) tartalmazza. Integrációhoz a használt telepítésről letöltött
> dokumentációt vegye alapul — ez a dokumentum és az `openapi.yaml` a cégadminok
> számára a **Rendszer → API-kapcsolatok** oldalról tölthető le; a `/ping` válasz
> `openapi_url` és `docs_url` mezője ide mutat.
>
> **Három, egymástól független verzió:** az **API főverziója** `v1` (az útvonal
> `/api/v1/…` része — a visszafelé kompatibilis bővítések nem növelik); **ennek a
> dokumentumnak a kiadása** 1.8 (2026-09-14, változásjegyzék lentebb); a
> **telepített program verziója** a `/ping` válasz `software_version` mezője és
> az OpenAPI `info.version` értéke — ez release-enként változik, és nem azonos a
> dokumentum kiadásával.
>
> Célközönség: a számlázóhoz csatlakozó külső alkalmazások fejlesztői
> (webáruház, foglalási rendszer, saját ügyviteli szoftver). A korábbi, azonos nevű
> *tervezet* 2026-07-22-én törlésre került; a hozzá képesti eltéréseket a
> 13. fejezet őrzi azoknak, akik még a tervezethez fejlesztettek.

### Változásjegyzék (a dokumentum kiadásai)

- **Más programban kiállított számlák:** új végpontok külső számlák helyesbítésére és sztornózására, valamint külső előlegszámlák beszámítására (`/external-invoices…`, 5.15). A `GET /external-invoices/{id}` a kiválasztott külső számla tételeit is visszaadja. Új végpont az MTX Számlában kiállított számlához tartozó helyesbítő piszkozat létrehozására (`POST /invoices/{id}/corrections`). Az `Invoice` új, `null` értéket is felvehető `external_base` mezővel bővült. Új hibakódok: `external-chain` (422) és `external-chain-changed` (409). A meglévő végpontok és mezők a leírt bővítéseken túl változatlanok.
- **0.33.0 (kiállításkori kiegyenlítés és készpénz, egyéni vállalkozó és adószámos
  magánszemély):** a `paid_on_issue` és az előlegszámla `mark_paid` kapcsolója
  bekapcsolt fizetés-eseménysor mellett is használható; a kiegyenlítés a webes
  felülettel azonos szabálykészleten rögzül (5.1, 5.4, 5.14). A `CASH` fizetési mód
  ezeknél a cégformáknál a kiegyenlítés-végponton, a díjbekérő kiegyenlítésén és az
  előlegszámlán is elfogadott (7.); társas cégnél változatlanul `422`. A korábbi
  `422 errors.mark_paid` (0.30.0) megszűnt.
- **0.23.0 (elektronikus bélyegző, additív):** a számla-válasz új `seal_status` és
  `sealed_at` mezője, a PDF-végpont `X-Seal-Status` fejléce és az új
  `invoice.sealed` webhook (5.6, 5.13, 8.). Bekapcsolt bélyegzésnél a PDF-végpont a
  bélyegzés elkészülte után a bélyegzett példányt adja; addig az eredetit. A
  meglévő integrációk működése nem változik.
- **0.14.0:** az API-kapcsolatok oldal MCP fülén létrehozott **MCP-kulccsal** a REST API
  `403 key-kind-mismatch` választ ad (9.) — REST-integrációhoz REST-kulcs kell. A meglévő
  REST-kulcsok működése nem változik.
- **0.12.0 (ÁSZF 6/A):** előnézethez kötött véglegesítés — a piszkozat részletes
  válasza `preview_hash`-t ad, a `POST /invoices/{id}/finalize` opcionális
  `preview_hash`-e eltérésnél `409 preview-stale` (4.2, 5.2); ismételt kérés
  eltérő tartalommal: cégenként bekapcsolt szigorú módban `409
  idempotency-conflict`, egyébként változatlanul `duplicate: true` (4.2, 9.).
  Hash nélkül, egy lépésben dolgozó integrációkra a változás nem hat.
- **2026-10-21:** dokumentálva a meglévő szabály: normál számlán, díjbekérőn,
  előleg- és végszámlán negatív egységár és mennyiség nem véglegesíthető;
  kedvezmény egy soron, kedvezményes bruttóval (5.1 „Kedvezmény, kupon”).
- **0.11.0:** HUF-on a tételösszeg egész forint; új válaszmezők: `payable_total`
  (készpénzes HUF-on 5 Ft-ra kerekített fizetendő) és `rounding_difference`; új,
  opcionális kérésmező: `expected_gross_total` (eltérésnél `422` a számolt
  összegekkel) — „Összegek, kerekítés és a pontos bruttó” (5.1).

- **2026-10-19:** a `POST`/`PATCH /partners` `eu_tax_number` mezőjére és a
  `buyer.eu_tax_number`-re ugyanaz az ellenőrzés fut, mint a webes felületen:
  formátum, létező EU-tagállam, `HU` + pontosan 8 számjegy, belföldi cégnél a
  törzsszám-egyezés az adószámmal — hibás értékre `422` (5.1, 5.10). A partner
  közösségi adószáma normalizálva tárolódik (nagybetű, szóköz/kötőjel/pont nélkül).
- **2026-10-19:** TESZT üzemmódú bizonylatnál a `send_email` hatástalan: a levél
  nem megy ki a vevőnek, a válasz `email_on_finalize: false` értéke jelzi (5.1).
- **2026-10-02:** külföldi céges vevő — inline `buyer.eu_tax_number` (EU közösségi
  adószám) és `buyer.third_country_tax_id` (harmadik országbeli adóazonosító); nem
  magyar országú vevőnél nincs magyar adószám-ellenőrzés, a `tax_number`-ben küldött
  külföldi szám visszafelé kompatibilisen a helyes mezőbe kerül (5.1); új végpont:
  EU közösségi adószám ellenőrzése a VIES-ben — `GET /vat-numbers/{országkód}/{szám}` (5.8.1).
- **1.8 (2026-09-14):** nyelvi lektorálás; a három verzió szétválasztása; a
  fizetési határidő szabálya a mezőtáblában is (5.1); a kiegyenlítettség három
  esete (5.4); `CASH` végpontonként (7.); a 422 után megmaradó piszkozat (5.1);
  az idempotens ismétlés három esete (4.2); a kliens-tesztmód hatóköre (4.1);
  teljes mezőtáblák (5.1); a `CORRECTION` típusérték (7.); `send_email` és a
  levél-mezők; a partner-egyeztetés jogosultsága (5.10); cég / kapcsolat /
  környezet hatóköre (5.7); kéréskorlát kapcsolatonként (7.); webhook-események
  és ismétlések (8.); hibakód-összefoglaló (9.); címszabályok (6.); előleg és
  részfizetés (5.13–5.14); jogosultságok listája (3.).
- **2026-09-07:** a kiállítás keltét a szerver adja — `issue_date` elhagyható,
  más dátum 422 (5.1/A); `/ping` `issue_date_policy`; IP-korlát — az éles
  kulcsokon be van állítva a kliens kimenő IP-címe, más címről a hívás
  `403 ip-not-allowed` (3.2).
- **2026-09-02:** bruttó egységáras tétel (`gross_unit_price`), kiállítói
  azonosító-hiba (`seller-identifiers-invalid`), webhook-napló adattakarékosság.
- **2026-09-01:** közvetlen előlegszámla — `POST /advance-invoices` (5.14).
- **2026-08-08:** üzemmód-szabályrendszer és döntési tábla, kliens-tesztmód
  precedencia, `/ping` draft-only mezők.
- **2026-07-30:** címstruktúra, partner- és termékvégpontok, limitek, webhookok.
- **2026-07-22:** első, a megvalósítással egyeztetett kiadás.

---

## 1. Áttekintés

A mtxszamla REST API-n keresztül a külső alkalmazás a hozzárendelt cég nevében:

- **számlát** állíthat ki (a számlázó automatikusan teljesíti a NAV Online Számla
  adatszolgáltatást),
- számlát **kiegyenlítettnek jelölhet** (pl. bankkártyás fizetés után „Fizetett"),
  és számlát **sztornózhat**,
- **díjbekérőt** állíthat ki (nem adóügyi bizonylat, NAV-hoz nem kerül),
- díjbekérőt **kiegyenlítettnek jelölhet**, **érvényteleníthet** (sztornó),
  illetve díjbekérőből **végszámlát** készíthet,
- lekérdezheti a bizonylatok **státuszát** és letöltheti a **PDF**-et,
- **NAV adószám-ellenőrzést** végezhet (queryTaxpayer).

Bázis-URL: `https://mtxszamla.hu/api/v1`. Minden útvonal a `/api/v1` prefix alatt.
Tesztelésre a kliens-tesztmód kulcsa szolgál (4.1).

Tipikus folyamatok:

```
Bankkártyás fizetés:  fizetés sikeres → POST /invoices (finalize=true) →
                      POST /invoices/{id}/payments (method=CARD) → „Fizetett" →
                      GET /invoices/{id} NAV-státusz polling → kész
Átutalásos fizetés:   POST /proformas (finalize=true) → user utal → beérkezés →
                      PATCH /proformas/{id}/paid →
                      POST /invoices (proforma_id) → NAV-státusz polling → kész
Sztornó:              számla:    POST /invoices/{id}/storno   (invoice:create)
                      díjbekérő: POST /proformas/{id}/storno  (proforma:storno)
```

---

## 2. Csatlakozás előfeltételei

### 2.1 Adminisztratív feltételek

1. A cég regisztrálva van a mtxszamla-ban, cégadatok és sorszám-prefixek beállítva.
2. A cég NAV Online Számla technikai kulcsai rögzítve vannak (*Beállítások → NAV
   kulcsok*), a kulcs módjához illő környezetben (tesztkulcs ↔ NAV **teszt**,
   éles kulcs ↔ NAV **éles**). A teszt és éles NAV kulcsok nem átjárhatók.
3. Az **API-kapcsolatok** menüpontban létrehozott kapcsolat, a projekthez
   szükséges engedélyekkel (scope). **Projektenként külön kulcs kötelező** —
   kulcsot projektek között megosztani tilos.
4. **Kötelező MTX Számla-jelvény a láblécben** (10.6): a projekt nyilvános
   felületén — a SimplePay-logó mintájára — az MTX Számla jelvénye linkkel.

### 2.2 Technikai feltételek

| Követelmény | Részlet |
|---|---|
| HTTPS | A TLS-t a szolgáltató kiszolgálója biztosítja (TLS 1.2+); HTTP-n nincs kiszolgálás. |
| Formátum | JSON, UTF-8. `Content-Type: application/json`, `Accept: application/json` |
| Kulcstárolás | a kulcs kizárólag szerveroldali secret store-ban; kliensbe, repóba, logba írni tilos |
| Idempotencia | minden bizonylat-létrehozáshoz EGYEDI, tárolt `external_reference` (pl. saját fizetés-azonosító) |
| Retry | timeout / 5xx esetén újrapróbálás UGYANAZZAL az `external_reference`-szel (backoff); a duplikáció szerveroldalon kizárt |
| Rate limit | 429 válasznál a `Retry-After` header tisztelete |
| Aszinkron NAV | a számla-létrehozó válasz még NEM tartalmazza a NAV végeredményét — a `nav.status`-t ismételten le kell kérdezni (5.2); a webhook a sikeres befogadásról nem értesít, csak a hibáról (8.) |
| IP-allowlist | üzemeltetési előírás az éles kulcsokra (a beállítómező technikailag opcionális: üres listával a kulcs bármely címről hívható) — a kapcsolathoz a kliens *kimenő* IP-címei (IPv4 és IPv6) vannak rögzítve; más címről érkező hívás `403 ip-not-allowed`. Szerverköltözés / IP-változás előtt jelezni kell (3.2) |
| Gépi védelmek | a 0.14.0-ban bevezetett védelmek (kiállítási korlát, bruttó-sáv, felfüggesztés, vészfék, partner-lista, forrás-ellenőrzés, jóváhagyás) REST-en **nem futnak**; AI-ügynöknek MCP-kulcsot adjon. Ha az integráció ugyanazon a kiszolgálón fut, mint a hívott szolgáltatás, az IP-lista a hívó kiszolgáló saját címére szűkíthető |

### 2.3 Milyen adatokat kell a kérésekben biztosítani

A **kiállítót a számlázó a kulcsból azonosítja** — kiállítói adatot küldeni nem
kell. A külső alkalmazásnak biztosítania kell:

- **Vevő**: vagy `partner_id` (meglévő törzs-partner), vagy `buyer` inline objektum
  (a számlázó adószám/név alapján egyezteti a partnertörzzsel, vagy létrehozza). Belföldi cégnél
  (`buyer.type=company`) az **adószám kötelező** (8-1-2 formátum), és a számlázó
  kiállítás előtt NAV-nál ellenőrzi.
- **Vevő címe**: a 6. fejezet szerinti, NAV-kompatibilis bontásban — a közterület
  **neve** (`street_name`) és **jellege** (`public_place_category`) külön mezőben.
  Ugyanez a struktúra érvényes a partner-végponton is, így a kétféle úton felvett
  cím nem tér el.
- **Tételek** (`lines[]`): `description`, `quantity`, `unit`, `net_unit_price`,
  `vat_rate_code` — vagy `product_id` (a hiányzó mezők a termékből töltődnek).
  Összegek **decimal stringként** (pl. `"12500.00"`). A `net_unit_price`
  helyett **`gross_unit_price`** is adható (v1.6): ekkor a sor *bruttó alapú* —
  a bruttó tételösszeg = mennyiség × bruttó egységár **pontosan** (kerek
  végösszeghez, pl. 10 × 26 410 = 264 100), a nettót és az ÁFÁ-t a számlázó
  számolja vissza (nettó = bruttó / (1 + kulcs), HUF-on egész forintra, devizán
  centre kerekítve; ÁFA = bruttó − nettó). A kettő **együtt nem küldhető** (422,
  `lines.N.gross_unit_price`); a válaszban a `net_unit_price` a visszaszámolt
  tájékoztató érték. **HUF-on a tételösszegek egész forintok (0.11.0)** — ha a
  saját rendszere bruttó árat tart nyilván, `gross_unit_price`-t küldjön, ne
  bruttóból visszaszámolt, filléres nettót („Összegek, kerekítés…”, 5.1).
- **Fizetési/fejléc adatok**: `payment_method`, `fulfillment_date`,
  `payment_due_date`, `currency` (HUF default; devizánál az árfolyamot a számlázó
  rögzíti véglegesítéskor, vagy megadható a `exchange_rate` mező). A **kiállítás
  keltét (`issue_date`) nem a hívó adja**: a szerver bélyegzi a véglegesítés
  napjára (5.1/A) — a mező elhagyható.
- **`external_reference`**: a külső rendszer egyedi azonosítója (alapból kötelező).

---

## 3. Hitelesítés

```
Authorization: Bearer mtx_live_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

- A kulcs a létrehozáskor/rotációkor **egyetlen egyszer** jelenik meg — azonnal el
  kell menteni. Elvesztett kulcs nem visszakereshető: rotáció szükséges.
- A prefix hordozza a módot: `mtx_test_…` (teszt), `mtx_live_…` (éles) — de a
  tényleges módot a szerver a kulcshoz tárolt jelölésből dönti el, nem a prefixből.
- Kompromittálódáskor a kulcs a felületen azonnal visszavonható; rotációval
  türelmi idős csere is lehetséges (a régi kulcs a beállított ideig még él).
- **A `401` `invalid-api-key` nem jelenti biztosan azt, hogy a kulcs hibás.**
  Ugyanezt a választ adja a visszavont és a lejárt kulcs, továbbá az is, ha a
  kulcshoz tartozó szolgáltatói technikai fiók inaktív — ilyenkor a szolgáltató
  **összes** kulcsa egyszerre utasít el, és új kulcs kiadása sem segít. Ha a
  kulcs korábban működött és az Ön oldalán nem változott semmi, a `request_id`-vel forduljon
  az üzemeltetőhöz a kulcs újragenerálása helyett.

### 3.1 Kapcsolat-teszt

```
GET /api/v1/ping        (nem igényel scope-ot)
```

```json
{
  "company": { "id": 12, "name": "MATRIX CBS Kft." },
  "mode": "test",
  "abilities": ["invoice:create", "invoice:read", "proforma:create"],
  "connection_name": "Webshop — teszt",
  "draft_only": false,
  "draft_only_effective": false,
  "online_payment_available": false,
  "seller_ready": true,
  "seller_issues": [],
  "issue_date_policy": "server_stamped",
  "ip_restriction": "enforced",
  "subscription": {
    "status": "trial",
    "document_quota": { "used": 120, "limit": 10000, "percent": 1, "reserve_only": false, "starts_on": "2026-10-27", "ends_on": "2027-10-26" },
    "period_source": "trial",
    "period_ends_on": "2027-10-26",
    "write_locked_after": "2026-12-03"
  },
  "payments": { "cash_settlement": false }
}
```

A **`subscription`** az előfizetés állapota (`trial`, `active`, `locked`, `dormant`,
`exempt`) és a bizonylat-keret (mentes cégnél `null`). A keretbe minden
véglegesített bizonylat beleszámít; az utolsó 50 darab (`reserve_only: true`)
sztornóra és helyesbítő okiratra van fenntartva, kimerült keretnél a kiállító
kérés `422`. Zárolt előfizetésnél minden író kérés elutasított.

A 0.33.1 óta a `subscription` blokk három további mezőt ad (a meglévők nem
változtak): **`period_source`** — a ma futó előfizetési időszak forrása
(`trial`, `payment`, `manual_extension`, `coupon`); **`period_ends_on`** — az
időszak utolsó napja; **`write_locked_after`** — az a nap, amely után a cég
fizetés nélkül zárolódik (csak `trial` és `active` állapotban; próbaidőben csak
érvényes NAV technikai felhasználó rögzítése után, addig `null`). Mentes cégnél,
vagy ha ma nincs futó időszak, ezek értéke `null`. A válasz gyökerében a
**`payments.cash_settlement`** megmondja, hogy a cégnél az API-n rögzíthető-e
készpénzes kiegyenlítés (egyéni vállalkozó és adószámos magánszemély: `true`,
pénztárbizonylat nélkül; minden más cégforma: `false`).

Integráció első lépéseként ajánlott. Minden válasz `X-Mtx-Mode: test|live`
fejlécet ad; a külső alkalmazás ezt jelenítse meg a saját admin felületén
(„Számlázó: TESZTÜZEM"). Minden válaszon ott az `X-Request-Id` is
(hibabejelentéshez): a cég a kérés-naplóban erre az azonosítóra keresve megtalálja
a hívást, annak eredményét és gépi hibakódját. A `draft_only` a kliens-tesztmód **nyers** kulcs-beállítása,
a `draft_only_effective` a **ténylegesen érvényesülő** döntés (4.1 szakasz) —
**élesítés előtt kötelező ellenőrizni**, hogy `mode: live` ÉS
`draft_only_effective: false`.

Az **`online_payment_available`** azt mutatja, hogy az online fizetés (SimplePay)
használható-e ezzel a kulccsal — ez opcionális, kikapcsolható szolgáltatás
(5.12 szakasz). `false` esetén az `online_payment` blokkot ne küldje: a kérést a
rendszer `422`-vel elutasítja, és a bizonylat sem jön létre.

Az **`ip_restriction`** azt mutatja, hogy a telepítésen érvényesül-e a kulcsra
állított IP-engedélylista — `enforced` (éles alapértelmezés) vagy `disabled`
(fejlesztői telepítés). A `/ping` a kliens **saját szerveréről** hívva egyben az
IP-korlát próbája is: `403` `ip-not-allowed` esetén a hívó címe nincs bejelentve
(3.2).

Az **`issue_date_policy: server_stamped`** a kelt-szabály gépi jelzése: a
kiállítás keltét a szerver bélyegzi a véglegesítés napjára, az `issue_date`
bemenet elhagyható, a mai naptól eltérő érték `422` (5.1/A).

A **`seller_ready`** azt mutatja, hogy a kiállító cég saját azonosítói (közösségi
adószám, cégjegyzékszám) rendben vannak-e. `false` esetén a **`seller_issues`**
mező adja a hibalistát (`seller.eu_tax_number`, `seller.registration_number`
kulcsokkal), és **minden bizonylat-kiállító kérés** `422`
`seller-identifiers-invalid` választ kap, amíg a cégprofil a számlázó felületén
(Beállítások → Cégadatok) nincs javítva. A kulcs, a jogosultságok és a mód
rendben lehetnek — a `/ping` ettől még nem jelent kiállítási készséget, ezért a
két mezőt élesítés előtt külön ellenőrizze.

### 3.2 IP-korlát — melyik címről hívhat a kliens

Az éles rendszeren **az éles kulcsokhoz az üzemeltető IP-engedélylistát állít be**
(üzemeltetési előírás; a mező technikailag opcionális — lista nélkül a kulcs bármely
címről hívható): a hívás kizárólag
a kapcsolatnál rögzített címekről fogadható el, minden más címről `403`
`ip-not-allowed` a válasz. Az elutasított kérés a bizonylatokat nem érinti, de a
számlázó kérés-naplójába bekerül, így az üzemeltető látja, melyik címről próbálták.

**A rögzítendő cím a kliens KIMENŐ (forrás-) IP-címe** — nem a kliens weboldalának
domainje, és nem a domain A/AAAA rekordja. A kettő eltér, ha az oldal CDN/proxy
mögött van: a domain a proxy címére oldódik fel, a kimenő hívás
viszont a saját szerver címéről indul. A kimenő cím a kliens szerverén így
kérdezhető le:

```bash
curl -4 https://api.ipify.org     # IPv4 kimenő cím
curl -6 https://api64.ipify.org   # IPv6 kimenő cím (ha a szervernek van)
```

- **Mindkét címet be kell jelenteni**, ha a szervernek IPv4 és IPv6 címe is van: a
  kimenő protokoll hívásonként eltérhet, és a be nem jelentett úton indított hívás
  elakad.
- Tartomány is megadható (CIDR, pl. `203.0.113.0/24`) — több gépes vagy változó
  című kliensnél ez az ajánlott alak.
- A korlátot a számlázó felületén az üzemeltető állítja be (*Rendszer →
  API-kapcsolatok*), az integrátor feladata a címek megadása és naprakészen
  tartása.
- **Szerverköltözés, hoszting-váltás vagy IP-változás előtt szólni kell** —
  különben a váltás utáni első hívás `403`-at kap. A lista bővítése azonnal hatályos,
  a kulcsot nem kell cserélni, az integrációban nincs teendő.

A legolcsóbb ellenőrzés a kapcsolat-teszt: ha a **kliens szerveréről** indított
`GET /ping` `200`-at ad, a cím rendben van. Ha `403`-at, az sem hiábavaló: az
üzemeltető a **kérés-naplóból egy kattintással átveszi** a hívás forráscímét
(a `403`-as sornál a kulcs már hitelesült, csak a cím nem volt engedve). Az
integrátornak tehát elég **egy hívást indítania** a végleges szerverről —
a címet nem kell kikeresnie és bediktálnia. A válasz `ip_restriction` mezője
megmondja, hogy az adott telepítésen érvényes-e a korlát: `enforced` (éles
alapértelmezés) vagy `disabled` (kizárólag fejlesztői rendszeren, ahol a kliens és
a számlázó ugyanazon a gépen fut).

---

## 4. Üzemmódok és bizonylattípusok — a teljes szabályrendszer

Az, hogy egy `finalize=true` kérésből TESZT-számla, ÉLES számla vagy piszkozat
lesz, **két tengelyen** dől el. **Főszabály: ha a kulcs teszt típusú, a cég teszt üzemmódú, vagy a
kliens-tesztmód be van kapcsolva, éles számla nem készül** — a rendszer a
kapcsolók állását nézi, nem a hívó szándékát. Kétes
állapotban az eredmény mindig a kisebb kockázatú bizonylat, sosem az éles.

**1. tengely — effektív üzemmód (`test` | `live`):** a kulcs típusának és a cég
üzemmódjának eredője — a cég tesztüzeme éles kulccsal sem kerülhető meg:

- **TESZT kulcs** (`mtx_test_…`) → mindig `test`, éles módú cégen is;
- **éles kulcs** (`mtx_live_…`) → a cég **aktuális** üzemmódját követi (teszt
  módú cégnél az éles kulcs is `test`).

A `mode` mező, a `/ping` `mode` mezője és az `X-Mtx-Mode` fejléc mindig ezt az
effektív módot adja. `test` effektív módban a bizonylat **TESZT-számla**: külön,
`TESZT-` előtagú sorszámkör, „TESZT" vízjeles PDF, NAV-adatszolgáltatás
kizárólag a NAV **teszt** rendszerébe. **Keresztkörnyezet kizárva:** a másik
környezet bizonylata a kulcs számára „nem létezik" → `404`. A cég üzemmódját a
számlázó felületén a cégadmin (már élesített cégnél) vagy a szuperadmin váltja —
az első élesítés a go-live folyamaton át történik; ez a **cég** adata. A kulcs
típusa (teszt / éles) kiadáskor dől el, és utólag nem változik; a kliens-tesztmód
pedig a **kapcsolat** külön kapcsolója (4.1). Az éles átállás tehát három,
egymástól független lépés: a cég élesítése, éles kulcs kiadása (a config-ban
csere), és a kliens-tesztmód kikapcsolása.

**2. tengely — kliens-tesztmód (draft-only, 4.1 szakasz):** a kulcs külön
kapcsolója a kapcsolódó projekt tesztelésére, amikor a számlázó már éles.
**Kizárólag `live` effektív módban hatásos** — `test` effektív módban a
bizonylat amúgy is TESZT-számla, ezért ott a kapcsolónak nincs további hatása.

### Döntési tábla (`finalize=true` kérésre)

| Effektív mód (`X-Mtx-Mode`) | Kliens-tesztmód | Eredmény |
|---|---|---|
| `test` | ki | **TESZT-számla** — TESZT sorszámkör, NAV teszt, PDF, e-mail |
| `test` | be | **TESZT-számla** — a kapcsoló `test` módban hatástalan |
| `live` | ki | **ÉLES számla** — éles sorszám, NAV adatszolgáltatás, e-mail |
| `live` | be | **Számla: PISZKOZAT; díjbekérő: véglegesíthető** — számlánál `draft_only: true` + `X-Mtx-Draft-Only: 1`; nincs sorszám, NAV, e-mail, fizetési link |

Éles számla tehát **kizárólag** akkor készül, ha az effektív mód `live` ÉS a
kliens-tesztmód ki van kapcsolva. Az integrációt **teszt módú kulccsal** kell
kezdeni.

> **Precedencia-elv: a kapcsolathoz beállított szabály mindig erősebb a kérésnél.** A kérésenkénti
> `finalize` mező a fiók szabályain BELÜL dönt, felülírni nem tudja őket:
> kliens-tesztmódban a `finalize: true` sem véglegesít **számlát** (a díjbekérő kivétel) — a válasz ezt a legfelső szintű
> `draft_only: true` mezővel és az `X-Mtx-Draft-Only: 1` fejléccel jelzi, a
> származtatott műveletek (sztornó, előlegszámla-generálás, kiegyenlítés-jelölés)
> pedig `403` `draft-only-mode` hibát adnak. A fordított irány — `finalize: false`
> (vagy elhagyott `finalize`) — nem a szabály felülírása, hanem a hívó **kért
> piszkozata**: a fiók beállításától függetlenül mindig megengedett, mert a
> korlátozó irányba tér el. Csendes eltérés nincs: ha a kérés és a szabály ütközik,
> a válasz `is_finalized`, `draft_only` és fejléc szinten is kimondja az eredményt.

> **Az ADVANCE (előlegszámla) és a FINAL (végszámla) is NAV-adatszolgáltatás-
> köteles**, ezért a származtatott végpontokon (5.13) a `finalize` alapértéke
> **`false`**: a bizonylat előbb piszkozatként ellenőrizhető, és külön hívással
> (`POST /invoices/{id}/finalize`) véglegesíthető. A véglegesítéstől nincs
> visszaút, csak sztornó.
>
> **Kliens-tesztmódban éles számla nem véglegesíthető.** A díjbekérő
> véglegesíthető, de ez nem oldja fel a származtatott számlák korlátozását.
> A tiltott származtatási művelet továbbra is `403 draft-only-mode` választ ad;
> az engedett számlalétrehozás eredménye kizárólag piszkozat.

### 4.1 Kliens-tesztmód (csak piszkozat) — éles rendszeren is biztonságos tesztelés

Az éles kulcshoz az API-kapcsolat beállításainál külön **„Kliens-tesztmód (csak
piszkozat)"** kapcsoló tartozik. Ez arra való, hogy a kliens adatátadása és a piszkozat létrehozása
akkor is ellenőrizhető legyen, amikor a számlázó már **éles üzemben** működik —
anélkül, hogy véletlenül éles számla jönne létre (a kiegyenlítés és a
származtatott bizonylatlánc itt nem próbálható ki — arra a tesztkulcs való); a számlázóban közben látható és
ellenőrizhető marad, milyen számla készült volna. A kapcsoló **kizárólag `live`
effektív módban hatásos** (lásd a 4. fejezet döntési tábláját): `test` effektív
módban — tesztkulcson, vagy éles kulcson teszt módú cégnél — bekapcsolt állapota
ellenére is normál **TESZT-számla** készül, és a válaszban nincs draft-only jelzés.

**Egygombos partner-összekötés.** Éles kiszolgálón az első összekötés alapértelmezés szerint bekapcsolt piszkozat móddal
ad éles kulcsot (`draft_only: true`). Az **API-kapcsolatok** oldalon a partnerkapcsolat szerkesztésénél a **„Piszkozat
mód”** résznél állítható.

Piszkozat módban a díjbekérő továbbra is véglegesíthető. Kikapcsolás után a korábban ebben a módban készült
számlapiszkozat véglegesítésére az API `409 draft-only-artifact` választ ad. A partner felületéről indított élesítés
menetéről a partner tájékoztatja az integrátort.

**Hogyan igényelhető:** a kapcsoló az API-n keresztül nem állítható — kizárólag
a számlázó felületén kapcsolható, a *Rendszer → API-kapcsolatok → kulcs
szerkesztése → Kliens-tesztmód* úton (cégadmin jogosultsággal). A kliens-projekt
a tesztelés megkezdése előtt **kérje a cég adminisztrátorától** (vagy az MTX
Számla üzemeltetőjétől) a tesztmód bekapcsolását, a tesztelés lezárásakor pedig
a kikapcsolását. Az aktív állapot a válaszokból ellenőrizhető (lásd lent).

**Effektíven aktív kliens-tesztmódban** (bekapcsolt kapcsoló + `live` effektív mód):

- a bizonylat-létrehozó hívások (`POST /invoices`, `POST /advance-invoices` — a
  `finalize=true` flaggel és a külön `POST /invoices/{id}/finalize` végponttal
  együtt, valamint a `proforma_id`-s végszámla-ág) a bizonylatot **teljesen
  elkészítik** (validáció, partner-feloldás, összegszámítás), de kizárólag
  **PISZKOZAT** jön létre: nincs sorszám, nincs NAV-adatszolgáltatás, nincs
  e-mail és nem készül fizetési link;
- a válasz szerkezete változatlan, de `data.is_finalized=false`,
  `data.invoice_number=null`, és a válasz legfelső szintjén **`draft_only: true`**
  mező jelenik meg; ezek a válaszok **`X-Mtx-Draft-Only: 1`** fejlécet kapnak;
- a véglegesített bizonylatot **módosító** hívások — `POST /invoices/{id}/storno`,
  `POST /proformas/{id}/storno`, `PATCH /proformas/{id}/paid`,
  `POST /invoices/{id}/payments` — **`403`**-at adnak
  (`code: draft-only-mode`);
- a lekérdező (GET) végpontok és a partner-írás változatlanul működnek — így az
  adatátadás minden mezője ellenőrizhető a létrejött piszkozaton.

**Díjbekérő-kivétel:** éles kulcs + éles cég + bekapcsolt kliens-tesztmód
mellett a `POST /proformas` `finalize: true` kérésére véglegesített **PROFORMA**
készül DBK-sorszámmal, PDF-fel és kérésre e-maillel. NAV-beküldés nem indul.
`finalize: false` vagy elhagyott mező esetén díjbekérő-piszkozat készül.
Az új díjbekérők már piszkozatként is `PROFORMA` típusúak; a régi, `DRAFT`
típusú, `external_kind=proforma` piszkozatok is listázhatók és lekérdezhetők.
Azonos `external_reference` + `finalize: true` véglegesíti a meglévő piszkozatot
(200, `duplicate: true`), új bizonylat és újabb sorszám nélkül ismételhető.
A `POST /invoices/{id}/finalize` is kizárólag **PROFORMA** típusként véglegesíti
az ilyen díjbekérőt. A korábbi `created_draft_only` jelölés ezt nem tiltja;
a számlák `draft-only-artifact` védelme változatlan.
A díjbekérő létrehozási/véglegesítési válaszában `draft_only: false`, és nincs
`X-Mtx-Draft-Only: 1` fejléc. A tényleges véglegesítettséget az
`is_finalized` és az `invoice_number` mutatja. A `/ping` továbbra is az aktív
kulcsszabályt jelzi (`draft_only_effective: true`), nem egy bizonylat állapotát.
Sztornó, kiegyenlítés-rögzítés és online fizetési link kliens-tesztmódban
továbbra sem engedett. A `paid_on_issue=true` automatikus kiegyenlítés is
`403 draft-only-mode` hibát ad, a meglévő piszkozat véglegesítésekor is.
A számla, előlegszámla és végszámla nem kap kivételt.

**Integrátori kötelezettség:** a külső rendszernek kezelnie kell a `draft_only`
jelzést. A `draft_only: true` bizonylat NEM kezelhető éles számlaként: nincs
sorszáma, NAV-státusza és PDF-je (a `GET /invoices/{id}/pdf` `404`-et ad), és
nem indítható rá csak éles számlára értelmezett művelet. Az aktuális állapot a
`/ping` `draft_only` (nyers kapcsoló-állás) és `draft_only_effective`
(ténylegesen érvényesülő döntés) mezőiből kérdezhető le.

**Kikapcsolás után** ugyanaz a kulcs **kulcs-csere nélkül** élesben számláz — a
kapcsolót a számlázó felületén (Rendszer → API-kapcsolatok → kulcs szerkesztése)
kell átállítani. A tesztelés alatt létrejött piszkozatok a felületen töröl-
hetők/véglegesíthetők, az API-n a `finalized=false` szűrővel listázhatók.

> **A teszt-piszkozat API-n nem véglegesíthető éles számlává.** A kliens-tesztmódban
> létrejött piszkozat megjelölt marad, és a kapcsoló kikapcsolása UTÁN egy azonos
> `external_reference`-szel megismételt kérés (vagy `POST /invoices/{id}/finalize`)
> nem véglegesíti némán: a válasz **`409`** (`code: draft-only-artifact`). Ez azért
> van így, mert a teszt-forgatókönyvek gyakran fiktív adatokat tartalmaznak — a
> kapcsoló átállítása nem teheti őket visszamenőleg érvényessé. A teszt-piszkozat a számlázó
> **felületén** áttekintés után véglegesíthető vagy törölhető; az API-n éles
> bizonylathoz **új `external_reference`**-szel kell friss kérést küldeni.

> A kliens-tesztmód NEM azonos a TESZT módú kulccsal: a `test` effektív mód
> VALÓDI (véglegesített) teszt-bizonylatokat ad a NAV TESZT környezetbe, a
> kliens-tesztmód viszont `live` effektív módban a véglegesítést piszkozatra
> cseréli. Éles üzemű számlázó melletti kliens-oldali próbákhoz a
> kliens-tesztmód a javasolt eszköz; ha a kapcsoló `test` effektív módban
> marad bekapcsolva, ott nincs hatása — TESZT-számla készül.

### 4.2 Bizonylat-életciklus és megváltoztathatatlanság

A bizonylat életciklusa az API-n két állapotból áll, és a határ köztük éles:

- **Piszkozat** (`finalize` nélkül, vagy kliens-tesztmódban): nincs sorszáma, a
  számlázó felületén szabadon módosítható. Az azonos `external_reference`-szel
  újraküldött `finalize: true` kérés a meglévő **normál** piszkozatot
  **változatlan tartalommal** véglegesíti — a kérés új mezőit nem viszi át rá
  (a tartalmat a felületen kell javítani, vagy új referenciával új bizonylatot
  küldeni). A **kliens-tesztmódban** készült piszkozat kivétel: az API-n nem
  véglegesíthető (`409 draft-only-artifact`, 4.1). A már **véglegesített**
  bizonylat az ismételt kérésre változatlanul tér vissza (`duplicate: true`),
  rajta semmi nem fut újra.
- **Előnézet-piszkozat** (0.35.0): a `draft_purpose: "preview"` mezővel
  (`finalize: false` mellett) létrehozott piszkozat az integrátor előnézetének
  jelölt. Ha 30 napon belül nem véglegesítik (`POST /invoices/{id}/finalize`),
  a rendszer a napi takarításkor törli. A jelöletlen piszkozat
  és a véglegesített bizonylat sosem törlődik automatikusan. `finalize: true`
  mellett a mező 422-t ad.
- **Véglegesített bizonylat** (van sorszáma): **nem módosítható és nem
  törölhető.** Az API szándékosan nem kínál `PUT`/`PATCH`/`DELETE` műveletet a
  számlákra, és a védelem nem csak a végpontok hiánya: a rendszer modell-szintű
  őre minden tartalmi mező írását és minden törlést elutasít — a webes
  felületről is (Áfa tv. 168–170. §, NGM 23/2014. rendelet).

**Javítás kizárólag új okirattal** történik: teljes érvénytelenítés a
`POST /invoices/{id}/storno` végponttal (5.5), tartalmi módosítás helyesbítő
számlával (a helyesbítő jelenleg a webes felületen készíthető; a kész helyesbítő
az API-n véglegesíthető és lekérdezhető).

Amit egy véglegesített bizonylaton az API jogszerűen megváltoztat, az kizárólag
a **kiegyenlítés-vezetés** (`paid_amount`, `payment_status` — az 5.4 végpont) és
a sztornó okirat véglegesítésekor a „SZTORNÓZOTT" jelölés; ezek a bizonylat
adóügyi tartalmát (tételek, összegek, felek, dátumok) nem érintik.

**Idempotencia nem ír felül:** az azonos `external_reference`-szel — akár
ELTÉRŐ tartalommal — újraküldött kérés a már véglegesített bizonylatot
`200` + `duplicate: true` válasszal adja vissza, tartalmát nem módosítja.

**Ismétlés eltérő tartalommal (ÁSZF 6/A.6).** A rendszer a létrehozó kérés
tartalmának kanonikus lenyomatát a bizonylatnál tárolja, és az ismételt kérést
ezzel veti össze. A formázás nem számít eltérésnek: a kulcsok sorrendje, a
whitespace, a számalak (`"10000"`, `"10000.00"`, `10000` azonos), a `null` és a
hiányzó mező. A tételek sorrendje viszont tartalom. Nem része az összevetésnek
maga a referencia, a `finalize`, a `send_email`, az `email_template_id`, a
`mark_paid`, az `expected_gross_total` és az `issue_date`. Eltérő tartalomnál:

- a **szigorú ismétlésvédelem** cégenként kapcsolható (alapból kikapcsolva; a
  szolgáltató kapcsolja be, a kérés-napló 30 napos előzetes ellenőrzése után):
  bekapcsolva a kérésre `409 idempotency-conflict` jön, a meglévő bizonylat
  azonosítójával (`existing_invoice_id`), új bizonylat nem jön létre;
- kikapcsolva a válasz változatlanul `200` + `duplicate: true`, az eltérést csak
  a kérés-napló rögzíti.

Új bizonylathoz tehát mindig új `external_reference` kell; ismétléskor az
eredeti tartalmat kell változatlanul küldeni. Az e-mail-küldés ismétlésére
(`send_email`) nincs ilyen garancia.

**Előnézethez kötött véglegesítés (ÁSZF 6/A.3).** A piszkozat részletes
válasza (`GET /invoices/{id}`, a létrehozás válasza) `preview_hash` mezőt ad: a
piszkozat tárolt adatállapotának lenyomatát (fejléc, tételek, végösszegek,
vevőadat). Ha a kliens ezt elküldi a `POST /invoices/{id}/finalize` kérésben,
a kiállítás pontosan ahhoz az állapothoz kötött: ha a piszkozat közben
megváltozott (például a felületen szerkesztették), a válasz `409
preview-stale`, a számla nem jön létre és sorszám sem fogy; a válasz
`preview_hash` mezője a friss lenyomat — a kliens kérje le újra a piszkozatot,
mutassa meg, és azzal véglegesítsen. A `preview_hash` nélküli véglegesítés és az
egy lépésben (`finalize: true`) kért kiállítás változatlan: ott a kérés adata a
véglegesítés adatállapota. Devizás piszkozatnál a lenyomat a számla
pénznemében tárolt adatokra szól; a kiállítás napjára feloldott MNB-árfolyamból
számolt forintértékek eltérése nem `preview-stale` (Áfa tv. 80. §).

**A hiteles számlakép.** A bizonylat adatai és a kiállításkori pillanatképek
(vevő, eladó cégadatai, bankszámla, ÁFA-feliratok, árfolyam) az adatbázisban
rögzülnek; a PDF a véglegesítéskor egyszer készül el, és a
`GET /invoices/{id}/pdf` mindig ezt a **tárolt** fájlt adja vissza — a rendszer
a képet soha nem generálja újra. A cégadatok vagy a bankszámla-törzs későbbi
módosítása a már kiállított bizonylatokat nem érinti.

---

## 5. Végpontok

### 5.1 Számla kiállítása — `POST /api/v1/invoices`

Scope: `invoice:create`. `finalize=false` (alap) → piszkozat (sorszám nélkül);
`finalize=true` → azonnali véglegesítés (Áfa tv. 169. § → sorszám → automatikus NAV).

```json
{
  "external_reference": "SHOP-PAY-2026-004512",
  "buyer": {
    "type": "company",
    "name": "Példa Ingatlan Kft.",
    "tax_number": "12345676-2-06",
    "address": {
      "country_code": "HU",
      "postal_code": "6720",
      "city": "Szeged",
      "street_name": "Kárász",
      "public_place_category": "utca",
      "number": "1"
    },
    "email": "penzugy@example.hu"
  },
  "lines": [
    {
      "description": "Bérleti díj — 2026. július",
      "quantity": "1",
      "unit": "hó",
      "net_unit_price": "150000.00",
      "vat_rate_code": "27"
    }
  ],
  "payment_method": "TRANSFER",
  "fulfillment_date": "2026-07-21",
  "payment_due_date": "2026-07-28",
  "currency": "HUF",
  "language": "hu",
  "finalize": true,
  "send_email": true,
  "notes": "Bérlemény: Kárász u. 1. 2/5."
}
```

Válasz (201) — a bizonylat a `data` alatt, a legfelső szintű `duplicate` mezővel:

```json
{
  "data": {
    "id": 123,
    "invoice_number": "MTX-2026/00123",
    "type": "NORMAL",
    "nav_environment": "production",
    "mode": "live",
    "external_reference": "SHOP-PAY-2026-004512",
    "is_finalized": true,
    "currency": "HUF",
    "net_total": "150000.00",
    "vat_total": "40500.00",
    "gross_total": "190500.00",
    "payment_status": "UNPAID",
    "paid_amount": "0.00",
    "email_on_finalize": true,
    "customer_emailed_at": null,
    "accountant_emailed_at": null,
    "email_delivery": null,
    "nav": { "status": "PENDING", "operation": "CREATE", "transaction_id": null },
    "pdf_url": "https://mtxszamla.hu/api/v1/invoices/123/pdf",
    "seal_status": "none",
    "sealed_at": null
  },
  "duplicate": false
}
```

**Idempotencia:** azonos `external_reference`-szel a válasz `200` + a meglévő
bizonylat + `"duplicate": true` (a véglegesítés/e-mail nem fut újra).

### Összegek, kerekítés és a pontos bruttó (v1.6, HUF-kerekítés: 0.11.0)

**A számlázó SOHA nem fogad el kész összeget tételszinten.** A `lines[]` alatt a
mennyiség és az EGYSÉGÁR a bemenet; a tétel nettó, ÁFA és bruttó összegét a
számlázó számolja. A `gross_amount`, `net_amount`, `vat_amount` mezők kizárólag
a VÁLASZBAN léteznek — kérésben elküldve figyelmen kívül maradnak (nem hibáznak,
de nem is hatnak). Ha egy sor `product_id`-t hivatkozik ár nélkül, a törzs ára
érvényesül.

**Két áralap választható soronként:**

| Áralap | Mit küld | Hogyan számol a rendszer |
|---|---|---|
| **Nettó alapú** (alapeset) | `net_unit_price` | nettó = mennyiség × nettó egységár, ÁFA = nettó × kulcs, bruttó = nettó + ÁFA — mindhárom kerekítve (half-up) |
| **Bruttó alapú** (v1.6) | `gross_unit_price` | **bruttó = mennyiség × bruttó egységár**, nettó = bruttó / (1 + kulcs) kerekítve, ÁFA = bruttó − nettó |

**Kerekítési pontosság (0.11.0):** HUF-on a tétel nettó, ÁFA és bruttó összege
**egész forint**; devizán 2 tizedes (cent). Az egységár HUF-on is lehet tört
(pl. `25152.38`), csak a tételösszeg kerekül egészre. A válasz összegei
továbbra is 2 tizedes stringek (`"47856.00"`).

A kettő **együtt nem küldhető**: `422`, `errors["lines.0.gross_unit_price"]`.

**A bizonylat bruttó végösszege** (`gross_total`) a kerekített tételösszegek
pontos összege. **Fizetendő** (`payable_total`, 0.11.0): **készpénzes HUF-számlán**
a bruttó 5 Ft-ra kerekül (MNB-séma: 1–2 → le, 3–4 → fel, 6–7 → le, 8–9 → fel),
a különbözet a `rounding_difference` (payable − gross, pl. `"-1.00"`). Minden más
esetben `payable_total = gross_total` és a különbözet `"0.00"`. A sztornó a
láncból örökli (negálja) az alapszámla különbözetét. A NAV-adatszolgáltatásban
a **bruttó** szerepel; a kiegyenlítés, a nyitott egyenleg és a pénztárbizonylat
a **fizetendőhöz** igazodik.

| Példa | `gross_total` | `payable_total` | `rounding_difference` |
|---|---|---|---|
| 37 682 Ft + 27% ÁFA, átutalás | `47856.00` | `47856.00` | `0.00` |
| ugyanez készpénzzel | `47856.00` | `47855.00` | `-1.00` |
| ugyanennek a sztornója | `-47856.00` | `-47855.00` | `1.00` |

**Várt végösszeg (`expected_gross_total`, opcionális, 0.11.0):** ha a kérésben
megadja, mennyi bruttót vár, és a szerver mást számol, a válasz `422`
(`code: "expected-total-mismatch"`), a piszkozat **nem jön létre**, a `computed`
objektum a számolt `net_total`, `vat_total`, `gross_total`, `payable_total`,
`rounding_difference` értéket adja. **A szerver számol, a kliens alkalmazkodik.**

**Hatókör:** az ellenőrzés a **saját tételsoros** létrehozásnál fut (`POST /invoices`,
`/proformas`, `/advance-invoices` `lines[]`-szel). **Nem fut** a díjbekérőből
(`proforma_id`) és az előlegekből (`advance_invoice_ids`) származtatott számlán —
ott a tételek és az összegek a forrás-bizonylatból öröklődnek —, és **nem fut** az
idempotens ismétlésnél sem (azonos `external_reference`: a meglévő bizonylat jön
vissza változatlanul). Ezeken az ágakon a válasz `gross_total`/`payable_total`
mezőjét a kliens maga vesse össze a saját értékével.

#### Mikor kell bruttó alapú tétel?

Ha a vevő egy KEREK bruttó összeget fizetett, és azt kell a bizonylaton
látni. Nettó alapon ez 5%-os ÁFÁ-nál gyakran nem állítható elő: 100 000 Ft
bruttóhoz 95 238,10 Ft nettó → 100 000,01 Ft, 95 238,09 Ft nettó → 99 999,99 Ft.
Bruttó alapon a bizonylat pontosan a fizetett összeget mutatja:

```json
{
  "external_reference": "BOOKING-2026-0912",
  "fulfillment_date": "2026-09-02",
  "lines": [
    {
      "description": "Szálláshely szolgáltatás",
      "quantity": "1",
      "unit": "db",
      "gross_unit_price": "103200.00",
      "vat_rate_code": "5"
    }
  ]
}
```

A válaszban: `gross_total: "103200.00"`, `net_total: "98286.00"`,
`vat_total: "4914.00"`, a soron `price_basis: "GROSS"` és a visszaszámolt
`net_unit_price`. Ugyanez a mező működik a **`POST /invoices`**, a
**`POST /proformas`** és a **`POST /advance-invoices`** végponton is (a
díjbekérőből generált előlegszámla a díjbekérő sorait — így az áralapot is —
örökli, ahogy a sztornó, a helyesbítő és a másolat is).

#### Kedvezmény, kupon — nincs negatív tétel

Normál számlán, díjbekérőn, előleg- és végszámlán az egységár (nettó és bruttó) és
a mennyiség **nem lehet negatív**. Negatív érték kizárólag **sztornón, helyesbítőn és
a végszámla előleg-levonó során** szerepelhet (ezeket a számlázó maga képzi). A
kérés-validáció a negatív egységárat még átengedi, de a véglegesítés
(`finalize=true` vagy `POST /invoices/{id}/finalize`) `422 validation-failed`
hibával elutasítja (`errors["lines.N"]`: „az egységár nem lehet negatív”).

**Kedvezményt egy soron adjon meg:** `quantity: "1"`, `gross_unit_price` = a
kedvezményes teljes bruttó; a kupont és az eredeti árat a tétel megnevezésében vagy
a `notes` mezőben tüntesse fel. Példa: 29 970 Ft-os előfizetés 2 500 Ft-os kuponnal →
egy sor `"description": "Éves előfizetés — kupon: −2 500 Ft"`,
`"gross_unit_price": "27470.00"`.

#### Hibázhat-e emiatt a kérés?

- `net_unit_price` **és** `gross_unit_price` egy soron → `422`.
- Sem ár, sem `product_id` egy soron → `422`.
- Kerekítés miatt önmagában **nincs** hiba és nincs figyelmeztetés: a NAV felé
  a tétel visszaszámolt nettó egységára és a tétel-összegek mennek, amelyek
  egymással konzisztensek.

### Előlegszámla: a két lehetséges út (gyakori félreértés)

Előlegszámlát a `POST /invoices` **nem** állít ki: az `advance_indicator`
sor-mező ott tiltott (`422`), mert a vegyes (előleg + normál tételű) bizonylat
jogilag nem létezik. Két út van, mindkettőhöz **`invoice:advance`** scope kell:

| Helyzet | Végpont | Mikor |
|---|---|---|
| Nincs díjbekérő, az előleg beérkezett | `POST /advance-invoices` (5.14) | pl. a közvetítő előre utal; a `fulfillment_date` a pénz beérkezésének napja (Áfa tv. 59. §) |
| Van díjbekérő, azt kiegyenlítették | `POST /proformas/{id}/advance-invoice` (5.13) | a díjbekérő tételeiből készül az előlegszámla |

A lánc lezárása mindkét ágon a **beszámításos végszámla**:
`POST /invoices` az `advance_invoice_ids` mezővel (5.13). A díjbekérő nem
adóügyi bizonylat, a NAV-ba soha nem kerül.

**Vevő megadása — pontosan egy:** `partner_id` (meglévő partner), `buyer` (inline),
`proforma_id` (számla díjbekérőből, **NORMÁL** típus — külön `invoice:create-from-proforma`
scope), vagy `advance_invoice_ids` (előleg(ek)et beszámító végszámla — külön
`invoice:advance` scope, lásd 5.13). A két utóbbinál a vevő/tételek/fejléc a
forrás-bizonylat(ok)ból öröklődnek; az `advance_invoice_ids` ágon viszont a
`fulfillment_date` KÖTELEZŐ, és a `language` (a számlakép nyelvpárja) megadható —
lásd 5.13, *Számlakép nyelve*.

**Saját tételsoros számla egy korábbi díjbekérő kifizetésével — `settles_proforma_id`.**
Ha a számlát nem a díjbekérő tételeivel, hanem saját vevővel és tételsorral
állítja ki (`partner_id` vagy `buyer` + `lines`), de az egy már kifizetett
díjbekérő végszámlája, adja meg a díjbekérő azonosítóját a `settles_proforma_id`
mezőben. A díjbekérő kiegyenlítése ilyenkor a kiállításkor átkerül a számlára
(a számla fizetett lesz, a pénz nem duplázódik a kimutatásokban). Feltételek:
`finalize: true`; nem adható meg a `proforma_id`, az `advance_invoice_ids` és a
`paid_on_issue` mellett (`422`); az `invoice:create-from-proforma` scope kell
(`403`); a díjbekérő a kulcs cégéé és környezetéé (`404`); a díjbekérő vevője és
pénzneme egyezik a számláéval, és nem érvénytelenített — eltérésnél `409`
(`proforma-pairing-invalid`), és a számla **nem áll ki**. Az ismételt kérés
(azonos `external_reference`) idempotens, második átvezetés nem keletkezik.

> A `buyer.address` felépítését (mind a 12 mező, NAV-megfeleltetés, HU vs. külföldi
> alak) a **6. fejezet** írja le. A helytelenül bontott cím a leggyakoribb integrációs
> hiba — érdemes elolvasni az első számla kiállítása előtt.

**Fejléc-mezők**

#### 5.1/A A kiállítás kelte — a szerver adja

A kelt (`issue_date`) **mindig a kiállítás napja** (Áfa tv. 169. § a): a
számla kibocsátásának kelte a tényleges kibocsátás napja, és a NAV a sorszámok
időrendjét is ehhez méri. Ezért:

- a mezőt **ne küldje** — a piszkozaton a mai nap áll, a véglegesítés
  (`finalize: true` vagy `POST /invoices/{id}/finalize`) a **véglegesítés
  napjára** bélyegzi. Egy ma létrehozott, holnap véglegesített piszkozat
  holnapi keltet kap;
- ha mégis küldi, **kizárólag a mai nap** fogadható el — más dátum `422`
  (`issue_date`, `issue_date_not_today`), a rendszer **nem írja felül
  csendben**, hogy a hívó nyilvántartása ne szakadjon el a számlától;
- a válasz `issue_date` mezője a bélyegzett értéket adja;
- a **teljesítés napja** (`fulfillment_date`) és a **fizetési határidő**
  (`payment_due_date`) továbbra is a hívó adata — a határidő **a keltnél
  korábbi is lehet** (az Áfa tv. 169. §-a a fizetési határidőre nem ír elő
  szabályt), és a rendszer nem igazítja el.

Ugyanez érvényes a díjbekérőre (`POST /proformas`) és az előlegszámlára is.
A `/ping` válasz `issue_date_policy: server_stamped` mezője a szabályt gépi
olvasásra jelzi.

| Mező | Típus / formátum | Kötelező | Megjegyzés |
|---|---|---|---|
| `external_reference` | string, max 100 | **igen** (alap) | idempotencia-kulcs; `API_REQUIRE_EXTERNAL_REFERENCE=false` esetén opcionális |
| `partner_id` / `buyer` / `proforma_id` / `advance_invoice_ids` | — | **pontosan egy** | lásd fent — a két utóbbinál a vevő és a tételek a forrás-bizonylatból öröklődnek (5.13) |
| `issue_date` | `YYYY-MM-DD` | **nem** | **elhagyandó** — a keltet a szerver adja (5.1/A); ha küldi, csak a mai nap fogadható el, más érték `422` |
| `fulfillment_date` | `YYYY-MM-DD` | igen* | teljesítés napja |
| `payment_due_date` | `YYYY-MM-DD` | nem | üresen a partner `default_payment_days` értékéből számítódik; a keltnél **korábbi is lehet** (5.1/A); készpénzes módnál a kiállítás napja. Ha így is üres marad, a véglegesítés (`finalize: true`) normál számlán, végszámlán és díjbekérőn **422** (`errors.payment_due_date`) — kivéve készpénz, `paid_on_issue` vagy nulla fizetendő |
| `payment_method` | enum | nem | `TRANSFER`/`CARD`/`CASH`/`VOUCHER`/`OTHER` — `CASH` csak a mai teljesítéssel és határidővel (169. § validátor); készpénzes **kiegyenlítés** rögzítése az API-n csak egyéni vállalkozónál és adószámos magánszemélynél engedett (5.4, 7.) |
| `currency` | 3 betű, nagybetűs | igen* | pl. `HUF`, `EUR` |
| `exchange_rate` | decimális **string**, max 6 tizedes | nem | csak devizás számlán; üresen véglegesítéskor az MNB-árfolyam töltődik be |
| `language` | `hu` \| `hu-en` | nem | a **számlakép** nyelvpárja (nem az API nyelve); az `advance_invoice_ids` ágon is megadható, és felülírja az előlegtől örökölt értéket |
| `notes` | string, max 5000 | nem | a számlaképre kerülő megjegyzés |
| `payment_notes` | string, max 2000 | nem | a számlakép „Fizetési adatok” blokkjában megjelenő szöveg |
| `settles_proforma_id` | integer | nem | kifizetett díjbekérő, amelynek kiegyenlítése a kiállításkor átkerül erre a saját tételsoros számlára (lásd fent); csak `finalize: true` mellett |
| `paid_on_issue` | bool | nem (alap `false`) | „A számla fizetve” opció: FIZETVE-sáv a számlaképen + véglegesítéskor automatikus kiegyenlítés (kelte = kiállítás napja, forrás `AUTO`). Készpénzes számlán társas cégnél nem rögzül automatikusan (a pénztári nyugtázás zárja), egyéni vállalkozónál és adószámos magánszemélynél igen. Bekapcsolt fizetés-eseménysor mellett a rögzítés a felülettel azonos szabálykészleten megy (5.4); ha ott elutasul (pl. írástiltás: `409 payment-events-not-available`), a számla sem véglegesül, sorszám nem fogy |
| `finalize` | bool | nem (alap `false`) | `true` → azonnali véglegesítés + NAV-adatszolgáltatás |
| `send_email` | bool | nem (alap `false`) | a bizonylat kiállítása UTÁN e-mail megy a vevő címére a tárolt PDF-fel. A flag a **piszkozaton rögzül**, ezért `finalize=false` mellett is megadható: a későbbi `POST /invoices/{id}/finalize` már ebből küld. Vevő-e-mail hiányában a kiállítás nem akad el, a küldés kimarad (naplózott okkal). TESZT üzemmódú bizonylatnál (teszt-kulcs, vagy teszt módú cég) a flag hatástalan: a levél nem megy ki, a válasz `email_on_finalize: false` értéke jelzi — a kérés nem bukik el, de a partner valódi címére nem mehet levél egy nem valódi számlával |
| `email_template_id` | integer | nem | a `send_email` levelének sablonja a cég sablonjai közül (kihagyva: automatikus választás típus és nyelv szerint). Idegen cég sablonja `422` |
| `lines[]` | tömb, 1–200 elem | igen* | lásd lent |

\* `igen*`: a `partner_id` és a `buyer` ágon kötelező; a `proforma_id` és az `advance_invoice_ids` ágon a forrás-bizonylatból öröklődik — kivéve a `fulfillment_date`, amely az `advance_invoice_ids` ágon kötelező (5.13).

**Tétel-mezők (`lines[]`)**

| Mező | Típus | Kötelező | Megjegyzés |
|---|---|---|---|
| `product_id` | integer | nem | a cég terméktörzséből (`GET /products`); ha megadja, a hiányzó mezők **abból töltődnek** |
| `description` | string, max 500 | igen, ha nincs `product_id` | a tétel megnevezése |
| `quantity` | decimális string, max 6 tizedes, > 0 | **igen** | mindig kötelező, termék-hivatkozásnál is |
| `unit` | string, max 50 | igen, ha nincs `product_id` | pl. `db`, `hó`, `óra` |
| `net_unit_price` | decimális string, max 2 tizedes | igen, ha nincs `product_id` és nincs `gross_unit_price` | nettó egységár (nettó alapú sor) |
| `gross_unit_price` | decimális string, max 2 tizedes | — | a `net_unit_price` alternatívája: bruttó alapú sor (lásd *Összegek, kerekítés és a pontos bruttó*); a kettő együtt `422` |
| `vat_rate_code` | string | igen, ha nincs `product_id` és nincs `vat_rate_id` | NAV ÁFA-kód, pl. `27`, `AAM`, `ATK` |
| `vat_rate_id` | integer | — | a `vat_rate_code` alternatívája |
| `is_intermediated_service` | bool | nem | közvetített szolgáltatás jelölés (Számv. tv. 3. § (4) 1.) — elhagyva a hivatkozott termékről öröklődik; a NAV XML-be soronként bekerül, a számlaképen soronkénti felirat |

> **Pénzösszeg mindig string**, soha nem lebegőpontos szám (`"150000.00"`, nem
> `150000.0`) — a JSON float kerekítési hibát vinne a számlába.

**Bankszámla-követelmény véglegesítéskor.** A véglegesítés a bizonylatra
automatikusan a kért `currency` devizájával egyező cégbankszámlát teszi (több
ilyen közül az alapértelmezettet) — más pénznemű számlára soha nem esik vissza.
Ha az adott devizához nincs bankszámla rögzítve a számlázóban, és a bizonylat
**átutalásos (`TRANSFER`), nem nulla összegű**, a `finalize=true` kérés **422**
`validation-failed` hibát ad. Kiállított bizonylat nem keletkezik és **sorszám
nem fogy** — a bizonylat azonban **piszkozatként megmarad**, az
`external_reference`-szel megjelölve. A bankszámla pótlása után az **ugyanazzal
az `external_reference`-szel** ismételt `finalize=true` kérés ezt a piszkozatot
véglegesíti (nem hoz létre duplikátumot):

```json
{
  "type": "https://mtxszamla.hu/api/errors/validation-failed",
  "title": "Unprocessable Content",
  "status": 422,
  "detail": "Nincs EUR pénznemű bankszámla rögzítve. Vegye fel a Beállítások → Bankszámlák menüpontban.",
  "instance": "/api/v1/invoices",
  "code": "validation-failed",
  "request_id": "req_8f3a2c91...",
  "errors": {
    "bank_account": ["Nincs EUR pénznemű bankszámla rögzítve. Vegye fel a Beállítások → Bankszámlák menüpontban."]
  }
}
```

A javítás nem API-oldali: a bankszámlát a mtxszamla felületén (Beállítások →
Bankszámlák) kell felvenni, utána a kérés változatlanul megismételhető. Ugyanez
a szabály érvényes minden véglegesítésre képes végpontra (`POST /proformas`,
`POST /invoices/{id}/finalize`, `POST /proformas/{id}/advance-invoice`);
készpénzes/kártyás/utalványos és nulla fizetendőjű bizonylat mentesül, a
sztornó/helyesbítő pedig az alapszámla bankszámláját örökli.

### Külföldi céges vevő (EU-s és harmadik országbeli) — 2026-10-02

A vevő **illetőségét** a `buyer.address.country_code` dönti el. Nem `HU` országnál:

| Mező | Mikor | Formátum |
|---|---|---|
| `buyer.eu_tax_number` | EU-tagállambeli cég — a fordított adózáshoz (`EUFAD37`) ez kell | `[A-Z]{2}[0-9A-Z]{2,13}` normalizálás után: nagybetű, szóköz/kötőjel/pont nélkül; hiányzó előtagot a `country_code` pótol (GR→EL). Az előtag létező EU-tagállam legyen, `HU`-nál pontosan 8 számjegy követi, belföldi céges vevőnél az utolsó 8 karakter = az adószám törzsszáma, különben `422` |
| `buyer.third_country_tax_id` | harmadik országbeli cég (pl. `US`) | szabad, max. 50 karakter |

- A magyar `8-1-2` / CDV / áfakód ellenőrzés és a NAV-lekérdezés **nem fut**; magyar
  `tax_number` nem kell.
- Egyik azonosító **sem kötelező** az API-ban (visszafelé kompatibilitás: azonosító
  nélküli külföldi cég is számlázható). Ha fordított adózással számláz (`EUFAD37`), a
  közösségi adószámot a hívó rendszer köteles bekérni — érvényességét az 5.8.1 végponttal
  ellenőrizheti.
- **Visszafelé kompatibilitás:** a `tax_number`-ben küldött külföldi szám (pl.
  `"type":"foreign","tax_number":"DE143454214"`) az illetőség szerinti mezőbe kerül, ha az
  üres, és a `tax_number` kiürül. Ha mindkettő jön, az illetőség szerinti mező nyer.
- A `type` lehet `company` vagy a régi `foreign` — egyenértékű.
- A bizonylatra és a NAV-adatszolgáltatásba az illetőség szerinti azonosító kerül
  (EU-s cégnél `communityVatNumber`).
- Partner-egyeztetés külföldi vevőnél: a közösségi adószám egyezése, annak híján
  név + irányítószám + település.
- ÁFA: EU-s cégnek nyújtott szolgáltatásnál a sor `vat_rate_code`-ja `EUFAD37`
  (Áfa tv. 37. §), harmadik országnál `HO` (7.1).

```json
"buyer": {
  "type": "company",
  "name": "Muster GmbH",
  "eu_tax_number": "DE123456789",
  "address": {"country_code": "DE", "postal_code": "10115", "city": "Berlin",
              "address_line1": "Hauptstraße 1"},
  "email": "billing@muster.example"
}
```

### Adószám- és azonosító-ellenőrzés a véglegesítésben (2026-09, v1.3)

Az alábbi szabályok **elutasítják** a bizonylatot a véglegesítéskor. Mindegyik minden
belépési úton érvényes (felület és API egyaránt), és 422-es választ ad a hibás mező
nevével.

> A korábbi „a fizetési határidő nem lehet korábbi a kiállítás keltéjénél” szabály
> **2026-09-11-én megszűnt** (az Áfa tv. 169. §-a a fizetési határidőre nem ír elő
> szabályt): a `payment_due_date` a keltnél korábbi dátum is lehet, és a rendszer nem
> igazítja el. A **készpénzes** fizetési mód külön szabálya változatlan — ott a kelt,
> a teljesítés és a fizetési határidő is a kiállítás napja.

**1. A vevő adószámának ellenőrzőszáma (CDV) helyesnek kell lennie.** A formátum-ellenőrzésen
(`8-1-2`) túl a törzsszám 8. jegyét is vizsgáljuk: annak egyeznie kell az első 7 jegyből
(9, 7, 3, 1, 9, 7, 3 súlyokkal) képzett értékkel. Így a formailag szabályos, de elgépelt
adószám sem kerülhet bizonylatra. Céges vevőnél a `buyer.tax_number` **vagy** a
`buyer.group_member_tax_number` (csoportazonosító szám, áfakód 5) kötelező — a két mező
jelentését lásd a *Csoportos áfaalany vevő* pontnál a partner-végpontok fejezetében. A
`buyer.tax_number`-be küldött 5-ös áfakódú számot a szerver itt is átteszi a
csoport-mezőbe (nem hiba), és a partnertörzsre is oda kerül. Csak csoportazonosítót
közlő vevőnél a NAV-ellenőrzés ALANYA a csoportazonosító szám, a hibamező ilyenkor
`buyer.group_member_tax_number`.

```json
{
  "status": 422,
  "code": "validation-failed",
  "errors": {
    "buyer.tax_number": ["A vevő adószámának ellenőrzőszáma hibás — valószínűleg elgépelt adószám."]
  }
}
```

**2. A kiállító cég saját azonosítóinak (közösségi adószám, cégjegyzékszám) helyesnek kell
lenniük.** Ez NEM a kérés adata: a kiállítót a kulcs azonosítja, a közösségi adószámot
és a cégjegyzékszámot a számlázó a cégprofilból veszi. Ha ott hibás érték maradt
(tipikusan a kezdeti `HU12345678` minta egy más törzsszámú cégnél), **minden**
bizonylat-kiállító kérés (`POST /proformas`, `POST /invoices` `finalize=true`,
`/finalize`, `/advance-invoice`) elutasításra kerül, külön hibakóddal, hogy az integrátor
ne a saját kérésében keresse a hibát:

```json
{
  "status": 422,
  "code": "seller-identifiers-invalid",
  "detail": "A bizonylat nem állítható ki, mert a KIÁLLÍTÓ cég törzsadata hibás — Közösségi (EU) adószám: A közösségi adószám nem egyezik a cég adószámával … A helyes érték: HU12345676. … A javítás helye: Beállítások → Cégadatok …",
  "errors": {
    "seller.eu_tax_number": ["A közösségi adószám nem egyezik a cég adószámával: … A helyes érték: HU12345676. …"]
  },
  "fix": "A hiba nem a kérésben van: a kiállító cég törzsadatát kell javítani a számlázó felületén, Beállítások → Cégadatok. …"
}
```

(A szövegek nyelve az `Accept-Language` fejlécet követi — a fenti magyar változat
`Accept-Language: hu` mellett jön; fejléc nélkül angolul, ugyanezzel a kóddal és
mezőkkel. A `code` és az `errors` kulcsai nyelvfüggetlenek.)

A javítás a számlázó felületén történik (**Beállítások → Cégadatok → Közösségi (EU)
adószám**, magyar cégnél `HU` + az adószám első 8 jegye); mentés után a kérés változatlan
formában újraküldhető. **Élesítés előtt** a `GET /ping` válasz **`seller_ready`** mezőjét
is ellenőrizze (3.1 szakasz): `false` esetén a `seller_issues` mező ugyanezt a hibalistát
adja, még az első elutasított bizonylat előtt.

Mindkét esetben — ahogy a hiányzó bankszámlánál is — **kiállított bizonylat nem
keletkezik és sorszám nem fogy**; a `finalize=true` kéréssel létrehozott
**piszkozat viszont megmarad** az `external_reference`-szel megjelölve. A hibás
adat javítása után (a vevő adószáma a kérésben, a kiállító azonosítói a számlázó
felületén) az ugyanazzal az `external_reference`-szel ismételt kérés ezt a
piszkozatot véglegesíti (4.2).

**Pillanatkép (snapshot) a kiállított bizonylaton.** Véglegesítéskor a
bizonylatra rákerül a bankszámla, az eladó cégadatai (név — a rövid cégnév
elsőbbségével —, cím, adószám, EU-adószám, cégjegyzékszám) és a tételsorok
ÁFA-megjelenítése (százalék, mentességi kód + jogcím). A válaszban visszaadott
bizonylat — és a hozzá tartozó PDF — így mindig a **kiállításkori** adatokat
hordozza; a törzsadatok későbbi módosítása a már kiállított bizonylatokat nem
változtatja meg.

### 5.2 NAV-státusz lekérdezése — `GET /api/v1/invoices/{id}`

Scope: `invoice:read`. Piszkozatnál a válasz `preview_hash` mezőt is ad (a
véglegesítés előnézethez kötése, 4.2); kiállított bizonylaton és a listában ez a
mező nincs. A NAV állapot a **`nav` objektumban** (nem flat mező):

| `nav.status` | Jelentés | Teendő |
|---|---|---|
| `PENDING` / `PROCESSING` | beküldés folyamatban / sorban | polling (10–30 mp, majd ritkítva) |
| `DONE` | NAV befogadta | kész (figyelmeztetéssel is DONE lehet) |
| `ERROR` / `ABORTED` | a NAV elutasította | üzemeltetői beavatkozás; javítás a mtxszamla felületén |

### 5.3 Díjbekérő

```
GET   /api/v1/proformas                 (proforma:read)
POST  /api/v1/proformas                 (proforma:create) — mezők a számláéval azonosak
GET   /api/v1/proformas/{id}            (proforma:read)
PATCH /api/v1/proformas/{id}/paid       (proforma:mark-paid)
POST  /api/v1/proformas/{id}/storno     (proforma:storno) — érvénytelenítés
```

A `PATCH /paid` kérése:

```json
{ "payment_received_at": "2026-07-20", "payment_method": "TRANSFER", "amount": "190500.00", "external_reference": "SHOP-PAY-2026-004512" }
```

Válasz `data` (a kiegyenlítés) + `meta`: `{duplicate, overpaid, warning,
invoice_payment_status, invoice_paid_amount}`. **Készpénz (`CASH`) csak egyéni
vállalkozónál és adószámos magánszemélynél fogadott** (7.); társas cégnél `422`.
A díjbekérő nem adóügyi bizonylat — NAV-adatszolgáltatás nincs. Számla és díjbekérő
AZONOS `external_reference`-szel is létrehozható (külön bizonylat-fajta).

**Díjbekérő érvénytelenítés — `POST /api/v1/proformas/{id}/storno`** (scope:
`proforma:storno`). Mivel a díjbekérő nem adóügyi bizonylat, sztornó okirat
**nem** készül: a díjbekérő `stornoed_at` jelölést kap, és kikerül a nyitott
követelések közül. Válasz: `200` + a frissített díjbekérő (`is_stornoed=true`).
A hívás **nem idempotens** — ismételt hívás `409`-et (`conflict`) ad, ami
"már érvénytelenítve"-ként kezelhető. `409` továbbá, ha a díjbekérő piszkozat,
már készült belőle bizonylat (előleg-/végszámla vagy piszkozat), vagy már van
rá rögzített kiegyenlítés. Érvénytelenített díjbekérőre a `PATCH /paid` és a
`POST /invoices` (`proforma_id`) is `409`-et ad — vagyis a tipikus bérbeadási
folyamatban a díjbekérőt a fizetés beérkezése ELŐTT lehet visszavonni (pl.
lemondott foglalás), utána már csak a belőle készült számla sztornózható.

**Innen három út vezet tovább.** Ha a szolgáltatást a fizetés UTÁN teljesíti
(előleg-konstrukció), az 5.13 szerinti **előlegszámla → beszámításos végszámla**
lánc a helyes. Ha a fizetés a teljesítés után érkezett, és nincs előleg, akkor a
`POST /invoices` + `proforma_id` ág (5.1) ad **előleg-levonás NÉLKÜLI** végszámlát.
Ha pedig a pénz **díjbekérő nélkül** érkezett (pl. a közvetítő előre utal), a
díjbekérős lánc kihagyható: a **közvetlen előlegszámla**
(`POST /advance-invoices`, 5.14) a helyes út.

### 5.4 Kiegyenlítés számlára — `POST /api/v1/invoices/{id}/payments`

Scope: **`payment:create`**. Ezzel jelölhető egy már kiállított (véglegesített)
számla **kiegyenlítettnek** — pl. a bankkártyás fizetés visszaigazolása után a
számla „Fizetett" (`PAID`) állapotba kerül.

> **A `POST /invoices` létrehozó payloadban nincs „fizetett" állapotmező**
> (nincs `paid`, `payment_status`, `settled_at` stb.). Három eset van: szokásos
> kiállításnál a számla `UNPAID` állapotban jön létre, és a kiegyenlítést ez a
> **külön hívás** rögzíti; a `paid_on_issue: true` opcióval kiállított számla
> véglegesítéskor automatikus kiegyenlítést kap (FIZETVE-sáv, 5.1); a nulla
> fizetendőjű végszámla pedig a kiállítás pillanatában `PAID` (5.13) — ezekre
> nem kell külön hívás.

Kérés (`CARD` = bankkártya; `CASH` csak egyéni vállalkozónál és adószámos
magánszemélynél — társas cégnél `TRANSFER`/`CARD`/`VOUCHER`/`OTHER`, lásd 7.):

```json
{
  "paid_at": "2026-07-21",
  "amount": "190500.00",
  "method": "CARD",
  "currency": "HUF",
  "external_reference": "PAYPROVIDER-TX-0001"
}
```

Mezők: `paid_at` (Y-m-d, kötelező), `amount` (decimális string, kötelező, > 0),
`method` (kötelező enum), `currency` (opcionális, alap: a számla devizája — egyeznie
kell), `external_reference` (opcionális, **idempotencia-kulcs**, max 191 kar.).

Válasz: `data` (a rögzített kiegyenlítés) + `meta`:
`{duplicate, overpaid, warning, invoice_payment_status, invoice_paid_amount}`.
A `meta.invoice_payment_status` a rögzítés utáni számla-állapot
(`UNPAID → PARTIAL → PAID → OVERPAID`, automatikus). Új kiegyenlítés: `201`;
azonos `external_reference` ismételt beküldése **nem duplikál** → `200` +
`meta.duplicate=true` (a már rögzített kiegyenlítés tér vissza). Részfizetés is
rögzíthető (több hívással); a túlfizetés megengedett, `meta.overpaid=true` jelzéssel.

**Egyéni vállalkozó és adószámos magánszemély cégnél, bekapcsolt
fizetés-eseménysor mellett (0.30.0)** a rögzítés a webes felülettel azonos
szabálykészleten megy, és a sor bekerül a bevételi keret
nyilvántartásába:

- a túlfizetés csak `"confirm_overpayment": true` mellett rögzül; nélküle
  `422 validation-failed`, a hiba az `errors.confirm_overpayment` mezőn;
- ugyanazzal az `external_reference`-szel küldött, **eltérő tartalmú** ismétlés
  `409 payment-request-conflict` (azonos tartalommal továbbra is `200` +
  `meta.duplicate=true`);
- ha a cég fizetés-eseménysora írástiltás alatt áll,
  `409 payment-events-not-available`;
- a `CASH` fizetési mód elfogadott: a kiegyenlítés pénztárbizonylat nélkül rögzül
  (ezeknél a cégformáknál házipénztár vezetése nem kötelező);
- a kiállításkori kiegyenlítés (`paid_on_issue`, előlegszámla `mark_paid`) is ezen
  a szabálykészleten rögzül (0.33.0 óta; korábban a `mark_paid` itt `422` volt).

Kikapcsolt fizetés-eseménysornál és más cégformánál a régi út fut (mint a webes
felületen): a `confirm_overpayment` mezőt a szerver figyelmen kívül hagyja, a
viselkedés változatlan. A díjbekérő kiegyenlítésére (`PATCH /proformas/{id}/paid`)
ugyanezek a szabályok érvényesek.

**Mihez viszonyít az állapot (0.11.0):** a számla **fizetendőjéhez**
(`payable_total`), nem a bruttóhoz. A két érték csak készpénzes HUF-számlán
tér el (5 Ft-os kerekítés); kártyás, átutalásos, utalványos és devizás számlán
egyenlő. A teljes kiegyenlítéshez az `amount` = a számla `payable_total`-ja.

**Bankkártyás „fizetett" számla — a teljes minta:**

```
1) POST /api/v1/invoices            (invoice:create, finalize=true)  → 201, id
2) POST /api/v1/invoices/{id}/payments  (payment:create, method=CARD, amount = payable_total)
   → meta.invoice_payment_status = "PAID"
3) GET  /api/v1/invoices/{id}       (invoice:read)  → NAV-státusz lekérdezése
```

### 5.5 Számla sztornó — `POST /api/v1/invoices/{id}/storno`

Scope: **`invoice:create`** (a sztornószámla kiállítása is „create"). **Nincs
kérés-payload** (indok nem szükséges). Sztornószámlát készít (minden tétel
ellentétes előjellel, az eredetire hivatkozva) és **azonnal véglegesíti**; a NAV
`STORNO` adatszolgáltatás automatikusan indul, az eredeti számla „SZTORNÓZOTT"
állapotba kerül. Válasz: **`201`** + a véglegesített sztornószámla a `data`
alatt. `404`: kereszt-cég / -kapcsolat / -környezet, vagy nem létező id. `409`
(`conflict`): piszkozat vagy már sztornózott számla. Egy számla csak **egyszer**
sztornózható.

A sztornószámla az **eredeti számla API-kapcsolatát örökli**: a kapcsolat-kötött
kulcs a saját számlájáról készült sztornót ugyanúgy lekérdezheti
(`GET /invoices/{id}`, lista `?type=STORNO`) és a PDF-jét letöltheti, mint az
eredetit; más kapcsolat kulcsának `404`. (2026-10-06-ig a sztornó kapcsolat nélkül
született, és a kiállító kulcs `404`-et kapott rá — a meglévő sztornókat a
`2026_10_16_100000` migráció pótolta.)

> **Díjbekérő sztornó** ↔ **számla sztornó** — a kettő KÜLÖN végpont:
> a díjbekérő nem adóügyi bizonylat, arra a `POST /proformas/{id}/storno`
> (scope `proforma:storno`, egyszerű érvénytelenítés, ellenbizonylat nélkül,
> `200`) való — lásd 5.3. Ha a díjbekérőből már **számla** készült, a
> díjbekérő már nem érvényteleníthető (`409`); ilyenkor a belőle készült
> **számlát** kell ezen a végponton sztornózni.

### 5.6 PDF — `GET /api/v1/invoices/{id}/pdf`

Scope: `invoice:read`. A **véglegesítéskor tárolt** PDF-et streameli
(`application/pdf`); piszkozatra vagy hiányzó PDF-re `404`. (Díjbekérőhöz külön
PDF-végpont nincs.)

**Elektronikus bélyegző (additív, 0.23.0).** Ha a cégnél be van kapcsolva az
elektronikus bélyegzés, a számla PDF-je a kiállítás után, a háttérben bélyegzőt
kap (általában másodpercek alatt). A válasz `X-Seal-Status` fejléce mutatja, melyik
példány jött: `sealed` — a bélyegzett példány; `pending` — a bélyegzés még tart, a
válasz az **eredeti** PDF; `none` — a számla nem kap bélyegzőt; `failed`,
`released_unsealed` — a bélyegzés nem készült el, az eredeti PDF a kimenő
példány. Ha a kliens a bélyegzett példányt akarja továbbítani, `pending` esetén
várja meg az `invoice.sealed` webhookot (8. fejezet), vagy kérdezze le újra a
`seal_status` mezőt. A meglévő integrációk viselkedése nem változik: a végpont
ugyanazon a címen, ugyanabban a formában válaszol.

### 5.7 Listázás és keresés — `GET /api/v1/invoices`

```
GET /api/v1/invoices?external_reference=SHOP-PAY-2026-004512
GET /api/v1/invoices?issued_from=2026-07-01&issued_to=2026-07-31&type=NORMAL&page=2
```

Szűrők: `type, payment_status, partner_id, invoice_number, external_reference,
issued_from, issued_to, finalized, per_page, page`. A kapcsolat-kötött kulcs
kizárólag a **saját kapcsolata** bizonylatait látja, a kulcs effektív környezetében.

**Három hatókör.** A kulcs egy **céghez** kötött: a partnerek és a termékek a
cégen belül minden kapcsolatnak közösek. A **kapcsolat** a bizonylatokra szűkít:
a kapcsolat-kötött kulcs a saját kapcsolatával létrehozott bizonylatokat látja és
kezeli (lekérdezés, PDF, sztornó, kiegyenlítés, származtatás); kulcscsere
(rotáció) után az új kulcs ugyanazt a kapcsolatot folytatja, a korábbi
bizonylatok elérhetők maradnak. A régi, kapcsolat nélküli kulcs cégszinten lát.
A **környezet** (teszt / éles) a harmadik szűrő: a másik környezet bizonylata
„nem létezik" (`404`). Az idempotencia névtere: cég + környezet + bizonylatfajta
(`proforma` / `advance` / `invoice`) + `external_reference` — a kapcsolat **nem**
része, ezért egy referenciát a cégen belül csak egyszer szabad kiadni.

### 5.8 Adószám-ellenőrzés — `GET /api/v1/taxpayers/{taxNumber}`

Scope: `taxpayer:query`. NAV queryTaxpayer proxy (cache-elt). Érvényesre
`{"data":{"valid":true, "name":..., "address":{...}, "addresses":[...]}}`,
érvénytelenre `{"data":{"valid":false, "tax_number":"..."}}`. NAV-üzemzavar → `503`
(`taxpayer-lookup-failed`) — átmeneti, később újrapróbálható. Ha a számlázó fiókban
**nincs beállítva NAV lekérdező-kulcs** → `409` (`taxpayer-not-configured`) — ez NEM
átmeneti: újrapróbálni felesleges, a rendszer üzemeltetőjének kell jelezni.

> **Adatforrás**: a cégadat publikus adat, és **mindig a NAV ÉLES nyilvántartásából**
> jön — teszt (`mtx_test_`) tokennel is. A NAV teszt-környezet cégadat-adatbázisa
> elavult pillanatkép, azt a rendszer nem használja; a teszt/éles szétválasztás a
> bizonylat-műveletekre vonatkozik, nem erre a read-only lekérdezésre.

### 5.8.1 EU közösségi adószám ellenőrzése — `GET /api/v1/vat-numbers/{countryCode}/{vatNumber}`

Scope: `taxpayer:query` (ugyanaz, mint a NAV-os lekérdezésé). Az Európai Bizottság
VIES-szolgáltatásának cache-elt proxyja: egy EU-tagállambeli (külföldi) céges vevő
közösségi adószámának érvényessége, és — ahol a tagállam kiadja — a bejegyzett név és
cím. Az országkód a `countryCode` útvonal-elemben megy (ISO, a görög `GR` és `EL` is
elfogadott), a szám előtagja elhagyható (`DE/123456789` és `DE/DE123456789` egyenértékű;
szóköz, kötőjel, pont megengedett).

```json
{"data": {"valid": true, "country_code": "DE", "vat_number": "DE123456789",
          "name": "Muster GmbH", "address": "Hauptstr. 1, 10115 Berlin",
          "request_date": "2026-10-02+02:00"}}
```

- Jól formázott, de nem létező szám → `200` `{"data":{"valid":false, ...}}` — nem hiba,
  a hívó dönt a folytatásról.
- Nem EU-tagállami országkód vagy hibás formátum → `422` (`vat-number-invalid`).
- A VIES vagy a tagállami nyilvántartás nem elérhető → `503` (`vat-number-lookup-failed`) —
  átmeneti, később újrapróbálható. Egyes tagállamok a nevet/címet nem adják ki: ilyenkor
  `name`/`address` `null`.

> A kapott `vat_number` (országprefixes alak) mehet közvetlenül a számla
> `buyer.eu_tax_number` mezőjébe (5.1, *Külföldi céges vevő*).

### 5.9 MNB árfolyam — `GET /api/v1/exchange-rates/{currency}?date=YYYY-MM-DD`

Scope: `exchange-rate:read`. A `rate_date` a tényleges publikálási nap (hétvégén az
utolsó korábbi árfolyam).

### 5.10 Partnertörzs — `/api/v1/partners`

```
GET   /api/v1/partners            (partner:read)    listázás / keresés
POST  /api/v1/partners            (partner:write)   létrehozás
PATCH /api/v1/partners/{id}       (partner:update)  részleges módosítás
```

**Mikor érdemes használni a partnervégpontokat?** Nem minden integrációban
kellenek. Ha a `POST /invoices`-ban inline `buyer` objektumot küld, a számlázó
**magától megkeresi vagy létrehozza** a partnert (partner-egyeztetés, lent). A
partnervégpontok akkor kellenek, ha a saját felületén vevőválasztót kínál, vagy
tárolja a `partner_id`-t.

**`GET /partners`** — szűrők: `tax_number` (kötőjellel és anélkül is talál,
prefix-egyezés), `search` (névrészlet), `is_active`, `per_page` (max 100), `page`.
Tipikus használat számlázás előtt: „van-e már partner ezzel az adószámmal".
A lista **a kulcs cégére** szűkül (más cég partnere nem létezik a kulcs számára),
de a cégen belül **nem** szűkül a saját kapcsolatra: a felületen vagy másik
integráció által felvett partnerek is látszanak (a `GET /invoices` ezzel szemben
kapcsolat-szűrt).

**`POST /partners`** — kötelező: `type` (`COMPANY` \| `PRIVATE_PERSON`;
a `FOREIGN` **deprecated** — a szerver `COMPANY`-ként tárolja, a külföldiséget
az `address.country_code` hordozza; a számla `buyer.type` kisbetűs írásmódját
is elfogadja), `name`. **Belföldi** (`country_code` = `HU` vagy hiányzik)
`COMPANY`-nál az **adószám VAGY a csoportazonosító szám** kötelező (8-1-2
formátum, kötőjel opcionális) — külföldi cégnél egyik sem (ott az
`eu_tax_number` / `third_country_tax_id` a helye).
`PRIVATE_PERSON`-nál a beküldött adószám-mezőket (`tax_number`,
`group_member_tax_number`, `eu_tax_number`, `third_country_tax_id`) a szerver
**csendben `null`-ozza** (nem 422) — magánszemélynek nincs adószáma, és
magánszemélyről a NAV felé adat nem mehet ki. A cím a
**6. fejezet** szerinti 12 mező — megadható beágyazott `address` objektumként
(ajánlott, ez egyezik a számla `buyer.address` alakjával) vagy lapos, legfelső szintű
mezőkként (régi alak, továbbra is működik).

További mezők: `short_name` (**bejegyzett rövidített név — ha kitöltött, EZ jelenik
meg a számlán és a NAV-adatszolgáltatásban**), `contact_name` (kapcsolattartó neve —
a bizonylat-e-mail megszólítása cég vevőnél; üresen a cég neve),
`group_member_tax_number` (csoportazonosító szám — lásd a következő pontot),
`eu_tax_number` (közösségi adószám — a számla `buyer.eu_tax_number` mezőjével
azonos ellenőrzés: formátum, létező tagállam, `HU` + 8 számjegy, belföldi cégnél a
törzsszám-egyezés az adószámmal; hibás értékre `422`, normalizálva tárolódik),
`third_country_tax_id`, `email`, `phone`, `bank_account`, `notes`,
`is_active`, valamint a számla-alapértelmezések: `default_payment_method`,
`default_payment_days`, `default_language`, `default_currency`.

**`email`** — formailag helyes cím, amelynek domainje létezik és levelet fogadhat
(MX, ennek hiányában A/AAAA rekord). Elgépelt domainre (pl. `vevo@pelda.h`) a válasz
`422` (`email`, a számla-végpont vevőadatában `buyer.email` mezőhiba). A `send_email`
levele mindig a partnertörzs **aktuális** címére megy; ha a partnernek nincs címe, a
bizonylaton rögzített címre.

**`bank_account`** — a partner számlaszáma, belföldi (16/24 jegy) vagy IBAN alakban.
Az API a tagolást (kötőjel, szóköz) levágja és nagybetűsítve tárolja, de az
**ellenőrzőszámot nem kényszeríti**: hibás szám nem ad 422-t (a meglévő integrációk
védelmében). A felületen ugyanez a mező ellenőrzőszám-hibánál nem menthető, és a
számlázó a helyes belföldi számból az IBAN-t, a bankot és a SWIFT-kódot magától
származtatja — az integrátornak elég a belföldi számot küldenie.

```json
POST /api/v1/partners
{
  "type": "COMPANY",
  "name": "Példa Ingatlan Korlátolt Felelősségű Társaság",
  "short_name": "Példa Ingatlan Kft.",
  "tax_number": "12345676-2-06",
  "address": {
    "country_code": "HU",
    "postal_code": "1132",
    "city": "Budapest",
    "street_name": "Váci",
    "public_place_category": "út",
    "number": "20",
    "building": "A",
    "floor": "3",
    "door": "4"
  },
  "email": "penzugy@example.hu",
  "default_payment_days": 8
}
```

#### Csoportos áfaalany vevő — a két adószám-mező

A csoportos adóalanyiságban a csoport tagjai önálló cégek, de az áfa szempontjából
EGY adóalanyt képeznek. Ezért két szám létezik, és a rendszer két külön mezőben tárolja:

| Mező | Mit tárol | Áfakód (9. jegy) | Példa |
|---|---|---|---|
| `tax_number` | a partner **saját** adószáma | 1, 2, 3 vagy **4** (4 = csoporttag, 3 = megszűnt eva) | `12345676-4-06` |
| `group_member_tax_number` | a **csoportazonosító** szám (a csoport mint adóalany) | kötelezően **5** | `12345683-5-06` |

> A `group_member_tax_number` mezőnév a NAV `groupMemberTaxNumber` elemét követi,
> de **a mező a CSOPORT számát tárolja**, nem a tagét — a tag saját száma a
> `tax_number`. A mezőt a NAV adószám-lekérdezés `vatGroupMembership` válaszmezője
> is ezzel a tartalommal tölti.

Szabályok:

- **`tax_number` nullable**: a csoportos adóalany vevő gyakran CSAK a csoportazonosító
  számot közli, és ez jogilag teljes vevőadat (Áfa tv. 169. § d) dc)) — ilyenkor a
  `tax_number` üresen marad.
- **Belföldi (`country_code` = `HU` vagy hiányzik) `COMPANY`-nál a kettő közül
  legalább az egyik kötelező.** Ha egyik sem érkezik, a válasz `422`, a hiba a
  `tax_number` mezőn: *„Belföldi céges partnernél az adószám (tax_number) vagy a
  csoportazonosító szám (group_member_tax_number) megadása kötelező."*
- **Az 5-ös áfakódú számot a `tax_number`-ben SEM utasítjuk el**: a szerver
  automatikusan a `group_member_tax_number` mezőbe teszi, a `tax_number`-t pedig
  `null`-ra állítja. A válaszban (és a `GET /partners` listán) már a végleges
  elhelyezés látszik — a meglévő integrációknak nem kell átállniuk.
- **A `group_member_tax_number` nem egyedi**: egy csoport több tagja, és több, csak
  csoportazonosítót közlő partner is ugyanezt a számot viseli. A `tax_number`
  egyedisége (cégen belül) változatlan.
- **Belföldinél mindkét mezőn teljes ellenőrzés fut**: formátum, ellenőrző számjegy
  (CDV), megyekód (02–44) és áfakód. Külföldi (nem `HU`) partnernél a magyar
  adószám-ellenőrzés nem fut.
- **A számla útján a csoportazonosító is NAV-ellenőrzött**: ha az inline vevő csak
  csoportazonosítót közöl, a bizonylat létrehozása előtt arra fut a
  `queryTaxpayer` (a csoport törzsszámával). Nem létező szám esetén a válasz `422`,
  `invalid-tax-number` kóddal, a hibamező pedig `buyer.group_member_tax_number`.
  NAV-üzemzavar itt sem blokkol (üzemzavar-elv): a bizonylat létrejön.
- `PATCH`-nél a feltétel csak akkor él, ha a kérés a `type`, `country_code`,
  `tax_number` vagy `group_member_tax_number` mezők valamelyikét küldi — egy
  cím-javító kérés a törzsben lévő hiányos, régi rekordon sem bukik el. A nem
  küldött mező értéke a tárolt rekordból számít (tehát a `tax_number` önmagában
  is frissíthető, ha a csoportszám már mentve van).

```json
POST /api/v1/partners
{
  "type": "COMPANY",
  "name": "Csoportos Vevő Kft.",
  "tax_number": "12345683-5-06",
  "address": { "country_code": "HU", "postal_code": "1111", "city": "Budapest" }
}
```

A fenti kérés válaszában:

```json
{
  "data": {
    "tax_number": null,
    "group_member_tax_number": "12345683-5-06"
  }
}
```

**`PATCH /partners/{id}`** — csak a küldött mezők változnak, a többi érintetlen
marad (tipikus használat: a végfelhasználó az Ön alkalmazásának felületén javítja a címét).
A cím itt is megadható `address` objektumként. **A már kiállított bizonylatokat nem
érinti**: azok a véglegesítéskor befagyasztott adatokat tartalmazzák. Idegen cég
partnerére `404`, hiányzó `partner:update` engedélyre `403 ability-missing`.

**Válasz (mindhárom végponton)** — a partner a `data` alatt, a címmel **kétféle
alakban**: a kanonikus `address` objektumban, és a régi lapos mezőkben
(`country_code`, `postal_code`, `city`, `street_name`, `public_place_category`,
`number`) visszafelé kompatibilitás miatt. **Új integráció az `address` objektumot
használja** — a lapos mezők nem tartalmazzák az épület/emelet/ajtó és a külföldi
címsor adatokat.

**Partner-egyeztetés (dedup) — mi történik inline `buyer` küldésekor:** adószámos vevőnél a normalizált
(kötőjel nélküli) adószám alapján, adószám nélkülinél pontos `name` + `postal_code`
+ `city` egyezéssel keres a számlázó a cég partnerei közt. A **csak
csoportazonosítót** közlő vevő ez utóbbi úton egyeztet: a csoportszám önmagában
nem azonosít egyetlen partnerrekordot (a csoport több tagja ugyanazt a számot
viseli), ezért a név + irányítószám + település egyezés dönt. Találatnál a törzs
**frissül** a beküldött adatokkal, különben új partner jön létre. A frissítés
mezőnkénti: a **beküldött** mezők felülírják a tároltat, a be nem küldöttek
érintetlenek maradnak. Ez a törzsfrissítés az `invoice:create` (illetve
`proforma:create`) jog része — nem igényel `partner:update` engedélyt, és az
adat a partnertörzsbe ÉS a bizonylatra is bekerül; a `partner:update` a külön
`PATCH /partners/{id}` végponthoz kell. Ezért érdemes a címet mindig helyesen bontva küldeni — egy
rosszul bontott `street_name` felülírja a felületen gondosan rögzített értéket.

### 5.11 Terméktörzs — `GET /api/v1/products`

Scope: `product:read`. Szűrők: `search` (magyar + angol névre), `sku`, `is_active`,
`per_page`, `page`. A visszakapott `id` a számlasor `product_id` mezőjébe megy —
ekkor a megnevezés, egység, egységár és ÁFA-kulcs a törzsből töltődik (a `quantity`
akkor is kötelező).
### 5.12 Online fizetés (SimplePay fizetési link) — `online_payment` mező

Scope: **`payment_link:create`** (a bizonylat-létrehozó scope MELLETT). A
`POST /api/v1/invoices` és `POST /api/v1/proformas` végpontok opcionális
`online_payment` blokkja a véglegesített bizonylathoz publikus fizetési
linket hoz létre (mtxszamla /pay oldal, SimplePay-fizetéssel).

> ⚠️ **Az online fizetés opcionális szolgáltatás, amely kikapcsolható.**
> Kikapcsolt állapotban az `online_payment.enabled: true` kérés **422**
> hibát ad (`online_payment.enabled` kulcson), és **a bizonylat sem jön
> létre** — a hívó tehát nyugodtan újraküldheti a kérést az `online_payment`
> blokk nélkül. Az elérhetőséget hívás előtt a `GET /api/v1/ping` végpont
> **`online_payment_available`** mezője adja meg (lásd 3.1); érdemes rá
> feltételt építeni, ne a hibára.
>
> Az `online_payment` blokk három állapota: **elhagyva** vagy **`enabled: false`**
> → nem készül fizetési link, a szolgáltatás állapota közömbös;
> **`enabled: true`** → a link elkészül, kikapcsolt szolgáltatásnál viszont `422`.
> A blokk többi mezője csak `enabled: true` mellett hat.

```json
{
  "partner_id": 12,
  "external_reference": "SHOP-2026-0042",
  "finalize": true,
  "online_payment": {
    "enabled": true,
    "allow_rtp": true,
    "allow_card": true,
    "allow_szep": false,
    "bank_account_number": "12345678-12345678"
  },
  "lines": [ { "description": "Bérleti díj", "quantity": "1", "unit": "hó",
               "net_unit_price": "10000.00", "vat_rate_code": "27" } ]
}
```

| Mező | Kötelező | Leírás |
|---|---|---|
| `enabled` | igen (a blokkhoz) | Csak `finalize=true` mellett fogadható el — különben **422** (`online_payment.enabled`). |
| `allow_rtp` | nem (default: true) | Fizetési kérelem (RTP) a partner bankjába. Feltétele: HUF bizonylat + rögzített partner-bankszámlaszám. Nem-teljesülés **NEM hiba** → a link RTP nélkül jön létre, `warnings`-szal. |
| `allow_card` | nem (default: true) | Bankkártyás fizetés (SimplePay fizetőoldal: kártya / qvik / Google Pay). |
| `allow_szep` | nem (default: false) | OTP SZÉP kártya. Feltételei: cégszintű SZÉP-engedély + SZÉP-elfogadóhely + MINDEN tétel SZÉP-fizethető — sérülés esetén **422** a hibás tételek felsorolásával. |
| `bank_account_number` | nem | A partner számlaszáma (GIRO 16/24 vagy IBAN) — csak ÜRES partner-törzsbe mentődik, meglévőt nem ír felül. |

**Válasz** (a bizonylat-objektum mellett, `payment_link` kulcson):

```json
{
  "payment_link": {
    "url": "https://mtxszamla.hu/pay/abcdefabcdef...",
    "expires_at": "2026-08-21T23:59:59+02:00",
    "rtp": "sent",
    "warnings": []
  }
}
```

- `rtp`: `sent` (a kérelem kiküldése folyamatban) vagy `not_available`.
- **A linket a rendszer NEM küldi ki**: sem e-mailben, sem emlékeztetőben, és a
  számlaképen sincs fizetési QR. A `url` eljuttatása a vevőhöz a hívó rendszer
  feladata. (A `send_email: true` bizonylat-levél a PDF-et küldi, fizetési link
  nélkül.)
- A link lejárata: fizetési határidő + 10 nap. A link mindig a teljes bruttó
  összegre szól (részfizetés nincs).
- **Idempotencia:** azonos `external_reference`-ű ismételt kérés a MEGLÉVŐ
  linket adja vissza (nem hoz létre újat).
- **Teszt/éles szeparáció:** `mtx_test_` kulcs kizárólag sandbox
  SimplePay-elfogadóhelyet használhat — ha a cégnek nincs a környezethez
  elfogadóhelye, a válasz **422**.
- Hiányzó `payment_link:create` scope → **403** (`code: ability-missing`).
- Sikeres fizetéskor a rendszer `payment_link.paid` webhookot küld (lásd
  a webhook-szekciót), a bizonylat kiegyenlítése pedig a szokásos
  `invoice.paid` webhookot is kiváltja.

**`payment_link.paid` webhook payload** (HMAC-SHA256 aláírás, a meglévő
webhook-infra fejléceivel — `X-Mtx-Signature`, `X-Mtx-Timestamp`,
`X-Mtx-Event`, `X-Mtx-Delivery`):

```json
{
  "event": "payment_link.paid",
  "occurred_at": "2026-08-03T16:20:00+02:00",
  "data": {
    "invoice_id": 42,
    "invoice_number": "DBK-2026/00042",
    "invoice_type": "PROFORMA",
    "external_reference": "SHOP-2026-0042",
    "amount": "12700.00",
    "currency": "HUF",
    "method": "rtp",
    "simplepay_transaction_id": "504111222",
    "paid_at": "2026-08-03T16:19:58+02:00"
  }
}
```

### 5.13 Előlegszámla és beszámításos végszámla (részletfizetés)

```
POST /api/v1/proformas/{id}/advance-invoice   (invoice:advance)
POST /api/v1/invoices  { "advance_invoice_ids": [...] }   (invoice:advance)
```

Áfa tv. 59. §: teljesítés ELŐTTI fizetésnél előlegszámla kötelező, a teljesítéskor
pedig végszámla készül, amely az előleget beszámítja. **Részletfizetésnél egy
ügylethez több díjbekérő és több előlegszámla tartozik — a végszámla mindegyiket
beszámítja**, és teljes fedezetnél a fizetendő nulla.

#### A teljes lánc (szálláshely-példa: foglaló + hátralék)

```
1.  POST /proformas                       → díjbekérő #1 (foglaló, tiszta szállásdíj)
2.  PATCH /proformas/{1}/paid             → a foglaló beérkezett
3.  POST /proformas/{1}/advance-invoice   → ELŐLEGSZÁMLA #1
       { "external_reference": "SHOP-ADV-4512-1",
         "fulfillment_date": "2026-07-20",   ← a pénz tényleges beérkezése
         "finalize": true, "mark_paid": true, "payment_method": "TRANSFER" }

4-6. ugyanez a hátralékra          → díjbekérő #2, ELŐLEGSZÁMLA #2

7.  POST /invoices                        → VÉGSZÁMLA, fizetendő 0
       { "external_reference": "SHOP-INV-4512",
         "advance_invoice_ids": [<adv1>, <adv2>],
         "fulfillment_date": "2026-09-13",   ← a KIJELENTKEZÉS napja
         "language": "hu-en",                ← az ÜGYFÉL nyelve (ajánlott mindig küldeni)
         "finalize": true }
```

#### Amit tudni kell

| | |
|---|---|
| **Feltételek** | A díjbekérő legyen **véglegesített és nem érvénytelenített** (különben `409`); a kiegyenlítettsége nem feltétel — a `PATCH /paid` dátuma a `fulfillment_date` alapértéke, ha a kérés nem küldi. Ha a díjbekérőt csak részben fizették ki, az előlegszámla a **ténylegesen beérkezett összegről** szóljon (5.14, *Részelőleg*); részletfizetéshez részletenként külön díjbekérő és külön előlegszámla a tiszta út (fent). |
| **`finalize` alapértéke `false`** | Az előlegszámla és a végszámla is NAV-adatszolgáltatás-köteles — a véglegesítéstől nincs visszaút, csak sztornó. A piszkozat előbb ellenőrizhető, majd `POST /invoices/{id}/finalize`. |
| **Teljesítési dátumok** | Előlegszámla: a pénz **tényleges** beérkezésének napja (ez lesz a fizetési határidő is). Végszámla: a szolgáltatás befejezése (pl. kijelentkezés) — az `advance_invoice_ids` ágon **kötelező**, mert a forrás-bizonylatokból nem vezethető le. |
| **Számlakép nyelve** | A végszámla többi fejléc-mezője (pénznem, fizetési mód, megjegyzés, árfolyam, határidő) a **legkorábban véglegesített** előlegszámlából öröklődik, és megadásuk `422` (`api.invoice.inherited_from_advances`). A `language` (`hu` \| `hu-en`) **kivétel**: megadva felülírja az örökölt nyelvpárt, elhagyva az előlegé marad. Ajánlott mindig az ügyfél nyelvét küldeni — az örökölt érték csak akkor helyes, ha minden előleg is azon a nyelven készült. Érvénytelen érték: `422` (`errors.language`). |
| **A tételeket nem kell újraküldeni** | Az ügyleti sorok az előlegek mögötti díjbekérők **unióját** viszik, díjbekérőnként egyszer; a levonó sorok előlegenként keletkeznek. Így nem térhet el attól, ami a díjbekérőn szerepel. |
| **Nulla fizetendő** | Teljes fedezetnél a végösszeg ÉS minden ÁFA-kulcs egyenlege nulla, a bizonylat pedig a kiállítás pillanatában `PAID` — nem lóg kifizetetlenként a listákban. |
| **`mark_paid`** | Kiegyenlítettre jelölés a kiállítással egy menetben (csak `finalize: true` mellett). Ettől lesz kitöltve a `paid_at`, amit a NAV `advancePaymentDate` elsődleges forrásként használ. Fix, idempotens referencia — ismételt hívás nem duplikál. |
| **Adoptálás** | Ha a díjbekérőhöz már tartozik előlegszámla-piszkozat (pl. a SimplePay-fizetés automatikája hozta létre), a végpont AZT veszi át — nem készít másodikat. |
| **Kliens-tesztmód** | Mindkét végpont `403` (`draft-only-mode`): a díjbekérő véglegesíthetősége nem oldja fel a számlaszármaztatás korlátozását. |

#### Idempotencia — `external_reference` névterek

| Bizonylat | `external_kind` |
|---|---|
| díjbekérő | `proforma` |
| **előlegszámla** | **`advance`** |
| minden számla (normál, díjbekérőből, előlegekből) | `invoice` |

Ugyanaz a referencia mindhárom fajtán használható; egy fajtán belül nem. A hívónak
tehát nem kell prefix-konvenciót kitalálnia: a részlet-szintű kulcs (`…-4512-1`)
elfér a díjbekérőn és az előlegszámlán is.

#### Hibák

| HTTP | Mikor |
|---|---|
| `403` | hiányzó `invoice:advance` scope; kliens-tesztmódú kulcs |
| `404` | a díjbekérő/előlegszámla más cégé, más környezeté vagy más kapcsolaté — **részleges találatnál is** |
| `409` | a forrás nem véglegesített, sztornózott, vagy az előleget **már beszámította** egy korábbi végszámla; heterogén lista (eltérő partner/deviza/üzemmód) |
| `422` | `proforma_id` és `advance_invoice_ids` együtt; hiányzó `fulfillment_date`; `mark_paid` `finalize` nélkül; `mark_paid` fizetési mód nélkül — sem a kérésben, sem a díjbekérőn nincs `payment_method` (`errors.payment_method`, a bizonylat piszkozat marad, sorszám nem fogy); átutalásos, nem nulla fizetendőjű bizonylathoz nincs deviza-egyező bankszámla (`errors.bank_account`, lásd 5.1) |

> **`lines.*.advance_indicator` a `POST /invoices`-ban: explicit `422`.**
> Előleg-tétel a sima számla-létrehozó payloadban nem jelölhető — előlegszámlát
> kizárólag a díjbekérős út (fent) vagy a közvetlen `POST /advance-invoices`
> végpont (5.14) állít ki, és vegyes (előleg + normál tételű) bizonylat sehol
> nem lehetséges.

#### Válasz-mezők

- `data.email_on_finalize` — a bizonylaton rögzített e-mail-szándék.
- `data.customer_emailed_at` / `data.accountant_emailed_at` — az utolsó SIKERES
  vevői, illetve könyvelői levél időbélyege (`null`, amíg nem ment ki). A küldés
  aszinkron: közvetlenül a válasz után még `null` lehet.
- `data.email_delivery` — a legutóbbi elküldött vevői levél kézbesítése: `status`
  (`submitted` | `untracked` | `deferred` | `delivered` | `bounced` | `stale`),
  `delivered_at`, `opened_at`, `acknowledged_at`. `null`, ha nincs követési adat. A
  `delivered` a címzett levelezőszerverének átvételét jelenti, a spam-mappát nem zárja ki;
  az `untracked` a cég saját SMTP-jén küldött levél.
- `data.seal_status` — az elektronikus bélyegző állapota (0.23.0, additív):
  `none` | `pending` | `sealed` | `failed` | `released_unsealed`; `data.sealed_at` —
  a bélyegzés ideje (`null`, amíg nincs bélyegző). `sealed` esetén a `pdf_url` a
  bélyegzett példányt adja (5.6).
- `data.advance_invoice_ids` — mely előlegszámlákat számította be a végszámla
  (a `related_invoice_id` csak az elsőre mutat).
- `data.lines[].advance_source_invoice_id` — soronként, melyik előleg levonása.

### 5.14 Közvetlen előlegszámla — `POST /api/v1/advance-invoices`

Scope: **`invoice:advance`**. Előlegszámla **díjbekérő nélkül**, amikor az
előleg már beérkezett — tipikusan a közvetítős szálláshely-folyamat: a
szallas.hu a foglalás díját **előre átutalja**, a vendég napok múlva érkezik,
kijelentkezéskor végszámla zárja az ügyletet.

```json
POST /api/v1/advance-invoices
{
  "external_reference": "SZALLAS-ADV-12345",
  "partner_id": 42,
  "fulfillment_date": "2026-08-30",
  "lines": [
    {
      "description": "Szállásdíj — foglalás 12345",
      "quantity": "1",
      "unit": "db",
      "net_unit_price": "76190.48",
      "vat_rate_code": "5"
    }
  ],
  "finalize": true,
  "mark_paid": true,
  "payment_method": "TRANSFER"
}
```

#### Amit tudni kell

| | |
|---|---|
| **Mezőkészlet** | A `POST /invoices` mezői (vevő: `partner_id` VAGY inline `buyer`), DE a `lines` és a `fulfillment_date` itt **kötelező**, és **tiltott** (`422`): `paid_on_issue`, `online_payment`, `proforma_id`, `advance_invoice_ids`. |
| **`fulfillment_date`** | A pénz **tényleges beérkezésének** napja (Áfa tv. 59. § — az előlegnél az átvétel a teljesítés), nem a majdani szolgáltatásnyújtásé. |
| **Idempotencia** | Ugyanaz az `external_kind = 'advance'` névtér, mint a díjbekérős úton (5.13) — azonos referenciával a két út SEM hoz létre két előlegszámlát; ismételt hívás → `200` + `duplicate: true`. |
| **`mark_paid`** | Kiegyenlítettre jelölés a kiállítással egy menetben (csak `finalize: true` mellett, `payment_method`-dal). Ettől lesz kitöltve a `paid_at`, amit a NAV `advancePaymentDate` elsődleges forrásként használ. Minden cégformán kérhető; egyéni vállalkozónál és adószámos magánszemélynél bekapcsolt fizetés-eseménysor mellett a felülettel azonos szabálykészleten rögzül (5.4) — ha ott elutasul, az előlegszámla sem véglegesül, sorszám nem fogy. |
| **`finalize` alapértéke `false`** | Az előlegszámla NAV-adatszolgáltatás-köteles — a piszkozat előbb ellenőrizhető, majd `POST /invoices/{id}/finalize`. |
| **Készpénz** | `CASH` társas cégnél tiltott (`422`, `errors.payment_method`) — ahhoz pénztárbizonylat-pár kell (webes felület). Egyéni vállalkozónál és adószámos magánszemélynél elfogadott, a kiegyenlítés pénztárbizonylat nélkül rögzül. |
| **Sor-elnevezés (ajánlott)** | A sor a **szolgáltatást** nevezze meg, ne az „előleg" szót (a bizonylattípus úgyis jelöli): pl. `"Szállásdíj — foglalás 12345"`. A végszámla ügyleti tételei az előlegről másolódnak, ezért a jó megnevezés ott is megjelenik. |
| **Végszámla** | `POST /invoices` + `advance_invoice_ids` (5.13). Díjbekérő híján az ügyleti tételek az **előlegszámláról** másolódnak; teljes fedezetnél a fizetendő nulla — ez a helyes eredmény. |
| **Részelőleg** | Ha az előleg az ellenértéknek csak egy része, az előlegszámla a ténylegesen beérkezett összegről szól — a belőle készülő **végszámlát** viszont `finalize: false`-szal (piszkozatként) hozza létre, és a webes szerkesztőben írja át az ügyleti tételeket a **teljes értékre** a véglegesítés előtt; az API-n a végszámla tételei nem írhatók át. |

#### Hibák

| HTTP | Mikor |
|---|---|
| `403` | hiányzó `invoice:advance` scope |
| `422` | hiányzó `lines` / `fulfillment_date`; tiltott mező a payloadban (`paid_on_issue`, `online_payment`, `proforma_id`, `advance_invoice_ids`); `CASH` fizetési mód társas cégnél; `mark_paid` `finalize` nélkül; Áfa tv. 169. § tartalmi hiba véglegesítéskor |

### 5.15 Más programban kiállított számla helyesbítése és sztornója, külső előlegszámla beszámítása

A NAV-ból letöltött, más számlázóprogramban kiállított kimenő számlákhoz API-n keresztül is készíthető helyesbítő és sztornó számla. Ezek a **külső számlák** (`external-invoices`).

**Feltételek és működés**

- Csak éles kulccsal, éles környezetű cégnél használható. TESZT kulccsal a lista üres, az egyedi lekérés eredménye `404`.
- Csak normál kategóriájú, forintban kiállított alapszámla módosítható.
- A számlalánc (az alapszámla és az eddigi módosító okiratok) adatai a NAV-ból származnak (`queryInvoiceChainDigest`). A módosítási sorszámot és a tételsorszámok eltolását a rendszer a kiállításkor rögzíti.
- A `POST /invoices/{id}/finalize` végpont külső alapszámlához tartozó piszkozat esetén kiállítás előtt újra lekéri a számlaláncot a NAV-ból. Ha a NAV nem érhető el, a válasz `422 external-chain`; a bizonylat nem kap sorszámot.

  Ha a számlalánc a piszkozat létrehozása óta új okirattal bővült, a válasz `409 external-chain-changed`: a kiállítás leáll, a bizonylat nem kap sorszámot, és a számlalánc adatai frissülnek. Sztornó piszkozatnál a rendszer a tételeket is az új lánc szerint állítja össze.

  Ellenőrizze a piszkozatot (helyesbítőnél a különbözetet is), majd hívja újra a véglegesítési végpontot. Ha a számlalánc adatai 15 percnél régebbiek, a kiállítás nem lehetséges (`409 modification-rule`, szabálykód: `EXT-02`).
- Egy számlalánchoz legfeljebb 1000 módosító okirat tartozhat (`EXT-05`).
- A másik számlázóprogram nem értesül az itt kiállított okiratról. Az okirat a NAV-ban az alapszámla láncához kapcsolódik, de a másik program nyilvántartásában nem jelenik meg.

**Végpontok**

| Végpont | Scope | Művelet |
|---|---|---|
| `GET /external-invoices` | `invoice:read` | Külső számlák listája; szűrők: `invoice_number`, `from`, `to` (kelt); legfeljebb 50 elem. |
| `GET /external-invoices/{id}` | `invoice:read` | Egy külső számla lekérése a tételekkel (`lines`, `lines_available`), NAV-hívás nélkül. A tételek a kiválasztott okirathoz tartoznak, nem a számlalánc hatályos állapotát mutatják. Ha csak kivonatszintű adat érhető el, `lines = null`, `lines_available = false`. Más céghez tartozó számla vagy tesztkulcs esetén `404`. |
| `POST /external-invoices/{id}/corrections` | `invoice:create` | Helyesbítő piszkozat létrehozása külső alapszámlához. |
| `POST /external-invoices/{id}/storno` | `invoice:create` | Sztornó piszkozat létrehozása és kiállítása egy hívásban. |
| `POST /external-invoices/final-drafts` | `invoice:create` | Végszámlapiszkozat létrehozása külső előlegszámlák beszámításával. |
| `POST /invoices/{id}/corrections` | `invoice:create` | Helyesbítő piszkozat létrehozása az MTX Számlában kiállított számlához. |

Ha az `{id}` módosító okirathoz tartozik, a rendszer a számlalánc alapszámlájára irányítja a műveletet.

**Helyesbítő piszkozat** (`…/corrections`)

A kérés mezői megegyeznek az MTX Számlában kiállított számlához tartozó helyesbítő piszkozat mezőivel. Kötelező az `external_reference` (idempotenciakulcs a helyesbítők saját névterében) és a `lines` (1–200, különbözetet tartalmazó tétel; a `quantity` előjeles, nem nulla).

Elhagyható fejlécmezők: `modification_reason`, `expected_gross_total`, `fulfillment_date`, `payment_due_date`, `payment_method`, `exchange_rate`, `language`, `notes`, `payment_notes`.

Külső alapszámla esetén megadható a `partner_id`, ha a vevő nem azonosítható a NAV-adatokból. MTX-ben kiállított alapszámlánál ez a mező tiltott; külső alapszámlánál az `original_line_id` tiltott.

Válasz: `201` + `data` (+ `duplicate`, `draft_only`). Azonos referenciával és tartalommal megismételt kérés esetén `200`, `duplicate: true`.

A kiállítás a `POST /invoices/{id}/finalize` végponton történik. Kliens-tesztmódú kulccsal a piszkozat létrehozható, de a finalize-végpont nem engedi a kiállítást.

**Sztornó** (`…/storno`)

Nincs kötelező mező; a `modification_reason` és a `partner_id` megadása opcionális. A sztornó számla az alapszámla és a számlalánc minden hatályos módosító okirata összes tételét ellentétes előjellel tartalmazza, így a számlalánc együttes értéke nulla lesz.

Ha a lánc valamelyik módosító okirata tételmódosítást (MODIFY) tartalmaz, a sztornó automatikus elkészítése nem lehetséges (`EXT-07`).

Válasz: `201` + a véglegesített okirat. Kliens-tesztmódú kulccsal `403 draft-only-mode`.

**Végszámla külső előlegszámlák beszámításával** (`final-drafts`)

Kötelező mező az `external_invoice_ids` (1–10 különböző azonosító); opcionális a `partner_id` és a `fulfillment_date`. Az előlegszámla minden tételének előlegtételként kell szerepelnie.

Egy végszámlán csak azonos vevőnek, azonos pénznemben kiállított előlegszámlák számíthatók be. Az MTX-ben és más programban kiállított előlegszámlák nem használhatók együtt ugyanazon a végszámlán.

Csak normál kategóriájú, forintos, tételmódosítás nélküli számlalánchoz tartozó külső előlegszámla számítható be. Sztornózott előlegszámla nem számítható be; helyesbített előlegszámla esetén a módosításokkal együtt számított összeg vonódik le.

Az MTX Számlában ugyanaz az előlegszámla nem számítható be kétszer. A rendszer nem tiltja meg a másik programban már beszámított előleg újabb beszámítását. A válasz `warnings` tömbje figyelmeztet, ha a NAV-ból letöltött adatok között másik külső számla már hivatkozik az előlegszámlára.

Válasz: `201` + `data`, `warnings`, `draft_only`.

A piszkozat sikeres létrehozása nem jelenti a beszámítás végleges igazolását: a kiállításkor (`POST /invoices/{id}/finalize`) a rendszer a NAV-ból újra lekérdezi a beszámított előlegszámlák láncát. Ha az előlegszámlát közben sztornózták, vagy megváltozott a levonandó összeg, a kiállítás `422 external-chain` hibával leáll, a bizonylat nem kap sorszámot; ilyenkor hozza létre újra a végszámla piszkozatát.

**Az Invoice új external_base mezője**

Külső alapszámlához tartozó helyesbítő és sztornó számlán a mező objektumot tartalmaz: `invoice_number`, `issue_date`, `external_invoice_id`. Minden más bizonylaton értéke `null`.

**Hibák**

| HTTP | code | Ok |
|---|---|---|
| 422 | `external-chain` | A számlalánc nem kérhető le vagy nem használható, például mert a NAV nem érhető el, az alapszámlát még nem töltötték le, a környezet nem éles, a tétel nem vehető át, a számla nem előlegszámla, vagy eltér a vevő, illetve a pénznem. A `detail` mező lokalizált hibaüzenetet tartalmaz. Átmeneti NAV-hiba esetén próbálja újra később. |
| 409 | `external-chain-changed` | A számlalánc a piszkozat létrehozása óta új okirattal bővült a NAV-ban. A kiállítás leállt, a bizonylat nem kapott sorszámot. A számlalánc adatai frissültek; sztornó piszkozatnál a tételek is. A piszkozat ellenőrzése után a véglegesítési végpont újra hívható. |
| 409 | `modification-rule` | A módosítás nem felel meg a számlázási szabályoknak. Az `errors.rules` tartalmazza a tiltást okozó szabályok kódjait (például `EXT-02`: elavult számlaláncadatok; `EXT-05`: 1000 módosítás; `EXT-08`: az alapszámla előlegszámla; `EXT-11`: sztornózáskor a számlalánc előlegtételt tartalmaz; `EXT-09`: egy korábban kiállított okirat még nem szerepel a NAV-ból lekért láncban — ez az ismételt sztornóhívás válasza is). |
| 404 | `not-found` | Más céghez vagy környezethez tartozó, illetve nem létező számla. |
| 403 | `draft-only-mode` | Kliens-tesztmódú kulccsal hívták a sztornóvégpontot. |
| 422 | `validation-failed` | Érvénytelen bemeneti adatok. |

---

## 6. Címstruktúra (MTX ↔ NAV)

A cím ugyanazzal a **12 mezős** struktúrával működik a számla inline vevőjén
(`buyer.address`) és a partnertörzsön (`address`) — a két helyen beküldött cím így
soha nem tér el egymástól. A mezőnevek és hosszkorlátok a NAV Online Számla XSD
(`invoiceBase.xsd`) `DetailedAddressType` / `SimpleAddressType` típusait követik.

| Mező | NAV elem | Max | Leírás |
|---|---|---|---|
| `country_code` | `countryCode` | 2 | ISO 3166-1 alpha-2, **nagybetűs** (kisbetűset elfogadunk és nagybetűsítünk); ismeretlen kódra `422`. Üresen `HU`. |
| `postal_code` | `postalCode` | 10 | Irányítószám |
| `city` | `city` | 255 | Település |
| `street_name` | `streetName` | 255 | Közterület **neve**, jelleg nélkül |
| `public_place_category` | `publicPlaceCategory` | 50 | Közterület **jellege**: `utca`, `út`, `tér`, `körút`… |
| `number` | `number` | 50 | Házszám |
| `building` | `building` | 50 | Épület |
| `staircase` | `staircase` | 50 | Lépcsőház |
| `floor` | `floor` | 50 | Emelet |
| `door` | `door` | 50 | Ajtó |
| `address_line1` | `additionalAddressDetail` | 255 | **Külföldi** cím 1. sora (utca + házszám egyben) |
| `address_line2` | `additionalAddressDetail` | 255 | **Külföldi** cím 2. sora |

A számlán kötelező mezők (`postal_code`, `city`) az inline `buyer`-nél kötelezők; a
partner-végponton minden címmező opcionális, mert a cím teljességét a számla
**véglegesítésekor** ellenőrzi a rendszer (Áfa tv. 169. §).

### 6.1 Két alak: belföldi bontott vs. külföldi kétsoros

A számlázó a NAV felé **automatikusan** választ a két címforma közül:

| Feltétel | NAV kimenet |
|---|---|
| `country_code = HU` **és** `street_name` **és** `public_place_category` kitöltött | `detailedAddress` (bontott, `building`/`staircase`/`floor`/`door` mezőkkel) |
| külföldi cím (`country_code ≠ HU`) | `simpleAddress` + `additionalAddressDetail` |

**Belföldi cím — így helyes:**

```json
{ "country_code": "HU", "postal_code": "6720", "city": "Szeged",
  "street_name": "Kárász", "public_place_category": "utca", "number": "1" }
```

**Így NEM:** a közterület jellege („utca", „út", „tér") a `street_name`-be írva —

```json
{ "street_name": "Kárász u. 1.", "number": null }
```

Belföldi címnél a közterület neve **és** jellege a **véglegesítés feltétele**:
hiányos bontással a partner menthető és piszkozat készíthető, de a `finalize=true`
kérés `422 validation-failed` választ ad, a hibás címmezőt megnevezve. A
partnertörzsbe ráadásul rossz bontású adat kerül, ami a partner-egyeztetést is
elrontja. **Bontsa külön mezőkre a címet** a saját rendszerében, mielőtt beküldi.
A `simpleAddress` ág a külföldi címeké.

**Külföldi cím — a két sor a NAV `additionalAddressDetail` elemébe kerül összefűzve
(255 karakteren vágva):**

```json
{ "country_code": "DE", "postal_code": "10115", "city": "Berlin",
  "address_line1": "Invalidenstraße 43", "address_line2": "2. OG" }
```

### 6.2 Amire figyelni kell

- **Irányítószám**: a NAV mintája `[A-Z0-9][A-Z0-9\s\-]{1,8}[A-Z0-9]` (3–10 karakter,
  nagybetűs). Ha az érték ennek nem felel meg, a NAV-adatszolgáltatásban `0000`
  megy ki (a beküldött érték a számlaképen és a törzsben megmarad).
- **Hosszkorlát**: a fenti maximumok felett `422 validation-failed` a válasz — a
  hosszabb értéket nem csonkítjuk némán. Egyetlen kivétel: a külföldi cím két
  sora a NAV `additionalAddressDetail` elemébe összefűzve kerül, és ott 255
  karakterre vágódik (6.1).
- **Nem támogatott NAV-elemek**: `region` (tartomány) és `lotNumber` (helyrajzi
  szám) — ezek jelenleg nem küldhetők be.
- **A véglegesített számla címe befagy**: a bizonylat a kiállításkori partneradatot
  őrzi. A partnertörzs későbbi javítása (`PATCH /partners/{id}`) a korábbi
  számlákra nem hat vissza — ez jogszabályi követelmény, nem hiba.

---

## 7. Limitek, lapozás, enumok

**Kérés-limit**: **kapcsolatonként** — a rotációs lánc kulcsaira együtt —
alapértelmezés **60 kérés / perc**; a kapcsolat egyedi limitje a felületen
felülírhatja. Túllépésnél `429 rate-limited` + `Retry-After` fejléc.
Sikertelen hitelesítésre külön védelem él: 10 hibás kísérlet / 10 perc egy IP-ről
→ **30 perc IP-blokk** (szintén `429`) és riasztás a cég adminjainak.

**Gépi kiállítás védelmei (0.13.0–0.14.0):** a kiállítási korlát, a bruttó-sáv, az
automatikus felfüggesztés, a vészfék, a partner-engedélylista, a forrás-ellenőrzés és a
kiállítás előtti jóváhagyás **kizárólag az MCP-szerveren** fut (MCP leírás 7.1); a
beállításuk is csak MCP-kulcson érhető el. A REST API-n ezek nem érvényesek, a REST-kérések viselkedése nem
változott — AI-ügynöknek ezért MCP-kulcsot adjon, ne REST-kulcsot.

**Lapozás** — minden lista azonos borítékot ad:

```json
{ "data": [ … ], "links": { "first": "…", "last": "…", "prev": null, "next": "…" },
  "meta": { "current_page": 1, "per_page": 15, "total": 42, "last_page": 3 } }
```

`per_page` alap 15, maximum 100.

**Enumok** (a kliens ezekre validáljon):

| Mező | Értékek |
|---|---|
| `payment_method` (számla, díjbekérő) | `TRANSFER`, `CARD`, `CASH`, `VOUCHER`, `OTHER` — `CASH` csak a kiállítás napjával egyező teljesítéssel és határidővel (5.1) |
| `payment_method` (előlegszámla, 5.13–5.14; díjbekérő kiegyenlítése, 5.3) / `method` (kiegyenlítés, 5.4) | `TRANSFER`, `CARD`, `VOUCHER`, `OTHER`; `CASH` csak egyéni vállalkozónál és adószámos magánszemélynél (pénztárbizonylat nélkül rögzül) — társas cégnél **tiltott** (`422`) |
| `payment_status` | `UNPAID`, `PARTIAL`, `PAID`, `OVERPAID` |
| `nav.status` | `PENDING`, `PROCESSING`, `DONE`, `ABORTED`, `ERROR` |
| `language` | `hu`, `hu-en` |
| `type` (bizonylat) | `DRAFT` (piszkozat), `PROFORMA`, `ADVANCE`, `NORMAL`, `FINAL`, `STORNO`, `CORRECTION` (helyesbítő) — a NAV műveletkód (`CREATE` / `STORNO` / `MODIFY`) ettől külön, a `nav.operation` mezőben |
| `buyer.type` (számla) | `company`, `private_person` (`foreign` **deprecated** — cégként tárolódik) |
| `type` (partner) | `COMPANY`, `PRIVATE_PERSON` (`FOREIGN` **deprecated** — `COMPANY`-ként tárolódik) |

> A partner- és a számla-végpont a vevőtípusnál **mindkét írásmódot elfogadja**; a
> válaszban a partner mindig nagybetűs alakot ad vissza. A `foreign`/`FOREIGN`
> értéket a szerver visszafelé kompatibilitásból elfogadja, de `COMPANY`-ként
> tárolja — a külföldiséget az ország-kód dönti el (EU-tagállam → közösségi
> adószám, egyéb → külföldi adóazonosító a NAV-adatszolgáltatásban).

**Jogosultságok (scope-ok)** — a kulcshoz a kapcsolat beállításánál rendelt engedélyek:

| Scope | Mire jogosít |
|---|---|
| `invoice:create` | számla létrehozása, véglegesítése, sztornója (5.1, 5.5); inline `buyer` esetén a partnertörzs egyeztetése is |
| `invoice:read` | számla lekérdezése, listázása, PDF (5.2, 5.6, 5.7) |
| `invoice:create-from-proforma` | számla díjbekérőből, NORMÁL típus (`proforma_id`, 5.1) |
| `invoice:advance` | előlegszámla és beszámításos végszámla (5.13, 5.14) |
| `payment:create` | kiegyenlítés rögzítése számlára (5.4) |
| `proforma:create` / `proforma:read` / `proforma:mark-paid` / `proforma:storno` | díjbekérő létrehozása, lekérdezése, kiegyenlítettre jelölése, érvénytelenítése (5.3) |
| `partner:read` / `partner:write` / `partner:update` | partner keresése, létrehozása, részleges módosítása (5.10) |
| `product:read` | terméktörzs listázása (5.11) |
| `exchange-rate:read` | MNB-árfolyam (5.9) |
| `taxpayer:query` | adószám-ellenőrzés (5.8) |
| `payment_link:create` | online fizetési link a bizonylathoz (5.12) — a létrehozó scope MELLETT |

**Indulás előtt**: a `GET /ping` `abilities` tömbjéből a kliens ellenőrizze, hogy
megkapta-e a szükséges scope-okat — így a hiányzó engedély indulásnál kiderül, nem
az első éles számlánál.

### 7.1 ÁFA-kódok (`vat_rate_code`) — teljes lista és választási szabály

A számla-sor `vat_rate_code` mezője a NAV szerinti ÁFA-esetet hordozza. **Százalékos
kulcsnál** a rendszer számol áfát; **mentességi / hatályon kívüli kódnál** a sor
áfája 0, a nettó = bruttó, és a NAV XML-be a megfelelő
`vatExemption` / `vatOutOfScope` / `vatDomesticReverseCharge` elem kerül.

| Kód | Eset | NAV XML |
|---|---|---|
| `27` / `18` / `5` / `0` | Belföldi százalékos kulcsok | `vatPercentage` |
| `AAM` | Alanyi adómentes | `vatExemption` |
| `TAM` | Tárgyi adómentes (közérdekű / speciális jellegű) | `vatExemption` |
| `FAD` | **Belföldi** fordított adózás | `vatDomesticReverseCharge` |
| `EUFAD37` | **EU-s fordított adózás — szolgáltatás** (Áfa tv. 37. §) | `vatOutOfScope` |
| `EUFADE` | EU-s fordított adózás egyéb esete | `vatOutOfScope` |
| `EUE` | EU-s, **nem** fordított adózású ügylet | `vatOutOfScope` |
| `KBAET` | **EU-s adómentes termékértékesítés** (89. §) | `vatExemption` |
| `KBAUK` | EU-s adómentes új közlekedési eszköz | `vatExemption` |
| `EAM` | **Termékexport harmadik országba** (98–109. §) | `vatExemption` |
| `HO` | **Harmadik országban teljesített ügylet — szolgáltatás** | `vatOutOfScope` |
| `NAM` | Adómentes egyéb nemzetközi ügylet (110–118. §) | `vatExemption` |
| `ATK` | Áfa **tárgyi hatályán kívüli** ügylet (pl. kártérítés, kötbér) | `vatOutOfScope` |

**Választási szabály** — a vevő illetősége és az ügylet tárgya dönt:

| | Termék | Szolgáltatás |
|---|---|---|
| **Belföldi vevő** | `27`/`18`/`5`/`0`, vagy `FAD` fordított adózásnál | ugyanaz |
| **EU-s adóalany** | `KBAET` (közösségi adómentes értékesítés) | **`EUFAD37`** (fordított adózás) |
| **EU-s magánszemély** | belföldi kulcs (`27` stb.), távértékesítési szabályok szerint | belföldi kulcs |
| **Harmadik ország** | **`EAM`** (termékexport) | **`HO`** (nem belföldi teljesítési hely) |

> ⚠️ Gyakori hiba: az **`ATK` nem export-kód**. Az az áfa tárgyi hatályán kívüli
> ügyleteké (kártérítés, kötbér, bizonyos támogatások). Harmadik országba nyújtott
> szolgáltatásra `HO`, termékexportra `EAM` a helyes.

**A vevő-oldal is számít**: mentességi és fordított adózású kódnál a `buyer` blokkban
a helyes ország-kódot, EU-s ügyletnél pedig a **közösségi adószámot** is meg kell adni
— enélkül a NAV elutasíthatja az adatszolgáltatást (a bizonylat létrejön, de a
`nav.status` `ERROR`/`ABORTED` lesz).

Az érvényes kódok listája a számlázó felületén (Törzsek → ÁFA-kulcsok)
tekinthető meg; ismeretlen kód `422 validation-failed`.

---

## 8. Kimenő webhookok

A számlázó a **cég** webhook-végpontjára eseményeket küld. Események:
`invoice.finalized` (a bizonylat véglegesült — ez még **nem** a NAV befogadása),
`invoice.paid` (a számla teljesen kiegyenlítve), `nav.error` (a NAV elutasította
az adatszolgáltatást), `payment_link.paid` (online fizetés beérkezett, 5.12),
`invoice.email_bounced` (a vevői levél végleg visszapattant; `data`: `invoice_id`,
`invoice_number`, `type`, `partner_name`, `email_log_id`, `bounced_at`),
`invoice.email_opened` (a vevő levelenként először nyitotta meg a megtekintő linket;
`data`: ugyanezek, `opened_at`-tel), `invoice.sealed` (a számla PDF-je elektronikus
bélyegzőt kapott, a PDF-végpont mostantól a bélyegzett példányt adja; `data`:
`invoice_id`, `invoice_number`, `seal_status`, `sealed_at`, `sealed_sha256` — 0.23.0).
Az utóbbi hármat csak az a végpont kapja, amelyik feliratkozik rájuk; a meglévő
feliratkozások nem változnak.
**A sikeres NAV-befogadásról nincs esemény:** azt továbbra is a
`GET /invoices/{id}` `nav.status` mezőjéből kell ellenőrizni (5.2) — a webhook a
lekérdezést a hibaágon váltja ki, a sikeres ágon nem.

> A webhook-végpont (URL, feliratkozott események, HMAC-titok) jelenleg **nem a
> felületről állítható be** — igényét az üzemeltetőnek kell jelezni. A titok
> egyszer, a beállításkor kerül át; API-válaszban és naplóban soha nem jelenik meg.

A kérés `POST`, `application/json`, egységes borítékkal:

```json
{
  "event": "invoice.finalized",
  "occurred_at": "2026-07-30T10:15:00+02:00",
  "data": {
    "invoice_id": 123,
    "invoice_number": "MTX-2026/00123",
    "type": "NORMAL",
    "partner_name": "Példa Ingatlan Kft.",
    "currency": "HUF",
    "gross_total": "190500.00",
    "finalized_at": "2026-07-30T10:14:58+02:00"
  }
}
```

Fejlécek és aláírás-ellenőrzés:

| Fejléc | Tartalom |
|---|---|
| `X-Mtx-Signature` | HMAC-SHA256 hex, a **`"<timestamp>.<nyers törzs>"`** sztring felett |
| `X-Mtx-Timestamp` | Unix timestamp — ez megy az aláírandó sztringbe (replay-védelem) |
| `X-Mtx-Event` | Az esemény neve |
| `X-Mtx-Delivery` | Kézbesítés-azonosító (UUID) — idempotencia-kulcsnak is jó |

```php
// Fogadó oldal — a NYERS törzsből, időzítés-független összehasonlítással
$expected = hash_hmac('sha256', $request->header('X-Mtx-Timestamp').'.'.$request->getContent(), $secret);
abort_unless(hash_equals($expected, (string) $request->header('X-Mtx-Signature')), 401);
```

A törzset **ne alakítsa újra JSON-szöveggé** az ellenőrzés előtt — az aláírást a
nyers kéréstörzs felett kell számolni —, és a timestamp frissességét is nézze meg
(pl. ±5 perc). A végpont adjon gyors `2xx`-et, a feldolgozás menjen sorba (queue).
Sikertelen kézbesítésnél a számlázó **összesen 5 kísérletet** tesz (az első után
4 ismétlés, 30 s / 2 p / 10 p / 30 p várakozással, 10 mp timeouttal), ezért a
kezelés legyen **idempotens**. Az ismétlés kulcsa az **`X-Mtx-Delivery`**:
ugyanannak a kézbesítésnek minden ismétlése ugyanazt az azonosítót viseli; az
`event` + `data.invoice_id` páros erre nem alkalmas, mert ugyanahhoz a
számlához később új, azonos nevű esemény is tartozhat — új azonosítóval.

Az eseményadatok (`data`) mezőit az `openapi.yaml` `webhooks` szekciója
eseményenként, prózában sorolja fel — a séma szintjén az adat általános objektum;
a fenti példa az `invoice.finalized` eseményé.

---


### 8.1 Kézbesítés-biztonság és napló (v1.6)

- A számlázó a webhook URL-t kézbesítés előtt ellenőrzi (csak publikus http(s)
  cél), és a kapcsolatot **az ellenőrzött IP-címhez köti** (a DNS-t nem oldja
  fel újra a kérés előtt) — a fogadó oldalon a DNS nem mutathat közben belső
  címre. Átirányítást (3xx) a számlázó nem követ.
- A kézbesítési napló csak az esemény azonosítóit tárolja (bizonylat-azonosító,
  sorszám, típus, státusz, összeg, pénznem); a fogadó válaszának törzse csak
  sikertelen kézbesítésnél, legfeljebb 200 karakterig marad meg. A naplók 90 nap
  után törlődnek. A **teljes payloadot a fogadó rendszernek kell megőriznie**, ha
  szüksége van rá.

## 9. Hibakezelés (RFC 7807 problem+json)

Minden hiba `application/problem+json`, **gépi `code` mezővel**:

```json
{
  "type": "https://mtxszamla.hu/api/errors/conflict",
  "title": "Conflict",
  "status": 409,
  "detail": "A bizonylat ebben az állapotban nem módosítható.",
  "instance": "/api/v1/invoices/123/finalize",
  "code": "conflict",
  "request_id": "req_8f3a2c91..."
}
```

**ÁSZF-módosítás figyelmeztetés (`warnings`).** Éles módban, ha az ÁSZF új verziójáról értesítés ment ki, és a cég
adminisztrátora még nem fogadta el, a válasz JSON-objektuma egy felső szintű `warnings` tömböt kap (a meglévő mezők
változatlanok): `[{"code": "aszf-acceptance-pending", "deadline": "ÉÉÉÉ-HH-NN", "aszf_version": "…", "accept_url": "…",
"message_en": "…", "message_hu": "…"}]`; nem-JSON válasznál (PDF) `X-MTX-Warning: aszf-acceptance-pending; deadline=…`
fejléc. A `deadline` után az író hívások `403 aszf-acceptance-required` választ kapnak. Ajánlott a `warnings`-t a
saját admin-felületen megjeleníteni.

| HTTP | `code` | Kezelés |
|---|---|---|
| 401 | `invalid-api-key` | **NEM retry.** A kód szándékosan generikus: ugyanezt adja a hibás, a visszavont és a lejárt kulcs, valamint az is, ha a kulcshoz tartozó szolgáltatói technikai fiók inaktív. Ha a kulcs korábban működött és a hívó oldalán nem változott semmi, **ne generáljon új kulcsot** — adja meg a `request_id`-t az üzemeltetőnek, aki a kérés-naplóból látja a tényleges okot (3. fejezet) |
| 403 | `draft-only-mode` | a kulcs kliens-tesztmódban van: a véglegesített bizonylatot módosító hívás (sztornó, kiegyenlítés, `PATCH /paid`, előlegszámla) tiltott (4.1) — **NEM retry** |
| 409 | `draft-only-artifact` | kliens-tesztmódban készült számlapiszkozat API-s véglegesítése (4.1; díjbekérő kivétel) — új `external_reference`-szel friss kérés |
| 422 | `seller-identifiers-invalid` | a kiállító cég törzsadata hibás (5.1) — a javítás a számlázó felületén; a `/ping` `seller_ready` előre jelzi |
| 403 | `ip-not-allowed`, `ability-missing` | `ip-not-allowed`: a hívás nem a bejelentett kimenő IP-ről érkezett (3.2; a `GET /ping` is így válaszol, ezért alkalmas az IP-korlát próbájára) — **NEM retry**, a címet be kell jelentetni; `ability-missing`: hiányzó scope. Mindkettő a kapcsolat beállításaiból javítható |
| 403 | `key-kind-mismatch` | MCP-kulccsal (az API-kapcsolatok oldal MCP fülén létrehozott kulcs) hívta a REST API-t — **NEM retry**, REST-kulcs kell. A REST-kulcsokat nem érinti |
| 403 | `api-not-available-for-legal-form` | a cég cégformája nem használhat API-t (0.30.0 óta csak a társasház): minden hitelesített végpont így válaszol, a kulcstól függetlenül — **NEM retry** |
| 403 | `aszf-acceptance-required` | **éles módban**, az ÁSZF-módosítás 30 napos türelmi ideje lejárt, és a cég adminisztrátora még nem fogadta el az új verziót: CSAK az író hívás (POST/PATCH/PUT/DELETE) kap ilyet, a lekérdezés és a letöltés működik. **NEM retry** — a cég adminja az API-kapcsolatok oldalon fogadja el (`accept_url`); utána azonnal működik. TESZT kulcs nem érintett |
| 404 | `not-found` | nem létező VAGY másik cég/kapcsolat/mód erőforrása |
| 409 | `conflict` | érvénytelen állapotátmenet (pl. dupla véglegesítés) |
| 409 | `payment-request-conflict` | bekapcsolt fizetés-eseménysorú egyéni vállalkozó / adószámos magánszemély cégnél: ugyanazzal az `external_reference`-szel már egy eltérő tartalmú fizetést rögzítettek (5.4) — **NEM retry** ugyanazzal a referenciával |
| 409 | `payment-events-not-available` | egyéni vállalkozó / adószámos magánszemély cégnél a fizetés-eseménysor írástiltás alatt áll (5.4) — **NEM retry**, a cég adminjánál kell rendezni |
| 409 | `preview-stale` | a piszkozat a `preview_hash` óta megváltozott; számla nem jött létre, sorszám nem fogyott. A válasz `preview_hash` mezője a friss lenyomat — új előnézet után azzal véglegesíthető (4.2) |
| 409 | `idempotency-conflict` | az `external_reference` már egy eltérő tartalmú bizonylathoz tartozik (csak bekapcsolt szigorú módban); `existing_invoice_id` a meglévő — **NEM retry** ugyanazzal a tartalommal: új bizonylathoz új referencia kell (4.2) |
| 422 | `validation-failed`, `invalid-tax-number` | az `errors` mezőnkénti hibákat ad (pl. `payment_due_date`, `buyer.tax_number`) |
| 422 | `external-chain` | Külső számla láncából nem készíthető okirat (5.15), például mert a NAV nem érhető el, az alapszámlát még nem töltötték le, a környezet nem éles, vagy a számla nem előlegszámla. A `detail` mező lokalizált hibaüzenetet tartalmaz. |
| 409 | `modification-rule` | A módosító okirat elkészítését a szabálykönyv tiltja; a megsértett szabályok kódjait az `errors.rules` tartalmazza (5.15). |
| 409 | `external-chain-changed` | Külső alapszámlához tartozó piszkozat kiállításakor a NAV-ban új okirattal bővült a számlalánc. A bizonylat nem kapott sorszámot; a piszkozat ellenőrzése után a véglegesítési végpont újra hívható (5.15). |
| 422 | `expected-total-mismatch` | a várt bruttó (`expected_gross_total`) eltér a számolttól; a `computed` objektum a számolt összegeket adja, piszkozat nem jön létre (5.1) |
| 429 | `rate-limited` | `Retry-After` szerint várakozás (IP-blokk is ezt adja) |
| 409 | `taxpayer-not-configured` | a fiókban nincs NAV lekérdező-kulcs; NE próbálja újra, jelezze az üzemeltetőnek |
| 503 | `taxpayer-lookup-failed` | NAV átmeneti üzemzavar; később újra |
| 5xx | `internal-error` | retry ugyanazzal az `external_reference`-szel — a bizonylat-létrehozás és a referenciával küldött kiegyenlítés idempotens; a referencia **nélkül** küldött kiegyenlítés ismétlése duplikál, a díjbekérő-érvénytelenítés pedig nem idempotens (ismétlésre `409` = már érvénytelenítve) |

A `request_id`-t (= `X-Request-Id` fejléc) hibabejelentésnél mellékelni kell.

---

## 10. Biztonsági kötelezettségek a külső alkalmazás oldalán

1. A kulcs szerveroldali secretként kezelendő; böngészőbe, mobil kliensbe, repóba,
   logba nem kerülhet. A saját request-logban a `Authorization` fejléc kitakarva.
2. Külön kulcs projektenként és környezetenként; tesztkulcs éles configba nem
   kerülhet és fordítva.
3. Kompromittálódáskor azonnali visszavonás/rotáció a mtxszamla felületén.
4. A PDF-válaszok személyes adatokat tartalmaznak — a külső alkalmazás oldalán
   jogosultság-ellenőrzés után jeleníthetők meg (a kulcs a böngészőbe nem kerülhet,
   a saját backenden átproxyzva).
5. A kulcs a bejelentett kimenő IP-címekhez van kötve (3.2): a listát naprakészen
   kell tartani, szerverköltözés előtt jelezni. Ez nem helyettesíti a kulcs
   védelmét, de kiszivárgott kulccsal idegen gépről a hívás elakad.
6. **Kötelező forrásmegjelölés (MTX Számla-jelvény a láblécben).** Az API-t
   használó projekt nyilvános felületének (weboldal, webshop, alkalmazás) **minden
   oldalán, a láblécben** — a fizetési szolgáltatók (pl. SimplePay) logójához
   hasonlóan — jól láthatóan fel kell tüntetni az MTX Számla jelvényét, a
   `https://mtxszamla.hu` címre mutató linkkel. A jelvény nem módosítható (szín,
   arány, felirat), nem rejthető el, és nem lehet kisebb a megadott méretnél; a
   háttérhez illő világos/sötét és a felület nyelvének megfelelő magyar/angol
   változat választható. Beillesztendő kód (világos háttér, magyar):

   ```html
   <a href="https://mtxszamla.hu" target="_blank" rel="noopener" title="Számlázás: MTX Számla"><img src="https://mtxszamla.hu/images/brand/jelveny/mtxszamla-jelveny-hu-vilagos.png" width="153" height="43" alt="Számlázás: MTX Számla"></a>
   ```

   További változatok (`-hu-sotet`, `-en-vilagos`, `-en-sotet`) és letöltés:
   `https://mtxszamla.hu/gepi-hozzaferes#jelveny`. A kötelezettség minden éles
   kulccsal számlázó, nyilvános felülettel rendelkező projektre vonatkozik; belső,
   nyilvános felület nélküli rendszernél és a csak MCP-n (AI-ügynökből) történő
   használatnál nem. Hatály: az ÁSZF gépi hozzáférésre vonatkozó részének következő
   módosításától (lásd a 6/A. fejezet elfogadási rendjét); új integrációnál már az
   élesítéskor kérjük.

---

## 11. PHP / Laravel példa

```php
// MTX Számla kliens — minimál példa (Laravel Http facade)
$response = Http::withToken(config('services.mtxszamla.key'))
    ->acceptJson()
    ->timeout(15)
    ->retry(5, fn ($attempt) => $attempt * 2000, // a kísérletszámmal arányosan növekvő várakozás
        when: fn ($e) => $e instanceof ConnectionException
            || ($e->response?->serverError() ?? false))
    ->post(config('services.mtxszamla.base').'/invoices', [
        'external_reference' => $payment->public_id,  // egyedi, tárolt azonosító
        'buyer' => [/* type, name, tax_number, address{postal_code,city,street_name}, email */],
        'lines' => [/* description, quantity, unit, net_unit_price, vat_rate_code */],
        'payment_method' => 'TRANSFER',
        'fulfillment_date' => now()->toDateString(),
        'currency' => 'HUF',
        'finalize' => true,
        'send_email' => true,
    ]);

$invoice = $response->throw()->json('data');
// mentse el: id, invoice_number, pdf_url; a nav.status-t sorba tett feladattal kérdezze le ismételten
```

```bash
# Kapcsolat-teszt cURL-lel
# tesztmódú (kliens-tesztmód) kulccsal
curl -s https://mtxszamla.hu/api/v1/ping \
  -H "Authorization: Bearer $MTX_API_KEY" -H "Accept: application/json"
```

---

## 12. Integrációs ellenőrzőlista (go-live előtt)

- [ ] Teszt kulccsal a teljes folyamat lefutott: díjbekérő → paid → számla
      (`finalize=true`) → `nav.status=DONE` (NAV teszt), PDF letöltés, e-mail.
- [ ] Bankkártyás „fizetett" számla: `POST /invoices` (`finalize=true`) →
      `POST /invoices/{id}/payments` (`method=CARD`) → `meta.invoice_payment_status=PAID`.
- [ ] Sztornó tesztelve: számla `POST /invoices/{id}/storno` (eredeti SZTORNÓZOTT,
      NAV `STORNO`) és díjbekérő `POST /proformas/{id}/storno` (érvénytelenítés,
      ellenbizonylat nélkül); ismételt/érintett-állapotú sztornó → `409`.
- [ ] Idempotencia: azonos `external_reference` kétszer → `duplicate:true`, egy bizonylat.
- [ ] Kedvezmény/kupon egy soron, kedvezményes bruttóval — negatív tétel normál
  számlán, díjbekérőn és előlegen véglegesítéskor `422` (5.1 „Kedvezmény, kupon”).
- [ ] Kerekítés (0.11.0): HUF-on a saját rendszer bruttója egész forint, és a válasz
  `gross_total`-jával egyezik (kerek bruttóhoz `gross_unit_price`; opcionálisan
  `expected_gross_total`); kiegyenlítésnél a `payable_total` az alap, nem a bruttó.
- [ ] 429 és 5xx retry-viselkedés tesztelve (ugyanaz az `external_reference`).
- [ ] `nav.status=ERROR` ág riasztást ad a saját rendszerben.
- [ ] Kulcs env-ben, log-maszkolás rendben.
- [ ] IP-allowlist beállítva és **valós hívással igazolva**: a kliens szerveréről
      `GET /ping` → `200` (IPv4 és IPv6 úton is, ha a szervernek mindkettő van),
      idegen gépről ugyanaz `403 ip-not-allowed` (3.2).
- [ ] Éles rendszeren a kliens-próbák **kliens-tesztmódban** futottak
      (a létrehozó válaszban `draft_only: true`), majd a kapcsoló kikapcsolva —
      az első valódi véglegesítés előtt a `GET /ping` ellenőrizve: `mode: live`
      ÉS `draft_only_effective: false` (a `/ping` `draft_only` mezője a nyers
      kapcsolóállás; a létrehozó válasz `draft_only` mezője kikapcsolt
      tesztmódnál nem jelenik meg).
- [ ] Az MTX Számla-jelvény a nyilvános felület minden oldalának láblécében,
      `https://mtxszamla.hu`-ra mutató linkkel (10.6).
- [ ] Éles kulcsra váltás (mód-váltás + config-csere), első éles számla alacsony
      kockázatú partnerre, NAV webes felületen ellenőrizve.

---

**Ha előlegszámlát is használ (5.13):**

- [ ] A kulcson rajta van az `invoice:advance` scope (mellé az `invoice:create` is)
- [ ] Teszt kulccsal végigfutott a teljes lánc: 2 díjbekérő → kiegyenlítés →
      2 előlegszámla → nulla fizetendő végszámla
- [ ] A végszámla `gross_total` **`0.00`**, `payment_status` **`PAID`**, és a
      `fulfillment_date` a szolgáltatás tényleges befejezése
- [ ] Az előlegszámlák `fulfillment_date`-je a pénz **tényleges** beérkezésének napja
      (nem a díjbekérő öröklött dátuma)
- [ ] `data.advance_invoice_ids` mindkét előleget tartalmazza
- [ ] Idempotencia: ugyanaz az `external_reference` a díjbekérőn és az
      előlegszámlán nem ütközik; ismételt hívás `duplicate: true`
- [ ] A NAV felületén ellenőrizve, hogy a végszámla soronként a helyes
      előlegszámlára hivatkozik

