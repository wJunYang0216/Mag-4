# Rev J - MOSFET solid-state coil transfer prototype

Replaces the G6K electromagnetic DPDT relay with four Panasonic AQZ205G AC/DC PhotoMOS switches. Each package contains a bidirectional MOSFET output. There is no energized relay coil or moving contact. The 100 x 100 mm outline, mounting holes, existing power driver, current sensor, and J1-J7 pin functions are retained. Rev I files are preserved.

This is a routed engineering prototype, not a validated magnetometer design or fabrication release. Removing the relay coil addresses that magnetic-field source; it does not prove that measurement interference has been eliminated. Firmware changes and receiver bench measurements are required before use.

## Changes and connections

| Component | Function |
| --- | --- |
| U6 | COIL_TOP to COIL_A during polarization/discharge |
| U7 | BOTTOM to COIL_B during polarization/discharge |
| U8 | COIL_A to SIG+ during receive |
| U9 | COIL_B to SIG- during receive |
| Q6, R20, R21 | Retained RX GPIO transistor driver; now drives U8/U9 LEDs |
| Q7, R26, R27 | Added independent TX_EN transistor driver for U6/U7 LEDs |
| R22-R25 | Individual 270-ohm LED current resistors |
| D4 | SMBJ33CA bidirectional clamp directly across the coil |
| K1, D3 | Mechanical relay and coil flyback diode removed |

J2 remains the external coil: pin 1 COIL_A, pin 2 COIL_B. J4 remains differential receive: pin 1 SIG+, pin 2 SIG-, pin 3 GND. Neither signal is intentionally grounded. J3 pin 3 / PB10 remains RX.

**New J8:** pin 1 TX_EN, a 3.3 V active-high GPIO input; pin 2 GND. Select an available Nucleo output and connect a separate wire. No MCU pin is assigned or silently repurposed. Existing firmware cannot operate this revision unchanged. J6/J7 remain DNP test connectors, not replacement coil connections.

## Required control sequence

| TX_EN | RX | State |
| --- | --- | --- |
| 0 | 0 | All four switches open; startup/reset state |
| 1 | 0 | Coil connected to the original driver and discharge circuit |
| 0 | 1 | Coil connected to the differential receiver |
| 1 | 1 | Forbidden: driver and receiver are connected together |

There is no hardware mutual-exclusion or POL interlock. Software must enforce both. Unlike Rev I, an unpowered board disconnects the coil from the driver. D4 provides a local energy path during accidental opening; it does not replace normal discharge control.

1. Start with POL=0, TX_EN=0, RX=0. Set output latches low before configuring the GPIOs.
2. Set TX_EN=1, RX=0. Initially allow at least 20 ms before polarization. Retain the existing Q4/Q5 control sequence.
3. Turn POL off and perform the existing discharge/damping while TX_EN remains high. Verify low coil current and residual voltage before transferring. Do not use a receive command to interrupt polarization current.
4. Set TX_EN=0. Keep RX=0 for an initial 10 ms all-open interval, then set RX=1. Initially wait at least 20 ms plus measured receiver recovery before acquisition.
5. Before the next pulse: POL=0; set RX=0; leave TX_EN=0 for the all-open interval; then set TX_EN=1 and wait for turn-on before allowing POL.

The 10/20 ms delays are conservative starting points for a bench test, not guaranteed instrument timings across temperature. Validate actual transfer and recovery; longer pauses may be needed. Do not substitute complementary outputs with simultaneous changes. Do not use PWM on these switches.

## Electrical basis and limits

