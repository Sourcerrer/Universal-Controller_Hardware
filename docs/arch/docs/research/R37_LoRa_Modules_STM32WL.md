# R37 - STM32WL-based LoRa modules: comparison, stock and India distributor network

Status: DONE, first pass (research date 2026-11-27). Builds on R36 (LoRa module redesigned on a pre-certified module) and R04 sections 3.2-3.4. Owner addition (2026-11-27): "also check murata and quectel lora modules". Murata and Quectel are covered here where the module is built on the STM32WL.
Currency: USD converted at INR 93.9 per USD. All INR figures in my own statements are at 100 units. They are ESTIMATE (excluding GST, customs duty and freight) unless the source showed an INR price at 100. A source's own quantity break is kept in the source line.

## 1. Summary

Ranked shortlist (stock checked 2026-11-27):

1. **RAKwireless RAK3172-T-8-SM-NI**: still the best overall fit. It is the only shortlisted module that has an India WPC ETA (model "RAK3172"), CE / FCC / LoRa Alliance certificates, a +-2.5 ppm TCXO, -40...85 C, stamp pads and an upstream Zephyr board (`rak3272s`). Stock: LCSC 359. It is **not stocked at DigiKey India**, which carries only the plain RAK3172 (no TCXO, -20...85 C; the R36 INR price was for that part). No 100-unit price was seen; it comes to about INR 856 (ESTIMATE). Only about 19-21 I/O.
2. **Quectel KG200ZABMD**: 37 GPIO with SWD, CE + FCC. DigiKey India has 168, with a 36-week lead time, at INR 1,101 at 100. It has two Indian distributors on Quectel's own list (ONYX, Millennium Semiconductors). Against it: an LGA package, 20 dBm, no WPC ETA found, no Zephyr board, and the TCXO is not stated.
3. **Seeed Wio-E5 (317990687)**: has an India WPC ETA, a TCXO, 22 dBm and upstream Zephyr boards. DigiKey India has 937 at about INR 676 (single-unit price, no 100 break). Its pin budget is the worst: 1 ADC and about 16-18 I/O. Indian retail stock is mostly out.
4. **RAK3172-F**: 29 I/O, a TCXO and the same footprint family. But RAK lists no SKU and no stock was found anywhere. Ask RAK sales.
5. **ST STM32WL5MOC**: ST silicon in an ST module, 37 GPIO and a TCXO. But it is LGA-92 and **out of stock**: DigiKey India has 0, with 1,800 due 17-May-2027 and a 52-week lead time. INR 1,109 at 100. No India ETA found.
6. **RAK3172-SiP**: in stock in India (Fab.to.Lab; LCSC 83) at about INR 720-966 (ESTIMATE). It is LGA-73, 20 dBm, and its TCXO is not stated.
7. **Ebyte E77-900M22S**: the cheapest (about INR 484) and has 22 GPIO on stamp pads. It is **not recommended**: it uses a 32 MHz crystal (no TCXO), no CE / FCC / WPC certificate was found, it is out of stock in India and delisted at LCSC.

No Murata module uses the STM32WL. Quectel's only STM32WL module is the KG200Z (5 ordering codes).

## 2. Comparison table

Legend: Y = meets, P = partly, N = does not meet, ? = not confirmed. "I/O" counts the MCU pins on the module pads, including SWD (PA13 / PA14).

