# Manufacturing notes (v1)

The PCBs do not exist yet. This page is completed when the layout is finished.

| Setting | Value |
|---|---|
| Boards | Power Supply Board, Logic Board, DUT Board |
| Layers | Power Supply Board 2, DUT Board 2, Logic Board 4 |
| Size | <!-- TODO: W x H mm per board --> |
| Thickness | 1.6 mm |
| Mounting holes | M2: 4 on the DUT board, 4 on the Power Supply Board, 6 on the Logic Board |
| Copper | <!-- TODO --> |
| Surface finish | <!-- TODO --> |
| Fabricator | <!-- TODO --> |

## Layer plan

| Board | Layers |
|---|---|
| Power Supply Board (2-layer) | Top: components, traces. Bottom: ground pour |
| DUT Board (2-layer) | Top: components, traces. Bottom: ground pour, except under the base path and the guard (see below) |
| Logic Board (4-layer) | L1 signals, L2 ground, L3 supply and voltage rails, L4 signals |

## Layout notes

- **Power Supply Board:** keep the loops of the rectifier and the 2200 µF capacitors short, use wide traces for the unregulated rails, and join the grounds at one point near the capacitors. Give the regulators enough copper and room for the heatsinks.
- **DUT board and the 1 µA base path:** surround the base trace with a guard on both layers, connected to the GUARD signal (not to ground), and keep the ground pour off the bottom layer under the base path. Keep the solder mask on and the board clean.
- **Logic board ground:** L2 is one unbroken ground plane; do not split it. Keep the digital parts (CD4520, CD40106, ADG419 logic) and the analog parts (op-amps, shunt and Y amplifier) in separate areas of the board instead. Keep the return of the relay coils and the 12 V rail away from the analog area.
- **Logic board supply layer:** L3 holds several rails (+15 V, −15 V, 12 V, 5 V, the 8 V reference); use separate copper areas for them, not one plane. Put a 100 nF capacitor next to every IC.

## Panel

`panel.kikit.json` is the KiKit panelization setting for the three boards. It is empty until the layout exists.

- The Gerbers, drill files and the BOM are attached to each release, so they are not kept in the repository.
- After the boards are made: [assembly guide](../../../docs/assembly.md).
