🌐 [DE](../README.md) · [EN](README.en.md) · [IT](README.it.md) · [FR](README.fr.md) · [ES](README.es.md) · [NL](README.nl.md) · [PL](README.pl.md) · [PT](README.pt.md) · [SV](README.sv.md) · [DA](README.da.md) · [CS](README.cs.md) · **SL**

# Ambientika Local App 🏠

> **Lokalna aplikacija za prezračevalne naprave Ambientika – upravljanje v domačem omrežju, po želji 100 % brez oblaka.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](../LICENSE)
[![GitHub](https://img.shields.io/badge/GitHub-ambientika--eu-green)](https://github.com/ambientika-eu)

---

## 🎯 Kaj je to?

Povsem **lokalna** spletna aplikacija (PWA) za upravljanje prezračevalnih naprav Ambientika –  
upravljanje poteka v celoti lokalno v vašem domačem omrežju, brez posredovanja podatkov tretjim osebam. Za povezavo z napravami sta na voljo dva **načina delovanja** (glejte spodaj) – med njima tudi različica **100 % brez oblaka**, brez strežnika v oblaku in brez stalne internetne povezave.

Aplikacija teče v domačem omrežju na Raspberry Pi, NAS ali katerem koli strežniku Linux  
in je dostopna prek brskalnika (telefon in računalnik) – tudi kot aplikacija, ki jo je mogoče namestiti.

---

## 🔀 Načini delovanja

Aplikacija in upravljanje vedno tečeta lokalno v vašem domačem omrežju. Za **povezavo z napravami** sta na voljo dva načina:

- **Standardno – bridge prek oblaka:** `docker-compose.yml` zažene `ambientika-mqtt-bridge`, ki poizveduje v oblaku Ambientika in podatke lokalno ponuja prek MQTT. Potrebna sta enkratna prijava v oblak (`AMBIENTIKA_EMAIL` / `AMBIENTIKA_PASSWORD`) in internet.
- **100 % brez oblaka – lokalni bridge:** `docker-compose.local.yml` komunicira z napravami prek lokalnega bridgea TCP (`ambientika_local_bridge.py`, vrata 11000) neposredno v omrežju LAN — **brez strežnika v oblaku in brez stalne internetne povezave**. Nastavitev: [`README_LOCAL_CLOUDLESS.sl.md`](README_LOCAL_CLOUDLESS.sl.md) in [`CLOUD-INTEGRATION.sl.md`](CLOUD-INTEGRATION.sl.md).

Zaščita pred rosiščem oziroma kondenzacijo tako ali tako deluje samostojno v napravi in je neodvisna od obeh načinov.

## 🏗️ Arhitektura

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

## ⚡ Hitri začetek (Docker Compose)

> **Standardni način (bridge prek oblaka).** Za delovanje 100 % brez oblaka glejte **Načini delovanja** zgoraj ter [`README_LOCAL_CLOUDLESS.sl.md`](README_LOCAL_CLOUDLESS.sl.md) in [`CLOUD-INTEGRATION.sl.md`](CLOUD-INTEGRATION.sl.md).

### 1. Klonirajte repozitorij

```bash
git clone https://github.com/ambientika-eu/ambientika-local-app.git
cd ambientika-local-app
```

### 2. Konfiguracija

```bash
cp .env.example .env
```

Nato uredite `.env`:

```env
AMBIENTIKA_EMAIL=deine@email.de
AMBIENTIKA_PASSWORD=deinPasswort
```

### 3. Zagon

```bash
docker compose up -d
```

### 4. Odprite aplikacijo

Brskalnik: **http://DEINE-IP:8080** (namesto `DEINE-IP` vnesite naslov IP svojega strežnika)

> Na telefonu: Dodaj na začetni zaslon → kot prava aplikacija!

### 5. Posodobitev

```bash
git pull --rebase --autostash
docker compose pull
docker compose up -d --build
```

`--rebase --autostash` ohrani vaše lastne spremembe (npr. v `docker-compose.yml`) in deluje tudi takrat, ko se navaden `git pull` ustavi s sporočilom »divergent branches«.

---

## 📱 Funkcije

| Funkcija | Stanje |
|---------|--------|
| Vse naprave na en pogled | ✅ |
| Preklop načina (HRV / Noč / Boost / Eco / Izklop) | ✅ |
| Upravljanje stopnje ventilatorja | ✅ |
| Temperatura / vlažnost / CO₂ v realnem času | ✅ |
| Prikaz alarma filtra | ✅ |
| **NeuraCell-X® – zaščita pred radonom (patent prijavljen)** | ✅ |
| **NeuraCell-X® – krmiljenje glede na rosišče** | ✅ |
| **Varuh free coolinga – najmanjša razlika, čas zadržanja, tipalo ob hiši, dnevnik** | ✅ |
| PWA – namestljiva na telefon in računalnik | ✅ |
| Način brez povezave (Service Worker) | ✅ |
| Posodobitve v živo prek WebSocket | ✅ |
| 100 % lokalno – brez strežnika v oblaku | ✅ |
| Skladno z GDPR | ✅ |

---

## 🛡️ NeuraCell-X® (patent prijavljen)

Aplikacija prinaša **NeuraCell-X®** – zaščitno tehnologijo Ambientika, za katero je prijavljen patent –
neposredno na svoj zavihek, povsem lokalno:

- ☢️ **Zaščita pred radonom.** Ob alarmu radona NeuraCell-X prevzame ventilatorje in jih krmili tako,
  da v prostoru nastane območje nadtlaka. Prikaz vrednosti radona (Bq/m³) in praga v živo.
- 💧 **Krmiljenje glede na rosišče.** Če bi prezračevanje povečalo vlažnost v prostoru, NeuraCell-X
  naprave **izklopi**; ob ugodnih razmerah jih znova sprosti. Prikaže
  rosišče znotraj in zunaj. **Zaščita pred radonom ima vedno prednost.**
- 🔄 **Natančna obnovitev.** Ko nobena zaščitna funkcija ni več aktivna, se za vsako napravo
  natančno obnovi prej aktivni način.
- 🧪 **Samopreizkus / ročni poseg** neposredno iz aplikacije s pritiskom na gumb.

> Dejanska logika teče v [MQTT Bridge](https://github.com/ambientika-eu/ambientika-mqtt-bridge)
> (tema stanja `ambientika/neuracell/state`). Aplikacija prikazuje stanje v živo in lahko
> sproži zaščito pred radonom ali zaporo zaradi rosišča prek `ambientika/radon/alarm` in
> `ambientika/dewpoint/block`.

**Nove končne točke API:** `GET /api/neuracell`, `POST /api/neuracell/radon` `{active}`,
`POST /api/neuracell/dewpoint` `{block}`.

---

## ❄️ Varuh free coolinga

Način SMART naprav primerja notranjo vrednost naprave Master z zunanjo vrednostjo
**vremenske postaje v okolici**. Ko sta si vrednosti blizu, o zagonu free coolinga odloča zgolj odstopanje
postaje – in naprave lahko hladijo, čeprav je zunaj topleje. Varuh to odločitev nadomesti lokalno, z zunanjo
vrednostjo, izmerjeno ob hiši:

| | |
|---|---|
| **Začetek** | znotraj > 24 °C **in** zunaj > 20 °C **in** znotraj − zunaj ≥ **3,0 K** |
| **Konec** | znotraj − zunaj < **1,0 K**, znotraj ≤ 23,5 °C ali zunaj ≤ 19,7 °C (20 °C − 0,3 K mrtvega pasu) |
| **Takoj** | zunanji zrak ni hladnejši od notranjega, ni veljavne zunanje vrednosti (starejša od 60 min), varuh izklopljen |
| **Čas zadržanja** | po vsakem preklopu najmanj **15 min** v novem stanju |

- V mirovanju naprave Master delujejo v načinu **AUTO** (rekuperacija toplote). Za hlajenje varuh nastavi
  **tok zraka Master→Slave** (podnevi stopnja 2, ponoči stopnja 1), kot to pri free coolingu počne tudi
  strojna programska oprema SMART; notranje tipalo je v spodnjem delu ohišja in zaznava temperaturo
  prostora, povprečena vrednost bridgea in histereza na koncu izravnata vpliv toka zraka
  (Slave→Master je mogoče izbrati kot `cool_mode`). Nato varuh **natančno** obnovi prejšnje stanje.
  Dokler je aktiven, na krmiljenih napravah način SMART nadomesti z načinom mirovanja (mogoče izklopiti).
- **Odporen v praksi:** zagon velja za potrjenega šele, ko naprava sporoči način hlajenja; ukaz, ki prispe
  z zamudo, se prevzame, nepotrjena vrnitev se ponovi (vidno kot »Restore not confirmed«). Po fazi zaščite
  NeuraCell-X ali prekinitvi bridgea velja varovalni rok; stari podatki naprave (> 10 min) ali bridge,
  javljen kot offline, blokirajo vsako odločitev, vrednosti MQTT retained se prezrejo.
- **Zunanja vrednost** – tipalo ob hiši ima vedno prednost, vremenska postaja je le rezerva:
  - MQTT `ambientika/weather` → `{"temperature": 21.4, "humidity": 60}` (Shelly, ESPHome,
    Home Assistant …) ali `ambientika/dewpoint/outdoor_temp` (samo število, ista tema kot
    izračun rosišča NeuraCell-X)
  - HTTP `POST /api/freecooling/outdoor` `{"temperature": 21.4, "humidity": 60, "kind": "sensor"}`
  - OpenWeatherMap, ki ga poizveduje zaledje (`OWM_API_KEY`, `OWM_LOCATION` v `.env`); tudi PWA sporoča
    svojo vrednost OpenWeatherMap kot rezervo
- Izklop, Odsotnost, Nadzor in ročno izbrani načini toka zraka ostanejo **nedotaknjeni**. Če kdo med
  hlajenjem spremeni način, se varuh za čas premora (60 min) umakne.
  **NeuraCell-X (radon/rosišče) ima vedno prednost.**
- **Dnevnik** – vsak preklop se zabeleži v SQLite (400 dni) z notranjo/zunanjo vrednostjo, virom in
  starostjo zunanje vrednosti, načinom prej/potem in razlogom ter ga je mogoče izvoziti kot CSV. Delovanje
  sistema je tako dokazljivo.

Vklop in nastavitev na zavihku **❄️ Free Cooling** aplikacije (ali `FREECOOLING_ENABLED=true`
v `.env`; vrednosti iz aplikacije imajo prednost in preživijo ponovni zagon). Privzeto varuh krmili vse
naprave **Master** – naprave Slave v območju sledijo svoji napravi Master; posamezne naprave je mogoče
izrecno izbrati. Nočna stopnja velja v temi (senzor mraka naprave) ali v stalnem nočnem času
(`22:00-06:00`, časovni pas `TZ`).

**API:** `GET /api/freecooling` (stanje), `GET|PUT /api/freecooling/config`,
`GET /api/freecooling/log` in `/log.csv`, `POST /api/freecooling/outdoor`,
`POST /api/freecooling/evaluate`.

---

## 🔌 REST API

API je dostopen na naslovu `http://DEINE-IP:8080/api`.  
Interaktivna dokumentacija: **http://DEINE-IP:8080/docs**

| Končna točka | Metoda | Opis |
|----------|---------|--------------|
| `/api/devices` | GET | Vse naprave s stanjem |
| `/api/devices/{id}` | GET | Posamezna naprava |
| `/api/devices/{id}/command` | POST | Pošlji ukaz |
| `/api/health` | GET | Stanje sistema |
| `/ws` | WebSocket | Posodobitve v živo |

### Primer: preklop načina

```bash
curl -X POST http://localhost:8080/api/devices/DEV001/command \
  -H "Content-Type: application/json" \
  -d '{"mode": "NIGHT"}'
```

### Primer: ventilator na 60 %

```bash
curl -X POST http://localhost:8080/api/devices/DEV001/command \
  -H "Content-Type: application/json" \
  -d '{"fanSpeed": 60}'
```

---

## 📁 Struktura projekta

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

## 🔧 Ročna namestitev (brez Dockerja)

```bash
# MQTT Broker
sudo apt install mosquitto mosquitto-clients

# Backend
cd backend
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8080

# Frontend: served by the backend itself (frontend/, or frontend/dist/ if present)
#           -> http://YOUR-IP:8080 ; opening index.html as a file does not work,
#           the app talks to the API at the same address
```

---

## 🌍 Povezave

- 🌐 [ambientika.eu](https://www.ambientika.eu)
- 📦 [MQTT Bridge](https://github.com/ambientika-eu/ambientika-mqtt-bridge)
- 🏠 [Dodatek za Home Assistant](https://github.com/ambientika-eu/ambientika-ha-addon)

---

## 📄 Licenca

MIT License – © Südwind GmbH (SUEDWIND S.R.L.)
