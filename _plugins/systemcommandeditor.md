---
layout: plugin

id: systemcommandeditor
title: System Command Editor
description: Turn OctoPrint's System menu into controls for your printer and its devices, with live state, icons and section headings
authors:
- Shell M. Shrader
- Marc Hannappel 
license: AGPLv3

date: 2015-06-03

homepage: https://github.com/synman/OctoPrint-SystemCommandEditor
source: https://github.com/synman/OctoPrint-SystemCommandEditor
archive: https://github.com/synman/OctoPrint-SystemCommandEditor/archive/master.zip

tags:
- administration
- ui
- system

compatibility:
  octoprint:
  - 1.9.0
  python: ">=3.7,<4"

screenshots:
- url: /assets/img/plugins/systemcommandeditor/menu.png
  alt: The System menu with printer, chamber and maintenance controls
  caption: The System menu, with live state for the printer, the chamber and maintenance jobs
- url: /assets/img/plugins/systemcommandeditor/editor.png
  alt: The controls list in the settings dialog
  caption: Your controls in the settings dialog
- url: /assets/img/plugins/systemcommandeditor/command.png
  alt: Editing an action that shows print progress
  caption: An action that shows print progress with Format tokens

featuredimage: /assets/img/plugins/systemcommandeditor/menu.png

attributes:
- ai-developed
---

Turn the System menu, the power icon in OctoPrint's navigation bar, into one row per device. Each row shows the
device's state and offers its buttons. Set it up under **Settings → Plugins → System Command Editor**.

## What it does

- **Switches** for anything on or off, like printer power on a smart plug. One button shows On or Off from a
  status check.
- **Selectors** with one choice per command, like a chamber heater's target for PLA, ABS or PC.
- **Actions** with one button per command, like pause, resume and cancel for the current job.
- **Readouts** for free disk, uptime, chamber temperature or anything a command prints.
- **Format tokens** show printer values, like `{progress:.1f}% / {time_left} left`.
- **Live updates** refresh every state while the menu is open.
- Commands can be shell commands, links, G-code or MQTT publishes. They can ask for confirmation and depend on
  the printer's state.
- **Add from presets** offers ready-made controls for the host, OctoPrint, maintenance jobs, and devices of
  PSU Control, TP-Link Smartplug, OctoRelay, Tasmota, GPIO Control, USB Relay Control and Better Grbl Support.
- Icons and section headings for every row, OctoPrint's built-in commands included.

Changes take effect when you click **Save**. Only the plugin's own CSS and JavaScript are used. OctoPrint
itself is not modified.

## Documentation

The [README](https://github.com/synman/OctoPrint-SystemCommandEditor#readme) and the
[operator's guide](https://github.com/synman/OctoPrint-SystemCommandEditor/blob/master/docs/operators-guide.md)
cover every control step by step.

## Where your commands are kept

Commands are stored where OctoPrint keeps them, under `system.actions` in `config.yaml`. If you uninstall the
plugin, your commands stay in the System menu.

## Upgrading

2.0 converts the commands 1.x left behind, once, after saving a backup. 2.1 upgrades 2.0 settings on its first
start. The [install guide](https://github.com/synman/OctoPrint-SystemCommandEditor/blob/master/docs/install-guide.md)
has the details.
