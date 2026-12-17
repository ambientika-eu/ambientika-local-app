🌐 [DE](../README.md) · [EN](README.en.md) · [IT](README.it.md) · [FR](README.fr.md) · [ES](README.es.md) · [NL](README.nl.md) · [PL](README.pl.md) · [PT](README.pt.md) · [SV](README.sv.md) · **DA** · [CS](README.cs.md) · [SL](README.sl.md)

# Ambientika Local App 🏠

> **Lokal app til Ambientika ventilationsenheder – styring i hjemmenettet, valgfrit 100% cloudfri.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](../LICENSE)
[![GitHub](https://img.shields.io/badge/GitHub-ambientika--eu-green)](https://github.com/ambientika-eu)

---

## 🎯 Hvad er dette?

En fuldstændig **lokal** web-app (PWA) til styring af Ambientika ventilationsenheder –  
styringen kører fuldstændigt lokalt i hjemmenettet, uden videregivelse af data til tredjeparter. Enhedstilslutningen fås i to **driftstilstande** (se nedenfor) — inklusive en **100% cloudfri** variant uden cloud-server og uden permanent internetforbindelse.

Appen kører i hjemmenetværket på en Raspberry Pi, NAS eller enhver Linux-server  
og er tilgængelig via browser (mobil og PC) – også som en installerbar app.

---

## 🔀 Driftstilstande

Appen og styringen kører altid lokalt i hjemmenettet. For **enhedstilslutningen** findes der to tilstande:

- **Standard – Cloud-Bridge:** `docker-compose.yml` starter `ambientika-mqtt-bridge`, som forespørger Ambientika-cloud'en og stiller dataene til rådighed lokalt via MQTT. Kræver et engangs cloud-login (`AMBIENTIKA_EMAIL` / `AMBIENTIKA_PASSWORD`) og internet.
- **100% cloudfri – lokal bridge:** `docker-compose.local.yml` kommunikerer med enhederne via den lokale TCP-bridge (`ambientika_local_bridge.py`, port 11000) direkte i LAN'et — **uden cloud-server og uden permanent internetforbindelse**. Opsætning: [`README_LOCAL_CLOUDLESS.md`](README_LOCAL_CLOUDLESS.da.md) og [`CLOUD-INTEGRATION.md`](CLOUD-INTEGRATION.da.md).

Dugpunkts-/fugtbeskyttelsesfunktionen kører under alle omstændigheder autonomt i enheden og er uafhængig af begge dele.

## 🏗️ Arkitektur

```
Ambientika Gerät (WiFi)
        │
        ▼
[Ambientika MQTT Bridge]   ← pollt Ambientika API, veröffentlicht lokal via MQTT
        │
        ▼
[Mosquitto MQTT Broker]    ← lokaler Message Bus (Docker)
        │
        ▼
[FastAPI Backend]          ← REST API + WebSocket (Port 8080)
        │
        ▼
[PWA Frontend]             ← Browser-App (Handy & PC)
```

---

## ⚡ Quick Start (Docker Compose)

> **Standardtilstand (Cloud-Bridge).** For 100% cloudfri drift se **Driftstilstande** ovenfor samt `README_LOCAL_CLOUDLESS.md` og `CLOUD-INTEGRATION.md`.

### 1. Klon repositoryet

```bash
git clone https://github.com/ambientika-eu/ambientika-local-app.git
cd ambientika-local-app
```

### 2. Konfiguration

```bash
cp .env.example .env
```

Rediger derefter `.env`:

```env
AMBIENTIKA_EMAIL=deine@email.de
AMBIENTIKA_PASSWORD=deinPasswort
```

### 3. Start

```bash
docker compose up -d
```

### 4. Åbn appen

Browser: **http://DEINE-IP:8080**

> På mobilen: Føj til startskærm → som en native app!

### 5. Opdatering

```bash
git pull --rebase --autostash
docker compose pull
docker compose up -d --build
```

`--rebase --autostash` bevarer dine egne ændringer (f.eks. i `docker-compose.yml`) og virker også, når `git pull` alene stopper med »divergent branches«.

---

## 📱 Funktioner

| Funktion | Status |
|---------|--------|
| Alle enheder på ét blik | ✅ |
| Skift tilstand (HRV / Nat / Boost / Eco / Fra) | ✅ |
| Styr ventilatorhastighed | ✅ |
| Temperatur / fugt / CO₂ i realtid | ✅ |
| Filteralarm-visning | ✅ |
| **NeuraCell-X® – Radonbeskyttelse (patentanmeldt)** | ✅ |
| **NeuraCell-X® – Dugpunktsstyring** | ✅ |
| **Free cooling-vagt – mindste forskel, holdetid, føler ved huset, log** | ✅ |
| PWA – installerbar på mobil og PC | ✅ |
| Offline-tilstand (Service Worker) | ✅ |
| WebSocket live-opdateringer | ✅ |
| 100% lokal – ingen cloud-server | ✅ |
| GDPR-kompatibel | ✅ |

---

## 🛡️ NeuraCell-X® (patentanmeldt)

Appen bringer **NeuraCell-X®** – Ambientikas patentanmeldte beskyttelsesteknologi –
direkte til sin egen fane, fuldstændigt lokalt:

- ☢️ **Radonbeskyttelse.** Ved radonalarm overtager NeuraCell-X ventilatorerne og styrer dem,
  så der opstår en overtrykszone i rummet. Live-visning af radonværdi (Bq/m³) og tærskel.
- 💧 **Dugpunktsstyring.** Hvis ventilation ville øge rumfugtigheden, slår NeuraCell-X
  enhederne **fra**; ved gode forhold frigives de igen. Visning af
  dugpunkt inde/ude. **Radonbeskyttelse har altid forrang.**
- 🔄 **Nøjagtig gendannelse.** Når alle beskyttelsesfunktioner er inaktive, gendannes den forrige
  aktive tilstand nøjagtigt for hver enhed.
- 🧪 **Selvtest / manuel tilsidesættelse** direkte fra appen med et tryk på en knap.

> Selve logikken kører i [MQTT Bridge](https://github.com/ambientika-eu/ambientika-mqtt-bridge)
> (statusemne `ambientika/neuracell/state`). Appen viser live-status og kan
> udløse radonbeskyttelse hhv. dugpunktsspærring via `ambientika/radon/alarm` og
> `ambientika/dewpoint/block`.

**Nye API-endepunkter:** `GET /api/neuracell`, `POST /api/neuracell/radon` `{active}`,
`POST /api/neuracell/dewpoint` `{block}`.

---

## ❄️ Free cooling-vagt

Enhedernes SMART-tilstand sammenligner masterens indeværdi med udeværdien fra en
**vejrstation i nærheden**. Når de to ligger tæt på hinanden, afgør stationens afvigelse alene, om free
cooling starter – og så kan enhederne køle, selv om det er varmere ude. Vagten erstatter den beslutning
lokalt, med en udeværdi fra huset:

| | |
|---|---|
| **Start** | inde > 24 °C **og** ude > 20 °C **og** inde − ude ≥ **3,0 K** |
| **Slut** | inde − ude < **1,0 K**, inde ≤ 23,5 °C eller ude ≤ 19,7 °C (20 °C − 0,3 K dødbånd) |
| **Straks** | udeluften ikke køligere end inde, ingen gyldig udeværdi (ældre end 60 min), vagten slået fra |
| **Holdetid** | efter hver omskiftning mindst **15 min** i den nye tilstand |

- I hvile kører masterenhederne i **AUTO** (varmegenvinding). For at køle indstiller vagten
  **luftstrømmen Master→Slave** (trin 2 om dagen, trin 1 om natten), som SMART-firmwaren også gør ved free
  cooling; indeføleren sidder nederst i kabinettet og registrerer rumtemperaturen, bridgens gennemsnitsværdi
  og hysteresen til sidst opfanger luftstrømmens indflydelse
  (Slave→Master kan vælges som `cool_mode`). Derefter gendanner vagten den tidligere tilstand **præcist**.
  Så længe den er aktiv, erstatter den SMART på de styrede enheder med hviletilstanden (kan slås fra).
- **Robust i praksis:** en start gælder først som bekræftet, når enheden melder køletilstanden; en kommando,
  der kommer for sent frem, overtages, en ubekræftet tilbagestilling gentages (vises som
  "Restore not confirmed"). Efter en NeuraCell-X-beskyttelsesfase eller en afbrydelse af bridgen gælder en
  karenstid; gamle enhedsværdier (> 10 min) eller en bridge, der meldes offline, spærrer enhver beslutning,
  retained MQTT-værdier ignoreres.
- **Udeværdi** – en føler ved huset går altid forud, en vejrstation er kun reserven:
  - MQTT `ambientika/weather` → `{"temperature": 21.4, "humidity": 60}` (Shelly, ESPHome,
    Home Assistant …) eller `ambientika/dewpoint/outdoor_temp` (kun tallet, samme topic som
    NeuraCell-X' dugpunktsberegning)
  - HTTP `POST /api/freecooling/outdoor` `{"temperature": 21.4, "humidity": 60, "kind": "sensor"}`
  - OpenWeatherMap hentet af backend (`OWM_API_KEY`, `OWM_LOCATION` i `.env`); PWA'en melder også sin
    OpenWeatherMap-værdi som reserve
- Slukket, Ude af huset, Overvågning og manuelt valgte luftstrømstilstande forbliver **urørt**. Hvis nogen
  ændrer tilstand under kølingen, trækker vagten sig tilbage i en pause (60 min).
  **NeuraCell-X (radon/dugpunkt) har altid forrang.**
- **Log** – hver omskiftning gemmes i SQLite (400 dage) med inde-/udeværdi, udeværdiens kilde og alder,
  tilstand før/efter og årsag og kan eksporteres som CSV. Dermed kan anlæggets funktion dokumenteres.

Slå til og indstil på fanen **❄️ Free Cooling** i appen (eller `FREECOOLING_ENABLED=true`
i `.env`; værdier fra appen vinder og overlever en genstart). Som standard styrer vagten alle
**masterenheder** – slaverne i en zone følger deres master; bestemte enheder kan vælges udtrykkeligt.
Nattrinnet gælder i mørke (enhedens skumringssensor) eller i et fast nattidsrum
(`22:00-06:00`, tidszone `TZ`).

**API:** `GET /api/freecooling` (status), `GET|PUT /api/freecooling/config`,
`GET /api/freecooling/log` og `/log.csv`, `POST /api/freecooling/outdoor`,
`POST /api/freecooling/evaluate`.

---

## 🔌 REST API

API'et er tilgængeligt på `http://DEINE-IP:8080/api`.  
Interaktiv dokumentation: **http://DEINE-IP:8080/docs**

| Endpoint | Metode | Beskrivelse |
|----------|---------|--------------|
| `/api/devices` | GET | Alle enheder med status |
| `/api/devices/{id}` | GET | Enkelt enhed |
| `/api/devices/{id}/command` | POST | Send kommando |
| `/api/health` | GET | Systemstatus |
| `/ws` | WebSocket | Live-opdateringer |

### Eksempel: Skift tilstand

```bash
curl -X POST http://localhost:8080/api/devices/DEV001/command \
  -H "Content-Type: application/json" \
  -d '{"mode": "NIGHT"}'
```

### Eksempel: Ventilator til 60%

```bash
curl -X POST http://localhost:8080/api/devices/DEV001/command \
  -H "Content-Type: application/json" \
  -d '{"fanSpeed": 60}'
```

---

## 📁 Projektstruktur

```
ambientika-local-app/
├── backend/
│   ├── main.py            # FastAPI Backend (REST + WebSocket)
│   ├── Dockerfile
│   └── requirements.txt
├── frontend/
│   ├── index.html         # PWA (Single File – kein Build nötig!)
│   ├── manifest.json      # PWA Manifest
│   └── sw.js              # Service Worker (Offline-Support)
├── docker-compose.yml     # Vollständiges Stack-Setup
└── README.md
```

---

## 🔧 Manuel installation (uden Docker)

```bash
# MQTT Broker
sudo apt install mosquitto mosquitto-clients

# Backend
cd backend
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8080

# Frontend: index.html einfach im Browser öffnen oder via nginx/caddy servieren
```

---

## 🌍 Links

- 🌐 [ambientika.eu](https://www.ambientika.eu)
- 📦 [MQTT Bridge](https://github.com/ambientika-eu/ambientika-mqtt-bridge)
- 🏠 [HA Add-on](https://github.com/ambientika-eu/ambientika-ha-addon)

---

## 📄 Licens

MIT License – © Südwind GmbH (SUEDWIND S.R.L.)
