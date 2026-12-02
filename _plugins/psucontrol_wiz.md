---
layout: plugin

id: psucontrol_wiz
title: PSU Control - WiZ
description: Adds WiZ smart plug support to OctoPrint-PSUControl as a sub-plugin
authors:
- Nate Henjes
license: AGPLv3

date: 2026-12-02

homepage: https://github.com/nhenjes/OctoPrint-PSUControl-WiZ
source: https://github.com/nhenjes/OctoPrint-PSUControl-WiZ
archive: https://github.com/nhenjes/OctoPrint-PSUControl-WiZ/archive/main.zip

tags:
- power
- psu
- control
- psucontrol
- psucontrol subplugin
- wiz
- smart plug

screenshots:
- url: /assets/img/plugins/psucontrol_wiz/settings.png
  alt: PSU Control - WiZ settings page
  caption: Enter the plug's IP address and test the connection

featuredimage: /assets/img/plugins/psucontrol_wiz/settings.png

compatibility:
  os:
  - linux
  - macos
  python: ">=3.7,<4"

attributes:
  - ai-developed

---

Switch your printer's power through a [WiZ](https://www.wizconnected.com/) smart plug using
[PSU Control](https://plugins.octoprint.org/plugins/psucontrol/): turn it on before a print and
off automatically once it's idle and cooled down.

The plugin talks to the plug directly over your local network (UDP port 38899). No WiZ account,
cloud connection or extra Python packages are needed.

**Setup**

1. Install PSU Control and this plugin.
2. In **Settings → PSU Control - WiZ**, enter the plug's IP address and click **Test connection**.
3. In **Settings → PSU Control**, select **WiZ** as the Switching and Sensing method.

Give the plug a reserved IP address in your router. WiZ's local control has no password, so keep
the plug on a network limited to trusted devices.

See the [README](https://github.com/nhenjes/OctoPrint-PSUControl-WiZ) for details.
