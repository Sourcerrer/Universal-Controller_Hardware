# R36 — LoRa module redesigned on a pre-certified radio module

Owner, 2026-11-27: "the lora to be redesigned with module" — read as: replace the chip-down STM32WLE5CCU6 (with its TCXO, RF switch and matching network) by a pre-certified STM32WL radio module (part rule 5: pre-certified radio modules). Builds on R04 §3.2 and the draft part-level BOM in R34.

## Update 2026-11-27 — wider search (R37 STM32WL modules, R38 other providers; stock checked 2026-11-27)

| Rank | Module | Chips | India WPC ETA | Free I/O / ADC | Stock (2026-11-27) | ≈ INR at 100 | Notes |
|---|---|---|---|---|---|---|---|
| 1 | **RAKwireless RAK3172-T-8-SM-NI** | STM32WLE5CC, TCXO | ETA-SD-20240707058 (model "RAK3172"; coverage of -T to confirm) | ≈ 21 / 5 | LCSC 359 (+67 IPEX); DigiKey India none (stocks only the plain RAK3172, 1,246) | ≈ 856 (LCSC 10+ break, no 100 break) | Stamp pads, upstream Zephyr board `rak3272s`, SWD |
| 2 | **Seeed Wio-E5 (317990687)** | STM32WLE5JC, TCXO, +22 dBm | ETA-SD-20240807689 | ≈ 16–18 / **1** | DigiKey India 937; Indian retail out | ≈ 676 | Zephyr boards upstream; 1 ADC means an external ADC for the 4 AI |
| 3 | Quectel KG200ZABMD | STM32WLE5 | not found | 37 / — | DigiKey India 168, 36 weeks | ≈ 1,101 (seen) | LGA, 20 dBm, TCXO not stated, no Zephyr board; strong Indian franchise distributors |
| 4 | RAK3172-F | STM32WLE5JC | — | ≈ 29 | none found, no SKU listed | — | — |
| 5 | ST STM32WL5MOC | STM32WL55 | not found | 37 | DigiKey India 0; first 1,800 due 2027-05-17 | ≈ 1,109 | LGA-92 |
| 6 | RAK3172-SiP | STM32WLE5 | — | — | Fab.to.Lab, LCSC 83 | ≈ 966 | LGA-73 |
| — | Ebyte E77-900M22S | STM32WLE5 | — | — | out / delisted | — | crystal, no certificates — not recommended |
| — | Non-WL (R38): RAK4630 (nRF52840 + SX1262) ≈ 2,442; Wio-WM1110 ≈ 1,703; Murata 1SJ ≈ 1,208 (71 weeks, NLM); Minew ME25LS01 ≈ 1,465; Heltec HT-N5262M | — | none | — | see R38 | 1,100–2,450 | all 2–3.5 × the STM32WL modules |

Murata has no STM32WL module; Quectel's only one is the KG200Z; Quectel KG100S is Silicon Labs (rejected).

**India distributor routes:**
- Quectel: ONYX and Millennium Semiconductors (Pune) — the only franchised Indian distributors confirmed.
- RAK: IBIS Venture (Mumbai / Thane), DigiKey India; Whitewater Solutions (Bengaluru) filed the RAK ETA.
- Seeed: Robocraze (authorised), Robu, ThinkRobotics, Hubtronics B2B RFQ; P.R.P Group (Delhi) filed the Seeed ETA.
- ST: Mouser India, DigiKey India.

No maker publicly offers blanket orders, consignment stock or last-time-buy terms — ask for them in the quotes.

**Corrected price:** the INR 650–720 above was for the plain RAK3172 (no TCXO, −20…85 °C); the -T is ≈ 856 (ESTIMATE).

**Firmware risk for every module:** Zephyr's native LoRaWAN stack supports only EU868; IN865 works through the LoRaMac-node backend, which Semtech is replacing.

## Why it helps

- Removes the hardest parts of the chip-down design found in R34: the obsolete ST reference RF switch (BGS12SN6), the 30-week TCXO, the RF matching layout and the RF test effort.
- The module's RF test reports support the product's own India WPC ETA (still needed for the whole product, R04 §3.2).

## What it does not fix

The **pin budget**: the node needs ≈ 42 signals (R34 §5.6). Every module exposes fewer pins than that, so an I²C I/O expander (TCA9535 / PCA9555 class) is needed with any choice. The module choice only sets how many signals go through it.

## Candidates

