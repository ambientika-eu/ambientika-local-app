🌐 [DE](../README.md) · [EN](README.en.md) · **IT** · [FR](README.fr.md) · [ES](README.es.md) · [NL](README.nl.md) · [PL](README.pl.md) · [PT](README.pt.md) · [SV](README.sv.md) · [DA](README.da.md) · [CS](README.cs.md) · [SL](README.sl.md)

# Ambientika Local App 🏠

> **App locale per i dispositivi di ventilazione Ambientika – controllo nella rete domestica, opzionalmente 100% senza cloud.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](../LICENSE)
[![GitHub](https://img.shields.io/badge/GitHub-ambientika--eu-green)](https://github.com/ambientika-eu)

---

## 🎯 Che cos'è?

Una web app (PWA) completamente **locale** per il controllo dei dispositivi di ventilazione Ambientika –  
il controllo funziona interamente in locale nella rete domestica, senza trasmissione di dati a terzi. Il collegamento ai dispositivi è disponibile in due **modalità operative** (vedi sotto) — inclusa una variante **100% senza cloud** senza server cloud e senza connessione internet permanente.

L'app funziona nella rete domestica su un Raspberry Pi, un NAS o qualsiasi server Linux  
ed è raggiungibile tramite browser (smartphone e PC) – anche come app installabile.

---

## 🔀 Modalità operative

L'app e il controllo funzionano sempre in locale nella rete domestica. Per il **collegamento ai dispositivi** esistono due modalità:

- **Standard – Cloud-Bridge:** `docker-compose.yml` avvia il bridge `ambientika-mqtt-bridge`, che interroga il cloud Ambientika e mette a disposizione i dati in locale tramite MQTT. Richiede un accesso cloud una tantum (`AMBIENTIKA_EMAIL` / `AMBIENTIKA_PASSWORD`) e internet.
- **100% senza cloud – bridge locale:** `docker-compose.local.yml` comunica con i dispositivi tramite il bridge TCP locale (`ambientika_local_bridge.py`, porta 11000) direttamente nella LAN — **senza server cloud e senza connessione internet permanente**. Configurazione: [`README_LOCAL_CLOUDLESS.md`](README_LOCAL_CLOUDLESS.it.md) e [`CLOUD-INTEGRATION.md`](CLOUD-INTEGRATION.it.md).

La funzione di controllo del punto di rugiada / protezione dall'umidità funziona comunque in modo autonomo nel dispositivo ed è indipendente da entrambe le modalità.

## 🏗️ Architettura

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

> **Modalità standard (Cloud-Bridge).** Per il funzionamento 100% senza cloud vedi **Modalità operative** sopra, nonché `README_LOCAL_CLOUDLESS.md` e `CLOUD-INTEGRATION.md`.

### 1. Clonare il repository

```bash
git clone https://github.com/ambientika-eu/ambientika-local-app.git
cd ambientika-local-app
```

### 2. Configurazione

```bash
cp .env.example .env
```

Poi modificare `.env`:

```env
AMBIENTIKA_EMAIL=deine@email.de
AMBIENTIKA_PASSWORD=deinPasswort
```

### 3. Avvio

```bash
docker compose up -d
```

### 4. Aprire l'app

Browser: **http://DEINE-IP:8080**

> Sullo smartphone: Aggiungi alla schermata Home → come un'app nativa!

### 5. Aggiornamento

```bash
git pull --rebase --autostash
docker compose pull
docker compose up -d --build
```

`--rebase --autostash` conserva le tue modifiche (ad es. a `docker-compose.yml`) e funziona anche quando il solo `git pull` si interrompe con «divergent branches».

---

## 📱 Funzionalità

| Funzionalità | Stato |
|---------|--------|
| Tutti i dispositivi a colpo d'occhio | ✅ |
| Cambio modalità (HRV / Notte / Boost / Eco / Spento) | ✅ |
| Controllo della velocità della ventola | ✅ |
| Temperatura / Umidità / CO₂ in tempo reale | ✅ |
| Visualizzazione allarme filtro | ✅ |
| **NeuraCell-X® – Protezione dal radon (brevetto in corso di registrazione)** | ✅ |
| **NeuraCell-X® – Controllo del punto di rugiada** | ✅ |
| **Guardiano free cooling – differenza minima, tempo di mantenimento, sensore sulla casa, registro** | ✅ |
| PWA – installabile su smartphone e PC | ✅ |
| Modalità offline (Service Worker) | ✅ |
| Aggiornamenti live via WebSocket | ✅ |
| 100% locale – nessun server cloud | ✅ |
| Conforme al GDPR | ✅ |

---

## 🛡️ NeuraCell-X® (brevetto in corso di registrazione)

L'app porta **NeuraCell-X®** – la tecnologia di protezione di Ambientika in corso di registrazione brevettuale –
direttamente in una scheda dedicata, in modo completamente locale:

- ☢️ **Protezione dal radon.** In caso di allarme radon, NeuraCell-X prende il controllo dei
  ventilatori e li gestisce in modo che nell'ambiente si crei una zona in sovrapressione. Visualizzazione in tempo reale del valore di radon (Bq/m³) e della soglia.
- 💧 **Controllo del punto di rugiada.** Se la ventilazione dovesse aumentare l'umidità dell'ambiente, NeuraCell-X
  **spegne** i dispositivi; in condizioni favorevoli vengono riattivati. Visualizzazione del
  punto di rugiada interno/esterno. **La protezione dal radon ha sempre la precedenza.**
- 🔄 **Ripristino esatto.** Quando tutte le funzioni di protezione sono inattive, viene ripristinata esattamente
  per ciascun dispositivo la modalità precedentemente attiva.
- 🧪 **Autotest / forzatura manuale** direttamente dall'app con la pressione di un pulsante.

> La logica vera e propria viene eseguita nella [MQTT Bridge](https://github.com/ambientika-eu/ambientika-mqtt-bridge)
> (topic di stato `ambientika/neuracell/state`). L'app mostra lo stato in tempo reale e può
> attivare la protezione dal radon o il blocco per punto di rugiada tramite `ambientika/radon/alarm` e
> `ambientika/dewpoint/block`.

**Nuovi endpoint API:** `GET /api/neuracell`, `POST /api/neuracell/radon` `{active}`,
`POST /api/neuracell/dewpoint` `{block}`.

---

## ❄️ Guardiano free cooling

La modalità SMART delle unità confronta il valore interno del master con il valore esterno di una
**stazione meteo nei dintorni**. Quando i due valori sono vicini, è la sola deviazione della stazione a
decidere se il free cooling parte – e le unità possono raffrescare anche se fuori fa più caldo. Il
guardiano sostituisce questa decisione in locale, con un valore esterno misurato sulla casa:

| | |
|---|---|
| **Avvio** | interno > 24 °C **e** esterno > 20 °C **e** interno − esterno ≥ **3,0 K** |
| **Fine** | interno − esterno < **1,0 K**, interno ≤ 23,5 °C oppure esterno ≤ 19,7 °C (20 °C − 0,3 K di banda morta) |
| **Subito** | aria esterna non più fresca di quella interna, nessun valore esterno valido (più vecchio di 60 min), guardiano spento |
| **Tempo di mantenimento** | dopo ogni commutazione almeno **15 min** nel nuovo stato |

- A riposo i master funzionano in **AUTO** (recupero di calore). Per raffrescare il guardiano imposta il
  **flusso d'aria Master→Slave** (di giorno livello 2, di notte livello 1), come fa anche il firmware SMART
  per il free cooling; il sensore interno si trova nella parte bassa dell'involucro e rileva la temperatura
  ambiente, il valore mediato del bridge e l'isteresi alla fine compensano l'influenza del flusso d'aria
  (Slave→Master è selezionabile come `cool_mode`). Dopo, il guardiano ripristina **esattamente** lo stato
  precedente. Finché è attivo sostituisce SMART sulle unità comandate con la modalità di riposo (disattivabile).
- **Robusto nella pratica:** un avvio vale come confermato solo quando l'unità segnala la modalità di
  raffrescamento; un comando arrivato in ritardo viene recepito, un ripristino non confermato viene ripetuto
  (visibile come «Ripristino non confermato»). Dopo una fase di protezione NeuraCell-X o un'interruzione del
  bridge vale un periodo di attesa; dati dell'unità non recenti (> 10 min) o un bridge segnalato offline
  bloccano ogni decisione, i valori MQTT retained vengono ignorati.
- **Valore esterno** – un sensore sulla casa ha sempre la precedenza, una stazione meteo è solo la riserva:
  - MQTT `ambientika/weather` → `{"temperature": 21.4, "humidity": 60}` (Shelly, ESPHome,
    Home Assistant …) oppure `ambientika/dewpoint/outdoor_temp` (solo il numero, lo stesso topic
    del calcolo del punto di rugiada di NeuraCell-X)
  - HTTP `POST /api/freecooling/outdoor` `{"temperature": 21.4, "humidity": 60, "kind": "sensor"}`
  - OpenWeatherMap interrogato dal backend (`OWM_API_KEY`, `OWM_LOCATION` in `.env`); anche la PWA comunica
    il suo valore OpenWeatherMap come riserva
- Spento, Fuori casa, Sorveglianza e le modalità di flusso d'aria scelte a mano **non vengono toccati**. Se
  qualcuno cambia modalità durante il raffrescamento, il guardiano si ritira per una pausa (60 min).
  **NeuraCell-X (radon/punto di rugiada) ha sempre la precedenza.**
- **Registro** – ogni commutazione viene registrata in SQLite (400 giorni) con valore interno/esterno, fonte
  ed età del valore esterno, modalità prima/dopo e motivo, ed è esportabile come CSV. Il funzionamento
  dell'impianto è così documentabile.

Si attiva e si regola nella scheda **❄️ Free Cooling** dell'app (oppure con `FREECOOLING_ENABLED=true`
in `.env`; i valori dell'app hanno la precedenza e sopravvivono a un riavvio). Per impostazione predefinita il
guardiano comanda tutti i **master** – gli slave di una zona seguono il loro master; singole unità si possono
selezionare espressamente. Il livello notturno vale al buio (sensore crepuscolare dell'unità) oppure in un
orario notturno fisso (`22:00-06:00`, fuso orario `TZ`).

**API:** `GET /api/freecooling` (stato), `GET|PUT /api/freecooling/config`,
`GET /api/freecooling/log` e `/log.csv`, `POST /api/freecooling/outdoor`,
`POST /api/freecooling/evaluate`.

---

## 🔌 REST API

L'API è raggiungibile all'indirizzo `http://DEINE-IP:8080/api`.  
Documentazione interattiva: **http://DEINE-IP:8080/docs**

| Endpoint | Metodo | Descrizione |
|----------|---------|--------------|
| `/api/devices` | GET | Tutti i dispositivi con stato |
| `/api/devices/{id}` | GET | Singolo dispositivo |
| `/api/devices/{id}/command` | POST | Invia comando |
| `/api/health` | GET | Stato del sistema |
| `/ws` | WebSocket | Aggiornamenti live |

### Esempio: cambio modalità

```bash
curl -X POST http://localhost:8080/api/devices/DEV001/command \
  -H "Content-Type: application/json" \
  -d '{"mode": "NIGHT"}'
```

### Esempio: ventola al 60%

```bash
curl -X POST http://localhost:8080/api/devices/DEV001/command \
  -H "Content-Type: application/json" \
  -d '{"fanSpeed": 60}'
```

---

## 📁 Struttura del progetto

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

## 🔧 Installazione manuale (senza Docker)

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

## 🌍 Link

- 🌐 [ambientika.eu](https://www.ambientika.eu)
- 📦 [MQTT Bridge](https://github.com/ambientika-eu/ambientika-mqtt-bridge)
- 🏠 [HA Add-on](https://github.com/ambientika-eu/ambientika-ha-addon)

---

## 📄 Licenza

MIT License – © Südwind GmbH (SUEDWIND S.R.L.)
