# Documentation

> **Not built or tested yet.** This design has not been built or tested. The schematics, component values, part choices, procedures and numbers in this repository are untested and may contain errors. Do not rely on them until a build has been tested and the results are recorded here.

| Document | Read it when |
|---|---|
| [Theory of operation](theory-of-operation.md) | you want to understand the design |
| [Simulations](simulations.md) | you want to see what was simulated in LTspice and the results (staircase, collector source, base pump, gate driver, Y amplifier, sweep stage, power supply, DUT enable) |
| [Simulation guide](simulation-guide.md) | you want to rebuild, repeat or extend a simulation step by step (needs LTspice and `switches.lib`) |
| [Bring-up](bring-up.md) | first power-up |
| [Calibration](calibration.md) | adjusting trimmers or setpoints |
| [Hardware](hardware.md) | you are choosing or printing mounting parts, the enclosure, connectors or other mechanical parts |
| [Front panel and switches](front-panel.md) | choosing switches or labelling the panel |
| [Roadmap](roadmap.md) | you want to know what is planned for v2, v3 and the high-voltage box |
| [Caveats](caveats.md) | you want to know the limits of v1, v2 and v3 |
| [Assembly](assembly.md) | you are building it |
| [Sourcing](sourcing.md) | parts are hard to find |
| [Cables](cables.md) | you need the wire types, colours and lengths |
| [Board drawings and pinout diagrams](diagrams.md) | you want to make or update the board drawings (PcbDraw, Pinion) |
| [Test points](test-points.md) | measuring or choosing test point types |

Every number on the simulations page comes from LTspice, not from a measurement. The simulation guide says how each result was produced, so a result can be checked or repeated. Simulation results and bring-up measurements are kept apart: the build results go into [bring-up](bring-up.md) and [calibration](calibration.md) after the first board is tested.

Docs describe the **current** revision. Details that differ between revisions go in
`hardware/vN/README.md`. Older versions of these pages are reachable through git tags.
