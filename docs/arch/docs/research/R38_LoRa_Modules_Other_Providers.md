# R38 — LoRa modules from other providers (non-STM32WL), stock and India distribution

Date: 2026-11-27. Scope: pre-certified LoRa modules from makers other than the STM32WL modules covered by the parallel study R37 (RAK3172, Seeed Wio-E5, Ebyte E77, ST STM32WL5MOC; also Quectel KG200Z and Embit EMB-LRWL55, which are STM32WL too — names only here). Owner addition 2026-11-27: Murata and Quectel full LoRa ranges in depth (§2.3, §2.4). USD at INR 93.9. Prices are at 100 units in INR, ESTIMATE unless a 100-unit distributor quote is cited.

## 1. Summary

Ranked shortlist (single module, MCU from an allowed vendor):

1. **RAKwireless RAK4630-8-SM-I** (Nordic nRF52840 + SX1262 + TCXO): the most mature choice. Its 44-pad stamp is easy for any Indian CM, and Zephyr has it upstream (`rak4631` board and `rak4630.dtsi`). Certified CE, FCC, ISED, KC and RCM, with **no WPC**. **Only 3 ADC pins.** DigiKey India has **94 in stock** (lead time 12 weeks) at **INR 2,442 at 100**.
2. **Seeed Wio-WM1110** (nRF52840 + LR1110, which adds GNSS and Wi-Fi scanning): ≈ 40 GPIO and 8 ADC, certified CE, FCC and TELEC. It is the cheapest option at **≈ INR 1,100–1,700 at 100**. Flags: it is an **LGA-80**, and **Zephyr has no upstream LR1110 driver**. Fab.to.Lab has it **in stock**.
3. **Murata Type 1SJ LBAA0QB1SJ-295** (ST STM32L072 + SX1262 + TCXO): the only ST-MCU option outside the STM32WL study, at INR 1,208 at 100. It has weak points: an old Cortex-M0+ with 20 kB RAM, a **fine-pitch LGA** and gated documentation. Supply is poor: **DigiKey India has 0, with a 71-week lead time**, and Farnell Japan says "no longer manufactured".
4. **Minew ME25LS01-4Y10TD** (nRF52840 + LR1110): 44 GPIO, +22 dBm. DigiKey India Marketplace has **1,996 in stock** at ≈ INR 1,465. Per-model certificates and temperature range are **not confirmed**.
5. **Heltec HT-N5262M-HF** (nRF52840 + SX1262): 54 stamp pads at 1.27 mm, ≈ 44 GPIO and 8 ADC, −40…85 °C, ≈ INR 1,400 before import costs. The datasheet states **no certifications** and **no TCXO**, the antenna is IPEX only, and there is no India channel.

Watch list: Minew ME25LS03 (nRF54L15 + SX1262 + TCXO; certificates unknown; the DigiKey listing says it is no longer available there). Two-chip fallback (flag: extra processor): an LR1121 radio module (Murata Type 2GT or Seeed Wio-LR1121) driven by an ST or Nordic MCU. Zephyr has a native LR1121 driver.

Rejected (one line each):
- Microchip WLR089U0 and Embit EMB-LR1276S: Microchip SAMR34 MCU (rule 1).
- Ezurio RM126x and Quectel KG100S: Silicon Labs EFR32 MCU (rule 1).
- RAK3112, RAK11200, Heltec HT-CT62 / WiFi LoRa boards: ESP32 (rule 1).
- RAK11720: Ambiq MCU. RAK11300/11310: RP2040. Heltec CubeCell and Ebyte E78: ASR SoC. All fail rule 1.
- MultiTech xDot-AD and Miromico FMLR-6x-MA62x: ADI/Maxim MCU (rule 1).
- RAK4270: end of life (RAK says use RAK3172).
- Murata Type ABZ and Type 1WL: Murata lists both as "To Be Discontinued".
- Insight SiP ISP4520-EU: uses an SX1261 (≤ +15 dBm) in the EU version, an nRF52832, and an LGA package.
- Miromico FMLR-61-RSS3: Renesas Synergy S3A6 + SX1261 (≤ +15 dBm), and Synergy is not upstream in Zephyr.
- Acsip S76S, IMST iM881A/iM891A, Miromico FMLR-72, original xDot: SX127x generation (≤ +20 dBm), older parts with no India channel.
- Fanstel M262x840 combos: M.2 B-key cards, FCC/IC/RCM only.
- Mokosmart MKL62BA (nRF52832 + SX1262) and Lierda STM32L0 + SX126x modules: certification "under approval" or not shown, with no India channel. Moko MKL110BC is not verified.
- u-blox: no LoRa module.
- Semtech LR2021: no pre-certified module yet.

