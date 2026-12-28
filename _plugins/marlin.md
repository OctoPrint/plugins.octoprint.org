---
layout: plugin

id: marlin
title: Marlin
description: Know which Marlin firmware each printer runs, get notified of new Marlin releases, get prebuilt firmware for your printer from MarlinBuilds, and set its input shapers.
authors:
- Scott Lahteine
license: GPL-3.0-or-later

date: 2026-12-17

homepage: https://github.com/MarlinFirmware/Marlin-OctoPrint
source: https://github.com/MarlinFirmware/Marlin-OctoPrint
archive: https://github.com/MarlinFirmware/Marlin-OctoPrint/releases/latest/download/marlin.zip

tags:
- marlin
- firmware
- notification
- updater
- flasher
- avrdude

screenshots:
- url: /assets/img/plugins/marlin/settings.png
  alt: Settings > Marlin listing each printer's Marlin version and available updates
  caption: Each printer's Marlin version and the releases available for it
- url: /assets/img/plugins/marlin/notification.png
  alt: Notification that a Marlin update is available for a printer
  caption: Notification of a new Marlin release for a printer
- url: /assets/img/plugins/marlin/marlin_tab_pick.png
  alt: The Marlin tab suggesting a MarlinBuilds build matching the printer
  caption: Choosing a MarlinBuilds build; builds matching the printer are suggested
- url: /assets/img/plugins/marlin/marlin_tab_install.png
  alt: The Marlin tab with a downloaded build and the Flash over USB button
  caption: A downloaded, checksum-verified build ready to install

featuredimage: /assets/img/plugins/marlin/marlin_tab_install.png

compatibility:
  octoprint:
  - 1.11.0

  os:
  - linux
  - windows
  - macos
  - freebsd

  python: ">=3.7,<4"

attributes:
- ai-developed

---

The Marlin plugin is made by the [Marlin firmware](https://marlinfw.org) project for printers that run Marlin.

### Marlin versions and update alerts

- Records which Marlin version each printer profile runs. The version is read from the printer's `M115` report when OctoPrint connects, or you can enter it in **Settings > Marlin**.
- Notifies you when a newer Marlin release is available: the newest in the printer's own release line (for example 2.1.2.5 to 2.1.2.10) and the newest overall.
- Development (`bugfix-2.x`) builds are compared by their build date.

### Firmware from MarlinBuilds

The **Marlin** tab gets firmware for a printer from [MarlinBuilds](https://github.com/MarlinFirmware/MarlinBuilds), the Marlin project's prebuilt firmware for its example configurations (Marlin 2.1.2.5 and newer).

- Builds that match the name your printer reports are suggested. Each build shows the board and machine name it was made for.
- The build you choose is downloaded and its SHA-256 checksum verified.
- **AVR boards** (`.hex` firmware) can be flashed over USB with avrdude: OctoPrint disconnects from the printer, flashes it, and reconnects. **This is experimental**: it has been tested on a real printer, but on few boards so far. avrdude must be installed on the OctoPrint host (`sudo apt install avrdude` on OctoPi), or its path set in the plugin settings. The plugin doesn't install it.
- **Boards that update from an SD card**: save the file under the exact name the board's bootloader expects, with instructions for installing it.

### Input shaping

The **Marlin** tab shows the printer's input shaping settings and opens the [Marlin USB Resonance Tester](https://dbuezas.github.io/usb-Input-shaper-calibrator/) by David Buezas in its own window. The tester measures resonance with a USB accelerometer plugged into your computer (Chrome, Edge or Opera) and sends the shapers you pick back to OctoPrint. You see the G-code before anything goes to the printer. The firmware needs `FT_MOTION` or `INPUT_SHAPING_X` / `INPUT_SHAPING_Y`.

Building your own configuration and managing configurations are planned for later releases.

### Network use

The plugin connects only to GitHub, over HTTPS:
- the GitHub API, for the list of Marlin releases (cached; checked every 24 hours by default) and the MarlinBuilds file index;
- raw.githubusercontent.com, for firmware downloads.

The Resonance Tester is a separate web page, on GitHub Pages. It opens only when you click its button; the plugin tells it which shapers the firmware has.

It sends no data about you or your printers and contains no tracking. Without internet access it keeps working with what it has cached.

### Requirements

OctoPrint 1.11 or newer, Python 3.7 or newer. Tested on OctoPrint 1.11.8 and 2.0.3 (Linux).
