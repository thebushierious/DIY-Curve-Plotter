# Roadmap

What is planned after the first build. It collects the notes that were on the schematic, so they can be removed from it. Details are fixed when each schematic is drawn.

The DUT board PCB is drawn once for all planned versions (v1, v2, v3), so it does not change between them; only the population changes. For example, parts that are only fitted in later versions are left unpopulated in v1.

## DUT enable (planned for v1)

**Why:** changing a part while the unit is running exposes it to the sweep and the base current as soon as its pins touch, in whatever order they touch. DUT enable keeps the DUT pins safe while a part is inserted, changed or removed, so testing several parts in a row is easier and safer.

**Control: a push button with a latch, not a switch.** A latching switch left in the ON position would enable the DUT at power-up. With a push button that toggles a latch with a power-on reset, the unit always starts with the DUT disabled. The circuit uses the spare parts of the Unused sheet (U6B of the CD4520 and spare Schmitt gates of U13, CD40106B), so no new IC is needed:

| Block | Circuit |
|---|---|
| Button | Push button (**DUT ENABLE**) from a node to GND; 10 k from the node to +5 V. |
| Debounce | 470 nF (C54) from the button node to GND, 47 k (R50) from the node to the input of U13E, a spare CD40106B Schmitt gate. The gate inverts, so its output rises when the button is pressed. |
| Toggle | U6B (CD4520 second counter): output of the U13 gate to CLK (pin 9), EN (pin 10) to +5 V. Q0 (pin 11) changes state at each press. Q1 to Q3 (pins 12 to 14) stay unused. |
| Power-on reset | 100 nF from +5 V to RESET (pin 15) and 100 k from RESET to GND. At power-up the capacitor holds RESET high for about 10 ms (long enough for the 5 V rail to settle), which clears the counter, so Q0 = 0 = OFF. Optional 1N4148 from RESET (anode) to +5 V (cathode) discharges the capacitor quickly on a power cycle. |
| Driver | Q0 to the gate of an N-channel MOSFET (BS170, Q2) through 1 k, with 100 k from the gate to GND. A MOSFET needs no gate current, which suits the CD4520 output (a CMOS output gives about 0.5 mA at 5 V, too little to saturate a BC337 with a safe margin), and the pull-down keeps the relays off whatever the logic does. |
| Load | Coils of K4 and K5 in parallel from +12 V to the MOSFET drain, with a 1N4148 across each coil (cathode to +12 V). Check that the total coil current is well below the MOSFET rating. |
| Indicator | **DUT ON** LED (green): 2.2 k from +12 V to the LED, LED to the MOSFET drain. It lights when the driver is on (about 4 mA). An illuminated push button can replace the separate LED. |

Rewiring: on the Unused sheet, U6B CLK, EN and RESET are currently tied to +5 V and the unused U13 inputs to GND; remove those ties for the gates and pins used above and leave the rest tied.

The LED shows the **commanded** state, not the real contact position; the v2 relay-coil checker is the check of the real state.

**Relays:** two **JW2SN-DC12V** (DPDT, 12 V), the same type as K1 and K2, so there is no new part in the BOM. Their contacts are rated for the 100 mA and ±12 V of the DUT lines.
- The collector (C) and emitter (E) lines each use a changeover pole. Common = DUT side, normally-open = the circuit, normally-closed = ground.
- The base/gate (B) line uses a series contact only, with no normally-closed contact to ground, so the relay adds no leakage path to the 1 µA base path.
- Disabled: C and E are at 0 V and the base floats, so nothing flows when a part is inserted. Enabled: the three lines connect to the circuit.
- Two DPDT relays give four poles: C, E, B and one spare (for example the GUARD line).

**Driver:** a separate transistor and resistor, calculated with the relay driver formulas in the [theory of operation](theory-of-operation.md) for the coils of K4 and K5. It cannot be the polarity driver (Q4), because that one is controlled by SW1: the polarity relays and the enable relays must switch independently, so they need separate switching transistors. They use the same 12 V rail. R41 is not affected.

**Placement:** on the Logic board, in series with C, E and B at the board edge, just before the output J6/J7. This gates the signal connector, needs no new connector pins (the DUT board has no 12 V or control line), and uses the 12 V rail that is already there. Keep the base trace short, with the guard around the relay's B contact, and keep the relay coil return away from the analog area.

**A normal switch instead:** a 3PDT toggle switch can do the same job with no driver. It needs the C, B and E lines taken to the front panel and back, which adds wire length, capacitance and leakage on the base path, puts the collector current on a front-panel switch (and later the high voltage), and cannot start in the OFF state. Relays on the board avoid that and are the only option for the v2 relay checks, the interlock of the high-voltage box and automatic control in v3.

