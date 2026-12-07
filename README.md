# OctoServer — Snapmaker J1 / J1s screen app

A modified build of the Snapmaker J1 screen application with a built-in, browser-based control surface. It is based on the 1.14.x app line; the comparison below is against **1.10.0**, the app that shipped with the last official firmware (`J1_V2.8.0_20251217.bin`).

![Teaser image of the web interface](docs/teaser-web-interface.png)

*Teaser image of the web interface.*

## Web dashboard (OctoServer)

Served by the printer itself at `https://<printer-ip>:8443/`. No cloud account, no external service, no telemetry.

- CAMERA, CONTROL, FILES, STATUS, DEVICE and TEMPERATURE sections on one page
- Live print state, temperatures, progress and remaining time
- File list with upload, start and delete actions
- Device panel with system information, per-process memory usage and CPU governor
- Built-in debug console for the printer API
- App update **and downgrade** from the browser
- VNC configuration, filament-paused banner and a guided part-cooling cycle
- Localized UI: English, German, Japanese, Chinese

## Camera and remote screen

- UVC camera stream embedded in the dashboard
- Remote screen over VNC, so the printer's touchscreen can be mirrored and driven from a browser

## OctoPrint / OrcaSlicer

The dashboard speaks the OctoPrint API, so OrcaSlicer or any other OctoPrint client can monitor and control the printer directly instead of going through the screen.

## Printer and app changes

- Part-cooling sequence with a dedicated controller
- Filament-runout and pause banner that stays visible across page reloads
- G-code fixer for jobs the stock app refuses

## Compatibility

- Snapmaker J1 and J1s
- Screen app 1.14.x — the last official release shipped 1.10.0
- The web dashboard is opt-in and reachable only on the local network, over HTTPS with a self-signed certificate
