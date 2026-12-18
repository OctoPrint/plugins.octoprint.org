---
layout: plugin

id: lavka
title: Лавка
description: Owner tab for a one-printer shop, with a printed-piece catalog, camera, queue and order status. English is the main language. Public page and Telegram are optional and are not started by the plugin.
authors:
- MagickWorldss
license: AGPLv3

date: 2026-12-13

homepage: https://github.com/MagickWorldss/OctoPlugin
source: https://github.com/MagickWorldss/OctoPlugin
archive: https://github.com/MagickWorldss/OctoPlugin/archive/refs/tags/0.6.3.zip

tags:
- camera
- queue
- ui
- notification

screenshots:
- url: /assets/img/plugins/lavka/shop.jpg
  alt: Public shop page with the printer camera, queue count and order form
  caption: The optional public page. The OctoPrint tab is the owner view and does not put printer controls on this page.

featuredimage: /assets/img/plugins/lavka/shop.jpg

compatibility:
  octoprint:
  - 1.8.0
  python: ">=3.7,<4"

attributes:
- ai-developed

---

Лавка is a shop tab for one printer. English is the main language of the tab and the settings. The first block on the tab is Printed: a photo, a title, and the item price without shipping. The public page only displays those cards. Below that the owner sees the camera, temperatures, the queue with contact details, and buttons to mark an order as printing, paid, shipped or delivered. A setting can hide the navbar entry. Customers do not get printer controls from this plugin.

The optional public page switches between English, Lithuanian, and Russian. The bot follows the Telegram language, or /lang en.

The plugin keeps orders on disk next to OctoPrint. It does not call a cloud service and it does not install system packages or services. A public web page, a Telegram bot and a TikTok restream exist in the same repository as separate programs. You start those yourself if you want them. The tab still works when they are absent.

Prices are three lines: plastic, labor, and shipping. The item price is plastic plus labor. Shipping is added on top and is snapshotted onto the order, so a later change of rates applies only to the next order.

Donate links, if you want to support the author, are not required to install or use the plugin:

- https://revolut.me/smokier
- https://paypal.me/Rubasheuski
