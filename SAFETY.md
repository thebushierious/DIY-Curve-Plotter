# Safety

> **Not built or tested yet.** This design has not been built or tested. The schematics, component values, part choices, procedures and numbers in this repository are untested and may contain errors. Do not rely on them until a build has been tested and the results are recorded here.

**Hazard: this project contains mains voltage (230 V AC) at the IEC inlet, fuse and transformer primary. It can kill. Everything after the transformer (±15 V, 12 V, 5 V) is low voltage.**

## Required protection

- **Mains switch and fuse (primary):** the mains switch is built into the IEC C14 inlet together with the fuse holder. Check that the switch breaks the live wire (ideally both wires). The fuse is slow-blow (T), 250 V AC. Never use a larger fuse than the table gives.

  | Transformer | Fuse |
  |---|---|
  | 15 VA | T 160 mA |
  | 30 VA | T 250 mA |
  | 50 VA | T 400 mA (about twice the rated primary current of 0.22 A, the same ratio as the other two) |

  Check the transformer datasheet for its own fuse recommendation and use the smaller value.
- **Transformer:** toroidal, 2 × 18 V secondary, with a mains-rated, insulated primary. 30 VA or 50 VA is recommended; 15 VA is marginal (see [hardware](docs/hardware.md)).
- **Earthing:** the metal enclosure is bonded to the protective earth pin of the IEC inlet with a ring lug and star washer. Check continuity (inlet earth pin to every metal panel, under 0.1 Ω) before first power.
- **Insulation:** mains-rated wire (0.75 mm², 300/500 V) for the primary. Insulated crimp terminals with heat-shrink over every mains connection. Strain relief on all mains wiring. Keep primary wiring away from the low-voltage boards.
- **Enclosure:** the case stays closed whenever it is plugged in. Nothing on the front panel is connected to the mains.
- **Secondary protection:** F1–F3 are 500 mA hold polyfuses on the regulator outputs (+15 V, −15 V, 12 V). The circuit draws well under 0.3 A per rail; a polyfuse trips at roughly twice its hold current, so it limits a fault, but the regulators' own current limit and the mains-side T fuse remain the main protection. A polyfuse is not a safe disconnect: after a trip, unplug the unit and find the cause. The unregulated side (bridge and reservoir capacitors) has no secondary fuse; with a 50 VA transformer a fault there is limited only by the transformer and the mains fuse.

## Earthing the case

A metal case is connected to protective earth (PE) with its own short wire from the IEC inlet earth pin to a dedicated earth stud on the case, using a ring terminal, a toothed washer and bare metal (scrape the paint or anodising under it). Do not rely on the transformer mounting bolt for earth. A toroid's central bolt must not form a closed loop through the core: insulate it from the core with rubber or fibre pads on both sides and connect it to the case at one point only, otherwise it acts as a shorted turn and overheats. Check the earth continuity from the inlet to every metal panel (below 0.1 Ω) before the first power-up. Panel BNC jacks whose shells touch the case tie the circuit ground to PE; decide where the circuit ground meets PE (one point) and use insulated BNC jacks otherwise.

## Inrush current

See [caveats](docs/caveats.md). Use a slow-blow (T) mains fuse and start with a dim bulb tester.

## What never to do

- Never work on the mains side with the unit plugged in. Unplug it first, then wait for the 2200 µF reservoir capacitors to discharge.
- Never bypass, jumper or up-rate the fuse.
- Never run the unit with the case open or the earth connection missing.
- Never plug a device into the DUT sockets or banana jacks while the unit is powered, unless DUT ENABLE is off (see the [roadmap](docs/roadmap.md)).
- Never touch the heatsinks, regulators or R59 (2 W) after a long run: they get hot.
- Never power it for the first time directly from the wall.

## How to test first

1. **Without mains:** power only the Logic board from a current-limited bench supply (+15 V, −15 V, 12 V; limit to 100 mA at first).
2. **Dim bulb tester:** put the finished unit behind a dim bulb tester. The bulb should glow only faintly. A bright bulb means a fault: unplug and investigate.
3. **Isolation transformer:** for the first live checks and for any probing near the primary.
4. Continue with [docs/bring-up.md](docs/bring-up.md).

<!-- Enable when the HV box exists:
## High-voltage box
Hazard notes for the HV box live in `hardware/<revision>/hv-box/README.md`. The plan is in [docs/roadmap.md](docs/roadmap.md).
-->

No warranty (see LICENSE). Build and use at your own risk.
