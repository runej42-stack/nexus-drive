# NexusDrive BLE

A phone app for driving a DC motor through an ESP32 and an H-bridge, over Bluetooth Low Energy.
Made by [Rune Johansen](https://r-j.no).

*På norsk: [LES MEG.md](LES%20MEG.md).*

**Open the app:** [runej42-stack.github.io/nexus-drive](https://runej42-stack.github.io/nexus-drive/)

## What it does

* **Throttle** from 0 to 255 (8-bit PWM), shown on a round gauge.
* **Forward and reverse.**
* **Active brake.** The brake is on when the app connects, and the throttle and direction are locked while it is on.
  Turning the brake on also sets the speed to 0.
* **Status and telemetry:** motor state, battery voltage and driver temperature from the ESP32.
* **Log** of everything that is sent and received.
* Can be installed on the phone (PWA). The app itself works offline.

## Requirements

Web Bluetooth is needed: **Chrome or Edge on Android, Windows, macOS or Linux.**
It does not work in Safari on iPhone or iPad. The page must be opened over https, which GitHub Pages does.

## Bluetooth protocol

The app looks for a device whose name starts with `NexusDrive` and talks to this service:

| What | UUID | Direction | Content |
|---|---|---|---|
| Service | `4fafc201-1fb5-459e-8fcc-c5c9c331914b` | | |
| Speed | `beb5483e-36e1-4688-b7f5-ea07361b26a8` | write | 1 byte, 0–255 (PWM duty) |
| Direction | `cba1e485-a75d-4f3b-8541-d326f6d4d123` | write | 1 byte, 0 = forward, 1 = reverse |
| Brake | `d326f6d4-a75d-4f3b-8541-beb5483e36e1` | write | 1 byte, 1 = brake on, 0 = brake off |
| Telemetry | `e326f6d4-a75d-4f3b-8541-beb5483e36e2` | notify (optional) | 4 bytes: voltage × 100 (high byte, low byte), temperature in °C, uptime |

All writes use *write with response*. When it connects, the app sends brake = 1, speed = 0 and the current direction.

## The ESP32 side

The ESP32 program is not published yet. An ESP32 sketch that offers the service and characteristics above,
and drives an H-bridge from the three values, will work with the app.

## Files

| File | Content |
|---|---|
| `index.html` | The whole app: layout, styling and Bluetooth code |
| `manifest.json` | Name, colours and icon for installing on the phone |
| `sw.js` | Service worker, so the app opens without internet |
| `icon.svg` | App icon |
