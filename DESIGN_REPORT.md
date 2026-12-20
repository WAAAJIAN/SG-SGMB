# SG-SGMB Design Status Report

**Project:** SpiderGwen MotherBoard (SG-SGMB)
**MCU:** ESP32-S3-WROOM-1U
**Tool:** KiCad 10.0
**Last updated:** 2026-12-20
**Status:** Schematic and 2-layer PCB layout complete. DRC clean. Not fabricated (project discontinued).

---

## Overview

The SG-SGMB is the embedded controller board for the SpiderGwen hexapod. It stacks onto a Raspberry Pi 4 through the 40-pin header and handles the real-time work: the half-duplex UART bus to 18 ST3215 servos, the IMU and six foot switches. It talks to the Pi over SPI. Servo and logic power come from the SG-SGPB power board through J12.

---

## Board Summary

| Item | Value |
|---|---|
| Size | 56 × 85 mm |
| Layers | 2 (F.Cu, B.Cu), GND pours on both layers |
| Footprints | 66 (29 BOM lines) |
| Vias / track segments | 158 / 582 |
| Outputs | Gerbers + drill (`SGMB-GER.zip`), BOM, schematic and PCB PDFs, STEP model |

---

## Schematic Structure

| Sheet | File | Contents |
|---|---|---|
| ESP32-S3 | `ESP32-S3.kicad_sch` | ESP32-S3-WROOM-1U, decoupling, strapping, JTAG and spare GPIO headers |
| Peripherals | `peripherals.kicad_sch` | Servo bus buffer, 6 servo leg connectors, MPU-6050, foot switch headers |
| RPi Interface | `RPi_interface.kicad_sch` | 2×20 stacking header, SPI to the Pi, 5 V bulk decoupling |
| Programmer | `programmer.kicad_sch` | USB-C, CP2102N, auto-reset, BOOT/RESET buttons, VBUS path |
| Power Routes | `power_routes.kicad_sch` | SGM2212 3.3 V LDO, power input header J12 |

---

## Key Parts

| Ref | Part | Function |
|---|---|---|
| U1 | ESP32-S3-WROOM-1U | Main MCU |
| U2 | MPU-6050 | 6-axis IMU, I²C |
| U3 | SGM2212-3.3 | 3.3 V LDO from +5 V |
| U4 | CP2102N (QFN-28) | USB-to-UART programmer |
| SN74LVC2G1 | SN74LVC2G241 | Half-duplex servo bus buffer, direction on IO4 |
| Q1, Q2 | L8050QLT1G | DTR/RTS auto-reset for EN and IO0 |
| Q3 | AO3401A | VBUS reverse-current protection |
| D2–D4 | LESD5D5.0CT1G | USB ESD protection |
| J6, J7, J9, LEG_3, LEG_5, LEG_6 | HCTL HC-5264-3A | Servo leg connectors (DATA, rail, GND); two per servo rail |
| J4, J5 | 2×4 and 2×2 headers | Six foot switch inputs (IO7, IO8, IO9, IO14, IO15, IO16) |
| J12 | 1×6 header | Power from SG-SGPB: +3V3, +5V, +7V4A/B/C, GND |
| SW1 (BOOT), SW2 (RESET) | PTS647 | Manual boot and reset |

---

## Power

| Rail | Source | Consumers |
|---|---|---|
| +7V4A / +7V4B / +7V4C | SG-SGPB via J12 | Servo leg connectors, two per rail |
| +5V | SG-SGPB via J12, RPi header pins 2/4, or USB-C VBUS via Q3 and R19 | SGM2212 input, RPi |
| +3V3 | SGM2212 (U3) from +5V, and SG-SGPB via J12 | CP2102N, logic |
| +ESP_3V3 | +3V3 through 0 Ω jumper R2 (removable to isolate the ESP32) | ESP32-S3, MPU-6050, servo buffer |

---

## Verification

Checked with `kicad-cli` (KiCad 10.0.2) on 2026-12-20:

| Check | Result |
|---|---|
| DRC: clearance, copper, unrouted nets | 0 errors, 0 unconnected items |
| DRC: schematic ↔ PCB parity | 0 issues |
| DRC: warnings | 4 cosmetic (2 silkscreen near board edge, 2 footprints differ from current library copy) |
| ERC | 0 real errors. 3 expected pin-type warnings (auto-reset emitters on RTS/DTR, RPi 5 V pins 2 and 4 tied together) and 12 labels on unused GPIO breakouts |

Full DRC output is in `DRC.rpt`.

### Changes on 2026-12-20

- Linked three servo leg footprints (LEG_3, LEG_5, LEG_6) to their schematic symbols; they had no schematic link. The schematic symbols (previously J8, J10, J11) were renamed to match the board.
- Boot and reset buttons use references SW1/SW2 on both schematic and board; "BOOT" and "RESET" remain on the silkscreen as text.
- Added PWR_FLAG symbols on VBUS, +7V4A/B/C, GND and +ESP_3V3 so ERC knows where power enters.
- Regenerated the BOM, schematic PDF and DRC report. Copper and visible silkscreen are unchanged, so the Gerbers still match.

---

## Open Items

- **Two sources on +3V3.** The SGM2212 output and the SG-SGPB 3.3 V buck (J12 pin 1) are tied together. Before fabrication, either drop +3V3 from J12 or isolate the LDO output (for example with a 0 Ω jumper), so the two regulators do not fight.
- **ESP32 native USB is not connected.** ESP_USB_D+/D− (IO19/IO20) are labelled but go nowhere; USB-C goes only to the CP2102N. Flashing works through the CP2102N, so this only matters if native USB is wanted.
- **Battery charger and protection** (BQ25887, S-8252) were considered but are not on this board.
- **Not fabricated or tested.** The project was discontinued before boards were ordered.
