# my_keeb_v2

A wireless, low-profile split keyboard with a dongle, two rotary encoders and a 3D-printed case. Both halves send their key presses to a small dongle, and the dongle talks to the computer. It runs on ZMK firmware, has hot-swap switches, and is small enough to carry in a bag every day.

![Case design in FreeCAD](images/image-24.png)

## Why I made it

I use my keyboard every day and take it with me to many places, so I wanted something small, wireless and quiet that can live in my bag. This is my second keyboard: after designing the first one, I found many things I could do much better (and its I/O expander chips made the firmware really hard), so I started again with a simpler, cleaner design.

## What is this keyboard

This is a split keyboard with 3 main parts: the left half, the right half, and a dongle. Both halves send their key presses to the dongle, and the dongle talks to the computer. The dongle does the most power-hungry work, so the batteries in the halves last much longer.

The dongle runs on USB. Its PCB also has an optional battery connector, so it could be used with phones or tablets without a cable (I'm not buying a battery for it in this build).

Each half has a rotary encoder and a spot for a nice!view display. The nice!view uses almost no power, so the battery still lasts a long time. The display is optional: the PCB has the connectors (J1/J2), but I'm not buying it for now.

### Features

- Split, 42 keys: 3×6 per half + 3 thumb keys each (Corne-style layout)
- Wireless: halves → dongle → computer (USB or Bluetooth)
- Kailh Choc V2 hot-swap sockets: switches can be pulled out without soldering
- Uses normal full-size MX keycaps (Choc V2 has an MX-style stem)
- 1 rotary encoder per half: turn = volume / page up-down, press = mute / play-pause
- 110 mAh LiPo battery and a power switch in each half
- Optional nice!view display spot
- ZMK firmware

## Pictures

### 3D model
![Case design in FreeCAD](images/image-24.png)

### PCB
![alt text](images/image-17.png)

### Schematics
![alt text](images/image-31.png)
![alt text](images/image-32.png)
![alt text](images/image-33.png)
![alt text](images/image-34.png)
## Wiring

Everything is on the PCB except the batteries. Each battery comes with a JST SYP plug that doesn't fit, so it is replaced with a JST PH pigtail
Check the polarity with a multimeter before plugging it in: pigtail wire colours are not always standard.

## Hardware

| Part | Details |
|---|---|
| Controller | nRF52840 SuperMini (nice!nano v2 compatible), on sockets so it can be swapped |
| Switches | Kailh Deep Sea Silent Mini Whale (Choc V2, silent tactile) |
| PCB | KiCad 10, 2 boards: main (both halves, 289 × 90 mm) and dongle (26 × 51 mm) |
| Case | Designed in FreeCAD, printed in PETG on an Ender 3 |

## Repository layout

```
my_keeb_v2_kicad/       KiCad project (schematic + PCB)
fab/                    Gerbers for JLCPCB (main board + dongle)
my_keeb_v2_kicad.FCStd  FreeCAD case design
print_files/            STEP + STL of every printed part
software_my_keeb_v2/    ZMK firmware config
.github/workflows/      GitHub Actions firmware build
images/                 Pictures for the README and journal
bom.csv                 Bill of materials
JOURNAL.md              Build journal
```

## How to assemble

1. Solder the diodes, hot-swap sockets, power switches, battery connectors and encoders.
2. Solder the female headers to the PCB and the male pins to the controller; trim the pins flush on top.
3. Replace each battery's plug with a JST PH pigtail (see [Wiring](#wiring)).
4. Print the parts in `print_files/` (case, plate and cover for each half, plus the dongle case and lid).
5. Screw the PCB to the case with M2×4 wafer-head screws, and the lids with M2×5 screws.
6. Flash the firmware, then insert the switches and keycaps.

## How to flash

The firmware is ZMK. GitHub Actions builds it automatically on every push: open the **Actions** tab, pick the latest build and download `firmware.zip`.

To flash a controller: plug it in, double-tap reset, and drag the `.uf2` file onto the drive that appears.

| File | Goes on |
|---|---|
| `my_keeb_v2_dongle` | Dongle |
| `my_keeb_v2_left` | Left half |
| `my_keeb_v2_right` | Right half |
| `settings_reset` | Any part, only if Bluetooth pairing gets stuck |

Layers:
- **Default:** letters
- **Lower:** symbols and numbers
- **Raise:** F-keys, media keys and arrows
- **Super + Lower** / **Super + Raise** toggles that layer on or off

## Known issues

- The thumb keys next to the encoders (CH1 / CH22) don't fit full-size MX keycaps; those two keycaps have to be trimmed on the encoder side.
- The firmware has not been tested on the real hardware yet.
## Credits

- [ZMK Firmware](https://zmk.dev/): keyboard firmware
- [KiCad](https://www.kicad.org/) and [FreeCAD](https://www.freecad.org/) with the KiCad StepUp addon: PCB and case design
- [marbastlib](https://github.com/ebastler/marbastlib): footprints for the Choc switches and the controller
- Corne keyboard: inspiration for the layout

## Bill of materials

See [bom.csv](bom.csv) for the full details, prices and where to buy each part. Prices include VAT and shipping; EUR converted at 1 EUR = 1.16 USD.

| Item | Qty | Part | Supplier | Total (USD) |
|---|---|---|---|---|
| PCBs: main (both halves) + dongle | 5 + 5 | 2-layer FR-4 1.6 mm, HASL with lead, tented vias; main 289 x 90 mm, dongle 26 x 51 mm | JLCPCB | 18.70 |
| PCB shipping | 1 | EuroPacket (DDP: customs paid by JLCPCB) | JLCPCB | 22.47 |
| PCB VAT | 1 | 21% Spanish VAT charged at checkout | JLCPCB | 8.65 |
| Controller | 3 | TENSTAR nRF52840 (nice!nano v2 compatible) | AliExpress | 18.27 |
| Diode | 100 | 1N4148W-DIO, SOD-123 | TME | 3.07 |
| Power switch | 4 | C&K PCM12SMTR, side slide switch | TME | 6.90 |
| Battery connector | 4 | JST PH S2B-PH-SM4-TB(LF)(SN), side-entry SMD | TME | 1.98 |
| TME shipping | 1 | Ground shipping (batteries cannot go by air) | TME | 8.28 |
| Battery | 2 | Akyga LiPo 401230, 3.7 V 110 mAh, protection board, 30 x 12 x 4 mm, JST SYP plug | TME | 12.39 |
| Heat shrink | 5 m | Polyolefin 2:1, 2.4 mm -> 1.2 mm, black | TME | 1.16 |
| JST PH pigtails | 1 kit (30 sets) | JST PH 2.0 2-pin plug (PHR-2) with 150 mm 22AWG red/black wire | Amazon.es | 8.12 |
| Controller sockets | 2 + 2 | Male CONNFLY DS1004-1X40F11 (round machined, 1x40) + female CONNFLY DS1002-01-1X40V13 (round, 1x40) | TME | 9.11 |
| Rotary encoder | 5 | EC11, 20 positions, 5-pin with push switch, 15 mm D (half) shaft, 6 mm | AliExpress | 4.88 |
| Knob | 2 | 3D-printed knob for 6 mm D shaft (~6 mm tall) | Printed (PETG) | 0.00 |
| Switches | 50 | Kailh Deep Sea Silent Mini Whale (Choc V2 / PG1353, silent tactile, 45 gf, 55 gf bump) | AliExpress | 35.54 |
| Hot-swap sockets | 50 | Kailh Choc hot-swap socket CPG135001S30 | AliExpress | 8.65 |
| Keycaps | 97 (set) | Normal (full-size) MX keycaps, transparent black, side-printed, 97-key set | AliExpress | 13.42 |
| Desoldering braid | 1 | Copper solder wick | AliExpress | 2.42 |
| Tweezers | 5 pcs | ESD tweezers set | AliExpress | 2.55 |
| Filament | 1 kg | ELEGOO PETG Fast (Rapid PETG) 1.75 mm 1 kg, black | Amazon.es | 16.23 |
| Screws (PCB to case) | 3 x 50 | M2 x 4 ultra-thin flat head hex socket (LUOTESI) | AliExpress | 7.97 |
| Screws (lids) | 100 | M2 x 5 cheese head DIN 7985, Phillips, zinc | TME | 1.75 |
| **Total** | | | | **212.51** |
