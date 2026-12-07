# Simulations

Every value on this page comes from LTspice. Nothing has been built or measured yet. Each stage has its own `.asc` file. The `simulations/` folder is not in the repository, only the result images are.

Switches are modelled with `switches.lib` (voltage-controlled switches with contact resistance Rc, open resistance and capacitance). Op-amp models are the TI TL072 and OPAx277; the BD139 and BD140 models were run with hFE set to 100 and 250.

## Summary

| Stage | Result | Verdict |
|---|---|---|
| Staircase DAC | 8 levels within 1 mV (ideal), worst step error 5.5 mV (0.1 % resistors), 0.107 V (2 % resistors) | pass, 2 % marginal |
| Collector source | rise 0.8 µs, overshoot ≤ 0.7 % up to 1 nF, phase margin ≥ 49° up to 470 pF, rings at 10 nF | pass up to about 500 pF |
| Base current pump | Vin/R within 0.3 % at 7 V on all four ranges | pass |
| Gate driver | half-step delay 1.6 µs into 2 nF, ×1 / ×½ / ×1/10, both polarities | pass |
| Y amplifier | 40.1 dB gain, −3 dB at 9.5 to 11.6 kHz | pass, marginal at P12 maximum |
| Sweep output | ±12 V triangle, no crossover distortion | pass |
| Power supply | raw rails 22.1 V minimum, 29.6 V maximum | pass |
| DUT-enable latch | flyback clamped at 12.7 V | pass |
| Power-on reset | 3.35 ms above 3.5 V | pass |

## 1. Staircase DAC

Eight levels from the R-2R ladder, buffered by U2B, with the three ADG419 switches driven by pulse sources in place of the counter.

| Case | Result |
|---|---|
| Ideal parts | every level within 1.0 mV of k × 1 V (level 7 = 6.9991 V) |
| 2 % resistors, 100 Monte Carlo runs | steps 0.912 to 1.107 V, always monotonic, worst step error 0.107 V (2 runs above 0.1 V) |
| 0.1 % resistors, 100 Monte Carlo runs | steps 0.9945 to 1.0042 V, worst step error 5.5 mV |
| 20 µs steps | all 8 levels within 1 mV, return from 7 V to 0 V takes about 10 µs |

The Monte Carlo runs vary every resistor independently, so they are pessimistic: resistors in one network match better than their absolute tolerance.

![Ideal staircase](./images/simulations/stair-dac-tran.png)
![2 % resistors](images/simulations/stair-dac-mc-2pct.png)
![0.1 % resistors](images/simulations/stair-dac-mc-01pct.png)
![20 µs steps](images/simulations/stair-dac-speed.png)

## 2. Collector voltage source (U5B, Q8, Q3)

Step 5 V to 10 V into 100 Ω, 1 kΩ and 10 kΩ (loads confirmed at 100 mA, 10 mA and 1 mA), with 0, 1 nF and 10 nF capacitance.

| CL | Overshoot (hFE 100 / 250) | Rise time |
|---|---|---|
| 0 | 0.2 to 0.4 % | 0.79 to 0.82 µs |
| 1 nF | 0.6 % (100 Ω), 0.6 to 0.7 % (1 k), 2.2 % (10 k) | 0.79 to 0.82 µs |
| 10 nF | sustained oscillation, up to 8.9 % (hFE 100) and 12 % (hFE 250), starting before the step | not meaningful |

Loop gain, measured by breaking the feedback at the inverting input (phase margin at the 0 dB crossover, about 3 MHz):

| CL | Phase margin |
|---|---|
| 0 | 63° |
| 100 pF | 60 to 62° |
| 470 pF | 49 to 57° |
| 1 nF | 37 to 49° |
| 3.3 nF | 18 to 20° |
| 10 nF and above | 3 to 9° (one run about −2°) |

The source is stable with a margin of 45° or more up to about 470 pF, which covers a DUT on short leads. At 1 nF the margin falls below 45° for the 5 V output, and from 3.3 nF it is poor. A series isolation resistor would extend this at the cost of about 1 V per 10 Ω at 100 mA. This is not decided yet.

SW7 closed (booster bypass) into 100 Ω: the output reaches only 2.57 V, about 25.7 mA, which is the intended 25 mA limit.

K2 and SW14 give +10 V, +5 V, −10 V and −5 V. Contact resistance up to 500 mΩ has no visible effect.

![Step with load, hFE 100](images/simulations/collector-tran-load.png)
![Step with load, hFE 250](images/simulations/collector-tran-load-hfe250.png)
![SW7 bypass](images/simulations/collector-tran-bypass.png)
![Loop gain, hFE 100](images/simulations/collector-loop-gain.png)
![Loop gain, hFE 250](images/simulations/collector-loop-gain-hfe250.png)
![K2 and SW14, sweep of the polarity](images/simulations/collector-polarity-range.png)
![K2 and SW14, four output levels](images/simulations/collector-levels.png)

## 3. Base current pump (U10B, SW3)

Improved Howland pump with C44 47 pF across the feedback, loading a 2N3904 base, input 0 to −7 V in 1 V steps.

