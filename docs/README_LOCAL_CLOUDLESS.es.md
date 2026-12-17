🌐 [DE](README_LOCAL_CLOUDLESS.de.md) · [EN](../README_LOCAL_CLOUDLESS.md) · [IT](README_LOCAL_CLOUDLESS.it.md) · [FR](README_LOCAL_CLOUDLESS.fr.md) · **ES** · [NL](README_LOCAL_CLOUDLESS.nl.md) · [PL](README_LOCAL_CLOUDLESS.pl.md) · [PT](README_LOCAL_CLOUDLESS.pt.md) · [SV](README_LOCAL_CLOUDLESS.sv.md) · [DA](README_LOCAL_CLOUDLESS.da.md) · [CS](README_LOCAL_CLOUDLESS.cs.md) · [SL](README_LOCAL_CLOUDLESS.sl.md)

# Ambientika Local App – modo de funcionamiento local sin servidor

> **Encuadre.** El modo de funcionamiento recomendado de la Local App es el bridge en
> la nube (`docker-compose.yml`): probado en campo y previsto para el funcionamiento
> habitual. El modo local aquí descrito está pensado para **usuarios avanzados que
> quieren gestionar su instalación con independencia del servidor Ambientika**,
> completamente sin la nube. Además mantiene la instalación operativa cuando el
> servidor Ambientika no está accesible — durante ventanas de mantenimiento,
> incidencias de red o en edificios en los que no se prevé una conexión permanente a
> internet.

En este modo, la Ambientika Local App (FastAPI + PWA) gobierna la instalación **sin
servidor Ambientika y sin conexión a internet**. Frente al modo estándar solo cambia
la conexión con los equipos: el bridge que consulta el servidor se sustituye por un
**bridge local** que se dirige a las unidades de ventilación directamente en la red
doméstica mediante su protocolo TCP nativo (puerto 11000).

```
Modo estándar:  Equipo → servidor Ambientika → bridge en la nube → MQTT → app
Modo local:     Equipo → bridge local (TCP 11000) → MQTT → app        ← sin servidor
```

Se mantiene todo el alcance funcional:

- supervisión y control de los equipos (modo, ventilador, sensores, punto de rocío)
- **ejecución del programa semanal**
- **NeuraCell-X**: protección frente al radón (prioritaria) y **control del punto de
  rocío**, con restauración exacta del modo activo anteriormente

El backend de la Local App y la PWA se utilizan **sin modificaciones** — el bridge
local publica los mismos topics y el mismo vocabulario de campos que el modo estándar
(nombres de modo `SMART/HRV/NIGHT/ECO/BOOST/OFF`, `fanSpeed` 0–100 %, `airQuality`
int, `filterAlarm` bool, además de `dewPoint`).

## Componentes

Solo se sustituye la conexión con los equipos; la app y la lógica de control no
cambian.

```
docker-compose.local.yml          # stack sin consulta al servidor
Dockerfile.bridge                 # imagen del bridge local
ambientika_local_bridge.py        # bridge local (TCP ↔ MQTT)
mosquitto/config/mosquitto.conf   # configuración del broker local
env.local.example.txt             # plantilla de configuración (sin credenciales de servidor)
```

## Ejecutar

```bash
docker compose -f docker-compose.local.yml up -d --build
# PWA:  http://<host>:8080
```

## Apuntar los dispositivos a este host (obligatorio, una sola vez)

Los dispositivos se conectan al host que se haya escrito durante el aprovisionamiento por BLE:

1. **Reaprovisionamiento por BLE:** escribe `H_<host-ip>:11000`, `S_<ssid>`,
   `P_<wifi-pw>` en cada dispositivo.
2. **Ruta estática / DNAT:** redirige `185.214.203.87/32` → este host y añade un
   alias de IP para que el host acepte los paquetes destinados a la IP de la nube.

Más detalles en `CLOUD-INTEGRATION.md`.

## Temas MQTT

| Tema | Dir | Significado |
|-------|-----|---------|
| `ambientika/<serial>/status` | out | estado del dispositivo (JSON, vocabulario de la aplicación + `dewPoint`) |
| `ambientika/<serial>/availability` | out | `online` / `offline` |
| `ambientika/<serial>/set` | in | comando `{mode, fanSpeed, ...}` |
| `ambientika/<serial>/schedule/set` | in | programa semanal completo (desde la aplicación) |
| `ambientika/<serial>/schedule/<day>/set` | in | franjas de un día |
| `ambientika/neuracell/state` | out | estado en directo de NeuraCell-X (JSON) |
| `ambientika/radon/alarm` | in | `ON`/`OFF` — fuerza / desactiva la protección contra radón |
| `ambientika/radon/value` | in | lectura de radón (Bq/m³) — se activa automáticamente al alcanzar el umbral |
| `ambientika/dewpoint/block` | in | `ON`/`OFF` — fuerza / libera el bloqueo del punto de rocío |
| `ambientika/weather` | in | `{"temperature": t, "humidity": rh}` aire EXTERIOR |

## Programa semanal

