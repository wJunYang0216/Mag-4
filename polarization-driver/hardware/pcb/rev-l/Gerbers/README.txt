ECE455 - Polarization Driver Rev L - Jun Yang
Low-cost isolated MOSFET transfer; external +12V / GND only.
100 x 100mm, 2 copper layers. Matching Excellon mm PTH/NPTH drills; absolute origin.
PROTOTYPE: firmware changes and bench validation required.
Initial bench timing: >=20ms all-open, >=100ms turn-on; verify every Vgs >=5V ON and <1V OFF over intended temperature.
Never enable TX and RX simultaneously; discharge coil before transfer.
Read full project RELEASE_NOTES.md. U10 still requires <=10 C/W heatsink; mechanical fit unresolved; 5V total <=250mA.
DRC/ERC zero reported issues; no hardware performance claim.