AQZ205G is an isolated, normally-open AC/DC MOSFET switch, rated 100 V / 4 A at 25 C; recommended load-voltage ceiling is 80 V. Its maximum initial on resistance is 0.06 ohm, turn-on 10 ms, turn-off 3 ms, and output leakage 10 microamps. Typical output capacitance is 1240 pF, distinct from input/output isolation capacitance. The listed maximum switching rate is 0.5 cycles/s under specified rated-load conditions. Apply temperature and adjacent-mounting derating. These are selection limits, not measurements of this board. [Panasonic product specifications](https://industry.panasonic.com/global/en/products/control/relay/photomos/number/aqz205g), [selection guide](https://industry.panasonic.eu/storage/imported/industrial.panasonic.com/ac/cdn/e/control/catalog/semi_eng_selection.pdf).

The two transmit switches add up to 0.12 ohm initially at 25 C. Using the existing assumed 11.430016-ohm coil plus 0.25-ohm shunt, that changes the resistive current estimate by approximately 1%; MOSFET and wiring losses are additional. At 1.013 A, each switch dissipates approximately 0.062 W using that resistance. These estimates do not validate pulse current or hot performance.

The LED branches target roughly 13 mA each at 5 V. With a 4.75 V supply, 1.5 V LED drop, 0.3 V transistor drop, and +1% resistor tolerance, the estimate is 10.8 mA per LED. Allow roughly 30 mA additional 5 V demand for the selected pair; confirm the actual rail and switching currents. Fit 1% 270-ohm resistors.

D4 uses a 33 V stand-off bidirectional TVS. The specified clamp is 53.3 V at its rated pulse current. The assumed coil stores about 13.3 mJ at 1.013 A and 25.92669 mH. This supports evaluating D4 as an emergency path, but repeated-pulse energy, temperature, wiring overshoot, and actual clamp voltage remain untested. D4 stays connected during receive and adds leakage/capacitance. [Diodes Incorporated SMBJ33CA specifications](https://www.diodes.com/part/view/SMBJ33CA).

## Bench validation before fabrication release

- Confirm coil voltage/current and repetition rate remain within the switch envelope, including overshoot and temperature. The existing simulation peak of about 45.4 V is historical and does not validate Rev J.
- Use a resistor load first to verify GPIO polarity, all-open intervals, both signal paths, reset, and power-loss behavior. Measure LED current and switch turn-on/off.
- Then verify coil discharge and D4 pulse behavior with appropriate differential probing. Check each switch's terminal voltage, not only coil differential voltage.
- Measure receiver baseline, leakage-induced offset, loading, settling, and signal-to-noise with the actual coil and INA818. A worst-case 10-microamp leakage imbalance through 11.43 ohms corresponds to 114 microvolts; this illustrates why the relay-free circuit is not yet a proven microvolt receiver. Actual leakage at operating voltage must be measured.
- Retain INA818 input protection, valid common-mode range, bias-current returns, and receiver blanking. These remain on the external receiver board.

If leakage or capacitance fails the receiver test, a different switch topology or lower-leakage device is required. A clean DRC does not establish receiver performance.

## File validation

- Schematic and PCB pin/net audit: 189 physical pin connections agree with the intended-net map.
- Original 43 circuit components outside the replaced transfer section retain their pin/net mapping.
- Final DRC: zero violations, zero unconnected items, zero schematic parity issues.
- ERC: zero errors; one retained intentional warning for U2 VSS on -12 V.
- Custom AQZ205G symbol/footprint uses cathode 1, anode 2, bidirectional outputs 3/4. Pin positions are 0, 2.54, 12.70, 17.78 mm in top view. Input drills 0.8 mm, output drills 1.1 mm. Drawing basis: [Panasonic dimensional drawing, page 5](https://mediap.industry.panasonic.eu/assets/download-files/import/semi_eng_pwr1a_aqz20.pdf). Confirm the purchased package before assembly.
- Existing ignored KiCad checks remain listed in the reports. No physical test, updated transient simulation, firmware flash, or receiver validation was performed.

Open Polarization_Nucleo_F446RE_RevJ.kicad_pro in KiCad 10. BOM_RevJ.csv supersedes the relay BOM for this prototype. No production Gerbers are included.