Activado por flanco: cuando una franja pasa a estar activa para el día de la semana y la hora actuales, el
bridge aplica su `mode` (+ `fanSpeed`, o mantiene la velocidad actual si la franja
no tiene ninguna) exactamente **una vez**, de modo que no interfiere con un cambio manual dentro de una franja. El
programa se suspende mientras haya una protección de NeuraCell-X activa.

## NeuraCell-X (radón + punto de rocío)

Prioridad: **radón > punto de rocío > normal**. En la primera transición a cualquier
protección, el bridge guarda el modo/ventilador actual de cada dispositivo como referencia; cuando todas
las protecciones se desactivan, realiza una **restauración exacta**.

Cada restauración se **confirma con el siguiente estado de la unidad**. Si todavía muestra un modo de protección (OFF / impulsión) — porque estaba desconectada al liberar o su conexión cayó sin aviso — la restauración se reenvía (máx. 3 veces, al menos 20 s entre intentos). Si muestra otro modo, alguien lo cambió entretanto y ese cambio prevalece. Con `STATE_FILE` sobrevive a un **reinicio del bridge**: una protección activa sigue activa hasta que vuelve la entrada que la causó, como máximo `NC_INPUT_TTL`.

- **Protección contra radón** — se activa cuando `radon/alarm=ON` o `radon/value ≥
  RADON_THRESHOLD`. NeuraCell-X genera una zona de sobrepresión en la estancia (ajuste: `RADON_PROTECT_MODE` / `RADON_PROTECT_FAN`).
  Los comandos `/set` normales se suprimen mientras está activa.
- **Control del punto de rocío (Taupunktsteuerung)** — se activa cuando `dewpoint/block=ON`, o
  automáticamente cuando el punto de rocío **exterior** es igual o superior al punto de rocío interior
  (menos `DEWPOINT_MARGIN`), es decir, cuando ventilar añadiría humedad. Todos los dispositivos →
  `OFF`. Necesita datos exteriores en `ambientika/weather`; sin ellos, solo funciona la
  anulación manual. El punto de rocío interior se calcula a partir de la temperatura y la humedad de cada dispositivo
  (fórmula de Magnus).

## Home Assistant: perfil add-on

Con `HA_DISCOVERY_PROFILE=addon` el bridge local ofrece las unidades a Home Assistant exactamente
como el add-on **Ambientika MQTT Bridge**: mismos topics de discovery y `unique_id`, mismo topic de
estado `ambientika/<serie>/state` con las mismas claves y valores (`Smart`, `AwayHome`,
`ManualHeatRecovery`, `Intake` …, `Low` / `Medium` / `High`), mismos topics de comando
`ambientika/<serie>/set/<atributo>` y el botón de reinicio del filtro. Home Assistant conserva los
ID de entidad: las automatizaciones, scripts y paneles creados con el add-on siguen funcionando
tras el paso al funcionamiento local.

1. Detener el add-on — en un broker funciona o el add-on o el bridge local.
2. Apuntar `MQTT_BROKER` / `MQTT_PORT` / `MQTT_USER` / `MQTT_PASSWORD` al broker de Home Assistant.
3. Definir `HA_DISCOVERY_PROFILE=addon` y, para conservar los nombres de las estancias, `ADDON_DEVICE_NAMES={"<SERIE>": "<estancia>"}`.
4. Redirigir las unidades a este host (ver arriba).

Los comandos que llegan para una unidad en menos de 0,8 s se le envían como un único comando.
Diferencias con el add-on: un esclavo acoplado muestra su propio modo (el add-on el de su
maestro); "Failed Polls" cuenta las conexiones perdidas de la unidad; NeuraCell-X usa las entradas
del bridge local (`ambientika/radon/…`, `ambientika/dewpoint/block`, `ambientika/weather`) y
publica su estado para Home Assistant en `ambientika/neuracell/addon_state`; el sensor de
diagnóstico "Filter Reset Status" no se ofrece.

## Configuración (env)

