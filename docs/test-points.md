# Test points

Applies to: v1

There are 55 test points (TP1 to TP55), taken from the schematic. Each one is either a **loop** (Keystone Electronics part numbers 5005 red and 5006 black, for a scope probe hook or a ground clip) or a **plated-hole test point** (a plain 3.0 mm pad, for a multimeter probe). 25 are loops and 30 are plated-hole points.

Where a signal has two test points, one is a loop (for the scope) and the other is a plated-hole point (for a multimeter), so both can be connected at the same time. The two points are the same net. These are the pairs:

| Net | Loop | Plated-hole point |
|---|---|---|
| +15V | TP4 | TP10 |
| −15V | TP5 | TP9 |
| SIGN | TP17 | TP18 |
| DAC | TP22 | TP23 |
| EPATH | TP24 | TP25 |
| GATE | TP28 | TP29 |
| PUMP | TP34 | TP35 |

The ground points are also a mix of black loops (scope ground clip) and plated-hole points (multimeter). The nets without a pair have one test point only: the type given in the table is the only one available.

## All test points

| TP | Net | Board | Type | What it is |
|---|---|---|---|---|
| TP1 | GND | Power Supply Board | Plated-hole test point | Ground |
| TP2 | +UNREG | Power Supply Board | Plated-hole test point | Unregulated positive supply |
| TP3 | −UNREG | Power Supply Board | Plated-hole test point | Unregulated negative supply |
| TP4 | +15V | Logic Board | Loop, red | +15 V rail |
| TP5 | −15V | Logic Board | Loop, red | −15 V rail |
| TP6 | 12V | Logic Board | Plated-hole test point | 12 V relay rail |
| TP7 | GND | Logic Board | Loop, black | Ground |
| TP8 | GND | Logic Board | Plated-hole test point | Ground |
| TP9 | −15V | Logic Board | Plated-hole test point | −15 V rail |
| TP10 | +15V | Logic Board | Plated-hole test point | +15 V rail |
| TP11 | GND | Logic Board | Plated-hole test point | Ground |
| TP12 | 5V | Logic Board | Plated-hole test point | 5 V logic rail (U7) |
| TP13 | GND | Logic Board | Plated-hole test point | Ground |
| TP14 | VREF | Logic Board | Plated-hole test point | 8.000 V reference (trim with P7) |
| TP15 | GND | Logic Board | Loop, black | Ground |
| TP16 | GND | Logic Board | Plated-hole test point | Ground |
| TP17 | SIGN | Logic Board | Loop, red | Output of the sign stage (U10A); feeds the base current pump and the gate dividers |
| TP18 | SIGN | Logic Board | Plated-hole test point | Output of the sign stage (U10A); feeds the base current pump and the gate dividers |
| TP19 | PINV | Logic Board | Plated-hole test point | Inverting input of the base current pump (U10B) |
| TP20 | GND | Logic Board | Loop, black | Ground |
| TP21 | GND | Logic Board | Plated-hole test point | Ground |
| TP22 | DAC | Logic Board | Loop, red | Output of the step staircase buffer (U2B), 0 to 7 V in 1 V steps |
| TP23 | DAC | Logic Board | Plated-hole test point | Output of the step staircase buffer (U2B), 0 to 7 V in 1 V steps |
| TP24 | EPATH | Logic Board | Loop, red | Emitter path: the DUT emitter node going to the shunt switch SW11 |
| TP25 | EPATH | Logic Board | Plated-hole test point | Emitter path: the DUT emitter node going to the shunt switch SW11 |
| TP26 | GND | Logic Board | Loop, black | Ground |
| TP27 | GND | Logic Board | Plated-hole test point | Ground |
| TP28 | GATE | Logic Board | Loop, red | Gate drive output for FETs (through SW9) |
| TP29 | GATE | Logic Board | Plated-hole test point | Gate drive output for FETs (through SW9) |
| TP30 | GND | Logic Board | Loop, black | Ground |
| TP31 | GND | Logic Board | Plated-hole test point | Ground |
| TP32 | GND | Logic Board | Loop, black | Ground |
| TP33 | GND | Logic Board | Plated-hole test point | Ground |
| TP34 | PUMP | Logic Board | Loop, red | Base current pump node where the range resistors R16 to R19 (SW3) join; routed through SW9 to the base |
| TP35 | PUMP | Logic Board | Plated-hole test point | Base current pump node where the range resistors R16 to R19 (SW3) join; routed through SW9 to the base |
| TP36 | Q3 | Logic Board | Loop, red | Step counter output C (U6), drives U9 |
| TP37 | Q2 | Logic Board | Loop, red | Step counter output B (U6), drives U18 |
| TP38 | Q1 | Logic Board | Loop, red | Step counter output A (U6), drives U19 |
| TP39 | GND | Logic Board | Loop, black | Ground |
| TP40 | GND | Logic Board | Plated-hole test point | Ground |
| TP41 | QB | Logic Board | Plated-hole test point | Base of the relay driver transistor Q4 |
| TP42 | COILNP | Logic Board | Plated-hole test point | Relay coil node of the pole relays K1 to K3 (collector of Q4, flyback diodes D7 to D9) |
| TP43 | GND | Logic Board | Loop, black | Ground |
| TP44 | SYNC | Logic Board | Loop, red | Sync output: NE555 output (U1) before R12 |
| TP45 | GND | Logic Board | Loop, black | Ground |
| TP46 | CLK | Logic Board | Loop, red | Counter clock after the step source switch SW4 |
| TP47 | GND | Logic Board | Plated-hole test point | Ground |
| TP48 | POT | Logic Board | Plated-hole test point | Output of the pot follower (U2A) for the front-panel pot P10 |
| TP49 | GND | Logic Board | Loop, black | Ground |
| TP50 | X | Logic Board | Loop, red | Sweep voltage at the output stage (Q9 / Q5), before R7 and the X connector |
| TP51 | Y | Logic Board | Loop, red | Output of the current amplifier (U16A), before the Y connector |
| TP52 | GND | Logic Board | Loop, black | Ground |
| TP53 | SWITCH | Logic Board | Plated-hole test point | DUT enable button node (SW13, R20 pull-up, C54 debounce), the clock input of the latch |
| TP54 | LATCHO | Logic Board | Plated-hole test point | Latch output (U6B Q0, pin 11): high = DUT enabled |
| TP55 | COILEN | Logic Board | Plated-hole test point | DUT relay coil drive: Q2 gate side, switches the coils of K4 and K5 |
