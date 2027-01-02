---
layout: plugin

id: temphistory
title: Temperature History
description: Records printer temperatures over days and shows each print on the chart, in the Temperature tab
authors:
- Nate Henjes
license: AGPLv3

date: 2026-12-30

homepage: https://github.com/nhenjes/OctoPrint-TempHistory
source: https://github.com/nhenjes/OctoPrint-TempHistory
archive: https://github.com/nhenjes/OctoPrint-TempHistory/archive/main.zip

tags:
- temperature
- history
- graph
- logging
- csv

screenshots:
- url: /assets/img/plugins/temphistory/history.png
  alt: Temperature tab showing the History view with three prints marked on the chart
  caption: The History view in the Temperature tab, with the readout for a moment during print 2

featuredimage: /assets/img/plugins/temphistory/history.png

compatibility:
  octoprint:
  - 1.11.0
  os:
  - linux
  - macos
  python: ">=3.7,<4"

attributes:
  - ai-developed

---

OctoPrint's temperature graph only shows the last few minutes. This plugin keeps the nozzle, bed
and any other sensor's temperatures for 30 days (adjustable) and marks every print on the chart,
so you can look back at what happened during a print last week.

- **In the Temperature tab:** a **Live | History** switch above the graph. Live is OctoPrint's
  usual graph; History is a chart for 6 hours to 30 days, or any dates you pick.
- **Every print is a band** from its start to its stop, orange if it was cancelled or failed.
  Click a band, or the print in the table below, to zoom to just that print.
- **Hover the chart** (or use the arrow keys) to read the temperatures and targets at any moment.
- **Export to CSV**, with the print that was running at each reading.

Readings are averaged in memory and written to a small SQLite database once a minute, so it's
light on a Raspberry Pi's SD card. No extra Python packages are needed.

Requires OctoPrint 1.11 or newer (including 2.0). See the
[README](https://github.com/nhenjes/OctoPrint-TempHistory) for settings and details.
