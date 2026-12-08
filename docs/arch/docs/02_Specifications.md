# Universal Controller — Specifications

| | |
|---|---|
| Document | 02_Specifications.md — the interfaces every module follows |
| Status | Draft 0.1 (2026-11-29). Written for the Fieldbus base card schematic: stack bus, 4G UART link, battery socket, power stage. The enclosure family is not written yet. |
| Requirements | `01_Requirements_PRD.md`; IDs in brackets. Values marked **proposed** need the owner's confirmation. Open points are listed per section and collected in §6. |

Module-specific design (schematics, pin maps inside a module, BOM) lives in each module's repo, not here.

---

## 1. Stack bus (SYS-2, SYS-4, SYS-5, SYS-11, SYS-12, MECH-3, D-34, R23)

### 1.1 Connector
- Two identical right-angle Molex Micro-Fit 3.0 headers per module (BUS-L, BUS-R). All four pins are joined on the PCB, so the bus passes straight through and modules can stack in any order.
- Part: Molex 43650-0400 (single row, Fieldbus draft BOM) or 43045-0400 (dual row, R23). **Open (D-34).** The pin map below holds for both.
- Jumper: two receptacle housings and 4 × 20 AWG, with BUS_V twisted with GND and A twisted with B. One jumper ships with each module, sized for its width (about 110 mm for the Fieldbus controller).
- The open header on an end module is closed with an empty receptacle housing (EMC-3).

### 1.2 Pin map
| Pin | Signal | Notes |
|---|---|---|
| 1 | BUS_V | Unregulated stack supply, 5–32 V DC, SELV |
| 2 | GND | Stack ground |
| 3 | RS485_A | Non-inverting line |
| 4 | RS485_B | Inverting line |

### 1.3 Electrical
- **BUS_V:** 5–32 V. Each power contact is rated ≥ 3 A continuous; a full stack draws about 1.7 A at 12 V. Every module draws from BUS_V through its own power stage, and may feed it from its own DC input (PWR-4, §4).
- **RS-485:**
  - half duplex and non-isolated
  - 3.3 V transceiver with an IEC 61000-4-2 ESD rating (TI THVD1420 on the Fieldbus controller, ST ST3485EB as alternate)
  - driven by a UART with hardware driver-enable, 8N1
- **Rate:** 2 Mbit/s **proposed**, with headroom to about 4 Mbit/s (SYS-4). The transceiver must be rated for the chosen rate; confirm this in the THVD1420 datasheet.
- **Termination and bias, proposed:** no fixed 120 Ω termination. Each module's slot in the stack is unknown, and a 5-module bus is only about 0.6 m long. Receivers with bus-idle failsafe keep the line defined. Verify on a 5-module stack at 2 Mbit/s before the first fab (S-1).
- **D-39 (CSMA on the bus)** may later drive DE from inverted TXD in hardware. Each host keeps its DE line from the MCU so that either way works.

### 1.4 Protocol
- The coordinator hands out transmit turns on a cycle of about 20 ms (SYS-5).
- Frames are publish–subscribe, carrying a topic, sequence number, CRC and message authentication code (SYS-12).
- The frame format and topic list belong in the firmware specification, not here.

---

## 2. 4G UART link (D-29, CELL-13)

### 2.1 Function
A dedicated point-to-point link between a host module and the 4G modem card, separate from the stack bus. It is UART only; USB was dropped. On the Fieldbus controller the host side is on the base card.

### 2.2 Connector (proposed)
- A Molex Micro-Fit 3.0 2 × 4 right-angle header, 43045-0800, on both modules. Its 8-circuit housing cannot mate with the 4-pin bus.
- The jumper uses two 43025-0800 housings. The 4G card sits directly next to its host (S-2).
- D-29 leaves the connector part open.

