# SD Card Adapter
---
OSHWLAB PUBLIC LINK: https://oshwlab.com/ondrak123/project_vavbtokb
## Introduction
**- This is an SD + micro SD card to USB A adapter, that supports USB 2.0.**
#### **Parts, usage, description:**
- The main chip for this project will be GL823K from Genesys Logic, that supports USB 2.0 (High-Speed 480 Mbps), this chip is great thanks to its simplicity since it has integrated 5V to 3V3, 3V3 to 1V8 regulators and it also has a crystal integrated so no external crystal or timing capacitors needed. (The datasheet for this can be found at alldatasheet.com.
- LED included to show its status.
- All of the data lines D0-D3 and CMD needs to have pull ups (10K to 3V3), (excluding CLK).
- Decoupling capacitors 100nF for each power pin on the IC (VDD, VDDA).
- Mosfet for powering the SD cards.
- A protection circuit that cuts off power to the other SD card if both are plugged in.
- 4 Layer Board, (Each layer having a ground pour). First layer (Top): Signals, Data lines, Second layer (Inner1): pure ground, no normal traces, Third layer (Inner2): power, 5V, 3,3V and nets like SDPWR, BIGSDPWR, Fourth layer (Bottom): signal traces that did not fit on the first layer, and everything else that didnt fit on top.
- Each data line (D+, D-) should have impedance of around 90R, also the traces should be the same width, lenght and spacing.

## BOM:
<img width="1166" height="668" alt="image" src="https://github.com/user-attachments/assets/3be64008-c260-4555-b44e-deb67f32919a" />
<img width="1882" height="723" alt="image" src="https://github.com/user-attachments/assets/02fd9b94-4562-481e-bfa1-15335e23831e" />

| No. | Quantity | Comment | Designator | Footprint | Value | Manufacturer Part | Manufacturer | Supplier Part | Supplier | Total price (USD) $ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | 4.7uF | C1 | Capacitor_SMD:C_0603_1608Metric | 4.7uF |  |  | C69335 | LCSC | 0.55 |
| 2 | 1 | 10uF | C2 | Capacitor_SMD:C_0603_1608Metric | 10uF |  |  | C962136 | LCSC | 0.64 |
| 3 | 2 | 100nF | C3,C4 | Capacitor_SMD:C_0603_1608Metric | 100nF | CL10B104KO8NNNC | SAMSUNG(??) | C66501 | LCSC | 1.25 |
| 4 | 1 | XKSD-013 | CARD1 | SIM-SMD_XKSD-013 |  | XKSD-013 | XKB Connection(????) | C2764609 | LCSC | 0.84 |
| 5 | 1 | TF PUSH | CARD2 | TF-SMD_TF-PUSH |  | TF PUSH | SHOU HAN(??) | C393941 | LCSC | 0.63 |
| 6 | 1 | YLED0603B | D1 | LED_SMD:LED_0603_1608Metric |  | YLED0603B | YONGYUTAI(??) | C19171394 | LCSC | 0.58 |
| 7 | 1 | MPZ2012S601AT000 | L1 | Inductor_SMD:L_0805_2012Metric |  | MPZ2012S601AT000 | TDK | C21519 | LCSC | 0.28 |
| 8 | 2 | AO3401A | Q1,Q3 | Package_TO_SOT_SMD:SOT-23 |  | AO3401A | baocheng(??) | C181091 | LCSC | 0.41 |
| 9 | 1 | 2N7002 | Q2 | Package_TO_SOT_SMD:SOT-23 |  | 2N7002 | JSMSEMI(??) | C916396 | LCSC | 0.56 |
| 10 | 2 | 27? | R1,R2 | Resistor_SMD:R_0603_1608Metric | 27? | RC0603FR-0727RL | YAGEO(??) | C137753 | LCSC | 0.29 |
| 11 | 8 | 10k? | R3,R4,R5,R6,R7,R8,R9,R10 | Resistor_SMD:R_0603_1608Metric | 10k? | FRC0603J103 TS | FOJAN(??) | C2930027 | LCSC | 0.28 |
| 12 | 1 | 470? | R11 | Resistor_SMD:R_0603_1608Metric | 470? | FRC0603J471 TS | FOJAN(??) | C2907172 | LCSC | 0.23 |
| 13 | 1 | GL823K-HCY04 | U2 | SSOP-16_L4.9-W3.9-P0.64-LS6.0-BL |  | GL823K-HCY04 | GENESYS(??) | C284879 | LCSC | 0.46 |
| 14 | 1 | USB-212-BCW | USB1 | USB-A-SMD_USB-212-BCW |  | USB-212-BCW | XUNPU(??) | C720521 | LCSC | 0.49 |
| 15 | 1 | PCB |  |  |  |  |  |  | JLCPCB | 8.42 |
| 16 |  | LCSC Shipping |  |  |  |  |  |  | LCSC | 11.35 |
| 17 |  | LCSC Handling fee |  |  |  |  |  |  | LCSC | 3 |
| 18 |  | LCSC TAX/TARIFF |  |  |  |  |  |  | LCSC | 17.3 |




## Schematic:
<img width="1107" height="747" alt="image" src="https://github.com/user-attachments/assets/20269c4f-01f3-4e57-a913-4dd5299e460f" />

## PCB:
<img width="911" height="263" alt="Snímek obrazovky 2026-05-27 183753" src="https://github.com/user-attachments/assets/8589a49e-085a-4b20-bd55-1bf299c272df" />
<img width="887" height="258" alt="Snímek obrazovky 2026-05-27 183741" src="https://github.com/user-attachments/assets/41a0c8ae-c73a-49e4-a823-498f8d2fd89a" />
<img width="892" height="257" alt="Snímek obrazovky 2026-05-27 183728" src="https://github.com/user-attachments/assets/c4a1a777-fdd2-47b6-8be5-fed6833449f9" />
<img width="898" height="262" alt="Snímek obrazovky 2026-05-27 183711" src="https://github.com/user-attachments/assets/ac757b17-caea-46d6-a7b6-96776b97c453" />

## 3D Rendering:
<img width="467" height="246" alt="Snímek obrazovky 2026-05-28 173509" src="https://github.com/user-attachments/assets/dd268e34-19e4-47e8-9b6b-71b9ddae2ec1" />
<img width="395" height="217" alt="Snímek obrazovky 2026-05-28 173557" src="https://github.com/user-attachments/assets/93f13bb9-b2ce-44b7-a5f0-6c390fd96e1a" />
<img width="1432" height="602" alt="Snímek obrazovky 2026-05-28 180752" src="https://github.com/user-attachments/assets/2aa714bc-59a3-48b8-8d1d-543493a67cb3" />


