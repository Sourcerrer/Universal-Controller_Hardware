# R39 — Reverse-polarity protection, automotive grade (LoRa DC IN first)

Status: COMPLETE (2026-12-05). The owner asked to "search for a better reverse polarity circuit with automotive grade protection". Prices are distributor snapshots of unknown date: UNVERIFIED until quoted. INR at about 88 per USD, × 1.3 as in the cost rules.

## 1. What the input needs (LoRa, PRD LORA-4, 02_Specifications §4)

- DC IN 5–32 V, PTC 0.75 A, bidirectional TVS SMBJ33CA (≈ 53 V clamp at full surge current).
- Reverse polarity: a reversed adapter must not reach the module or the stack bus.
- Reverse current: BUS_V (fed by another module) must not drive back out of this module's DC IN terminal.
- Battery (LORA-4): the protection draws from DC IN, not from the 18650, so its quiescent current matters only when DC IN is itself a battery (solar, 12 / 24 V lead-acid).
- Open surge point (D-42c): the TVS clamp (≈ 53 V) is above the LMR51420's 38 V absolute maximum. Only an over-voltage cut-off (or a 60 V buck) closes it.
- Hand soldering for prototypes: SOT-23 class preferred, no fine-pitch leadless packages.

Today (2026-12-05): one B360A Schottky (≈ 0.3–0.45 V drop, no quiescent current, not automotive qualified).

## 2. Candidates

| Part | Function | Grade | Input / reverse | Iq (on / off) | Reverse-current blocking | Package | Price at 100 (snapshot) |
|---|---|---|---|---|---|---|---|
| **Diodes AP74700Q** | Ideal-diode controller + 1 N-FET | AEC-Q100 | 3.2–65 V / −65 V | 80 µA typ (205 max, Rev. 4) / 0.7 µA | Yes | SOT-26 | LCSC USD 0.33; DigiKey UK GBP 0.30 |
| TI LM74700-Q1 | Ideal-diode controller + 1 N-FET (datasheet in `docs/datasheets/power/`) | AEC-Q100 | 3.2–65 V / −65 V | 80 µA typ (130 max) / 1 µA | Yes, < 0.75 µs | SOT-23-6 (DBV) | not found at 100 |
| TI LM74610-Q1 | Ideal diode, no ground pin, + 1 N-FET | AEC-Q100 | up to 45 V / −45 V | **zero** | Yes (slower, 2 µs to reverse polarity) | VSSOP-8 | LCSC USD 1.06 |
| TI LM74500-Q1 | Reverse-polarity controller + 1 N-FET | AEC-Q100 | 3.2–65 V | 80 µA typ / 1 µA | **No** | SOT-23-8 | DigiKey ≈ 1.34 (no stock) |
| TI LM74502-Q1 / Diodes AP74502Q | Reverse polarity **+ over-voltage cut-off**, 2 back-to-back N-FETs | AEC-Q100 | 3.2–65 V (AP74502Q: 80 V) | 45 µA typ / 1 µA | **No** | SOT-23-8 / SOT28 | not found |
| TI LM74800-Q1 (LM7480-Q1) | Ideal diode **+ load-dump / OV cut-off**, 2 N-FETs | AEC-Q100 | 3–65 V, 200 V unsuppressed load dump with suitable FETs | ≈ 0.41 mA (family) | Yes | WSON / VSSOP | not found (above LM74700) |
| P-FET + zener + resistor | Discrete reverse polarity | AEC-Q101 parts exist | limited by FET Vds | ≈ 12 µA at 24 V (1 M gate resistor) | No | SOT-223 | ≈ INR 20–30 |

Each controller needs a 60 V AEC-Q101 N-channel MOSFET; at ≤ 0.75 A a SOT-23 part of ≈ 50–100 mΩ is enough (≤ 56 mW). Part to pick, TBC.

## 3. Assessment

- **AP74700Q (recommended for the LoRa):** automotive qualified, −65 V reverse, true reverse-current blocking (keeps adapters from being paralleled through the bus and keeps BUS_V off an idle DC IN terminal), ≈ 20 mV drop instead of ≈ 0.4 V, SOT-26 hand-solderable. Its 65 V rating sits above the TVS clamp. Cost ≈ INR 38 controller + ≈ INR 5–10 FET vs ≈ INR 4 Schottky: **≈ +INR 40–45 BOM** (ESTIMATE). TI LM74700-Q1 is the functional second source (same pins by name; the SOT-23-6 pin order still has to be checked against the AP74700Q before calling it a drop-in).
- **LM74610-Q1:** the only zero-Iq option (best if DC IN is a solar battery), but 45 V rating is below the 53 V TVS clamp and it costs ≈ 3× the AP74700Q. Not recommended unless a lower clamp is used.
- **LM74500-Q1 / P-FET:** no reverse-current blocking; the P-FET is what the owner rejected (2026-12-05).
- **AP74502Q / LM74502-Q1 (over-voltage cut-off):** the only cheap way to close D-42c (cut off above ≈ 35 V, so the buck never sees the 53 V clamp), but two FETs and no reverse-current blocking. **LM74800-Q1** does both (ideal diode + cut-off) at a higher price and ≈ 0.4 mA quiescent.