| Range (SW3) | Current at 7 V |
|---|---|
| 1 mA/V (R18 1 k) | 7.000 mA |
| 100 µA/V (R17 10 k) | 700 µA |
| 10 µA/V (R16 100 k) | 70.0 µA |
| 1 µA/V (R19 1 M) | 7.02 µA |

All ranges are within 0.3 % at 7 V. At 1 V the 100 k range reads 10.16 µA (1.6 % high), still inside 2 %. Contact resistance of 0.5 Ω lowers the 1 mA range by 0.05 %. The pump settles in about 20 µs after each step (time constant 4.7 µs from C44).

Open: on the 1 µA range with Rc of 20 mΩ or 500 mΩ, the reading at 190 µs was 0.49 µA instead of 1 µA, while the 7 V reading is correct. This has not been explained.

![Staircase current, 1 mA/V](images/simulations/base-pump-tran.png)
![All four ranges](images/simulations/base-pump-ranges.png)

## 4. Gate driver (SW5, U4A, U4B, SW8)

The delay from the input to half of the output step is 0.24 µs (100 pF), 0.88 µs (1 nF) and 1.56 µs (2 nF). With SW5 the final output for a 7 V input is 7.0 V, 3.5 V and 0.7 V (×1, ×½, ×1/10). SW8 inverts the output. The delay measurement fails on the ×½, ×1/10 and inverted runs only because the measurement threshold (0.5 V) is not reached; the plots show the correct outputs.

![Gate driver](images/simulations/gate-driver-tran.png)
![Scale switch SW5](images/simulations/gate-driver-scale.png)
![Polarity switch SW8](images/simulations/gate-driver-polarity.png)

## 5. Y amplifier (U16A, SW11)

| P12 | Gain at 1 kHz | Gain at 5 kHz | −3 dB frequency |
|---|---|---|---|
| 0 | 39.24 dB | 38.52 dB | 11.6 kHz |
| 10 k | 40.13 dB | 39.26 dB | 10.5 kHz |
| 20 k | 40.93 dB | 39.91 dB | 9.5 kHz |

The bandwidth is limited by the OPAx277's gain-bandwidth product. At the 500 Hz sweep the gain error is about 0.1 %.

Overdrive with a 5 V pulse: the input clamps at about 0.65 V, the output reaches 14 V and returns to 0 V about 90 µs after the pulse ends.

With SW11, a 1 mA, 10 mA and 100 mA emitter current through the 100 Ω, 10 Ω and 1 Ω shunts all give 10.2 V at the output. Contact resistance in the current path does not change the output.

![Y amplifier gain](images/simulations/y-amp-ac.png)
![Overdrive](images/simulations/y-amp-overdrive.png)
![Shunt ranges](images/simulations/y-amp-shunts.png)

## 6. Sweep output stage (U5A, Q9, Q5)

A ±12 V, 500 Hz triangle into 10 kΩ, 100 Ω and 1 MΩ. The even harmonics are below 7 ppm of the fundamental, so there is no crossover distortion. The total harmonic distortion of 12.09 % is the triangle's own odd harmonics (third harmonic 11.1 %), not distortion of the stage. With SW7 closed into 100 Ω the output limits at about ±2.6 V, the 25 mA mode. The NE555 oscillator is not simulated.

![Sweep output](images/simulations/sweep-output-tran.png)
![SW7 closed into 100 Ω](images/simulations/sweep-output-sw7.png)

## 7. Power supply

Parameters: 20.2 V RMS per winding (18 V rated plus the 12 % typical regulation), 1.5 Ω per winding, loads of 300 mA on the positive and 120 mA on the negative raw rail. The loads are estimates, not a measured budget.

| Mains | Positive raw rail | Negative raw rail |
|---|---|---|
| 90 % | 22.1 to 23.1 V | −23.5 to −24.0 V |
| 100 % | 24.9 to 25.9 V | −26.3 to −26.8 V |
| 110 % | 27.6 to 28.6 V | −29.1 to −29.6 V |

The regulators need about 17 V, so the supply has more than 5 V of margin at 90 % mains. The maximum of 29.6 V is below the 35 V regulator limit and the 50 V capacitor rating. Ripple is about 1.0 V on the positive and 0.4 V on the negative rail. With these loads the 7812 dissipates about 2.5 W at 110 % mains, so the regulators need heatsinks.

![Raw rails](images/simulations/psu-ripple.png)

## 8. DUT-enable latch and power-on reset

The two relay coils are driven by Q2 (BS170). The coil resistance (270 Ω) is an estimate. The manufacturer does not give the coil inductance, so the simulation steps through a range of typical values.

- **Driver:** the drain falls to about 0.3 V when Q2 conducts and the coil current reaches about 42 mA. On turn-off the flyback voltage is clamped at about 12.7 V by D20 and D21, far below the 60 V limit of the BS170.
- **Power-on reset:** the reset node peaks at about 4.75 V and stays above 3.5 V for 3.35 ms, much longer than a CD4520 reset needs. A supply ramp of 20 ms or more would reduce the peak below the logic-high level.

![Latch driver](images/simulations/latch-tran.png)
![Power-on reset](images/simulations/por-tran.png)

## Not simulated

The NE555 oscillator, the CD4520 and CD40106 logic, the regulators (only their dropout), and the switches SW1, SW4, SW6, SW9, SW10, SW12, SW13 and SW15.