| | RAK3172-T (-TE) | RAK3172-F | ST STM32WL5MOC |
|---|---|---|---|
| Maker | RAKwireless | RAKwireless | STMicroelectronics (preferred vendor) |
| SoC | STM32WLE5CC (Cortex-M4) | STM32WLE5JC | STM32WL55 class, dual core (Cortex-M4 + M0+) |
| Package | 32 pads, stamp module | 40 pads, stamp module | SiP LGA-92, 10 × 10 × 1.6 mm (pitch not confirmed) |
| Free GPIO | ≈ 19–21 (PA2 / PA3 freed when we run our own firmware instead of AT) | ≈ 27–29 (+ PB11, PB13, PB14, PB1, PC4, PC5, PC6, PB15) | 37 (Mouser / CNX) |
| ADC pins | 5 (PA15, PA10, PB2, PB4, PB3) | more (to confirm) | to confirm |
| In the module | TCXO ±2.5 ppm (-TE ±0.5 ppm), RF switch, matching | TCXO, RF switch, matching | TCXO, 32 kHz crystal, RF switch, matching |
| TX power | RFO-HP up to +22 dBm (Zephyr board page); datasheet gives 87 mA at 20 dBm | as -T | up to +22 dBm (HP), +15 dBm (LP) |
| Temperature | −40…85 °C (-T) | −40…85 °C | to confirm |
| Certifications | CE, FCC, ISED, RCM, UKCA, KC, … + **India WPC ETA** (ETA-SD-20240707058, at 25 mW e.r.p., R04) | not confirmed | ETSI EN 300 220, FCC 15.247, ARIB (distributor pages); India not found |
| Zephyr | upstream board `rak3272s` (carries the RAK3172), LoRa radio, ADC, SPI, I²C, UART, AES, RNG — Maintained | same SoC (stm32wle5); our own board file | SoC upstream (STM32WL55, `nucleo_wl55jc`); no module board — our own board file |
| Antenna | IPEX (-I) or RF pad (-NI) | as -T | RF pad |
| Price at 100 | ≈ INR 650–720 (DigiKey India INR 658–698 at 300–900, R04; ESTIMATE) | not found | not published; ST eStore out of stock |
| Assembly | castellated stamp pads — easy for any Indian CM | as -T | LGA under the package — needs good stencil and X-ray inspection |

## Recommendation

**RAK3172-T** (or -TE for ±0.5 ppm), with one 16-bit I²C I/O expander for the slow signals (6 DI, 4 AI mode selects, 4 DO enables and diagnostics, LED), because:
- it is the only candidate with an India WPC registration, an upstream Zephyr board and a verified Indian price;
- stamp pads suit Indian CMs;
- it was already the R04 pilot recommendation.

Its 5 ADC pins are short of the 7 analog signals (4 AI, 2.5 V reference, DO current sense, supply voltage). Either share them through an analog multiplexer or drop the supply-voltage and reference channels (calibrate instead) — to settle at schematic.

The **RAK3172-F** is worth a price and certification check if more pins and ADC inputs avoid the multiplexer.

The **STM32WL5MOC** would be first choice on vendor and pin count, but it has no published price, no stock and an LGA package; revisit when ST stocks it.

## Effect on the BOM (ESTIMATE, INR at 100)

Module ≈ 650–720 replaces the STM32WLE5CCU6 + TCXO + RF switch + matching (line ≈ 300) and the RF passives. The I/O expander adds ≈ 30–60.

LoRa BOM ≈ 1,169 → ≈ 1,550–1,650. Price after profit ≈ 2,540 → ≈ 3,280–3,480, further from the INR 1,600 target.

## Sources

- R04 §3.2–3.4 (RAK3172, E77, Wio-E5; RAK3172 WPC ETA; Zephyr), R34 §5.6 (pin budget).
- RAK3172 datasheet (pin tables, temperature, certifications, ordering codes RAK3172-T-8-SM-I / -NI, RAK3172-TE-8-SM-I / -NI) — https://docs.rakwireless.com/product-categories/wisduo/rak3172-module/datasheet/
- Zephyr RAK3272S board (carries the RAK3172) — https://docs.zephyrproject.org/latest/boards/rakwireless/rak3272s/doc/index.html
- STM32WL5MOC: ST datasheet — https://www.st.com/resource/en/datasheet/stm32wl5moc.pdf (not reachable this session); CNX — https://www.cnx-software.com/2024/02/11/stmicro-stm32wl5moc-sip-module-is-pre-certified-for-lorawan-sigfox-networks/ ; Mouser — https://www.mouser.com/en/new/stmicroelectronics/stm-stm32wl5moc-dual-core-mcus/ ; EverythingRF — https://www.everythingrf.com/products/rf-modules/stmicroelectronics/528-656-stm32wl5moc ; ST eStore (out of stock, no price) — https://estore.st.com/en/stm32wl5moch6tr-cpn.html

## Correction 2026-11-27 — Wio-E5 firmware

The Wio-E5 is a plain STM32WLE5JC module with SWD (PA13 / PA14) exposed. It runs our own firmware, not only the factory AT firmware:
- Seeed documents STM32CubeIDE / STM32CubeWL LoRaWAN end-node builds for it (`Seeed-Studio/LoRaWan-E5-Node`; Seeed's note: the module supports only the high-power PA path).
- Zephyr has the `lora_e5_dev_board` and `lora_e5_mini` boards.
- **The owner has run a full STM32Cube + ThreadX demo on the Wio-E5 dev kit**, so the STM32CubeWL + ThreadX path is proven in-house (FW-1 allows ThreadX).
- Reflashing erases the AT firmware; the factory read protection must be cleared first.

Sources: Seeed wiki — https://wiki.seeedstudio.com/LoRa-E5_STM32WLE5JC_Module/ ; Seeed GitHub — https://github.com/Seeed-Studio/LoRaWan-E5-Node/blob/qian/readme.md ; Zephyr boards — https://docs.zephyrproject.org/latest/boards/seeed/lora_e5_dev_board/doc/lora_e5_dev_board.html , https://docs.zephyrproject.org/latest/boards/seeed/lora_e5_mini/doc/index.html

