---
layout: plugin

id: filaman
title: FilaMan
description: Pick the filament spool per tool from your FilaMan server and book the filament used by each print.

authors:
- Fire-Devils
license: AGPLv3

date: 2026-12-02

homepage: https://github.com/Fire-Devils/filaman-octoprint-plugin
source: https://github.com/Fire-Devils/filaman-octoprint-plugin
archive: https://github.com/Fire-Devils/filaman-octoprint-plugin/archive/main.zip

tags:
- filament
- spool
- filament manager
- inventory
- filaman
- filament usage

compatibility:
  octoprint:
  - 1.10.0
  python: ">=3.9,<4"

attributes:
- ai-developed
---

FilaMan connects OctoPrint to your [FilaMan](https://www.filaman.app) filament
inventory server. Choose the spool loaded in each tool (searchable, works with 1000+ spools) and
let OctoPrint book the filament every print uses.

- Usage is counted from the G-code OctoPrint sends and booked to the spool when a print is
  paused, finished, failed or cancelled.
- Bookings go through a persistent queue; a booking with an unknown outcome is never resent
  automatically.
- Optional pre-print check for too little filament, spool suggestion from a FilaMan scale, and
  moving spools to a FilaMan location on select/deselect.

#### Languages

English and German.

#### Requirements

- A running FilaMan server reachable from OctoPrint and an API key for a user that may read
  spools and write spool events (`spools` read, `spool_events:read`,
  `spool_events:create_consumption`, `spool_events:create_move_location`).
- OctoPrint 1.10 or newer, Python 3.9 or newer.

For a slot view of your printer's spools see the optional
[FilaMan OctoPrint Driver](https://github.com/Fire-Devils/FilaMan-OctoPrint-Driver).
