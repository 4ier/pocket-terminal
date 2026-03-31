# Pocket Terminal

A DIY handheld Linux terminal built from a recycled smartphone mainboard.

**8" touchscreen + BlackBerry keyboard + monster battery + 5G = the ultimate pocket computer.**

![Concept Render](docs/concept-render.png)

## Why?

No commercial device offers this combination:
- 8"+ screen for comfortable terminal use
- Physical keyboard with great thumb-typing feel
- Multi-day battery life
- 5G cellular (always online)
- Full Linux environment (Android AVF / Debian VM)
- Under $150 total cost

So we're building one from parts.

## Specs

| Component | Spec |
|-----------|------|
| **Mainboard** | Pixel 7 (Tensor G2, 8GB RAM, 5G) |
| **Screen** | 8" IPS 1200×1920 USB-C portable display |
| **Keyboard** | BlackBerry Q20 keyboard module (i2c + RP2040) |
| **Battery** | 3× 7500mAh LiPo cells = 22,000mAh total |
| **OS** | Android 15+ with AVF (Debian Linux VM) |
| **Enclosure** | 3D printed, ~200×130×35mm |
| **Estimated Cost** | ~¥973 (~$135) |
| **Estimated Battery Life** | 15-23 hours continuous use |

## Architecture

```
┌─────────────────────────────┐
│     8" IPS Touchscreen      │
│     (USB-C DisplayPort)     │
├─────────────────────────────┤
│  BB Q20 Keyboard + Trackpad │
├─────────────────────────────┤
│        Pixel 7 PCB          │
│  Android 15 + AVF Debian VM │
├─────────────────────────────┤
│   3× LiPo + BMS (22Ah)     │
└─────────────────────────────┘
```

### Power Topology

```
Battery Pack (3.7V, 22Ah)
    │
    └── BMS Protection Board (1S 5A)
            │
            └── Pixel 7 PCB (battery pads)
                    │
                    └── USB-C OTG Hub
                         ├── 8" Display (DP + Touch)
                         └── BB Q20 Keyboard (HID)
```

## Bill of Materials

| Part | Description | Source | Est. Price |
|------|-------------|--------|------------|
| Pixel 7 (broken screen) | Tensor G2, 8GB, working mainboard | Xianyu/eBay | ¥400 |
| 8" USB-C touchscreen | 1200×1920 IPS, USB-C one-cable | Taobao | ¥250 |
| BB Q20 keyboard module | i2c interface, RP2040 controller | Taobao | ¥60 |
| LiPo cells × 3 | 3.7V 7500mAh each, ~190×60×8mm | Taobao | ¥120 |
| BMS board | 1S 5A with balance | Taobao | ¥8 |
| USB-C OTG hub | 1-to-3 (display + keyboard + charge) | Taobao | ¥25 |
| 3D printed enclosure | ~200×130×35mm | JLC3DP | ¥80 |
| Wires, screws, misc | | | ¥30 |
| **Total** | | | **¥973** |

## Build Guide

> 🚧 Work in progress

### Phase 1: Validate Core Loop
1. Get a working Pixel 7 mainboard
2. Connect USB-C display → verify DP Alt Mode output
3. Connect BB Q20 keyboard via OTG → verify HID input
4. Boot Android → enable Developer Options → enable Linux terminal (AVF)
5. Inside Debian VM: `apt install nodejs npm && npm i -g openclaw`

### Phase 2: Battery Integration
1. Identify battery pads on Pixel 7 PCB (4 pads: B+, B-, NTC, ID)
2. Wire LiPo pack through BMS to B+/B- pads
3. Verify charging via USB-C (Pixel PMIC handles charge management)
4. Test thermal behavior under load

### Phase 3: Enclosure
1. Measure all components, model in FreeCAD/OpenSCAD
2. Design with ventilation slots, USB-C cutout, SIM tray access
3. Print prototype, iterate fit
4. Final assembly

## Key Resources

- [arturo182/bbq20kbd_i2c_sw](https://github.com/arturo182/bbq20kbd_i2c_sw) — BB keyboard firmware
- [Beepy](https://beepy.sqfmi.com/) — similar concept with Raspberry Pi
- [postmarketOS Pixel 7](https://wiki.postmarketos.org/wiki/Google_Pixel_7_(google-panther)) — alternative Linux option
- [Android AVF docs](https://source.android.com/docs/core/virtualization) — native Linux VM on Android

## Software Stack

```
Android 15+
├── AVF (Android Virtualization Framework)
│   └── Debian Linux VM
│       ├── Node.js 22
│       ├── OpenClaw (AI gateway)
│       ├── tmux, vim, git, etc.
│       └── Full apt package manager
├── Termux (fallback / companion)
└── Standard Android apps (when needed)
```

## License

MIT

## Contributing

This is a personal project, but PRs welcome if you're building one too.
