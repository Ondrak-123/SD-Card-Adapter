# SD Card Adapter
--- 
## Current build:
- **Board does not currently work, all the changes of the mistakes I found are corrected, here is the build, including a video in repo:**
  <img width="4080" height="3072" alt="7539" src="https://github.com/user-attachments/assets/67829235-933e-4877-b7fb-a396ecdbc6cf" />
<img width="4080" height="3072" alt="7538" src="https://github.com/user-attachments/assets/28d052cc-61ea-485e-aa9d-9d7361820129" />


## Introduction
**- This is an SD + micro SD card to USB A adapter, that supports USB 2.0.**
- I made this so I can use SD and micro SD cards on my PC that does not support them! I saw some adapters online and just though to myself why not build one?!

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
<img width="1161" height="355" alt="Snímek obrazovky 2026-11-28 162719" src="https://github.com/user-attachments/assets/e58f004e-f7ef-4bbe-901d-5f644aacf8ea" />
<img width="1180" height="385" alt="Snímek obrazovky 2026-11-28 162711" src="https://github.com/user-attachments/assets/a8724e57-be0d-43ab-b780-31df53b1f059" />


## 3D Rendering:
<img width="467" height="246" alt="Snímek obrazovky 2026-05-28 173509" src="https://github.com/user-attachments/assets/dd268e34-19e4-47e8-9b6b-71b9ddae2ec1" />
<img width="395" height="217" alt="Snímek obrazovky 2026-05-28 173557" src="https://github.com/user-attachments/assets/93f13bb9-b2ce-44b7-a5f0-6c390fd96e1a" />
<img width="1432" height="602" alt="Snímek obrazovky 2026-05-28 180752" src="https://github.com/user-attachments/assets/2aa714bc-59a3-48b8-8d1d-543493a67cb3" />


