# Hardware

Applies to: v1

Mechanical and off-board parts. The parts on the boards are in the BOM generated on each release. The parts with a manufacturer part number that are not on a board go in `hardware/v1/bom/extras.csv`; the others are listed below.

## Board mounting

All three boards use **M2** mounting holes: 4 on the DUT board, 4 on the Power Supply Board and 6 on the Logic Board, spread out over each board. No screws or nuts are used: the boards sit on 3D-printed stackable standoffs.

### The standoffs

The standoffs are not made for screws. Each piece has its own interlocking mechanism: a pole fits into a hole. The model is by [theduckom](https://www.printables.com/@theduckom) (Stackable PCB Standoff on Printables), licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Sharing and commercial use are allowed with attribution, so the STL files are included in `mechanical/3d-printed/`, with the author credited.

![The standoff pieces](images/standoff-pieces.jpg)

A standoff is made of two kinds of pieces, in the picture the base pieces in the front row and the pins behind them:

| Piece | File | Description | Size before scaling |
|---|---|---|---|
| Base (**b** for base) | `b-6.stl` to `b-14.stl` | A flat flange with a hollow post that has the hole; the number is the height in mm | 10 × 10 mm, 6 to 14 mm tall |
| Pin (**p** for pin) | `p-9.stl` to `p-20.stl` | A thicker lower part with a thin pole on top, which fits into a hole | 5 × 5 mm, 15 to 26 mm long (the number plus 6 mm) |
| Top pin | `top_pin.stl` | A short pin with a head (the small light-blue piece in the picture) | 5 × 5 mm, 7 mm tall |

Every base fits every pin: the pieces differ only in length. A standoff of the wanted height is made by choosing a base and a pin of the right length, and the top pin is added where the picture shows it.

<!-- TODO: add the base and pin chosen for each board and the number of standoffs per board once the enclosure and the layout are known. -->

### Printing for M2 holes

The model is made for larger holes. A comment on the model page by [Alexandra](https://www.printables.com/@Alexandra_3729002) gives the settings for M2 holes:

1. **Scale X and Y to 78 %.** Keep Z at 100 %, so the height stays the same (a uniform scale also shrinks the height).
2. **Wall order: outer/inner** (the outer wall is printed first). With the usual inner/outer order most pieces would not fit together at this scale. The slicer setting is called:
   - Bambu Studio / OrcaSlicer: *Wall printing order* → *Outer/inner*
   - PrusaSlicer / SuperSlicer: enable *External perimeters first*
   - Cura: enable *Outer Before Inner Walls*
3. The pieces then fit together, but loosely. A dab of glue between the pieces holds a stack together well enough to be handled.

Print one piece first and check that it fits an M2 mounting hole (2.2 mm in the footprint) and that two pieces stack. Printers and slicers differ, so the scale may need a change of a few percent.

## Enclosure

<!-- TODO: model, internal size, and whether the transformer, IEC inlet, boards and front panel fit. -->

- The enclosure is metal and bonded to protective earth (see [SAFETY.md](../SAFETY.md)).
- It has to hold the toroidal transformer, the IEC C14 inlet with fuse holder and mains switch, three boards and the front panel.

## Connectors and wiring

| Ref | Part | Use |
|---|---|---|
| J8 | Phoenix 1718757, 3-pin | Transformer (L1, GND, L2) to the Power Supply Board |
| J2, J5 | JST XH S6B-XH-A, 6-pin | Power Supply Board to Logic Board: +15 V, −15 V, 12 V, GND |
| J6, J7 | Molex Mini-Fit Jr 39-28-1043, 4-pin | Logic Board to DUT Board, signals: C, E, B, GUARD |
| J11 | ZIF socket 228-1277-00-0602J | Device under test |
| J18, J17, J12 | Cal Test CT4397-08-0 / -4 / -2, 4 mm jack with 4.8 mm quick-connect (1000 V CAT III, 36 A with this terminal, [drawing](https://www.mouser.com/datasheet/2/701/CT4397_rD-3513969.pdf)) | Banana jacks (emitter black, base yellow, collector red). Leads are attached to them to test parts in packages that do not fit the ZIF socket or the heavy-duty connectors |
| J1, J3, J4 | BNC 112575, panel mount | SYNC, X and Y outputs |

**Connections to the part.** Two ways, both on the DUT board: the ZIF socket J11 for small parts, and the banana jacks J12 (C), J17 (B) and J18 (E, 1000 V rating, 36 A) for everything else, with leads that end in shrouded 4 mm banana plugs and clips. The banana jacks are the connection to the part; no heavy-duty connector is needed for that.

There are no heavy-duty connectors on the DUT board. The high-voltage box (v2) takes only the sweep signal from the X output (see [roadmap](roadmap.md)) and has its own panel-mount banana jacks.

Mating housings and crimp terminals for J2, J5, J6 and J7 are in `hardware/v1/bom/extras.csv`.

## Power

| Part | Spec |
|---|---|
| Transformer | 2 × 18 V toroidal. 50 VA is used because it was the only one available; 30 VA is also fine and 15 VA is marginal (see below) |
| Mains inlet | IEC C14 with built-in fuse holder and mains switch |
| Mains fuse | Slow-blow (T) 250 V AC: T 160 mA (15 VA), T 250 mA (30 VA), T 400 mA (50 VA) |
| Rail fuses F1–F3 | BK60-050-DI polyfuses, 500 mA hold |
| Regulator heatsinks | 4 (HS5 to HS7 on the Power Supply Board, HS11 on the 5 V regulator of the Logic Board), 240-118ABEH-22 |
| Transistor heatsinks | 4 (HS8, HS9, HS10, HS12) for the output transistors, 577500B00000G |

### Transformer rating

These are estimates from the circuit; the first power-up ([bring-up](bring-up.md)) confirms them.

| Quantity | Estimate |
|---|---|
| Load | about 0.25 A on +15 V (including the 5 V rail and a 100 mA DUT), 0.15 A on −15 V and 0.1 A on 12 V |
| Power from the unregulated supply | about 25 V × 0.5 A ≈ 12 W |
| Transformer VA needed | 12 W divided by the power factor of a capacitor-input rectifier (0.6 to 0.7): about 18 to 20 VA at the worst case, about 10 VA typically |
| 15 VA | marginal at the worst case |
| 30 VA | enough, with margin |
| 50 VA | works, but is more than needed: heavier, with a higher switch-on surge and a higher fault current |
| Unregulated voltage with 50 VA | the light load keeps the voltage near its no-load value: about 25 V to 28 V (with +10 % mains). The regulators allow 35 V and C20 and C21 are rated 50 V |
| Regulator dissipation at 28 V | about 3.3 W (+15 V), 2 W (−15 V) and 1.6 W (12 V): the heatsinks are needed |

## Off-board parts without a part number

| Item | Spec |
|---|---|
| Enclosure | Metal, see above |
| Knobs | For the rotary switches and the 10-turn pot P10; match the shaft type and diameter |
| Quick-connect lugs | Female insulated 4.8 mm, for the 4 mm jacks J12, J17 and J18 |
| Ring lugs | For the earth bonding of the case, with a star washer |
| Phoenix mating plug | For J8, from the mating series of the 1718757 header |
| Wire | Mains-rated 0.75 mm² (300/500 V) for the primary; hook-up wire for the front panel |
| Heat-shrink | Over every mains connection |
| IC sockets | DIP sockets for the ICs |

## Front panel

Switches, potentiometers and legends are in [front-panel.md](front-panel.md).
