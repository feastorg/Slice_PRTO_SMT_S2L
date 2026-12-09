# Prototyping Slice, SMT Components (PRTO_SMT)

PRTO_SMT is a prototyping slice for trying out surface-mount parts on a
slice before they get a board of their own. It carries the slice core
(bus socket, Nano, 12 V to 5 V buck, status LED and E-stop input) and a
field of through-hole prototyping pads at SMT pitches: twelve
SOIC (1.27 mm) rows, eight SSOP (0.65 mm) rows, two SOT-23-6 sites and
four dual 1206 sites, plus 2.54 mm grids (twelve 4×4, one 4×3), three of
them tied to GND. Pin headers bring out the Nano's free pins and the +5V
and +3.3V rails, each against GND. [`docs/README.md`](docs/README.md)
cites Olimex's SMT-PROTOBOARD as the reference.

**Board:** S, 70 × 100 mm · **MCU:** Arduino Nano ·
**Generation:** G3 · details in [`slice.yaml`](slice.yaml)

**Site:** [schematic, board renders, fab outputs and case](https://feastorg.github.io/hardware/Slice_PRTO_SMT_S2L/)

## Connections

The breakout headers are 2.54 mm double rows beside the Nano. They have
no reference designators on the board; in each, one row carries the
signals and the other GND, and the silkscreen marks the GND side.

| Ref | Label on the board | What it carries |
| --- | --- | --- |
| 2×5 header | GND / D10 | D6, D7, D8, D9, D10, each beside a GND pin |
| 2×3 header | D11 GND | D11, D12, D13, each beside a GND pin |
| 2×10 header | 5V GND | +5V from the buck on one row, GND on the other |
| 2×6 header | A0 GND | A7, A6, A3, A2, A1, A0, each beside a GND pin |
| 2×2 header | 3V3 GND | +3.3V (the Nano's 3V3 pin) on one row, GND on the other |

## Nano pin map

| Pin | Net | Purpose |
| --- | --- | --- |
| D2 | E_STOP_D2 | E-stop input, LOW = stop: bus E_STOP through R1 (1k), 100k pull-down R2 |
| D3 | INT | bus INT |
| D4 | SYNC | bus SYNC |
| D5 | LED | WS2812B status LED |
| D6-D13 | D6-D13 | 2×5 and 2×3 headers |
| A0-A3, A6, A7 | A0-A3, A6, A7 | 2×6 header |
| A4 / A5 | I2C_DAT / I2C_CLK | bus I2C |

## Status

- Built: not yet built. The silkscreen title, on the back, reads
  `BREAD Slice / Prototyping / SMT Components / SLC_PRTO_SMT / R1 11-2026`.
- Tested: no bench records yet.
- Known issues:
  [#7](https://github.com/feastorg/Slice_PRTO_SMT_S2L/issues/7) (core
  v1 follow-ups: buck value text, part numbers, silk title, template
  parts this board lacks).

## Use

Firmware: none; the board is a base for whatever circuit is built on it.
A sketch for it must read the e-stop (D2 on a Nano) with no internal
pull-up, as
[Slice firmware](https://github.com/feastorg/bread-infra/blob/main/spec/slice/firmware.md#e-stop-input)
requires of a G3 board.
