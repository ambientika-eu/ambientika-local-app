🌐 [DE](README_LOCAL_CLOUDLESS.de.md) · [EN](../README_LOCAL_CLOUDLESS.md) · [IT](README_LOCAL_CLOUDLESS.it.md) · [FR](README_LOCAL_CLOUDLESS.fr.md) · [ES](README_LOCAL_CLOUDLESS.es.md) · [NL](README_LOCAL_CLOUDLESS.nl.md) · [PL](README_LOCAL_CLOUDLESS.pl.md) · [PT](README_LOCAL_CLOUDLESS.pt.md) · [SV](README_LOCAL_CLOUDLESS.sv.md) · [DA](README_LOCAL_CLOUDLESS.da.md) · [CS](README_LOCAL_CLOUDLESS.cs.md) · **SL**

# Ambientika Local App – lokalni način delovanja brez strežnika

> **Področje uporabe.** Priporočeni način delovanja aplikacije Local App je bridge prek oblaka
> (`docker-compose.yml`): preizkušen v praksi in namenjen rednemu obratovanju. Tukaj opisani
> lokalni način delovanja je namenjen **naprednim uporabnikom, ki želijo svoj sistem
> upravljati neodvisno od strežnika Ambientika**, povsem brez oblaka. Poleg tega sistem ohrani
> uporaben, kadar strežnik Ambientika ni dosegljiv — med vzdrževalnimi deli, ob izpadih
> omrežja ali v stavbah, kjer stalna internetna povezava ni predvidena.

V tem načinu Ambientika Local App (FastAPI + PWA) upravlja sistem **brez strežnika
Ambientika in brez internetne povezave**. V primerjavi s standardnim načinom se spremeni
le povezava z napravami: bridge, ki poizveduje na strežniku, nadomesti
**lokalni bridge**, ki prezračevalne naprave naslavlja neposredno v domačem omrežju prek
njihovega izvornega protokola TCP (vrata 11000).

```
Standard mode:  Unit → Ambientika server → cloud bridge → MQTT → app
Local mode:     Unit → local bridge (TCP 11000) → MQTT → app       ← no server
```

Ohranjen je celoten nabor funkcij:

- nadzor in upravljanje naprav (način, ventilator, senzorji, rosišče)
- **izvajanje tedenskega urnika**
- **NeuraCell-X**: zaščita pred radonom (prednost) in **krmiljenje glede na rosišče**, z natančno
  obnovitvijo prej aktivnega načina

Zaledje in PWA aplikacije Local App se uporabljata **nespremenjena** — lokalni bridge objavlja
iste teme in isti nabor polj kot standardni način (imena načinov
`SMART/HRV/NIGHT/ECO/BOOST/OFF`, `fanSpeed` 0–100 %, `airQuality` int, `filterAlarm`
bool ter `dewPoint`).

## Sestavni deli

Zamenja se le povezava z napravami; aplikacija in krmilna logika ostaneta enaki.

```
docker-compose.local.yml          # stack without the server poller
Dockerfile.bridge                 # image for the local bridge
ambientika_local_bridge.py        # local bridge (TCP ↔ MQTT)
mosquitto/config/mosquitto.conf   # local broker configuration
env.local.example.txt             # configuration template (no server credentials)
```

## Zagon

```bash
docker compose -f docker-compose.local.yml up -d --build
# PWA:  http://<host>:8080
```

## Naprave usmerite na ta gostitelj (obvezno, enkrat)

> **Najprej izvedite zagon z uradno aplikacijo Ambientika** (seznanjanje, prostori, območja,
> vloge Master/Slave). Lokalni bridge upravlja naprave, ki so že nastavljene; vlog ali
> območij ne zapisuje, razen če napravo navedete v `SETUP_DEVICES`.

Naprave se povežejo z gostiteljem, ki je bil zapisan med nastavitvijo prek BLE:

1. **Ponovna nastavitev prek BLE:** v vsako napravo zapišite `H_<host-ip>:11000`, `S_<ssid>`,
   `P_<wifi-pw>`.
2. **Statična pot / DNAT:** `185.214.203.87/32` preusmerite na ta gostitelj in dodajte
   vzdevek IP, da gostitelj sprejema pakete za naslov IP oblaka.

Podrobnosti v [`CLOUD-INTEGRATION.sl.md`](CLOUD-INTEGRATION.sl.md).

## Teme MQTT