| # | Requirement | RAK3172-T / -TE (8XX) | RAK3172-F (8XX) | RAK3172-SiP | Seeed Wio-E5 (HF, 317990687) | Ebyte E77-900M22S | ST STM32WL5MOC | Quectel KG200Z (ABMD / ACMD / AEMD) |
|---|---|---|---|---|---|---|---|---|
| 1 | ST / NXP / Nordic / Renesas silicon | Y STM32WLE5CC | Y STM32WLE5JC | Y STM32WLE5JC | Y STM32WLE5JC | Y STM32WLE5CCU6 | Y STM32WL55 class, dual core | Y STM32WLE5JC (ST partner page) |
| 2a | CE-RED / FCC | Y CE, FCC, ISED, UKCA, RCM, KC... (RAK compliance page lists the base RAK3172 only; variants not named) | ? (not listed separately) | Y listed on datasheet | Y FCC, CE, IC, TELEC | ? none found | Y FCC ID YCP-32WL5MOCH01, EN 300 220 | Y CE, FCC (FCC ID XMR2024KG200Z) |
| 2b | India WPC ETA | P ETA-SD-20240707058 (23-07-2024), single model "RAK3172", 865-868 MHz, e.r.p. 24.4 mW; does it cover -T / -TE? unclear | ? | ? ("WPC" listed on datasheet, certificate not seen) | Y ETA-SD-20240807689 (12-08-2024), model LoRa-E5-HF, 865-868 MHz, e.r.p. 16.1 mW | N none found | N none found (ST holds ETAs for other modules) | N none found |
| 2c | LoRa Alliance | Y "Module RAK3172", LoRaWAN 1.0.4 Class A (EU / US reports; no IN865 report seen) | ? | ? | ? | N | Y (ST flyer: LoRaWAN certified) | ? (TTI partnership; no LA cert seen) |
| 3 | IN865 + EU868 same HW | Y 8XX SKU = RU864 / IN865 / EU868 | Y | Y | Y (HF) | Y 850-930 MHz | Y 864-928 MHz | Y 863-928 MHz (AT FW band list not stated; our own FW sets band) |
| 4a | +22 dBm HP path | P datasheet top test point 20 dBm (87 mA); SoC HP = 22 dBm | P | P 20 dBm (LP variant 14 dBm) | Y 22 dBm (RFO_HP only) | P 0-21.5 dBm | Y +22 dBm HP, +15 dBm LP | P 20 dBm |
| 4b | TCXO | Y -T +-2.5 ppm; -TE +-0.5 ppm (plain RAK3172 has none) | Y +-2.5 ppm | ? | Y 32 MHz TCXO | **N 32 MHz crystal** (2022 spec; a newer web image says "TCXO", unresolved) | Y TCXO | ? |
| 4c | -40...85 C | Y | Y | Y | Y | Y | Y (to confirm) | Y |
| 5 | Pin budget | 32 pads, **21 I/O** (19 + SWD): UART1 PB6 / PB7, UART2 / LPUART1 PA2 / PA3 (AT port, free with own FW), SPI1 PA4-PA7, I2C PA11 / PA12, ADC PA15 / PA10 / PB2 / PB4 / PB3 (5), GPIO PA0, PA1, PA8, PA9, PB5, PB12 (10k strap), BOOT0, NRST | 40 pads, **29 I/O**: adds PB11, PB13, PB14, PB1, PC4, PC5, PC6, PB15 | LGA-73, about 33 I/O; I2C on PA9 / PA10; 5 ADC named | 28 pads; 3 UART, 1 I2C, 1 SPI, **1 ADC**, SWD, NRST; about 16-18 I/O (pin table only as an image; UNVERIFIED); BOOT0 not out | 30 pads, **24 I/O**: PA0-PA5, PA8-PA12, PA15, PB0, PB2-PB8, PB12, PC13 + SWD; PA6 / PA7 used for the RF switch; no BOOT0 | LGA-92, **37 GPIO** | LGA, **37 GPIO** (multiplexed), SWD / JTAG, USART, LPUART, I2C, SPI, ADC, DAC |
| 6a | Zephyr upstream | Y board `rak3272s` (carries the RAK3172); SoC stm32wle5 | P SoC only, our own board file | P SoC only (`rak3372` WisBlock exists) | Y boards `lora_e5_dev_board`, `lora_e5_mini` | P SoC only (Ebyte boards in Zephyr: E73, E80, EoRa only) | P SoC (`nucleo_wl55jc`); no module board | P SoC only |
| 6b | SWD / own FW | Y SWD on pads; RAK low-level dev guide for custom firmware (STM32CubeIDE) | Y | Y SWD reserved | Y SWD; ships RDP level 1; unlocking erases the AT FW (no source or binary from Seeed) | Y SWD pads | Y | Y SWD; EVB guide: firmware download through ST-LINK + STM32CubeProgrammer |
| 7 | Package | Y stamp, 15.5 x 15 mm | Y stamp, 40 pads | **N LGA-73** 12 x 12 x 1.22 | P 12 x 12 x 2.5 mm SMT pads (stamp style; to confirm) | Y stamp, 14 x 20 x 2.7 | **N LGA-92** 10 x 10 x 1.6 | **N LGA** 12 x 12 x 1.8 |
| 8 | Sleep / antenna | 1.69 uA; IPEX (-I) or RF pad (-NI) | 2.2 uA; as -T | 1.69 uA; RF pad | 2.1 uA; RF pad | 3 uA; stamp pad or IPEX | low uA (n/c); RF pad | 1.7 uA; RF pad (to confirm) |
| 9 | Longevity / second source | No EOL notice seen; RAK3172-T and -F share one footprint family; DigiKey lead time 20 weeks (plain) | not orderable by SKU | - | no EOL notice; PCN 2021 (rename to Wio-E5); Wio-E5-LE is 14 dBm (not a replacement) | E77 delisted at LCSC | ST 10-year rolling longevity applies to STM32WL chips; module entry not seen | new (CES 2024); 36-week lead time |
| 10 | Price at 100 (INR, ESTIMATE) | -T: no 100 break seen; LCSC 10+ USD 9.11 = **~856**. -TE: no price seen. (Plain RAK3172: **742** at 100, DigiKey India, seen) | not seen | ~**720** (LCSC 10+) to **966** (Fab.to.Lab 83+) | no 100 break seen; DigiKey India **676** (qty 1, bulk); tape-and-reel 317990829 **1,003** at 100 | ~**484** (Hubtronics, qty 1, ex GST, OOS) | **1,109** at 100 (DigiKey India, seen) | **1,101** at 100 (DigiKey India, seen); KG200ZACMD Mouser India INR 767 at 500 (snippet) |

Other STM32WL modules found (not shortlisted): **AcSiP AI50H** (STM32WLE5, "LGA 58-pin stamp-hole", 22 dBm at 128 mA, -40...85 C, Sigfox listed; stock not checked) and **AcSiP ST50H** (STM32WL SiP, LGA-73, 12 x 12 x 1.22 mm, 38 I/O on Mouser). The ST50H has the same package and size as the RAK3172-SiP, so the two may share a SiP (UNVERIFIED). **Seeed Wio-E5-LE** fails requirement 4 (14 dBm, RFO_LP). **Lierda LSD4WN-2L817M90** is SX1276 + Cortex-M0, not STM32WL.

Murata / Quectel non-STM32WL LoRa modules, for R38: Murata Type 1SJ (SX1262 + STM32L0), Type ABZ / CMWX1ZZABZ (SX1276 + STM32L0, NRND), Type 1WL (LR1110 + STM32WB55). No other Quectel LoRa module was found; a "KC300Z" appears only in the title of an AT-command manual.

## 3. Stock and availability (checked 2026-11-27)

"Failed" means the page did not load (timeout, 403 or 429), so stock is unknown. It does not mean zero.

