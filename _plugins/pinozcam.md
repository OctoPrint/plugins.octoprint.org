---
layout: plugin

id: pinozcam
title: OctoPrint-PiNozCam
description: Free and privacy first. AI failure detection on your own board, alerts in Telegram, Discord and Home Assistant, and remote access in the browser and in phone apps.
author: DrAlexLiu
license: AGPLv3

date: 2024-03-06

homepage: https://github.com/DrAlexLiu/OctoPrint-PiNozCam
source: https://github.com/DrAlexLiu/OctoPrint-PiNozCam
archive: https://github.com/DrAlexLiu/OctoPrint-PiNozCam/archive/master.zip

follow_dependency_links: false

tags:
- ai
- failure detection
- machine learning
- computer vision
- ai on pi
- monitor
- telegram
- discord
- home assistant
- webhook
- notification
- remote access
- webcam
- passkey
- android
- ios
- free
- no subscription
- secure
- privacy

# No "screenshots" list: the page would show the same pictures a second time.
# The four page-*.jpg have one size (1860x1350); every picture is as wide as the text.
featuredimage: /assets/img/plugins/pinozcam/failure_detection1.jpg

compatibility:
  # List of compatible versions
  octoprint:
  - 1.8.0

  # List of compatible operating systems
  os:
  - linux
  - macos

  # Compatible Python version
  python: ">=3.7,<4"

# Developed with the use of Artificial Intelligence.
attributes:
- ai-developed
- cloud

# The AI is local. Telegram, Discord, the webhook and remote access are optional
# and off by default. They send pictures and printer data to other services.
privacypolicy: https://pinozcam.readthedocs.io/en/latest/#-private-by-default
---

**AI sees the failure. Your phone tells you. Your printer is with you, anywhere.**

Three features in one plugin. **Free. Open source. Privacy first.** No subscription
and no PiNozCam account.

<a href="/assets/img/plugins/pinozcam/page-detection.jpg" data-lightbox="pinozcam" data-title="The AI marks a print failure with a box"><img src="/assets/img/plugins/pinozcam/page-detection.jpg" alt="The AI marks a print failure with a box" width="1240"></a>

| 1. AI failure detection | 2. Alerts and control | 3. Remote access |
|---|---|---|
| The AI watches each print through your camera | Telegram, Discord and Home Assistant | Your whole OctoPrint from anywhere |
| It runs on your own board, not in a cloud | Each alert can show the picture of the failure | In a browser, and in iPhone and Android apps |
| It can alert you, pause or stop the print | Check, pause or stop the print from the chat | HD live video at 20 fps, all day |
{: .table .table-bordered .table-striped}

**Why it is free:** the AI runs on your board, and remote access runs in your own free
Cloudflare account. There is no PiNozCam server that somebody must pay for.

