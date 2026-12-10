# String Light Driver

[![Hardware: CERN-OHL-P-2.0](https://img.shields.io/badge/hardware-CERN--OHL--P--2.0-555?style=flat-square)](LICENSE.md)
[![Firmware: MIT](https://img.shields.io/badge/firmware-MIT-555?style=flat-square)](firmware/LICENSE)
[![Docs: CC BY 4.0](https://img.shields.io/badge/docs-CC%20BY%204.0-555?style=flat-square)](LICENSE.md)

An open-source board that makes ordinary battery string lights (fairy lights) smart, for Home Assistant.

You cut off a string's AA battery box and wire the string into this board instead. It runs from a rechargeable 1S LiPo
charged over USB-C, joins Home Assistant as a low-power **Zigbee** light (no cloud, no app), and drives one or two
strings with dimming, effects and auto-off. The board is built around the Seeed **XIAO nRF54LM20A**, whose nPM1300
PMIC handles charging and the fuel gauge, and it is designed for turnkey assembly by **Seeed Fusion PCBA**.

| Top | Bottom |
|---|---|
| <img src="hardware-fresh/renders/board-top.png" width="420" alt="Top of the board: the XIAO nRF54LM20A soldered flat at the left with its USB-C over the edge, the buck-boost and input switch in the middle, the DRV8833 and the 4-way string terminal at the right"> | <img src="hardware-fresh/renders/board-bottom.png" width="420" alt="Bottom of the board: silkscreen labels for the A1/A2/B1/B2 terminals, the SWD and power test pads"> |

*KiCad 3D render of the current board (`hardware-fresh/`). The XIAO is a generic stand-in model; the battery
connector, inductor and terminal block have no 3D model, so only their pads show. Not manufactured yet.*

## Status
- **Current board (`hardware-fresh/`): designed, not yet manufactured.** ERC 0 errors; DRC 0 unconnected, with 4
  intentional courtyard overlaps (tight buck-boost loop). Fabrication files for Seeed Fusion are ready in
  [`hardware-fresh/fab/`](hardware-fresh/fab/); open questions for Seeed are listed in
  [`hardware-fresh/README.md`](hardware-fresh/README.md#questions-for-seeed).
- **Firmware for this board: pending.** The Zigbee firmware in [`firmware/zigbee-nrf/`](firmware/zigbee-nrf/) runs on
  the same XIAO but targets the hand-wired build and the previous v0.4 pin map. The changes and safety rules this board
  needs are listed in [`hardware-fresh/README.md`](hardware-fresh/README.md).
- **Hand-wired prototypes** (XIAO ESP32-C6 + DRV8833 breakout) work in Home Assistant on both ESPHome and Zigbee.

## Key specs (current board)
- **60 x 24 mm, 4 layers** (solid GND plane), 3x M2 holes; sits on the 60 x 38 mm 1S LiPo it runs from.
- **Seeed XIAO nRF54LM20A V1.0**, reflowed flat on its underside pads (USB-C over the left edge). Its **nPM1300**
  charges the cell (500 mA), makes 3.3 V and reports state of charge; one button on the nPM1300's SHPHLD pin wakes the
  board from ship mode and gives press events.
- **TI TPS2116 power mux + TPS63070 buck-boost** for the light supply, adjustable in firmware from about **2.5 V to
  6.9 V** (two ranges, the low 2.5-3.5 V range is the default), so 2xAA, 3xAA and 4xAA strings all get their own
  voltage. Low power runs from the XIAO's 3.3 V output (so the fuel gauge sees the lights); high power (up to 1.5 A)
  runs from the cell. Off, the light path is unpowered (a few µA in total).
- **TI DRV8833** to a **4-way screw terminal** (A1/A2/B1/B2): polarity flipping for two-way "8-function" strings,
  **per-output current sensing** (0.33 Ω shunt per bridge, RC-filtered to the ADC) for a constant-current loop in
  firmware, with the DRV8833's own trip as the hardware backstop.
- **Battery protection:** reverse-polarity FET, 2 A PTC, and a cut-off that rejects 2S (7.4 V) packs. The cell must
  be a **protected 1S Li-ion/LiPo** (own PCM), >= 1000 mAh.
- **Built for Seeed Fusion PCBA:** BOM with Seeed OPL SKUs, centroid, Gerbers and assembly drawing in
  [`hardware-fresh/fab/`](hardware-fresh/fab/).

What changed from v0.4, and why: [`reference/fresh-design-schematics/CHANGES.md`](reference/fresh-design-schematics/CHANGES.md).

## How it was designed (please read)
I'm not an electrical engineer, and much of this project (schematics, layout, simulations, firmware and docs) was
done with AI assistance. The current board was contributed by **Jonas Niesner** in
[PR #1](https://github.com/mrdarrengriffin/string-light-driver/pull/1), also made with AI assistance (Claude Code) and
checked by several rounds of AI model review (power, layout/EMC, DFM/assembly, firmware/system); their findings are
applied or listed with reasons in [`hardware-fresh/README.md`](hardware-fresh/README.md). It has **not** yet had an
independent review by a qualified electrical engineer, and nothing on it has been built or measured. Review
findings are very welcome: open an issue with the
[Design review template](https://github.com/mrdarrengriffin/string-light-driver/issues/new?template=design-review.yml).

## Motivation
I want to make battery-powered string lights (fairy lights) smart, so we can finally get rid of the headache of going
round the house turning them all off, especially at Christmas.

Every December the house fills up with them: on shelves, round mirrors, in jars, on the tree. They're cheap and they go
anywhere because they run on batteries, but they're completely dumb. You forget to switch one off and the batteries are
flat by the next evening. The battery box is tucked away behind something, so changing the mode means fishing it out
and pressing a tiny button until you land on the one you want. Some have a timer, but it runs from whenever you happened
to switch them on. Smart lights do exist, but they're mains or USB powered, or app-only gadgets that don't talk to the
rest of the house.

What I want is for the lights people already own to behave like any other light in Home Assistant:

- on and off with the rest of the room, on a schedule, or when everyone goes to bed;
- a proper auto-off, so a forgotten string never drains its batteries again;
- the original effects (and more), brightness, and the battery level on a dashboard;
- rechargeable over USB-C, at the same brightness as a fresh set of AAs;
- local and private: Zigbee straight into Home Assistant, no cloud and no app.

It's also a small step towards reusing what we already have rather than throwing out working lights to buy "smart" ones.

I work for the [Open Home Foundation](https://www.openhomefoundation.org/), so I work in open source for a living. I
already have a working prototype: a XIAO and a motor-driver breakout, hand-wired into a string light and running in
Home Assistant. The first version ran ESPHome over Wi-Fi and the battery lasted days, which is what pushed it to a
sleepy Zigbee device and, on a friend's advice, to Nordic's nRF54 with its own power-management chip. Now I want to take
that prototype and make my first PCB: a proper, open-source board that people can build themselves or buy to make
their own string lights smart.

I'm not an electrical engineer. I'm learning as I go, and I use AI to help me with the design, the simulations and the
firmware. That's exactly why I'm asking people who know this field to review and validate the work, so that what ships
actually works and is safe. If that's you, [open a design review issue](https://github.com/mrdarrengriffin/string-light-driver/issues/new?template=design-review.yml);
every bit of feedback helps.

<details>
<summary><b>Compatible lights</b></summary>

Most battery string lights are a thin 2- or 3-wire copper string on 2xAA, 3xAA or 3xAAA. Both outputs share one light
supply, so both must be the same string type. You cut off the original battery box and wire the string into the A1/A2
(and B1/B2) terminals. The string type will be a setting in Home Assistant (firmware for this board is pending).

| Type | Original power | Wiring | Supported | Notes |
|---|---|---|---|---|
| Copper/silver micro LEDs (20-100 LEDs) | 2xAA, 3xAA, 3xAAA | 2-wire, one direction | Yes | The most common type. |
| "8-function" strings | 3xAA or USB | 2-wire, two directions (anti-parallel) | Yes | The board flips polarity, so both halves and all effects work. |
| Two-channel strings | 3xAA or USB | 3-wire (common + 2 sets) | Yes | COM = A1, sets = B1 + B2. |
| Two strings at once | any of the above | 2x 2-wire | Yes | A1+A2 and B1+B2, each dimmable on its own. |
| 2xAA strings (3 V) | 2xAA | 2- or 3-wire | Yes | The buck-boost goes below the cell voltage, so they are not overdriven. |
| Coin-cell micro strings | CR2032 | 2-wire, usually no resistor | Yes, with care | Low voltage and current, set in firmware. |
| Solar string lights | small panel + NiMH cell | 2-wire | Yes (the string) | The LEDs are normal; for solar charging use a USB-C solar panel on the board's USB-C. |
| 4xAA strips/strings (6 V) | 4xAA | 2-wire (incl. anti-parallel 8-function) | Yes | Light supply up to 6.9 V. |
| Long sets over ~500 mA (200+ LEDs) | 4xAA or USB | 2-wire | Partly | Limited by the DRV8833 trip and the 1.5 A cell budget, so they run dimmer. |
| Addressable "RGB IC" / "dream colour" | USB 5 V | 2-3 wire data | No | Needs a data signal, not a driver. |
| 4-wire RGB strings | USB / adaptor | 4-wire | No | |
| Mains connectable outdoor sets | 24-31 V transformer | 2-wire | No | Need a higher voltage than the board makes. |

Not sure what you have? Swap the two wires on the original battery box: if the string still lights (other LEDs), it's
two-way; if it goes dark, it's one-way.

</details>

## Firmware
- **Zigbee for the XIAO nRF54LM20A** ([`firmware/zigbee-nrf/`](firmware/zigbee-nrf/), nRF Connect SDK + Nordic's
  Zigbee R23 add-on): dimmable light, 24 effects, auto-off, identify, battery %, Zigbee OTA; works with ZHA and
  Zigbee2MQTT. Builds and passes its unit tests in CI. Variants: the hand-wired build and the v0.4 pin map. **A
  variant for the current board is pending.**
- The earlier **ESP32-C6** builds ([`firmware/zigbee/`](firmware/zigbee/), [`firmware/esphome/`](firmware/esphome/))
  are kept for the hand-wired prototype and the v0.3 board.

Images are attached to each [release](https://github.com/mrdarrengriffin/string-light-driver/releases).

## Repository map
```
hardware-fresh/      CURRENT BOARD: KiCad 10 project (schematic + layout generated by Python scripts)
  fab/               Seeed Fusion files: Gerber zip, BOM, centroid, assembly drawing, quote notes
  renders/           README renders;  render/  layer images;  out/  schematic SVGs
reference/           design notes for the current board (fresh-design-schematics/) and XIAO module notes
firmware/            zigbee-nrf/ (nRF54LM20A), zigbee/ + esphome/ (ESP32-C6, hand-wired build and v0.3)
hardware/            previous board v0.4 (and v0.3 in hardware/v0.3/): see "Previous versions"
case/                3D-printed cases (OpenSCAD) for the hand-wired prototype and the v0.3 board
docs/                source of an old docs site for v0.3: not published, out of date
```

## Previous versions
Kept for reference; not maintained.
- **v0.4** ([`hardware/`](hardware/)): XIAO nRF54LM20A carrier, same 60 x 24 mm outline, TPS61089 boost fixed at
  4.7 / 6.3 V by a DIP switch, one shared current limit. Designed, never ordered; superseded by the current board.
  Its spec, design notes, simulations, AI design review and review package are in `hardware/`
  ([`hardware/review/README.md`](hardware/review/README.md)). A square 58 x 36 mm layout is on branch `v0.4-square`.
- **v0.3** ([`hardware/v0.3/`](hardware/v0.3/)): XIAO ESP32-C6 in sockets, BQ24072 charger, TPS61023 boost,
  55 x 30 mm. Prototypes ordered from JLCPCB, not yet tested. Case in [`case/v0.3-pcb/`](case/v0.3-pcb/).
- **Hand-wired prototype:** XIAO ESP32-C6 + DRV8833 breakout. Case in [`case/prototype/`](case/prototype/).

History: [CHANGELOG.md](CHANGELOG.md). Contributing: [CONTRIBUTING.md](CONTRIBUTING.md).

## Licence
Hardware (`hardware-fresh/`, `hardware/`) CERN-OHL-P-2.0, firmware MIT, docs and images CC BY 4.0; details and
third-party files in [LICENSE.md](LICENSE.md). Copyright Darren Griffin and contributors, 2026.
