🌐 [DE](CLOUD-INTEGRATION.de.md) · [EN](../CLOUD-INTEGRATION.md) · [IT](CLOUD-INTEGRATION.it.md) · [FR](CLOUD-INTEGRATION.fr.md) · [ES](CLOUD-INTEGRATION.es.md) · [NL](CLOUD-INTEGRATION.nl.md) · [PL](CLOUD-INTEGRATION.pl.md) · [PT](CLOUD-INTEGRATION.pt.md) · [SV](CLOUD-INTEGRATION.sv.md) · [DA](CLOUD-INTEGRATION.da.md) · [CS](CLOUD-INTEGRATION.cs.md) · **SL**

# CLOUD-INTEGRATION.md — Usmerjanje naprav Ambientika na lokalni bridge

Ta dokument pojasnjuje, kako napravo Ambientika **Smart / Office** pripraviti do tega, da
komunicira z **lokalnim bridgeom** (`ambientika_local_bridge.py`) namesto z oblakom
proizvajalca, tako da ves sklad teče v vašem omrežju LAN brez stalnega interneta.

Je spremni dokument k [`README_LOCAL_CLOUDLESS.sl.md`](README_LOCAL_CLOUDLESS.sl.md). Preden se lotite
naprave v rednem obratovanju, preberite varnostne napotke na koncu.

---

## 1. Kako se naprava odloči, kam se poveže

Prezračevalne naprave so **odhodni odjemalci TCP**. Po nastavitvi vsaka naprava
odpre trajno povezavo na **stalen naslov gostitelj:vrata** in tam govori izvorni
binarni protokol:

```
factory target:   app.ambientika.eu : 11000   (resolves to 185.214.203.87, plain TCP — no TLS)
```

Za delovanje brez oblaka morate le doseči, da ta odhodna povezava pristane na **vašem
gostitelju z bridgeom**. Podprta sta dva načina:

- **Metoda A – preusmeritev v omrežju (priporočeno).** Napravo pustite, kot je nastavljena,
  in cilj preusmerite na usmerjevalniku/požarnem zidu (ali prek lokalnega DNS). Brez Bluetootha.
- **Metoda B – ponovna nastavitev prek BLE.** Nov cilj zapišete neposredno v napravo
  prek Bluetooth LE.

Za vsako napravo izberite **eno**.

### Pogoji (obe metodi)

- Lokalni sklad teče in bridge posluša na `‹bridge-host›:11000`:
  ```bash
  docker compose -f docker-compose.local.yml up -d --build
  ```
- Naprava in gostitelj z bridgeom sta v istem omrežju LAN (ali med seboj dosegljiva prek usmerjanja).
- Poznate naslov IP gostitelja z bridgeom v omrežju LAN (v nadaljevanju `‹BRIDGE_IP›`).

---

## 2. Metoda A — preusmeritev v omrežju (priporočeno, brez BLE)

Napravo nastavite **enkrat, običajno, z aplikacijo Ambientika** (za to je na kratko
potreben internet). Nato cilj preusmerite v svojem omrežju. Dve različici — izberite
tisto, ki jo vaša oprema podpira:

**A1 — lokalna preglasitev DNS (najpreprostejše, če DNS nadzorujete sami).**
Naprava se poveže z imenom gostitelja `app.ambientika.eu`. To ime v svojem lokalnem
razreševalniku (usmerjevalnik / Pi-hole / dnsmasq v Home Assistantu / AdGuard) usmerite na svoj bridge:

```
app.ambientika.eu   →   ‹BRIDGE_IP›
```

**A2 — ciljni NAT na stalni naslov IP** (če naprava uporablja naslov IP neposredno ali
imate raje pravila požarnega zidu): preusmerite `185.214.203.87:11000 → ‹BRIDGE_IP›:11000`.

Ker je protokol navaden TCP (brez TLS, brez pripenjanja potrdil), vaš lokalni bridge
povezavo naprave v obeh primerih neopazno sprejme.

### Primeri za usmerjevalnik / požarni zid (različica A2)

**OPNsense / pfSense** — *Firewall → NAT → Port Forward*:

| Polje | Vrednost |
|-------|-------|
| Interface | LAN |
| Protocol | TCP |
| Destination | `185.214.203.87` |
| Destination port | `11000` |
| Redirect target IP | `‹BRIDGE_IP›` |
| Redirect target port | `11000` |

(Vklopite *NAT reflection*, če si bridge in naprave delijo vmesnik LAN.)

**OpenWrt / splošen usmerjevalnik Linux** (`iptables`):

```bash
# ensure forwarding is on: sysctl -w net.ipv4.ip_forward=1
iptables -t nat -A PREROUTING -p tcp -d 185.214.203.87 --dport 11000 \
         -j DNAT --to-destination ‹BRIDGE_IP›:11000
```

**MikroTik / RouterOS**:

```
/ip firewall nat add chain=dstnat protocol=tcp \
    dst-address=185.214.203.87 dst-port=11000 \
    action=dst-nat to-addresses=‹BRIDGE_IP› to-ports=11000
```

### Preverjanje

Opazujte, kako bridge oživi, ko se naprava znova poveže (poskuša sama; izklop in
vklop napajanja naprave to pospeši):

```bash
docker compose -f docker-compose.local.yml logs -f local-bridge
# expect:  device connected from ‹unit-ip› … registered device ‹SERIAL›
# and a retained message on  ambientika/‹SERIAL›/status
```

