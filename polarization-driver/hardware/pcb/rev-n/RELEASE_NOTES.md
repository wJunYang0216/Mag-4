# Rev N - 100 x 100mm heatsink PCB

Rev N meets the user's **100 x 100mm maximum nominal PCB outline**. The heatsink and its 0.5mm dimensional allowance stay inside the board edges; there is no intentional heatsink overhang. Rev M's 100x120mm files are superseded for this size-constrained design. Use matching Rev N Gerbers/drills only. +12V/GND input and the relay-free isolated MOSFET topology are retained.

## Placement and mounting

- PCB outline is x20..120, y20..120mm, measured from the actual Edge.Cuts endpoints: **100.00 x 100.00mm**.
- HS1 HSE14-384225P rotates 90 degrees, centered at **(103,43)mm**. Nominal projected envelope is x90.5..115.5, y22.2..63.8mm; with 0.5mm dimensional allowance it is x90..116, y21.7..64.3mm.
- Two **2.70mm finished plated holes**, 25.40mm apart, lie at **(103,30.3)** and **(103,55.7)mm**. Their 4.2mm solder pads connect to GND. Solder the heatsink's tinned feet securely.
- U10's pad row is x106.90mm. Its actual IN/GND/OUT leads (pins1/2/3) lie at y45.54/43.00/40.46mm. The custom assembly symbol's pins4/5 represent the two heatsink mounting feet, not additional IC leads.
- Mounting hole **H2 moves from (116,24) to (116,75)mm**. H1/H3/H4 retain their prior coordinates. Design the eventual enclosure/mounting around the Rev N hole positions.
- U2, R7/R8, C1/C6, J6 and the regulator passives move to clear the heatsink. Net functions are unchanged. The board retains the separate TX_EN input and existing E5V harness requirement.

## Local capacitor pocket and height restriction

C11/C12 intentionally occupy the heatsink's recessed base pocket. This preserves short bypass connections rather than routing them across the heatsink. The custom courtyard leaves that usable pocket open; it is not an unexamined component collision. No other component footprint intersects the heatsink's conservative projected envelope.

| Item | Maximum body height | Solder allowance | Maximum installed height | Calculated gap below 2.5mm minimum recess |
| --- | ---: | ---: | ---: | ---: |
| C11 Samsung CL21B334KBFNNNE | 1.35mm | 0.20mm | 1.55mm | 0.95mm |
| C12 Yageo CC0805KRX7R9BB104 | 0.95mm | 0.20mm | 1.15mm | 1.35mm |

The manufacturer's notch is 3mm nominal; 2.5mm allows its stated 0.5mm dimensional tolerance. Keep **C11/C12 installed height <=1.55mm** and use the specified low-height parts. Do not substitute a tall MLCC, leaded capacitor, or raised solder blob. These are CAD/datasheet clearances; inspect the actual first assembly for seating, PCB flatness and component clearance.