| Part number (as listed) | Distributor | Stock | Lead time | Price at 100, INR (ESTIMATE unless "seen") | URL |
|---|---|---|---|---|---|
| RAK3172-T-8-SM-NI (C19723906) | LCSC | 359 | n/s | ~856 (USD 9.1127 at 10+; no 100 break) | https://www.lcsc.com/product-detail/C19723906.html |
| RAK3172-T-8-SM-I (C19723908) | LCSC | 67 | n/s | ~875 (USD 9.3149 at 10+) | https://www.lcsc.com/product-detail/C19723908.html |
| RAK3172-T / -TE | DigiKey India | not listed (search "RAK3172-T": no results) | - | - | https://www.digikey.in/en/products/result?keywords=RAK3172-T |
| RAK3172-TE-8-SM-* | LCSC, DigiKey | not found | - | no price seen | - |
| RAK3172-8-SM-NI (plain, no TCXO) | DigiKey India | 1,246 | 20 weeks (mfr) | **742.05 seen** (cut tape at 100) | https://www.digikey.in/en/products/detail/rakwireless-technology-limited/RAK3172-8-SM-NI/17138049 |
| RAK3172-8-SM-NI (C5452091) | LCSC | 4 | n/s | ~735 (USD 7.8313 at 10+) | https://www.lcsc.com/product-detail/C5452091.html |
| RAK3172 RUI3 IN865 (variant not stated) | Electropi (India) | 2 | n/s | Rs 1,990.66 (qty 1) | https://www.electropi.in/rakwireless-wisblock-lpwan-module-rak3172-rui3-in865 |
| RAK3172 (all variants) | RAK store | failed (429); snippet USD 5.99-6.99 each | n/s | ~562-656 + freight / duty (ESTIMATE) | https://store.rakwireless.com/products/wisduo-lpwan-module-rak3172 |
| RAK3172 | Probots | no search result | - | - | https://probots.co.in/ |
| RAK3172-F | any | no SKU, no listing found | - | - | - |
| RAK3172-SIP-8-SM-NI (C19818882) | LCSC | 83 | n/s | ~719 (USD 7.6606 at 10+) | https://www.lcsc.com/product-detail/C19818882.html |
| RAK3172-SiP 305041 (IN865) | Fab.to.Lab (India) | "In stock" (qty not shown) | n/s | ~966 (INR 966.33 at 83+; GST basis not stated) | https://www.fabtolab.com/rak3172-sip-lorawan-module-stm32wl-low-power-long-range-transceiver-stm32wle5-64-kbytes-ram-256-flash-memory |
| 317990687 (Wio-E5 bulk) | DigiKey India | 937 | 4 weeks | ~676 (INR 676.23 at qty 1; no break shown) | https://www.digikey.in/en/products/result?keywords=317990687 |
| 317990829 (Wio-E5 tape and reel) | DigiKey India | 0 (940 past due, est. 24-Nov-2026; 60 due 19-Mar-2027) | 4 weeks | **1,003.12 seen** | https://www.digikey.in/en/products/result?keywords=317990829 |
| 317990687 (C17574499) | LCSC | 0 | n/s | ~689 (USD 7.3412 at 10+) | https://www.lcsc.com/product-detail/C17574499.html |
| 317990687 (SKU 08814) | Hubtronics (Pune) | 0, out of stock | n/s | INR 875.42 ex GST (qty 1); bulk via RFQ | https://hubtronics.in/wireless-modules/wio-e5-wireless-module-bulk |
| Wio-E5 module | Robocraze / ThinkRobotics / Robu | failed (429 / 403); snippets: Robocraze INR 1,037, ThinkRobotics INR 1,099.99 "in stock" (undated) | - | - | https://robocraze.com/products/wio-e5-lora-wireless-module-stm32wle5jc |
| LoRa-E5 | Sharvi Technologies (Bengaluru, IndiaMART) | snippet INR 860 / piece (undated) | - | - | https://m.indiamart.com/proddetail/lora-e5-stm32wle5jc-module-embedded-sx126x-and-mcu-2856831848133.html |
| E77-900M22S (SKU 06425) | Hubtronics (Pune) | 0, out of stock | n/s | ~484 (INR 483.90 ex GST, qty 1) | https://hubtronics.in/communication-modules/wired-communication/e77-900m22s |
| E77-900M22S (C5124422) | LCSC | "Part not found" (delisted) | - | - | https://lcsc.com/product-detail/LoRa-Modules_Chengdu-Ebyte-Elec-Tech-E77-900M22S_C5124422.html |
| E77-900M22S | DigiKey India | not listed | - | - | - |
| E77-900M22S | Ebyte store | failed (429); cdebyte.com shows price tiers but no prices | - | - | https://www.cdebyte.com/products/E77-900M22S |
| STM32WL5MOCH6TR | DigiKey India | 0; 1,800 expected 17-May-2027 | 52 weeks (mfr) | **1,108.96 seen** (cut tape) | https://www.digikey.in/en/products/result?keywords=STM32WL5MOCH6TR |
| STM32WL5MOCH6TR | DigiKey HK | 357 (search snippet, undated) | - | - | https://www.digikey.hk/en/products/detail/stmicroelectronics/STM32WL5MOCH6TR/22035210 |
| STM32WL5MOCH6TR | Future Electronics | snippet: 0 stock, 13 weeks, USD 8.23 at 1,800+ (page failed 403) | 13 weeks | - | https://www.futureelectronics.com/p/semiconductors--wireless-rf--rf-modules-solutions--lora/stm32wl5moch6tr-stmicroelectronics-2183618 |
| STM32WL5MOCH6TR (4312897) | Farnell / element14 | page failed; snippet USD 14.418 at 250+ | - | ~1,354 (ESTIMATE from 250+) | https://il.farnell.com/stmicroelectronics/stm32wl5moch6tr/standard-module-without-smd-component/dp/4312897 |
| STM32WL5MOCH6TR | ST eStore | out of stock, no price (R36) | - | - | https://estore.st.com/en/stm32wl5moch6tr-cpn.html |
| KG200ZABMD | DigiKey India | 168 | 36 weeks (mfr) | **1,100.62 seen** (cut tape) | https://www.digikey.in/en/products/detail/quectel/KG200ZABMD/22208759 |
| KG200ZACMD | Mouser India | page failed; snippet INR 766.87 at 500, 10 weeks | 10 weeks | no 100-unit price seen | https://www.mouser.in/new/quectel/quectel-kg200z-lora-module/ |
| All parts | Mouser India, element14 India, Arrow, Avnet | failed (timeouts / 400) | - | - | - |

