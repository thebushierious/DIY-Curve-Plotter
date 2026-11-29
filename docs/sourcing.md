# Sourcing

Applies to: v1

All parts are bought from Mouser. This page lists what needs attention when ordering.

## Parts to watch

- **Resistor networks:** the R-2R ladder (R24, four 20 kΩ in one package, and R15, two 10 kΩ) and the base-current range resistors (R16 to R19, two resistors per package) are resistor networks, not separate 0.1 % resistors. Check the tolerance and the ratio matching in the datasheet of the part number in the schematic before substituting anything.
- **0.1 % resistors:** R10, R13, R28, R55 to R57 (R57 is ½ W) and R67 to R70. Check the power rating before ordering.
- **Parts with a limited supply:** check stock and the package before ordering ADG419, OPA2277, UA7815, UA7812, UA7805, LM7915 and TL431, and keep the datasheet of any substitute.
- **Connectors:** see [hardware](hardware.md) for the part numbers, the mating parts and the heavy-duty connectors (alternative 0397000203).
- **Transformer:** 2 × 18 V toroidal; see [hardware](hardware.md) for the rating.
- **Part numbers:** every part in the schematic has a manufacturer part number in the `Mfr. No` field. The release build lists any part without one, so fill it in before a release.

## Off-board parts

Parts with a manufacturer part number that are not on a board (the mating housings and crimp terminals) are in `hardware/v1/bom/extras.csv` and are merged into the generated buying BOM. The rest (enclosure, knobs, lugs, wire, heat-shrink, sockets) are listed in [hardware](hardware.md).