### 2.3 Pin map (proposed; pin numbers to check against the Molex footprint at capture)
| Pin | Signal | Direction (seen from the host) | Notes |
|---|---|---|---|
| 1 | GND | — | |
| 2 | 4G_TXD | out | Host transmit → modem receive |
| 3 | 4G_RXD | in | Modem transmit → host receive |
| 4 | 4G_RTS | out | Host ready to receive |
| 5 | 4G_CTS | in | Modem ready to receive |
| 6 | 4G_PWRKEY | out | High = press the modem's power key |
| 7 | 4G_RESET | out | High = reset the modem |
| 8 | GND | — | |

### 2.4 Electrical
- **Levels:** 3.3 V CMOS on the link in both directions. The 4G card translates to the modem's 1.8 V I/O (EC200U). It drives PWRKEY and RESET_N at the modem through transistors, with pull-downs on its side, so a missing or unpowered host never holds the modem in reset.
- **UART:** 921.6 kbit/s **proposed**, with RTS / CTS hardware flow control, carrying AT + CMUX / PPP through Zephyr's modem subsystem. The EC200U's maximum rate is still to confirm (D-29).
- **ESD:** a 4-line TVS array (TPD4E05U06 class) on every signal at both ends (EMC-2).
- **Power:** none on the link. The 4G card powers itself from BUS_V (PWR-8, PWR-10).

---

## 3. Battery socket (PWR-2, PWR-4, D-34, R23 §4.2)

### 3.1 Connector
- A 2 × 4, 2.54 mm gold pair: socket on the host (Samtec SSW-104-01-G-D, or CJT A2541HWV-2x4P), header on the battery board.
- The battery board sits on 4 × M3 standoffs, two of them within about 15 mm of the connector, for 10 g. The standoffs ship with the battery board.

### 3.2 Pin map (proposed, from R23 B-1)
| Pin | Signal | Notes |
|---|---|---|
| 1, 2 | 5V_BAT | Host 5 V rail ↔ charger VBUS, both directions (§3.3) |
| 3, 4 | GND | |
| 5 | I2C_SDA | Host I²C bus, 3.3 V, pull-ups on the host |
| 6 | I2C_SCL | |
| 7 | BAT_INT_N | Open drain; wired-OR with the host's I²C interrupt line |
| 8 | BAT_DET_N | Tied to GND on the battery board; the host pulls it up, so low = board fitted |

### 3.3 Electrical
- **Charging:** the host's 5 V rail feeds the charger input. Firmware sets the charger's input current limit to ≤ 0.5 A over I²C (PWR-2, PWR-3).
- **Backup:** when the input fails, the battery board holds up the host's 5 V rail from the cell through the BQ25601's 5 V boost. The switchover and the current the board can source are still open (S-3). The host must tolerate its buck's output being held up while the buck's input is gone.
- **Feeding BUS_V in backup** (PWR-4) is open (S-4).
- **LoRa exception (owner, 2026-12-05: DPPM charger, LMR + RT9080; PRD LORA-4, D-48, D-51):** pin 1 = VCHG, 4.68 V from the LoRa's buck (or USB through a Schottky), present only on external power, into a TI BQ25185 power-path charger on the battery board (DPPM, 4 µA from the cell, cell cut-off 3.0 V); no booster. Pin 2 = VSYS: the charger's SYS output (4.5 V on external power, the cell voltage on battery) back into the LoRa's 3.3 V LDO. With no battery board the LoRa feeds VSYS from VCHG through a Schottky. I²C pins stay free (the BQ25185 has none). Whether the other modules move to the same scheme is for the owner to decide. Battery board for this pin map drafted 2026-12-05 (UC-HW-Battery-Board `battery/`): BQ25185 set to 500 mA input limit, 4.1 V full charge and 497 mA charge, 10 k NTC (charges at ≈ 0–60 °C), DW01A + FS8205A second protection; pin 8 tied to GND, pins 5–7 open. It is not keyed against the standard pin map (S-7).