## 4. Distributor network in India

### RAKwireless (RAK3172 family)
- **Local partner:** IBIS Venture, near Mumbai (Kalyan, Thane per a RAK WPC filing). Listed on RAK's partner portal for demos, consultations, sample units and integration support. Local stock is not stated. https://www.rakwireless.com/en-us/company/about/partnership-portal/ibisventure , https://www.ibisventure.com
- **WPC applicant for the RAK3172 ETA:** Whitewater Solutions India Pvt Ltd, C V Raman Nagar, Bengaluru 560093, named as "authorised Indian representative". No other public role was found. Ask RAK whether it imports or distributes.
- **Online, with India stock routes:** DigiKey India (RAK Preferred Supplier; INR pricing; imports through AqTronics with a GST invoice and no IEC needed; customs duty added after checkout, per CircuitDigest). LCSC ships from China (import duty and GST are on the buyer). Indian resellers seen: Fab.to.Lab (SiP in stock), Electropi, Electronicscomp, The Engineer Store (Bengaluru).
- **Direct route:** RAK store plus a sales / quote contact. RAK has said it has no physical India office or support team. RAK runs an Authorized Distributor (RAD) programme; no Indian member was confirmed. No published MOQ, volume tiers or design registration were found. Ask RAK sales for a RAK3172-T / -TE / -F quote at 100 / 1k, the lead time, and whether the ETA covers the variant.

### Seeed Studio (Wio-E5)
- **Authorised or claimed resellers:** Robocraze ("authorised reseller", sources direct from Seeed, bulk pricing and GST invoices), Robu.in (claims authorised distributor), ThinkRobotics (claims official distributor), Hubtronics (Pune; Bulk & B2B RFQ), DNA Solutions (Nashik, importer). Mouser India and DigiKey India are ECIA-authorised channels. element14 has a global Seeed agreement.
- **WPC applicant for the Wio-E5 ETA:** P.R.P Group, Peeragarhi, Delhi 110087 (authorised Indian representative).
- **Direct:** Seeed sales / B2B (no public MOQ or tiers found).

### Ebyte (E77)
- No official Indian distributor list was found. Hubtronics (Pune) lists the E77-900M22S and E77-400M22S, both out of stock. Ebyte sells direct (cdebyte.com, ebyteiot.com; price tiers 1-99 / 100-999 / 1k-3k / 3k+ with no prices shown).

