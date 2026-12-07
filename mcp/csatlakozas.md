<!-- Generált fájl — forrás: mtxszamla.hu 0.41.0. Ne szerkessze kézzel. -->

# MCP-csatlakozás lépésről lépésre

[English](connect.en.md) · Teljes leírás: [mcp-integracio.md](mcp-integracio.md)

Ez az útmutató megmutatja, hogyan kapcsolhat AI-ügynököt (Claude, Claude Code vagy
más MCP-kliens) az MTX Számla MCP-szerveréhez. A végpont mindenhol:

```
https://mtxszamla.hu/mcp
```

## Előfeltételek

1. **Adószámos cégforma.** A szerver minden adószámos cégformának elérhető
   (társas vállalkozás, egyéni vállalkozó, adószámos magánszemély, egyéb adószámos
   szervezet, adószámos tulajdonostársi közösség). Társasháznál a hívás `403`
   választ kap.
2. **A cég adminisztrátora bekapcsolja az MCP-t** a *Rendszer → API-kapcsolatok*
   oldal **MCP** fülén. Alapból ki van kapcsolva.
3. **Az ÁSZF gépi hozzáférésre vonatkozó része.** Éles módú kapcsolathoz a cég
   adminisztrátorának el kell fogadnia (a felület kéri).
4. **Első próbához TESZT-kulcs** vagy teszt üzemmód kell: éles kulccsal a
   kiállítás valódi NAV-adatszolgáltatást indít.

## 1. Claude — bejelentkezéssel (ajánlott)

Az MTX Számla a Claude-könyvtárban is megtalálható:
<https://claude.ai/directory/mtx-szamla>. Innen URL megadása nélkül csatlakozhat;
ugyanazzal a Claude-fiókkal a Claude Code is használja a kapcsolatot.

1. A Claude-ban kattintson a könyvtár oldalán a *Connect* gombra, vagy válassza a *Beállítások → Connectors → Add
   custom connector*, URL `https://mtxszamla.hu/mcp`, Authentication: **Sign in**, majd *Connect*.
2. Az MTX Számla felületén jelentkezzen be (kétlépcsős azonosítással is), és a
   hozzájárulási oldalon válassza ki a céget, az üzemmódot (alapból teszt) és a
   jogköröket.
3. Jóváhagyás után a Claude kulcs nélkül kapcsolódik. A kapcsolat az
   API-kapcsolatok oldal MCP fülén látszik, és ott bármikor visszavonható.

Hozzájárulni csak a cég adminisztrátora tud.

## 2. Claude — API-kulccsal

Ha a bejelentkezés nem használható:

1. Az API-kapcsolatok oldal MCP fülén hozzon létre **MCP-kulcsot** (alapból TESZT).
2. *Add custom connector*: URL `https://mtxszamla.hu/mcp`, Authentication:
   **No sign-in**.
3. *Request headers*: név `X-API-Key`, érték a teljes kulcs (`mtx_test_…`),
   `Bearer` nélkül.

## 3. Claude Code

**Bővítménnyel (a legegyszerűbb):** a `claude mcp add` parancs helyett
futtassa sorrendben a következő két parancsot:

```text
/plugin marketplace add MATRIX-CBS-Kft/mtxszamla-claude-plugin
/plugin install mtx-szamla@mtxszamla
```

A bővítmény bekapcsolásakor a Claude Code bekéri az MCP-kulcsot. Az első
próbához **TESZT-kulcsot** adjon meg. Éles kulcsnál javasoljuk a
„Kliens-tesztmód (számla csak piszkozat)” beállítás bekapcsolását. A kulcs a
Claude Code biztonságos hitelesítőadat-tárolójában marad; nem kerül a bővítmény
fájljaiba, a kódtárba vagy a beszélgetésbe. A bővítmény számlázási útmutatót
(skillt) is tartalmaz (`/mtx-szamla:mtx-invoicing`). Forrás:
<https://github.com/MATRIX-CBS-Kft/mtxszamla-claude-plugin>.

