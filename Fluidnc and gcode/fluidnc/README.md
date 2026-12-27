# FluidNC Setup & Flashing Instructions

Instructions for flashing **FluidNC** onto the ESP32 controller and loading the plotter's configuration file.

## 1. Installing FluidNC (Web Installer)

FluidNC is flashed directly onto the ESP32 controller using the official browser-based installer:

**FluidNC Web Installer:** https://installer.fluidnc.com/

### Steps
1. Open https://installer.fluidnc.com/ in a Web Serial-compatible browser (**Chrome** or **Edge**).
2. Connect the ESP32 board to your computer via USB (make sure no other serial terminal or G-code sender is using the port).
3. Click **Connect** and select the ESP32 COM/serial port.
4. Choose the latest **FluidNC** release (select the **Wi-Fi** variant if using the WebUI, or the **BT** variant if using Bluetooth).
5. On a fresh board, flash the firmware and install the default filesystem/WebUI when prompted.
6. After reboot, connect via the FluidNC WebUI (`http://192.168.0.1` on the `FluidNC` AP, default password `12345678`) or the Web Installer's serial terminal.

*(For offline installs or release notes, see the official [bdring/FluidNC Releases](https://github.com/bdring/FluidNC/releases) page.)*

## 2. Uploading `config.yaml` to the ESP32

1. Open the FluidNC WebUI (`http://192.168.0.1`) or connect via the Web Installer file manager / serial terminal.
2. Upload [`../config.yaml`](../config.yaml) to the ESP32 flash filesystem (LocalFS).
   - FluidNC loads `config.yaml` by default unless changed via `$Config/Filename`.
3. Restart the ESP32 (or send `$BYE` / reboot) so FluidNC loads the new configuration.
4. Check the startup serial output for any YAML warnings or pin errors before running a job.

## 3. Running a G-code File

1. Make sure the plotter carriage is physically positioned at the `(0, 0)` origin before powering on or sending a file (`config.yaml` uses `soft_limits: true` with no limit switches configured).
2. Upload or stream a G-code file from [`../gcode/`](../gcode/) using the FluidNC WebUI or a compatible G-code sender.
3. Verify the Z pen servo direction (`gpio.25`) and pen clamp servo (`gpio.26`) with a quick test command before drawing a full file.
