# MicroPad

A 4-key Bluetooth macro pad running [ZMK firmware](https://zmk.dev) on a
Seeed Studio XIAO BLE, hand-wired with Redragon SMD RGB MX Low Profile switches.
Built from the open-source
[Vibe Pad](https://www.instructables.com/Vibe-Pad/) design on Instructables.

- Firmware/shield: [`boards/shields/vibepad`](boards/shields/vibepad)
- CI build: [`.github/workflows/build.yml`](.github/workflows/build.yml) — every push produces a flashable `.uf2` via GitHub Actions
- Build story (draft): [docs/](docs/index.html) — published via GitHub Pages

## Flashing

1. Download the latest `zmk.uf2` from the [Actions](../../actions) tab.
2. Double-tap reset on the XIAO BLE to enter bootloader mode (`XIAO-SENSE` drive).
3. Drag the `.uf2` file onto the drive.
4. Pair over Bluetooth.
