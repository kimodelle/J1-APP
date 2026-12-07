# OctoServer — Snapmaker J1 / J1s screen app

A modified build of the Snapmaker J1 screen application with a built-in, browser-based control surface. It is based on **1.10.0**, the app that shipped with the last official firmware (`J1_V2.8.0_20251217.bin`).

![Teaser image of the web interface](docs/teaser-web-interface.png)

*Teaser image of the web interface.*

## Web dashboard (OctoServer)

Served by the printer itself at `https://<printer-ip>:8443/`. No cloud account, no external service, no telemetry.

- CAMERA, CONTROL, FILES, STATUS, DEVICE and TEMPERATURE sections on one page
- Live print state, temperatures, progress and remaining time
- File list with upload, start and delete actions. USB storage view and file copy
- System panel with system information, per-process memory usage and CPU governor information
- Built-in debug console for the printer API
- App update **and downgrade** from the browser
- VNC configuration, filament-paused banner and a guided part-cooling cycle
- Localized UI: English, German, Japanese, Chinese
- USB webcam server and settings control panel

## Camera and remote screen

- UVC camera stream embedded in the dashboard (preferred webcam is Logitech C505)
- Remote screen over VNC, so the printer's touchscreen can be mirrored and driven from a browser

## OctoPrint / OrcaSlicer

The dashboard speaks the OctoPrint API, so OrcaSlicer or any other OctoPrint client can monitor and control the printer directly instead of going through the screen.

## Printer and app changes

- Part-cooling sequence with a dedicated controller
- Filament-runout and pause banner that stays visible across page reloads
- Integrated the gcode fixed from SM UPLOAD https://github.com/macdylan/sm2uploader/releases)
- Integrated vnc server from ANDROIDVNC-NG https://github.com/bk138/droidVNC-NG
- Integrated web browser vnc viewer from NO VNC https://github.com/novnc/noVNC
- Automatic rollback to previous version upon update failure
- System monitor function and debug console
- Bug fixes
- Stability fixes

## Compatibility

- Snapmaker J1 and J1s
- Direct upgrade from the last official release shipped 1.10.0
- The web dashboard is opt-in and reachable only on the local network.

## Why Use This Instead Of Klipper
- No need to disassemble the machine to enable. flashing Klipper requires disassembly.
- Some touchscreen Android boards do not have the button that enables flashing so they require soldering and jumping pins to install Klipper. 1 of my 2 android screens does not have the button.
- No need to mess with Klipper macros
- Faster to setup

## RELEASE STATUS
- BETA VERSION. Must be manually installed via usb drive. Manual install requires USB hub, thumb drive, usb keyboard.
- First stable release will use the J1 applications firmware update button found in the settings menu. Future versions can be installed from the touch screen via usb, manually from the OctoServer web console, or by one button press to pull the latest version from github and initiate upgrade.

## KNOWN BUGS
- Memory leak that can cause an app crash
- Runaway process that causes CPU use to grow until app crash

## FUTURE FEATURES
- Modified version of Marlin to enable optional full OctoPrint control from external device
- Option to flash Klipper to the mainboard, option to flash back to Marlin
- Potentially include an ption to use the normal screen application to control Klipper
- USB accelerometer control
- Android app sideloading
- If I receive donation units I will port this to work on the Artisan and other Snapmaker models.
- Chamber heater control integration
- Control of the Snapmaker Air Cleaner unit in the J1 (if I receive a donation unit for testing)
- Laser toolhead function on the J1 (if I recieve a donation unit for testing)
- Snapmaker accessory hub function on the J1 (if I receive a donation unit for testing)
