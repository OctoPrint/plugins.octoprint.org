---
layout: plugin

id: crashresume
title: Crash Resume
description: Resumes a streamed print at the matching gcode line after OctoPrint crashes, checked against the position the printer itself reports.
authors:
- Yelinz
license: AGPL-3.0-or-later

date: 2026-12-31

homepage: https://github.com/Yelinz/OctoPrint-CrashResume
source: https://github.com/Yelinz/OctoPrint-CrashResume
archive: https://github.com/Yelinz/OctoPrint-CrashResume/archive/main.zip

tags:
- recovery
- resume
- crash
- serial
- api

screenshots:
- url: /assets/img/plugins/crashresume/panel.png
  alt: Sidebar panel showing the line the print can resume at
  caption: The panel after an interrupted print
- url: /assets/img/plugins/crashresume/panel_warnings.png
  alt: Sidebar panel with warnings that must be accepted
  caption: After a long outage, with warnings to accept
featuredimage: /assets/img/plugins/crashresume/panel.png

compatibility:
  octoprint:
  - 2.0.0
  os:
  - linux
  python: ">=3.10,<4"

attributes:
- ai-developed

---

If OctoPrint, its container or the host dies during a print, the printer often stays powered and keeps its position. This plugin records which gcode line was sent last. After the restart it asks the printer where it is (`M114`, `M105`), finds the matching line in the file and continues from there. It does not home. If the evidence is ambiguous, it refuses.

**Experimental.** Developed on one printer, an Ender 3 V2 Neo with MRiscoC Marlin 2.1.4. Stay next to the printer when you resume.

### How a resume works

After an interrupted print, a panel appears in the sidebar. It is hidden the rest of the time.

1. **Check if it can resume** compares the printer with the file and shows the line. Nothing moves.
2. **Resume print** continues from that line.

**Discard** drops the interrupted print. The same steps are available through the API, described in the [README](https://github.com/Yelinz/OctoPrint-CrashResume#readme).

An optional assisted mode (off by default) handles longer outages in which the printer switched its heaters off. It reheats, purges beside the part and returns. You have to acknowledge its warnings first.

### What it does not do

- It does not recover SD prints or prints where the printer itself lost power.
- It does not resume while the "Before print job starts" script contains commands such as `G28`.
- It does not resume if a command such as `G28`, `M600` or `M84` lies between the printer's position and the last line sent. The same commands elsewhere in the file, such as `M84` in the end gcode, do not matter.
- It cannot hide the seam. Expect a visible line at the resume layer.

### What it sends

At the start of a job it raises the stepper timeout with `M84 S<seconds>`, and it restores the normal timeout the same way when the job ends. Both values come from the plugin's settings (default 600 and 120 seconds; 0 for the first one turns this off). It uses no cloud service and collects no data. Update checks go through OctoPrint's own Software Update plugin.
