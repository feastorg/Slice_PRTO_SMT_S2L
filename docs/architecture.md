---
title: "Architecture Overview"
description: "How the SMT prototyping slice is built: the slice core and what it adds."
---

The connectors, the pin map and the limits are in the
[README](https://github.com/feastorg/Slice_PRTO_SMT_S2L#readme).

## The slice core

- **Supply:** +12V from the bus through D3 to U1, an AP63205 buck that makes +5V. It feeds the
  Nano through its 5V pin, the e-stop buffer and the status LED D1. D3 (B340A) keeps USB power
  from running back through the buck onto the bus. At 2 A out it takes about 0.5 V and 0.5 W, the
  most by its datasheet. Join other 12 V loads to +12V, ahead of D3.
- **Buck enable:** R4 (100 kΩ from +12V, ahead of D3) and R5 (18 kΩ) start the buck at 7.2 to 8.1 V
  on the bus and stop it at 6.0 to 7.4 V, so on USB alone it stays off. Do not join EN to VIN: the
  buck would then run on USB at full duty, and +5V would overshoot to 6 V or more when the Loaf is
  switched on (simulated).
- **Grounds:** the bus ground (GNDPWR) and the logic ground (GND) meet only at NT1,
  beside the buck.
- **E-stop:** the bus line reaches the buffer U2 (74LVC1G17) through R1 (1 kΩ), and U2 drives D2
  through R3 (1 kΩ). R2 (100 kΩ) pulls U2's input low, so an open line reads stop. A sketch
  cannot drive the bus line. Nothing on the board acts on a stop by itself: the sketch must. A
  circuit you add that can move, heat or switch needs its own hardware gate on `ESTOP_BUF`: solder to
  R3's pad beside U2, on the back.
- **Bus:** I2C (A4, A5), INT (D3) and SYNC (D4) go to the bus socket through the solder
  jumpers JP1-JP4.

## What this board adds

- Adapter lands on the front for SOIC (1.27 mm), SSOP (0.65 mm), SOT-23-6 and
  1206 parts, each land with a track to its hole.
- A grid of plated holes at 2.54 mm: the top row is one bus with no net, the
  right-hand column is GND, the rest is free.
- J2-J6, header holes for the Nano's free pins, +5V, 3V3 and GND.
