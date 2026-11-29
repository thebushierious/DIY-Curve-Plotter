# Cables and wiring

Lengths are starting values for a case about 250 mm to 300 mm wide; cut to the real routing and add about 50 mm of service loop. Colours are a convention for this project; only the mains colours are required.

| Run | Wire | Colours | Length | Ends |
|---|---|---|---|---|
| Mains inlet to fuse, switch and transformer primary | H05V-K 0.75 mm² to 1 mm² (300/500 V) | line brown, neutral blue | 150 mm to 250 mm | Insulated 6.3 mm Faston terminals, heat-shrink over the lugs |
| Protective earth: inlet to case earth stud, and stud to each metal panel | H05V-K 1 mm² | green/yellow | 100 mm to 200 mm | Ring terminals, toothed washer, bare metal |
| Transformer secondary to J8 | 18 AWG (1 mm²) silicone | L1 and L2 yellow, centre tap black | 150 mm to 250 mm | Ferrules 1 mm² (J8 pin 2 is the centre tap; the two ends are interchangeable) |
| Power board J2 to Logic board J5 | 22 AWG | +15 V red, −15 V violet, +12 V orange, ground black (three wires: pins 2, 4, 6) | 100 mm to 200 mm | JST XH housing XHP-6 and SXH-001T-P0.6 contacts; crossed (pin n to pin 7−n) |
| Logic board J6 to DUT board J7 | 22 AWG | C red, E green, B white, GUARD yellow (twist B with GUARD) | 150 mm to 300 mm | Mini-Fit Jr housing 39-01-2040 and 39-00-0038 contacts (24 AWG to 18 AWG); crossed (pin n to pin 5−n) |
| Main unit X output (J3) to the high-voltage box sweep input (v2) | RG-58 BNC to BNC, 50 Ω | any | 1 m | BNC |
| Test leads for the banana jacks J12 (C), J17 (B), J18 (E) | Shrouded 4 mm banana leads with clips (mini-grabber or hook) | C red, B yellow, E black (the jack colours) | 0.5 m to 1 m | Plug and clip |
| BNC: X, Y and Sync to the oscilloscope | RG-58 BNC to BNC, 50 Ω | any | 1 m each (one each for X and Y, one for Sync if used) | BNC |
| Front-panel switches and pots (if wired) | 0.25 mm² (24 AWG) hook-up wire | one colour per function | cut per switch | Solder, heat-shrink |

The BNC jacks (112575) are the vertical panel-mount type soldered to the Logic board, so no coax is needed inside the case.
