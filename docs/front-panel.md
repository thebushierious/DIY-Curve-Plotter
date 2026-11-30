# Front panel and switches

Applies to: v1

This page lists every control on the front panel, what it does, and the text to engrave or stick on the case, so the user always knows what a switch changes.

## Switch contact requirements

- All switches are **break-before-make, except two**:
  - **SW3A/B** (DP4T rotary, base current per step): non-shorting, **silver** contacts (the range resistors are 1 kΩ or more, so contact resistance does not matter); change the range with DUT ENABLE off.
  - **SW11A/B** (DP3T rotary, emitter shunt range): non-shorting, **silver** contacts (350 mA DC rating, enough for the 100 mA full scale); change the range with DUT ENABLE off.
- Contact material of the other switches is set in the schematic (silver for SW3, SW4, SW6, SW10 and SW11; gold for SW8, SW9 and SW15, which switch low-level signals). Use the same material when a switch is replaced.

## Controls

| Switch | Type | Positions | Function |
|---|---|---|---|
| SW1 | SPST | N / P | NPN or PNP (N- or P-channel): switches the polarity relays K1–K3 (see theory) |
| SW12 | push button | STEP | Advances the step counter in Step mode |
| SW4A/B | DP3T rotary | Auto / Step / Pot | Step source: automatic (one step per sweep), manual button, or the 10-turn pot |
| SW3A/B | DP4T rotary | 1 µA/Step, 10 µA/Step, 100 µA/Step, 1 mA/Step | Base current per step (R19 1 MΩ, R16 100 kΩ, R17 10 kΩ, R18 1 kΩ); non-shorting, silver |
| SW5 | SP3T rotary | ×1, ×1/2, ×1/10 | Scale of the gate-voltage step for FETs |
| SW9A/B | DPDT | BJT / FET | Device type |
| SW8 | SPDT | JFET / MOS | Type of FET |
| SW6A/B/C | 3PDT | Output / Transfer | Output: I<sub>C</sub> = f(V<sub>CE</sub>), X shows V<sub>CE</sub>. Transfer: I<sub>C</sub> = f(I<sub>B</sub>), X shows I<sub>B</sub>. Y shows I<sub>C</sub> in both. Replaces the two sets of output terminals of the magazine design |
| SW15 | SP4T rotary | 10 µA/V, 20 µA/V, 50 µA/V, 1 mA/V | Transfer mode only: base current per volt of the ramp, through R73 100 kΩ, R71 ∥ R72 (50 kΩ), R44 20 kΩ, R43 1 kΩ |
| SW10 | SP4T rotary | R59 47 Ω 2 W, R60 470 Ω ½ W, R61 4.7 kΩ, bypass | Collector series resistor. In the bypass position the collector is connected directly, without a series resistor |
| SW11A/B | DP3T rotary | R55 100 Ω, R56 10 Ω, R57 1 Ω (all 0.1 %, R57 ½ W) | Emitter shunt (current range). Pole A carries the emitter current, pole B senses the shunt through R25 to the Y amplifier; non-shorting, silver |
| SW14 | SPDT | 10 V / 5 V | Fixed collector-emitter voltage for the transfer characteristics (negative for PNP) |
| SW7A/B | DPDT (used as DPST) | | Closed: shorts R37 and R38 so the booster transistors are off and the collector current is limited to about 25 mA (protects small transistors). Open: full 100 mA |

## Y scale

Y = 100 × I × R<sub>shunt</sub>, so full scale (10 V) is 1 mA on the 100 Ω shunt (R55), 10 mA on the 10 Ω shunt (R56) and 100 mA on the 1 Ω shunt (R57). The legends beside SW11 read:

| Shunt | Full scale | Per volt |
|---|---|---|
| R55 100 Ω | 1 mA | 100 µA/V |
| R56 10 Ω | 10 mA | 1 mA/V |
| R57 1 Ω | 100 mA | 10 mA/V |

## Other legends on the schematic

