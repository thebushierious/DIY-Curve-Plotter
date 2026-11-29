# Caveats

> **Not built or tested yet.** This design has not been built or tested. The schematics, component values, part choices, procedures and numbers in this repository are untested and may contain errors. Do not rely on them until a build has been tested and the results are recorded here.

Known limits of each revision, how to work around them and what to consider. The values come from calculation; v1 is not built yet, so treat them as expectations until the [bring-up](bring-up.md) confirms them.

## v1

### Measurement limits

- **12 V and 100 mA maximum.** Transistors that need more voltage (high breakdown voltage) or power transistors at their full rating cannot be tested. The high-voltage box in the [roadmap](roadmap.md) is the plan for this.
- **25 mA protection.** With SW7 closed the current is limited to about 25 mA. A large device then shows a clipped curve, so check SW7 first when a curve looks flat.
- **Only 8 steps and fixed step sizes.** The staircase has 3 bits, 1 V per step. A different step size comes from changing the range (SW3, SW5) or from the pot, not from choosing an exact step.
- **Step accuracy.** The R-2R ladder uses resistor networks (R24 and R15). The resistors inside one package track each other well, but a 20 kΩ package and a 10 kΩ package are different parts, so the step sizes can differ by the tolerance of the networks. Check the tolerance and the ratio matching in the datasheet. The same applies to the range resistor pairs R16 to R19.
- **Base current with high-gain devices and Darlingtons.** The pump is limited by the ±15 V rails. On the 1 mA/step range the top steps can run out of headroom. Use a lower range or a series resistor.
- **FET gate voltage.** Steps come from the same staircase (0 to 7 V). Devices that need a higher gate voltage are not covered.
- **Sweep frequency.** At 500 Hz, devices with large capacitance (power transistors, MOSFETs) show loops where the curve goes up and back. Read the curve at the slowest setting available, or lower the sweep frequency with P2.
- **Heating.** At 12 V and 100 mA the DUT dissipates over 1 W for short moments, so the curves change as the part warms. Use the collector resistors (SW10) and the 25 mA limit for small parts.
- **Y range.** Y is 10 V at full scale on each range and the clamp diodes limit it above that. A part that draws more than the range clips the display and does not damage the unit.
- **The 1 µA range.** The currents are very small, so leakage across a dirty board (flux, humidity) is visible. Clean the board and keep the guard tracks around the base path.
- **PNP and P-channel curves.** X and Y are negative for PNP, so the curves appear mirrored compared with NPN. Use the invert function of the scope channels; v2 flips the outputs (see the [roadmap](roadmap.md)).
- **Changing parts.** Inserting a part while the unit is running connects its pins one by one to the live circuit. Switch the unit off, or use the DUT enable button (relays K4 and K5) once it is fitted.

### Accuracy and calibration

- 11 trimmers, and some of them interact (P1/P2, P3/P4, P5/P6). Follow the order in the [calibration guide](calibration.md) and recalibrate when a part is changed.
- The ±1 mV accuracy of the 8.000 V reference depends on a warm-up of 30 minutes and on a good meter.
- The shunts are 0.1 %, but the contact resistance of the ZIF socket and the jacks adds to the 1 Ω range. SW11 senses through a separate pole, but the DUT side is still not a full Kelvin connection.

### Construction and safety

