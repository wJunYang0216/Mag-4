# Rev M - PCB mounting for HSE14-384225P

Rev M integrates the selected Same Sky HSE14-384225P heatsink into the PCB. It preserves the +12V/GND-only input and Rev L isolated MOSFET transfer circuit. Rev L is preserved separately. Use the Rev M manufacturing files for this assembly.

## PCB and assembly changes

- Board is now **100 x 120mm**: outline x=20..120, y=0..120mm. The top edge moves from y20 to y0. All four original chassis mounting holes retain their coordinates.
- U10 moves to the new top strip, with its pin row at y16.90mm and centerline x90mm. C11/C12/C13/C14/R28 move below the heatsink. DNP test header J7 moves from x65 to x60 at y27mm. Its pin functions and DNP status are retained.
- The combined U10/HS1 assembly footprint has two **2.70mm plated holes** at (77.30,13.00) and (102.70,13.00)mm, **25.40mm apart**, with 4.2mm solder pads. Solder the manufacturer's tinned mounting feet to these ground pads. They are not loose NPTH mounting holes.
- U10 schematic pins 1/2/3 remain the actual regulator IN/GND/OUT leads. Pins 4/5 on the custom **assembly symbol** represent HS1's two soldered GND mounting feet; they are not extra pins on the L7805 IC. BOM HS1 is a separate purchased heatsink, included mechanically in U10's assembly footprint.
- The heatsink's full projected body envelope is x69.2..110.8, y0.5..25.5mm. The clearance audit uses an additional 0.5mm dimensional allowance on every side. No other component footprint intersects that enlarged envelope. Nearest projected footprint gaps are J7 0.545mm, H2 1.225mm, R9 1.525mm, C11/C12 1.995mm. These are conservative footprint-envelope distances, not measured prototype gaps.
- A front-layer copper keepout protects the conducting fin/base region, with a notch for the regulator leads. The plated mounting pads intentionally connect to GND on the back. The heatsink and regulator tab are GND; do not connect them to the discrete MOSFET drain tabs.

## Assembly sequence

1. Fit HS1's two tinned feet into the plated holes and seat the heatsink base at the PCB top surface. Leave the three regulator leads uncut until the assembly is aligned.
2. Apply a thin layer of suitable thermal compound between the regulator metal tab and heatsink. Both are GND; this design uses direct metal contact, with no insulating pad. An insulating pad would change alignment and thermal resistance and is not specified here.
3. Bolt U10 to HS1 using an **M3 x 8mm screw, M3 nut and suitable washer**. The nominal heatsink plate is 1.5mm thick; the TO-220 tab is about 1.3mm. Confirm normal thread engagement without excessive protrusion and tighten without distorting the regulator or sink.
4. The mounting-hole axis is **18.30mm above the PCB**, centered at x90mm. The heatsink plate's front mounting surface is y13.75mm. The regulator stands approximately 5-6mm above the PCB; do not push its plastic body down onto the board. Seat and align the bolt first, then solder the regulator leads and heatsink feet. Use factory uncut TO-220 leads; clip them after soldering.
5. Confirm no fin touches a component or non-ground conductor. The nominal heatsink height is **38.1mm**; allow at least 38.6mm above the PCB for its dimensional tolerance, plus space for airflow and the eventual enclosure. A generous enclosure allowance does not establish thermal performance.

The manufacturer STEP model confirms mounting pins x=+/-12.7mm, central plate faces +/-0.75mm from the mounting-pin line, and the bolt axis 18.3mm above its base. The KiCad TO-220 body model is raised 2.295mm to align its bolt axis; that generic model has trimmed visual leads, so factory lead length is checked against ST's 13-14mm specification instead. Manufacturer dimensional drawings govern assembly. See mechanical_verification.json and assembly_3d.png.

Sources: [Same Sky drawing, pages 1-2](https://www.sameskydevices.com/product/resource/hse14-384225p.pdf), [manufacturer STEP model](https://www.sameskydevices.com/product/resource/3dmodel/hse14-384225p), [ST L78 mechanical data](https://www.st.com/resource/en/datasheet/l78.pdf).

## Cost and validation scope

HS1 is now explicitly included in the BOM at the previously checked DigiKey estimate of $2.24. Added/changed purchases versus Rev I are about **$31.56**, excluding the M3 hardware, thermal compound, shipping, tax and fabrication. PCB fabrication may cost more because the board grew from 100x100 to 100x120mm; no fabrication quote is included. Keep the provisional total +5V load <=250mA.

DRC/ERC, schematic parity, continuous wide coil-current paths and the heatsink geometry are checked in the included reports. The manufacturer's envelope is accommodated in CAD; assembled fit, solder quality, regulator temperature under load, and receiver performance have not been physically tested. First power-up must verify the 5V rail, thermal behavior and the existing Rev L gate/timing requirements below.

---

# Rev M - lower-cost isolated MOSFET transfer prototype

Replaces Rev K's four AQZ205G integrated switches with four Vishay VOM1271T photovoltaic gate drivers and eight Infineon IRL540NPBF MOSFETs. One +12V/GND input and the 100 x 120 mm two-layer outline are retained. Rev I, J and K files are preserved. These are prototype manufacturing files; no assembled-board test is claimed.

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

**Fit a TO-220 heatsink with thermal resistance no greater than 10 C/W and use the assembly instructions above. The provisional total +5 V load budget is 250 mA, including the Nucleo, PV-driver LEDs, current amplifier, buffer, bleed resistor and any other attached loads.** Do not interpret the regulator IC's headline current rating as this board's usable output rating.

At 12 V input and 250 mA output, the basic regulator loss is (12 - 5) x 0.25 = 1.75 W, plus its own supply-current loss. With an assumed 1 C/W mounting interface, a 10 C/W heatsink and a 5 C/W junction-to-case path, about 1.9 W produces an estimated 30 C temperature rise above ambient. These are design estimates, not measured results. The bare regulator is not qualified for that full load. Check the heatsink/enclosure clearances, temperature, actual rail current, regulator case temperature and transient response on the bench. Reduce the budget if cooling or enclosure conditions require it.

L7805ACV is selected for its 5 V output tolerance. Confirm the purchased TO-220 variant and IN/GND/OUT pinout; do not substitute another three-pin regulator by appearance. Its metal tab is grounded. [ST L78 datasheet, thermal data and L7805A characteristics](https://www.st.com/resource/en/datasheet/l78.pdf).


## Verification and deliverables

The included reports contain schematic/PCB pin-net parity, back-to-back topology checks, supply pin checks, ERC/DRC results and a separate audit of continuous >=1.2mm coil-current tracks and >=0.6mm-drill vias. Small signal/sense branches remain narrow. Reported ERC/DRC settings are inherited; see ignored checks in the report. Bench and enclosure validation remain outstanding, including U10/HS1 physical assembly testing.

Open Polarization_Nucleo_F446RE_RevM.kicad_pro with KiCad 10. Use only matching Rev M Gerbers/drills for this circuit. The parts-order estimate covers added/changed purchases versus Rev I, not the whole board, and includes HS1 but excludes mounting hardware, thermal compound, shipping, tax and checkout fees. See Purchasing_RevL.md and BOM_Changes_vs_RevI.md.