### STMicroelectronics (STM32WL5MOC)
- st.com timed out, so ST's India distributor locator was not read. Confirmed public facts: Mouser India (Bengaluru, MG Road) is ECIA-authorised for ST, DigiKey India sells ST, ST's contact page lists Farnell / element14 (Avnet) as an e-commerce channel, and Future Electronics lists the part. ST has an Indian entity (ST Pvt Ltd, the applicant on ST's own WPC ETAs, e.g. STM32WB5MMG). Ask ST India sales / FAE for the franchised distributor (general practice: design registration through the franchised distributor gives project pricing).

### Quectel (KG200Z)
- **Quectel's own distributor list (APAC)** includes two Indian firms: **ONYX** (https://onyxindia.com/) and **Millennium Semiconductors** (Pune; https://www.millenniumsemi.com/). It also lists Arrow, Avnet, DigiKey, Future and Mouser. Quectel has an India regional sales director (Apr 2026 press release) and a Syrma SGS partnership for antennas. Contact: https://www.quectel.com/contact
- Mouser India is ECIA-authorised for Quectel. DigiKey India stocks KG200ZABMD.

### Murata
- No STM32WL-based Murata module exists, so no distributor mapping is needed here (see R38).

### Inventory-management options
- **Publicly stated:** DigiKey shows scheduled incoming quantities with dates (e.g. STM32WL5MOC 1,800 on 17-May-2027) and offers tape-and-reel at reel quantities. Hubtronics and Robocraze offer B2B RFQs and bulk pricing. Openelab (EU) quotes lead time and volume for project orders.
- **Not stated publicly by any maker:** blanket or scheduled orders, buffer or consignment stock, last-time-buy notice periods, lead-time commitments. These are **general practice** with franchised distributors (Millennium, ONYX, Arrow, Avnet, Future). They have to be asked for in the quote, together with a PCN / EOL notification clause.
- **Duty / WPC / BIS:** module ETAs are self-declaration ETAs for a single named model, filed by the Indian representative. Each ETA requires a Saralsanchar import undertaking for import. The finished product still needs its own ETA (R04). DigiKey through AqTronics handles customs clearance. Mouser India offers DDP with GST for business invoices (per search). BIS is not stated for any of these modules.

## 5. Risks

- **RAK3172-T stock:** it is not at DigiKey India. The only stock seen is LCSC (359 + 67) and there is no Indian distributor stock. The -TE (+-0.5 ppm) and -F were not found in stock anywhere. Single source: no pin-compatible second source exists for the RAK3172 footprint (the Wio-E5 and E77 have different footprints).
- **ETA coverage:** the RAK ETA names model "RAK3172" only. Confirm with RAK / Whitewater that the -T is covered, or plan the product ETA on our own test report.
- **Price basis in R36:** R36's INR 658-698 came from DigiKey India's *plain* RAK3172 (no TCXO, -20...85 C), which does not meet requirement 4. The -T comes to about INR 856 (ESTIMATE, LCSC 10+, before duty), about INR 115 more.
- **STM32WL5MOC:** zero stock, a 52-week lead time and first DigiKey deliveries in May 2027. It is LGA and has no India ETA.
- **KG200Z:** a 36-week lead time, LGA, 20 dBm, no ETA, no Zephyr board, TCXO unconfirmed. Two Indian franchised distributors do lower the supply-chain risk.
- **Wio-E5:** Indian retail is out of stock (Hubtronics, LCSC). The tape-and-reel part shows 940 units past due at DigiKey. Only 1 ADC.
- **E77:** crystal oscillator (frequency drift at +22 dBm over -40...85 C, ST AN5646), no certificates found, delisted at LCSC.
- **Unconfirmed in this pass:** Mouser India, element14 India, Arrow, Avnet and Future stock for every part (pages failed). Also Robu, Evelta and ThinkRobotics live stock, the RAK store variant prices, the Wio-E5 pad table and the KG200Z TCXO.

## 6. Sources

- RAK3172 datasheet: https://docs.rakwireless.com/product-categories/wisduo/rak3172-module/datasheet/
- RAK3172-SiP datasheet: https://docs.rakwireless.com/product-categories/wisduo/rak3172-sip/datasheet/
- RAK3172 compliance page: https://docs.rakwireless.com/certification/product-compliance-certification/wisduo/rak3172/
- RAK3172 WPC ETA PDF: https://downloads.rakwireless.com/LoRa/RAK3172/Certification/RAK3172_WPC_Certification.pdf
- LoRa Alliance RAK3172 listing: https://lora-alliance.org/?p=237851
- Zephyr boards (GitHub tree): https://github.com/zephyrproject-rtos/zephyr/tree/main/boards
- RAK3272S board: https://docs.zephyrproject.org/latest/boards/rakwireless/rak3272s/doc/index.html
- LoRa-E5 dev board: https://docs.zephyrproject.org/latest/boards/seeed/lora_e5_dev_board/doc/lora_e5_dev_board.html
- LoRa-E5 mini: https://docs.zephyrproject.org/latest/boards/seeed/lora_e5_mini/doc/index.html
- Seeed Wio-E5 wiki: https://wiki.seeedstudio.com/LoRa-E5_STM32WLE5JC_Module/
- Seeed Wio-E5 WPC ETA PDF: https://files.seeedstudio.com/Seeed_Certificate/documents_certificate/317990687-WPC.pdf
- Seeed Wio-E5-LE (Mouser India): https://www.mouser.in/en/new/seeed-studio/seeed-studio-wio-e5-le-modules/
- Seeed PCN: https://www.mouser.com/PCN/Seeed_Studio_Wio_E5_Wireless_Module__PCN_2021228.pdf
- Ebyte E77-900M22S spec (Chinese, 2022, LCSC): https://atta.szlcsc.com/upload/public/pdf/source/20220808/8D223242895111DB8038AD57273E964F.pdf
- Ebyte product page: https://www.cdebyte.com/products/E77-900M22S
- ST STM32WL5MOC product page: https://www.st.com/en/microcontrollers-microprocessors/stm32wl5moc.html
- ST AN5646 (HSE oscillator choice): https://www.st.com/resource/en/application_note/an5646-how-to-select-a-32-mhz-hse-oscillator-for-stm32wl5xex-mcus-stmicroelectronics.pdf
- ST STM32WB5MMG India ETA: https://www.st.com.cn/resource/en/certification_document/stm32wb5mmg-india-eta.pdf
- Quectel KG200Z product page: https://www.quectel.com/product/lora-kg200z/
- Quectel KG200Z spec V1.0.0: https://quectel.com/content/uploads/2024/03/Quectel_KG200Z_LoRa_Module_Specification_V1.0.0_Preliminary_20231117.pdf
- Quectel KG200Z spec V1.3 (Chinese): https://www.quectel.com.cn/wp-content/uploads/2024/05/Quectel_KG200Z_短距离模块产品规格书_V1.3.pdf
- Quectel KG200Z TE-B user guide: https://mm.digikey.com/Volume0/opasdata/d220001/medias/docus/7161/KG200ZABTB-KIT.pdf
- Quectel distributors: https://www.quectel.com/distributors/
- ST partner page (Quectel): https://st.com/content/st_com/en/partner/partner-program/partnerpage/Quectel.html
- Murata Type 1WL: https://www.murata.com/products/connectivitymodule/lpwa/overview/lineup/type-1wl-633
- Murata Type ABZ: https://www.murata.com/en-eu/products/connectivitymodule/lpwa/overview/lineup/type-abz
- Murata Type 1SJ (ST partner page): https://st.com/ja/partner-products-and-services/type-1sj-lora-module.html
- AcSiP ST50H (Mouser India): https://www.mouser.in/en/new/acsip/acsip-st50h-module/
- AcSiP AI50H (Mouser): https://www.mouser.cl/new/acsip/acsip-ai50h-module/
- Lierda LSD4WN-2L817M90 (LoRa Alliance): https://lora-alliance.org/marketplace/lierda-sciencetechnology-group-co-ltd/lsd4wn-2l817m90/
- Stock and price pages: as listed in the table in section 3.
- Distributors: RAK IBIS Venture page (section 4); Robocraze Seeed reseller page https://robocraze.com/pages/robocraze-is-now-an-authorized-reseller-of-seeedstudio-products-in-india ; Mouser India manufacturer pages https://www.mouser.in/manufacturer/quectel/resources-support/ and https://www.mouser.in/manufacturer/stmicroelectronics/resources-support ; DigiKey / AqTronics guide https://circuitdigest.com/articles/how-to-purchase-on-digikey-using-aqtronics-as-the-local-logistics-partner
- ST longevity (STM32WL chips): https://www.st.com/en/microcontrollers-microprocessors/stm32wl54jc.html

## Working notes (raw findings, kept for resume)

### RAK3172 family (RAK datasheet page, fetched 2026-11-27)
- RAK3172: STM32WLE5CC, no TCXO, -20..85 C. RAK3172-T: TCXO +-2.5 ppm, -40..85 C. RAK3172-TE: TCXO +-0.5 ppm, -40..85 C. RAK3172-F: STM32WLE5JCI6, TCXO +-2.5 ppm, -40..85 C, 512 kB ext flash, 2.3-3.6 V, 40 pads, no SKU listed on page.
- SKUs 8XX (RU864/IN865/EU868): RAK3172 305044 (-NI) / 305045 (-I); -T 305054 / 305055; -TE 305058 / 305057.
- 32 pads (std/-T/-TE): PA3,PA2 (UART2/LPUART1, AT), PA15(ADC), PB6,PB7 (UART1), PA1, PA13/PA14 (SWD), PA12,PA11 (I2C), RF pad 12 (-NI only), PA7,PA6,PA5,PA4 (SPI1), PA8, PA9, BOOT0, RST, VDD, PA10(ADC), PB2(ADC), PB12 (10k strap, band), PA0, PB5, PB4(ADC), PB3(ADC). => 21 MCU I/O incl. SWD (19 without SWD, PB12 strap).
- -F adds PB11, PB13, PB14, PB1, PC6, PC5, PC4, PB15 (8 more) -> 29 incl. SWD.
- TX 87 mA at 20 dBm; sleep 1.69 uA (-T), 2.2 uA (-F). Certs: ANATEL, CE, FCC, ISED, JRL, KC, LoRaWAN, RCM, RSM, UKCA, WPC.
- RAK3172-SiP: STM32WLE5JC, LGA73, 12x12x1.22 mm, 20 dBm (RFO_HP), -40..85 C, 1.69 uA, ~33 I/O, ADC 5 named, I2C on PA9/PA10 (differs from module), SKU RAK3172-SIP-8-SM-NI 305041. RAK3172LP-SiP = RFO_LP 8-14 dBm. Crystal/TCXO not stated.
- Zephyr: board `rak3172` page now redirects to `rak3272s` (breakout carrying RAK3172). Also `rak3372` (WisBlock core) exists upstream.

### Seeed Wio-E5 (wiki, 2026-11-27)
- 12x12x2.5 mm, 28-pin SMT (LGA-like pads under body? -- check), 32 MHz TCXO (PB0 = VDD_TCXO), 32.768 kHz xtal, 22 dBm at 868 MHz (RFO_HP only), -40..85 C, 2.1 uA sleep.
- Exposed: 3 UART, 1 I2C, 1 SPI, 1 ADC (!) , NRST, RFIO. BOOT0 not exposed (PB13 = boot strap of factory bootloader). Ships RDP level 1; regression erases AT FW, Seeed has not released source/binary.
- Certs: FCC, CE, IC, TELEC; WPC not mentioned on wiki.
- Zephyr upstream boards: `lora_e5_dev_board`, `lora_e5_mini` (boards/seeed/).
- Wio-E5-LE (new 2024/25): STM32WLE5JC, 14 dBm max (RFO_LP), FCC ID Z4T-WIO-E5-LE. Not +22 dBm -> fails req 4.
- Part numbers seen: 317990687 (Wio-E5 bulk), SS317990829 (tape-reel at Core Electronics), LCSC C5334317 (LoRa-E5-HF), DigiKey 114993120 (Wio-E5-LE?).

### Ebyte E77-900M22S (Chinese spec 2022, LCSC atta PDF, pages 4-6)
- STM32WLE5CCU6, 32 MHz + 32.768 kHz CRYSTALS ("external crystal", not TCXO), TX 0-21.5 dBm, 850-930 MHz, sleep 3 uA, -40..85 C, 14x20x2.7 mm, stamp holes, ANT stamp pad or IPEX, 1.8-3.6 V.
- 30 pads: PB3,PB4,PB5,PB6(USART1_TX),PB7(USART1_RX),PB8,PA0,PA1,PA2(LPUART TX),PA3(LPUART RX),PA4,PA5,GND,ANT,GND,PA8,NRST,PA9,PA12,PA11,PA10,PB12,PB2,PB0,PA15,PC13,GND,VDD,SWDIO,SWCLK -> 22 GPIO + SWD. PA6/PA7 used inside for RF switch. No BOOT0 pin.
- cdebyte.com product page (2026-11-27): 14x20 mm, 22 dBm, 868-930 MHz, LoRaWAN 1.0.4 AT FW incl IN865; image caption mentions "Temperature Compensated Crystal Oscillator" (conflicts with 2022 spec -- unresolved). Price tiers shown without prices.
- LCSC product page C5124422 returned "Part not found" on 2026-11-27.

### ST STM32WL5MOC (search snippets 2026-11-27; st.com and mouser PDF timed out)
- STM32WL5MOCH6TR, SiP LGA-92 10x10x1.608 mm, 37 GPIO, 32 MHz TCXO + 32 kHz xtal inside, FCC ID YCP-32WL5MOCH01, ETSI EN 300 220 listed. ST page: no budgetary price, "No availability of distributors reported".
- Future Electronics: USD 8.23 at 1,800+, 0 stock, 13 weeks lead time. Farnell (il.farnell, 4312897): USD 23.611 at 1, USD 14.418 at 250+. RS: EUR 12.79 each (RS 0151770/0151771).

### Quectel KG200Z (spec V1.0.0 preliminary, 2 pages, pdftotext)
- STM32WLE5JC (ST partner page). LGA, 12.0x12.0x1.8 mm, 470-510 / 862-928 MHz, TX 21 dBm typ, -138 dBm, 1.7 uA deep sleep, -40..85 C, CE + FCC, interfaces DMA/ADC/DAC/USART/SPI/I2C/LPUART. Ordering: KG200ZAAMD (470-510), KG200ZABMD (862-928); EVB KG200ZABTB. Pin count / TCXO not in spec. AT manual "KC300Z & KG200Z".
- Murata: no STM32WL-based module found (Type 1SJ = SX1262 + STM32L0; Type ABZ = SX1276 + STM32L0, NRND; Type 1WL = LR1110 + STM32WB55).
- Other makers searched: Lierda LSD4WN-2L817M90 = SX1276 + Cortex-M0 (not WL); AcSiP "ST50H" listed by ST as STM32WL-integrated (to check).

### Stock seen 2026-11-27
- DigiKey India RAK3172-8-SM-NI (standard, NO TCXO, -20..85 C): 1,246 in stock, Active, mfr lead time 20 weeks; INR 742.05 at 100 (cut tape); INR 698.32 at 300 T&R. -T / -TE not found on DigiKey (search).
- LCSC RAK3172-T-8-SM-NI C19723906: page fetched, price/stock load dynamically (not visible); search snippet: USD 8.8717 at 1, "In Stock: 99", reel 500 (undated snippet).
- Robotshop / Switch Science Wio-E5 snippets only (undated).
- Hubtronics (Pune) Wio-E5 bulk MPN 317990687, SKU 08814: INR 875.42 ex GST, OUT OF STOCK (0), Bulk & B2B RFQ form. Fetched 2026-11-27.
- Hubtronics E77-900M22S SKU 06425: INR 483.90 ex GST, OUT OF STOCK (0). Fetched 2026-11-27.
- Fab.to.Lab RAK3172-SiP (305041, 8XX): INR 990.53 at 1, 966.33 at 83+, 958.95 at 167+; "In Stock" (no qty). GST basis not stated. Fetched 2026-11-27.
- Electropi RAK3172 RUI3 IN865 (variant not stated): Rs 1,990.66, availability 2. Fetched 2026-11-27.
- RAK store (search snippet, not fetched - 429): RAK3172 SKU 305045 USD 5.99-6.99 per variant.
- Search snippets (not fetched): Robocraze Wio-E5 INR 1,037; ThinkRobotics Wio-E5 bulk INR 1,099.99 "in stock"; Sharvi Technologies (Bengaluru, IndiaMART) LoRa-E5 INR 860.
- AcSiP: ST50H = STM32WL SiP LGA-73 12x12x1.22 mm, 38 I/O (Mouser) -- same package/size as RAK3172-SiP (possible common SiP, unconfirmed). AI50H = STM32WLE5, LGA 58-pin stamp-hole type, 22 dBm (128 mA), -40..85 C, Sigfox listed.

### DigiKey India (digikey.in keyword search, fetched 2026-11-27)
- STM32WL5MOCH6TR (497-STM32WL5MOCH6TR-ND / CT / DKR): 0 in stock; 1,800 expected 17-May-2027; mfr lead time 52 weeks; Active; INR 1,108.96 at 100 (CT); INR 952.69 at 1,800 T&R. Also STM32WL5MOCH6STR listed INR 1,610.21 (unit). Board B-WL5M-SUBG1 INR 6,181.20.
- Seeed 317990687 (1597-317990687-ND, bulk): 937 in stock; INR 676.23 at 1, no 100 break shown; lead time 4 weeks; Active.
- Seeed 317990829 (tape & reel version): 0 in stock; 940 past due, est. in stock 24-Nov-2026; 60 due 19-Mar-2027; INR 1,003.12 at 100 (CT); 4 weeks; Active.
- Quectel KG200ZABMD (2958-KG200ZABMDCT-ND): 168 in stock; 36 weeks mfr lead time; Active; INR 1,100.62 at 100 (CT).
- RAK3172-T / -TE: no DigiKey results ("RAK3172-T" no match). Only standard RAK3172-8-SM-NI (1,246 stock, INR 742.05 at 100, 20 weeks) and -9-SM-NI.
- E77-900M22S: no DigiKey results.
- DigiKey global snippets: STM32WL5MOCH6TR 0 stock on US/EU pages, 357 on DigiKey HK page (undated).

### LCSC (public product-detail data, fetched 2026-11-27; highest break listed = 10)
- RAK3172-T-8-SM-NI C19723906: 359 in stock; USD 9.3504 at 1, 9.1127 at 10.
- RAK3172-T-8-SM-I C19723908: 67 in stock; USD 9.5448 at 1, 9.3149 at 10.
- RAK3172-8-SM-NI C5452091: 4 in stock; USD 8.0314 / 7.8313 at 10.
- RAK3172-SIP-8-SM-NI C19818882: 83 in stock; USD 7.874 / 7.6606 at 10.
- Seeed 317990687 (Wio-E5) C17574499: 0 in stock; USD 7.5238 / 7.3412 at 10.
- E77-900M22S C5124422 and E77-400M22S C5124421: no data returned ("Part not found" on web page) - delisted at LCSC or code changed.
- RAK3172-TE, KG200Z, STM32WL5MOC: no LCSC code found.

### WPC ETA certificates (PDF text extracted 2026-11-27)
- RAK3172: ETA-SD-20240707058, 23-07-2024, single model "RAK3172", 865-868 MHz, e.r.p. 0.0244 W, applicant Whitewater Solutions India Pvt Ltd, C V Raman Nagar, Bengaluru 560093 (authorised Indian representative). Test report TUV Rheinland Shenzhen CN21QZKR 001. GSR 853(E) 10-12-2021.
- Seeed LoRa-E5-HF (Wio-E5 module, 317990687): ETA-SD-20240807689, 12-08-2024, 865-868 MHz, e.r.p. 0.0161 W, applicant P.R.P Group, Peeragarhi, Delhi 110087. Test report Shenzhen BALUN BL-SZ2470454-601.
- Both are self-declaration ETAs for the single named model; whether "RAK3172" covers -T/-TE/-F variants is not stated.
- Not found: E77, KG200Z, STM32WL5MOC (ST has an ETA for ST67W611M1A, so ST does file WPC for its modules).

### Zephyr upstream (GitHub zephyr main tree listing, 2026-11-27)
- boards/st: nucleo_wl55jc (and nucleo_wl33cc1 - STM32WL3, no LoRa). No STM32WL5MOC / B-WL5M-SUBG board.
- boards/seeed: lora_e5_dev_board, lora_e5_mini.
- boards/rakwireless: rak3272s (RAK3172 breakout; old `rak3172` doc page redirects here), rak3372 (WisBlock, RAK3172-SiP? - check), others non-WL.
- boards/ebyte: e73_tbb, e80_900mbl_01, eora_hub_900tb - no E77 board. No Quectel folder.
- SoC stm32wle5 / stm32wl55 upstream -> any module can get our own board file.

### Other retail checks 2026-11-27
- Probots search "RAK3172": no matching products. Robu product page: 403 (search snippet shows LoRa-E5 module listing exists, no price/stock confirmed). Robocraze, ThinkRobotics, RAK store: HTTP 429. Mouser India, element14 India, Farnell, Arrow, Avnet, Future, st.com: timeouts / 403 / 400 - stock NOT confirmed there.
- IBIS Venture (RAK partner page): "based near Mumbai" (Kalyan, Thane per RAK11720 WPC filing), demos + consultations, sample units, integration support; stock not stated; www.ibisventure.com.

### KG200Z TE-B user guide (Preliminary V1.0.0, 2024-01-05, DigiKey-hosted PDF, pdftotext grep)
- Module GPIO named GPIO0..GPIO36 (29 distinct names routed to EVB headers); SWDIO/SWCLK exposed; BOOT button for download mode; firmware upgrade via ST-LINK + STM32CubeProgrammer -> own firmware load path exists (RDP state of factory FW not stated).
- RAK compliance page lists CE, FCC, ISED, RCM, ANATEL, JRL, KC, LoRaWAN (Jun 2024), RSM, UKCA for base RAK3172 only; variants not listed. LoRa Alliance listing "Module RAK3172" LoRaWAN 1.0.4 Class A; DEKRA reports EU863-870 (2021) and US915 (2024). No IN865-specific LoRa Alliance cert seen.
- ST longevity: STM32WL chips (e.g. STM32WLE5CB, STM32WL54JC) show 10-year commitment, rolling; no module-specific entry for STM32WL5MOC seen.
- E77: no FCC ID / CE RED found (Ebyte FCC grantee 2ALPH used for E22/E07, not E77).

### KG200Z spec V1.3 (Chinese, quectel.com.cn, 2024-05)
- 37 GPIO by default (multiplexed), SWD/JTAG, USART, LPUART, I2C, SPI*, ADC*, DAC*; TX 20 dBm (863-928 and 470-510), 14 dBm (433); -136 dBm; 1.7 uA; -40..85 C; CE + FCC (FCC ID XMR2024KG200Z).
- Ordering: KG200ZAAMD 470-510; KG200ZABMD 863-928 LoRaWAN; KG200ZACMD 863-928 LoRaWAN + Wireless M-Bus; KG200ZADMD 433-435; KG200ZAEMD 863-928 LoRaWAN + Sigfox.
- Mouser India (search snippet, not fetched): KG200ZACMD INR 766.87 at 500, 10 weeks lead time.
- Quectel distributor page (APAC, fetched): includes ONYX (onyxindia.com) and Millennium Semiconductors (millenniumsemi.com, Pune) - both Indian - plus Arrow, Avnet, DigiKey, Future, Mouser, WPG Korea etc.

### Distributor network leads
- RAK: no physical India office (RAK forum statement via search); IBIS Venture (near Mumbai) on RAK partner network; DigiKey = RAK Preferred Supplier; RAK Authorized Distributor (RAD) programme exists.
- Seeed: Robocraze (authorized reseller, sources direct), Robu.in (claims authorized distributor), ThinkRobotics (claims official distributor), Mouser India (ECIA authorized), element14 global agreement.
- Quectel: Mouser India ECIA-authorized; Quectel India Regional Sales Director (Dinesh Patkar, per Apr 2026 PR); Syrma SGS antenna partnership; Avnet APAC joint tech shows.
- Ebyte: no official India list found; Hubtronics (Pune) sells E77.