**All guides:** [pinozcam.readthedocs.io](https://pinozcam.readthedocs.io/)

## 🔎 1. AI failure detection

When the AI sees spaghetti, it shows the failure with a box. You decide what happens
then: only an alert, a pause or a stop.

- **A small board is enough:** a Raspberry Pi 5 with **1 GB** or a Raspberry Pi Zero 2 W
  with **512 MB** of memory.
- **It uses the NPU, the GPU or the CPU** of your board. It selects the right one itself.
- **Five sensitivity levels**, from strictest to loosest.
- **Undetect Zones** hide things that confuse the AI, such as bed clips and cables.

| Board | Time for one check |
|---|---:|
| Raspberry Pi 5 | 0.31 s |
| Raspberry Pi 4 class (CM4) | 1.4 s |
| Raspberry Pi Zero 2 W | 2.4 s |
| Orange Pi 3B (RK3566 NPU) | 0.7 to 0.8 s |
| LubanCat-4 (RK3588 NPU) | 0.13 s |
| RDK X5 (NPU) | 0.25 s |
| Jetson Orin Nano Super (GPU) | 0.09 s |
{: .table .table-bordered .table-striped}

A few checks each minute are enough to find a failure.

> **Important:** PiNozCam helps you, but it is not a safety system. It can miss a failure,
> and it can send a false alert. Start with **Alert only** and watch some prints. If you
> cannot watch and control your printer from away, do not leave it alone.

## 🔔 2. Alerts and control on your phone

<a href="/assets/img/plugins/pinozcam/page-alerts.jpg" data-lightbox="pinozcam" data-title="Alerts and buttons in Telegram and Discord"><img src="/assets/img/plugins/pinozcam/page-alerts.jpg" alt="PiNozCam in Telegram and Discord" width="1240"></a>

- **Failure alert** shows the picture that the AI checked, with its boxes.
- **Check** shows the current camera picture and the printer status.
- **Mute** stops the alerts for this print.
- **Pause**, **Resume** and **Stop** ask for a confirmation first.
- **Several printers** can use one chat.
- **In your browser:** your phone or computer shows each alert as a notification, without a
  chat service. It needs remote access.
- **Home Assistant:** the Custom Webhook sends each alert to your automations. It also
  works with Node-RED, n8n and your own server.

[How to set up the alerts](https://pinozcam.readthedocs.io/en/latest/notifications/)

## 🌍 3. Remote access: your OctoPrint from anywhere

Your printer gets its own fixed `https` address. You see your whole OctoPrint: camera,
temperatures, files and all your plugins. **You need no VPN, no domain, no open port in
your router and no bank card.**

### An address that you can remember

```text
https://pz.your-name.workers.dev/my-printer
```

| Part | What it is |
|---|---|
| `pz` | the name of your gateway. You choose it in the settings. The default is `pz` |
| `your-name` | the name of your Cloudflare account. You choose it once |
| `my-printer` | the name of this printer. You choose it in the settings |
{: .table .table-bordered .table-striped}

A second printer has the same address with another last part, for example
`/garage` and `/office`. The address stays the same after a restart and when your
internet provider gives you a new number.

### Why this way is better for a printer

- **No extra app.** Every browser works, and so does your OctoPrint app. A VPN such
  as Tailscale needs its own app on every phone and computer.
- **No server to set up.** PiNozCam puts the gateway into your own free Cloudflare
  account. You rent nothing, and there is nothing to look after.
- **Your own way in.** Your data goes through your own Cloudflare account, not through
  a server of PiNozCam or of a 3D printing service.
- **A much larger network.** Cloudflare has servers in [more than 340 cities](https://www.cloudflare.com/network/).
  When Tailscale finds no direct way, it sends your data through one of its relay
  servers in [about 27 cities](https://tailscale.com/kb/1232/derp-servers).
- **28 hours of HD video each day**, at 20 fps. That is more than a day has.
- **Several connections at the same time**, for example Chrome on your computer and an
  app on your phone.
- **All your printers share one gateway.** A view has no time limit. The free plan of
  some other services allows only one printer, or only 5 fps.
- **Log in with Face ID, Touch ID or your fingerprint.** Save a **passkey** once. After that
  your browser opens the address without a password.
- **Encrypted, with two logins:** one for the address, and the one of your OctoPrint.
- **You see who is online.** The PiNozCam tab shows the connected apps and browsers, for
  example "Chrome · Mac +2". Move the mouse over it to see all of them. Is one of them
  unknown? **New password** logs out everybody at once.
- **It switches itself off.** Set **Turn off after** to some minutes, hours or days.
  Remote access then ends without you.

### Works with the apps you know, besides your browser

<a href="/assets/img/plugins/pinozcam/page-iphone.jpg" data-lightbox="pinozcam" data-title="iPhone: OctoApp, OctoPod (open source) and Polymer"><img src="/assets/img/plugins/pinozcam/page-iphone.jpg" alt="OctoApp, OctoPod and Polymer on an iPhone" width="1240"></a>

<a href="/assets/img/plugins/pinozcam/page-android.jpg" data-lightbox="pinozcam" data-title="Android: Printoid, live video at 20 fps in Printoid, OctoRemote"><img src="/assets/img/plugins/pinozcam/page-android.jpg" alt="Printoid and OctoRemote on Android" width="1240"></a>

| App | Phone | Price of the app |
|---|---|---|
| [OctoPod](https://apps.apple.com/us/app/octopod-for-octoprint/id1412557625) | iPhone | free, **[open source](https://github.com/gdombiak/OctoPod)** |
| OctoApp | [iPhone](https://apps.apple.com/us/app/octoapp-for-octoprint-klipper/id1658133862), [Android](https://play.google.com/store/apps/details?id=de.crysxd.octoapp) | free, some extras cost money |
| [Polymer](https://apps.apple.com/us/app/polymer-octoprint-3d-printing/id1260531874) | iPhone | free |
| [OctoRemote](https://play.google.com/store/apps/details?id=com.kabacon.octoremote) | Android | free, some extras cost money |
| Printoid | Android: [Lite](https://play.google.com/store/apps/details?id=fr.yochi76.printoid.phones.trial), [Premium](https://play.google.com/store/apps/details?id=fr.yochi76.printoid.phones.premium) | Lite is free; the video needs Premium, which costs money |
{: .table .table-bordered .table-striped}

You need no app: the browser of your phone, tablet or computer works too.

### HD live video, no paid plan

| HD video (1280x720) of one camera, one viewer | Free time each day |
|---|---|
| 20 fps (default) | about 28 hours: all day and all night |
| 30 fps | about 18 hours |
{: .table .table-bordered .table-striped}

- **Direct video (WebRTC)** goes straight from your board to you, if your camera runs with
  camera-streamer. It uses nothing of the daily limit.

[How to set up remote access](https://pinozcam.readthedocs.io/en/latest/remote-access/)

## 🖥️ OctoPrint interface

PiNozCam adds its own tab to OctoPrint. The settings are under **Settings → PiNozCam**.

<a href="/assets/img/plugins/pinozcam/interface-tab.png" data-lightbox="pinozcam" data-title="PiNozCam tab in OctoPrint"><img src="/assets/img/plugins/pinozcam/interface-tab.png" alt="PiNozCam tab in OctoPrint" width="1240"></a>

**Everything is fine.** The status shows the AI, the board temperature, Telegram, Discord and
who is connected:

<a href="/assets/img/plugins/pinozcam/interface-status.png" data-lightbox="pinozcam" data-title="PiNozCam status during a normal print"><img src="/assets/img/plugins/pinozcam/interface-status.png" alt="PiNozCam status during a normal print" width="1240"></a>

**A failure.** The bar is red, and **Recent detections** shows what the AI saw:

<a href="/assets/img/plugins/pinozcam/interface-failure.png" data-lightbox="pinozcam" data-title="PiNozCam status with a detected failure"><img src="/assets/img/plugins/pinozcam/interface-failure.png" alt="PiNozCam status with a detected failure" width="1240"></a>

## 🧩 Supported systems

- OctoPrint 1.8 or newer with Python 3.7 or newer
- Linux on ARM (64-bit or 32-bit) or x86-64: Raspberry Pi, Orange Pi, Radxa, Jetson, PC
- macOS 14 or newer on Apple Silicon

PiNozCam does not run on Windows, Intel Macs, FreeBSD or Android (Octo4a).

## 🔒 Private by default

The AI sends no picture anywhere, and PiNozCam collects no statistics. Pictures and printer
data leave your network only when **you** turn on Telegram, Discord, the webhook, browser
notifications or remote access, or when you press **Test** there. All these connections use TLS
and check the certificate. Only a webhook in your own network can use `http://`.

Remote access and browser notifications go through your own Cloudflare account. A notification
then goes through the push service of your browser (Google, Apple, Mozilla or Microsoft), which
cannot read it. All connections between your device, Cloudflare and your board are encrypted.
Cloudflare can read all data that goes through it, for example the camera pictures and your
commands: this is not end-to-end encryption.

**If the camera picture is what matters most to you, use direct video (WebRTC).** Your board
encrypts the video and sends it straight to you. It does not go through Cloudflare. Single
pictures, for example of an alert, and the normal video do. You see the normal video until the
direct video starts, and when the direct way does not work.

[What is sent, and to whom](https://pinozcam.readthedocs.io/en/latest/#-private-by-default)