- **Add a buffer from B:** a planned change for v2 (see the [roadmap](roadmap.md)).
- **P / N and N / P:** the position legends of the K1 and K2 relay contacts and of SW1.
- **Relay driver:** R41 must be recalculated when relays are added, the coil voltage changes or different relays are used (see the [theory of operation](theory-of-operation.md)).

## Panel labels

The text to engrave or stick on the case. Text in **bold** is the label itself; position legends are listed in the order the switch is turned clockwise. Controls that work in one mode only say so on the panel (for example "BASE STEP (BJT only)"), so a setting that does nothing is not changed by mistake.

### Device and polarity

| Control | Label | Positions | Notes |
|---|---|---|---|
| SW9A/B | **DEVICE** | **BJT** / **FET** | Selects bipolar or field-effect device |
| SW8 | **FET TYPE** | **JFET** / **MOS** | FET only |
| SW1 | **POLARITY** | **NPN · N-ch** / **PNP · P-ch** | Switches the polarity relays K1–K3; the green LED (N) and the red LED (P) show the state |

### Steps

| Control | Label | Positions | Notes |
|---|---|---|---|
| SW3A/B | **BASE STEP (BJT only)** | **1 µA** / **10 µA** / **100 µA** / **1 mA** | Base current per step |
| SW5 | **GATE STEP (FET only)** | **×1** / **×½** / **×1/10** | Scale of the gate-voltage step (1 V per step at ×1) |
| SW4A/B | **STEP MODE** | **AUTO** / **STEP** / **POT** | One step per sweep / manual button / 10-turn pot |
| SW12 | **STEP** | large push button (C&K AP2D200SZBE, momentary) | Next step in STEP mode |
| P10 | **STEP POT** | 10-turn knob | Used in POT mode (0 to 7 V) |

### Measurement

| Control | Label | Positions | Notes |
|---|---|---|---|
| SW6A/B/C | **MODE** | **OUTPUT I<sub>C</sub> = f(U<sub>CE</sub>)** / **TRANSFER I<sub>C</sub> = f(I<sub>B</sub>)** | In OUTPUT, X is the collector voltage; in TRANSFER, X is the base current |
| SW15 | **TRANSFER I<sub>B</sub> / V (TRANSFER only)** | **10 µA/V** / **20 µA/V** / **50 µA/V** / **1 mA/V** | Base current per volt of the ramp |
| SW14 | **U<sub>CE</sub> (TRANSFER only)** | **10 V** / **5 V** | Fixed collector voltage for the transfer curve |
| SW10 | **R<sub>C</sub> (collector resistor)** | **47 Ω** / **470 Ω** / **4.7 kΩ** / **BYPASS** | BYPASS means no series resistor |
| SW11A/B | **I<sub>C</sub> RANGE** | **100 Ω: 1 mA, 100 µA/V** / **10 Ω: 10 mA, 1 mA/V** / **1 Ω: 100 mA, 10 mA/V** | Full scale and scale per volt of Y |
| SW7A/B | **I<sub>MAX</sub>** | **25 mA** (closed) / **100 mA** (open) | 25 mA protects small transistors |

### DUT enable (planned for v1)

| Control | Label | Positions | Notes |
|---|---|---|---|
| Push button, red (ZF KFB2DNA1BBB) | **DUT ENABLE** | push to toggle | Connects the DUT pins to the circuit or disconnects them (relays K4 and K5, see the [roadmap](roadmap.md)). It always starts in the OFF state at power-up. Switch it OFF before a part is inserted, changed or removed |
| LED | **DUT ON** | | On when the DUT pins are connected |

### Connectors and indicators