## 4. Recommendation

1. LoRa DC IN: replace the B360A (D201) with **AP74700Q + 60 V AEC-Q101 N-FET**; TI LM74700-Q1 as second source. EN tied to ANODE (always on). ≈ +INR 40–45 BOM.
2. Keep the SMBJ33CA; use its automotive-qualified variant (TBC) and an automotive PTC (TBC) if the whole input is to be "automotive grade".
3. D-42c (surge above the buck's 38 V): needs the over-voltage cut-off variant (AP74502Q / LM74502-Q1 / LM74800-Q1) or a 60 V buck — owner decision, unchanged.
4. USB-C (5 V, no reverse-polarity risk) keeps its Schottky.

## 5. Update 2026-12-05: over-voltage cut-off and a budget under INR 15

The owner asked for the AP74700Q with an over-voltage cut-off, then for "anything similar below 15 inr, even regular grade".

- **The AP74700Q cannot add the cut-off itself.** It drives one FET. When that FET is off, its body diode still passes forward current. A cut-off needs a second FET back-to-back, and that FET needs its own gate drive. The one-chip answer is TI LM74800-Q1: DGATE drives the ideal-diode FET and HGATE the cut-off FET. Its package is WSON-12, which is a hand-solder risk. LCSC C3215600 lists about 1.4 k in stock (snapshot). Estimated cost is ≈ INR 110–130 with both FETs (ESTIMATE).
- **Below INR 15 there is no ideal-diode controller.** The cheapest found is Wuxi Maxinmicro MX74700T (SOT-23-6, LM74700 class, 3.2–100 V, LCSC C22468156). It comes to ≈ INR 30–40 at 100 before the FET (ESTIMATE). Its pinout against the LM74700 is not verified. SG Micro SGM25733 / SGM25730 are similar, but no LCSC price was found.
- **Under INR 15 the only answer is a Schottky.** That means the B360A already fitted, ≈ INR 3–5, or its AEC-Q101 twin Diodes B360AQ-13-F on the same SMA footprint. Neither closes D-42c. A 60 V buck in place of the LMR51420 would.

Sources:
- MX74700T: https://www.lcsc.com/product-detail/C22468156.html
- LM74800QDRRRQ1: https://www.lcsc.com/product-detail/C3215600.html
- LM74502QDDFRQ1: https://www.lcsc.com/product-detail/C5219206.html
- B360AQ-13-F: https://www.digikey.co.uk/en/products/detail/diodes-incorporated/B360AQ-13-F/9765690
- SGM25733: https://sg-micro.com/product/SGM25733

## Sources

- Diodes AP74700Q product page: https://diodes.com/part/view/AP74700Q ; datasheet: https://www.mouser.lt/datasheet/3/175/1/AP74700Q.pdf ; LCSC C5381661: https://www.lcsc.com/product-detail/C5381661.html ; DigiKey: https://www.digikey.co.uk/en/products/detail/diodes-incorporated/AP74700QW6-7/16680542
- TI LM74700-Q1: https://www.ti.com/product/LM74700-Q1 (datasheet in `docs/datasheets/power/TI_LM74700-Q1_datasheet.pdf`)
- TI LM74610-Q1: https://www.ti.com/product/LM74610-Q1 ; LCSC C2649431: https://www.lcsc.com/product-detail/C2649431.html
- TI LM74500-Q1: https://www.ti.com/product/LM74500-Q1 ; DigiKey highlight: https://www.digikey.co.uk/en/product-highlight/t/texas-instruments/lm74500-q1-reverse-polarity-protection-controller
- TI LM74502-Q1: https://ti.com/product/LM74502-Q1 ; Diodes AP74502Q: https://www.diodes.com/part/view/AP74502Q
- TI LM7480-Q1 (LM74800-Q1): https://www.ti.com/product/lm7480-q1
- TI BQ25185 (charger, D-48): LCSC C19725033 https://www.lcsc.com/product-detail/C19725033.html