## 2. Comparison against requirements 1–9

### 2.1 Shortlist

| Req | RAK4630 (-8-SM-I / -NI) | Seeed Wio-WM1110 (114992865) | Murata 1SJ (LBAA0QB1SJ-295) | Minew ME25LS01-4Y10TD | Heltec HT-N5262M-HF |
|---|---|---|---|---|---|
| 1 MCU / chips | Nordic nRF52840 + SX1262, one module | nRF52840 + LR1110, one module | **ST STM32L072** (Cortex-M0+, 192 kB flash / 20 kB RAM) + SX1262 | nRF52840 + LR1110 | nRF52840 + SX1262 |
| 2 Zephyr | **Upstream** `rak4631` board ("Maintained", SX1262 listed); module `dts/vendor/rakwireless/rak4630.dtsi` upstream | Upstream `wio_wm1110_dev_kit` (nRF side, "not actively maintained"); **LR1110 driver not upstream** (Semtech `usp_zephyr` / IRNAS SWDR001 out of tree) | SoC upstream (`b_l072z_lrwan1` uses STM32L072); SX126x driver upstream; own board file needed; 20 kB RAM is tight | nRF52840 upstream; LR1110 as left | nRF52840 + SX1262 upstream (similar board `heltec_t114_v2`); own board file |
| 3 Certificates | CE, FCC, ISED, KC, RCM (RAK compliance page). **No WPC**, no LoRa Alliance listing | FCC, CE, TELEC, EU DoC, UK DoC. **No WPC** found | FCC, IC, CE, MIC, KC, NCC, ANATEL (Murata). **No WPC** found | Not stated per model (only a company-wide claim: CE/FCC/WPC "such as") | Datasheet: none. An FCC ID exists for the related HT-N5262 (2A2GJ-HT-N5262) |
| 4 IN865 + EU868 | Yes: one 8xx-MHz SKU covers RU864 / IN865 / EU868 | 863–928 MHz (IN865 not named; it is in range) | 860–930 MHz (IN865 not named; Murata says "designed for deployment in India") | 868 / 915 (IN865 not named) | Yes: HF variant lists IN865 and EU868 |
| 5 TX / TCXO / temp | +22 dBm / TCXO / −40…85 °C | "20 dBm max" (current table quotes 22 dBm) / TCXO not stated / −40…85 °C | +21.5 dBm / TCXO / −40…85 °C | 22 dBm / not stated / not stated | 21 ± 1 dBm / **not stated** / −40…85 °C |
| 6 Pins | 44 pads, **25 nRF GPIO**, 2 UART, 2 I²C, SPI via any-pin mapping, **only 3 ADC** → ADC mux or I²C ADC needed | LGA-80, ≈ 40 nRF GPIO, all 8 nRF analog pins, USB, NFC | Not published (gated datasheet); I²C, UART, USB, SPI, ADC | 44 GPIO | 54 pads, ≈ 44 GPIO, 8 ADC, 3 SPI / 2 I²C / 2 UART |
| 7 Sleep / package | 4.2 µA / stamp, 15 × 23 × 3 mm; RF pad (-NI) or IPEX (-I) | 6–7.6 µA / **LGA-80**, 20 × 20 × 2.3 mm | 1.3 µA / **fine-pitch LGA** (≈ 0.4 mm pads, 0.3 mm gaps), 10 × 8 × 1.6 mm | not stated / package not stated, 25.5 × 20 × 2.6 mm | 9 µA / **stamp 1.27 mm**, 30 × 20 × 3.2 mm; **IPEX only** |
| 8 Longevity / second source | Active; RAK publishes EOL notices (RAK4270 precedent). No pin-compatible second source | Seeed industrial line, no lifecycle statement. No second source | Murata says "In Production", but DigiKey quotes 71 weeks and Farnell Japan says "No Longer Manufactured". No second source | New part, no lifecycle statement | No lifecycle statement |
| 9 Price at 100 (INR) | **2,442** (DigiKey India, bag); ≈ 2,400 (Fab.to.Lab, 66+) | ≈ 930 Seeed direct (USD 9.90, before freight, duty and GST) to **1,703** (Fab.to.Lab, 95+) — ESTIMATE 1,100–1,700 | **1,208** (DigiKey India, cut tape) | ≈ 1,465 (DigiKey Marketplace 50-unit break) — ESTIMATE | ≈ 1,400 (USD 14.90 Heltec shop, before freight and duty) — ESTIMATE |

