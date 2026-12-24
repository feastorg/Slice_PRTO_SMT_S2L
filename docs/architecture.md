---
title: "Architecture Overview"
description: "How the SMT prototyping slice is built: the slice core and what it adds."
---

The connectors, the pin map and the limits are in the
[README](https://github.com/feastorg/Slice_PRTO_SMT_S2L#readme).

## The slice core

- **Supply:** +12V from the bus to +5V through U1, an AP63205 buck. It feeds the
  Nano through its 5V pin, and the status LED D1.
- **Grounds:** the bus ground (GNDPWR) and the logic ground (GND) meet only at NT1,
  beside the buck.
- **E-stop:** the bus line reaches D2 through R1 (1 kΩ). R2 (100 kΩ) pulls D2 low,
  so an open line reads stop. Nothing on the board acts on it by itself: the
  sketch must, and so must any circuit you add that can move, heat or switch.
- **Bus:** I2C (A4, A5), INT (D3) and SYNC (D4) go straight to the bus socket.

## What this board adds

- Adapter lands on the front for SOIC (1.27 mm), SSOP (0.65 mm), SOT-23-6 and
  1206 parts, each land with a track to its hole.
- A grid of plated holes at 2.54 mm: the top row is one bus with no net, the
  right-hand column is GND, the rest is free.
- J2-J6, header holes for the Nano's free pins, +5V, 3V3 and GND.
