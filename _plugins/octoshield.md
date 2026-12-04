---
layout: plugin

id: octoshield
title: OctoShield
description: Monitor. Protect. Control. Network security, firewall management and privacy auditing for 3D printers.
authors:
- Max Hayim
license: AGPL-3.0-or-later

date: 2026-12-04

homepage: https://github.com/maxhayim/OctoPrint-OctoShield
source: https://github.com/maxhayim/OctoPrint-OctoShield
archive: https://github.com/maxhayim/OctoPrint-OctoShield/archive/main.zip

tags:
- security
- network
- firewall
- privacy
- nftables
- unifi
- monitoring

compatibility:
  octoprint:
  - ">=2.0.0"
  os:
  - linux
  python: ">=3.9,<4"

screenshots:
- url: /assets/img/plugins/octoshield/overview.png
  alt: OctoShield overview tab
  caption: Overview on a Raspberry Pi 4 with no firewall provider configured (counts are zero, traffic not measured)
- url: /assets/img/plugins/octoshield/devices.png
  alt: OctoShield devices tab
  caption: Devices. Discovery is passive and never blocks new devices automatically
- url: /assets/img/plugins/octoshield/firewall-providers.png
  alt: OctoShield firewall provider settings
  caption: Firewall providers, with planned ones clearly marked as not implemented

attributes:
- ai-developed

featuredimage: /assets/img/plugins/octoshield/logo.png
---

OctoShield shows which services each of your network-connected 3D printers contacts, and blocks what you do not
want them to contact, with real rules on a firewall you control: Linux nftables on the OctoPrint host (when it is
the printer's gateway) or a UniFi gateway through its local Integration API. Rules for other firewalls can be
generated for you to apply.

* Monitor, Privacy and Strict modes per printer, time-limited Maintenance Mode for firmware updates.
* Preview, explicit approval, atomic apply, verification and rollback. Nothing changes during a print.
* Status that never over-claims: "Protected — Verified" only when the firewall provably holds the policy.
* No cloud, accounts or telemetry. Outbound alert channels are off by default.

**Requirements:** enforcement needs either a Linux OctoPrint host that is the printer's gateway (nftables, plus a
small root helper that you install yourself; the wizard shows the exact commands and OctoShield never runs them)
or a UniFi gateway with the zone-based firewall and an Integration API key. Monitor Mode works without either.
OctoShield talks only to your own firewall on your local network; it uses no cloud services.

**Hardware status:** runs on a Raspberry Pi 4 with OctoPrint 2.0.2; not yet tested on real firewall hardware or with network-connected printers. Start in Monitor Mode.
