---
layout: plugin

id: octoptz
title: OctoPTZ
description: Control pan-tilt-zoom cameras from OctoPrint, follow the print automatically, and stream the camera to OctoPrint, OBS, VLC, Home Assistant or YouTube over RTSP, WebRTC, HLS, MJPEG and more.
authors:
- Max Hayim
license: AGPLv3

date: 2026-12-11

homepage: https://github.com/maxhayim/OctoPrint-OctoPTZ
source: https://github.com/maxhayim/OctoPrint-OctoPTZ
archive: https://github.com/maxhayim/OctoPrint-OctoPTZ/archive/main.zip

tags:
- camera
- webcam
- ptz
- pan tilt zoom
- onvif
- visca
- uvc
- mqtt
- tracking
- opencv
- streaming
- rtsp
- webrtc
- hls
- mjpeg
- obs
- timelapse
- recording

screenshots:
- url: /assets/img/plugins/octoptz/octoptz-tab.png
  alt: The OctoPTZ tab showing a live camera view, stream outputs and status
  caption: The OctoPTZ tab on a Raspberry Pi 4 with a Logitech C920. The C920 has no motors, so the pan/tilt/zoom pad and presets are hidden and the tab says so. Stream addresses are blurred.
- url: /assets/img/plugins/octoptz/control-tab-webcam.png
  alt: OctoPrint's Control tab showing the camera through OctoPTZ
  caption: OctoPTZ cameras become OctoPrint webcams, here in the Control tab (also used for snapshots and timelapse). A printed address in the camera's view is blurred.
