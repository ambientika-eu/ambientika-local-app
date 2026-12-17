🌐 [DE](docs/README_LOCAL_CLOUDLESS.de.md) · **EN** · [IT](docs/README_LOCAL_CLOUDLESS.it.md) · [FR](docs/README_LOCAL_CLOUDLESS.fr.md) · [ES](docs/README_LOCAL_CLOUDLESS.es.md) · [NL](docs/README_LOCAL_CLOUDLESS.nl.md) · [PL](docs/README_LOCAL_CLOUDLESS.pl.md) · [PT](docs/README_LOCAL_CLOUDLESS.pt.md) · [SV](docs/README_LOCAL_CLOUDLESS.sv.md) · [DA](docs/README_LOCAL_CLOUDLESS.da.md) · [CS](docs/README_LOCAL_CLOUDLESS.cs.md) · [SL](docs/README_LOCAL_CLOUDLESS.sl.md)

# Ambientika Local App – local operating mode without the server

> **Scope.** The recommended operating mode of the Local App is the cloud bridge
> (`docker-compose.yml`): proven in the field and intended for regular operation. The
> local operating mode described here is for **power users who want to run their
> installation independently of the Ambientika server**, entirely without the cloud.
> It also keeps the installation operable when the Ambientika server cannot be
> reached — during maintenance windows, network outages, or in buildings where a
> permanent internet connection is not intended.

In this mode the Ambientika Local App (FastAPI + PWA) runs the installation **without
the Ambientika server and without an internet connection**. Compared to the standard
mode, only the device link changes: the bridge that polls the server is replaced by a
**local bridge** that addresses the ventilation units directly on the home network via
their native TCP protocol (port 11000).

```
Standard mode:  Unit → Ambientika server → cloud bridge → MQTT → app
Local mode:     Unit → local bridge (TCP 11000) → MQTT → app       ← no server
```

The full feature set is retained:

- device monitoring and control (mode, fan, sensors, dew point)
- **weekly schedule execution**
- **NeuraCell-X**: radon protection (priority) and **dew-point control**, with exact
  restore of the previously active mode

The Local App backend and PWA are used **unchanged** — the local bridge publishes the
same topics and the same field vocabulary as the standard mode (mode names
`SMART/HRV/NIGHT/ECO/BOOST/OFF`, `fanSpeed` 0–100 %, `airQuality` int, `filterAlarm`
bool, plus `dewPoint`).

## Components

Only the device link is exchanged; the app and the control logic stay the same.

```
docker-compose.local.yml          # stack without the server poller
Dockerfile.bridge                 # image for the local bridge
ambientika_local_bridge.py        # local bridge (TCP ↔ MQTT)
mosquitto/config/mosquitto.conf   # local broker configuration
env.local.example.txt             # configuration template (no server credentials)
```

## Run

```bash
docker compose -f docker-compose.local.yml up -d --build
# PWA:  http://<host>:8080
```

## Point the units at this host (required, one-time)

> **Commission first with the official Ambientika app** (pairing, rooms, zones,
> master/slave roles). The local bridge operates units that are already set up; it
> does not write roles or zones unless you list a unit in `SETUP_DEVICES`.

The units connect to whatever host was written during BLE provisioning:

1. **BLE re-provisioning:** write `H_<host-ip>:11000`, `S_<ssid>`,
   `P_<wifi-pw>` to each unit.
2. **Static route / DNAT:** redirect `185.214.203.87/32` → this host and add an
   IP alias so the host accepts packets for the cloud IP.

Details in `CLOUD-INTEGRATION.md`.

## MQTT topics

| Topic | Dir | Meaning |
|-------|-----|---------|
| `ambientika/<serial>/status` | out | device state (JSON, app vocabulary + `dewPoint`) |
| `ambientika/<serial>/availability` | out | `online` / `offline` |
| `ambientika/<serial>/set` | in | `{mode, fanSpeed, ...}` command |
| `ambientika/<serial>/schedule/set` | in | full weekly schedule (from the app) |
| `ambientika/<serial>/schedule/<day>/set` | in | one day's slots |
| `ambientika/neuracell/state` | out | NeuraCell-X live status (JSON) |
| `ambientika/radon/alarm` | in | `ON`/`OFF` — force / clear radon protection |
| `ambientika/radon/value` | in | radon reading (Bq/m³) — auto trips at threshold |
| `ambientika/dewpoint/block` | in | `ON`/`OFF` — force / release dew-point block |
| `ambientika/weather` | in | `{"temperature": t, "humidity": rh}` OUTDOOR air |

## Weekly schedule

Edge-triggered: when a slot becomes active for the current weekday/time, the
bridge applies its `mode` (+ `fanSpeed`, or keeps the current speed if the slot
has none) exactly **once**, so a manual change inside a slot is not fought. The
schedule is suspended while a NeuraCell-X protection is engaged.

