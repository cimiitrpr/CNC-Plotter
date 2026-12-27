# CNC Plotter — FluidNC & G-code Integration

**CIM Club Collaborative Project**

This repository contains the FluidNC setup instructions, ESP32 machine configuration, and G-code files for the CNC Plotter.

## Folder Structure

```text
.
├── README.md                        # Project overview & GitHub upload guide
├── config.yaml                      # FluidNC ESP32 machine configuration
├── fluidnc/
│   └── README.md                    # FluidNC Web Installer & flashing instructions
└── gcode/
    └── messi image g code.txt       # Inkscape gcodetools G-code output
```

## FluidNC Setup Instructions

All FluidNC flashing, WebUI connection, and config upload steps have been moved to the dedicated folder:

- **[FluidNC Setup & Flashing Instructions](./fluidnc/README.md)**

## Machine Configuration (`config.yaml`)

FluidNC configuration for the ESP32-based 2D CNC Pen Plotter:
- **X & Y axes:** Stepper motors (`steps_per_mm: 40`, `max_travel_mm: 330`, `soft_limits: true`, `max_rate_mm_per_min: 4500`)
  - X: `step_pin: gpio.14`, `direction_pin: gpio.27`
  - Y: `step_pin: gpio.12`, `direction_pin: gpio.13`
- **Z axis (Servo 1 — Pen Up/Down):** `rc_servo` on `gpio.25` (`50 Hz`, `1000–2000 µs`, `max_travel_mm: 5`)
- **Spindle (Servo 2 — Pen Lock/Unlock Clamp):** `rc_servo` on `gpio.26` (`50 Hz`, `500–2500 µs`, `speed_map: 0=0% 180=100%`)

## G-code Files (`gcode/`)

- `gcode/messi image g code.txt` — Inkscape `gcodetools` output (~18,378 lines, 1,239 paths, X: `0–262.1 mm`, Y: `0–286.8 mm`, Z: `-4.0` to `-0.125 mm`, F: `1000–2000 mm/min`).

## Uploading to the CIM Club GitHub Repository

To get proper GitHub contributor credit, make sure your commits use the email address linked to your GitHub account:

```bash
git config user.name "Your Name"
git config user.email "your-github-email@example.com"
```

Then either:
- **Via Git CLI / GitHub Desktop:** Clone the CIM Club repo, copy these files into your assigned folder, `git add .`, `git commit -m "Organize FluidNC instructions and update config and G-code"`, and `git push` (or open a Pull Request).
- **Via GitHub Web UI:** Open the repo → **Add file** → **Upload files** → drag this folder's contents in → commit to a branch / `main`.