Reference: RAK3172 ≈ INR 650–720 (R36). Every module in this study costs **2–3.5×** that, which moves the LoRa module further from its INR 1,600 selling-price target.

### 2.2 Others with an allowed MCU (not shortlisted)

| Module | Chips | Why not shortlisted |
|---|---|---|
| Minew ME25LS03-1Y62TD-5 | nRF54L15 + SX1262 or LLCC68, "integrated TXCO", 25 GPIO, +22 dBm, 25 × 15 × 3.2 mm | Certificates and temperature not stated; DigiKey Marketplace page: "no longer available at DigiKey". Newest silicon — watch |
| Elecrow nRFLR1262 (CIL13462X) | nRF52840 + SX1262 + 32 MHz TCXO, +20 dBm, −40…85 °C, LGA-80 20 × 20 mm, FCC/CE claimed | Small maker, LGA, +20 dBm, no India channel |
| Mokosmart MKL62BA / MKL110BC | nRF52832 + SX1262 (34 pins, 21 dBm) / nRF52840 + LR1110 | MKL62BA datasheet says FCC/CE/LoRa Alliance "under approval"; maker site refuses fetches (HTTP 403), so not verified |
| Lierda L-LRNWB25-84DN4 / TB25 / LSD4WN | STM32L0 or L051 + SX126x / SX1276 | China market; FCC ID only; no EU, India or distributor evidence |
| Acsip S76S | STM32L073RZ + SX1276 + PA (+20 dBm) | SX127x generation; upstream Zephyr board `ronoth_lodev` exists; no new Acsip SX126x part found |
| IMST iM881A / iM891A, Miromico FMLR-72 / -80 | STM32L0 / L4 + SX1272 | SX127x generation, EU-only channel |
| Insight SiP ISP4520-EU | nRF52832 + **SX1261** | Fails +22 dBm (EU version); LGA |
| Miromico FMLR-61-x-RSS3 | Renesas Synergy S3A6 + SX1261 | Fails +22 dBm; Synergy not upstream in Zephyr |
| Fanstel M262840F / M262X840F | BT840F (nRF52840) + LR62E (SX1262) on an M.2 card | Not a solder-down module; FCC/IC/RCM only |
| **Two chips** (flag): Fanstel LR62E, Ebyte E22-900M22S, Murata 2GT (LR1121), Murata 2DT (LR1110), Seeed Wio-LR1121 / Wio-LR2021 | Radio-only module + separate ST/Nordic MCU | Adds a second processor package and RF-layout work; only worth it with LR1121 (native Zephyr driver) |

### 2.3 Murata full LoRa range (owner addition)

From Murata's LPWA lineup page and product pages, 2026-11-27.

| Type | Part no. | Chips | Status | Verdict |
|---|---|---|---|---|
| ABZ (-078 / -091 / -108) | CMWX1ZZABZ | SX1276 + STM32L0 (L082), metal case 12.5 × 11.6 mm, +18.5 dBm table (PA boost +20), TCXO, 18 GPIO | **To Be Discontinued** | Reject (lifecycle). Upstream Zephyr board `b_l072z_lrwan1` carries it |
| **1SJ** (-295 open MCU; -977 AT modem worldwide; -686 US/EU/AS; -296 US AT) | LBAA0QB1SJ | SX1262 + STM32L072, TCXO, RF switch | In Production (Murata) / 71-week lead time (DigiKey India) / "No Longer Manufactured" (Farnell Japan) | Shortlist #3, with supply risk |
| 1WL (-633 / -857) | LBEU5ZZ1WL | LR1110 + STM32WB55VGY6 + Airoha MT3333 GNSS, 17 × 17.5 mm, −30…85 °C, FCC/IC reference certified | **To Be Discontinued** | Reject (lifecycle, −30 °C) |
| 2DT (-158) | LBAA0XV2DT | LR1110 radio only | Listed | Two chips |
| 2GT (-001; -002 MODEM-E, datasheet 2025-10-10) | LBAA0XV2GT | LR1121 radio only (sub-GHz + 2.4 GHz + S-band) | In production | Two chips. Best two-chip radio, because Zephyr has a native LR1121 driver |
| 1SC / 2GD | — | Altair LTE-M / NB-IoT | — | Not LoRa |