## v2: still analog

v2 stays analog. The analog part is proven and calibrated before a microcontroller is added.

### From the notes on the schematic

- **Current checker (LM339) for the relay coils.** A comparator on each coil checks that the coil current is flowing.
- **Check that all relays switched correctly.** Together with the coil checker, an LED or signal shows when a relay did not switch.
- **Front panel meter.** A panel meter on the front, for the set values or the measured ones. It must not load the measured node, so a buffer goes in front of it.
- **Step LEDs.** One LED per step (8 steps), driven from the counter outputs and buffered, so they do not load the logic that drives the ADG419 switches.
- **External power option.** v2 can be powered from an external bench power supply instead of the transformer. The bench supply replaces the transformer and the rectifier, so a switch between the two is needed (so they never feed the rails together), with reverse-polarity protection, a fuse, and the input range of the regulators.
- **Relay driver:** **R41 must be recalculated** whenever more relays are added, the relay coil voltage changes (for example with an external supply), or different coils are used from the ones in the BOM (see the calculations in the [theory of operation](theory-of-operation.md)).
- **A buffer from the base output.** The buffered base signal goes to the DUT board, where it is used as the guard on the PCB around the base path. The buffer needs a small series resistor so it does not oscillate with the capacitance of the DUT and the cable.

### Polarity-corrected outputs

When PNP (or P-channel) is selected, X and Y are negative (X from 0 V to −12 V and the current negative), so the curves appear in the opposite quadrant and are mirrored compared with NPN. v2 flips X and Y when PNP is selected, so the display is the same as for NPN:
- A unity-gain inverting stage on each of the X and Y outputs, switched in by a relay contact of the polarity relays, so both outputs are flipped together and the curves are not mirrored.
- In v1 the same result is achieved with the invert function of the two scope channels.

### Lower sweep amplitude mode

**Why:** v1 always sweeps the DUT with 12 V. A lower amplitude (0.2 V up to 12 V) allows in-circuit tests without turning junctions on, protects delicate parts, and makes Schottky and other low-voltage diodes easier to read.

**How:**
- A rotary switch with a resistive divider on the sweep command, in front of the power stage (U5A, Q9, Q5): about 12 V, 5 V, 2 V, 1 V, 0.5 V and 0.2 V, with 0.1 % or 1 % resistors so the ranges are accurate.
- X must follow the real DUT voltage, so it still reads volts per division on every range. Check where X is taken from before choosing the divider position.
- Calibration (P3, P6) stays on the full range; the lower ranges are only checked.
- The 12 V position stays the default, so the transistor measurements do not change.

### AC component mode

**Why:** with a bipolar signal on the DUT, a capacitor shows as an ellipse and an inductor as an ellipse tilted the other way. A resistor is a line and a diode shows both directions. This allows quick checks of capacitors, inductors, resistors, diodes and Zeners.

**How:**
- A mode switch (Ramp / AC) feeds the power stage with a sine wave instead of the ramp. The stage is push-pull (Q9 BD139, Q5 BD140), so it should drive both polarities. The polarity relays and the 0 to +12 V / 0 to −12 V ramp circuit must be bypassed or set to a neutral state in this mode.
- The collector resistors (SW10) limit the current; the shunts (SW11) and the Y amplifier (U16A) measure it as in v1. The part goes between the collector and emitter pins, or to a separate two-terminal input.
- X must be bipolar in this mode. Check the X buffer range.
- **Frequency:** the Y amplifier has a gain of 100 and the OPA2277 about 1 MHz gain-bandwidth, so its bandwidth is about 10 kHz and the phase error at 10 kHz would be large (the ellipse would be wrong). Use 500 Hz to 1 kHz with the existing amplifier (phase error about 3° to 6°). Higher frequencies need a lower-gain range or a faster amplifier.
- **Signal source:** in v2 an analog sine generator, for example a Wien bridge with amplitude stabilisation as in "Charakterograf – przystawka do oscyloskopu" (T. Kwiatkowski, Praktyczny Elektronik 10/1999, PCB no. 491), which uses a TL082 and a BF245 at 10 kHz. If that circuit is reused, credit that article. In v3 the sine comes from the MCU and a DAC.
- A table of switch settings and scope V/div for common parts goes into a usage page, like the one in the 1999 article.

## v3: digital

v3 adds a microcontroller. It replaces the rotary switches with relays and analog switches, so the settings can be changed from a display, from buttons and from a PC.

### User interface

