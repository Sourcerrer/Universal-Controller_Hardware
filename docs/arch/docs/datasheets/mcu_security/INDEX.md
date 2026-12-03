# mcu_security datasheets (R08)

No datasheet could be downloaded from a public vendor URL in this run. The reasons are listed below. Download them manually in a browser.

| File | Part | Description | Source URL | Date |
|---|---|---|---|---|
| — | ST STM32H523/H533 | Primary aggregator MCU candidate (DS14539) | https://www.st.com/resource/en/datasheet/stm32h533re.pdf | not downloaded (st.com resets scripted connections: HTTP/2 INTERNAL_ERROR / 301 loop) |
| — | ST STM32C5A3 | Low-cost Cortex-M33 (no TrustZone) (DS15137) | https://www.st.com/resource/en/datasheet/stm32c5a3zg.pdf | not downloaded (same st.com block); 2026-11-29: now ST_STM32C5A3_datasheet.pdf, see below |
| — | ST STM32U545 | ULP alternate | https://www.st.com/resource/en/datasheet/stm32u545re.pdf | not downloaded (same st.com block) |
| — | NXP MCX N23x | NXP alternate | https://www.nxp.com/docs/en/data-sheet/MCXN23x.pdf | not downloaded (HTTP 404 to script; nxp.com.cn mirror timed out) |
| — | NXP LPC55S1x | NXP low-cost alternate | https://www.nxp.com/docs/en/data-sheet/LPC55S1x_LPC551x_DS.pdf | not downloaded (HTTP 404 to script) |
| — | NXP SE050 | Secure element | https://www.nxp.com/docs/en/data-sheet/SE050-DATASHEET.pdf | not downloaded (HTTP 404 to script) |
| — | Microchip ATECC608B | Secure element | https://www.microchip.com/en-us/product/ATECC608B | not downloaded (HTTP 403) |
| — | ST STSAFE-A110 | Secure element | https://www.st.com/en/secure-mcus/stsafe-a110.html | not downloaded (st.com block) |

## Added by R12 (baseboard MCU alternatives), 2026-11-14

| File | Part | Description | Source URL | Date |
|---|---|---|---|---|
| Renesas_RA8M1_datasheet.pdf | Renesas RA8M1 (R7FA8M1AHECFP, LQFP100) | R12 rank 1: Cortex-M85 480 MHz, 2 MB / 1 MB, Ethernet RMII, 2x CAN FD, PSA L3 / SESIP3 (R01DS0417EJ0140 Rev 1.40) | https://www.renesas.com/en/document/dst/ra8m1-group-datasheet | 2026-11-14 |
| Renesas_RA6M5_datasheet.pdf | Renesas RA6M5 (R7FA6M5BH3CFP, LQFP100) | R12 cost-down: Cortex-M33 200 MHz, 2 MB / 512 KB, Ethernet RMII, 2x CAN FD, PSA L1 (R01DS0366EJ0150 Rev 1.50, 13-Mar-2026) | https://www.renesas.com/en/document/dst/ra6m5-group-datasheet | 2026-11-14 |
| Renesas_RA8E1_datasheet.pdf | Renesas RA8E1 (R7FA8E1AFDCFP, LQFP100) | R12 1 MB option: Cortex-M85 360 MHz, 1 MB / 544 KB, Ethernet RMII, 2x CAN FD, PSA L1 + CRA (R01DS0455EJ0110 Rev 1.10, 19-Dec-2025) | https://www.renesas.com/en/document/dst/ra8e1-group-datasheet | 2026-11-14 |
| NXP_MCXN947_datasheet.pdf | NXP MCX N94x/N54x (MCXN947VKLT, HLQFP100) | R12 rank 2 (Rev 4, 01/2024, DigiKey-hosted copy; NXP's current revision could not be fetched by script — get the newest from nxp.com) | https://mm.digikey.com/Volume0/opasdata/d220001/medias/docus/7138/MCXNx4x_Datasheet.PDF | 2026-11-14 |
| — | ST STM32H573VIT6 | R12 rank 3 (R11 baseline), DS14258 | https://www.st.com/resource/en/datasheet/stm32h573vi.pdf | not downloaded (st.com timed out to script, curl rc 28) |
| — | Microchip PIC32CK2051SG01100 | R12 fallback, DS60001795H | https://www.microchip.com/en-us/product/pic32ck2051sg01100 | not downloaded (microchip.com HTTP 403 to script) |

## Added 2026-11-29 (MCU card pin tables)

| File | Part | Description | Source URL | Date |
|---|---|---|---|---|
| ST_STM32C5A3_datasheet.pdf | ST STM32C5A3xxx (STM32C5A3VGT6, LQFP100) | DS15137 Rev 3, 04-Aug-2026: Cortex-M33 144 MHz, 1 MB flash, 256 KB RAM, Ethernet, 2x FDCAN, I3C, XSPI, USB FS. ST's own PDF; st.com still refuses scripted downloads, so it was fetched from the Internet Archive copy of the st.com URL (snapshot 2026-10-22) | https://www.st.com/resource/en/datasheet/stm32c5a3zg.pdf (via https://web.archive.org/web/20261022200717/https://www.st.com/resource/en/datasheet/stm32c5a3zg.pdf) | 2026-11-29 |