### 3.4 I²C accessory port (owner, 2026-12-04)
- Every module with our own MCU (Fieldbus controller, Wi-Fi + BLE, LoRa) brings its I²C bus out on a small 4-pin connector: JST SH 1.0 mm, right angle (SM04B-SRSS-TB or equivalent), in the Qwiic / STEMMA QT pin order. First use: a small I²C display, sold as an accessory.
- It is the same bus as battery-socket pins 5 / 6 (§3.2), so the host reads the battery board's charger and drives the display on one bus. One pair of 4.7 kΩ pull-ups on the host, nowhere else.

| Pin | Signal | Notes |
|---|---|---|
| 1 | GND | |
| 2 | 3V3 | From the host 3V3 rail; display load ≤ 30 mA (proposed) |
| 3 | I2C_SDA | 3.3 V, 100 / 400 kHz |
| 4 | I2C_SCL | |

- **LoRa:** I²C uses RAK3172 pads 9 / 10 (PA12 / PA11, I2C2). BAT_INT_N and BAT_DET_N have no pins there, so firmware polls the charger.
- **4G modem card and GPS card** have no MCU of ours, so they get no port. Their battery board runs the charger on its hardware defaults (ILIM resistor).

---

## 4. Power stage (PWR-1, PWR-4, PWR-5, PWR-6, PWR-9, PWR-10, SAF-7)

### 4.1 Inputs
| Input | Range | Where |
|---|---|---|
| DC terminal | 5–32 V DC | 2-pole coded pluggable terminal (D-34) |
| BUS_V | 5–32 V | Stack-bus headers (§1) |
| USB-C VBUS | 5 V, no PD (PWR-9) | Service port. On the Fieldbus controller it comes from the MCU card over the card connector |
| Battery board | 5 V backup | Battery socket (§3) |
| Field 24 V | 24 V nominal | Separate terminal; feeds the high-side outputs only, never from the adapter (PWR-3) |

### 4.2 Topology (proposed)
```
DC IN ─ Q1 reverse P-FET ─ F1 PTC 1.85 A ─┬─ TVS1 ─┬─ D1 ─► BUS_V   (feeds the stack, PWR-4)
                                          │        └─ D4 ─► VIN_SYS (own supply, one diode drop)
BUS_V (both headers) ─ TVS2 ──────────────────────── D2 ─► VIN_SYS (draws from the stack)
USB VBUS ─────────────────────────────────────────── D3 ─► VIN_SYS (powers this module only)
VIN_SYS ─ F2 PTC ─ buck 5.0 V / 2 A ─ 5V0 ─ LDO 3.3 V / 1 A ─ 3V3
5V0 ─ P-FET switched by IF_OUT_EN (100 k pull-down: off while the MCU is in reset) ─ 5V_RLY (relay coils)
5V0 ↔ battery socket (§3)
FIELD 24 V ─ Q2 reverse P-FET ─ TVS3 ─ 24V_FIELD (high-side outputs)
```
- **Part changes against the Fieldbus draft BOM** (proposed, owner to confirm):
  - **D4**, a fourth Schottky. Without it the module's own DC input passes two diodes (D1 then D2), and at a 5 V input the 5 V rail drops to about 4 V.
  - **F2**, a second PTC. Without it a fault inside the module can pull BUS_V down for the whole stack (PWR-6).
  - Together about +INR 10–25 BOM (ESTIMATE).
- **LoRa (owner, 2026-12-05: no P-FET plus diodes; four-diode OR rejected; D-49, D-51):** DC IN → PTC → bidirectional TVS → one Schottky → BUS_V (stack bus and buck input). USB → one Schottky → VCHG (the charge node), not onto BUS_V, so a USB-powered LoRa does not feed the stack and a 5 V-adapter build can leave the buck and the DC IN parts unfitted. DC IN keeps the Schottky (an ideal-diode controller costs ≈ INR 40–45 more, R39). The Fieldbus controller keeps its reverse-polarity P-FET (owner, 2026-12-05).
- **USB VBUS** powers only its own module, not the stack. At 5 V a stack fed through two diodes would sit near 4 V (PWR-5: plain USB is for single modules).
- **Field 0 V** is the module GND, because the high-side outputs are not isolated. The digital inputs are opto-isolated, with their own common.
- **Power class:** F1 limits the input to about 1.85 A × 32 V ≈ 59 W, inside PS2 (SAF-7).

