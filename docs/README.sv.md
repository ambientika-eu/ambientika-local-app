🌐 [DE](../README.md) · [EN](README.en.md) · [IT](README.it.md) · [FR](README.fr.md) · [ES](README.es.md) · [NL](README.nl.md) · [PL](README.pl.md) · [PT](README.pt.md) · **SV** · [DA](README.da.md) · [CS](README.cs.md) · [SL](README.sl.md)

# Ambientika Local App 🏠

> **Lokal app för Ambientika ventilationsenheter – styrning i hemnätverket, valfritt 100% molnfri.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](../LICENSE)
[![GitHub](https://img.shields.io/badge/GitHub-ambientika--eu-green)](https://github.com/ambientika-eu)

---

## 🎯 Vad är det här?

En helt **lokal** webbapp (PWA) för styrning av Ambientika ventilationsenheter –  
styrningen körs helt lokalt i hemnätverket, utan att data delas med tredje part. Enhetsanslutningen finns i två **driftlägen** (se nedan) — inklusive en **100% molnfri** variant utan molnserver och utan permanent internetanslutning.

Appen körs i hemnätverket på en Raspberry Pi, NAS eller valfri Linux-server  
och är åtkomlig via webbläsare (mobil och PC) – även som installerbar app.

---

## 🔀 Driftlägen

Appen och styrningen körs alltid lokalt i hemnätverket. För **enhetsanslutningen** finns det två lägen:

- **Standard – molnbrygga:** `docker-compose.yml` startar `ambientika-mqtt-bridge`, som frågar av Ambientika-molnet och tillhandahåller data lokalt via MQTT. Kräver en engångsinloggning i molnet (`AMBIENTIKA_EMAIL` / `AMBIENTIKA_PASSWORD`) och internet.
- **100% molnfri – lokal brygga:** `docker-compose.local.yml` kommunicerar med enheterna via den lokala TCP-bryggan (`ambientika_local_bridge.py`, port 11000) direkt i LAN:et — **utan molnserver och utan permanent internetanslutning**. Konfiguration: [`README_LOCAL_CLOUDLESS.md`](README_LOCAL_CLOUDLESS.sv.md) och [`CLOUD-INTEGRATION.md`](CLOUD-INTEGRATION.sv.md).

Daggpunkts-/fuktskyddsfunktionen körs ändå autonomt i enheten och är oberoende av båda.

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

## ⚡ Snabbstart (Docker Compose)

> **Standardläge (molnbrygga).** För 100% molnfri drift, se **Driftlägen** ovan samt `README_LOCAL_CLOUDLESS.md` och `CLOUD-INTEGRATION.md`.

### 1. Klona repositoryt

```bash
git clone https://github.com/ambientika-eu/ambientika-local-app.git
cd ambientika-local-app
```

### 2. Konfiguration

```bash
cp .env.example .env
```

Redigera sedan `.env`:

```env
AMBIENTIKA_EMAIL=deine@email.de
AMBIENTIKA_PASSWORD=deinPasswort
```

### 3. Starta

```bash
docker compose up -d
```

### 4. Öppna appen

Webbläsare: **http://DEINE-IP:8080**

> På mobilen: Lägg till på hemskärmen → precis som en inbyggd app!

### 5. Uppdatera

```bash
git pull --rebase --autostash
docker compose pull
docker compose up -d --build
```

`--rebase --autostash` behåller dina egna ändringar (t.ex. i `docker-compose.yml`) och fungerar även när enbart `git pull` avbryts med ”divergent branches”.

---

## 📱 Funktioner

| Funktion | Status |
|---------|--------|
| Alla enheter i överblick | ✅ |
| Byt läge (HRV / Natt / Boost / Eco / Av) | ✅ |
| Styr fläkthastighet | ✅ |
| Temperatur / fukt / CO₂ i realtid | ✅ |
| Visning av filterlarm | ✅ |
| **NeuraCell-X® – Radonskydd (patentsökt)** | ✅ |
| **NeuraCell-X® – Daggpunktsstyrning** | ✅ |
| **Free cooling-vakt – minsta skillnad, hålltid, givare vid huset, logg** | ✅ |
| PWA – installerbar på mobil och PC | ✅ |
| Offline-läge (Service Worker) | ✅ |
| WebSocket-liveuppdateringar | ✅ |
| 100% lokal – ingen molnserver | ✅ |
| GDPR-kompatibel | ✅ |

---

## 🛡️ NeuraCell-X® (patentsökt)

Appen ger dig **NeuraCell-X®** – Ambientikas patentsökta skyddsteknik –
direkt på en egen flik, helt lokalt:

- ☢️ **Radonskydd.** Vid radonlarm tar NeuraCell-X över fläktarna och styr dem så att en övertryckszon uppstår i rummet. Livevisning av radonvärde (Bq/m³) och tröskel.
- 💧 **Daggpunktsstyrning.** Om ventilation skulle öka inomhusfukten stänger NeuraCell-X
  **av** enheterna; vid goda förhållanden friges de igen. Visning av
  daggpunkt inne/ute. **Radonskydd har alltid företräde.**
- 🔄 **Exakt återställning.** När alla skyddsfunktioner är inaktiva återställs det
  tidigare aktiva läget exakt för varje enhet.
- 🧪 **Självtest / manuell åsidosättning** direkt från appen med ett knapptryck.

> Själva logiken körs i [MQTT Bridge](https://github.com/ambientika-eu/ambientika-mqtt-bridge)
> (statusämnet `ambientika/neuracell/state`). Appen visar livestatusen och kan
> utlösa radonskydd respektive daggpunktsspärr via `ambientika/radon/alarm` och
> `ambientika/dewpoint/block`.

**Nya API-endpunkter:** `GET /api/neuracell`, `POST /api/neuracell/radon` `{active}`,
`POST /api/neuracell/dewpoint` `{block}`.

---

## ❄️ Free cooling-vakt

Aggregatens SMART-läge jämför masterns innevärde med utevärdet från en
**väderstation i närheten**. När de två ligger nära varandra avgör enbart stationens avvikelse om free
cooling startar – och då kan aggregaten kyla trots att det är varmare ute. Vakten ersätter det beslutet
lokalt, med ett utevärde från huset:

| | |
|---|---|
| **Start** | inne > 24 °C **och** ute > 20 °C **och** inne − ute ≥ **3,0 K** |
| **Slut** | inne − ute < **1,0 K**, inne ≤ 23,5 °C eller ute ≤ 19,7 °C (20 °C − 0,3 K dödband) |
| **Genast** | uteluften inte svalare än inne, inget giltigt utevärde (äldre än 60 min), vakten avstängd |
| **Hålltid** | efter varje omkoppling minst **15 min** i det nya tillståndet |

- I vila går masteraggregaten i **AUTO** (värmeåtervinning). För att kyla ställer vakten in
  **luftflödet Master→Slave** (steg 2 på dagen, steg 1 på natten), precis som SMART-firmwaren gör vid free
  cooling; innegivaren sitter i höljets nedre del och fångar rumstemperaturen, bryggans medelvärde och
  hysteresen i slutet tar upp luftflödets inverkan
  (Slave→Master kan väljas som `cool_mode`). Därefter återställer vakten det tidigare tillståndet **exakt**.
  Så länge den är aktiv ersätter den SMART på de styrda aggregaten med viloläget (kan stängas av).
- **Tålig i praktiken:** en start räknas som bekräftad först när aggregatet rapporterar kylläget; ett
  kommando som kommer fram sent tas över, en obekräftad återställning upprepas (syns som
  ”Restore not confirmed”). Efter en NeuraCell-X-skyddsfas eller ett avbrott i bryggan gäller en karenstid;
  gamla aggregatvärden (> 10 min) eller en brygga som rapporteras offline spärrar varje beslut, retained
  MQTT-värden ignoreras.
- **Utevärde** – en givare vid huset går alltid före, en väderstation är bara reserven:
  - MQTT `ambientika/weather` → `{"temperature": 21.4, "humidity": 60}` (Shelly, ESPHome,
    Home Assistant …) eller `ambientika/dewpoint/outdoor_temp` (bara talet, samma topic som
    NeuraCell-X daggpunktsberäkning)
  - HTTP `POST /api/freecooling/outdoor` `{"temperature": 21.4, "humidity": 60, "kind": "sensor"}`
  - OpenWeatherMap som hämtas av backend (`OWM_API_KEY`, `OWM_LOCATION` i `.env`); PWA:n rapporterar
    också sitt OpenWeatherMap-värde som reserv
- Av, Borta, Övervakning och manuellt valda luftflödeslägen lämnas **orörda**. Om någon ställer om under
  kylningen drar sig vakten tillbaka under en paus (60 min).
  **NeuraCell-X (radon/daggpunkt) har alltid företräde.**
- **Logg** – varje omkoppling sparas i SQLite (400 dagar) med inne-/utevärde, utevärdets källa och ålder,
  läge före/efter och orsak, och kan exporteras som CSV. Därmed går anläggningens arbetssätt att belägga.

Slå på och ställ in på fliken **❄️ Free Cooling** i appen (eller `FREECOOLING_ENABLED=true`
i `.env`; värden från appen gäller och överlever en omstart). Som standard styr vakten alla
**masteraggregat** – slavarna i en zon följer sin master; enskilda aggregat kan väljas uttryckligen.
Nattsteget gäller i mörker (aggregatets skymningssensor) eller under en fast nattid
(`22:00-06:00`, tidszon `TZ`).

**API:** `GET /api/freecooling` (status), `GET|PUT /api/freecooling/config`,
`GET /api/freecooling/log` och `/log.csv`, `POST /api/freecooling/outdoor`,
`POST /api/freecooling/evaluate`.

---

## 🔌 REST API

API:et nås på `http://DEINE-IP:8080/api`.  
Interaktiv dokumentation: **http://DEINE-IP:8080/docs**

| Endpoint | Metod | Beskrivning |
|----------|---------|--------------|
| `/api/devices` | GET | Alla enheter med status |
| `/api/devices/{id}` | GET | Enskild enhet |
| `/api/devices/{id}/command` | POST | Skicka kommando |
| `/api/health` | GET | Systemstatus |
| `/ws` | WebSocket | Liveuppdateringar |

### Exempel: Byt läge

```bash
curl -X POST http://localhost:8080/api/devices/DEV001/command \
  -H "Content-Type: application/json" \
  -d '{"mode": "NIGHT"}'
```

### Exempel: Fläkt till 60%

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

## 🔧 Manuell installation (utan Docker)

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

## 🌍 Länkar

- 🌐 [ambientika.eu](https://www.ambientika.eu)
- 📦 [MQTT Bridge](https://github.com/ambientika-eu/ambientika-mqtt-bridge)
- 🏠 [HA Add-on](https://github.com/ambientika-eu/ambientika-ha-addon)

---

## 📄 Licens

MIT License – © Südwind GmbH (SUEDWIND S.R.L.)