A display with buttons is the starting point. A better combination is:
- **A rotary encoder with a push button and a small display** (an OLED or a TFT). One knob selects a setting and changes its value, so there is no need for a button for every setting.
- **A few dedicated buttons** for the things changed often: polarity (N/P), STEP and the mode (Output / Transfer). They work without looking at the screen.
- **The display shows** the polarity, the device type, the step ranges, the shunt range, the Y scale (for example "1 mA/div") and the current state of the relays.
- **A USB connection to a PC** with a program that plots the curves, saves them and extracts parameters (for example the gain β). The USB link should be isolated, so the PC ground does not connect to the scope ground (see the [caveats](caveats.md)).

The scope stays the main display of the curves. The ADC in the MCU is only for numbers and for the PC.

### Other v3 items

- Replace the rotary switches (SW3 to SW11, SW14, SW10) with relays or low-leakage analog switches driven by the MCU. Shunts and the collector path stay on relays, because of the low resistance and the current.
- The make-before-break ranges (SW3, SW11) are done in software with a defined order of switching.
- Step LEDs and relay checks from v2 are read by the MCU.
- Save and recall setting presets.
- The AC component mode with a sine from the MCU and a DAC (see above).

## High-voltage box

The high-voltage box is a separate unit that is part of the curve plotter system but is **not part of v2**. It lets the curve plotter test **big power and amplifier parts** at high currents and see the **breakdown** of parts at high voltages, beyond the 12 V and 100 mA of the main unit. It is **not designed yet**; this is the plan, with the decisions still open.

**Concept: the box receives only the sweep signal and does everything else itself.**
- The only link to the main unit is a BNC cable from the X output (J3) of the main unit (optionally the SYNC output J1 as well) to a sweep input on the box. The box amplifies that signal and does all the power work itself.
- The box has its own mains inlet, fuse, earth bonding and supply; its own power sweep amplifier (the collector supply); its own base or gate drive; its own current shunts and amplifier for Y; and its own DUT connection (panel-mount banana jacks on the box, wired to its board).
- X and Y are given on the box's own BNC outputs, scaled down (X through a precision divider, for example 100:1), so the scope reads them directly. The oscilloscope is connected to the box in this mode.
- Because nothing but the sweep crosses over, there is no electrical connection between the main unit's DUT board and the box, nothing can be fed back into the main unit.
- Two ranges are planned in the box: a **high-voltage range** (breakdown and leakage, low current, strictly limited) and a **high-current range** (power parts, low voltage, pulsed), selected on the box.
- Protection: current limiting by a series resistor and an electronic limit, a discharge resistor across the output, an interlock (the high voltage is off when the lid or the DUT cover is open), and a visible HV warning LED.

**Limitation of a sweep-only link.** The main unit's step generator (the base or gate staircase) does not reach the box, so the box has to make its own base drive and its own steps. With the SYNC output connected, the box can start each step on the sweep cycle in the same way as the main unit does. Whether the box has its own staircase or only a manual base-current setting is not decided.

**What the goals need:**
- **Breakdown (V<sub>CEO</sub>, V<sub>CBO</sub>, V<sub>DSS</sub> and similar):** a voltage above the breakdown of the part, with a strict current limit so the part survives. Amplifier and power transistors break down at about 100 V to 300 V; line-deflection transistors and high-voltage MOSFETs at 600 V and more.
- **Big power parts at their working current:** a current of several amperes at a low voltage (up to about 20 V to 50 V), pulsed so the part does not overheat. This needs a much larger base or gate drive than the main unit gives (hundreds of milliamperes of base current) and lower-value current shunts.

**Open decisions:**
- **Maximum voltage and current.** Proposal for the first version of the box: power parts up to about 5 A and 60 V to 100 V in short pulses; a breakdown range later (400 V, 10 mA to 20 mA, strictly current-limited). Above 60 V DC the voltage is hazardous, so the interlock, the enclosure and the discharge resistor are required at any value.
- **DUT connection in the box.** Panel-mount banana jacks (C, B, E) on the box front, wired with short, thick cables to the box's own board. No DUT board and no ZIF socket is needed in the box. Use jacks rated for the box voltage (the 1000 V CAT III Cal Test CT4397 family used on the main DUT board), and for breakdown keep the wiring clear of the low-voltage circuits (5.5 mm or more clearance and creepage). A pluggable 7.62 mm header such as [Phoenix GMSTBVA 2,5/3-G-7,62](https://www.phoenixcontact.com/us/products/1766783/pdf) (12 A, 630 V to IEC, 300 V to UL) can be used between the jacks' wiring and the board.
- Supply type (isolated DC-DC module or a transformer with a multiplier) and the amplifier topology.

The hazard notes belong in `hardware/<revision>/hv-box/README.md` and are summarised in [SAFETY.md](../SAFETY.md). The box is not built until its safety design is written and checked.
