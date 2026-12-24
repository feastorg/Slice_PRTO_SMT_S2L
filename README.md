# Prototyping Slice, SMT Components (PRTO_SMT)

PRTO_SMT is a prototyping slice for trying out surface-mount parts on a
slice before they get a board of their own. It carries the slice core
(bus socket, Nano, 12 V to 5 V buck, status LED and E-stop input) and a
field of through-hole prototyping pads at SMT pitches: twelve
SOIC (1.27 mm) rows, eight SSOP (0.65 mm) rows, two SOT-23-6 sites and
four dual 1206 sites, plus 2.54 mm grids (twelve 4×4, one 4×3), with one
column of 12 pads tied to GND. Header holes bring out the Nano's free pins and the +5V
and +3.3V rails, each against GND. [`docs/README.md`](docs/README.md)
cites Olimex's SMT-PROTOBOARD as the reference.

**Board:** S, 70 × 100 mm · **MCU:** Arduino Nano ·
**Generation:** G3 · details in [`slice.yaml`](slice.yaml)

**Site:** [schematic, board renders, fab outputs and case](https://feastorg.github.io/hardware/Slice_PRTO_SMT_S2L/)

## Connections

The breakout headers J2-J6 are 2.54 mm double rows of holes beside the Nano.
The board comes with no header in them: solder wires in, or fit pins or
sockets to suit the circuit. Straight pins are Sullins PRPC0nnDAAN-RC, with
nn the pins per row (PRPC005DAAN-RC for J2). The references are not printed on
the board and the headers are not on the schematic; in each, one row carries
the signals and the other GND, and the silkscreen marks the GND side.

| Ref | Label on the board | What it carries |
| --- | --- | --- |
| J2, 2×5 | GND / D10 | D6, D7, D8, D9, D10, each beside a GND pin |
| J3, 2×3 | D11 GND | D11, D12, D13, each beside a GND pin |
| J4, 2×10 | 5V GND | +5V from the buck on one row, GND on the other |
| J5, 2×6 | A0 GND | A7, A6, A3, A2, A1, A0, each beside a GND pin |
| J6, 2×2 | 3V3 GND | +3.3V (the Nano's 3V3 pin) on one row, GND on the other |

The Nano's 3V3 pin gives 50 mA at most, from its FT232RL (Arduino A000005
datasheet, power tree). Use the +5V headers and your own regulator for more.

**The top row is a bus.** The 16 square pads along the top edge, marked BUS, are
joined to each other and to nothing else.

**Ground in the grid** is only the column at the right edge, 12 pads marked GND.
Every other grid pad stands alone.

**The adapters** (SOIC, SSOP, SOT-23-6 and 1206): each land goes to its own hole.
The two 1206 places in one adapter are in series, and the joint between them has
no hole.

## Nano pin map

| Pin | Net | Purpose |
| --- | --- | --- |
| D2 | E_STOP_D2 | E-stop input, LOW = stop: bus E_STOP through R1 (1k), 100k pull-down R2 |
| D3 | INT | bus INT |
| D4 | SYNC | bus SYNC |
| D5 | LED | WS2812B status LED |
| D6-D13 | D6-D13 | J2 and J3 |
| A0-A3, A6, A7 | A0-A3, A6, A7 | J5 |
| A4 / A5 | I2C_DAT / I2C_CLK | bus I2C |

## Status

- Built: not yet built. The silkscreen title, on the back, reads
  `BREAD Slice / Prototyping / SMT Components / SLC_PRTO_SMT / G3 r1 12-2026`.
- Hand parts: A1 (Arduino A000005), D1 and J1 (Sullins PPTC101LGBN-RC).
- Assembly: snap the JLC panel's rails off and sand the edge before soldering
  the hand parts; a break-off tab sits partly in front of D1.
- Tested: no bench records yet.
- Known issues:
  [#7](https://github.com/feastorg/Slice_PRTO_SMT_S2L/issues/7) (the
  template's input parts, which this board lacks).

## Use

**Do not plug USB into a Slice that sits in an unpowered Loaf.** USB feeds the
Nano's +5V. From there current runs back through the buck (L1, then U1's
internal switch) onto the +12V bus, at about 4 V by calculation. Every Slice in
the Loaf shares that bus, so one laptop port may try to power them all. Power
the Loaf first, or take the Slice out.

Firmware: none; the board is a base for whatever circuit is built on it.
A sketch for it must read the e-stop (D2 on a Nano) with no internal
pull-up, as
[Slice firmware](https://github.com/feastorg/bread-infra/blob/main/spec/slice/firmware.md#e-stop-input)
requires of a G3 board.
