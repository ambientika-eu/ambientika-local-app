🌐 [DE](../README.md) · [EN](README.en.md) · [IT](README.it.md) · [FR](README.fr.md) · [ES](README.es.md) · [NL](README.nl.md) · [PL](README.pl.md) · **PT** · [SV](README.sv.md) · [DA](README.da.md) · [CS](README.cs.md) · [SL](README.sl.md)

# Ambientika Local App 🏠

> **App local para dispositivos de ventilação Ambientika – controlo na rede doméstica, opcionalmente 100% sem cloud.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](../LICENSE)
[![GitHub](https://img.shields.io/badge/GitHub-ambientika--eu-green)](https://github.com/ambientika-eu)

---

## 🎯 O que é isto?

Uma aplicação web (PWA) totalmente **local** para o controlo de dispositivos de ventilação Ambientika –  
o controlo é executado inteiramente de forma local na rede doméstica, sem partilha de dados com terceiros. A ligação aos dispositivos existe em dois **modos de funcionamento** (ver abaixo) — incluindo uma variante **100% sem cloud** sem servidor na cloud e sem ligação permanente à internet.

A app é executada na rede doméstica num Raspberry Pi, NAS ou em qualquer servidor Linux  
e está acessível através do navegador (telemóvel e PC) – também como app instalável.

---

## 🔀 Modos de funcionamento

A app e o controlo são sempre executados de forma local na rede doméstica. Para a **ligação aos dispositivos** existem dois modos:

- **Padrão – Cloud-Bridge:** o `docker-compose.yml` inicia a `ambientika-mqtt-bridge`, que consulta a cloud da Ambientika e disponibiliza os dados localmente por MQTT. Requer um registo único na cloud (`AMBIENTIKA_EMAIL` / `AMBIENTIKA_PASSWORD`) e internet.
- **100% sem cloud – bridge local:** o `docker-compose.local.yml` comunica com os dispositivos através da bridge TCP local (`ambientika_local_bridge.py`, porta 11000) diretamente na LAN — **sem servidor na cloud e sem ligação permanente à internet**. Configuração: [`README_LOCAL_CLOUDLESS.md`](README_LOCAL_CLOUDLESS.pt.md) e [`CLOUD-INTEGRATION.md`](CLOUD-INTEGRATION.pt.md).

A função de proteção contra ponto de orvalho/humidade é, de qualquer forma, executada de modo autónomo no dispositivo e é independente de ambos.

## 🏗️ Arquitetura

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

> **Modo padrão (Cloud-Bridge).** Para o funcionamento 100% sem cloud, ver **Modos de funcionamento** acima, bem como `README_LOCAL_CLOUDLESS.md` e `CLOUD-INTEGRATION.md`.

### 1. Clonar o repositório

```bash
git clone https://github.com/ambientika-eu/ambientika-local-app.git
cd ambientika-local-app
```

### 2. Configuração

```bash
cp .env.example .env
```

Depois, editar o `.env`:

```env
AMBIENTIKA_EMAIL=deine@email.de
AMBIENTIKA_PASSWORD=deinPasswort
```

### 3. Iniciar

```bash
docker compose up -d
```

### 4. Abrir a app

Navegador: **http://DEINE-IP:8080**

> No telemóvel: adicionar ao ecrã inicial → como uma app nativa!

### 5. Atualizar

```bash
git pull --rebase --autostash
docker compose pull
docker compose up -d --build
```

`--rebase --autostash` mantém as suas próprias alterações (p. ex. em `docker-compose.yml`) e funciona também quando o `git pull` sozinho para com «divergent branches».

---

## 📱 Funcionalidades

| Funcionalidade | Estado |
|---------|--------|
| Todos os dispositivos num relance | ✅ |
| Mudar de modo (HRV / Noite / Boost / Eco / Desligado) | ✅ |
| Controlar a velocidade do ventilador | ✅ |
| Temperatura / Humidade / CO₂ em tempo real | ✅ |
| Indicação de alarme de filtro | ✅ |
| **NeuraCell-X® – Proteção contra rádon (patente pendente)** | ✅ |
| **NeuraCell-X® – Controlo do ponto de orvalho** | ✅ |
| **Guardião do free cooling – diferença mínima, tempo de manutenção, sensor na casa, registo** | ✅ |
| PWA – instalável em telemóvel e PC | ✅ |
| Modo offline (Service Worker) | ✅ |
| Atualizações em direto por WebSocket | ✅ |
| 100% local – sem servidor na cloud | ✅ |
| Conforme ao RGPD | ✅ |

---

## 🛡️ NeuraCell-X® (patente pendente)

A app traz o **NeuraCell-X®** – a tecnologia de proteção da Ambientika com patente pendente –
diretamente para um separador próprio, totalmente local:

- ☢️ **Proteção contra rádon.** Em caso de alarme de rádon, o NeuraCell-X assume o controlo dos
  ventiladores e ajusta-os para que se forme uma zona de sobrepressão na divisão. Indicação em direto do valor de rádon (Bq/m³) e do limiar.
- 💧 **Controlo do ponto de orvalho.** Se ventilar aumentasse a humidade ambiente, o NeuraCell-X
  **desliga** os dispositivos; em boas condições, é novamente libertado. Indicação do
  ponto de orvalho interior/exterior. **A proteção contra rádon tem sempre prioridade.**
- 🔄 **Restauro exato.** Quando todas as funções de proteção estão inativas, o modo
  anteriormente ativo de cada dispositivo é restaurado com exatidão.
- 🧪 **Autoteste / sobreposição manual** diretamente a partir da app, ao toque de um botão.

> A lógica propriamente dita é executada na [MQTT Bridge](https://github.com/ambientika-eu/ambientika-mqtt-bridge)
> (tópico de estado `ambientika/neuracell/state`). A app mostra o estado em direto e pode
> acionar a proteção contra rádon ou o bloqueio por ponto de orvalho através de `ambientika/radon/alarm` e
> `ambientika/dewpoint/block`.

**Novos endpoints da API:** `GET /api/neuracell`, `POST /api/neuracell/radon` `{active}`,
`POST /api/neuracell/dewpoint` `{block}`.

---

## ❄️ Guardião do free cooling

O modo SMART das unidades compara o valor interior do master com o valor exterior de uma
**estação meteorológica nas proximidades**. Quando os dois estão próximos, é apenas o desvio da estação que
decide se o free cooling arranca – e as unidades podem arrefecer embora lá fora esteja mais quente. O
guardião substitui essa decisão localmente, com um valor exterior medido na casa:

| | |
|---|---|
| **Início** | interior > 24 °C **e** exterior > 20 °C **e** interior − exterior ≥ **3,0 K** |
| **Fim** | interior − exterior < **1,0 K**, interior ≤ 23,5 °C ou exterior ≤ 19,7 °C (20 °C − 0,3 K de banda morta) |
| **De imediato** | ar exterior não mais fresco do que o interior, nenhum valor exterior válido (mais antigo do que 60 min), guardião desligado |
| **Tempo de manutenção** | depois de cada comutação, pelo menos **15 min** no novo estado |

- Em repouso os masters funcionam em **AUTO** (recuperação de calor). Para arrefecer, o guardião define o
  **fluxo de ar Master→Slave** (nível 2 de dia, nível 1 de noite), tal como faz o firmware SMART no free
  cooling; o sensor interior fica na parte inferior da caixa e capta a temperatura ambiente, o valor médio do
  bridge e a histerese no fim compensam a influência do fluxo de ar
  (Slave→Master pode ser escolhido como `cool_mode`). Depois, o guardião repõe **exatamente** o estado
  anterior. Enquanto está ativo substitui o SMART nas unidades controladas pelo modo de repouso (desativável).
- **Robusto na prática:** um início só conta como confirmado quando a unidade comunica o modo de
  arrefecimento; um comando que chega atrasado é assumido, uma reposição não confirmada é repetida (visível
  como «Restore not confirmed»). Depois de uma fase de proteção NeuraCell-X ou de uma interrupção do bridge
  aplica-se um período de carência; dados antigos da unidade (> 10 min) ou um bridge comunicado como offline
  bloqueiam qualquer decisão, os valores MQTT retained são ignorados.
- **Valor exterior** – um sensor na casa tem sempre prioridade, uma estação meteorológica é apenas a reserva:
  - MQTT `ambientika/weather` → `{"temperature": 21.4, "humidity": 60}` (Shelly, ESPHome,
    Home Assistant …) ou `ambientika/dewpoint/outdoor_temp` (apenas o número, o mesmo tópico do
    cálculo do ponto de orvalho do NeuraCell-X)
  - HTTP `POST /api/freecooling/outdoor` `{"temperature": 21.4, "humidity": 60, "kind": "sensor"}`
  - OpenWeatherMap consultado pelo backend (`OWM_API_KEY`, `OWM_LOCATION` em `.env`); a PWA comunica
    também o seu valor OpenWeatherMap como reserva
- Desligado, Fora de casa, Vigilância e os modos de fluxo de ar escolhidos à mão **não são alterados**. Se
  alguém mudar de modo durante o arrefecimento, o guardião retira-se durante uma pausa (60 min).
  **O NeuraCell-X (radão/ponto de orvalho) tem sempre prioridade.**
- **Registo** – cada comutação fica registada em SQLite (400 dias) com o valor interior/exterior, a fonte e a
  idade do valor exterior, o modo antes/depois e o motivo, e pode ser exportada como CSV. O funcionamento da
  instalação fica assim documentado.

Ativa-se e ajusta-se no separador **❄️ Free Cooling** da app (ou com `FREECOOLING_ENABLED=true`
em `.env`; os valores da app prevalecem e sobrevivem a um reinício). Por predefinição o guardião controla todos
os **masters** – os slaves de uma zona seguem o seu master; unidades específicas podem ser selecionadas
expressamente. O nível noturno aplica-se no escuro (sensor crepuscular da unidade) ou num horário noturno
fixo (`22:00-06:00`, fuso horário `TZ`).

**API:** `GET /api/freecooling` (estado), `GET|PUT /api/freecooling/config`,
`GET /api/freecooling/log` e `/log.csv`, `POST /api/freecooling/outdoor`,
`POST /api/freecooling/evaluate`.

---

## 🔌 REST API

A API está acessível em `http://DEINE-IP:8080/api`.  
Documentação interativa: **http://DEINE-IP:8080/docs**

| Endpoint | Método | Descrição |
|----------|---------|--------------|
| `/api/devices` | GET | Todos os dispositivos com estado |
| `/api/devices/{id}` | GET | Dispositivo individual |
| `/api/devices/{id}/command` | POST | Enviar comando |
| `/api/health` | GET | Estado do sistema |
| `/ws` | WebSocket | Atualizações em direto |

### Exemplo: mudar de modo

```bash
curl -X POST http://localhost:8080/api/devices/DEV001/command \
  -H "Content-Type: application/json" \
  -d '{"mode": "NIGHT"}'
```

### Exemplo: ventilador a 60%

```bash
curl -X POST http://localhost:8080/api/devices/DEV001/command \
  -H "Content-Type: application/json" \
  -d '{"fanSpeed": 60}'
```

---

## 📁 Estrutura do projeto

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

## 🔧 Instalação manual (sem Docker)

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

## 📄 Licença

MIT License – © Südwind GmbH (SUEDWIND S.R.L.)