Murata has no STM32WL module. India WPC: none found for any Murata LoRa type. Murata 1SJ documents are gated (watermarked per recipient; registration needs an EVK code, per the TTN forum).

### 2.4 Quectel full LoRa range (owner addition)

| Model | Chips | Package | Verdict |
|---|---|---|---|
| KG200Z (+ KG200Z TE-B kit) | STM32WLE5JC | LGA 12 × 12 × 1.8 mm, −40…85 °C | STM32WL → R37 (name only) |
| KG100S (+ KG100SABEV, `kg100s_rb4332a` Zephyr board) | **Silicon Labs EFR32BG21** + SX1262 (Amazon Sidewalk, BLE) | 49-pin LGA, −40…85 °C | **Reject**: Silicon Labs MCU (rule 1) |
| QLM290P (2026) | GNSS/RTK smart antenna with LoRa | finished antenna | Not a module |

No other Quectel LoRa module was found (search of Quectel news and product pages to 2026-11; quectel.com LoRa category URL returned 404). No India WPC found for the KG100S. There is no ASR-based Quectel LoRa module, so the "KG100S = ASR" assumption is wrong: it is Silicon Labs.

## 3. Stock and availability (2026-11-27)

"Snippet" means the figure came from a search-engine result, undated, not a live page. Prices are the distributor's own figures.

