# PPM first prototype PCB — revision B

Open `Prototype1.kicad_pro` in KiCad 10. The project includes the wired schematic, routed two-layer PCB, local symbol and footprint libraries, schematic PDF, BOM, previews, and Gerber/Excellon files in `fabrication`.

Signal path: external coil → INA849 preamplifier → discrete NE5532 state-variable filter, BP output → AC-coupled NE5532 amplifier. HP and LP are internal feedback signals; no all-pass, notch-subtraction, PLL, AGC, or MFB stages are fitted. The circuit follows `First_Prototype_NE5532/01_First_Prototype_FID.asc`. The external coil's 12.8 ohm resistance and 19.65 mH inductance are not components mounted on this board.

## Mechanical and assembly assumptions

- Board: 92 × 65 mm, two copper layers, nominal 1.6 mm thickness. Four 3.2 mm mounting holes; centers are 4/86 mm from the left edge and 4/61 mm from the top edge.
- The supplied dual-gang Bourns potentiometer is **panel mounted and wired to J4/J5**, not soldered directly onto this PCB. Keep those six wires short and away from the coil input. Its mounting hardware/enclosure is not included.
- INA849DR and both NE5532D8R2G devices use SOIC-8 footprints. This board does not accept DIP NE5532P packages.
- C1/C2 use the supplied KEMET 1 nF film part: 5 mm lead pitch, 7.2 × 4.5 mm body. Local libraries contain the selected footprints.
- Additional parts are required: the BOM specifies 0805 resistors, 0805 bypass capacitors, 1210 coupling/bulk capacitors, a Bourns 3296W 10 kΩ Q trimmer, and Phoenix MKDS 1,5 series 5.08 mm terminal blocks. Blank manufacturer-part fields are selection specifications, not a complete purchasing list. Verify the actual purchased parts against these footprints before ordering boards.
- Use nonpolar 10 µF, 25 V minimum X7R parts at C3/C4/C11/C12. Check effective capacitance under DC bias for the selected part, especially the supply bulk capacitors. C5–C10 are 100 nF, 50 V X7R. Precision thin-film resistors are preferred; R4–R7 are 50 kΩ, 0.1%.

## Connections

Use connector pad numbers, rather than guessing orientation from a photograph.

| Connector | Pin 1 | Pin 2 | Pin 3 |
|---|---|---|---|
| J1 coil/sensing input | COIL_P / Sig+ | COIL_N / Sig− | — |
| J2 supply | +10 V | sensing GND | −10 V |
| J3 output | amplified analog OUT | sensing GND | — |
| J4 frequency gang A | pot terminal 1 (HP) | terminal 2, wiper (INT1) | terminal 3 (INT1) |
| J5 frequency gang B | pot terminal 1 (BP) | terminal 2, wiper (INT2) | terminal 3 (INT2) |

J4/J5 pins 2 and 3 are tied on the board. Verify the wiper terminal with a meter and wire both gangs in the same direction. There are **no fixed series resistors** in either frequency-control path. Avoid the near-zero-resistance end of travel during operation; the usable upper frequency is limited by the real op-amps.

TP1 = INA output/VIN; TP2 = filter BP; TP3 = amplified OUT; TP4 = sensing GND. R1/R2 provide the coil-input bias returns to sensing GND.

This board has no polarization-switch transient protection. J1 is for the isolated sensing contacts, not the polarization-current path. A polarization-ground connection is not added by this design. Actual isolation depends on the external switches, supplies, instruments and wiring; connecting an earth-referenced instrument can establish a ground connection.

## Settings and differences from the ideal reference

With matched 1 nF capacitors and equal frequency-pot resistance RF:

`f0 = 1/(2*pi*RF*1nF)`

Set each gang near 70.112 kΩ for 2270 Hz. The nominal Q relationship is:

`Q = 1 + 25k/(820 + RV1)`

Set the effective RV1 resistance near 495.79 Ω for Q = 20; ideal bandwidth is 113.5 Hz. These are calibration starting points. Pot tracking, capacitor/resistor tolerances and finite op-amp bandwidth change the measured result. The 10 kΩ Q trimmer gives a nominal Q range of approximately 3.31–31.49. Retuning Q is needed if the four 50 kΩ resistors are changed to 51 kΩ.

R3 is a standard 60.4 Ω part rather than the simulation's ideal 60.606 Ω. INA gain is nominally `1 + 6000/60.4 = 100.34`. The BP peak gain is nominally unity in this topology. Final amplifier midband gain is `1 + 360k/1k = 361`; its DC gain tends to unity because of C4. C3 blocks preceding-stage DC. The nominal simulation input was 2 µV peak, so this circuit is not configured to produce 3.5 V peak from that input.

