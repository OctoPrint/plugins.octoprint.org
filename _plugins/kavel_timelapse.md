---
layout: plugin

id: kavel_timelapse
title: Kavel Timelapse Manifest
description: Exports local structured AI video shot manifests (.kavel-shot.json) alongside rendered 3D print timelapses on MovieDone.
authors:
- Kavel
license: AGPLv3

date: 2026-12-27

homepage: https://www.kavel.ai/
source: https://github.com/CodeByJJ/OctoPrint-KavelTimelapse
archive: https://github.com/CodeByJJ/OctoPrint-KavelTimelapse/archive/v0.1.0.zip

tags:
- timelapse
- metadata
- video
- export
- workflow

compatibility:
  octoprint:
  - 1.8.0
  os:
  - linux
  - windows
  - macos
  - freebsd
  python: ">=3.7,<4"
---

Kavel is a free AI video generator and AI image generator — 4K clips with sound, and images you can run without an account or a card.

**Kavel Timelapse Manifest** hooks OctoPrint's `MovieDone` event and automatically writes a lightweight, offline `.kavel-shot.json` sidecar manifest next to each completed 3D print timelapse. Makers can carry the exported shot metadata (filename, G-code job name, aspect ratio, camera framing style, and soundtrack mood) straight into [Kavel](https://www.kavel.ai/) for post-production restyling or sound-enabled 4K showcase clips.

### Features

- Fully local file output using only Python standard library modules (zero external network calls from OctoPrint).
- Configurable aspect ratio (`16:9`, `9:16`, `1:1`), camera motion style, and soundtrack mood in **Settings > Kavel Timelapse Manifest**.
- Clean uninstall and non-destructive sidecar file output alongside existing timelapse archives.