| Part number | Distributor | Stock | Lead time | Price at 100 INR (ESTIMATE where marked) | URL |
|---|---|---|---|---|---|
| RAK4630-8-SM-I | DigiKey India | **94** (live page) | 12 weeks (mfr) | **2,442.01** (bag) | https://www.digikey.in/en/products/detail/rakwireless-technology-limited/RAK4630-8-SM-I/17137988 |
| RAK4630-9-SM-I (915 MHz, not for India) | DigiKey India | not shown | — | (2,892.83 at 1, snippet) | https://www.digikey.in/en/products/detail/rakwireless-technology-limited/RAK4630-9-SM-I/17138014 |
| RAK4630-8-SM-NI | LCSC C41433974 | page shows no stock to the fetcher | — | not shown | https://www.lcsc.com/product-detail/C41433974.html |
| RAK4630-8-SM-I | LCSC C32315253 | not checked live | — | — | https://www.lcsc.com/product-detail/C32315253.html |
| RAK4630 IN865/EU868, IPEX or RF-pad | Fab.to.Lab | **In stock** (no quantity) | ex-stock | ≈ 2,400 (66+ break; GST not stated) | https://www.fabtolab.com/rak4630-lorawan-module-64mhz-cpu-clock-bluetooth-low-energy-5-protocol-stack |
| RAK4630 (PRO3905) | Probots | **Out of stock** | — | (2,372 + GST at 1) | https://probots.co.in/rak4630-wisblock-lpwan-module.html |
| RAK4630 IPEX RUI3 800 MHz (EC-29803) | ElectronicsComp | **Out of stock** | — | (1,988 + GST at 1) | https://www.electronicscomp.com/rakwireless-wisduo-lpwan-module-rak4630-with-ipex-rui3-without-antenna-800-mhz-for-eu868-ru864-in865 |
| RAK4630 | RAK store | page returned HTTP 429 (not read) | — | ≈ USD 15 list (hackster, older) | https://store.rakwireless.com/products/rak4630-wisduo-lpwan-module |
| Wio-WM1110 114992865 | Seeed store | not stated | — | ≈ 930 + freight, duty, GST (USD 9.90; bulk or tray of 98) | https://www.seeedstudio.com/Wio-WM1110-Module-LR1110-and-nRF52840-p-5676.html |
| Wio-WM1110 | Fab.to.Lab | **In stock** (no quantity) | ex-stock | **1,703.15** (95+ break) | https://fabtolab.com/seeed-wio-wm1110-wireless-module-semtech-lr1110-nordic-nrf52840 |
| Wio-WM1110 | ElectronicsComp | **Out of stock** | — | (1,407 + GST at 1) | https://www.electronicscomp.com/seeed-studio/seeed-studio-wio-wm1110-wireless-module-semtech-lr1110-and-nordic-nrf52840 |
| Wio-WM1110 (SKU 1670445) | Robu.in | "Low stock" (snippet) | — | (1,699 incl. GST at 1, snippet) | https://oldwp.robu.in/product/seeed-studio-wio-wm1110-wireless-module-semtech-lr1110-and-nordic-nrf52840/ |
| Wio-WM1110 | DigiKey India / Mouser India | module not found | — | — | — |
| LBAA0QB1SJ-295 | DigiKey India | **0**; "1,000 estimated 28-Feb-2028" | **71 weeks** (mfr) | **1,207.61** (cut tape) | https://www.digikey.in/en/products/detail/murata-electronics/LBAA0QB1SJ-295/18627646 |
| LBAA0QB1SJ-295 | Mouser India | 398; 2,000 on order "11-08-2026" (snippet; live page timed out) | — | (1,489.95 at 1, snippet) | https://www.mouser.in/en/c/embedded-solutions/wireless-rf-modules/?series=1SJ |
| LBAA0QB1SJ-295 | element14 India | page timed out | — | — | https://in.element14.com/murata/lbaa0qb1sj-295/rf-transceiver-930mhz-135dbm-smt/dp/4176489 |
| LBAA0QB1SJ-295 | Farnell Japan | "No longer stocked / No Longer Manufactured" (snippet) | — | — | https://jp.farnell.com/en-JP/murata/lbaa0qb1sj-295/rf-transceiver-930mhz-135dbm-smt/dp/4176489 |
| LBAA0QB1SJ-295 | Future Electronics | listed (page HTTP 403) | — | — | https://www.futureelectronics.com/p/semiconductors--wireless-rf--rf-modules-solutions--lora/lbaa0qb1sj-295-murata-6218943 |
| LBAA0QB1SJ-295 | DigiKey Germany / UK / Canada | 3,762 (DE) / lead time 33 weeks (UK) / 26 weeks (CA) (snippets) | — | — | DigiKey regional pages |
| ME25LS01-4Y10TD | DigiKey India (Marketplace, ships from Minew) | **1,996** (live page) | ≈ 9 days to ship | ≈ 1,465 (50-unit break 1,464.69; no 100 break) ESTIMATE | https://www.digikey.in/en/products/detail/minewsemi/ME25LS01-4Y10TD/25935932 |
| ME25LS03-1Y62TD-5 | DigiKey India (Marketplace) | "no longer available at DigiKey" | — | — | https://www.digikey.in/en/products/detail/minewsemi/ME25LS03-1Y62TD-5/28723386 |
| HT-N5262M-HF | Heltec shop | not checked live | — | ≈ 1,400 + freight and duty (USD 14.90, snippet) ESTIMATE | https://heltec.org/?p=95932 |
| All shortlisted | Arrow, Avnet | no listing found for RAK4630, WM1110, ME25LS01 or HT-N5262M; Avnet APAC lists the 1SJ-295 EVK | — | — | — |

Not confirmed: LCSC stock (JavaScript page), Mouser India and element14 India (timeouts), the RAK store (rate-limited), Evelta, ThinkRobotics, Hubtronics and Sharvi (no listings of these parts found), Arrow, Avnet and Future quantities.

## 4. Distributor network in India

**RAKwireless (RAK4630)**
- Channels: DigiKey India stocks it (94 units, INR pricing). LCSC lists it. Indian resellers are Fab.to.Lab (in stock), Probots, ElectronicsComp and The Engineer Store (Bengaluru, says it buys from authorised distributors).
- Local partner: the RAK Partners Network lists **IBIS Venture** (near Mumbai) as a local point of contact for demos and consultation. It is not stated to be a distributor.
- No official RAK India distributor list was found.
- Direct route: RAK store bulk orders. RAK runs an Authorised Distributor (RAD) programme, but which Indian firms are in it was not found.
- Lifecycle: RAK publishes end-of-life lists and redirects customers to a replacement (RAK4270 → RAK3172).
- Negotiation: ask RAK for a volume price, an India stocking partner, and confirmation that an ETA-SD for the RAK4630 is possible. RAK already holds an ETA for the RAK3172 and RAK11720.

