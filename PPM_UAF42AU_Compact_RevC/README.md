# PPM UAF42AU - direct-mount potentiometer PCB, compact Rev C layout

Open Prototype1.kicad_pro in KiCad 10. This is a separate project based on the schematic supplied on 2026-11-16. The original project in the College folder was not edited.

## Rev C changes from the direct-mount Rev B board
- Board width reduced from 92mm to 70mm; height remains 65mm. Area reduction: 23.9%.
- J3 moved from (105,49)mm to (83,60)mm; C3, R9 and TP3 moved closer to the UAF42 output. The right mounting holes moved inward to x=84mm.
- Routed output copper from UAF42 pin 7 to C3, plus C3 to J3, reduced from 55.1517mm to 33.6929mm (38.9%). This excludes the physical capacitor body; the footprint itself is unchanged. C3-to-J3 alone fell from 34.3951mm to 13.8387mm.
- The original board already had 14 ground vias. Added 26 stitching vias to connect the new top ground pour to the bottom ground pour around the perimeter and near the analog stages/output. The resulting 40 ground vias have 0.35mm drills and 0.70mm copper diameters.
- INA REF pin 6 has a solid local connection to the top ground pour in addition to its short trace/local via to bottom ground. UAF42 grounded NC pin 2 also uses solid connection to avoid a single-spoke thermal relief. Other pads retain their normal thermal reliefs for assembly.
- The coil input pair still has zero vias; its path lengths and the INA gain-resistor path lengths remain matched. Signal vias elsewhere are retained only where needed for routing.
- Electrical topology, values, 1206 footprints and the direct-mount potentiometer geometry are unchanged from the previous revision. There is no added ground-isolation resistor/ferrite or separate ground net.

Shorter routing and better ground continuity are layout improvements; they are not measured guarantees of lower noise or improved CMRR. No field-solver or bench EMI measurements were performed. Ground stitches are not a complete electromagnetic shield. Keep external coil wiring twisted and keep high-current switching/polarization returns out of the sensing-board ground path.

TI INA849 layout guidance (sections 11.1-11.2): https://www.ti.com/lit/ds/symlink/ina849.pdf
It recommends short, symmetrical input paths, local bypass capacitors, low-impedance REF grounding, and ground pours around the inputs.

revision_comparison.json contains before/after path lengths and via counts; stitching_vias.json lists all 26 added via coordinates. The latest ERC/DRC reports have zero reported violations and no schematic-parity/unconnected items.

## What is included
- Routed, two-copper-layer PCB, 70 x 65 mm outline; nominal 1.6 mm thickness.
- All fixed resistors and capacitors use 1206 footprints, including the 5.1 ohm INA gain resistor.
- INA849 -> C1 coupling -> UAF42 unity-peak BP -> C2 coupling -> UAF42 auxiliary amplifier -> C3 coupling -> output. This follows the supplied updated schematic, not the older NE5532 amplifier version.
- One directly mounted Bourns PDB182-K415K-104B3 dual-gang frequency pot, now RV2 (schematic units A and B), replacing the two separate gang connectors J4/J5.
- 2M input-bias resistors, 5.1 ohm INA gain resistor, 820 ohm + 10k Q adjustment retained.
- R4 remains TBD; C1-C3 retain the user's 10-15nF range. Other shown values are preserved but are not assumed final. No substitute values were chosen to force a final gain.
- Local custom footprint and UAF42 symbol are bundled.

## Direct-mount potentiometer
The custom footprint follows the Bourns PDB18 datasheet, page 3, PDB182-K dual-gang drawing:
https://www.bourns.com/docs/product-datasheets/PDB18.pdf

Viewed from above the PCB, with the shaft toward the upper board edge:

    shaft points outward / upward
        1   2   3    front gang A (R1 in Bourns drawing)
        4   5   6    rear gang B (R2 in Bourns drawing)

Terminal pitch = 5.00 mm; row spacing = 5.00 mm. Six 1.50 mm plated holes with 2.50 mm pads accommodate the drawing's nominal 1.0 x 0.5 mm terminals. Body projection is shown on silkscreen; the shaft and bushing are shown on Dwgs.User. The pot has no fabricated 3D body model, so the render shows its six pads and outline.