| Tema | Smer | Pomen |
|-------|-----|---------|
| `ambientika/<serial>/status` | izhod | stanje naprave (JSON, izrazje aplikacije + `dewPoint`) |
| `ambientika/<serial>/availability` | izhod | `online` / `offline` |
| `ambientika/<serial>/set` | vhod | ukaz `{mode, fanSpeed, ...}` |
| `ambientika/<serial>/schedule/set` | vhod | celoten tedenski urnik (iz aplikacije) |
| `ambientika/<serial>/schedule/<day>/set` | vhod | termini enega dne |
| `ambientika/neuracell/state` | izhod | stanje NeuraCell-X v živo (JSON) |
| `ambientika/radon/alarm` | vhod | `ON`/`OFF` — vsili / prekliči zaščito pred radonom |
| `ambientika/radon/value` | vhod | vrednost radona (Bq/m³) — samodejna sprožitev pri pragu |
| `ambientika/dewpoint/block` | vhod | `ON`/`OFF` — vsili / sprosti zaporo zaradi rosišča |
| `ambientika/weather` | vhod | `{"temperature": t, "humidity": rh}` ZUNANJI zrak |

## Tedenski urnik

Proženje ob prehodu: ko termin postane aktiven za trenutni dan v tednu in uro,
bridge njegov `mode` (+ `fanSpeed`, oziroma ohrani trenutno stopnjo, če je termin
nima) uporabi natanko **enkrat**, tako da se ročna sprememba znotraj termina ne povozi.
Urnik miruje, dokler je aktivna zaščita NeuraCell-X.

## NeuraCell-X (radon + rosišče)

Prednost: **radon > rosišče > običajno delovanje**. Ob prvem prehodu v katero koli
zaščito bridge shrani trenutni način in stopnjo ventilatorja vsake naprave kot izhodišče; ko vse
zaščite prenehajo, izvede **natančno obnovitev**.

Vsako obnovitev **potrdi naslednje stanje naprave**. Če naprava še vedno kaže
zaščitni način (OFF / INTAKE) — ker je bila ob sprostitvi brez povezave ali je njena povezava
neopazno odpovedala — se obnovitev pošlje znova (največ 3-krat, v razmiku najmanj 20 s). Če naprava
kaže kateri koli drug način, ga je medtem nekdo spremenil in ta sprememba obvelja. To deluje tudi
čez več zaščitnih faz. S `STATE_FILE` preživi **ponovni zagon bridgea**:
aktivna zaščita ostane aktivna, dokler se vhod, ki jo je povzročil, znova ne javi (vrednost radona ali
ročna tema: največ `NC_INPUT_TTL`). Samodejni zapah rosišča se shrani in, tako kot med
običajnim delovanjem, drži, dokler sveži vremenski podatki jasno ne dovolijo prezračevanja. Odprte obnovitve so navedene v
`pendingRestore` teme `ambientika/neuracell/state`.

- **Zaščita pred radonom** — sproži se, ko je `radon/alarm=ON` ali `radon/value ≥
  RADON_THRESHOLD`. NeuraCell-X v prostoru ustvari območje nadtlaka (nastavitvi: `RADON_PROTECT_MODE` / `RADON_PROTECT_FAN`).
  Običajni ukazi `/set` so med delovanjem zaščite zadržani.
- **Krmiljenje glede na rosišče (Taupunktsteuerung)** — sproži se, ko je `dewpoint/block=ON`, ali
  samodejno, ko je **zunanje** rosišče enako notranjemu ali višje od njega
  (zmanjšano za `DEWPOINT_MARGIN`), torej bi prezračevanje dodajalo vlago. Vse naprave →
  `OFF`. Potrebuje zunanje podatke na `ambientika/weather`; brez njih deluje le ročni
  poseg. Notranje rosišče se izračuna iz temperature in vlažnosti vsake naprave
  (Magnusova formula).

## Home Assistant: profil dodatka

S `HA_DISCOVERY_PROFILE=addon` lokalni bridge ponudi naprave Home Assistantu natanko tako kot
dodatek **Ambientika MQTT Bridge**: iste teme za odkrivanje in isti `unique_id`, ista tema stanja
`ambientika/<serial>/state` z istimi ključi in vrednostmi (`Smart`, `AwayHome`,
`ManualHeatRecovery`, `Intake` …, `Low` / `Medium` / `High`), iste teme ukazov
`ambientika/<serial>/set/<attribute>` in gumb za ponastavitev filtra. Home Assistant ohrani ID-je
entitet, zato avtomatizacije, skripti in nadzorne plošče, zgrajeni z dodatkom, po prehodu na
lokalno delovanje delujejo naprej.