**Seeed Studio (Wio-WM1110)**
- Indian resellers that call themselves authorised: Robu.in ("authorised distributor"), Robocraze ("authorised reseller") and ThinkRobotics ("official distributor"). Seeed itself does not confirm any of these. Fab.to.Lab has stock.
- Mouser India is an ECIA-authorised Seeed distributor. element14 had a global agreement with Seeed (2020-era report).
- Direct route: Seeed store, with trays of 98 for SMT assembly. Seeed's Fusion / Agile Manufacturing offers volume and custom orders (general Seeed practice, not checked for this part).
- Import: the Seeed LoRa-E5 ETA was filed by an Indian representative, P.R.P Group (Delhi), so Seeed does use Indian applicants for WPC.

**Murata (Type 1SJ, 2GT)**
- India office: Murata Electronics (India) Pvt Ltd. Mouser India (Bangalore office) is ECIA-authorised for Murata, and DigiKey India lists the 1SJ.
- Murata also sells through "regional and local distributors", but no India franchise list was found. The Murata distributor contact page returned 404.
- Inventory: Future, Arrow and Avnet carry Murata worldwide. Ask Murata India for design registration, an allocation commitment and a last-time-buy policy. Murata publishes "To Be Discontinued" status on each product page (ABZ and 1WL already carry it).

**Minew (ME25LS01 / ME25LS03)**
- Sold through DigiKey Marketplace, shipped from Minew (Shenzhen) in about 9 days. Direct sales from Minew.
- No India distributor found. Minew's catalogue claims WPC capability, but no per-model ETA was found.

**Heltec (HT-N5262M)**
- Heltec direct shop only. Indian retailers (Robu, Electropi via importer Constflick Technologies, Bengaluru; Robocraze; ThinkRobotics) carry Heltec ESP32 boards, not this module.

**Quectel (KG200Z for R37; KG100S rejected)**
- Quectel serves India through "local and global distributors" (not named) and has a Regional Sales Director for India (Electronica India 2026 release). Syrma SGS has built Quectel modules in India since 2023-12. Mouser India carries Quectel.
- The existing Quectel relationship for the EC200U on the 4G modem card can be used for KG200Z negotiation.

**Inventory programmes** (general distributor practice, not confirmed for these parts):
- DigiKey and Mouser accept scheduled or blanket orders with staged releases.
- Arrow, Avnet and Future offer buffer stock, consignment and NCNR scheduled orders against a forecast, normally with design registration.
- Makers give a last-time-buy notice on end of life: RAK through its EOL page, Murata through the "To Be Discontinued" status.
- None of the makers above publishes a lead-time commitment.

## 5. Risks

1. **Cost.** Every module here costs INR 1,100–2,450 at 100, against about INR 650–720 for the RAK3172 (R36). The LoRa module's price after profit moves well past INR 1,600.
2. **No India WPC** for any shortlisted module.
   - The Saral Sanchar ETA list needs a CAPTCHA, so it was not searchable. Web search found no ETA-SD for the RAK4630, Murata 1SJ, Wio-WM1110, ME25LS01 or HT-N5262M.
   - An own ETA-SD costs INR 10,000 per model and has no expiry. Per the DoT FAQ, a module that already holds an ETA and is fitted unmodified into an Indian-made product needs no separate product ETA; with these modules we lose that exemption.
3. **Pins.**
   - RAK4630: 3 ADC pins against 5 or more needed, so it needs an analog mux or an I²C ADC on top of the I/O expander.
   - Murata 1SJ: pin map not public.
