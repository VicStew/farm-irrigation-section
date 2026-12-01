# Farm Irrigation Section / Sensor Node PCB

This repository contains the KiCad design for a solar-powered, ESP32-C6-based field node and a general-purpose learning platform. The same board is intended to be populated and configured as either:

- a **section node**, which reads local sensors, relays ESP-NOW traffic, measures water flow, and drives a two-relay motorised valve; or
- a **sensor node**, which measures local environmental and soil conditions and forwards them through a section node.

It is the hardware companion to the [Edge-AI Weather-Based Smart Irrigation Control System](https://github.com/VicStew/edge-ml-smart-irrigation-control). That project provides the `section_esp` and `sensor_esp` firmware, ESP-NOW packet flow, telemetry, and control logic. This repository documents the PCB and its electrical interfaces; firmware pin constants must match the net names and GPIO assignments below.

![Current PCB layout](pcb.png)

> **Design status:** this is an in-development PCB. Check the schematic, PCB revision, component ratings, polarity, enclosure, and local electrical requirements before ordering boards or connecting field wiring.

## Design at a glance

- **MCU:** ESP32-C6-WROOM-1-N8 (`U3`), powered from 3.3 V.
- **Power:** designed for a 3S 18650 Li-ion battery pack (nominally 11.1 V, 12.6 V fully charged) and a solar panel with an open-circuit voltage of no more than 26 V; includes a BQ24650 charger, 12 V-to-5 V buck stage, and 5 V-to-3.3 V regulation.
- **Telemetry:** ESP-NOW, implemented by the ESP32-C6; no Wi-Fi router is required for field-node traffic.
- **Interfaces:** I²C, SPI, SWIO, general-purpose 3.3 V I/O, USB, voltage sampling, and two relay outputs.
- **Intended field functions:** ambient/soil sensing, battery and solar-voltage monitoring, optional flow sensing, and a two-direction motorised valve.

## Repository contents


| File                                                              | Purpose                                                       |
| ----------------------------------------------------------------- | ------------------------------------------------------------- |
| `farm-irrigation-section.kicad_pro`                               | KiCad project file.                                           |
| `farm-irrigation-section.kicad_sch`                               | Top-level schematic.                                          |
| `farm-irrigation-section.kicad_pcb`                               | PCB layout.                                                   |
| `c6_pinout.kicad_sch`                                             | ESP32-C6, expansion connectors, and relay-control interfaces. |
| `esp32_c6_usb.kicad_sch`                                          | USB and programming/support circuitry.                        |
| `solar_battery_charger.kicad_sch`                                 | Solar charger and battery connection.                         |
| `5v_power_regulator.kicad_sch` / `3.3v_power_regulator.kicad_sch` | Power-conversion stages.                                      |
| `sampling_voltage_dividers.kicad_sch`                             | Solar and battery voltage-divider inputs.                     |
| `power_relays.kicad_sch`                                          | Two SPDT relay channels and field terminals.                  |

## ESP32-C6 pin assignment

The table is derived from the routed PCB nets, not from a proposed firmware map. GPIO names below are the ESP32-C6 IO numbers.


| ESP32-C6 GPIO                     | PCB net / function                             | Hardware destination                                                                                                                         |
| --------------------------------- | ---------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| GPIO0                             | `battery_adc`                                  | Battery-voltage divider output.                                                                                                              |
| GPIO1                             | `solar_adc`                                    | Solar-input voltage-divider output.                                                                                                          |
| GPIO2                             | `GPIO_2`                                       | `J7`, 3.3 V general-purpose input/output.                                                                                                    |
| GPIO3                             | `GPIO_3`                                       | `J4`, 3.3 V general-purpose input/output.                                                                                                    |
| GPIO4                             | `GPIO_4`                                       | `J3`, 3.3 V general-purpose input/output.                                                                                                    |
| GPIO5                             | `GPIO_5`                                       | `J5`, 3.3 V general-purpose input/output.                                                                                                    |
| GPIO6                             | `I2C_SDA`                                      | I²C connectors`J10` and `J13`.                                                                                                              |
| GPIO7                             | `I2C_SCL`                                      | I²C connectors`J10` and `J13`.                                                                                                              |
| GPIO8                             | `GPIO_8`                                       | Exposed MCU net; reserve/configure in firmware as needed.                                                                                    |
| GPIO9                             | `BOOT`                                         | Boot-mode control; do not use as a field signal without considering boot behaviour.                                                          |
| GPIO10                            | `RELAY_1`                                      | Relay channel 1 driver.                                                                                                                      |
| GPIO11                            | `RELAY_2`                                      | Relay channel 2 driver.                                                                                                                      |
| GPIO12 / GPIO13                   | `DB_N` / `DB_P`                                | Native USB data pair.                                                                                                                        |
| GPIO15                            | `GPIO_15`                                      | `J6`, 3.3 V general-purpose input/output.                                                                                                    |
| GPIO16 / GPIO17                   | `UART_RX` / `UART_TX`                          | UART/programming interface. Note the module pin functions are TXD0/GPIO16 and RXD0/GPIO17 respectively; verify signal direction in firmware. |
| GPIO18 / GPIO19 / GPIO20 / GPIO21 | `SPI_MOSI` / `SPI_MISO` / `SPI_CLK` / `SPI_CS` | SPI connectors`J12` and `J15`.                                                                                                               |
| GPIO22                            | `SWIO`                                         | SWIO connectors`J11` and `J14`.                                                                                                              |
| GPIO23                            | `GPIO_23`                                      | `J8`, 3.3 V general-purpose input/output.                                                                                                    |

## Low-voltage connectors

All JST signal connectors are 2.00 mm pitch. Pin numbering follows the KiCad footprint pin numbers, beginning at the pin-1 marking on the connector. Except where a connector is explicitly described as 5 V, field sensors must be compatible with **3.3 V logic**.


| Ref.  | Pins                                               | Connection                                    |
| ----- | -------------------------------------------------- | --------------------------------------------- |
| `J3`  | 1: 3.3 V, 2: GND, 3: GPIO4                         | General sensor / digital I/O.                 |
| `J4`  | 1: 3.3 V, 2: GND, 3: GPIO3                         | General sensor / digital I/O.                 |
| `J5`  | 1: 3.3 V, 2: GND, 3: GPIO5                         | General sensor / digital I/O.                 |
| `J6`  | 1: 3.3 V, 2: GND, 3: GPIO15                        | General sensor / digital I/O.                 |
| `J7`  | 1: 3.3 V, 2: GND, 3: GPIO2                         | General sensor / digital I/O.                 |
| `J8`  | 1: 3.3 V, 2: GND, 3: GPIO23                        | General sensor / digital I/O.                 |
| `J9`  | Odd pins 1/3/5/7/9: GND; even pins 2/4/6/8/10: 5 V | 2×5 auxiliary 5 V/GND header.                |
| `J10` | 1: 3.3 V, 2: GND, 3: I²C SCL, 4: I²C SDA         | I²C peripheral connector.                    |
| `J11` | 1: 3.3 V, 2: GND, 3: SWIO                          | SWIO peripheral/programming connector.        |
| `J12` | 1: 3.3 V, 2: GND, 3: MOSI, 4: MISO, 5: SCLK, 6: CS | SPI peripheral connector.                     |
| `J13` | 1: 3.3 V, 2: GND, 3: I²C SCL, 4: I²C SDA         | Second I²C peripheral connector.             |
| `J14` | 1: 3.3 V, 2: GND, 3: SWIO                          | Second SWIO peripheral/programming connector. |
| `J15` | 1: 3.3 V, 2: GND, 3: MOSI, 4: MISO, 5: SCLK, 6: CS | Second SPI peripheral connector.              |

## Power and high-current connections


| Ref.  | Connection             | Notes                                                                                                                                      |
| ----- | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `J18` | Solar input            | Two-pin solar-panel terminal feeding the charger input. The intended panel must not exceed**26 V open-circuit voltage**. Observe polarity. |
| `J19` | 3S 18650 battery pack  | Pin 1:`12V_BATTERY`; pin 2: GND. Intended for a 3-series 18650 Li-ion pack: 11.1 V nominal and 12.6 V fully charged. Observe polarity.     |
| `J17` | Relay 1 field terminal | Pin 1: GND, pin 2: COM1, pin 3: NO1, pin 4: NC1.                                                                                           |
| `J16` | Relay 2 field terminal | Pin 1: GND, pin 2: COM2, pin 3: NO2, pin 4: NC2.                                                                                           |

For a motorised ball valve, the two relays can be used as interlocked direction controls. The software project uses a timed, non-blocking valve sequence; make sure the relay contacts, supply, fuse, wiring, and valve current are rated for the installed actuator. Do not rely on the PCB documentation alone for mains-voltage switching.

## USB

The board provides two USB-C receptacles:

- `J2` carries the ESP32-C6 native USB pair, `DB_P` / `DB_N`.
- `J1` carries the separate USB data pair `DA_P` / `DA_N` used by the board’s USB/programming circuitry.

Use the schematic and the firmware upload method to select the correct port. Avoid powering the board from USB and the solar/battery system simultaneously until the power-path behaviour has been validated for the assembled revision.

## Firmware integration

The companion software has separate `section_esp` and `sensor_esp` sketches. Before flashing either role:

1. Update its GPIO constants to the table in this README; in particular the board’s voltage dividers are GPIO0 (`battery_adc`) and GPIO1 (`solar_adc`), while relay controls are GPIO10 and GPIO11.
2. Assign each physical sensor to one of the 3.3 V GPIO headers or the appropriate I²C/SPI port, then record the selected connector in the firmware configuration.
3. Configure node ID, peer MAC addresses, and the shared ESP-NOW channel consistently across master, section, and sensor nodes.
4. Calibrate soil-moisture, battery, solar, and flow readings on the actual hardware before autonomous control is enabled.
5. Test relay interlocking and valve travel with the actuator disconnected from water pressure first.

The current software design supports AM2301A ambient sensing, analog soil-moisture sensing, DS18B20 soil temperature, divided voltage inputs, tank float switches, and—on a section node—a ZJ-G1 flow sensor. The PCB exposes flexible interfaces rather than dedicating every connector to one sensor; the final firmware configuration is the source of truth for each installed node.

## Opening the design

Open `farm-irrigation-section.kicad_pro` in KiCad. The project uses hierarchical sheets, so keep all `.kicad_sch` files together in this directory. Before fabrication, run ERC and DRC from the current KiCad version and resolve or consciously waive every finding.

## Safety notes

- This is a learning-oriented, general-purpose board. Verify the battery chemistry, BMS/protection arrangement, charger configuration, solar-panel open-circuit voltage, and thermal design against the BQ24650 design before use.
- Use only a 3S 18650 Li-ion battery pack and a solar panel with a maximum 26 V open-circuit voltage unless the power and charging design has been recalculated and validated.
- Observe polarity on solar, battery, valve, and sensor wiring.
- Keep sensor and logic grounds common only where the design intends; protect long field cables from surge/ESD as appropriate.
- Treat relay terminals as potentially hazardous. Use appropriately rated wire, fusing, enclosure, strain relief, and isolation.