- url: /assets/img/plugins/octoptz/settings-cameras.png
  alt: OctoPTZ settings, Cameras section, with one camera
  caption: Settings → Cameras with the one camera configured on this Pi (video from OctoPi's webcam stream, no PTZ control).
- url: /assets/img/plugins/octoptz/settings-ptz-drivers.png
  alt: OctoPTZ settings, PTZ Drivers section, listing all control drivers
  caption: The PTZ control drivers. None of them has been tried with a physical PTZ camera yet; see Hardware status below.
- url: /assets/img/plugins/octoptz/settings-diagnostics.png
  alt: OctoPTZ diagnostics showing versions, FFmpeg, MediaMTX, encoder and OpenCV status
  caption: Diagnostics on the Pi. The Pi's hardware H.264 encoder was detected. OpenCV (needed only for automatic tracking) is not installed on this Pi, and the install command is shown.

featuredimage: /assets/img/plugins/octoptz/octoptz-tab.png

compatibility:
  octoprint:
  - 2.0.0
  os:
  - linux
  - macos
  python: ">=3.9,<4"

attributes:
- ai-developed
---

**OctoPTZ** (*Follow. Control. Stream.*) adds pan-tilt-zoom (PTZ) camera control, automatic print following and a streaming gateway to OctoPrint, all in one plugin. It uses OctoPrint's own users and permissions: no separate app, companion plugin, Docker or second login.

> **AI involvement:** OctoPTZ was developed with Claude (Anthropic) from my own specification, and is marked `ai-developed`. I maintain it and test it on my own hardware.

> **Hardware status:** Tested on real hardware: a Raspberry Pi 4 Model B (4 GB) with OctoPi 1.1.0, OctoPrint 2.0.2 and a Marlin printer, using a **Logitech C920 webcam (no motors)**. On that Pi the plugin installed from its release URL and updated through OctoPrint's Software Update. Video from OctoPi's webcam stream was encoded with the Pi's hardware H.264 encoder (about 0.85 Mbit/s at 640×480). MJPEG (about 10 fps), snapshots and OctoPrint's webcam in the Control tab all worked, with whole-system CPU at 13–16%. **Not yet tested on real hardware:** any motorised PTZ camera (every PTZ driver has so far been tested only with protocol-level unit tests and a simulated camera head), automatic tracking with OpenCV, WebRTC from another device, RTMP/SRT/HLS clients, publishing to YouTube or Twitch, and the Raspberry Pi 5. The [compatibility list](https://github.com/maxhayim/OctoPrint-OctoPTZ/blob/main/docs/compatibility.md) marks every PTZ camera model as *expected* until someone reports it working.

## What it does

- **PTZ control** with manual controls (hold-to-move pad, keyboard shortcuts, click-to-centre), presets and safe movement limits. Drivers: ONVIF, USB UVC/V4L2, VISCA (serial, USB-serial, TCP, UDP, Sony VISCA-over-IP), generic HTTP/HTTPS, Amcrest/Dahua, Reolink, MQTT and Wyze Cam Pan (through Docker Wyze Bridge). Video and control are configured separately, so a camera can stream over RTSP while it is steered over VISCA, HTTP or MQTT.
- **Print following:** Follow Print, Follow Layer, Follow Printhead, Custom Target, Manual and Overview, with a calibration wizard. Manual moves pause tracking until you resume it.
- **Streaming gateway:** takes video from USB, MJPEG, HTTP, JPEG snapshots, RTSP, RTMP, SRT, HLS or WebRTC and serves it as RTSP(S), RTMP(S), SRT, WebRTC, HLS/LL-HLS, MJPEG, snapshots and MPEG-TS over HTTP. It can also record, and publish to YouTube, Twitch or any RTMP/SRT server you set up.
- **OctoPrint integration:** cameras appear as OctoPrint webcams (Control tab, snapshots, timelapse), with seven permissions, actions on print events, settings in 16 sections, a setup wizard and a REST API.

## Requirements and how to get them

- **OctoPrint 2.0 or newer** on Linux (OctoPi, Raspberry Pi OS, Debian, Ubuntu) or macOS, with Python 3.9 or newer. Developed and tested on OctoPrint 2.0.2. Windows is not supported.
- **FFmpeg.** OctoPi already includes it. Elsewhere, install it yourself from a shell, for example `sudo apt install ffmpeg`. OctoPTZ never runs `sudo` or installs system packages.
- **MediaMTX** (open-source media server, MIT licence) handles the video. Nothing is downloaded until you choose to: the setup wizard explains that **Install MediaMTX** fetches the official release for your machine from `https://github.com/bluenviron/mediamtx` over HTTPS, checks its SHA-256 against the release's checksum file and puts the single program in OctoPrint's data folder. No administrator rights are needed. You can also install MediaMTX yourself and enter its path under Settings → OctoPTZ → Streaming Inputs.
- **A camera.** Any webcam or IP camera works for video. For pan/tilt/zoom you need a motorised camera that speaks one of the protocols above, for example an ONVIF PTZ camera, a UVC PTZ webcam, a VISCA PTZ camera, an Amcrest/Dahua or Reolink PTZ model, a Wyze Cam Pan, or a DIY servo head controlled over HTTP or MQTT. A plain webcam gives you streaming, snapshots and timelapse only.
- **Optional: OpenCV** for automatic tracking. It is optional so that a failed OpenCV build can never block the plugin from installing. Diagnostics shows the exact one-line `pip` command for OctoPrint's Python.
- **Optional: Docker Wyze Bridge** for Wyze Cam Pan. It runs elsewhere on your network and needs your Wyze account. OctoPTZ itself never requires Docker.

## Network, privacy and resources

- No tracking, analytics or telemetry of any kind.
- External connections happen only when you ask for them: the MediaMTX download from github.com (HTTPS only, and a clear error if you are offline), and publishing to streaming services you configure. Everything else talks only to your own cameras and devices. OctoPrint keeps working normally without internet access.
- Media services listen only on the OctoPrint machine until you choose **LAN** under Settings → OctoPTZ → Security. Viewers need a password or a revocable stream token. Secrets are masked in the UI and removed from exports, logs and diagnostics.
- MediaMTX, FFmpeg and the vision worker run as separate, lower-priority processes, so OctoPrint's printer communication is never blocked. A resource guard slows or pauses tracking when CPU or memory runs high.

## Testing

83 automated tests run in GitHub Actions on Python 3.9 to 3.13. They include protocol-level tests for every driver and integration tests with real MediaMTX and FFmpeg. One test starts a real OctoPrint 2.0.2 server with the virtual printer, where a simulated PTZ head follows a live test stream while a G-code file prints to completion.

Documentation, the compatibility list and the camera report template are in the [repository](https://github.com/maxhayim/OctoPrint-OctoPTZ).
