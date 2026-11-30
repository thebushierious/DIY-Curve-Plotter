# Assembly

> **Not built or tested yet.** This design has not been built or tested. The schematics, component values, part choices, procedures and numbers in this repository are untested and may contain errors. Do not rely on them until a build has been tested and the results are recorded here.

Applies to: v1

The order is chosen so each board is tested on its own before it is connected to the others. Read [SAFETY.md](../SAFETY.md) first, and do the checks in [bring-up](bring-up.md) after each stage.

## Before starting

- The BOM from the latest release (`bom-buy.csv`) and the other off-board parts from [hardware](hardware.md).
- A temperature-controlled soldering iron, flux, isopropyl alcohol and a brush, a multimeter and a scope.
- ESD precautions for the ADG419 switches and the CD40106B and CD4520 ICs.
- Read part values from the schematic and the BOM. Keep the 0.1 % resistors and the resistor networks apart from the other resistors; their orientation (pin 1) matters.

## Order

1. **Power Supply Board.** Diodes first, then connectors, capacitors (check the polarity of the 2200 µF capacitors), the regulators with their heatsinks, and the polyfuses F1 to F3. Test it alone with a bench supply, or with the transformer through a dim bulb tester (TP2, TP3, TP4, TP5, TP6, TP12).
2. **Logic Board.** Resistors and resistor networks, diodes, IC sockets, trimmers (all set to mid-position), capacitors, relays and connectors, and the output transistors with their heatsinks. Insert the ICs last, after the supply voltages on the sockets are checked.
3. **DUT Board.** The ZIF socket and the banana jacks.
4. **Clean every board** with isopropyl alcohol and a brush, and let it dry. This matters most for the base path on the 1 µA range, where flux residue creates leakage.
5. **Mechanics.** Print the standoffs and mount the boards (see [hardware](hardware.md)), then the front panel with the switches, jacks, LEDs and the BNC connectors, with the labels from [front-panel.md](front-panel.md).
6. **Wiring.** The board-to-board connectors (J2 and J5, J6 and J7), the front-panel wiring and then the mains side: the inlet with switch and fuse, earth bonding to the case, and the transformer. The mains wiring is done with the unit unplugged, with insulated crimp terminals and heat-shrink.
7. **Bring-up** and [calibration](calibration.md).

## Checks

- Polarity of electrolytic capacitors, diodes, LEDs and the regulators (the LM7915 has a different pinout from the 78xx).
- SW3 and SW11 are the non-shorting type (C&K A20405RNZQ and A20305RNZQ).
- Nothing on the front panel is connected to the mains, and every metal panel has continuity to the earth pin.