1. Ustavite dodatek — en posrednik nosi ali dodatek ali lokalni bridge.
2. `MQTT_BROKER` / `MQTT_PORT` / `MQTT_USER` / `MQTT_PASSWORD` usmerite na posrednik, ki ga uporablja Home Assistant.
3. Nastavite `HA_DISCOVERY_PROFILE=addon` in, da ohranite imena prostorov, `ADDON_DEVICE_NAMES={"<SERIAL>": "<room>"}`.
4. Naprave preusmerite na ta gostitelj (glejte zgoraj).

Ukazi, ki za eno napravo prispejo v 0,8 s, se ji pošljejo kot en ukaz. Razlike glede na
dodatek: povezana naprava Slave kaže svoj način delovanja (dodatek kaže način njene naprave Master); »Failed
Polls« šteje izgubljene povezave naprav; NeuraCell-X uporablja vhode lokalnega bridgea
(`ambientika/radon/…`, `ambientika/dewpoint/block`, `ambientika/weather`) in svoje stanje
za Home Assistant objavlja na `ambientika/neuracell/addon_state`; diagnostični senzor »Filter Reset
Status« ni na voljo.

## Konfiguracija (env)

| Spremenljivka | Privzeto | Pomen |
|-----|---------|---------|
| `MQTT_BROKER` / `MQTT_PORT` | `mqtt` / `1883` | posrednik |
| `MQTT_PREFIX` | `ambientika` | predpona tem (ohranite `ambientika`, da se ujema z aplikacijo) |
| `LOCAL_TCP_PORT` | `11000` | vrata, na katera se povežejo naprave |
| `SETUP_DEVICES` | *(prazno)* | nastavitev po napravah, JSON `{"<SERIAL>": {"role": 0, "zone": 0, "house": <HOUSE-ID>}}`. Vloga, območje (0–15) in hiša so obvezni — uporabite ID hiše iz uradne aplikacije. Naprava, ki sporoča nedokumentirano vlogo (npr. 255 pri novejši strojni programski opremi), nastavitve nikoli ne dobi. **Brez vnosa se nastavitveni okvir ne zapiše** — vloge in območja, nastavljeni z uradno aplikacijo, ostanejo nedotaknjeni |
| `SETUP_ALLOW_ROLE_CHANGE` | `false` | nastavitev, ki bi spremenila vlogo Master/Slave, kot jo sporoča naprava, se zavrne, razen če je `true` |
| `SEND_SETUP` | `false` | starejša globalna nastavitev s `HOUSE_ID` / `DEVICE_ROLE` / `DEVICE_ZONE`, samo za sisteme z **eno napravo**; sporočeno vlogo spremeni le s `SETUP_ALLOW_ROLE_CHANGE=true` |
| `HOUSE_ID` / `DEVICE_ROLE` / `DEVICE_ZONE` | `1` / `0` / `0` | cilj starejše globalne nastavitve (`SEND_SETUP=true`); območje 0–15 |
| `SCHEDULER_ENABLED` / `SCHEDULER_TICK` | `true` / `30` | izvajalnik urnika |
| `NEURACELL_ENABLED` / `NEURACELL_TICK` | `true` / `60` | krmilnik za radon in rosišče |
| `RADON_THRESHOLD` | `100` | prag samodejne sprožitve v Bq/m³ |
| `DEWPOINT_ENABLED` / `DEWPOINT_MARGIN` | `true` / `1.0` | samodejno rosišče + histereza v °C |
| `RADON_PROTECT_MODE` / `RADON_PROTECT_FAN` | `8` / `0` | INTAKE / LOW |
| `STATE_FILE` | — | datoteka za obnovitev izhodišč / odprtih obnovitev (compose: `/data/local_bridge_state.json`); prazno = samo pomnilnik |
| `PENDING_RESTORE_TTL` | `86400` | kako dolgo se naprava, ki je bila ob sprostitvi brez povezave, še obnovi (s) |
| `HA_DISCOVERY` | `false` | objavi odkrivanje za Home Assistant (aplikacija ga ne potrebuje) |
| `HA_DISCOVERY_PROFILE` | `local` | `addon`: entitete, vrednosti in ukazi dodatka za Home Assistant (vklopi odkrivanje) |
| `ADDON_DEVICE_NAMES` | *(prazno)* | imena naprav za profil dodatka, JSON `{"<SERIAL>": "<name>"}` |
| `DISCOVERY_PREFIX` | `homeassistant` | predpona odkrivanja za Home Assistant |
| `AVERAGE_WINDOW_MIN` | `30` | okno povprečene temperature / vlažnosti (minute) |
| `MQTT_USER` / `MQTT_PASSWORD` | — | prijava v posrednik |

