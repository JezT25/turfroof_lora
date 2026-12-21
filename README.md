# A LoRa mesh for Iceland’s turf roofs

Four battery-powered nodes monitored the turf roofs at Keldur, Iceland, through the winter of 2025–26. Hidden in the turf, they sampled soil temperature, soil moisture, air temperature and humidity every hour. Only the base station needed Wi-Fi.

![Grass-covered roofs and wooden gables at Keldur in South Iceland](docs/images/deployment-site.jpg)

**[HOBO comparison](#how-the-nodes-compared-with-hobo-loggers) · [LoRa range test](#lora-range-test) · [Deployment map](#keldur-deployment) · [Hardware](#hardware) · [Build the firmware](#build-the-firmware) · [Thesis](https://hdl.handle.net/1946/54648)**

Keldur is a museum. Running cables over the roofs or mounting equipment on the gables would change what visitors see. Instead, each roof has a concealed Arduino node with a 433 MHz LoRa radio and a local microSD log. An ESP8266 in the attic collects the readings and sends them to ThingSpeak.

## How the nodes compared with HOBO loggers

**Over 95 shared days, Node 3 tracked the warming and cooling of the turf closely.** Its daily mean soil temperature was **0.56 °C lower** than HOBO sensor #95 on average, with a Pearson correlation of **0.98**. Against sensor #93, the mean difference was smaller at **0.16 °C lower**, with a correlation of **0.91**.

![Daily mean soil temperatures from the four LoRa nodes above and the four Turf-House Monitoring Project sensors below. Both sets show the late-December thaw.](docs/images/keldur-hobo-temperature.png)

*Figure 4.18 · Both systems recorded the November cooling, a long spell near freezing and a sharp rise in late December.*

The University of Iceland’s Turf-House Monitoring Project supplied readings from four HOBO MX2307 soil sensors on one roof at depths of 15–240 mm. Our nodes occupied four roofs at 60–85 mm. Across all 16 pairings, **correlations ranged from 0.75 to 0.98** and our nodes averaged **0.16–3.33 °C colder**. Correlation measures how closely temperatures rise and fall together. Different depths, roof locations and interior heating prevent a direct test of absolute accuracy.

<details>
<summary>All 16 temperature comparisons, humidity and soil moisture results</summary>

![Correlation matrix for four LoRa nodes versus four HOBO sensors. Node 3 had the strongest correlations, from 0.91 to 0.98.](docs/images/keldur-temperature-correlation.png)

*Figure 4.19 · Each comparison used daily means from shared days with at least 12 valid hours: 64 days for Node 1, 95 for Node 3, 70 for Node 5 and 50 for Node 7.*

**Relative humidity.** Compared with the project’s outdoor air sensor, the exposed sensors on Nodes 5 and 7 averaged **1.1 percentage points higher** and **1.8 points lower**, respectively. Their correlations were moderate (0.62 and 0.60).

**Soil moisture.** The project reported dielectric permittivity, not water content. Field readings fell outside the lab calibration range, so the thesis used the first half of each node’s data to estimate an offset and tested it on the second half.

| Node | Test days within the four HOBO sensors’ permittivity range | Correlation with their daily mean |
| --- | ---: | ---: |
| 1 | 53% | 0.86 |
| 3 | 75% | 0.76 |
| 7 | 88% | 0.55 |

Node 5 was excluded because it reported the same ADC value (768) for 47.5% of the hours. These percentages describe agreement after adjustment, not absolute moisture accuracy. See [thesis §4.6.5, Table 4.8](https://hdl.handle.net/1946/54648).

</details>

<details>
<summary>How the roofs compared with the Sámsstaðir weather station</summary>

**The soil stayed close to freezing through much of the winter observation period.** Even when ground-level temperatures at Sámsstaðir swung several degrees above and below zero, the four roofs showed much smaller daily changes.

![October–December 2025: four roof soil temperature traces cluster near 0 °C while the dashed weather station trace fluctuates more widely](docs/images/keldur-soil-temperature.png)

*Keldur soil temperatures compared with the Icelandic Meteorological Office’s Sámsstaðir station, 9.75 km away. Adapted from thesis Figure 4.13. The plot covers part of the deployment; gaps in uploads mean that flat lines alone do not establish continuous readings.*

</details>

## LoRa range test

**Five locations around Vellir, Hafnarfjörður, received packets directly from the base station within about 3 km.** The fence-mounted transmitter sent one packet per second. A mobile node in a car logged received signal strength (RSSI) to a laptop.

| Fence-mounted transmitter · Figure 3.16 | Indicative coverage · Figure 4.5 |
| --- | --- |
| ![Orange LoRa base station mounted at chest height on a fence at Vellir](docs/images/vellir-base-station.jpg) | [![Vellir map: blue indicates estimated reception and red indicates weak or absent signal](docs/images/range-test-coverage-map.png)](docs/images/range-test-coverage-map.png) |

| Test location | Average received signal strength |
| --- | ---: |
| Ásvallalaug | −113 dBm |
| Holt | −103 dBm |
| Fish Drying Area | −112 dBm |
| Vatnslíð | −103 dBm |
| Netto | −112 dBm |

*Measured RSSI from [thesis Table 4.5](https://hdl.handle.net/1946/54648) · 433 MHz antennas · 17 dBm transmit power · SF10 · 125 kHz bandwidth · coding rate 4/5.*

The map estimates where reception was good (blue) or weak to absent (red). Obstructions caused occasional packet loss. The test did not record per-site packet counts, so it cannot establish a delivery rate or a reliable 3 km radius. **This was a single-hop test.** Mesh forwarding was observed on the bench, not range-tested.

## Keldur deployment

On **17 October 2025**, the team installed one node per roof at Keldur in Rangárvellir. The turf layer was about 170 mm deep. The red numbers on the plan are hardware IDs, ordered **5, 3, 1, 7** from left to right.

[![Keldur roof plan with all four sensor positions, installation depths and building elevations. Open the full-size drawing.](docs/images/keldur-deployment-map.png)](docs/images/keldur-deployment-map.png)

*Figure 4.10 · [Open the full-size deployment drawing](docs/images/keldur-deployment-map.png)*

| Enclosure in the turf | Installation area |
| --- | --- |
| ![Orange sensor enclosure visible among the grass with a probe beside it](docs/images/field-enclosure.jpg) | ![View across the grass-covered roof with a narrow opening in the turf](docs/images/field-sensor.jpg) |

| Node · ThingSpeak | Depth below turf surface | Air temperature and humidity sensor | Last valid upload | Record span |
| --- | ---: | --- | --- | ---: |
| [1](https://thingspeak.mathworks.com/channels/2974951) | 80 mm | Inside enclosure | 26 Dec 2025 | 70.8 days |
| [3](https://thingspeak.mathworks.com/channels/2974954) | 60 mm | Inside enclosure | 23 Feb 2026 | 129.5 days |
| [5](https://thingspeak.mathworks.com/channels/2974955) | 65 mm | Above enclosure | 2 Jan 2026 | 77.5 days |
| [7](https://thingspeak.mathworks.com/channels/2974956) | 85 mm | Above enclosure | 6 Dec 2025 | 50.9 days |

Record span measures the time between the first and last valid ThingSpeak uploads, **not battery life or uninterrupted uptime**. All four final readings were above the 3.25 V cutoff. The reason each node stopped reporting remains unknown (thesis Table 4.6).

## Hardware

| Sensor nodes before installation | Base station at Keldur |
| --- | --- |
| ![Four open orange cases showing the custom boards, battery holders and external probes](docs/images/sensor-nodes.jpg) | ![Laptop and LoRa base station equipment set up among the attic timbers](docs/images/onsite-testing.jpg) |

| Component | Sensor node | Base station |
| --- | --- | --- |
| Controller | Arduino Pro Mini, ATmega328P (3.3 V, 8 MHz) | LOLIN D1 mini, ESP8266EX |
| Radio | Ra-02 (SX1278), 433 MHz | Ra-02 (SX1278), 433 MHz |
| Clock | DS3231 with wake alarms | NTP over Wi-Fi |
| Storage | SparkFun OpenLog, microSD (CSV) | ThingSpeak over HTTP |
| Power | Three 3,500 mAh 18650 cells in parallel | Mains-powered USB adapter |
| ID | Three switches select IDs 0–7 | Fixed ID 8 |

The node uses a custom 50.5 × 50.5 mm two-layer PCB. Chapter 3 of the [thesis](https://hdl.handle.net/1946/54648) covers the schematic, board layout and enclosure design.

## How the mesh works

![System concept: sensor nodes exchange data over LoRa, a base station forwards it to the cloud, and users access it through a website](docs/images/system-architecture-hd.png)

*Figure 3.1 · Logical connections, not a map of measured radio links at Keldur.*

1. **30 seconds before the hour**, the RTC wakes each node. It powers the sensors, takes five readings and writes a timestamped CSV row to microSD. The local copy can fill gaps after a missed transmission.
2. **On the hour**, the base station requests one measurement type at a time. Each node adds its reading to a shared packet, fills empty slots from packets it hears and rebroadcasts the result. A neighbor can carry a reading that the base station missed.
3. **After collection**, the base station broadcasts the time and uploads each active node’s data. The nodes switch off the radio and sensors and return to deep sleep. A second alarm at five minutes past the hour limits the awake window.

<details>
<summary>Packet format, radio settings and ThingSpeak fields</summary>

Each fixed-width text packet has eight node slots indexed by hardware ID. The ninth value is their arithmetic sum. For example, an empty air-temperature packet before obfuscation looks like this:

```text
TEMP:[000.00000,000.00000,000.00000,000.00000,000.00000,000.00000,000.00000,000.00000,000.00000]
```

| Header | Reading | Source | ThingSpeak field |
| --- | --- | --- | ---: |
| `TEMP:` | Air temperature | AHT10 | 1 |
| `HUMI:` | Relative humidity | AHT10 | 2 |
| `STMP:` | Soil temperature | DS18B20 | 3 |
| `SMOI:` | Soil moisture, raw ADC count | Capacitive probe v1.2 | 4 |
| `BATT:` | Battery voltage | Voltage divider | 5 |

`DATE:` carries the clock synchronization message. It is not a sensor reading.

Both radios use 433 MHz, 125 kHz bandwidth, SF10, coding rate 4/5, an eight-symbol preamble and sync word `0x12`. Transmit power is 17 dBm on the node and 20 dBm at the base station. Nodes listen before transmitting and use randomized backoff.

See the [node radio implementation](system_node/lib/lora_module/lora_module.cpp), [base station collector](basestation_node/lib/lora_module.cpp) and [ThingSpeak uploader](basestation_node/lib/iot.cpp).

</details>

## Build the firmware

Use Arduino IDE 2.x with the following board packages and libraries. Install library dependencies when prompted.

| Target | Board package and selection | Libraries |
| --- | --- | --- |
| [Sensor node](system_node/system_node.ino) | Arduino AVR Boards → Arduino Pro or Pro Mini → ATmega328P (3.3 V, 8 MHz) | LoRa by Sandeep Mistry, OneWire, DallasTemperature, DS3232RTC, Adafruit AHTX0 |
| [Base station](basestation_node/basestation_node.ino) | ESP8266 Community → LOLIN (WEMOS) D1 mini | LoRa by Sandeep Mistry, NTPClient, Time (TimeLib) |

1. **Prepare the nodes.** Copy [config.txt](configs/config.txt) to the root of each OpenLog microSD card. Set a unique hardware ID from 0 to 7 on each node.
2. **Configure the base station.** In [config.hpp](basestation_node/lib/config.hpp), set `SSID` and `PASSWORD`, mark the deployed IDs in `ACTIVE_DEVICES` and assign each ID its own ThingSpeak channel write key in `THINGSPEAK_API_KEYS`. Use the five fields listed above.
3. **Match the radio settings.** Check `ENCRYPTING` and, if enabled, `ENCRYPTION_KEY` in both the [node header](system_node/lib/system_node.hpp) and [base station header](basestation_node/lib/system_node.hpp).
4. **Upload both sketches.** Select the corresponding board and port for each target. Leave `DEBUGGING` off on deployed sensor nodes so the serial port writes to OpenLog. The node also supports `WDT_ENABLE` for the eight-second watchdog and `SET_RTC_TIME` in debug builds to initialize the clock from the build time.
5. **Check the first collection round.** After the hour, compare the local CSV row with the five fields in that node’s ThingSpeak channel.

> **Security:** Keep credentials and write keys out of version control. The firmware uses HTTP for uploads and optional RC4 obfuscation on the radio link. Neither the obfuscation nor the arithmetic checksum authenticates packets.

## Bench and field tests

| Test | Result | Interpretation |
| --- | --- | --- |
| Power | 3.08 mA average, calculated from measured operating states | A nominal 10,500 mAh pack gives **142 days** under ideal conditions, before cold-weather capacity loss. |
| Cloud | About 1–2 seconds per upload | ThingSpeak integration tests returned HTTP 200. |

### Soil moisture calibration

**Field 4 is a raw ADC count, not a moisture percentage.** In the lab, the probes were tested twice in prepared Icelandic soil at gravimetric moisture targets of 0%, 10%, 20%, 30% and 40%. A HOBO MX2307 provided an independent comparison.

| Calibration bench | Probe placement | Adding water in steps |
| --- | --- | --- |
| [![Laptop, soil tray and reference instrument](docs/images/calibration-setup.jpg)](docs/images/soil-calib.jpg) | ![Probes inserted side by side in the prepared soil](docs/images/calibration-sample.jpg) | [![Spray mister, soil sample and wired probe on the bench](docs/images/calibration-misting.jpg)](docs/images/soil-calib2.jpg) |

The quadratic fit had an in-sample root mean square error of **3.01 percentage points**. The sample did not come from Keldur. Calibrate against the soil at your site before converting readings to moisture content.

## Thesis and citation

[Jezreel V. Tan](mailto:jvt6@hi.is) · Electrical and Computer Engineering, University of Iceland · Supervised by Helgi Þorbergsson and Dórótea Höeg Sigurðardóttir.

[Read the M.Sc. thesis on Skemman](https://hdl.handle.net/1946/54648) for the original figures, experimental methods and full results. The firmware is released under the [MIT License](LICENSE).

<details>
<summary>BibTeX</summary>

```bibtex
@mastersthesis{tan2027turfroof,
  author = {Tan, Jezreel V.},
  title  = {Design and Implementation of a Low-Power {LoRa} Wireless Sensor Mesh Network with Cloud Storage for Monitoring Soil Conditions on Icelandic Turf Roofs},
  school = {University of Iceland},
  year   = {2027},
  type   = {M.Sc. thesis},
  url    = {https://hdl.handle.net/1946/54648}
}
```

</details>