## Validation and limitations

KiCad 10.0.6 reports zero ERC violations, zero reported PCB DRC violations, zero unconnected items and zero schematic-parity issues. Reports are included. The DRC report also lists disabled check categories; these include missing courtyard, track endpoint centering on vias, tuning profile geometry, footprint filters and footprint component-type checks. Electrical clearance and connectivity checks were run. Traces are 0.25 mm; vias are 0.70/0.35 mm; configured minimum copper clearance is 0.20 mm. The bottom ground zone is filled. The PDF and native KiCad board rendering were visually inspected.

These checks verify CAD consistency, not hardware performance. The original reference simulation disabled NE5532 offset/bias terms and used an approximate op-amp model. Real input bias, offset, gain-bandwidth, component noise and pot wiring will affect the result. The 1 MΩ input bias resistors and high final-stage gain are preserved from the reference rather than optimized here. Bench-check DC operating points, filter tuning and output headroom with regulated current-limited ±10 V supplies and a small test signal before connecting the polarization assembly. Confirm connector and enclosure mechanics and finalize unselected BOM parts before fabrication. No hardware has been fabricated or tested.

## Part references

- [TI INA849 datasheet](https://www.ti.com/lit/ds/symlink/ina849.pdf): physical pin assignments and gain equation.
- [onsemi NE5532 datasheet](https://www.onsemi.com/pdf/datasheet/ne5532-d.pdf): SOIC-8 pin assignments and electrical limits.
- [Bourns PDB18 datasheet](https://www.bourns.com/docs/Product-Datasheets/PDB18.pdf): supplied PDB182-K415K-104B3 dual potentiometer.
- [KEMET PFR datasheet](https://yageogroup.com/content/datasheet/asset/file/KEM_F3036_PFR): supplied PFR5102F100J11L4BULK film capacitors.
- [TI UAF42 datasheet](https://www.ti.com/lit/ds/symlink/uaf42.pdf): underlying SVF architecture; no UAF42 IC is used on this board.


## Revision B — 2026-11-02

Rev A is preserved in the adjacent Prototype1_PCB folder. Open this folder's Prototype1.kicad_pro to work with Rev B. Electrical values, footprints and connector pin assignments are unchanged.

- Replaced square track bends with diagonal routing and chamfers. An endpoint-geometry audit found zero remaining 90-degree bends at degree-two track junctions. Branch/T junctions and component-pad boundaries are not counted as bends.
- Coil signals are routed as a geometrically balanced analog differential pair on the top layer. Each connector-to-INA input route is 15.159073 mm by copper centerline, with zero vias. Traces are 0.25 mm wide and the parallel central section has a 0.25 mm edge gap; mirrored fanouts accommodate the 5.08 mm connector pitch and separated INA pins. A Coil_Input net class records the routing width/gap. No controlled differential impedance is specified or claimed for this low-frequency analog input.
- R1/R2 remain 1 MΩ bias-return resistors. They are placed symmetrically about the INA input pair, with equal-length branches to the input traces and ground-plane connections. Resistor tolerances and physical parasitics still affect real common-mode rejection; equal copper lengths do not guarantee a particular CMRR.
- R3 is rotated 180 degrees relative to Rev A and moved beside RG pins 2 and 3. Pad 1 faces RG_N and pad 2 faces RG_P. Both routes are 2.339944 mm long, on the top layer, without crossing or vias. Its 60.4 Ω value is unchanged.
- C5–C10, the six 100 nF bypass capacitors, are placed immediately outside the corresponding IC supply pins. Each pin-to-capacitor route is approximately 1.951312 mm including pad-center routing; nearby vias connect the capacitor ground pads to the bottom ground plane. Both positive and negative rails are bypassed at each package.
- C11/C12, the 10 µF bulk capacitors, are aligned near the J2 power-entry connector, just beyond its physical body/courtyard. Bulk capacitance at the connector and local IC bypassing serve complementary purposes.
- The circuit's gain, Q and nominal frequency settings are unchanged. This revision has not been fabricated or bench tested.

Final KiCad ERC: 0 violations. Final DRC: 0 reported violations, 0 unconnected items, 0 schematic-parity issues. Layout measurements are in layout_metrics.json. Fabrication files and previews were regenerated from Rev B. Use the separate PTH and NPTH drill files in fabrication; they supersede Rev A exports.

The input symmetry, RG placement and local 100 nF bypassing follow the [INA849 layout guidance, section 11](https://www.ti.com/lit/ds/symlink/ina849.pdf). The included input_layout_detail.png is a copper geometry illustration (not a schematic); the bottom ground pour and via markers are omitted from that illustration for clarity. board_preview.png is rendered directly by KiCad.