ali na gostitelju z bridgeom: `sudo tcpdump -ni any tcp port 11000`.

### Opombe in omejitve

- Različica A2 potrebuje usmerjevalnik/požarni zid, ki zna DNAT za promet proti omrežju WAN. Številni
  preprosti usmerjevalniki ponudnikov tega ne znajo — uporabite A1 (DNS) ali **metodo B**.
- Alternativa z golim usmerjanjem namesto A2: `185.214.203.87/32` usmerite na gostitelj z bridgeom in
  na tem gostitelju dodajte vzdevek IP za `185.214.203.87`, da sprejema pakete.

---

## 3. Metoda B — ponovna nastavitev prek BLE (za vsako napravo)

> Napravo **najprej** zaženite z uradno aplikacijo Ambientika (vloge, območja, hiša).
> Lokalni bridge nastavitvenega okvira ne zapiše, razen če je naprava navedena v
> `SETUP_DEVICES`.

Cilj zapišite neposredno v napravo prek Bluetooth LE. Ciljno (ena naprava
naenkrat), brez sprememb na usmerjevalniku.

### Vmesnik BLE

| Postavka | Vrednost |
|------|-------|
| Oglaševano ime | `VMC_<MAC>` — MAC je serijska številka naprave (12 šestnajstiških znakov) |
| UUID storitve WiFi | `0000a002-0000-1000-8000-00805f9b34fb` (16-bitni `0xA002`) |
| UUID značilnosti WiFi | `0000c302-0000-1000-8000-00805f9b34fb` (16-bitni `0xC302`) |

### Postopek

V značilnost WiFi (`0xC302`) zapišite te tri vrednosti, **v tem vrstnem redu**:

1. `H_‹BRIDGE_IP›:11000`   — ciljni gostitelj:vrata (nadomesti tovarniški `H_app.ambientika.eu:11000`)
2. `S_‹ssid›`               — SSID omrežja WiFi
3. `P_‹wifi-pw›`            — geslo omrežja WiFi

Naprava se nato pridruži omrežju WiFi in se poveže s `H_` na vratih 11000.

> **Pričakovana posebnost:** vsak zapis lahko vrne *napako »invalid length«
> (koda 13 / `0x0D`)*. To je običajno — vrednost se kljub temu uporabi. Napako prezrite.

### Ročno (bluetoothctl)

```bash
bluetoothctl
# at the prompt:
menu scan
transport le
back
scan on            # find:  [NEW] Device AA:BB:CC:DD:EE:FF  VMC_AABBCCDDEEFF
# then: connect AA:BB:CC:DD:EE:FF
#       (write the three strings to characteristic 0000c302)
```

### Pomožni skript (bleak)

```python
# provision_ble.py — point an Ambientika unit at the local bridge over BLE.
#   pip install bleak
#   python provision_ble.py <BRIDGE_IP> "<SSID>" "<WIFI_PW>"
import asyncio, sys
from bleak import BleakScanner, BleakClient

CHAR_UUID   = "0000c302-0000-1000-8000-00805f9b34fb"   # WiFi characteristic (0xC302)
NAME_PREFIX = "VMC_"                                     # unit advertising name

async def main(bridge_ip, ssid, pw):
    dev = await BleakScanner.find_device_by_filter(
        lambda d, a: (d.name or "").upper().startswith(NAME_PREFIX), timeout=20.0)
    if not dev:
        sys.exit("No VMC_ unit found in BLE range. Power-cycle the unit and retry.")
    print("found", dev.name, dev.address)
    async with BleakClient(dev) as client:
        for value in (f"H_{bridge_ip}:11000", f"S_{ssid}", f"P_{pw}"):
            try:
                await client.write_gatt_char(CHAR_UUID, value.encode(), response=True)
                print("wrote", value.split('_', 1)[0] + "_…")
            except Exception as exc:
                # unit returns 'invalid length (code 13)' but still applies the value
                print("  (ignored write response:", exc, ")")
    print(f"done — the unit will join '{ssid}' and connect to {bridge_ip}:11000")

if __name__ == "__main__":
    if len(sys.argv) != 4:
        sys.exit('usage: python provision_ble.py <BRIDGE_IP> "<SSID>" "<WIFI_PW>"')
    asyncio.run(main(*sys.argv[1:4]))
```

---

## 4. Vrnitev na oblak

- **Metoda A:** odstranite pravilo DNAT / posredovanja vrat (in preglasitev DNS, če ste jo uporabili).
- **Metoda B:** napravo znova nastavite z aplikacijo Ambientika ali prek BLE zapišite nazaj tovarniški
  cilj `H_app.ambientika.eu:11000`.

---

## 5. Varnost

- Pred uvedbo v celotnem sistemu preizkusite na **eni** fizični napravi.
- Povezava je **navaden TCP (brez TLS)** — bridge in naprave imejte v
  **zaupanja vrednem omrežju LAN**; vrat 11000 ne izpostavljajte internetu.
- Funkcije v sami napravi (vključno z zaščito pred vlago / rosiščem v
  strojni programski opremi) delujejo naprej ne glede na bridge; preusmeritev spremeni le, kam
  gredo stanja in ukazi *na ravni aplikacije*.
- Če se kaj ne obnaša pravilno, se vrnite s koraki iz razdelka 4.
