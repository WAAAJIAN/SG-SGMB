# SG-SGMB — SpiderGwen MotherBoard

> **Part of the SpiderGwen Hexapod Project**
> Hardware design for the ESP32-S3-WROOM-1 based motor controller and sensor hub board.

---

## Overview

The **SG-SGMB** (SpiderGwen MotherBoard) is the embedded controller board at the heart of the SpiderGwen hexapod. It handles all real-time motor control and sensor interfacing, offloading these low-latency tasks from the Raspberry Pi brain. It physically stacks onto the Raspberry Pi via the 40-pin GPIO header and communicates over SPI0.

Power is supplied externally by the **[SG-SGPB](https://github.com/WAAAJIAN/SG-SGPB)** (SpiderGwen Power Board), which converts the 2S LiPo battery voltage into the servo and logic rails used by this board.

---

## Hardware

| Component | Part | Function |
|---|---|---|
| MCU | ESP32-S3-WROOM-1U | Main processor, Wi-Fi/BLE |
| USB-to-UART Bridge | CP2102N (QFN-28) | USB-C programming interface |
| Servo Line Driver | SN74LVC2G241 (VSSOP-8) | Half-duplex TX/RX isolation for servo bus |
| IMU | MPU-6050 (QFN-24) | 6-axis gyro + accelerometer, I²C |
| LDO Regulator | SGM2212-3.3 (SOT-223) | 3.3V rail from +5V |
| Host Interface | RPi 2×20 stacking header | Physical mount + SPI0 to Raspberry Pi |
| Foot Switches | 6× Microswitches | Foot contact detection |
| ESD Protection | LESD5D5.0CT1G (SOD-523) | USB D+/D− line protection |
| Power Switch | AO3401A (P-ch MOSFET, SOT-23) | Power path switching |
| Auto-Reset | L8050QLT1G (NPN, SOT-23) × 2 | DTR/RTS-controlled CHIP_PU / GPIO0 |

---

## Power Architecture

Power is sourced from the **SG-SGPB** via a 6-pin connector. +5V can also come from the Raspberry Pi header or from USB-C VBUS, and the SGM2212 LDO makes 3.3V from +5V, so the board can be programmed over USB-C without the SGPB.

| Rail | Source | Consumers |
|---|---|---|
| +7.4V (servo) | SG-SGPB | ST3215 servos (×18) via servo connectors |
| +5V | SG-SGPB or RPi 40-pin header (pins 2/4) | Board logic |
| +ESP_3V3 | +3V3 through 0 Ω jumper R2 | ESP32-S3, IMU, servo buffer |
| +3V3 | SGM2212 from +5V (also on J12 from SG-SGPB, see DESIGN_REPORT.md) | CP2102N, logic |

---

## Pin Mapping

### Servo Bus (ST3215 — Half-Duplex UART via SN74LVC2G241)
| ESP32 Pin | GPIO | Function |
|---|---|---|
| Pin 10 | IO17 | UART1 TX → servo bus |
| Pin 11 | IO18 | UART1 RX ← servo bus |
| Pin 4 | IO4 | SERVO_DIR — tri-buffer output enable |

> TX and RX share a single wire per the ST3215-7.4V protocol. The SN74LVC2G241 dual tri-state buffer prevents the receiver from seeing TX echoes during transmission. IO4 switches direction.

### IMU — MPU-6050 (I²C, addr 0x68)
| ESP32 Pin | GPIO | Function |
|---|---|---|
| Pin 5 | IO5 | I²C SCL |
| Pin 6 | IO6 | I²C SDA |

> AD0 tied low → address 0x68. Enable internal pull-ups in firmware for the I²C lines.

### Raspberry Pi Interface — SPI0 (via 2×20 stacking header)
| ESP32 Pin | GPIO | RPi SPI0 Signal | RPi Pin |
|---|---|---|---|
| Pin 18 | IO10 | CE0 | Pin 24 |
| Pin 19 | IO11 | MOSI | Pin 19 |
| Pin 20 | IO12 | CLK | Pin 23 |
| Pin 21 | IO13 | MISO | Pin 21 |

> The board physically mounts on the RPi via the 40-pin stacking header. +5V is drawn from the RPi (pins 2/4) when tethered without the SGPB.

### Foot Microswitches
| ESP32 Pin | GPIO | Switch |
|---|---|---|
| Pin 7 | IO7 | SWITCH_0 |
| Pin 8 | IO15 | SWITCH_1 |
| Pin 9 | IO16 | SWITCH_2 |
| Pin 12 | IO8 | SWITCH_3 |
| Pin 17 | IO9 | SWITCH_4 |
| Pin 22 | IO14 | SWITCH_5 |

> Each switch has a capacitor for hardware debouncing. Enable internal pull-ups in firmware — switches are active-low.

### Programmer (CP2102N — USB-C)
| CP2102N Signal | ESP32 Signal | Function |
|---|---|---|
| TXD | ESP_RXD0 (IO44) | Serial data to ESP |
| RXD | ESP_TXD0 (IO43) | Serial data from ESP |
| DTR | CHIP_PU (EN) | Auto-reset via NPN transistor |
| RTS | GPIO0 | Boot mode select via NPN transistor |

> DTR/RTS from the CP2102N drive two L8050QLT1G NPN transistors that pull down CHIP_PU and GPIO0, enabling automatic flashing without pressing buttons.

### Reserved / Caution Pins
| GPIO | Note |
|---|---|
| IO0 | Strapping pin — boot mode. Controlled by programmer auto-reset circuit |
| IO3, IO45, IO46 | Flash strapping — leave floating or per datasheet |
| IO35, IO36, IO37 | SPI PSRAM lines — do not use |
| IO39–IO42 | JTAG — available for debug |
| IO43 / IO44 | UART0 (TXD0/RXD0) — used for flashing and serial monitor |
| IO19 / IO20 | Native USB D−/D+ — not connected (USB-C goes to the CP2102N) |

---

## Schematic Structure

| Sheet | File | Contents |
|---|---|---|
| 1 — Overview | SG-SGMB.kicad_sch | Top-level hierarchy |
| 2 — ESP32-S3 | ESP32-S3.kicad_sch | MCU, decoupling, pin breakout |
| 3 — RPi Interface | RPi_interface.kicad_sch | 40-pin stacking header, SPI0 routing |
| 4 — Peripherals | peripherals.kicad_sch | Servo buffer, MPU-6050, microswitches |
| 5 — Power | power_routes.kicad_sch | LDO, power rail distribution from SGPB |
| 6 — Programmer | programmer.kicad_sch | USB-C, CP2102N, auto-reset circuit |

---

## Firmware Architecture

```
SG-SGMB Firmware
├── servo/          # ST3215 half-duplex UART driver (SN74LVC2G241 direction control)
├── imu/            # MPU-6050 I²C driver
├── switches/       # Foot microswitch debounce logic
├── spi_slave/      # SPI0 interface to Raspberry Pi
└── main/           # Task scheduler and state machine
```

### Communication with Raspberry Pi
The ESP32 operates as an **SPI slave** on SPI0. The RPi sends motion commands and reads back sensor data (IMU readings, foot switch states) over the 40-pin stacking header.

---

## Development Setup

### Requirements
- [ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/latest/) v5.x or [Arduino-ESP32](https://github.com/espressif/arduino-esp32)
- USB-C cable for flashing (CP2102N auto-reset — no buttons needed)

### Flash
```bash
idf.py -p /dev/ttyUSB0 flash monitor
```

---

## Related Boards

| Board | Repo | Function |
|---|---|---|
| SG-SGPB | [WAAAJIAN/SG-SGPB](https://github.com/WAAAJIAN/SG-SGPB) | Power board — 2S LiPo → servo and logic rails |
| SG-RPi | `SG-RPi/` | Raspberry Pi gait controller (software) |

---

## License

MIT — see [LICENSE](../LICENSE)
