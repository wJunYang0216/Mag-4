# Rev M - lower-cost purchases versus Rev I

Checked November 17, 2026. USD parts-only public web estimates; no order placed. The list covers one PCB's added/changed parts compared with Rev I, excluding unchanged parts, removed parts, mounting hardware/thermal compound, shipping, tax and any checkout fees/tariffs. Recheck the delivered carts before ordering. Prior Rev L electronics estimate was $29.32; adding HS1 makes this about **$31.56** before mounting hardware/thermal compound. Unchanged-line prices are carried forward from the earlier same-day comparison.

## Selected order

| References | Need | Order | Manufacturer part | Supplier / order link | Unit USD | Line USD | Specification / reason |
| --- | ---: | ---: | --- | --- | ---: | ---: | --- |
| Q8-Q15 | 8 | 10 | Infineon IRL540NPBF | [Newark 63J7809](https://www.newark.com/infineon/irl540npbf/mosfet-n-tube-50/dp/63J7809) | 1.330 | 13.30 | 100V logic-level N-MOSFET, TO-220; buy ten for lower total, two spares |
| U6-U9 | 4 | 4 | Vishay VOM1271T | [Newark 45W6889](https://www.newark.com/vishay/vom1271t/optocoupler-1-ch-sop-4pins/dp/45W6889) | 1.880 | 7.52 | Photovoltaic floating MOSFET driver; custom SOP-4 footprint |
| R29,R30,R32,R33,R35,R36,R38,R39 | 8 | 25 | Yageo RC0805FR-07100RL | [Newark 98K7775](https://www.newark.com/yageo/rc0805fr-07100rl/res-100r-1-0-125w-0805-thick-film/dp/98K7775) | 0.022 | 0.55 | 100 ohm, 1%, 0805; 17 spares, cheaper than eight at $0.101 |
| R31,R34,R37,R40 | 4 | 10 | Yageo RC0805FR-0710ML | [Newark 98K7780](https://www.newark.com/yageo/rc0805fr-0710ml/res-thick-film-10m-1-0-125w-0805/dp/98K7780) | 0.022 | 0.22 | 10Mohm, 1%, 0805; minimum ten, six spares |
| D5-D8 | 4 | 4 | onsemi MMSZ5242BT1G | [DigiKey MMSZ5242BT1GOSCT-ND](https://www.digikey.com/en/products/detail/onsemi/MMSZ5242BT1G/919759) | 0.170 | 0.68 | 12V low-leakage gate clamp; SOD-123 |
| HS1 | 1 | 1 | Same Sky HSE14-384225P | [DigiKey 2223-HSE14-384225P-ND](https://www.digikey.com/en/products/detail/same-sky-formerly-cui-devices/HSE14-384225P/26460932) | 2.24 | 2.24 | Selected TO-220 heatsink; fitted Rev M assembly footprint |
| U10 | 1 | 1 | ST L7805ACV | [DigiKey 497-1441-5-ND](https://www.digikey.com/en/products/detail/stmicroelectronics/L7805ACV/585962) | 1.22 | 1.22 | TO-220; exact regulator in Rev K |
| Q7 | 1 | 1 | Diotec 2N3904 | [DigiKey 5245-2N3904CT-ND](https://www.digikey.com/en/products/detail/dcomponents/2N3904/13575042) | 0.21 | 0.21 | TO-92, E-B-C pins 1-2-3 |
| D4 | 1 | 1 | SMC Diode Solutions SMBJ33CA | [DigiKey 1655-SMBJ33CACT-ND](https://www.digikey.com/en/products/detail/smc-diode-solutions/SMBJ33CA/6022720) | 0.43 | 0.43 | SMB, bidirectional, 33 V stand-off, 600 W |
| C10, C12 | 2 | 2 | Yageo CC0805KRX7R9BB104 | [Newark 68R4910](https://www.newark.com/yageo/cc0805krx7r9bb104/cap-mlcc-smd-0-1uf-50v-x7r/dp/68R4910) | 0.113 | 0.23 | 100 nF, X7R, 50 V, 0805 |
| C11 | 1 | 1 | Samsung CL21B334KBFNNNE | [DigiKey 1276-1123-1-ND](https://www.digikey.com/en/products/detail/samsung-electro-mechanics/CL21B334KBFNNNE/3889209) | 0.11 | 0.11 | 330 nF, X7R, 50 V, 0805 |
| C13 | 1 | 1 | Yageo CC0805MKX7R7BB106 | [Newark 29AM6494](https://www.newark.com/yageo/cc0805mkx7r7bb106/cap-mlcc-smd-10uf-16v-x7r/dp/29AM6494) | 0.809 | 0.81 | 10 uF, X7R, 16 V, +/-20%, 0805 |
| C14 | 1 | 1 | KEMET C1206C106K3RACTU | [Newark 07W3958](https://www.newark.com/kemet/c1206c106k3ractu/cap-10-f-25v-10-x7r-1206/dp/07W3958) | 1.72 | 1.72 | 10 uF, X7R, 25 V, +/-10%, 1206 |
| J1 | 1 | 1 | Phoenix Contact 1715721 | [Newark 71C4095](https://www.newark.com/phoenix-contact/1715721/terminal-block-wire-to-brd-2pos/dp/71C4095) | 1.31 | 1.31 | MKDS 1,5/2-5,08; two-position horizontal terminal block |
| J8 | 1 | 1 | Wurth 61300211121 | [DigiKey 732-5315-ND](https://www.digikey.com/en/products/detail/w%C3%BCrth-elektronik/61300211121/4846823) | 0.13 | 0.13 | 1x02 male header, 2.54 mm pitch, straight |
| R22-R25 | 4 | 10 | Yageo RC0805FR-07270RL | [DigiKey 311-270CRCT-ND](https://www.digikey.com/en/products/detail/yageo/RC0805FR-07270RL/727783) | 0.038 | 0.38 | 270 ohms, 1%, 0.125 W, 0805; six spares |
| R20, R26 | 2 | 2 | Yageo RC0805FR-071KL | [DigiKey 311-1.00KCRCT-ND](https://www.digikey.com/en/products/detail/yageo/RC0805FR-071KL/727444) | 0.10 | 0.20 | 1 kohm, 1%, 0.125 W, 0805 |
| R21, R27 | 2 | 2 | Yageo RC0805FR-07100KL | [DigiKey 311-100KCRCT-ND](https://www.digikey.com/en/products/detail/yageo/RC0805FR-07100KL/727544) | 0.10 | 0.20 | 100 kohms, 1%, 0.125 W, 0805 |
| R28 | 1 | 1 | Yageo RC0805FR-07910RL | [DigiKey 311-910CRCT-ND](https://www.digikey.com/en/products/detail/yageo/RC0805FR-07910RL/728203) | 0.10 | 0.10 | 910 ohms, 1%, 0.125 W, 0805 |

The replacement switching section order is **$22.27**, versus $76.84 for four AQZ205G switches. Other added/changed purchases total about $7.05; combined unrounded estimate $29.315 rounds to $29.32 (individual line rounding can differ by one cent). Newark about $25.66; DigiKey about $5.90. Adding HS1 at $2.24 gives $31.555, rounded to **$31.56**, before hardware and thermal compound. Do not buy AQZ205G for Rev M.

## Supplier comparison for new parts

All selected new items showed stock. IRL540NPBF Newark: one $2.20, ten $1.33 each; ordering ten costs $13.30 instead of eight at $17.60. [DigiKey](https://www.digikey.com/en/products/detail/infineon-technologies/IRL540NPBF/812000) lists one at $2.47 and ten at $1.578 each ($15.78), so Newark is cheaper for this order. VOM1271T DigiKey: $2.08 each ($8.32 for four), versus Newark $1.88 ($7.52 for four). 100-ohm RC0805FR-07100RL DigiKey: ten $0.38 but out of stock (expected December 22); Newark is the verified stocked choice. 10Mohm DigiKey: ten $0.38 versus Newark ten $0.22. Zener DigiKey: four at $0.17 = $0.68 versus Newark 58M9232 at $0.177 = about $0.71. These are displayed small-order comparisons, not a claim of a worldwide minimum. Use ordinary cut tape, avoiding re-reel fees.

The U10/HS1 mounting geometry is integrated in Rev M. Also obtain one M3 x 8mm screw, one M3 nut, one suitable washer and a small amount of thermal compound; their prices are not included. Estimate includes the heatsink itself. Check delivered prices before ordering. PCB fabrication is separate and the larger 100x120mm outline can change its price.