**Bővítmény nélkül:** a Claude Code-hoz MCP-kulcs kell. A kulcsot környezeti
változóban tartsa, ne fájlban:

```bash
export MTX_API_KEY="mtx_test_xxxxxxxx…"   # a saját kulcsa
claude mcp add --transport http mtxszamla https://mtxszamla.hu/mcp \
  --header "Authorization: Bearer ${MTX_API_KEY}"
```

Vagy projekt-szinten, `.mcp.json` fájlban:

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

A `/mcp` paranccsal ellenőrizheti, hogy a tizennégy tool megjelent. A négy kész
parancsot (prompt) a `/` menüben találja: `issue_invoice`, `monthly_invoice_list`,
`resend_invoice`, `correct_invoice`.

## 4. ChatGPT (egyedi klienssel)

A ChatGPT egyéni MCP-kapcsolatként, egyedi OAuth-klienssel csatlakozik; ezt az
info@mtxszamla.hu címen kérheti. A ChatGPT-alkalmazáskönyvtárba való beküldés még
folyamatban van.

- Éles kapcsolat csak éles módú cégnél hozható létre, és a hozzájárulási oldalon az
  **éles** módot kell választani (alapból teszt). Teszt-kapcsolattal készült
  piszkozatból nem lesz éles számla, és a teszt-kapcsolat az éles számlákat nem látja.
- A biztonságosabb beállítás az „Éles módban csak piszkozat”: az ügynök éles
  piszkozatot készít, a kiállítás a felületen történik.

## 5. Más MCP-kliens

Bármely MCP-kliens kapcsolódhat, amely a **Streamable HTTP** átvitelt ismeri:

- URL: `https://mtxszamla.hu/mcp` (csak `POST`)
- Fejléc: `Authorization: Bearer <MCP-kulcs>` vagy `X-API-Key: <MCP-kulcs>`
- Protokoll: MCP 2026-07-28 (`server/discover`, munkamenet nélkül); a régebbi
  `initialize`-os egyeztetés (2025-11-25, 2025-06-18, 2025-03-26) is működik.

## Az első hívás

Kérje az ügynöktől: „Hívd meg a `get_context`-et.” A válaszban a cég adatai,
a megengedett pénznemek, áfakulcsok és fizetési módok, valamint a `test_mode`
jelzés látszik (TESZT-kulcsnál `true`).

Egy számla menete: `get_context` → `search_partners` (vagy `create_partner`) →
`create_invoice_draft` → `finalize_invoice` `confirm=false`-szal (előnézet) →
a felhasználó jóváhagyása után `finalize_invoice` `confirm=true`-val és az
előnézet `preview_hash`-ével. A kiállítás visszafordíthatatlan. Éles
kapcsolaton alapértelmezés szerint a cég adminisztrátorának is jóvá kell hagynia a
kiállítást és a levélküldést: ilyenkor a `confirm=true` `pending_approval: true`
választ ad. A rendszer csak a jóváhagyás után állítja ki a számlát vagy küldi el a levelet.

## Hibaelhárítás

| Válasz | Ok | Teendő |
|---|---|---|
| `401 invalid-api-key` | hiányzó vagy érvénytelen kulcs | ellenőrizze a fejlécet és a kulcsot |
| `401 invalid-token` | lejárt vagy visszavont bejelentkezés | csatlakozzon újra |
| `403 key-kind-mismatch` | REST-kulcs az MCP-n | MCP-kulcsot használjon |
| `403 api-not-available-for-legal-form` | a cégforma nem jogosult | — |
| `403 ip-not-allowed` | a kulcs IP-korlátja más címet enged | a hívó kimenő IP-címét kell felvenni |
| `403 mcp-disabled` | az MCP a cégnél ki van kapcsolva | a cég adminisztrátora kapcsolja be |
| `429` | kéréskorlát | várjon a `Retry-After` szerint |

A korlátok: <https://mtxszamla.hu/gepi-hozzaferes>.
