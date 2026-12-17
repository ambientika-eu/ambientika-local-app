🌐 [DE](../README.md) · [EN](README.en.md) · [IT](README.it.md) · [FR](README.fr.md) · **ES** · [NL](README.nl.md) · [PL](README.pl.md) · [PT](README.pt.md) · [SV](README.sv.md) · [DA](README.da.md) · [CS](README.cs.md) · [SL](README.sl.md)

# Ambientika Local App 🏠

> **Aplicación local para dispositivos de ventilación Ambientika: control en la red doméstica, opcionalmente 100% sin nube.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](../LICENSE)
[![GitHub](https://img.shields.io/badge/GitHub-ambientika--eu-green)](https://github.com/ambientika-eu)

---

## 🎯 ¿Qué es esto?

Una aplicación web (PWA) totalmente **local** para controlar los dispositivos de ventilación Ambientika:  
el control se ejecuta por completo de forma local en la red doméstica, sin transmitir datos a terceros. La conexión de los dispositivos ofrece dos **modos de funcionamiento** (véase más abajo), incluida una variante **100% sin nube** sin servidor en la nube y sin conexión permanente a internet.

La aplicación se ejecuta en la red doméstica en una Raspberry Pi, un NAS o cualquier servidor Linux  
y es accesible desde el navegador (móvil y PC), incluso como aplicación instalable.

---

## 🔀 Modos de funcionamiento

La aplicación y el control se ejecutan siempre de forma local en la red doméstica. Para la **conexión de los dispositivos** hay dos modos:

- **Estándar – Cloud-Bridge:** `docker-compose.yml` inicia la `ambientika-mqtt-bridge`, que consulta la nube de Ambientika y proporciona los datos localmente mediante MQTT. Requiere un inicio de sesión único en la nube (`AMBIENTIKA_EMAIL` / `AMBIENTIKA_PASSWORD`) e internet.
- **100% sin nube – bridge local:** `docker-compose.local.yml` se comunica con los dispositivos a través del bridge TCP local (`ambientika_local_bridge.py`, puerto 11000) directamente en la LAN, **sin servidor en la nube y sin conexión permanente a internet**. Configuración: [`README_LOCAL_CLOUDLESS.md`](README_LOCAL_CLOUDLESS.es.md) y [`CLOUD-INTEGRATION.md`](CLOUD-INTEGRATION.es.md).

La función de punto de rocío/protección contra la humedad funciona de todos modos de forma autónoma en el dispositivo y es independiente de ambos.

## 🏗️ Arquitectura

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

## ⚡ Inicio rápido (Docker Compose)

> **Modo estándar (Cloud-Bridge).** Para el funcionamiento 100% sin nube, consulta **Modos de funcionamiento** más arriba, así como `README_LOCAL_CLOUDLESS.md` y `CLOUD-INTEGRATION.md`.

### 1. Clonar el repositorio

```bash
git clone https://github.com/ambientika-eu/ambientika-local-app.git
cd ambientika-local-app
```

### 2. Configuración

```bash
cp .env.example .env
```

Después, edita `.env`:

```env
AMBIENTIKA_EMAIL=deine@email.de
AMBIENTIKA_PASSWORD=deinPasswort
```

### 3. Iniciar

```bash
docker compose up -d
```

### 4. Abrir la aplicación

Navegador: **http://DEINE-IP:8080**

> En el móvil: añade a la pantalla de inicio → ¡como una aplicación nativa!

### 5. Actualizar

```bash
git pull --rebase --autostash
docker compose pull
docker compose up -d --build
```

`--rebase --autostash` conserva tus propios cambios (p. ej. en `docker-compose.yml`) y también funciona cuando `git pull` por sí solo se detiene con «divergent branches».

---

## 📱 Funciones

| Función | Estado |
|---------|--------|
| Todos los dispositivos de un vistazo | ✅ |
| Cambiar de modo (HRV / Noche / Boost / Eco / Apagado) | ✅ |
| Controlar la velocidad del ventilador | ✅ |
| Temperatura / humedad / CO₂ en tiempo real | ✅ |
| Indicación de alarma de filtro | ✅ |
| **NeuraCell-X® – Protección contra radón (patente en trámite)** | ✅ |
| **NeuraCell-X® – Control del punto de rocío** | ✅ |
| **Guardián del free cooling – diferencia mínima, tiempo de mantenimiento, sensor en la casa, registro** | ✅ |
| PWA – instalable en móvil y PC | ✅ |
| Modo sin conexión (Service Worker) | ✅ |
| Actualizaciones en directo por WebSocket | ✅ |
| 100% local – sin servidor en la nube | ✅ |
| Conforme al RGPD | ✅ |

---

## 🛡️ NeuraCell-X® (patente en trámite)

La aplicación lleva **NeuraCell-X®** – la tecnología de protección de Ambientika con patente en trámite –
directamente a su propia pestaña, totalmente en local:

- ☢️ **Protección contra radón.** En caso de alarma de radón, NeuraCell-X toma el control de los
  ventiladores y los ajusta para que se forme una zona de sobrepresión en la estancia. Visualización en directo del valor de radón (Bq/m³) y el umbral.
- 💧 **Control del punto de rocío.** Si ventilar aumentara la humedad ambiente, NeuraCell-X
  **apaga** los dispositivos; con buenas condiciones se vuelve a liberar. Visualización del
  punto de rocío interior/exterior. **La protección contra radón tiene siempre prioridad.**
- 🔄 **Restauración exacta.** Cuando todas las funciones de protección están inactivas, se restaura
  exactamente el modo que estaba activo antes en cada dispositivo.
- 🧪 **Autotest / anulación manual** directamente desde la aplicación con solo pulsar un botón.

> La lógica propiamente dicha se ejecuta en la [MQTT Bridge](https://github.com/ambientika-eu/ambientika-mqtt-bridge)
> (tema de estado `ambientika/neuracell/state`). La aplicación muestra el estado en directo y puede
> activar la protección contra radón o el bloqueo del punto de rocío mediante `ambientika/radon/alarm` y
> `ambientika/dewpoint/block`.

**Nuevos endpoints de la API:** `GET /api/neuracell`, `POST /api/neuracell/radon` `{active}`,
`POST /api/neuracell/dewpoint` `{block}`.

---

## ❄️ Guardián del free cooling

El modo SMART de los equipos compara el valor interior del master con el valor exterior de una
**estación meteorológica de los alrededores**. Cuando ambos están próximos, la desviación de la estación
decide por sí sola si arranca el free cooling, y los equipos pueden enfriar aunque fuera haga más calor. El
guardián sustituye esa decisión en local, con un valor exterior medido en la casa:

| | |
|---|---|
| **Inicio** | interior > 24 °C **y** exterior > 20 °C **e** interior − exterior ≥ **3,0 K** |
| **Fin** | interior − exterior < **1,0 K**, interior ≤ 23,5 °C o exterior ≤ 19,7 °C (20 °C − 0,3 K de banda muerta) |
| **De inmediato** | aire exterior no más fresco que el interior, ningún valor exterior válido (más antiguo de 60 min), guardián apagado |
| **Tiempo de mantenimiento** | tras cada conmutación, al menos **15 min** en el nuevo estado |

- En reposo los masters funcionan en **AUTO** (recuperación de calor). Para enfriar, el guardián ajusta el
  **flujo de aire Master→Slave** (nivel 2 de día, nivel 1 de noche), como hace también el firmware SMART en
  el free cooling; el sensor interior está en la parte baja de la carcasa y capta la temperatura ambiente, el
  valor promediado del bridge y la histéresis al final compensan la influencia del flujo de aire
  (Slave→Master se puede elegir como `cool_mode`). Después, el guardián restablece **exactamente** el estado
  anterior. Mientras está activo sustituye SMART en los equipos controlados por el modo de reposo (desactivable).
- **Robusto en la práctica:** un inicio solo cuenta como confirmado cuando el equipo comunica el modo de
  enfriamiento; una orden que llega tarde se asume, un restablecimiento no confirmado se repite (visible como
  «Restore not confirmed»). Tras una fase de protección de NeuraCell-X o una interrupción del bridge se aplica
  un periodo de gracia; datos antiguos del equipo (> 10 min) o un bridge comunicado como offline bloquean
  cualquier decisión, los valores MQTT retained se ignoran.
- **Valor exterior** – un sensor en la casa siempre tiene prioridad, una estación meteorológica es solo el
  respaldo:
  - MQTT `ambientika/weather` → `{"temperature": 21.4, "humidity": 60}` (Shelly, ESPHome,
    Home Assistant …) o `ambientika/dewpoint/outdoor_temp` (solo el número, el mismo topic que
    el cálculo del punto de rocío de NeuraCell-X)
  - HTTP `POST /api/freecooling/outdoor` `{"temperature": 21.4, "humidity": 60, "kind": "sensor"}`
  - OpenWeatherMap consultado por el backend (`OWM_API_KEY`, `OWM_LOCATION` en `.env`); la PWA comunica
    también su valor de OpenWeatherMap como respaldo
- Apagado, Fuera de casa, Vigilancia y los modos de flujo de aire elegidos a mano **no se tocan**. Si alguien
  cambia de modo durante el enfriamiento, el guardián se retira durante una pausa (60 min).
  **NeuraCell-X (radón/punto de rocío) siempre tiene prioridad.**
- **Registro** – cada conmutación se guarda en SQLite (400 días) con el valor interior/exterior, la fuente y
  la antigüedad del valor exterior, el modo antes/después y el motivo, y se puede exportar como CSV. Así el
  funcionamiento de la instalación queda documentado.

Se activa y se ajusta en la pestaña **❄️ Free Cooling** de la app (o con `FREECOOLING_ENABLED=true`
en `.env`; los valores de la app prevalecen y sobreviven a un reinicio). Por defecto el guardián controla todos
los **masters**; los slaves de una zona siguen a su master, y se pueden seleccionar expresamente equipos
concretos. El nivel de noche se aplica en la oscuridad (sensor crepuscular del equipo) o en un horario nocturno
fijo (`22:00-06:00`, zona horaria `TZ`).

**API:** `GET /api/freecooling` (estado), `GET|PUT /api/freecooling/config`,
`GET /api/freecooling/log` y `/log.csv`, `POST /api/freecooling/outdoor`,
`POST /api/freecooling/evaluate`.

---

## 🔌 REST API

La API es accesible en `http://DEINE-IP:8080/api`.  
Documentación interactiva: **http://DEINE-IP:8080/docs**

| Endpoint | Método | Descripción |
|----------|---------|--------------|
| `/api/devices` | GET | Todos los dispositivos con estado |
| `/api/devices/{id}` | GET | Un solo dispositivo |
| `/api/devices/{id}/command` | POST | Enviar comando |
| `/api/health` | GET | Estado del sistema |
| `/ws` | WebSocket | Actualizaciones en directo |

### Ejemplo: cambiar de modo

```bash
curl -X POST http://localhost:8080/api/devices/DEV001/command \
  -H "Content-Type: application/json" \
  -d '{"mode": "NIGHT"}'
```

### Ejemplo: ventilador al 60%

```bash
curl -X POST http://localhost:8080/api/devices/DEV001/command \
  -H "Content-Type: application/json" \
  -d '{"fanSpeed": 60}'
```

---

## 📁 Estructura del proyecto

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

## 🔧 Instalación manual (sin Docker)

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

## 🌍 Enlaces

- 🌐 [ambientika.eu](https://www.ambientika.eu)
- 📦 [MQTT Bridge](https://github.com/ambientika-eu/ambientika-mqtt-bridge)
- 🏠 [HA Add-on](https://github.com/ambientika-eu/ambientika-ha-addon)

---

## 📄 Licencia

Licencia MIT – © Südwind GmbH (SUEDWIND S.R.L.)
