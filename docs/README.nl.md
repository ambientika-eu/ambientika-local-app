🌐 [DE](../README.md) · [EN](README.en.md) · [IT](README.it.md) · [FR](README.fr.md) · [ES](README.es.md) · **NL** · [PL](README.pl.md) · [PT](README.pt.md) · [SV](README.sv.md) · [DA](README.da.md) · [CS](README.cs.md) · [SL](README.sl.md)

# Ambientika Local App 🏠

> **Lokale app voor Ambientika-ventilatietoestellen – besturing in het thuisnetwerk, desgewenst 100% cloudvrij.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](../LICENSE)
[![GitHub](https://img.shields.io/badge/GitHub-ambientika--eu-green)](https://github.com/ambientika-eu)

---

## 🎯 Wat is dit?

Een volledig **lokale** web-app (PWA) voor de besturing van Ambientika-ventilatietoestellen –  
de besturing draait volledig lokaal in het thuisnetwerk, zonder gegevens door te geven aan derden. De apparaatkoppeling is er in twee **bedrijfsmodi** (zie hieronder) — inclusief een **100% cloudvrije** variant zonder cloudserver en zonder permanente internetverbinding.

De app draait in het thuisnetwerk op een Raspberry Pi, NAS of elke Linux-server  
en is via de browser (mobiel & pc) bereikbaar – ook als installeerbare app.

---

## 🔀 Bedrijfsmodi

De app en de besturing draaien altijd lokaal in het thuisnetwerk. Voor de **apparaatkoppeling** zijn er twee modi:

- **Standaard – Cloud-Bridge:** `docker-compose.yml` start de `ambientika-mqtt-bridge`, die de Ambientika-cloud bevraagt en de gegevens lokaal via MQTT beschikbaar stelt. Vereist een eenmalige cloud-aanmelding (`AMBIENTIKA_EMAIL` / `AMBIENTIKA_PASSWORD`) en internet.
- **100% cloudvrij – lokale bridge:** `docker-compose.local.yml` spreekt de apparaten via de lokale TCP-bridge (`ambientika_local_bridge.py`, poort 11000) rechtstreeks in het LAN aan — **zonder cloudserver en zonder permanente internetverbinding**. Installatie: [`README_LOCAL_CLOUDLESS.md`](README_LOCAL_CLOUDLESS.nl.md) en [`CLOUD-INTEGRATION.md`](CLOUD-INTEGRATION.nl.md).

De dauwpunt-/vochtbeschermingsfunctie draait sowieso autonoom in het apparaat en is van beide onafhankelijk.

## 🏗️ Architectuur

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

> **Standaardmodus (Cloud-Bridge).** Voor 100% cloudvrij gebruik zie **Bedrijfsmodi** hierboven evenals `README_LOCAL_CLOUDLESS.md` en `CLOUD-INTEGRATION.md`.

### 1. Repository klonen

```bash
git clone https://github.com/ambientika-eu/ambientika-local-app.git
cd ambientika-local-app
```

### 2. Configuratie

```bash
cp .env.example .env
```

Bewerk vervolgens `.env`:

```env
AMBIENTIKA_EMAIL=deine@email.de
AMBIENTIKA_PASSWORD=deinPasswort
```

### 3. Starten

```bash
docker compose up -d
```

### 4. App openen

Browser: **http://DEINE-IP:8080**

> Op mobiel: Toevoegen aan het startscherm → net als een native app!

### 5. Bijwerken

```bash
git pull --rebase --autostash
docker compose pull
docker compose up -d --build
```

`--rebase --autostash` behoudt je eigen wijzigingen (bijv. in `docker-compose.yml`) en werkt ook wanneer alleen `git pull` stopt met ‘divergent branches’.

---

## 📱 Features

| Feature | Status |
|---------|--------|
| Alle apparaten in één oogopslag | ✅ |
| Modus wisselen (HRV / Nacht / Boost / Eco / Uit) | ✅ |
| Ventilatorsnelheid regelen | ✅ |
| Temperatuur / vocht / CO₂ realtime | ✅ |
| Filteralarm-weergave | ✅ |
| **NeuraCell-X® – Radonbescherming (patent aangevraagd)** | ✅ |
| **NeuraCell-X® – Dauwpuntregeling** | ✅ |
| **Free-cooling-bewaker – minimaal verschil, houdtijd, sensor aan het huis, logboek** | ✅ |
| PWA – installeerbaar op mobiel & pc | ✅ |
| Offline-modus (Service Worker) | ✅ |
| WebSocket live-updates | ✅ |
| 100% lokaal – geen cloudserver | ✅ |
| AVG-conform | ✅ |

---

## 🛡️ NeuraCell-X® (patent aangevraagd)

De app brengt **NeuraCell-X®** – de patent-aangevraagde beschermingstechnologie van Ambientika –
rechtstreeks op een eigen tab, volledig lokaal:

- ☢️ **Radonbescherming.** Bij een radonalarm neemt NeuraCell-X de ventilatoren over en stuurt ze
  zo aan dat er in de ruimte een overdrukzone ontstaat. Live-weergave van radonwaarde (Bq/m³) en drempel.
- 💧 **Dauwpuntregeling.** Zou ventileren de ruimtevochtigheid verhogen, dan schakelt NeuraCell-X
  de apparaten **uit**; bij goede omstandigheden wordt weer vrijgegeven. Weergave van
  dauwpunt binnen/buiten. **Radonbescherming heeft altijd voorrang.**
- 🔄 **Exact herstel.** Zijn alle beschermingsfuncties inactief, dan wordt de eerder
  actieve modus per apparaat exact hersteld.
- 🧪 **Zelftest / handmatige override** rechtstreeks vanuit de app met één druk op de knop.

> De eigenlijke logica draait in de [MQTT Bridge](https://github.com/ambientika-eu/ambientika-mqtt-bridge)
> (statustopic `ambientika/neuracell/state`). De app toont de live-status en kan
> radonbescherming resp. dauwpuntblokkering via `ambientika/radon/alarm` en
> `ambientika/dewpoint/block` activeren.

**Nieuwe API-endpoints:** `GET /api/neuracell`, `POST /api/neuracell/radon` `{active}`,
`POST /api/neuracell/dewpoint` `{block}`.

---

## ❄️ Free-cooling-bewaker

De SMART-modus van de units vergelijkt de binnenwaarde van de master met de buitenwaarde van een
**weerstation in de omgeving**. Liggen beide dicht bij elkaar, dan beslist alleen de afwijking van het
station of free cooling start – en dan wordt er mogelijk gekoeld terwijl het buiten warmer is. De bewaker
vervangt die beslissing lokaal, met een buitenwaarde van het huis:

| | |
|---|---|
| **Start** | binnen > 24 °C **en** buiten > 20 °C **en** binnen − buiten ≥ **3,0 K** |
| **Einde** | binnen − buiten < **1,0 K**, binnen ≤ 23,5 °C of buiten ≤ 19,7 °C (20 °C − 0,3 K dode band) |
| **Direct** | buitenlucht niet koeler dan binnen, geen geldige buitenwaarde (ouder dan 60 min), bewaker uit |
| **Houdtijd** | na elke omschakeling minstens **15 min** in de nieuwe toestand |

- In rust draaien de masters in **AUTO** (warmteterugwinning). Om te koelen stelt de bewaker de
  **luchtstroom Master→Slave** in (overdag stand 2, 's nachts stand 1), zoals ook de SMART-firmware bij free
  cooling doet; de binnensensor zit onder in de behuizing en meet de ruimtetemperatuur, de gemiddelde waarde
  van de bridge en de hysterese aan het einde vangen de invloed van de luchtstroom op
  (Slave→Master is te kiezen als `cool_mode`). Daarna herstelt de bewaker de vorige toestand **exact**.
  Zolang hij actief is, vervangt hij SMART op de bestuurde units door de rustmodus (uitschakelbaar).
- **Bestand tegen de praktijk:** een start geldt pas als bevestigd wanneer de unit de koelmodus meldt; een
  te laat aangekomen commando wordt overgenomen, een niet bevestigde terugschakeling wordt herhaald
  (zichtbaar als "Restore not confirmed"). Na een NeuraCell-X-beschermingsfase of een onderbreking van de
  bridge geldt een wachttijd; oude gegevens van de unit (> 10 min) of een bridge die offline is gemeld
  blokkeren elke beslissing, retained MQTT-waarden worden genegeerd.
- **Buitenwaarde** – een sensor aan het huis gaat altijd voor, een weerstation is alleen de terugvaloptie:
  - MQTT `ambientika/weather` → `{"temperature": 21.4, "humidity": 60}` (Shelly, ESPHome,
    Home Assistant …) of `ambientika/dewpoint/outdoor_temp` (alleen het getal, hetzelfde topic als
    de dauwpuntberekening van NeuraCell-X)
  - HTTP `POST /api/freecooling/outdoor` `{"temperature": 21.4, "humidity": 60, "kind": "sensor"}`
  - OpenWeatherMap opgevraagd door de backend (`OWM_API_KEY`, `OWM_LOCATION` in `.env`); de PWA meldt
    haar OpenWeatherMap-waarde ook als terugvaloptie
- Uit, Afwezig, Bewaking en met de hand gekozen luchtstroommodi blijven **ongemoeid**. Stelt iemand tijdens
  het koelen iets anders in, dan trekt de bewaker zich terug voor een pauze (60 min).
  **NeuraCell-X (radon/dauwpunt) heeft altijd voorrang.**
- **Logboek** – elke omschakeling wordt met binnen-/buitenwaarde, bron en ouderdom van de buitenwaarde, modus
  ervoor/erna en reden vastgelegd in SQLite (400 dagen) en kan als CSV worden geëxporteerd. Zo is de werking
  van de installatie aantoonbaar.

Inschakelen en instellen op het tabblad **❄️ Free Cooling** van de app (of `FREECOOLING_ENABLED=true`
in `.env`; waarden uit de app winnen en overleven een herstart). Standaard bestuurt de bewaker alle
**masters** – de slaves van een zone volgen hun master; bepaalde units kunnen uitdrukkelijk worden gekozen.
De nachtstand geldt bij duisternis (schemersensor van de unit) of in een vaste nachttijd
(`22:00-06:00`, tijdzone `TZ`).

**API:** `GET /api/freecooling` (status), `GET|PUT /api/freecooling/config`,
`GET /api/freecooling/log` en `/log.csv`, `POST /api/freecooling/outdoor`,
`POST /api/freecooling/evaluate`.

---

## 🔌 REST API

De API is bereikbaar onder `http://DEINE-IP:8080/api`.  
Interactieve documentatie: **http://DEINE-IP:8080/docs**

| Endpoint | Methode | Beschrijving |
|----------|---------|--------------|
| `/api/devices` | GET | Alle apparaten met status |
| `/api/devices/{id}` | GET | Eén enkel apparaat |
| `/api/devices/{id}/command` | POST | Commando verzenden |
| `/api/health` | GET | Systeemstatus |
| `/ws` | WebSocket | Live-updates |

### Voorbeeld: modus wisselen

```bash
curl -X POST http://localhost:8080/api/devices/DEV001/command \
  -H "Content-Type: application/json" \
  -d '{"mode": "NIGHT"}'
```

### Voorbeeld: ventilator op 60%

```bash
curl -X POST http://localhost:8080/api/devices/DEV001/command \
  -H "Content-Type: application/json" \
  -d '{"fanSpeed": 60}'
```

---

## 📁 Projectstructuur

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

## 🔧 Handmatige installatie (zonder Docker)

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

## 📄 Licentie

MIT License – © Südwind GmbH (SUEDWIND S.R.L.)
