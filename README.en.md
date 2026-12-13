# P4can Universal Summon

**v3.35.4-summon-noreboot** · English | [简体中文](README.md)

A **research firmware for the Tesla CAN bus protocol**, flashed onto a Waveshare ESP32-P4-WIFI6 (3×TWAI) board. It reads, rewrites and re-transmits specific frames on a CAN bus to enable **unlimited-range summon** and **TLSSC / summon unlock**, and it fixes the **repeated head-unit reboots** the stock firmware causes in a vehicle environment.

Built on the upstream [P4can-universal-unlock](https://github.com/06066060606060/P4can-universal-unlock) v3.35.3 baseline with **every native feature retained** — this is purely additive.

> ### ⚠️ Important notice
>
> - **For learning and exchange only.** This project is a technical demonstration for CAN bus protocol research; it does not provide any form of real-vehicle modification guide.
> - **Not affiliated with Tesla, Inc.** This is an independent third-party open-source work — not an official Tesla product, and not authorised, sponsored or endorsed by Tesla. Vehicle and frame names are used for technical description only; the respective trademarks belong to their owners.
> - **Must not be connected to any real vehicle wiring.** This firmware is limited to research and verification on development boards, standalone benches and CAN analysers — **non-vehicle environments only**. Connecting it to the CAN bus, vehicle wiring or OBD port of any real vehicle is prohibited.
>
> See the full [Disclaimer](#disclaimer) at the end of this page.

> ⚠️ **Hardware requirement**: **32 MB Flash REV3 boards only**. Flashing a 16 MB or REV1 board will brick it and require USB recovery.

---

## Key features

### 1. Unlimited-range summon

Stock summon is limited by Bluetooth / UWB range, typically around ±85 m. This firmware **extends summon from Bluetooth range to anywhere with 4G/5G coverage** — as long as your phone has a network connection and the car has one, you can summon.

**How it works**

The firmware listens for two position frames on the CHASSIS bus:

| Frame | Source | Purpose |
|---|---|---|
| `0x309` | Vehicle | The car's own GPS position |
| `0x3DB` | Phone | The position the phone reports to the car |

It **rewrites the phone coordinates in `0x3DB` to the vehicle coordinates from `0x309`**, so the car believes the phone is right next to it and accepts summon commands.

**Safety mechanisms**

- **Coordinates only, flags untouched** — the high 7 bits of `0x3DB` byte7 are preserved verbatim; only latitude/longitude are replaced, so none of the car's other logic is disturbed
- **10 Hz heartbeat** — between phone frames the firmware keeps transmitting at 100 ms intervals, so the car never drops the session on a lost frame
- **5-second freshness timeout** — if the phone signal is lost for more than 5 seconds, rewriting stops immediately and the state returns to standby. The **release-to-stop** semantics are fully preserved
- **Real-frame freshness checks** — it only acts when both frames are genuine and fresh; it never fabricates frames
- **Model Y L excluded** — unsupported on that vehicle; the firmware detects it and refuses to transmit rather than injecting bogus frames

> This feature is **forced on at compile time**. There is no NVS switch and no web toggle, so it cannot be left accidentally disabled.

### 2. No-reboot fix

The stock firmware causes the **head unit to reboot repeatedly** in a vehicle environment. This firmware ports a targeted fix:

- **Caches the vehicle `0x331` frame** and replays a corrected value at 100 ms intervals during the vehicle's quiet window
- **Yields when the car is transmitting** — if the vehicle is sending `0x331` itself, the firmware immediately stands down and never interleaves its own frames on the bus
- **Skips redundant frames** — if the vehicle frame already carries the target value, nothing is sent, avoiding pointless bus load
- Requires **both** the **Banned Car** and **TLSSC Restore** switches to be enabled (the UI states this prerequisite explicitly)

### 3. Interface

Uses this repository's own dashboard:

- **Home** — lighting panel and frequently used toggles, all reachable on one screen
- **Settings** — vehicle profile / topology / turn-signal type selection, plus every feature toggle
- **No-reboot status indicators** — live display of the replay window, cache state and counters
- **Explicit error messages** — when no vehicle profile is configured it says so directly instead of silently disabling controls

Compared with the upstream UI, **the More page and its backend dependencies were removed**, which keeps the interface cleaner and the firmware smaller.

### 4. Every native feature retained

Nothing from upstream v3.35.3 was dropped:

Nag-killer · Advanced EAP · EU unlock · Summon Unlock (±85 m) · TLSSC regional activation · Continuous AP · ISA chime suppression · Country / Map Region Spoof · Vision Speed Control · Pedal map · S3XY button Bluetooth · Disable "Confirm Free Lane Change" · Disable Driver Monitoring · Lighting (experimental) · Battery preheating (Beta) · SmartShift · Packet capture · Wi-Fi uplink

Some features require a valid EAP / FSD subscription.

---

## Getting started

### Step 1: Wiring

> ⚠️ The pin information below is **for bench and protocol research reference only**. Per the [Important notice](#disclaimer), this firmware must not be connected to any real vehicle wiring.

| Physical bus | Controller | TX | RX |
| --- | --- | --- | --- |
| CAN 1 BODY | CAN 1 | GPIO20 | GPIO21 |
| CAN 2 CHASSIS | CAN 2 | GPIO22 | GPIO23 |
| CAN 3 PARTY | CAN 3 | GPIO26 | GPIO27 |

**Model Y / YL after April 2026** (use the YL profile):

| Physical bus | Controller | TX | RX |
| --- | --- | --- | --- |
| CAN 1 VH | CAN 1 | GPIO20 | GPIO21 |
| CAN 2 BODY | CAN 2 | GPIO22 | GPIO23 |
| CAN 3 PARTY | CAN 3 | GPIO26 | GPIO27 |

Recommended hardware: ESP32-P4 + 3 × SN65HVD230, 120 Ω termination resistors removed, high-speed mode enabled.

### Step 2: Flashing

Download from the [`firmware/`](firmware/) directory:

| File | Purpose |
|---|---|
| `P4can-universal-summon-v3.35.4-REV3.X-OTA.bin` | **OTA update package** — upload from the web UI, keeps existing configuration |
| `P4can-universal-summon-v3.35.4-REV3.X-FULLFLASH.merged.bin` | 32 MB full-flash image for USB flashing, erases everything |

If you already run this firmware, OTA is enough — the page is at `http://192.168.4.1/update`.

### Step 3: Connect and use

1. On power-up the board starts its own access point
   - SSID: **`P4-CAN-XXXX`** (XXXX is the last two bytes of the MAC address)
   - Password: **`12345678`**
2. Join that network from your phone or computer
3. Open **`http://192.168.4.1`** in a browser
4. **Select your vehicle profile in Settings first** — this is mandatory; otherwise feature toggles stay disabled with an explanatory message
5. Enable what you need. The no-reboot fix requires **both** **Banned Car** and **TLSSC Restore**

The SSID and password can be changed in Settings; they are stored in NVS and survive reboots.

---

## Changes relative to upstream

| File | Change |
|---|---|
| `pin_config.h` | CAN2 (CHASSIS) pins set to **GPIO22 / GPIO23**. Upstream v3.35.2+ switched them to 50/49, which does not match this board's wiring |
| `summon_range_unlock.h` | New. Unlimited-range summon, forced on at compile time |
| `eap_norestart.h` | New. No-reboot fix |
| `service_settings.h` | `chinaRestoreActive()` upgraded to the "Banned Car + TLSSC Restore" dual switch |
| `vehicle_profile.h` | Added TLSSC / Banned capability checks; Model Y L unsupported |
| `packet_capture.h`, `p4_uplink.h` | Packet capture and Wi-Fi uplink |
| `web_api.h` | Added the endpoints the UI depends on: `/api/capture/*`, `/api/features/banned`, `/api/features/tlssc-restore`, `/api/wifi/uplink`, `/api/summon-range/stats` |
| `dashboard_source.html`, `index_html.h` | Switched to this repository's UI, More page removed |

### Ported defect that was fixed

`canTxBarrierMutex` is a non-recursive mutex. Both `sruTick()` and `eapNrTick()` called `canTxEpochSnapshot()` **while already holding that lock**; the inner call re-acquires the same mutex, always fails, and returns 0 — making `epoch != 0u` permanently false. The result was that the **10 Hz summon heartbeat** and the **no-reboot replay** were never transmitted.

Both now read `canTxBarrierState.epoch` directly while holding the lock, matching the other verified transmit paths.

This defect is invisible to API-only regression testing (both features only act on received vehicle frames); it was found by injecting real frames on a bench.

### Verification status

| Item | Status |
|---|---|
| Build (REV3 / REV1) | ✅ Passes |
| Endpoints the UI depends on | ✅ Matched one by one against firmware routes |
| Feature toggle read/write | ✅ 16 write operations + 21 read-only states |
| Packet capture flow | ✅ Start / fetch frames / export CSV / stop / clear |
| Summon coordinate rewrite, flag preservation, 10 Hz heartbeat, 5 s timeout, Model Y L exclusion | ✅ Verified by bench injection |
| No-reboot cache, replay, yield, de-duplication | ✅ Verified by bench injection |
| **Real-vehicle CAN frames and actual summon / no-reboot behaviour** | ⚠️ **Not yet verified on a vehicle** |

> Bench verification delivers synthetic frames through the same entry point as hardware RX, so every decoder and transmit gate runs the real code path — but the **transmit side is captured, not driven onto the bus**. It therefore proves that the decisions and frame contents are correct; it **does not prove the physical layer** (transceivers, bit rate, termination). Confirm CAN1 / CAN3 termination when testing on a bench.

---

## Acknowledgements

This firmware stands on three projects:

- [**06066060606060/P4can-universal-unlock**](https://github.com/06066060606060/P4can-universal-unlock) — the v3.35.3 baseline and every native feature. This firmware keeps all of it, adding only integration and board-level adaptation.
- [**lipanlp/Tesla-P4CAN-Ultra**](https://github.com/lipanlp/Tesla-P4CAN-Ultra) — the original unlimited-range summon implementation.
- [**Kaiser-DMr/p4can-firmware-ban-reboot-fix**](https://github.com/Kaiser-DMr/p4can-firmware-ban-reboot-fix) — the original no-reboot fix.

Upstream Android dashboard: [Download APK](https://github.com/06066060606060/t2can-universal-unlock/releases/tag/android_1.2.1)

Upstream community: [Discord](https://discord.gg/euPbYG8Npc)

---

## Build

Use Arduino-ESP32 3.3.12 with these settings:

- Board: `ESP32P4 Dev Module`
- Chip variant: **check your chip revision**
- Flash size: 32 MB
- Partition scheme: `app3M_fat9M_16MB`
- PSRAM: enabled
- USB mode: Hardware CDC/JTAG
- CDC on boot: enabled

postv3 (REV3 boards):

```text
esp32:esp32:esp32p4:ChipVariant=postv3,FlashSize=32M,PartitionScheme=app3M_fat9M_16MB,PSRAM=enabled,USBMode=hwcdc,CDCOnBoot=cdc,FlashMode=qio
```

prev3 (REV1 boards):

```text
esp32:esp32:esp32p4:ChipVariant=prev3,FlashSize=32M,PartitionScheme=app3M_fat9M_16MB,PSRAM=enabled,USBMode=hwcdc,CDCOnBoot=cdc,FlashMode=qio
```

### Chip revision

Before building, check whether your ESP32-P4 is **V1.X or V3.X** — picking the wrong one prevents the board from booting.

---

## Disclaimer

> This project is **for learning and exchange only**, is **not affiliated with Tesla**, and **must not be connected to any real vehicle wiring**. By using this firmware you confirm that you have read and accepted every clause below.

**0. Learning only · Not affiliated with Tesla · No real-vehicle wiring**

- **For learning and exchange only**: this project is a technical demonstration for CAN bus protocol research. It does not provide any form of real-vehicle modification guide, and it neither encourages nor authorises any modification.
- **Not affiliated with Tesla**: this is an independent third-party open-source work — not an official Tesla product, and not authorised, sponsored or endorsed by Tesla. Vehicle and frame names appear for technical description only; the respective trademarks belong to their owners.
- **Must not be connected to any real vehicle wiring**: this firmware is limited to research and verification on development boards, standalone benches and CAN analysers — **non-vehicle environments only**. Connecting it to the CAN bus, vehicle wiring or OBD port of any real vehicle is **prohibited**.

**1. Use at your own risk**

This firmware reads, rewrites and re-transmits frames on a CAN bus; improper handling even in a non-vehicle environment can damage hardware or cause loss. All consequences — including but not limited to device damage, data loss, property damage and personal injury — **are the sole responsibility of the user**. The authors and contributors accept no liability whatsoever.

**2. Unlimited-range summon requires human supervision**

This firmware extends summon beyond the Bluetooth / UWB range limit, and during a summon the vehicle moves on its own **with nobody necessarily standing next to it**. The feature is therefore **for understanding the protocol only**, and in any case:

- Only use it in an enclosed area with a **clear line of sight and no obstacles**, with a person supervising the whole time.
- The release-to-stop behaviour depends on the phone frame arriving continuously (rewriting stops after 5 s without frames) — **do not treat it as a reliable automatic brake**.
- Never use it on public roads, in crowded areas, on slopes, next to chargers, or anywhere else that poses a safety risk.

**3. Real-vehicle behaviour is not yet verified**

In this release the summon and no-reboot logic was verified on a bench by injecting frames: frame contents and decision paths were confirmed, but **the transmit side never reached a physical bus, and real-vehicle CAN traffic and actual vehicle behaviour have not been verified in a car** (see [Verification status](#verification-status)). This project **provides no real-vehicle wiring scheme** and has never been tested on a real vehicle.

**4. Warranty and compliance**

Modifying the CAN bus may **void your vehicle warranty** and may conflict with local regulations, insurance terms or the vehicle's software agreements. Check the legality in your own jurisdiction and **do not use it for any unlawful purpose**.

**5. No warranty of any kind**

This project is provided "**AS IS**", without any express or implied warranty, including but not limited to merchantability, fitness for a particular purpose and non-infringement. The authors make no commitment to provide technical support, ongoing maintenance or fixes.

**6. Third-party code**

This firmware contains code from upstream projects (see [Acknowledgements](#acknowledgements)); that code is provided by its own authors under its own terms, and the authors here make no guarantee as to its correctness or suitability. The upstream projects are likewise not affiliated with Tesla.

---

## License

GNU GPL v3 or later.
