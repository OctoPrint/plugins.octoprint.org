---
layout: plugin

id: layer1
title: Layer1
description: A full-screen touch interface for a 3.5" (480x320) Raspberry Pi screen, for any printer OctoPrint can drive.
authors:
- Tushar Gaurav
license: AGPLv3

date: 2026-12-1

homepage: https://layer1.nodebench.com
source: https://github.com/tushgaurav/layer1
archive: https://github.com/tushgaurav/layer1/archive/main.zip

tags:
- touchscreen
- kiosk
- ui
- raspberry pi

# Copy from marketing/src/assets/screens/ (1440x960 PNGs of the 480x320 UI at 3x).
screenshots:
- url: /assets/img/plugins/layer1/home.png
  alt: Layer1 home screen while printing
  caption: Home while printing. Live camera or 3D G-code view, layer gauge, time left, Pause, Tune and Stop.
- url: /assets/img/plugins/layer1/files.png
  alt: Layer1 files screen
  caption: Files, with slicer thumbnails, folders and sorting.
  caption: Nozzle and bed, with PLA, PETG, TPU and ABS presets.
- url: /assets/img/plugins/layer1/move.png
  alt: Layer1 move screen
  caption: Jog X, Y and Z, extrude and retract.

featuredimage: /assets/img/plugins/layer1/home.png

compatibility:
  octoprint:
  - ">=2.0.0"
  os:
  - linux
  python: ">=3.9,<4"

attributes:
 - ai-developed

---

Layer1 is a full-screen touch interface for OctoPrint, made to feel like the built-in screens on
today's printers: a live camera and a 3D view of the print, big readable progress, temperatures
with graphs, a file browser with thumbnails, and everything else a step or two away. It gives
any printer OctoPrint can drive the kind of display you'd expect on a much newer machine.

It's made for the small 3.5" (480x320) touchscreen you can add to the Raspberry Pi running
OctoPi, and the layout grows to fill a 5" or 7" HDMI screen, a tablet, or a phone held sideways
just as well. On the Pi it runs full-screen in a Chromium kiosk and talks to OctoPrint through
its normal API, so permissions, safety checks and your other plugins all still apply.

It works with any printer OctoPrint can drive, and takes the printer's name and build volume
from its OctoPrint printer profile.

## Features

**Printing**

- **Home**: live camera (tap for full screen), or a 3D view drawn from the G-code with the
  layer being printed highlighted. A layer gauge, time left, finish time, and Pause, Tune and Stop.
- **Files**: OctoPrint's library with slicer thumbnails, folders, sorting by recent, name or
  print time, and list or grid view.
- **Tune while printing**: speed modes, flow rate and the part fan.
- **Print finished card**: a camera photo of the part, time taken against the estimate, filament
  used, the bed cooling down, and Print Again.
- **After Print**: switch the heaters, fan and motors off and move Z out of the way after every
  print, or shut the Pi down after a countdown that can be cancelled.

**Printer control**

- **Heat**: nozzle and bed, ±5° steps, a keypad for exact targets, and material presets.
- **Temperature graphs**: a 10-minute sparkline on each heater; tap it for nozzle and bed over
  5, 10 or 30 minutes, and drag to read any moment.
- **Move**: XY and Z jog, configurable steps, extrude and retract. Locked while printing.
- **Level Bed**: moves the nozzle to each corner for the paper test.
- **Filament**: load, unload and purge, using your Bowden or direct-drive length.

**Keeping track**

- **Print history**: every print that finished, failed or was stopped, with totals and Print
  Again. Earlier prints are imported from OctoPrint.
- **Maintenance reminders**: tasks like oiling the Z screw or checking belts, each due after so
  many hours of printing. A dot on More when one is due; Mark Done starts its count again.
- **Quick Info**: tap the status bar for nozzle, bed, the job, fan, speed, flow, Z, the printer
  connection, the network and the Pi's CPU temperature, power and free disk.

**The screen itself**

- **Lock screen**: shows the print big enough to read across the room; hold to unlock, with
  optional auto-lock after 1, 5 or 15 minutes.
- **Screen sleep**: goes dark after 2–30 minutes without a touch. A tap wakes it, and so does a
  print finishing, failing or pausing.
- **Network**: Wi-Fi or Ethernet details, the IP address, and QR codes that open OctoPrint and
  Layer1 on your phone.
- **Dark and light themes**, tuned for small SPI panels, and touch calibration from the screen.
- **Fully offline**: fonts, icons and assets are bundled, so the Pi needs no internet.

## Setup

The plugin serves the touch UI at `/plugin/layer1/`, so you can try it in any browser first.
Getting it onto the Pi's screen needs the screen driver and a kiosk service. The plugin ships
an installer for both, so there's nothing else to download: Settings → Layer1 shows the one
command to run on the Pi, and whether the screen is set up and paired. See the
[docs](https://layer1.nodebench.com/docs).

Slicer thumbnails come from the
[PrusaSlicer Thumbnails](https://plugins.octoprint.org/plugins/prusaslicerthumbnails/) plugin.