## NeuraCell-X (radon + dew-point)

Priority: **radon > dew-point > normal**. On the first transition into any
protection the bridge saves each unit's current mode/fan as a baseline; when all
protections clear it performs an **exact restore**.

Every restore is **confirmed by the unit's next status**. If the unit still shows a
protective mode (OFF / INTAKE) — because it was offline at the release, or its connection
died silently — the restore is sent again (at most 3 times, at least 20 s apart). If the unit
shows any other mode, someone changed it in the meantime and that change wins. This also works
across several protection phases. With `STATE_FILE` it survives a **restart of the bridge**:
an active protection stays active until the input that caused it reports again (radon value or
manual topic: at most `NC_INPUT_TTL`). The automatic dew-point latch is saved and, as during
normal operation, holds until fresh weather data clearly allows ventilation. Open restores are listed in
`pendingRestore` of `ambientika/neuracell/state`.

- **Radon protection** — trips when `radon/alarm=ON` or `radon/value ≥
  RADON_THRESHOLD`. NeuraCell-X creates an overpressure zone in the room (settings: `RADON_PROTECT_MODE` / `RADON_PROTECT_FAN`).
  Normal `/set` commands are suppressed while active.
- **Dew-point control (Taupunktsteuerung)** — trips when `dewpoint/block=ON`, or
  automatically when the **outdoor** dew point is at/above the indoor dew point
  (minus `DEWPOINT_MARGIN`), i.e. ventilating would add moisture. All units →
  `OFF`. Needs outdoor data on `ambientika/weather`; without it, only the manual
  override works. Indoor dew point is computed from each unit's temp+humidity
  (Magnus formula).

## Home Assistant: add-on profile

With `HA_DISCOVERY_PROFILE=addon` the local bridge offers the units to Home Assistant exactly as
the **Ambientika MQTT Bridge** add-on does: same discovery topics and `unique_id`s, same state
topic `ambientika/<serial>/state` with the same keys and values (`Smart`, `AwayHome`,
`ManualHeatRecovery`, `Intake` …, `Low` / `Medium` / `High`), same command topics
`ambientika/<serial>/set/<attribute>` and the filter-reset button. Home Assistant keeps the entity
IDs, so automations, scripts and dashboards built with the add-on keep working after the move to
local operation.

1. Stop the add-on — one broker carries either the add-on or the local bridge.
2. Point `MQTT_BROKER` / `MQTT_PORT` / `MQTT_USER` / `MQTT_PASSWORD` at the broker Home Assistant uses.
3. Set `HA_DISCOVERY_PROFILE=addon` and, to keep the room names, `ADDON_DEVICE_NAMES={"<SERIAL>": "<room>"}`.
4. Redirect the units to this host (see above).

