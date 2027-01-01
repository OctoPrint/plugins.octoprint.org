---
layout: plugin

id: stream_director
title: Stream Director
description: Multi-camera go2rtc/HAProxy orchestrator, offline slate manager, and Elgato Key Light controller for OctoPrint.
authors:
- chadm
license: AGPLv3

date: 2027-01-01

homepage: https://github.com/chadm/OctoPrint-StreamDirector
source: https://github.com/chadm/OctoPrint-StreamDirector
archive: https://github.com/chadm/OctoPrint-StreamDirector/archive/refs/heads/main.zip

tags:
- webcam
- streaming
- go2rtc
- lighting

screenshots:
- url: /assets/img/plugins/stream_director/StreamDirector-00.png
  alt: Stream Director overview
  caption: Stream Director main control tab
- url: /assets/img/plugins/stream_director/StreamDirector-01.png
  alt: Stream Director camera settings
  caption: Camera and go2rtc stream configuration
- url: /assets/img/plugins/stream_director/StreamDirector-02.png
  alt: Offline slate manager
  caption: Custom offline slate upload and preview
- url: /assets/img/plugins/stream_director/StreamDirector-03.png
  alt: Elgato Key Light controls
  caption: Elgato Key Light discovery and state automation

featuredimage: /assets/img/plugins/stream_director/StreamDirector-00.png

compatibility:
  python: ">=3.7,<4"
---

Stream Director coordinates USB cameras, **go2rtc** pipelines, optional **HAProxy** port routing, custom offline slates, and **Elgato Key Light** automation based on your printer's real-time state.

See the [project README](https://github.com) for full setup and HAProxy configuration instructions.