| Var | Valor predeterminado | Significado |
|-----|---------|---------|
| `MQTT_BROKER` / `MQTT_PORT` | `mqtt` / `1883` | broker |
| `MQTT_PREFIX` | `ambientika` | prefijo de tema (mantén `ambientika` para que coincida con la aplicación) |
| `LOCAL_TCP_PORT` | `11000` | puerto al que se conectan los dispositivos |
| `SETUP_DEVICES` | — | configuración por unidad; **sin entrada no se escribe ninguna configuración** — los roles y zonas de la app oficial no se tocan. JSON: `{"<SERIAL>": {"role": 0, "zone": 0, "house": <HOUSE-ID>}}` — rol, zona (0–15) y casa son obligatorios |
| `SETUP_ALLOW_ROLE_CHANGE` | `false` | una configuración que cambiaría el rol maestro/esclavo informado se rechaza sin `true` |
| `SEND_SETUP` | `false` | configuración global antigua, solo para **una unidad**; solo cambia un rol informado con `SETUP_ALLOW_ROLE_CHANGE=true` |
| `HOUSE_ID` / `DEVICE_ROLE` / `DEVICE_ZONE` | `1` / `0` / `0` | destino de la configuración global antigua (`SEND_SETUP=true`) |
| `SCHEDULER_ENABLED` / `SCHEDULER_TICK` | `true` / `30` | ejecutor del programa |
| `NEURACELL_ENABLED` / `NEURACELL_TICK` | `true` / `60` | controlador de radón y punto de rocío |
| `RADON_THRESHOLD` | `100` | umbral de activación automática en Bq/m³ |
| `DEWPOINT_ENABLED` / `DEWPOINT_MARGIN` | `true` / `1.0` | punto de rocío automático + histéresis en °C |
| `RADON_PROTECT_MODE` / `RADON_PROTECT_FAN` | `8` / `0` | INTAKE / LOW |
| `STATE_FILE` | — | archivo de valores base / restauraciones pendientes (compose: `/data/local_bridge_state.json`); vacío = solo memoria |
| `PENDING_RESTORE_TTL` | `86400` | durante cuánto tiempo se restaura aún una unidad desconectada al liberar (s) |
| `HA_DISCOVERY` | `false` | publica el discovery de Home Assistant (no lo necesita la aplicación) |
| `HA_DISCOVERY_PROFILE` | `local` | `addon`: entidades, valores y comandos del add-on de Home Assistant (activa el discovery) |
| `ADDON_DEVICE_NAMES` | *(vacío)* | nombres de las unidades para el perfil add-on, JSON `{"<SERIE>": "<nombre>"}` |
| `DISCOVERY_PREFIX` | `homeassistant` | prefijo de discovery de Home Assistant |
| `AVERAGE_WINDOW_MIN` | `30` | ventana de temperatura / humedad promediadas (minutos) |
| `MQTT_USER` / `MQTT_PASSWORD` | — | acceso al broker |

## Aseguramiento de la calidad

- ✅ Códec de transmisión byte a byte conforme a die Protokollspezifikation (temperatura y RSSI decodificadas
  **con signo**).
- ✅ Ida y vuelta del vocabulario de la aplicación (nombres de modo, fanSpeed %, punto de rocío).
- ✅ Programa semanal: la activación por flanco aplica las franjas una vez; sin efecto en caso contrario; horas
  normalizadas a `HH:MM`.
- ✅ NeuraCell-X: prioridad del radón, supresión de comandos, punto de rocío automático y manual
  con **histéresis de ±margen**, y **restauración exacta** del modo previo a la protección
  (referencia tomada del último objetivo normal, no del eco del dispositivo).
- ✅ Concurrencia reforzada: un único bloqueo serializa comando/programa/NeuraCell,
  el estado de protección se confirma **antes** de cualquier escritura de protección, los bucles de dispositivo
  iteran sobre instantáneas, las escrituras se serializan por dispositivo.
- ✅ Robustez: el encuadre TCP se resincroniza tras un byte erróneo; se rechazan las
  cargas útiles `weather` con formato incorrecto; la reconexión conserva el estado del dispositivo; las entradas de radón/tiempo
  más antiguas que `NC_INPUT_TTL` se tratan como desconocidas; last-will de MQTT + apagado limpio.
- ✅ Seguridad: configuración solo por unidad, nunca un cambio silencioso de rol maestro/esclavo; solo códigos confirmados; sin datos meteorológicos; tramas de 19 y 21 bytes.
- ✅ Conjunto de regresión: **220 pruebas unitarias/de integración** (`test_bridge.py`,
  `test_integration.py`, `test_newfindings.py`, `test_addon_profile.py`).
- ✅ Prueba completa de extremo a extremo a través de un **broker MQTT real** con un dispositivo simulado
  (`smoke_test.py`, 12/13 — check 8 "offline after shutdown" open): estado + comando + programa + protección/supresión/
  restauración de radón + punto de rocío + resincronización de encuadre + apagado.
- ✅ `docker compose config` válido; no hay credenciales de la nube en ninguna parte del stack.
- ✅ API de callbacks de paho-mqtt 2.x (VERSION2), se mantiene la compatibilidad con 1.x.

## Parametrización

Las asignaciones de modo y ventilador, así como los umbrales de protección frente a
radón y punto de rocío, vienen preconfigurados con valores seguros para la aplicación
y se pueden adaptar por proyecto en `ambientika_local_bridge.py` (dos tablas de
asignación y los campos `Config`): `BOOST→TIMED_EXPULSION`, `ECO→AUTO`,
`HRV→MANUAL_HEAT_RECOVERY`, los umbrales de los niveles de ventilación así como
`RADON_THRESHOLD` y `DEWPOINT_MARGIN`. Los valores límite específicos del edificio —
en particular los umbrales de radón exigidos por la administración — deben fijarse en
la puesta en servicio.

## Estado de publicación

El modo local se suministra como **entrega controlada (modo de observación)**: la
validación en campo sobre todo el parque de firmware desplegado aún no ha concluido y
el retorno de las instalaciones se incorpora de forma continua a la validación. Para
el funcionamiento habitual, el bridge en la nube sigue siendo la variante recomendada;
el modo local está pensado para usuarios avanzados que quieren ser independientes del
servidor, y es el nivel de respaldo para el caso de que el servidor no esté accesible.
Rogamos comunicar el retorno a través de las issues de este repositorio.