# Polarization Driver

Polarization coil driver for the Mag-4 magnetometer.

This folder contains the polarization coil driver design. The driver powers the coil, discharges it, and switches it to the receiver for measurement. It connects to a NUCLEO-F446RE.

## Files

- [Latest PCB design - Rev N heatsink prototype](hardware/pcb/rev-n/): 100 x 100mm PCB with rotated HSE14-384225P, plated ground solder feet, height-qualified C11/C12 pocket and relocated H2. Includes assembly notes, updated BOM, Gerbers, reports and 3D model. [Download the Rev N package](hardware/pcb/rev-n.zip).
- [Rev M larger heatsink board](hardware/pcb/rev-m/): preserved 100 x 120mm revision; superseded by Rev N for the 100x100mm limit.
- [Rev L low-cost MOSFET board](hardware/pcb/rev-l/): preserved earlier 100 x 100mm board without a fitted heatsink footprint.
- [Rev K PhotoMOS board](hardware/pcb/rev-k/): preserved earlier single-supply design with AQZ205G switches.
- [Rev J relay-free board](hardware/pcb/rev-j/): preserved design with the earlier power interface.
- [Rev I relay board](hardware/pcb/rev-i/): preserved KiCad files and original manufacturing package.
- [Previous KiCad versions](hardware/pcb/previous-versions/): early AWG19 designs, Rev D through Rev H, and the draft relay adapter.
- [LTspice — Rev G](simulation/ltspice/rev-g/): simulation files, results, and Python analysis script.
- [Firmware](firmware/): still to be added.

Open the `.kicad_pro` files in KiCad 10. Keep the included symbols and footprints with each project. For simulation, open the `.asc` file in LTspice.

Rev N uses one external regulated +12 V supply. J1 has two terminals: pin 1 +12 V and pin 2 GND. The board supplies 5 V to the Nucleo through J3.11, now wired to CN7-6 E5V; the Nucleo returns the 3.3 V reference on J3.10. See the [Rev N wiring, timing and assembly requirements](hardware/pcb/rev-n/RELEASE_NOTES.md) before connecting the old harness. The board is 100 x 100 mm with a fitted heatsink assembly; transfer uses four isolated gate drivers and eight MOSFETs. Initial bench timing is 20 ms all-open and 100 ms turn-on, pending measurement. Thermal behavior, leakage, recovery, and firmware timing remain to be bench validated; the Rev G simulation does not validate Rev N.

![Rev N heatsink assembly](hardware/pcb/rev-n/assembly_3d.png)