## Zagotavljanje kakovosti

- ✅ Kodek prenosa bajt za bajtom preverjen po specifikaciji protokola (temperatura in RSSI se dekodirata
  **s predznakom**). Obdelani so okviri stanja z **19 bajti** (radijska strojna programska oprema 0.0.11 in starejša, brez
  senzorja svetlobe / RSSI) in z **21 bajti**; dolžina izhaja iz okvira strojne programske opreme
  ali, če tega ni, iz toka bajtov — postavitev z 19 bajti le ob pozitivnem dokazu.
- ✅ Zapisujejo se samo potrjene kode (način 0–11, ventilator 0–3, vlažnost 0–2, svetloba 0–3);
  vse drugo se zavrne in zabeleži. Brez nastavitvenega okvira, razen če je nastavljen za posamezno napravo, nikoli
  tihe spremembe Master/Slave.
- ✅ Napravam se **ne pošiljajo zunanji vremenski podatki** (v načinu prek oblaka jih strežnik pošilja za
  način SMART; proizvajalec oblike ni potrdil, napačen paket pa bi
  povzročil, da bi naprava regulirala po izmišljenih vrednostih). Neznane vrste okvirov naprave se zabeležijo.
- ✅ Krožna pot izrazja aplikacije (imena načinov, fanSpeed %, rosišče).
- ✅ Tedenski urnik: proženje ob prehodu termine uporabi enkrat; sicer brez učinka; časi
  normalizirani na `HH:MM`.
- ✅ NeuraCell-X: prednost radona, zadržanje ukazov, samodejno in ročno rosišče
  s **histerezo ± rezerve** ter **natančna obnovitev** načina pred zaščito
  (izhodišče vzeto iz zadnjega običajnega cilja, ne iz odmeva naprave).
- ✅ Utrjena sočasnost: ena ključavnica zaporedno ureja ukaze/urnik/NeuraCell,
  stanje zaščite se potrdi **pred** vsakim zaščitnim zapisom, zanke po napravah
  tečejo po posnetkih stanja, zapisi so zaporedni za vsako napravo.
- ✅ Robustnost: okvirjanje TCP se po zablodelem bajtu znova uskladi; napačno oblikovani podatki `weather`
  se zavrnejo; ponovna povezava ohrani stanje naprave; vhodi za radon/vreme,
  starejši od `NC_INPUT_TTL`, veljajo za neznane; zadnja volja MQTT + čista zaustavitev.
- ✅ Regresijski nabor: **220 enotnih/integracijskih testov** (`test_bridge.py`, `test_safety_fixes.py`,
  `test_integration.py`, `test_newfindings.py`, `test_addon_profile.py`).
- ✅ Celotna pot od konca do konca prek **pravega posrednika MQTT** s simulirano napravo
  (`smoke_test.py`, 12/13 — preverjanje 8 »offline after shutdown« odprto): stanje + ukaz + urnik + zaščita pred radonom/zadržanje/
  obnovitev + rosišče + ponovna uskladitev okvirjanja + zaustavitev.
- ✅ `docker compose config` veljaven; nikjer v skladu ni poverilnic za oblak.
- ✅ API povratnih klicev paho-mqtt 2.x (VERSION2), ohranjena rezerva za 1.x.

## Parametriranje

Preslikave načinov in ventilatorja ter pragovi za zaščito pred radonom in rosiščem so
prednastavljeni z varnimi privzetimi vrednostmi in jih je mogoče za posamezen projekt prilagoditi v
`ambientika_local_bridge.py` (dve preslikovalni tabeli in polja `Config`):
`BOOST→TIMED_EXPULSION`, `ECO→AUTO`, `HRV→MANUAL_HEAT_RECOVERY`, pragovi stopenj
ventilatorja ter `RADON_THRESHOLD` in `DEWPOINT_MARGIN`. Mejne vrednosti, vezane na lokacijo —
zlasti uradno predpisane pragove za radon — je treba nastaviti ob zagonu.

## Stanje izdaje

Lokalni način delovanja je na voljo kot **nadzorovana izdaja (opazovalni način)**: preverjanje v
praksi na celotni nameščeni bazi strojne programske opreme še ni končano, povratne informacije iz
sistemov pa se sproti vključujejo v izdajo. Za redno obratovanje ostaja priporočena različica
bridge prek oblaka; lokalni način je namenjen naprednim uporabnikom, ki želijo biti neodvisni od
strežnika, in je rezervna rešitev za primer, ko strežnik ni dosegljiv. Povratne informacije
prosimo sporočite prek zavihka Issues tega repozitorija.