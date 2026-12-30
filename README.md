# ESPHome Intergas Hybrid: Xtend, Xtore and gas boiler

Read and adjust your **Intergas Xtend** hybrid heat pump in **Home Assistant**, fully local, with two stacked ESP32 boards running **ESPHome**.

No cloud, no Intergas app, no custom integration, no changes to the heat pump. Plug the boards into USB power near the Xtend and everything shows up as normal Home Assistant entities.

> **Tested on:** Intergas Xtend Cool Grey 5 kW (split). Reading is also confirmed by a user on the **Xtend Monoblock** with an 80 L Xtore, firmware V1.31 ([#12](https://github.com/sanderlv/esphome-intergas-hybrid/issues/12)). Writing service parameters is not confirmed on the Monoblock, so be careful there. Reports are welcome, see [Reporting a problem or result](#reporting-a-problem-or-result).

![ESPHome](https://img.shields.io/badge/ESPHome-000000?logo=esphome&logoColor=white)
![Home Assistant](https://img.shields.io/badge/Home%20Assistant-local-41BDF5?logo=homeassistant&logoColor=white)
![Xtend firmware](https://img.shields.io/badge/Xtend%20firmware-V0.90%20%E2%80%93%20V1.31-2E7D32)
![Cloud](https://img.shields.io/badge/cloud-none-lightgrey)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Buy%20me%20a%20coffee-FF5E5B?logo=kofi&logoColor=white)](https://ko-fi.com/sanderlv)

## Features

| | |
|---|---|
| 📊 **80+ sensors** | Power, COP, energy (ready for the Energy dashboard), temperatures, refrigerant circuit, compressor and fan, pump and heater counters, status, error and lockout codes, boiler data |
| 🔧 **Service menu in Home Assistant** | The most useful settings as number fields and dropdowns; **Expert Mode** reads and writes any parameter P000–P255 |
| 🧠 **Automatic firmware detection** | ESP-1 reads the Xtend firmware and only asks for the fields that firmware has. After an Xtend firmware update it adapts by itself |
| 🚿 **xStore ready** | Optional sensors for the Intergas xStore hot water tank, switched on with one switch |
| 📡 **OTA updates** | For both boards, including the one on the Xtend's own network |
| 🚦 **Ready for automations** | Separate on/off sensors for compressor, water pump, defrost, boiler flame and silent mode |
| 🩺 **Diagnostics** | Data watchdog, link and WiFi health, remote restart |

<img width="420" alt="Xtend service parameters in Home Assistant" src="images/xtend-parameters.gif" />

## What works on which firmware

| | V0.90 | V1.10 | V1.31 |
|---|:-:|:-:|:-:|
| Core sensors: power, COP, energy, temperatures, refrigerant circuit, status and error codes | ✅ | ☑️ | ✅ |
| Boiler control flags and flame state (`b28c`, `b2bc`) | ✅ | ➖ | ➖ |
| Extra sensors: requested compressor frequency, fan 2, pump and heater counters, system supply and setpoint | ➖ | ➖ | ✅ |
| xStore sensors | ➖ | ➖ | ☑️ |
| Service parameters: read | ✅ | ❔ | ✅ |
| Service parameters: write | ✅ | ❔ | ✅ |
| Firmware detection, nothing to configure | ✅ | ✅ | ✅ |

✅ tested on my own unit (Xtend Cool Grey 5 kW, split) · ☑️ reported working by a user · ❔ should work, not tested yet · ➖ not available on this firmware

Running another firmware? Check **Xtend Software Version** in Home Assistant and open an issue, so this table grows.

## How it works

The Xtend has no ethernet. Its local API (`10.20.30.1`) is only reachable on the Xtend's own WiFi access point, and one ESP32 cannot be on two WiFi networks at the same time. So two boards share the work and talk over UART:

| Board | Network | What it does |
|---|---|---|
| **ESP-1** (`esp-1.yaml`) | Xtend WiFi | Polls the Xtend API every 10 s, reads the service parameters every 5 min, writes parameters on request, sends everything to ESP-2 |
| **ESP-2** (`esp-2.yaml`) | Home WiFi | Turns the data into Home Assistant entities and sends commands (maintenance, restart, parameter writes) to ESP-1 |

## Hardware

No special parts, no loose wires: two small ESP32 boards stacked on top of each other, like a D1 mini shield.

### Shopping list

| Part | Qty | Notes |
|---|:-:|---|
| **LOLIN S3 Mini** (ESP32-S3, by Wemos/LOLIN) | 2 | Pin headers are included with the board. Do not buy the "ESP32-S3 Super Mini": that is a different board with a different pinout |
| USB-C cable | 1 | Must be a **data** cable for the first flash. A charge-only cable does not work |
| USB power supply, 5 V, 1 A or more | 1 | A spare phone charger is fine |
| Soldering iron and solder | | A basic iron is enough: 16 solder joints in total |

### Which pins

The boards are connected through **one row of 8 pins**: the outer row with TX and RX. All other rows stay empty.

| Pin on the board | Used for |
|---|---|
| GPIO43 (TX) | Connected, not used |
| GPIO44 (RX) | Connected, not used |
| GPIO36 | Connected, not used |
| GPIO35 | Connected, not used |
| GPIO18 | Commands, ESP-2 → ESP-1 (maintenance, restart, parameters) |
| GPIO16 | Data, ESP-1 → ESP-2 |
| GND | Ground |
| 5V | Power: one board feeds the other through this pin |

Both boards sit the same way round, so every pin lands on the same pin of the other board: GPIO16 on GPIO16, GPIO18 on GPIO18. The configs use those two pins in opposite directions, so nothing has to cross.

| Top side: the used row runs along the edge (43, 44, 36, 35, 18, 16, GND, 5V) | Bottom side: the same row, with the pin labels |
|:-:|:-:|
| <img width="400" alt="LOLIN S3 Mini, top side" src="images/hardware-top.jpg" /> | <img width="300" alt="LOLIN S3 Mini, bottom side with pin labels" src="images/hardware-bottom.jpg" /> |

### Build it in 5 steps

1. **Mark the boards** ESP-1 and ESP-2, for example with a sticker or a dot of marker. Which one goes on top does not matter; on the photos below ESP-1 is the bottom board.
2. **Bottom board:** put the **female** header in the 8-pin row from the top (the side with the chip), sockets facing up. Solder it on the underside.
3. **Top board:** put the **male** header in the same row from the underside, pins pointing down. Solder it on the top side.
   *Tip:* plug the two headers into each other first and slide both boards on, then solder. Everything stays straight. Solder one pin per board, check that the header sits flat, then do the rest.
4. **Check every joint:** shiny and cone-shaped, and no solder touching the neighbouring pin.
5. **Flash both boards** (step by step in [Installation](#installation), also for beginners), then **stack** them: both chips facing up and both USB ports on the same side. Power them with **one** USB cable in either board, never two at the same time.

| Stacked, labelled ESP-1 and ESP-2 | Side view: one 8-pin header between the boards | Both USB ports on the same side |
|:-:|:-:|:-:|
| <img width="260" alt="Stacked boards, labelled esp-1 and esp-2" src="images/hardware-stack.jpg" /> | <img width="260" alt="Stacked boards, side view with the header" src="images/hardware-side.jpg" /> | <img width="260" alt="Stacked boards, both USB-C ports on the same side" src="images/hardware-usb.jpg" /> |

## Installation

You need a recent Home Assistant with **ESPHome Device Builder 2025.11.0 or newer**, a computer with **Chrome or Edge**, and a USB-C **data** cable.

Never used ESPHome before? No problem. You copy two text files, fill in your WiFi details, and ESPHome turns each file into firmware for a board. You only need the cable the first time.

The button names below are from the current ESPHome Device Builder. Older versions use slightly different names.

### Step 1: Install ESPHome

1. In Home Assistant, go to *Settings → Apps* (called *Add-ons* in older versions) and open the store.
2. Search for **ESPHome Device Builder**, install it, start it and open it.

### Step 2: Add the password for the fallback hotspot

1. In ESPHome, open **Secrets**.
2. Add this line, with a password of your own of at least 8 characters, and save:

   ```yaml
   Fallback_Hotspot: "choose-a-password"
   ```

### Step 3: Add the two files

Do this twice: once for `esp-1.yaml` and once for `esp-2.yaml`.

1. Open the file in this repository and click **Download raw file**.
2. In ESPHome, click **Create device** and choose **Import from File**. No such option? Create a new device, open it with **Edit** and replace all the text with the text of the file.
3. Click **Edit** and fill in your own details, see [Settings](#settings). Keep the quotes around passwords, and do not change the spaces at the start of a line.
4. Click **Save**.

### Step 4: Flash ESP-1 with the cable

Flash the boards one at a time, **before** you stack them.

1. Connect the ESP-1 board to your computer.
2. In ESPHome, click **Install** at `esp-1` and choose **Plug into this computer**. The first time this can take 10 minutes or more.
3. When it is ready, click **Open USB flasher**, then **Connect & install**, and choose the serial port of the board.
4. Wait until it is finished, then press the **RST** button on the board.

*No "Plug into this computer"?* Choose **Manual download**, download the **factory** file, open [web.esphome.io](https://web.esphome.io), click **Connect**, then **Install**, and choose that file.

*Board not found, or flashing fails?* Hold button **0**, press **RST** once, release **0** and try again. Still nothing? Try another cable, many USB-C cables can only charge.

### Step 5: Flash ESP-2

Do the same with the other board and `esp-2`.

### Step 6: Stack and connect

1. Stack the boards, place them near the Xtend and power them with one USB cable.
2. In Home Assistant, go to *Settings → Devices & services*. ESP-2 is discovered automatically: click **Add**. ESP-1 does not show up there, that is normal.
3. Check on the ESP-2 device page that **Xtend Poller Link**, **Xtend API Reachable** and **Xtend Data OK** are connected. This can take a minute.

Is **Poller Link** connected but **API Reachable** not? Then ESP-1 cannot reach the Xtend: check `xtend_ssid` and `xtend_password`.

### Step 7: Prepare for later updates

- **ESP-2:** click **Install** and choose **On the network**. No cable needed.
- **ESP-1:** press **Xtend Poller Maintenance Mode** once, so it shows up in your router. Give it a DHCP reservation there and put that address in `use_address` in `esp-1.yaml`. Then follow [Updating ESP-1](#updating-esp-1-ota).

### Settings

| File | Setting | What to fill in |
|---|---|---|
| `esp-1.yaml` | `xtend_ssid` / `xtend_password` | WiFi name and password of your Xtend |
| `esp-1.yaml` | `home_ssid` / `home_password` | Your home WiFi, only used for OTA updates |
| `esp-1.yaml` | `xtend_service_code` | Service menu code, only needed to write parameters. Keep `15`, the installer code from the Intergas manuals. Code `20` opens the expert level, where the Xtend itself warns about permanent damage. You do not need it for this project |
| `esp-1.yaml` | `use_address` | DHCP reservation of ESP-1 on your home WiFi |
| `esp-2.yaml` | `ssid` / `password` | Your home WiFi |
| `secrets.yaml` | `Fallback_Hotspot` | Password for the fallback hotspot of ESP-2, at least 8 characters |

ESP-1 deliberately has no `api:`. It can never reach Home Assistant, and with `api:` but no client, ESPHome reboots it every 15 minutes.

Place ESP-1 as close to the Xtend as you can. With a weak signal the connection can drop after a while; right next to the unit (around -40 dBm) it runs stable. Check **Xtend Poller WiFi Signal**.

## Firmware

ESP-1 reads the firmware version (field `47e0`) first and then decides which fields to ask for. You do not need to configure anything.

| Xtend firmware | Web app | Base fields (60) | Boiler control fields (2) | Extra fields (17) |
|---|---|:-:|:-:|:-:|
| older than V1.10, e.g. V0.90 | v0.6.2 | ✅ | ✅ | ➖ |
| V1.10 up to V1.30 | v0.7.0 | ✅ | ➖ | ➖ |
| V1.31 and newer | v0.8.2 | ✅ | ➖ | ✅ |
| Version not known yet | | ✅ | ➖ | ➖ |

Why this matters: when the Xtend is asked for a field its firmware does not have, it does not answer at all. Without detection one missing field would look like a broken connection (**Xtend API Reachable** off) and all sensors would go to unknown.

### Self-healing

| Situation | What ESP-1 does |
|---|---|
| Just started | Asks only for the base fields until it knows the firmware version |
| Request gets no answer, e.g. after the Xtend updated its firmware | Falls back to the base fields and reads the version again |
| No WiFi connection to the Xtend | Reports **Xtend API Reachable** off and reads the version again once the connection is back |
| A request with the extra fields fails 3 times in a row | Stops asking for the extra fields until the next reboot, so they can never block the rest |

On V1.10 and newer **Xtend Boiler Control Flags** and **Xtend Boiler Flame State (raw)** stay unknown, because those fields no longer exist. The flame is still visible in **Xtend Boiler, Heat Demand** ("Boiler flame detected").

### Extra fields (V1.31 and newer)

| Field | Entity |
|---|---|
| `658a` | Xtend Requested Compressor Frequency |
| `6c61` | Xtend Fan 2 Speed |
| `4a22` / `4eeb` | Xtend Heat Pump, Crankcase Heater Starts / Hours |
| `4a3c` / `4e13` | Xtend Heat Pump, Water Pump Starts / Hours |
| `4aeb` / `4e3a` | Xtend Heat Pump, Base Pan Heater Starts / Hours |
| `7fec` | Xtend Operational Mode (raw) |
| `621d` / `62ed` | Xtend System, CH Water, Supply / Setpoint |
| `61eb`, `610b`, `6115`, `61ba`, `6101`, `6117` | xStore sensors, see below |

The names come from the labels next to these fields in the Xtend web app.

### xStore (hot water tank)

The seven xStore sensors are disabled by default, so they do not clutter Home Assistant when you have no xStore. Have an Intergas xStore? Do this once:

1. Turn on **Xtend xStore Installed** (under *Configuration* on the ESP-2 device page). The setting survives a restart.
2. Enable the seven xStore sensors: *Settings → Devices & services → Entities*, search for "xStore", select them and choose **Enable**.

| Xtend xStore Installed | Result in Home Assistant |
|---|---|
| Off (default) | The xStore sensors stay unknown, nothing else changes |
| On | The xStore sensors show the values of your tank |

| Entity | Unit |
|---|---|
| Xtend xStore, Setpoint | °C |
| Xtend xStore, Temperature | °C |
| Xtend xStore, Available | % |
| Xtend xStore, Volume | L |
| Xtend xStore, Volume To Heat | L |
| Xtend xStore Status | text |
| Xtend xStore Status (raw) | |

My own unit has no xStore. A user with an 80 L Xtore on V1.31 reports sensible values ([#12](https://github.com/sanderlv/esphome-intergas-hybrid/issues/12)).

**Volume To Heat** (field `6101`) was called *Available Volume* and *Used Volume* before. It is 0 L when the tank is full and 87 L with 23 % available, and it drops while the tank is heating (65 to 41 L). So it is most likely the water that still has to be heated. Intergas does not document this field.

**xStore Status** shows the status as text: Standby, Starting, Heating, Suspended, Heat recovery or Postrun. Standby and Heating are confirmed on a real Xtore, the others are not.

After updating, enable the new sensors and remove the old entity.

### After a firmware update

Check which fields still exist: a field code is the block code plus the field code as used in the web app's JavaScript (`chunks_app.*.js`). Test the request in a browser on the Xtend WiFi: `http://10.20.30.1/api/stats/values?fields=...`.

## Updating ESP-1 (OTA)

ESP-1 is on the Xtend's network, so the ESPHome dashboard cannot reach it directly.

1. Press **Xtend Poller Maintenance Mode** on the ESP-2 device in Home Assistant.
2. ESP-1 joins your home WiFi for 10 minutes. Flash it from the ESPHome dashboard in that window.
3. Any reboot, including the one after the update, sends ESP-1 back to the Xtend WiFi.

Always update **both** boards from the same version of this repository: with an older `esp-2.yaml`, the new ESP-1 refuses parameter writes. Reading keeps working.

## Service parameters

The settings behind the service menu of the Xtend are read every 5 minutes. Reading needs no login. A write first checks the current value, logs in with the service code, writes one parameter and reads everything back, so Home Assistant always shows what the Xtend really stored.

> ⚠️ Wrong service parameters can stop your heating or damage the heat pump. Change only what you understand, write down the old value first, and do not automate frequent writes: every write is stored in the Xtend's memory.

### Always available

Under **Configuration** on the ESP-2 device page:

| Entity | What it does |
|---|---|
| Xtend P061 Max Compressor Speed Heating | Maximum compressor speed when heating, in % |
| Xtend P100 Hybrid Mode | How heat pump and boiler work together (all electric, minimum COP, ecological, economical, ...) |
| Xtend P101 Minimum COP | Below this COP the boiler takes over |
| Xtend P102 Bivalent Point | Above this outside temperature the boiler may not assist |
| Xtend P103 Boiler Only Below Outside Temperature | Below this outside temperature only the boiler heats |
| Xtend P104 Heat Pump Stop Above Return Temperature | Above this return temperature only the boiler heats |
| Xtend P157 / P158 / P159 Skip Compressor Frequency 1 / 2 / 3 | Compressor frequencies to skip, against resonance noise. `0` = off |
| Xtend P167 Silent Mode Compressor Percentage | Compressor limit in silent mode (used when P172 = 2) |
| Xtend P171 Silent Mode Off Below Outside Temperature | Silent mode is blocked below this outside temperature |
| Xtend P172 Silent Mode | Off, fixed 5 dB lower, limited to P167, or 5 dB lower below P171 |
| Xtend P192 Heating Curve Slope | Slope of the heating curve. Setting this to 0 switches the Xtend to its own compensation curve |
| Xtend P194 Max System Supply Temperature | Maximum supply temperature of Xtend and boiler together |
| Xtend P210 Heating Curve Shift | Moves the heating curve up or down |

Ranges come from the Xtend installation manual. P061 is not in the manual; 20–100 % is assumed.

### Expert Mode: any parameter

1. Turn on **Xtend Expert Mode**. It switches itself off after 10 minutes.
2. Enter the number in **Xtend Parameter Number**, e.g. `123` for P123.
3. Read the value in **Xtend Parameter Current Value**.
4. Enter the new value in **Xtend Parameter New Value** and press **Xtend Write Parameter**.

Values in Expert Mode are raw, as the API gives them: P101 `20` means COP 2.0, P192 `50` means slope 0.50.

**Xtend Parameter Write Status** shows the result of the last write, or why nothing was written. A value that is already set is not written again. Every write command between the boards carries a checksum: a damaged command is refused, never written.

## On/off sensors for automations

| Entity | On when |
|---|---|
| Xtend Compressor Running | The compressor runs |
| Xtend Water Pump Running | The water pump of the heat pump runs |
| Xtend Defrost Active | The heat pump is defrosting |
| Xtend Boiler Flame | The Xtend detects a flame in the boiler |
| Xtend Silent Mode Active | Silent mode is limiting the heat pump now |

## What "Boiler" means in the entity names

"Boiler" is the gas boiler (Dutch: *cv-ketel*) that works together with the Xtend, for example an Intergas Kombi Kompakt or Xtreme. It is **not** a hot water tank: that one is called "xStore" in the entity names.

## Diagnostics

| Entity | Meaning |
|---|---|
| Xtend Data OK | Off when no Xtend data arrived for 60 s. All Xtend sensors then go to unknown instead of freezing at their last value |
| Xtend API Reachable | ESP-1 gets an answer from the Xtend API |
| Xtend Poller Link | ESP-2 hears from ESP-1 |
| Xtend Poller WiFi Signal / Uptime / SSID / IP | Health of ESP-1 |
| Xtend Poller Restart | Restarts ESP-1 remotely |

Fields the Xtend reports as not available (32767) show as unknown. Not every Xtend/boiler combination provides **Xtend Boiler, CH Water, Return**, and **Xtend Boiler, CH Water, Setpoint** only has a value while the Xtend asks the boiler for heat.

## Example

<img width="423" height="1358" alt="Xtend entities in Home Assistant" src="https://github.com/user-attachments/assets/8da9e28a-c9f6-44da-8721-6e3009c3753a" />

## Reporting a problem or result

Open an [issue](https://github.com/sanderlv/esphome-intergas-hybrid/issues) with:

- your Xtend model (Cool Grey, other split or Monoblock) and, if you have one, the hot water tank
- the firmware version (**Xtend Software Version**, or the screen of the Xtend)
- the state of **Xtend API Reachable**, **Xtend Data OK** and **Xtend Poller Link**
- something does not work: the log of ESP-1, see below
- it works: a screenshot of the entities

### Getting the log of ESP-1

ESP-1 is on the Xtend's own WiFi, so its log is only available over USB. Do not use maintenance mode for this: ESP-1 does not talk to the Xtend then.

1. Take a laptop to the Xtend. ESP-1 has to stay within reach of the Xtend's WiFi.
2. Unplug the USB power supply and connect the USB port of **ESP-1** to the laptop with a **data** cable. ESP-2 can stay on top, it gets its power through ESP-1.
3. Open [web.esphome.io](https://web.esphome.io) in Chrome or Edge, click **Connect** and choose the serial port of the board.
4. Click **Logs** and let it run for 2 minutes. Do not install anything here: that would overwrite ESP-1.
5. Copy the text, or download it, and add it to the issue.

Remove your WiFi names, the serial number in the Xtend's WiFi name, and any password before you post: issues are public.

The lines with `xtend` and `http_request` matter most, for example `Firmware V1.31`, `HTTP error` or `Xtend API request failed`.

## Support

This project is free and stays free. If it helps you get more out of your Xtend, you can [buy me a coffee on Ko-fi](https://ko-fi.com/sanderlv).

## License

Copyright © 2026 sanderlv, all rights reserved. Free for your own personal use with your own settings filled in; modifying or redistributing is not allowed. See [LICENSE](LICENSE), which also lists the third-party notices.

## Credits

Built with the help of:

- [thomasvt1/xtend-bridge](https://github.com/thomasvt1/xtend-bridge), including [parse-message.js](https://github.com/thomasvt1/xtend-bridge/blob/main/parse-message.js)
- [WillemD61/XTEND-plugin](https://github.com/WillemD61/XTEND-plugin)
- [DSchoutsen/HA_connection_Xtend](https://github.com/DSchoutsen/HA_connection_Xtend)
- [svdlinde42/ha-intergas-xtend-local-ap](https://github.com/svdlinde42/ha-intergas-xtend-local-ap) (service parameter API)