Sources: [Samsung C11 dimensions](https://product.samsungsem.com/mlcc/CL21B334KBFNNN.do), [Yageo C12 dimensions](https://yageogroup.com/download/specsheet/CC0805KRX7R9BB104), [Same Sky mechanical drawing p2](https://www.sameskydevices.com/product/resource/hse14-384225p.pdf).

## Assembly

1. Populate the SMD parts first, especially C11/C12; inspect their installed height and solder joints before covering the pocket.
2. Seat HS1's feet in its two plated holes and ensure the base rests flat without touching the capacitors. Apply a thin layer of thermal compound to U10's metal tab. Both sink and tab are GND; this version specifies direct metal contact, without an insulating pad.
3. Bolt U10 to HS1 using an M3 x 8mm screw, M3 nut and suitable washer before soldering its three uncut leads. The horizontal bolt axis is at x103/y43/z18.3mm; the regulator back face is x103.75mm. The raised regulator body must not be pressed down to the PCB.
4. Solder the regulator leads and the two ground mounting feet, then trim the regulator leads. Verify screw engagement, flat seating, capacitor clearance and electrical connections. Keep all MOSFET drain tabs electrically separate from HS1.
5. Allow for the heatsink's 38.1mm nominal height (38.6mm including its dimensional tolerance) and airflow in the eventual enclosure. Bench-test the 5V rail and regulator temperature at the intended load. The provisional total 5V load remains <=250mA.

The supplier STEP model and KiCad TO-220 body model are included for assembly review. Generic trimmed visual leads are not the purchased regulator's uncut lead length; follow ST's actual lead dimensions and align the bolt before soldering. CAD fit does not replace the first physical assembly and thermal test.

## Verification

Reports include measured 100x100mm outline, heatsink envelope and recessed-pocket height checks, schematic/PCB pin-net parity, ERC/DRC, and continuous wide coil-current paths. No assembled hardware, receiver recovery, thermal or firmware test is claimed. The BOM includes HS1; the carried-forward parts estimate remains about $31.56 before M3 hardware, thermal compound, delivery/tax and fabrication.

---

## Replacement circuit

| Branch | Isolated driver | Common-source MOSFET pair | External drain terminals |
| --- | --- | --- | --- |
| TX A | U6 | Q8 / Q9 | COIL_TOP / COIL_A |
| TX B | U7 | Q10 / Q11 | BOTTOM / COIL_B |
| RX A | U8 | Q12 / Q13 | COIL_A / SIG+ |
| RX B | U9 | Q14 / Q15 | COIL_B / SIG- |

The two N-channel MOSFETs in each branch have their sources joined. Their body diodes oppose, allowing bidirectional conduction ON and blocking in both directions OFF. A single grounded low-side MOSFET would not preserve this floating transfer function. Each VOM1271 output powers its own floating gates; it requires no second supply or isolated DC/DC converter. Its output negative is the common-source node, never GND.

VOM1271 pins: 1 LED anode, 2 cathode, 4 photovoltaic positive, 3 photovoltaic negative. The custom SOP-4 footprint follows the manufacturer's recommended 7.4 x 3.44 mm pad envelope, 2.54 mm lead pitch: 1.15 x 0.9 mm pads at x=+/-3.125 mm, y=+/-1.27 mm. This is NOT the smaller generic 1.27 mm-pitch SOP-4 footprint. [Vishay datasheet, application and package pages 4-5](https://www.vishay.com/docs/83469/vom1271.pdf).

IRL540NPBF pins: 1 gate, 2 drain, 3 source; exposed metal tab is drain. Keep all eight tabs electrically separate; do not attach them to a shared conductive heatsink. Each gate has a 100-ohm series resistor (R29/R30, R32/R33, R35/R36, R38/R39). R31/R34/R37/R40 are 10-megohm output bleeds. D5-D8 are MMSZ5242BT1G 12V gate clamps, cathode to PV+, anode to common source. R22-R25 remain 270-ohm LED resistors; Q6/Q7 retain their RX/TX LED sink functions. D4 remains directly across the coil as an emergency bidirectional clamp.

The MOSFET is rated 100V; Rds(on) maximum at 25C is 0.053 ohm at Vgs=5V, or 0.063 ohm at 4V. Four devices conduct in the complete TX coil loop. At 1A and 5V gate drive, their nominal worst-spec conduction-loss estimate is 0.212W total at 25C, excluding trace/contact losses and temperature increase. This is not a measured thermal result. [Infineon datasheet](https://www.infineon.com/assets/row/public/documents/24/49/infineon-irl540n-datasheet-en.pdf).

The photovoltaic output is weak: 6 microamps minimum short-circuit current and 7.8V minimum open-circuit voltage at 10mA LED current, specified at 25C. Open-circuit voltage does not guarantee loaded gate voltage across temperature. The two MOSFET gates, 10M resistor and clamp leakage load that output. Confirm every Vgs is at least 5V ON and below 1V OFF over the intended operating temperature before allowing a coil pulse. The datasheet's microsecond switching figures use only 200pF and do not apply to these two power MOSFET gates.

## Control sequence changes

| TX_EN | RX | State |
| --- | --- | --- |
| 0 | 0 | All four branches OFF; default/reset |
| 1 | 0 | Coil connected to power driver |
| 0 | 1 | Coil connected to floating receiver |
| 1 | 1 | Forbidden; connects driver to receiver |

Start with POL=0, TX_EN=0, RX=0. Set GPIO latches low before configuring outputs. Leave at least **20ms all-open**, then assert TX_EN and initially allow at least **100ms turn-on** before POL. Preserve existing Q4/Q5 dead time and damping controls. Turn POL off and complete discharge while TX remains connected; verify low current and residual voltage. Deassert TX_EN, wait at least 20ms all-open, assert RX, then allow at least 100ms plus measured receiver recovery before acquisition. Reverse the sequence before the next pulse. Do not use PWM or simultaneous complementary changes.

These are starting delays for bench characterization, not guaranteed acquisition timings. Measure actual turn-off, gate voltage, switching loss, residual coil voltage, off-state leakage/capacitance, and microvolt receiver recovery. Longer delays may be necessary. No hardware mutual-exclusion or POL interlock, MCU pin assignment, firmware implementation, or transient simulation is added. Existing firmware cannot be assumed compatible. Power loss turns the branches off; verify D4's energy and voltage margins with the actual coil.

J2 remains COIL_A/COIL_B. J4 remains SIG+/SIG-/GND; neither signal is intentionally grounded. J4 has moved to the lower right board edge; J2 moved above the transfer row. External receiver amplifier power, common-mode bias, input protection and bias-current returns remain outside this revision. Removing the electromagnetic relay does not prove that switching interference or magnetic sensitivity is eliminated.

## Connect the supply

| J1 pin | Connection |
| --- | --- |
| 1, square pad | Regulated +12 V input |
| 2 | GND / supply return |

J1 is now a two-position 5.08 mm terminal block. The old four-position connector and its wiring cannot be reused unchanged. No negative rail is required or generated. Do not connect -12 V anywhere on this revision. The input supply must also carry the coil current, in addition to the logic load. Input reversal and supply hot-plug protection are not added by this revision; use the correct polarity and a regulated source.

## Changes to the circuit

- U2 ADG5412F VSS pin 4 now connects to GND. Its VDD remains +12 V. The obsolete C7 negative-rail bypass and negative-rail routing are removed. This configuration is supported by the device's single-supply operating range. [Analog Devices datasheet, Power Supply Rails](https://www.analog.com/media/en/technical-documentation/data-sheets/ADG5412F_5413F.pdf).
- U10 L7805ACV generates +5 V from +12 V. A linear regulator avoids adding a switching power inductor to this measurement board.
- C11 330 nF / 25 V and C14 10 uF / 25 V bypass its input; C12 100 nF / 16 V and C13 10 uF / 16 V bypass its output. Use X7R parts and account for ceramic capacitance loss under DC bias.
- R28 910 ohms / 1% supplies a small minimum load on +5 V, even with the Nucleo disconnected.
- J3 pin 11 changes power direction: it now supplies +5 V to the Nucleo's E5V input. The Nucleo generates +3.3 V and returns it on J3 pin 10 for the existing reference and pull-up circuits. No external USB, 5 V, 3.3 V, or negative supply is needed for normal operation with the Nucleo connected and configured as below.
- The existing power driver, shunt/current amplifier, TX_EN/RX inputs, and J4 pin functions are retained. The four transfer branches are replaced as described above.

The ADG5412F analog operating range is now referenced to 0 V and +12 V; it cannot pass arbitrary negative analog waveforms. J6 remains a DNP legacy single-ended test output and is not a bipolar receiver output. J4 still uses the separate floating PV-driver path and does not pass through U2. Negative fault behavior, damping and receiver recovery still require bench verification. Changing VSS does not validate the external receiver.

## Required Nucleo harness change

**Move the wire from driver J3 pin 11 to Nucleo CN7 pin 6 (E5V). Previously it went to CN7 pin 18, the Nucleo 5 V output. Do not leave that old power connection in place.**

| Driver connection | Nucleo connection | Direction |
| --- | --- | --- |
| J3.11, +5 V | CN7-6, E5V | Driver board powers Nucleo |
| J3.10, +3.3 V | CN7-16 | Nucleo powers reference/pull-up rail |
| J3.9, GND | CN7-20 | Common return |
| J3.12, GND | CN10-20 | Additional return |

For the MB1136 NUCLEO-F446RE, select E5V with JP5 on pins 2-3 and remove JP1. Apply external power before connecting the ST-LINK USB cable for programming. Verify the actual board revision against ST's manual. Do not tie an independent 5 V supply or USB 5 V wire onto the generated rail. [ST UM1724 Rev 17, section 7.5.2](https://www.st.com/resource/en/user_manual/um1724-stm32-nucleo64-boards-mb1136-stmicroelectronics.pdf).

Other J3 signal assignments remain:

| J3 pin | Signal | MCU pin |
| --- | --- | --- |
| 1 | POL_3V3 | PA8 / D7 |
| 2 | TG_3V3 | PA9 / D8 |
| 3 | RX | PB10 / D6 |
| 4 | SH | PB4 / D5 |
| 5 | DP | PB5 / D4 |
| 6 | RESET, receiver blanking command | PA10 / D2 |
| 7 | I_ADC | PA0 / A0 |
| 8 | FF, U2 active-low fault flag | PC7 / D9 |

J8.1 remains TX_EN, driven by a separate available 3.3 V GPIO; J8.2 is GND. No specific additional MCU GPIO is assigned. This connector is not a power input.

## Regulator heat and current budget

**Fit a TO-220 heatsink with thermal resistance no greater than 10 C/W and follow the assembly instructions above. The provisional total +5 V load budget is 250 mA, including the Nucleo, PV-driver LEDs, current amplifier, buffer, bleed resistor and any other attached loads.** Do not interpret the regulator IC's headline current rating as this board's usable output rating.

At 12 V input and 250 mA output, the basic regulator loss is (12 - 5) x 0.25 = 1.75 W, plus its own supply-current loss. With an assumed 1 C/W mounting interface, a 10 C/W heatsink and a 5 C/W junction-to-case path, about 1.9 W produces an estimated 30 C temperature rise above ambient. These are design estimates, not measured results. The bare regulator is not qualified for that full load. Check the heatsink/enclosure clearances, temperature, actual rail current, regulator case temperature and transient response on the bench. Reduce the budget if cooling or enclosure conditions require it.

L7805ACV is selected for its 5 V output tolerance. Confirm the purchased TO-220 variant and IN/GND/OUT pinout; do not substitute another three-pin regulator by appearance. Its metal tab is grounded. [ST L78 datasheet, thermal data and L7805A characteristics](https://www.st.com/resource/en/datasheet/l78.pdf).


## Verification and deliverables

The included reports contain schematic/PCB pin-net parity, back-to-back topology checks, supply pin checks, ERC/DRC results and a separate audit of continuous >=1.2mm coil-current tracks and >=0.6mm-drill vias. Small signal/sense branches remain narrow. Reported ERC/DRC settings are inherited; see ignored checks in the report. Bench and enclosure validation remain outstanding, including physical U10/HS1 assembly validation.

Open Polarization_Nucleo_F446RE_RevN.kicad_pro with KiCad 10. Use only matching Rev N Gerbers/drills for this circuit. The parts-order estimate covers added/changed purchases versus Rev I, not the whole board, and includes HS1 but excludes M3 hardware, thermal compound, shipping, tax and checkout fees. See Purchasing_RevN.md and BOM_Changes_vs_RevI.md.