Commands arriving for one unit within 0.8 s are sent to it as one command. Differences to the
add-on: a coupled slave shows its own operating mode (the add-on shows its master's); "Failed
Polls" counts lost unit connections; NeuraCell-X uses the inputs of the local bridge
(`ambientika/radon/…`, `ambientika/dewpoint/block`, `ambientika/weather`) and publishes its state
for Home Assistant on `ambientika/neuracell/addon_state`; the diagnostic sensor "Filter Reset
Status" is not offered.

## Configuration (env)

| Var | Default | Meaning |
|-----|---------|---------|
| `MQTT_BROKER` / `MQTT_PORT` | `mqtt` / `1883` | broker |
| `MQTT_PREFIX` | `ambientika` | topic prefix (keep `ambientika` to match the app) |
| `LOCAL_TCP_PORT` | `11000` | port the units connect to |
| `SETUP_DEVICES` | *(empty)* | per-unit setup, JSON `{"<SERIAL>": {"role": 0, "zone": 0, "house": <HOUSE-ID>}}`. role, zone (0–15) and house are all mandatory — use the house ID of the official app. A unit reporting an undocumented role (e.g. 255 on newer firmware) never gets a setup. **Without an entry no setup frame is written** — roles and zones set by the official app stay untouched |
| `SETUP_ALLOW_ROLE_CHANGE` | `false` | a setup that would change the master/slave role the unit reports is refused unless `true` |
| `SEND_SETUP` | `false` | legacy global setup with `HOUSE_ID` / `DEVICE_ROLE` / `DEVICE_ZONE` for **single-unit** setups only; changes a reported role only with `SETUP_ALLOW_ROLE_CHANGE=true` |
| `HOUSE_ID` / `DEVICE_ROLE` / `DEVICE_ZONE` | `1` / `0` / `0` | target of the legacy global setup (`SEND_SETUP=true`); zone 0–15 |
| `SCHEDULER_ENABLED` / `SCHEDULER_TICK` | `true` / `30` | schedule executor |
| `NEURACELL_ENABLED` / `NEURACELL_TICK` | `true` / `60` | radon+dew-point controller |
| `RADON_THRESHOLD` | `100` | Bq/m³ auto-trip threshold |
| `DEWPOINT_ENABLED` / `DEWPOINT_MARGIN` | `true` / `1.0` | auto dew-point + °C hysteresis |
| `RADON_PROTECT_MODE` / `RADON_PROTECT_FAN` | `8` / `0` | INTAKE / LOW |
| `STATE_FILE` | — | restore file for baselines / pending restores (compose: `/data/local_bridge_state.json`); empty = memory only |
| `PENDING_RESTORE_TTL` | `86400` | how long a unit offline at release is still restored (s) |
| `HA_DISCOVERY` | `false` | publish Home Assistant discovery (not needed by the app) |
| `HA_DISCOVERY_PROFILE` | `local` | `addon`: entities, values and commands of the Home Assistant add-on (switches discovery on) |
| `ADDON_DEVICE_NAMES` | *(empty)* | device names for the add-on profile, JSON `{"<SERIAL>": "<name>"}` |
| `DISCOVERY_PREFIX` | `homeassistant` | Home Assistant discovery prefix |
| `AVERAGE_WINDOW_MIN` | `30` | window of the averaged temperature / humidity (minutes) |
| `MQTT_USER` / `MQTT_PASSWORD` | — | broker login |

## Quality assurance

- ✅ Wire codec byte-for-byte against the protocol specification (temperature & RSSI decoded
  **signed**). Status frames of **19 bytes** (radio firmware 0.0.11 and older, no light
  sensor / RSSI) and **21 bytes** are both handled; the length comes from the firmware frame
  or, failing that, from the byte stream — the 19-byte layout only on positive evidence.
- ✅ Only confirmed wire codes are written (mode 0–11, fan 0–3, humidity 0–2, light 0–3);
  anything else is refused and logged. No setup frame unless configured per unit, never a
  silent master/slave change.
- ✅ **No outdoor-weather data is sent** to the units (in cloud mode the server pushes it for
  the SMART mode; the format is not confirmed by the manufacturer, and a wrong packet would
  make the unit regulate on invented values). Unknown frame types from a unit are logged.
- ✅ App-vocabulary round-trip (mode names, fanSpeed %, dew point).
- ✅ Weekly schedule: edge-trigger applies slots once; no-op otherwise; times
  normalised to `HH:MM`.
- ✅ NeuraCell-X: radon priority, command suppression, auto + manual dew-point
  with **±margin hysteresis**, and **exact restore** of the pre-protection mode
  (baseline taken from the last normal target, not the device echo).
- ✅ Concurrency hardened: a single lock serialises command/schedule/NeuraCell,
  protection state is committed **before** any protective write, device loops
  iterate snapshots, writes are per-device serialised.
- ✅ Robustness: TCP framing resyncs after a stray byte; malformed `weather`
  payloads rejected; reconnect preserves device state; radon/weather inputs
  older than `NC_INPUT_TTL` treated as unknown; MQTT last-will + clean shutdown.
- ✅ Regression suite: **220 unit/integration tests** (`test_bridge.py`, `test_safety_fixes.py`,
  `test_integration.py`, `test_newfindings.py`, `test_addon_profile.py`).
- ✅ Full end-to-end through a **real MQTT broker** with a simulated unit
  (`smoke_test.py`, 12/13 — check 8 "offline after shutdown" open): status + command + schedule + radon protect/suppress/
  restore + dew-point + framing resync + shutdown.
- ✅ `docker compose config` valid; no cloud credentials anywhere in the stack.
- ✅ paho-mqtt 2.x callback API (VERSION2), 1.x fallback retained.

## Parameterisation

Mode and fan mappings as well as the thresholds for radon and dew-point protection are
preset with application-safe defaults and can be adapted per project in
`ambientika_local_bridge.py` (two mapping tables and the `Config` fields):
`BOOST→TIMED_EXPULSION`, `ECO→AUTO`, `HRV→MANUAL_HEAT_RECOVERY`, the fan-level
thresholds, and `RADON_THRESHOLD` and `DEWPOINT_MARGIN`. Site-specific limits — in
particular officially mandated radon thresholds — must be set at commissioning.

## Release status

The local operating mode is provided as a **controlled release (observation mode)**:
field validation across the entire deployed firmware base is not yet complete, and
feedback from installations is continuously fed back into the release. For regular
operation the cloud bridge remains the recommended variant; the local mode is for
power users who want to be independent of the server, and the fallback for the case
that the server cannot be reached. Please report feedback via the issues of this
repository.