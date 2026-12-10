# Rev K - one external +12 V supply

Rev K replaces the Rev J dual-rail power interface with a two-terminal +12 V/GND input. It retains the relay-free PhotoMOS transfer circuit and the 100 x 100 mm, two-layer board. Rev J is preserved separately.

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
- The polarization MOSFETs, shunt/current amplifier, coil connector, PhotoMOS switches, TX_EN/RX controls, and floating J4 output keep their prior pin/net connections.

The ADG5412F analog operating range is now referenced to 0 V and +12 V; it cannot pass arbitrary negative analog waveforms. J6 remains a DNP legacy single-ended test output and is not a bipolar receiver output. J4 still uses the separate floating PhotoMOS path and does not pass through U2. Negative fault behavior, damping and receiver recovery still require bench verification. Changing VSS does not validate the external receiver.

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

**Fit a TO-220 heatsink with thermal resistance no greater than 10 C/W and verify its physical fit. The provisional total +5 V load budget is 250 mA, including the Nucleo, PhotoMOS LEDs, current amplifier, buffer, bleed resistor and any other attached loads.** Do not interpret the regulator IC's headline current rating as this board's usable output rating.

At 12 V input and 250 mA output, the basic regulator loss is (12 - 5) x 0.25 = 1.75 W, plus its own supply-current loss. With an assumed 1 C/W mounting interface, a 10 C/W heatsink and a 5 C/W junction-to-case path, about 1.9 W produces an estimated 30 C temperature rise above ambient. These are design estimates, not measured results. The bare regulator is not qualified for that full load. Check the heatsink/enclosure clearances, temperature, actual rail current, regulator case temperature and transient response on the bench. Reduce the budget if cooling or enclosure conditions require it.

L7805ACV is selected for its 5 V output tolerance. Confirm the purchased TO-220 variant and IN/GND/OUT pinout; do not substitute another three-pin regulator by appearance. Its metal tab is grounded. [ST L78 datasheet, thermal data and L7805A characteristics](https://www.st.com/resource/en/datasheet/l78.pdf).

## Coil and receiver operation retained from Rev J

J2 pins 1/2 connect to COIL_A/COIL_B. J4 pins 1/2/3 are SIG+/SIG-/GND. Neither receive signal is intentionally grounded. J5 remains a floating shunt-sense header and must not connect directly to a MCU ADC. J6/J7 remain DNP test connectors.

| TX_EN | RX | State |
| --- | --- | --- |
| 0 | 0 | All four PhotoMOS switches open; startup/reset state |
| 1 | 0 | Coil connected to polarization/discharge driver |
| 0 | 1 | Coil connected to floating receiver |
| 1 | 1 | Forbidden; driver and receiver are connected together |

Keep POL off during transfer. Connect the driver first, allow turn-on, then polarize. Perform discharge/damping with TX_EN still high. Only after current and residual voltage are low, turn TX_EN off, leave an all-open interval, then enable RX and wait for receiver settling. Reverse that sequence before the next pulse. Initial bench-test delays remain 10 ms all-open and at least 20 ms after enabling either pair, plus measured receiver recovery; these are not validated acquisition timings. Do not use PWM. Keep the original Q4/Q5 interlock timing in firmware.

No hardware mutual-exclusion, POL interlock, or new firmware is implemented. Power loss opens the PhotoMOS switches; the existing D4 coil-side clamp remains connected. The earlier PhotoMOS leakage/capacitance and receiver settling limitations still apply. An external INA818 receiver board's power supply, common-mode bias, protection and bias-current returns remain outside this PCB revision; this board does not supply or redesign that amplifier.

## Checks and files

- Schematic and board intended-net audit: 198 physical pin connections verified; 59 retained component pin/net maps match Rev J.
- J1 has exactly two electrical pins; U2.4 is GND; no -12 V electrical net remains.
- DRC: zero violations, zero unconnected items, zero schematic parity issues.
- ERC: zero errors and zero warnings under the retained project check configuration. Existing ignored checks are listed in the reports.
- Schematic and layout previews rendered and visually inspected.
- No assembled hardware, thermal, receiver, transient simulation or firmware test is claimed. These are engineering prototype files, not a validated product release.

Open Polarization_Nucleo_F446RE_RevK.kicad_pro in KiCad 10. The package includes the schematic, routed PCB, symbol/footprint libraries, BOM, wiring notes, preview PDFs, verification reports and Rev K Gerbers with matching drill files. Use the Rev K manufacturing files for this design; earlier Rev J Gerbers describe the previous power interface.