4. **Package.** WM1110 and Elecrow are LGA-80, the 1SJ is a fine-pitch LGA, and the ME25LS01 package is unknown. All need stencil and X-ray capability at the Indian CM. Only the RAK4630 and HT-N5262M are stamp modules.
5. **Firmware.**
   - LR1110 (WM1110, ME25LS01) has no upstream Zephyr driver. Porting Semtech's driver is allowed under FW-1 (missing drivers may be written by us), but it is extra work, and the GNSS / Wi-Fi scan needs a cloud solver.
   - STM32L072 (1SJ): 20 kB RAM is tight for Zephyr plus LoRaWAN.
   - Zephyr's native LoRaWAN stack supports EU868 only today. IN865 needs the LoRaMac-node backend, which Semtech has deprecated, or the in-progress LoRa Basics Modem port. This applies to every module.
6. **Supply.** The Murata 1SJ has 0 stock and 71 weeks in India, and one distributor marks it no longer manufactured. Indian resellers show "in stock" without quantities, and other listings are out of stock. Search-snippet stock figures are undated.
7. **Second source.** No module here has a pin-compatible second source. nRF52840 + SX1262 modules (RAK4630, HT-N5262M, Elecrow) share chips and firmware but not footprints; a dual-footprint PCB would be needed.
8. **Certificate scope.** Heltec, Minew and Elecrow state no per-model CE RED / EN 300 220 certificates (only "FCC, CE" claims or none). The test reports must be obtained before relying on them.

## 6. Sources

