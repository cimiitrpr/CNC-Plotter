# CNC Plotter — FluidNC, Circuit, CAD & G-code

**CIM Club Collaborative Project**

Root documentation for the 2D CNC Pen Plotter repository. Each folder keeps its own detailed `README.md` and source files; use this file as the top-level map and setup order.

## Repository Structure

```text
.
├── README.md                  # Main repository overview & workflow (this file)
├── config.yaml                # ESP32 FluidNC machine configuration
├── cad/
│   └── README.md              # SolidWorks 2026 Google Drive link & extraction guide
├── circuit/
│   ├── README.md              # Fritzing wiring instructions & external parts guide
│   ├── CNC Plotter Circuit.fzz
│   ├── CNC Plotter Circuit.png
│   ├── NodeMCU WROOM ESP 32.fzpz
│   ├── DM860A Stepper Motor Driver.fzpz
│   ├── DC_DC_XL4016.fzpz
│   └── TXS0108E module.fzpz
├── fluidnc/
│   └── README.md              # FluidNC Web Installer, flashing & WebUI guide
└── gcode/
    └── messi image g code.txt # Inkscape gcodetools output (~18,378 lines)
Hardware & Configuration Summary
Controller / Firmware: ESP32 (NodeMCU WROOM) running FluidNC (config.yaml)

X & Y Axes (Steppers): steps_per_mm: 40, max_travel_mm: 330, soft_limits: true, max_rate_mm_per_min: 4500

X: step_pin: gpio.14, direction_pin: gpio.27

Y: step_pin: gpio.12, direction_pin: gpio.13

Z Axis (Servo 1 — Pen Up/Down): rc_servo on gpio.25 (50 Hz, 1000–2000 µs, max_travel_mm: 5)

Spindle (Servo 2 — Pen Lock/Unlock Clamp): rc_servo on gpio.26 (50 Hz, 500–2500 µs, speed_map: 0=0% 180=100%)

Power & Conditioning (see circuit/): Stepper drivers (DM860A), DC-DC XL4016 converter, TXS0108E level shifter

How to Use This Repository
Mechanical Reference (cad/README.md)

Download the SolidWorks 2026 ZIP archive from the Google Drive link in cad/README.md.

Extract all files into one folder so assembly references stay intact, then open the .sldasm in SolidWorks 2026 or newer.

Wiring & Power Verification (circuit/README.md)

Quick visual check: open circuit/CNC Plotter Circuit.png (no Fritzing required).

Full edit/view: install Fritzing, import the four .fzpz parts (File → Open into your library/Mine bin), open CNC Plotter Circuit.fzz, and switch to Breadboard view.

Firmware & Config (fluidnc/README.md + config.yaml)

Follow fluidnc/README.md to flash FluidNC, connect via WebUI, and upload config.yaml.

Verify X/Y travel, soft limits, and both RC servos before clamping a pen.

G-code Execution (gcode/)

gcode/messi image g code.txt is an Inkscape gcodetools export (~18,378 lines, 1,239 paths; X: 0–262.1 mm, Y: 0–286.8 mm, Z: -4.0 to -0.125 mm, F: 1000–2000 mm/min).

Confirm bed dimensions, Z-zeroing, and pen-clamp state before starting a full plot.

Notes on Sub-READMEs & Maintenance
Keep flashing steps, Fritzing import notes, and Drive links inside their respective folder README.md files.

Whenever you edit config.yaml pins or servo limits, cross-check circuit/CNC Plotter Circuit.fzz and circuit/CNC Plotter Circuit.png so wiring and firmware stay in sync.
