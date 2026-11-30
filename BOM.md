# my_keeb_v2 — Bill of Materials

A wireless split keyboard with 2 × 21 Choc keys, one rotary encoder and one nice!view on each half, and a receiver dongle (Hub).
The quantities below are taken from `my_keeb_v2_kicad/*.kicad_sch` and the footprints in `my_keeb_v2_kicad.kicad_pcb`.

## Electronics

| # | Part | Footprint / Spec | Left | Right | Hub | **Total** | Notes |
|---|------|------------------|:----:|:-----:|:---:|:---------:|-------|
| 1 | PCB panel (Left + Right + Hub, joined by mouse bites) | `my_keeb_v2_kicad.kicad_pcb` | – | – | – | **1 panel** | Single order, break apart at the mouse bites (6× `mousebites_2mm`). Most fabs require a minimum of 5. |
| 2 | SuperMini nRF52840 (nice!nano v2 compatible) | `SuperMini_nRF52840_AH_USBup` | 1 | 1 | 1 | **3** | U2, U3, U4 |
| 3 | Pin headers or sockets for the MCU | 1×12, 2.54 mm | 2 | 2 | 2 | **6 strips** | Skip these if you solder the MCU directly to the board |
| 4 | Choc switches (v1 or v2) | `my_keeb:SW_choc_v1v2_HS_1u` | 21 | 21 | – | **42** | The custom footprint takes both v1 and v2 switches |
| 5 | Kailh Choc hot-swap sockets | CPG135001S30 | 21 | 21 | – | **42** | |
| 6 | Diode, 1N4148W | SOD-123 (`D_SOD-123`) | 21 | 21 | – | **42** | Order about 10 spares, because they are easy to lose |
| 7 | Rotary encoder with push switch, EC11 | `RotaryEncoder_Alps_EC11E-Switch_Vertical` | 1 | 1 | – | **2** | You switched to a shorter encoder: buy the shaft length the case was designed for (the footprint name says H20 mm) |
| 8 | nice!view display | 1×05 header | 1 | 1 | – | **2** | |
| 9 | Female pin socket for nice!view | `PinSocket_1x05_P2.54mm_Vertical` | 1 | 1 | – | **2** | A matching 1×05 male header is usually included with the nice!view |
| 10 | SPDT slide power switch | `SW_SPDT_PCM12` (PCM12SMTR / MSK12C02) | 1 | 1 | 1 | **3** | |
| 11 | JST-PH 2-pin SMD connector, horizontal | `JST_PH_S2B-PH-SM4-TB` | 1 | 1 | 1 | **3** | Mounted on the back of the halves |
| 12 | 3.7 V LiPo battery with JST-PH 2.0 plug | 1S LiPo | 1 | 1 | 1 | **3** | Size it to fit the battery space in the case. **Check the plug polarity before connecting it!** |

## Case and mechanical parts

| # | Part | Qty | Notes |
|---|------|:---:|-------|
| 13 | 3D-printed case, Left + Right | 2 | `my_keeb_v2_kicad.FCStd` |
| 14 | 3D-printed plate, Left + Right | 2 | "Plate Left" / "Plate Right" |
| 15 | 3D-printed cover (MCU + knob), Left + Right | 2 | "Cover Left" / "Cover Right" |
| 16 | 3D-printed Hub case + lid | 1 set | "Hub Case" |
| 17 | M2 screws | ~12 | 12 M2 mounting holes on the panel (5 per half + 2 on the Hub). Measure the length in the CAD model |
| 18 | M2 heat-set inserts or nuts | ~12 | Depends on how the screw posts are printed |
| 19 | Choc keycaps, 1u | 42 | |
| 20 | Encoder knobs | 2 | Must match the encoder shaft (D-shaft or knurled) |
| 21 | Rubber feet (optional) | 8–10 | |

## Totals for ordering

- 3× SuperMini nRF52840
- 42× Choc switches, 42× hot-swap sockets, 42× (+10 spare) 1N4148W SOD-123 diodes
- 2× EC11 encoders, 2× knobs, 2× nice!view, 2× 1×05 female sockets
- 3× PCM12 slide switches, 3× JST-PH SMD connectors, 3× LiPo batteries
- 42× Choc keycaps
- ~12× M2 screws + inserts
- 1× PCB panel order