- RAK4630 datasheet — https://docs.rakwireless.com/product-categories/wisduo/rak4630-module/datasheet/
- RAK4630/4631 compliance — https://docs.rakwireless.com/certification/product-compliance-certification/wisduo/rak4630-rak4631
- RAK4270 EOL — https://store.rakwireless.com/products/rak4270-lpwan-module ; RAK EOL list — https://docs.rakwireless.com/end-of-life/wisduo-breakout
- RAK3112 (ESP32-S3) — https://www.cnx-software.com/2025/09/15/rak3112-wisduo-lora-wifi-ble-module-targets-edge-ai-and-meshtastic-ui/ ; RAK11720 (Ambiq) — https://www.hackster.io/news/rakwireless-launches-the-rak11720-all-in-one-bluetooth-low-energy-and-lora-microcontroller-module-69d1423888a2
- RAK WPC examples — https://downloads.rakwireless.com/LoRa/RAK11720/Certification/RAK11720_WPC_Certification.pdf
- RAK partner IBIS Venture — https://www.rakwireless.com/en-us/company/about/partnership-portal/ibisventure
- Zephyr rak4631 — https://docs.zephyrproject.org/latest/boards/rakwireless/rak4631/doc/index.html ; Zephyr Wio-WM1110 Dev Kit — https://docs.zephyrproject.org/latest/boards/seeed/wio_wm1110_dev_kit/doc/index.html ; Zephyr LR1121 binding — https://docs.zephyrproject.org/latest/build/dts/api/bindings/lora/semtech%2Clr1121.html ; Zephyr LoRaWAN — https://docs.zephyrproject.org/latest/services/connectivity/lora_lorawan/index.html ; Semtech usp_zephyr — https://github.com/Lora-net/usp_zephyr ; Zephyr Heltec T114 v2 — https://docs.zephyrproject.org/latest/boards/heltec/heltec_t114_v2/doc/index.html ; Zephyr RM1262 DVK — https://docs.zephyrproject.org/latest/boards/ezurio/rm126x_dvk/doc/rm126x_dvk_rm1262.html ; Zephyr AcSIP S76S — https://docs.zephyrproject.org/latest/boards/ronoth/lodev/doc/s76s.html
- Seeed Wio-WM1110 product page — https://www.seeedstudio.com/Wio-WM1110-Module-LR1110-and-nRF52840-p-5676.html ; sheet — https://files.seeedstudio.com/Bazaar/product_pdf/114992865.pdf ; datasheet V1.1 — https://cdn.shopify.com/s/files/1/0447/5633/6807/files/Wio-WM1110_Module_Datasheet_V1.1.pdf
- Seeed LoRa-E5 WPC (ETA-SD-20240807689) — https://files.seeedstudio.com/Seeed_Certificate/documents_certificate/317990687-WPC.pdf
- Murata LPWA lineup — https://www.murata.com/en-global/products/connectivitymodule/lpwa/overview/lineup ; Type 1SJ-295 — https://www.murata.com/en-global/products/connectivitymodule/lpwa/overview/lineup/type-1sj-295 ; Type ABZ-078 — https://www.murata.com/en-global/products/connectivitymodule/lpwa/overview/lineup/type-abz-078 ; Type 1WL-857 — https://www.murata.com/en-us/products/connectivitymodule/lpwa/overview/lineup/type-1wl-857 ; Type 2GT-002 — https://www.murata.com/en-global/products/connectivitymodule/lpwa/overview/lineup/type-2gt-002 ; TTN forum on 1SJ — https://thethingsnetwork.org/forum/t/murata-type-1sj-modules/44686 ; Murata India at Electronica India 2023 — https://www.murata.com/en-in/events/2023/electronica-india/murata
- Quectel KG200Z — https://www.quectel.com/product/lora-kg200z/ ; KG100S — https://www.quectel.com/product/kg100s-amazon-sidewalk-module/ ; Zephyr KG100S radio board — https://docs.zephyrproject.org/latest/boards/silabs/radio_boards/kg100s_rb4332a/doc/index.html ; Quectel–Syrma SGS — https://www.quectel.com/news-and-pr/quectel-syrma-sgs-technology-advance-make-in-india-initiative/ ; Quectel Electronica India 2026 — https://www.quectel.com/news-and-pr/iot-antennas-india-electronica-2026/
- Minew ME25LS03 datasheet — https://mm.digikey.com/Volume0/opasdata/d220001/medias/docus/8701/ME25LS03-1Y62TD-5.pdf ; ME25LS01 — https://mm.digikey.com/Volume0/opasdata/d220001/medias/docus/6620/ME25LS01-4Y10TD.pdf
- Heltec HT-N5262M datasheet — https://resource.heltec.cn/download/HT-N5262M/Datasheet/HT-N5262M_V1.0.pdf ; FCC 2A2GJ-HT-N5262 — https://fcc.report/FCC-ID/2A2GJ-HT-N5262/7729435.pdf
- Fanstel LR62E / M262X840XE — https://fanstel.squarespace.com/s/LR62E_LR62XE_M262X840XE_Product-Specifications-4b79.pdf
- Elecrow nRFLR1262 — https://elecrow.com/wiki/Elecrow_NRFLR1262_Wireless_Transceiver_Module.html
- Insight SiP ISP4520 — https://www.mouser.in/new/insight-sip/insight-sip-isp4520-lora-ble-module/
- Ezurio RM126x — https://www.ezurio.com/wireless-modules/lorawan-modules-solutions/rm126x-ultra-low-power-lorawan-a-b-c-module
- MultiTech xDot-AD (MAX32670) — https://os.mbed.com/platforms/MTS-xDot-MAX32670 ; MultiTech IN865 — https://multitech.com/?p=17028
- Embit EMB-LR1276S (SAMR34) — https://www.acalbfi.com/technologies/communications/wireless-connectivity/lora-modules/emb-lr1276s-lorawan-868mhz-lga-module/
- Mokosmart MKL62BA — https://www.mokosmart.com/lora-rf-module-mkl62/ (HTTP 403 to fetch; specs from search snippets)
- Lierda LSD4WN-2L817M90 — https://lora-alliance.org/marketplace/lierda-sciencetechnology-group-co-ltd/lsd4wn-2l817m90/
- IMST iM881A-XL — https://shop.imst.de/media/pdf/6c/a8/c3/iM881A-XL_Datasheet_1v0.pdf ; Miromico FMLR-61-RSS3 (Renesas Synergy) — https://www.eenewseurope.com/en/enhanced-lora-module-is-based-around-renesas-synergy-platform
- Semtech LR2021 / Seeed Wio-LR2021 — https://www.cnx-software.com/2026/02/16/lr2021-lora-plus-board-combines-semtech-lr2021-and-nordic-nrf54l15-for-high-speed-flrc-and-lora-connectivity/
- WPC: Saral Sanchar ETA-SD list (CAPTCHA) — https://saralsanchar.gov.in/wpc_eta_report.php ; DoT ETA FAQ — https://flash.bsnl.co.in/circular/licenses_issued/ETA_FAQ.pdf
- Distributor pages: as listed in §3; Seeed resellers — https://robocraze.com/pages/robocraze-is-now-an-authorized-reseller-of-seeedstudio-products-in-india , https://robu.in/brand/seeed-studio , https://thinkrobotics.com/collections/seeed-studios
