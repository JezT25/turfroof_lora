# Low-Power LoRa Wireless Sensor Mesh Network for Icelandic Turf Roofs

![Keldur turf-house deployment](docs/images/deployment-site.jpg)

A field-deployed, battery-powered LoRa sensor network for monitoring soil and environmental conditions beneath Icelandic turf roofs.

Firmware for a low-cost, low-power LoRa sensor mesh network that monitors soil and environmental conditions beneath Icelandic turf roofs and forwards measurements to the [ThingSpeak](https://thingspeak.mathworks.com) cloud platform.

This repository accompanies the M.Sc. thesis *Design and Implementation of a Low-Power LoRa Wireless Sensor Mesh Network with Cloud Storage for Monitoring Soil Conditions on Icelandic Turf Roofs*, Electrical and Computer Engineering, University of Iceland (60 ECTS). The published thesis is available on [Skemman](https://hdl.handle.net/1946/54648).

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## Table of Contents

- [Overview](#overview)
- [Project Gallery](#project-gallery)
- [System Architecture](#system-architecture)
- [Hardware](#hardware)
- [Repository Structure](#repository-structure)
- [Operating Cycle](#operating-cycle)
- [Mesh Protocol](#mesh-protocol)
- [Building and Flashing](#building-and-flashing)
- [Configuration](#configuration)
- [LoRa Range Testing](#lora-range-testing)
- [Soil Moisture Calibration](#soil-moisture-calibration)
- [Evaluation Summary](#evaluation-summary)
- [Known Limitations](#known-limitations)
- [Future Improvements](#future-improvements)
- [Citation](#citation)
- [License](#license)
- [Author and Supervision](#author-and-supervision)

## Overview

Turf houses are part of Iceland's cultural heritage, so the monitoring system must be discreet and non-destructive. Sensor nodes are concealed beneath the turf, run for extended periods on battery power, and communicate over 433 MHz LoRa. A mains-powered base station collects the data and uploads it to the cloud for remote access.

Key features:

- Ultra-low-power operation: the node is in deep sleep between measurement windows, with sensors and radio power-gated by MOSFETs.
- Ledger-based LoRa mesh: nodes merge and rebroadcast a shared data ledger, so measurements can reach the base station directly or through intermediate nodes.
- CSMA/CA-style channel access with randomized backoff.
- Local data backup to microSD (SparkFun OpenLog) for missed transmissions.
- RTC-driven scheduling with hourly time synchronization broadcast by the base station.
- Lightweight RC4 packet obfuscation sized for the ATmega328P.
- Object-oriented C++ firmware with per-peripheral modules.

## Project Gallery

The system was designed, assembled, and evaluated at the Keldur turf-house site.
The images below show the deployment context, the sensor hardware, and the
network architecture.

| Assembled sensor nodes | Installed enclosure |
| --- | --- |
| ![Assembled sensor nodes](docs/images/sensor-nodes.jpg) | ![Sensor node enclosure in the field](docs/images/field-enclosure.jpg) |

| Sensor installation | Additional field photograph |
| --- | --- |
| ![Sensor site beneath the turf](docs/images/field-sensor.jpg) | ![Additional field photograph](docs/images/field-photo-1.jpg) |

![Additional field photograph](docs/images/field-photo-2.jpg)

### Keldur deployment map

The deployment map identifies the four sensor-node locations and their installation depths at the Keldur turf site. It is distinct from the Vellir range-test coverage map shown later.

![Keldur sensor deployment map](docs/images/keldur-deployment-map-portrait.jpg)

## System Architecture

```mermaid
flowchart LR
    subgraph Turf["Turf roofs (buried)"]
        N1["Sensor node 1"]
        N2["Sensor node 3"]
        N3["Sensor node 5"]
        N4["Sensor node 7"]
    end
    BS["Base station<br/>ESP8266 + SX1278"]
    NTP["NTP<br/>pool.ntp.org"]
    TS["ThingSpeak<br/>(HTTP)"]

    N1 <-- "LoRa 433 MHz" --> N2
    N2 <-- "LoRa 433 MHz" --> N3
    N3 <-- "LoRa 433 MHz" --> N4
    N1 <-- "LoRa 433 MHz" --> BS
    N4 <-- "LoRa 433 MHz" --> BS
    NTP --> BS
    BS -- "Wi-Fi" --> TS
```

### High-resolution architecture figure

![System architecture](docs/images/system-architecture-hd.png)

## Hardware


| Element | Sensor node | Base station |
| --- | --- | --- |
| MCU | Arduino Pro Mini (ATmega328P, 3.3 V, 8 MHz) | LOLIN D1 mini (ESP8266EX, 80 MHz) |
| Radio | Ra-02 (SX1278), 433 MHz | Ra-02 (SX1278), 433 MHz |
| Timekeeping | DS3231 RTC (alarm-based wake-up) | NTP over Wi-Fi |
| Sensors | Capacitive soil moisture v1.2, DS18B20 soil temperature, AHT10 air temperature and humidity, battery voltage divider | none |
| Storage | SparkFun OpenLog microSD logger | none |
| Power | 3 x 18650 Li-ion (3,500 mAh each, in parallel) | Mains adapter (USB-C) |
| Identification | 3-bit hardware ID switch (IDs 0 to 7) | Fixed ID 8 |

Hardware design files (custom 50.5 mm x 50.5 mm two-layer PCB), the bill of materials, and the full design rationale are documented in the published [thesis on Skemman](https://hdl.handle.net/1946/54648).

## Repository Structure

```text
.
├── system_node/                 Sensor node firmware (ATmega328P)
│   ├── system_node.ino          Entry point
│   └── lib/
│       ├── system_node.hpp      Build options, includes, component wiring
│       ├── IDevice.h            Shared data structure
│       ├── system/              Sleep/wake state machine, watchdog, battery cutoff
│       ├── hwio/                GPIO, sensor acquisition, power gating, hardware ID
│       ├── lora_module/         LoRa configuration, mesh logic, CSMA/CA, RC4
│       ├── rtc_module/          DS3231 alarms and time synchronization
│       └── sd_card_module/      OpenLog CSV logging
├── basestation_node/            Base station firmware (ESP8266)
│   ├── basestation_node.ino     Entry point
│   └── lib/
│       ├── config.hpp           Wi-Fi, active node map, ThingSpeak keys
│       ├── system.*             Main loop and data handling
│       ├── iot.*                Wi-Fi, NTP scheduling, ThingSpeak upload
│       └── lora_module.*        LoRa request/mesh collection, RC4
├── configs/config.txt           OpenLog configuration (9600 baud, escape character 26)
└── archive/                     Earlier prototypes and range-test sketches
```

## Operating Cycle

The network runs on an hourly schedule.

1. **Sleep.** Each node sleeps in power-down mode with the sensors and LoRa module power-gated. The DS3231 alarm interrupt is the only wake source.
2. **Measure and log.** At minute 59, second 30, a node wakes, powers the sensors, samples soil moisture, soil temperature, air temperature, humidity and battery voltage, and appends a timestamped CSV record to the microSD card.
3. **Listen.** The node enables the radio and listens for the base station.
4. **Collect.** At the top of the hour the base station starts a collection round. Nodes exchange and merge ledger packets until the base station holds a complete ledger or times out.
5. **Synchronize.** The base station broadcasts the current date and time. Nodes update the DS3231 and set the next alarm.
6. **Upload.** The base station uploads each active node's record to ThingSpeak.
7. **Return to sleep.** Nodes return to deep sleep. A second RTC alarm (minute 5) bounds the awake window, and a node also sleeps if its battery voltage falls to 3.25 V or below.

An 8-second hardware watchdog guards against firmware lock-ups while awake.

## Mesh Protocol

The mesh uses a ledger-inspired approach:

- The base station broadcasts a request, and nodes circulate a fixed-layout **ledger packet** that has one slot per hardware ID.
- A node inserts its own measurement in the slot given by its hardware ID, merges previously empty slots from received ledgers, recomputes the checksum, and rebroadcasts.
- Packets are human-readable fixed-width text, one per measurement type, with a header, bracketed comma-separated values, and a checksum slot.

| Header | Content |
| --- | --- |
| `TEMP:` | Air temperature |
| `HUMI:` | Relative humidity |
| `STMP:` | Soil temperature |
| `SMOI:` | Soil moisture (raw ADC) |
| `BATT:` | Battery voltage |
| `DATE:` | Time and date synchronization |

Example layout (96 bytes on air):

```text
TEMP:[000.00000,000.00000,000.00000,000.00000,000.00000,000.00000,000.00000,000.00000,000.00000]
```

The ninth field carries the checksum, an arithmetic sum of the eight node fields.

### Radio Parameters

| Parameter | Value |
| --- | --- |
| Frequency | 433 MHz |
| Bandwidth | 125 kHz |
| Spreading factor | SF10 |
| Coding rate | 4/5 |
| Preamble | 8 symbols |
| Sync word | `0x12` |
| TX power | 17 dBm (node), 20 dBm (base station) |
| Channel access | Carrier sense (noise limit -90 dBm), randomized backoff, 2 send attempts |

## LoRa Range Testing

The separate range evaluation was conducted around Vellir in Hafnarfjörður.
The map below is an indicative coverage illustration for the single-hop
433 MHz LoRa tests, not the Keldur deployment map and not a measured coverage
boundary. Blue regions indicate estimated areas of successful communication;
red regions indicate weak or absent signal due to terrain and structural
obstructions. Successful single-hop communication was observed at several
test locations within approximately 3 km, with recorded RSSI values from
-103 dBm to -113 dBm. Mesh relaying was not enabled during this range test.

![Indicative Vellir–Hafnarfjörður LoRa range-test coverage map](docs/images/range-test-coverage-map.png)

## Building and Flashing

### Requirements

- Arduino IDE 2.x (or Arduino CLI)
- Board support: **Arduino AVR Boards** (sensor node: Arduino Pro Mini, ATmega328P, 3.3 V / 8 MHz) and **ESP8266 Community** (base station: LOLIN (WEMOS) D1 mini)
- Libraries:

| Target | Libraries |
| --- | --- |
| Sensor node | `LoRa` (Sandeep Mistry), `OneWire`, `DallasTemperature`, `DS3232RTC`, `Adafruit AHTX0` (with `Adafruit BusIO` and `Adafruit Unified Sensor`), `Wire`, `SPI` |
| Base station | `LoRa` (Sandeep Mistry), `NTPClient`, `Time` (TimeLib), `ESP8266WiFi`, `ESP8266HTTPClient` |

### Procedure

1. Prepare the OpenLog microSD card by copying [configs/config.txt](configs/config.txt) to its root.
2. Set the hardware ID on each sensor node using the three-position switch.
3. Open [system_node/system_node.ino](system_node/system_node.ino), select the Pro Mini target, and upload.
4. Edit [basestation_node/lib/config.hpp](basestation_node/lib/config.hpp) (see [Configuration](#configuration)), open [basestation_node/basestation_node.ino](basestation_node/basestation_node.ino), select the D1 mini target, and upload.

### Build Options

Compile-time switches are defined in the `system_node.hpp` header of each target.

| Option | Target | Description |
| --- | --- | --- |
| `DEBUGGING` | Both | Enables serial diagnostics. Disable for deployment; on the node it also switches the serial port from OpenLog logging to console output. |
| `ENCRYPTING` | Both | Enables RC4 packet obfuscation. Must match on all devices. |
| `WDT_ENABLE` | Node | Enables the 8-second watchdog. |
| `SET_RTC_TIME` | Node | With `DEBUGGING`, sets the RTC from the PC build time. |

## Configuration

Deployment-specific values are set in [basestation_node/lib/config.hpp](basestation_node/lib/config.hpp):

| Setting | Purpose |
| --- | --- |
| `SSID`, `PASSWORD` | Wi-Fi credentials for the base station |
| `ACTIVE_DEVICES` | Marks which hardware IDs are deployed |
| `THINGSPEAK_API_KEYS` | One ThingSpeak write key per node ID |
| `ENCRYPTION_KEY` | Shared RC4 key (must be identical on nodes and base station) |

Each node maps to its own ThingSpeak channel with the following fields:

| Field | Quantity |
| --- | --- |
| 1 | Air temperature |
| 2 | Relative humidity |
| 3 | Soil temperature |
| 4 | Soil moisture (raw) |
| 5 | Battery voltage |

### ThingSpeak Channels

Channels are published under the ThingSpeak author `jvt6hiis`.

| Node (HW ID) | Channel |
| --- | --- |
| 1 | [Channel 2974951](https://thingspeak.mathworks.com/channels/2974951) |
| 3 | [Channel 2974954](https://thingspeak.mathworks.com/channels/2974954) |
| 5 | [Channel 2974955](https://thingspeak.mathworks.com/channels/2974955) |
| 7 | [Channel 2974956](https://thingspeak.mathworks.com/channels/2974956) |

> **Security note.** Wi-Fi credentials, ThingSpeak write keys, and the RC4 key are secrets. Do not publish real values; keep them out of version control and rotate any that have been committed.

## Soil Moisture Calibration

The capacitive soil-moisture sensor was calibrated separately from the Keldur
field deployment, using a prepared Icelandic soil sample. Gravimetric moisture
targets of 0%, 10%, 20%, 30%, and 40% were used as the reference, with a
HOBO MX2307 logger providing an independent comparison. The calibration
procedure was repeated twice. Testing was limited to 0–40% because the soil
approached saturation beyond that range.

The resulting second-order polynomial model achieved an in-sample RMSE of
approximately 3.01 percentage points. This is a laboratory calibration result,
not a direct validation of absolute moisture accuracy at every deployment site.

| Calibration setup | Sensors in prepared soil |
| --- | --- |
| ![Laboratory calibration setup](docs/images/calibration-setup.jpg) | ![Custom sensors installed in the prepared soil sample](docs/images/calibration-sample.jpg) |

## Evaluation Summary

Results reported in the thesis:

| Area | Result |
| --- | --- |
| Power consumption | Weighted average current of approximately 3.08 mA over the defined operating cycle |
| Estimated battery life | Approximately 142 days with 3 x 3,500 mAh cells (idealized; excludes low-temperature capacity loss) |
| LoRa range (Vellir, Hafnarfjordur) | Single-hop communication at several locations within approximately 3 km; RSSI -103 dBm to -113 dBm |
| Soil moisture calibration | Second-order polynomial over 0 to 40 % gravimetric content; in-sample RMSE of approximately 3.01 percentage points |
| Cloud upload | HTTP 200 responses; average upload time of approximately 1 to 2 s |
| Field deployment | Four nodes beneath four turf roofs at the Keldur turf-house site, with valid record spans of approximately 51 to 130 days |

Multi-hop relaying was observed qualitatively on the bench; no multi-hop range is reported.

## Known Limitations

- RC4 provides obfuscation only and is not suitable for high-security use. AES was evaluated and found too slow on the ATmega328P.
- The checksum is a lightweight arithmetic sum, not a CRC.
- A single network supports up to eight sensor nodes (3-bit hardware ID); the base station is counted separately.
- Soil moisture is transmitted as a raw ADC value and requires site-specific calibration to convert to volumetric or gravimetric content.

## Future Improvements

- **Binary packet format.** The current communication protocol uses
  human-readable, fixed-width ASCII packets. This was a deliberate design
  choice during development, as it made packet contents easy to inspect,
  understand, and debug during testing and deployment. However, transmitting
  measurements as text introduces unnecessary payload overhead compared to
  a compact binary representation. A potential improvement would be to
  replace the current format with packed C++ structures, allowing sensor
  readings and protocol fields to be transmitted more efficiently. This
  would reduce packet size and LoRa airtime, consequently reducing channel
  occupancy and radio energy consumption. Although this optimization was
  considered, it was not implemented within the scope and available
  development time of the project.

## Citation

```bibtex
@mastersthesis{tan2027turfroof,
  author = {Tan, Jezreel V.},
  title  = {Design and Implementation of a Low-Power LoRa Wireless Sensor Mesh Network with Cloud Storage for Monitoring Soil Conditions on Icelandic Turf Roofs},
  school = {University of Iceland},
  year   = {2027},
  type   = {M.Sc. thesis}
}
```

## License

Released under the [MIT License](LICENSE).

## Author and Supervision

**Jezreel V. Tan**, [jvt6@hi.is](mailto:jvt6@hi.is)
Faculty of Electrical and Computer Engineering, School of Engineering and Natural Sciences, University of Iceland

Supervisors: Helgi Þorbergsson, Ph.D., and Dórótea Höeg Sigurðardóttir