Connections: 1=HP, 2/3=frequency adjustment 1; 4=BP, 5/6=frequency adjustment 2. Wiper/end ties are routed on the PCB. No fixed resistor was added to either frequency-control leg.

Print PCB_Fit_Check_1to1.pdf using Actual size / 100%, not Fit to page. Confirm 5 mm hole-center spacing with a ruler and place your actual potentiometer on the print before ordering the PCB. This is a datasheet-derived footprint, not a physically verified fit. Provide panel/bushing support if the knob will be operated repeatedly; avoid relying solely on the solder joints for mechanical loads.

## Schematic corrections made while preparing the layout
1. Output test point TP3 was on an isolated OUT label. It now connects to Vout_AC_Coupled, the same signal as J3 pin 1.
2. J3 had a TSOP-5 IC footprint. It now uses a 2-position 5.08mm Phoenix MKDS terminal-block footprint.
3. J4/J5 became two units of RV2 with one six-pad physical footprint. Circuit connections are equivalent.
4. The supplied UAF42 symbol's unspecified electrical pin types were corrected in a bundled local symbol so ERC can check it meaningfully. Pin 3 is VIN through the internal 50k; pin 4 is the Q-control junction. This incorporates the earlier IN2/IN3 correction.
5. Stale notes about gain 361 and the previous capacitor values were replaced with the actual current expressions and pending selections.

Input polarity is preserved exactly from the supplied schematic: J1 pin 1 / COIL_P feeds INA pin 1 (IN-), and J1 pin 2 / COIL_N feeds INA pin 4 (IN+). This differs from the older board's polarity. It changes phase/polarity, not the gain magnitude. Verify that this is the polarity you want before freezing the design.

## Layout / verification
- Coil input paths: 16.2733 mm each, no vias; 0.25 mm width / 0.25 mm central gap.
- Gain-resistor paths: 3.0678 mm each. The 1206 part is placed immediately next to the INA input side.
- Local supply capacitor paths: approximately 2.13-3.56 mm from supply pin to capacitor pad.
- Top and bottom sensing-ground pours, tied together by 26 additional ground-stitching vias. Existing 14 local ground vias are retained (40 ground vias total). All GND connections remain one sensing-board net.
- No degree-two 90-degree trace bends after chamfering; T junctions are not counted as bends.
- ERC: zero reported errors/warnings. DRC: zero reported violations, zero unrouted items, zero schematic-parity issues. Report JSON files include the enabled/ignored categories.
- A separate connectivity audit compared the new netlist with the supplied schematic, allowing only the TP3 repair and J4/J5-to-RV2 consolidation. All other electrical connections match.
- Every fixed resistor/capacitor footprint and all six potentiometer pad coordinates were checked programmatically. See validation.json and layout_metrics.json.

## Pending before assembly
R4 sets final noninverting gain: 1 + R4/R5, with R5 currently 1k. Select its value before assembly; do not operate the auxiliary amplifier with its feedback resistor omitted. C1-C3, each with a 106k bias/load resistor, have approximate individual high-pass corners of 150 Hz at 10nF or 100 Hz at 15nF for low source impedance and a high-impedance downstream load. Exact component ordering codes and final values remain to be chosen.

This is an initial routed layout, not a bench-validated circuit. The previously reported clipping has not been diagnosed or claimed fixed by this PCB. No analog simulation was performed in this task. Fabrication outputs are supplied for review; finalize values, footprint fit and connector polarity before ordering/assembly. There is no added polarization-transient protection.

## Files
Prototype1.kicad_pro / .kicad_sch / .kicad_pcb: native project.
Prototype1.pretty, Prototype1.kicad_sym and library tables: custom/local libraries.
Schematic.pdf: updated schematic.
board_preview.png: placement preview.
Copper_Layout.pdf: two-page copper-layer layout at 2x scale (not a fit template).
PCB_Fit_Check_1to1.pdf: print at actual size for mechanical checking.
BOM.csv: values, footprints and pending selections.
fabrication/: Gerbers, plated/nonplated drill files and drill maps.
