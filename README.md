# Prototyping Slice, SMT Components (PRTO_SMT)

PRTO_SMT is a prototyping slice for trying out surface-mount parts on a
slice before they get a board of their own. It carries the slice core
(bus socket, Nano, 12 V to 5 V buck, status LED and e-stop buffer) and a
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
| J2, 2×5 | D6 D7 D8 D9 D10 / GND | D6, D7, D8, D9, D10, each beside a GND pin |
| J3, 2×3 | D11 D12 D13 / GND | D11, D12, D13, each beside a GND pin |
| J4, 2×10 | 5V GND | +5V from the buck on one row, GND on the other |
| J5, 2×6 | A7 A6 A3 A2 A1 A0 / GND | A7, A6, A3, A2, A1, A0, each beside a GND pin |
| J6, 2×2 | 3V3 GND | +3.3V (the Nano's 3V3 pin) on one row, GND on the other |

The Nano's 3V3 pin gives 50 mA at most, from its FT232RL (Arduino A000005
datasheet, power tree). Use the +5V headers and your own regulator for more.

**The top row is a bus.** The 16 square pads along the top edge, marked BUS, are
joined to each other and to nothing else.

**Ground in the grid** is only the column at the right edge, 12 pads marked GND.
Every other grid pad stands alone.

**30 V DC at most, never mains,** on the grids and the adapters.

**The adapters** (SOIC, SSOP, SOT-23-6 and 1206): each land goes to its own hole.
The two 1206 places in one adapter are in series, and the joint between them has
no hole.

## Nano pin map

| Pin | Net | Purpose |
| --- | --- | --- |
| D2 | E_STOP_D2 | E-stop input, LOW = stop, through the buffer U2 |
| D3 | INT/D3 | bus INT, through JP3 |
| D4 | SYNC/D4 | bus SYNC, through JP4 |
| D5 | LED | WS2812B status LED |
| D6-D13 | D6-D13 | J2 and J3 |
| A0-A3, A6, A7 | A0-A3, A6, A7 | J5 |
| A4 | I2C_DAT/A4 | bus I2C SDA, through JP2 |
| A5 | I2C_CLK/A5 | bus I2C SCL, through JP1 |

**D2 is the stack's e-stop. Never make it an output and never switch its pull-up on. Do not run
example sketches that use pins 2 to 5:** D3, D4 and D5 are INT, SYNC and the status LED.
U2 keeps such a sketch from holding the other Slices at run, but this Slice would no longer see a stop.

JP1–JP4, named on the silkscreen beside "JP: BUS", are solder jumpers, bridged
as made. Cut one to free its Nano pin from the bus.

## Status

- Built: not yet built. The silkscreen title, on the back, reads
  `BREAD Slice / Prototyping / SMT Components / SLC_PRTO_SMT / G3 r1 12-2026`.
- Hand parts: A1 (Arduino A000005) in two 1x15 2.54 mm female headers (Sullins PPTC151LFBN-RC or
  equal), D1 and J1 (Sullins PPTC101LGBN-RC). JLC places the other 15 parts, all on the back.
- Assembly: snap the JLC panel's rails off and sand the edge before soldering
  the hand parts; a break-off tab sits partly in front of D1.
- Tested: no bench records yet.
- Known issues:
  [#7](https://github.com/feastorg/Slice_PRTO_SMT_S2L/issues/7) (the
  template's input parts, which this board lacks).

## Use

**Fit the Loaf's printed guide, supply off, and check that pin 1 meets pin 1.** One pin off puts 12 V
on the bus lines.

**USB does not feed the Loaf.** On USB alone, everything on this Slice's +5V runs from the PC's
port. The Nano's own fuse is 500 mA. D3 keeps USB off the +12V bus, apart from its leakage
(B340A: 0.5 mA at most at 25 °C, 20 mA at 100 °C), and the buck stays off until the bus has 7 to 8 V.

Firmware: only a bench test sketch, a PlatformIO project in `firmware/`. Once a
second it prints the e-stop input on serial and shows it on the status LED, for the
steps of [`docs/testing.md`](docs/testing.md). It has not run on hardware.
The board is a base for whatever circuit is built on it. The sketch for that must
read the e-stop (D2 on a Nano) with no internal pull-up, as
[Slice firmware](https://github.com/feastorg/bread-infra/blob/main/spec/slice/firmware.md#e-stop-input)
requires of a G3 board.
