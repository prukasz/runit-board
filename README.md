<div align="center">

# runIT board

**The runIT demo board, revision v0.1.**<br>
An ESP32-S3 board that runs motors, servos and sensors from 5 V to 20 V, measures what they draw and protects itself.

![Revision](https://img.shields.io/badge/revision-v0.1-blue)
![Status](https://img.shields.io/badge/status-archived%20proof%20of%20concept-lightgrey)
![License: GPL v3](https://img.shields.io/badge/license-GPL%20v3-blue)
![Altium Designer](https://img.shields.io/badge/designed%20in-Altium%20Designer-a5915f)

</div>

<p align="center">
  <img src="docs/images/runit-board-top.png" alt="The runIT board v0.1, top view" width="420">
</p>

> [!NOTE]
> v0.1 is a proof of concept. It was built to prove the [runIT](https://github.com/prukasz/runit-project) firmware and
> app on real hardware with real loads. runIT runs on any ESP32 board, so this one is a demo and a reference, not a
> requirement.
>
> This repository is an archive: the design files are kept exactly as they were when the board was built, and they
> are not changed. A later revision, if there is one, starts as a new design.

## What is on it

- **Power outputs**: four H-bridges, up to 20 V and 5 A, for motors and actuators
- **Inputs that take 20 V**: eight analog and digital inputs, no level shifting needed
- **Two adjustable power supplies**: 4.5 V to 20 V, for the board's outputs or as a bench supply
- **Power from anywhere**: USB-C PD up to 20 V / 5 A, or a 5 V to 20 V battery or adapter, or both at once
- **Eight servo and ESC channels** on standard 3-pin headers
- **Protected on every side**: e-fuses, reverse polarity, ESD, current limits and power alerts
- **ESP32-S3** with Wi-Fi and Bluetooth, plus free GPIO, I2C, SPI and UART for anything else

### Main parts

The firmware drives each of these parts. The app describes the whole board in its profile
`runit-board-r1.runit-board.json` (in `runit-app/profiles`), so nothing has to be set up by hand.

| Part | Role |
| --- | --- |
| ESP32-S3-WROOM-1U (N16R8) | Microcontroller module: Wi-Fi, Bluetooth, the runIT firmware |
| AP33772S | USB-C Power Delivery sink, up to 20 V |
| TPS55289 (×2) | Buck-boost converters: the two adjustable rails |
| TPS259474 | E-fuse with current limit |
| LM73100 | Ideal diode with input protection |
| INA3221 | Voltage and current monitor for the power rails |
| DRV8962 (×2) | Motor drivers for the power outputs |
| Power multiplexers (×2) | Choose the supply of each motor driver |
| DAC53202 | Sets the reference (current limit) of the motor drivers |
| ADS7128 | ADC for the 20 V tolerant inputs |
| PCA9685 | PWM expander for the servo and ESC channels |
| TCA6424A | GPIO expander for enables, faults and alerts |

## Repository layout

```text
runit-board/
├── altium/                       the Altium Designer project, the sources of the board
│   ├── PBL4_2026L_runIT.PrjPcb   open this
│   ├── *.SchDoc                  schematic sheets
│   ├── PCB.PcbDoc                the board layout
│   ├── PCB.PCBDwf                the assembly drawing (Draftsman)
│   ├── *.SchLib, *.PcbLib        symbol and footprint libraries
│   └── Job1.OutJob               the output job: schematic PDF, Gerber, drill, BOM
├── fabrication/                  what was sent to production for v0.1
│   ├── gerber/                   Gerber files
│   ├── drill/                    NC drill files and the drill report
│   └── bom/                      bill of materials
└── docs/
    ├── runit-board-schematic.pdf the full schematic
    ├── images/                   renders of the board
    └── reports/                  the design rule check report
```

## Schematic

[`docs/runit-board-schematic.pdf`](docs/runit-board-schematic.pdf) holds every sheet. The design is hierarchical, with
`MainAssembly.SchDoc` at the top:

| Sheet | What it holds |
| --- | --- |
| `MainAssembly` | Top level: how the blocks below connect |
| `PowerAssembly` | Power input and the supply rails |
| ├ `USBPD` | USB-C Power Delivery input |
| ├ `DCDCreg` | Adjustable buck-boost rail (used twice) |
| └ `DCDC3` | The low-voltage supply for the logic |
| `MCU` | ESP32-S3, USB and programming |
| `PWMExpander` | Servo and ESC channels |
| `GPIOExpander` | Expander for control and fault lines |
| `PowerOutputsAssembly` | The power outputs |
| ├ `DRVPowerOutputs` | Motor driver (used twice) |
| ├ `MuxVM` | Motor supply selection (used twice) |
| └ `DAC` | Current limit setting |
| `ADCHighVoltageInputsSchDoc` | The 20 V tolerant inputs |

## Opening the design

1. Open `altium/PBL4_2026L_runIT.PrjPcb` in Altium Designer. The libraries are part of the project, so no extra library
   setup is needed.
2. `Job1.OutJob` makes every output. It still holds the output paths of the computer the board was designed on: point
   them at your own folder before you run it. Altium's output folders (`Project Outputs for */`) are ignored by git.

## Manufacturing

`fabrication/` is the set that v0.1 was made from:

| File | Layer |
| --- | --- |
| `PCB.GTL` / `PCB.GBL` | Top / bottom copper |
| `PCB.G1` / `PCB.G2` | Inner copper layers 1 and 2 (four layers in all) |
| `PCB.GTS` / `PCB.GBS` | Top / bottom solder mask |
| `PCB.GTO` / `PCB.GBO` | Top / bottom silkscreen |
| `PCB.GKO` | Board outline |
| `PCB.GM` | Mechanical layer |
| `PCB.GD1` | Drill drawing |
| `drill/PCB-RoundHoles.TXT`, `drill/PCB-SlotHoles.TXT` | NC drill, round holes and slots |

> [!IMPORTANT]
> The Gerber files and the drill files were generated on different dates. Before you order boards, run
> `Job1.OutJob` again from `PCB.PcbDoc` and check the new set in a Gerber viewer.

## Part of runIT

This board is one part of [runIT](https://github.com/prukasz/runit-project):
[runit-esp](https://github.com/prukasz/runit-esp) is the firmware and [runit-app](https://github.com/prukasz/runit-app)
is the app. Report board issues in this repository.

## Authors

Designed by Łukasz Gójski and Jakub Howorus.

## License

The design files, the fabrication files and the documentation of the runIT board are licensed under the
[GNU General Public License v3.0](LICENSE).

Copyright © 2026 Łukasz Gójski and Jakub Howorus.