- **Mains voltage.** Read [SAFETY.md](../SAFETY.md). The first power-up goes through a bench supply or a dim bulb tester.
- **Transformer.** A 50 VA transformer gives about 25 V to 28 V unregulated (see [hardware](hardware.md)); the regulators and capacitors allow it. It also has a higher fault current, and the unregulated side has no secondary fuse, so the mains fuse is the protection there. A 15 VA transformer is marginal at the worst-case load.
- **Layout.** The layout of the 1 µA path, the guard, the grounding (digital switching noise from the CD40106, CD4520 and ADG419 must stay away from the analog ground) and the placement of the ferrite beads decide how well it works (see [manufacturing](../hardware/v1/manufacturing/README.md)).
- **Pin numbering of J2/J5 and J6/J7 is mirrored on purpose.** The two connectors of each pair sit on opposite sides, so the numbering is flipped to keep each signal on the matching physical position. A straight 1:1 cable (pin 1 to pin 1) therefore does not work: wire each lead by net from the schematic (J2 pin n to J5 pin 7−n; J6 pin n to J7 pin 5−n).
- **Inrush current.** The design has no inrush limiter (no NTC and no varistor in the schematic). A 50 VA transformer draws a short current peak at switch-on, several times its rated 0.22 A at 230 V, and the 2 x 2200 µF capacitors charge through the winding resistance. The slow-blow (T) mains fuse is chosen to ride through it, but it can blow at an unlucky switch-on angle; if so, use one step higher (T 500 mA) or add an NTC inrush limiter in series with the primary. Check that the bridge rectifier surge rating (IFSM) is well above the capacitor charge peak.
- **Power-up state of the counters.** The CD4520 has no internal power-on reset. If the sweep logic must start at a known step, add an RC reset (100 nF from +5 V to RESET and 100 k to GND, as in the DUT enable circuit in the [roadmap](roadmap.md)). Check in the schematic how the reset pins of the step counters are wired.
- **Heatsinks.** There are 4 regulator heatsinks and 4 transistor heatsinks. The case needs ventilation, because the regulators dissipate the most at low load.
- **Polyfuses F1 to F3** are 500 mA hold and derate in a warm case. They are not a safe disconnect.
- **Relay driver.** The values are for the 12 V relay rail and the relays in the BOM. Recalculate R41 when relays are added, the coil voltage changes or different relays are used.
- **Licence.** v1 is derived from a magazine design. The publisher could not be reached: the email bounced and no other contact information was found (see the [README](../README.md)).

## v2

- **Lower amplitude.** The divider must sit before the power stage and X must still show the real DUT voltage. A mistake here makes the X scale wrong on the lower ranges.
- **AC mode.** The Y amplifier limits the frequency (about 1 kHz). A bipolar signal needs the polarity relays and the ramp circuit set to a neutral state, and the X buffer must pass negative voltages. A capacitor on the DUT can make the push-pull stage oscillate.
- **Buffer from the base.** Op-amp outputs driving a transistor base can oscillate, so add a series resistor and check it with the scope. The buffered signal is also used as the guard around the base path.
- **Step LEDs.** They must be buffered, so they do not load the counter outputs that drive the ADG419 inputs.
- **Coil checker and relay checks.** The LM339 thresholds depend on the coil current and the supply, so recalculate them for any change of coils or supply.
- **External supply.** R41 and the relay driver have to be recalculated, and the two power sources must never feed the rails together.
- **Front panel meter.** It must not load the measured node; use a buffer in front of it.
- **Polarity-corrected outputs.** X and Y must be flipped together, or the curves are mirrored.
- **High-voltage box.** It is a separate unit, not designed yet. It needs its own safety design before anything is built (see the [roadmap](roadmap.md)).

## v3

- **Noise.** A microcontroller, a display and the switching of relays add noise next to the 1 µA path. Keep the MCU on a separate ground, use a separate regulator, and do not clock anything near the analog path at a frequency that shows up on the scope.
- **Switches replaced by analog parts.** Analog switches have on-resistance and leakage. Use relays for the shunts and the collector path, and low-leakage parts for the 1 µA path.
- **Start-up state.** Relays and switches must start in a safe state (lowest current, 25 mA limit, no step) and the firmware needs a watchdog that returns to this state.
- **Make-before-break in software.** The order and timing of the switching must be right, so the base and the emitter are never left open.
- **USB.** Isolate the USB connection, so the PC ground and the scope ground do not form a loop and the PC does not connect to the unit's supply.
- **Display.** A backlight and a switching supply for it can add noise; use a linear supply and turn the backlight down when a measurement is taken.
- **Firmware.** Settings that are visible on a switch position in v1 must be visible on the display, so the mode is never a guess. A mismatch between the display and the relays must be caught by the relay checks from v2.
- **More work.** Firmware, a PC program and updates have to be maintained. v2 stays the reference design that works without any of it.
