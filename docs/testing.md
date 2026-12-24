---
title: "Testing Instructions"
description: "First checks for the SMT prototyping slice."
---

No board has been built, so there are no bench records yet, and there is no
firmware to test.

## First board

1. Before power, without the Nano: no short from +12V or +5V to GND.
2. On 12 V, still without the Nano: +5V reads 4.9 to 5.1 V.
3. Fit the Nano and load a sketch that prints D2, read with
   `pinMode(2, INPUT)` and no pull-up. With the e-stop line open or
   low it reads LOW, with 5 V on the line HIGH.
4. Light D1 from D5.
5. With a meter: the 16 pads marked BUS are joined, and not to GND or +5V.
6. Take the 12 V off, join 1 kΩ from +12V to GND and plug USB into the Nano. +12V reads under
   0.5 V: D3 blocks.
7. Take the 1 kΩ off and leave USB in. Switch the 12 V on, with an oscilloscope on +5V: the peak stays
   under 5.5 V.