### 4.3 Rails
| Rail | Source | Rating | Loads |
|---|---|---|---|
| 5V0 | Buck (Fieldbus: TI LMR51420) | 2 A | Relays (6 × 80 mA), AI op-amps, battery-board charging (≤ 0.5 A), I²C port, LDO input; isolated RS-485 / CAN transceivers where their supply range allows |
| 3V3 | LDO from 5V0 (Fieldbus: TI TLV75733P, DYD package) | 1 A | MCU card, transceiver logic sides, LEDs |

- **LoRa (owner, 2026-12-05: 3.3 V parts only; D-50, D-51):** no 5V0 rail for loads. The LMR51420 makes VCHG = 4.68 V (sensed after its Schottky), the charge supply, only on external power. One LDO, Richtek RT9080-33 (2 µA, 600 mA, TSOT-23-5; Microchip MCP1700 backup on its own unfitted footprint), makes 3V3 from VSYS. 3V3 holds 3.3 V down to a cell of ≈ 3.4 V, then follows the cell; firmware sleeps at VDD < 3.2 V (read with VREFINT).
- **LDO dissipation** is (5.0 − 3.3) V × I(3V3). At 85 °C ambient and 92.5 °C/W, the junction stays below 125 °C only up to about 0.43 W, which is about 0.25 A. The 3V3 budget is therefore about 0.25 A. Feed the isolated transceivers from 5V0 wherever their supply range allows. If the budget is still exceeded, a second buck for 3V3 is needed (S-5).
- **5 V input (PWR-5):** the buck is in dropout, and 5V0 sits at about 4.2–4.4 V. Relays (must-operate about 75 %, 3.75 V) still pull in, with less margin. The default 500 mA from USB-C cannot drive 6 relays (R33). Firmware reads the input voltage (VIN_MON) and keeps relays off when it is too low; the threshold is still to set (S-6).
- **Surge (D-42c, open):** the SMBJ33A clamps at about 53 V, above the LMR51420's 38 V absolute maximum and the TPS274160B's 48 V. The options are a 60 V-class buck, an over-voltage cut-off ahead of the buck, or a lower clamp on the field supply. This is the owner's decision.

---

## 5. Enclosure family
Not written yet; it follows the D-37 fit study.

---

## 6. Open points

| ID | Point | Section |
|---|---|---|
| S-1 | Stack bus without termination: verify signal quality on 5 modules at 2 Mbit/s; add switchable termination only if needed | §1.3 |
| S-2 | 4G link jumper length; the 4G card has to sit next to its host | §2.2 |
| S-3 | Battery-board backup: switchover to the 5 V boost, source current, hold-up during the switch | §3.3 |
| S-4 | Battery board feeding BUS_V during a mains failure (PWR-4) | §3.3 |
| S-7 | Keying: the LoRa battery board (VCHG / VSYS) must not fit a 5V_BAT host, or all modules use one pin map (D-51) | §3.3 |
| S-5 | 3V3 budget (about 0.25 A) against LDO dissipation; second buck if exceeded | §4.3 |
| S-6 | Relay operation at a 5 V input or from USB: VIN_MON threshold | §4.3 |
| D-34 | Stack-bus header part (single or dual row) | §1.1 |
| D-42c | Input surge clamp against the buck and high-side switch ratings | §4.3 |
| — | Proposed additions D4 (Schottky) and F2 (PTC), about +INR 10–25 BOM | §4.2 |
