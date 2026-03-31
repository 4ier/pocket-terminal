# Pocket Terminal — Wiring Guide

## Overview

The system has three main subsystems connected through a USB-C OTG hub:

1. **Power** — LiPo battery pack → BMS → Pixel 7 PCB
2. **Display** — Pixel 7 USB-C → Hub → 8" display (DP Alt Mode + touch HID)
3. **Input** — BB Q20 keyboard → RP2040 → USB HID → Hub → Pixel 7

## 1. Battery Wiring

### Pixel 7 Battery Pads

The Pixel 7 mainboard has a battery connector (typically a small flex cable connector).
Key pins:
- **B+** — Positive (3.7-4.35V)
- **B-** — Ground
- **NTC** — Thermistor (10kΩ NTC to ground; required for charging)
- **ID** — Battery identification (may need a specific resistor)

### LiPo Pack Assembly

```
Cell 1 (7500mAh) ──┐
Cell 2 (7500mAh) ──┤── Parallel ── BMS 1S 5A ── Pixel 7 B+/B-
Cell 3 (7500mAh) ──┘
```

- All cells in **parallel** (1S configuration, 3.7V nominal)
- BMS handles over-charge, over-discharge, short circuit protection
- Total capacity: ~22,000mAh / ~81Wh

### NTC Thermistor

The Pixel PMIC won't charge without a valid NTC reading.
- Solder a 10kΩ NTC thermistor between NTC and B- pads
- Mount the thermistor near the battery pack for actual temp sensing
- Without NTC: phone may boot but won't charge the battery

### Wiring Diagram

```
  ┌─────────────────────────────────────┐
  │          LiPo Pack (1S 22Ah)        │
  │  ┌──────┐ ┌──────┐ ┌──────┐        │
  │  │Cell 1│ │Cell 2│ │Cell 3│        │
  │  │7500  │ │7500  │ │7500  │        │
  │  └──┬┬──┘ └──┬┬──┘ └──┬┬──┘        │
  │     ││       ││       ││           │
  │     └┤───────┤────────┤┘  Parallel │
  │      │  B+   │  B-                  │
  └──────┼───────┼──────────────────────┘
         │       │
    ┌────┴───────┴────┐
    │  BMS 1S 5A      │
    │  (protection)   │
    └────┬───────┬────┘
         │       │
    B+   │       │  B-
    ─────┘       └─────── NTC (10kΩ to B-)
         │       │    │
    ┌────┴───────┴────┴───┐
    │    Pixel 7 PCB       │
    │    Battery Connector │
    └──────────────────────┘
```

## 2. Display Connection

Simple — USB-C to USB-C:

```
Pixel 7 USB-C ──→ USB-C Hub Port 1 ──→ 8" Display USB-C
                                        (carries DP video + touch data + 5V power)
```

- Pixel 7 supports USB-C DisplayPort Alt Mode
- Most 8" portable displays accept single USB-C for video + touch + power
- If the display needs more power than the hub provides, use a powered hub or separate power

## 3. Keyboard Connection

```
BB Q20 Keyboard
    │ (i2c: SDA, SCL, 3.3V, GND)
    │
┌───┴────────┐
│ RP2040     │
│ (firmware: │
│  bbq20kbd) │
└───┬────────┘
    │ USB (HID device)
    │
USB-C Hub Port 2 ──→ Pixel 7 (OTG)
```

### BB Q20 Pinout (i2c module)

| Pin | Function |
|-----|----------|
| SDA | i2c Data |
| SCL | i2c Clock |
| VCC | 3.3V |
| GND | Ground |
| INT | Interrupt (optional) |

Flash the RP2040 with [bbq20kbd_i2c_sw](https://github.com/arturo182/bbq20kbd_i2c_sw) firmware.
The RP2040 enumerates as a standard USB HID keyboard — Android picks it up automatically.

## 4. USB-C Hub Topology

```
                    ┌─── Port 1: 8" Display (DP + Touch)
Pixel 7 USB-C ──→  Hub
                    ├─── Port 2: BB Keyboard (HID)
                    └─── Port 3: USB-C PD In (charging passthrough)
```

Requirements for the hub:
- Must support **DP Alt Mode passthrough** (not all hubs do!)
- Must support **OTG** (host mode for keyboard)
- Recommended: hub with PD passthrough for charging while using

## Safety Notes

⚠️ **LiPo batteries are dangerous if mishandled.**
- Never short-circuit cells
- Always use a BMS
- Don't puncture, bend, or overheat cells
- Charge at ≤1C (22A pack → max 22A charge, but Pixel PMIC limits to ~3A anyway)
- Store at 3.7-3.8V per cell if not using for extended periods
