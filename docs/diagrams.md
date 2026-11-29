# Board drawings and pinout diagrams

Two tools produce drawings of the boards. Both need the PCB layout to exist (a board with footprints and a closed outline on `Edge.Cuts`), so they produce nothing useful until the layout is done.

## PcbDraw (automatic)

[PcbDraw](https://github.com/yaqwsx/PcbDraw) draws the top and bottom of each board as SVG. The Docs workflow runs it on every `.kicad_pcb` file when KiCad files change on `main`. The drawings are written next to the generated schematic PDF.

To run it by hand (PcbDraw needs KiCad 9 or 10 and Inkscape):

```
pip install pcbdraw
pcbdraw plot CurvePlotter.kicad_pcb CurvePlotter-top.svg
pcbdraw plot --side back CurvePlotter.kicad_pcb CurvePlotter-bottom.svg
```

Useful options: `--highlight R1,R2` highlights components, `-f R1,R2` shows only the listed ones, `--style` changes the look.

## Pinion (manual, one-time setup)

[Pinion](https://yaqwsx.github.io/Pinion) makes an interactive pinout diagram: the board with the connectors, test points and pins labelled and grouped, so a click shows what a pin does. It cannot be fully automatic, because the labels and groups have to be written by hand once in a specification file. After that, the Docs workflow rebuilds the diagram automatically.

1. **Install** (Python 3.9 or newer): `pip install pinion`.
2. **Create the specification template** from the board, in the KiCad project folder (`hardware/v1/kicad`). It lists the components that match a regular expression for the reference:

   ```
   pinion template --board CurvePlotter.kicad_pcb --output CurvePlotter_pinion.yaml --components "^J[0-9]+$" --components "^TP[0-9]+$"
   ```

   The file is not overwritten if it exists; pass `--output` to replace it.
3. **Edit the YAML file by hand:** give the components, their pins, a description of each pin and the groups (for example power, signals, test points). The file format is described in the [Pinion documentation](https://yaqwsx.github.io/Pinion/diagramWalkthrough). Use the connector tables in [hardware](hardware.md) and the test point table in [test points](test-points.md) for the descriptions.
4. **Generate the diagram** to see it:

   ```
   pinion generate plotted --board CurvePlotter.kicad_pcb --specification CurvePlotter_pinion.yaml --pack pinion-out
   pinion serve -b --directory pinion-out
   ```

   `--pack` adds the widget and a test page, and `pinion serve -b` opens it in a browser. `--embed` makes a single standalone `index.html`; `--side front` or `--side back` builds one side only.
5. **Commit** `CurvePlotter_pinion.yaml` next to the `.kicad_pcb` file. From then on the Docs workflow builds the diagram (when the specification file exists) into `docs/generated/hardware_v1/pinion/`.

The generated `index.html` can be opened from the downloaded repository, or published with GitHub Pages.