| Item | Label | Notes |
|---|---|---|
| J3 | **X** | BNC to the scope X input |
| J4 | **Y** | BNC to the scope Y input |
| J1 | **SYNC** | BNC to the scope trigger input |
| J18, J17, J12 | **E / S**, **B / G**, **C / D** | Banana jacks for parts in packages that do not fit the ZIF socket: leads are attached to them. The jack colour (4 mm jack suffix -0 black for E, -4 yellow for B, -2 red for C) tells them apart |
| J11 | **DUT** | ZIF socket; pin 1 and the pin order for the device are marked beside it |
| LEDs D15, D16, D17 | **+15 V**, **−15 V**, **12 V** | Rails |
| LEDs D13 (green), D19 (red) | **N** (green) / **P** (red) | Polarity: green is NPN / N-channel, red is PNP / P-channel |
| Rear | **I/O** (mains switch), **230 V~ 50 Hz**, fuse value, earth symbol | IEC inlet with built-in mains switch and fuse holder |
| Front or rear | **MAX DUT: 12 V, 100 mA** | Test limit |
| Inside, on the lid | **MAINS VOLTAGE INSIDE. UNPLUG BEFORE OPENING.** | See [SAFETY.md](../SAFETY.md) |

The trimmers (P1 to P9, P11, P12) are inside the case and are not labelled on the panel; they are listed in the [calibration guide](calibration.md).

## Knobs and shaft lengths

| Part | Type | Shaft | Note |
|---|---|---|---|
| A10405RNCQ (C&K) | SP4T, 30° index, non-shorting, silver contacts (SW10) | 6.35 mm, flatted, 12.7 mm long (code `05` = 0.5"), 3/8-32 bushing | The 1.5" version (A10415RNCQ) is too long for a normal knob; use the 0.5" part. |
| A12405RNZB (C&K) | SP4T, 90° index, non-shorting, gold contacts | 6.35 mm, flatted, 12.7 mm long | 0.4 VA, 20 V rating: low-level signals only. |
| A20305RNZQ (C&K), used for SW4 and SW11 | DP3T, non-shorting, silver contacts, 2.5 A AC / 350 mA DC | 6.35 mm, flatted, 12.7 mm long (code `05`) | Replaces the Grayhill 44A30-01-2-03S (about 217 PLN, shorting, backordered). |
| A20405RNZQ (C&K) | DP4T (SW3), non-shorting, silver contacts, 2.5 A AC / 350 mA DC | 6.35 mm, flatted, 12.7 mm long (code `05`) | Replaces the Grayhill 09A45-01-2-04S (about 442 PLN, shorting, backordered). |
| A10305RNZQ (C&K) | SP3T (SW5); the DP3T A20305RNZQ (SW4 and SW11) is in the row above, non-shorting, silver contacts, 2.5 A AC / 350 mA DC | 6.35 mm, flatted, 12.7 mm long (code `05`) | Replace the NKK MRB24B-A (SW4, 3.17 mm shaft) and MRB14B-A (SW5), so that one knob fits every control. Same family as SW10 and SW15. Check availability on Mouser. Alternative: Grayhill 44A30-01-2-03N (DP3T) and 44A30-01-1-03N (SP3T), non-shorting versions of the SW11 family. |
| 3549S-1AA-103A (Bourns) | 10 kΩ, 10-turn, 2 W | 6.35 mm, 20.6 mm long, 9.525 mm mounting hole | Use a turns-counting dial or a plain knob on a 6.35 mm shaft. |

Shaft length that is usable = actuator length − panel thickness (1.6 mm for the 1456 top panel) − nut and washer (about 3 mm). A knob needs about 8 mm to 12 mm of shaft.

Knobs: use one style for every control, the Apem [420063A1/4](https://www.mouser.com/c/electromechanical/knobs-dials/?shaft%20diameter=6.35%20mm) (aluminium, 19 mm diameter, 6.35 mm shaft, sold from one piece at Mouser). Check the pointer type and the set-screw position on the Mouser page before ordering. It fits the A10405RNCQ, A12405RNZB, the 6.35 mm switches and the 3549S pot. Dry-fit one knob on each switch type before buying all of them, because the Grayhill 09A45 has little shaft in front of the panel. The knob does not fit the 3.17 mm shaft of the MRB24B, so SW4 and SW5 use the C\&K A-series switches in the table above. Knobs needed: 7 (rotary switches SW3, SW4, SW5, SW10, SW11, SW15 and the pot P10); order 8 with one spare. An alternative with a larger pointer is the TE / Alcoswitch PKES70B1/4 (22 mm, plastic).
