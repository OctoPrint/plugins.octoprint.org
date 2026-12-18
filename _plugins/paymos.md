---
layout: plugin

id: paymos
title: Paymos Crypto Payments
description: Accept 4 stablecoins (USDT, USDC, USD1, DAI) and gold-backed XAUT in OctoPrint for 3D print shops, makerspaces, and print-on-demand farms via Paymos Merchant API v1.
authors:
- Paymos Labs
license: MIT

date: 2026-12-15

homepage: https://paymos.io/docs/overview
source: https://github.com/Paymos-labs/octoprint-paymos
archive: https://github.com/Paymos-labs/octoprint-paymos/archive/main.zip

privacypolicy: https://paymos.io/privacy

tags:
- payments
- crypto
- invoicing
- webhooks
- print farm

screenshots:
- url: /assets/img/plugins/paymos/banner.png
  alt: OctoPrint-Paymos architecture and feature overview
  caption: Print-job quoting, HMAC-SHA256 invoice creation, fail-closed webhook verification, and zero-dependency hardening.

featuredimage: /assets/img/plugins/paymos/banner.png

compatibility:
  octoprint:
  - 1.9.0
  os:
  - linux
  - windows
  - macos
  - freebsd
  python: ">=3.9,<4"

attributes:
- cloud
- commercial
- ai-developed

---

**OctoPrint-Paymos** brings official [Paymos](https://paymos.io) custodial crypto payment processing to OctoPrint for 3D print shops, university makerspaces, and print-on-demand farms — built with **zero third-party runtime dependencies** (Python standard library only).

## Features

- **Automatic Print-Job Quoting & Invoicing:** Calculates transparent job quotes from print time and filament weight (with optional minimum charge and 45 ISO 4217 fiat currency minor-unit precision rules) and creates hosted checkout invoices via `POST /v1/invoices`.
- **Supported Assets & Networks:** Accepts 4 stablecoins (`USDT`, `USDC`, `USD1`, `DAI`, 2 invoice decimals) and gold-backed `XAUT` (6 invoice decimals) across 13 mainnet deposit networks (`TRC20`, `ERC20`, `BEP20`, `POLYGON`, `ARBITRUM`, `OPTIMISM`, `BASE`, `TON`, `AVAX`, `SOL`, `NEAR`, `SUI`, `PLASMA`) and 11 withdrawal networks (`NEAR` and `SUI` are deposit-only) ([Supported Currencies](https://paymos.io/docs/supported-currencies)).
- **Unified Single API Host:** Both Production (`pk_live_*` / `rk_live_*`) and Sandbox (`pk_test_*` / `rk_test_*`) connect exclusively over TLS 1.2+ with no redirect following to `https://api.paymos.io`, signed with canonical HMAC-SHA256 (`Authorization: HMAC-SHA256 {api_key}:{base64_hmac_sha256}` and `X-Request-Timestamp`) ([Overview](https://paymos.io/docs/overview), [Testing](https://paymos.io/docs/testing)).
- **Fail-Closed Webhook Receiver (`/plugin/paymos/webhook`):** Verifies `X-Webhook-Signature` (`t=<unix>,v1=<hex>`) in constant time with dual-`v1=` secret rotation, 300-second replay protection, 256 KiB payload cap, per-event deduplication, monotonic terminal status protection, and strict RFC 9457 `ProblemDetails` responses ([Webhooks](https://paymos.io/docs/webhooks), [Webhook Verification](https://paymos.io/docs/webhooks/verify)).
- **OctoPrint Security Integration:** Enforces `SettingsPlugin` admin path restrictions, write-only masked secrets, re-authentication requirements for credential edits, template auto-escaping, and graceful offline handling without affecting active prints.

## External Services & Privacy

- All API requests go exclusively to `https://api.paymos.io` over HTTPS with certificate validation; hosted checkout links are strictly allowlisted to `https://checkout.paymos.io/invoice/{id}`.
- The plugin contains **no telemetry or tracking code**.
- If `https://api.paymos.io` is unreachable or the OctoPrint host runs offline, API calls return clean error responses without interfering with OctoPrint or active prints.
- Pricing: the plugin itself is MIT-licensed and free to install. Paymos charges a 1.0% standard incoming payment processing fee (configurable 0–100% payer pass-through; reduced down to 0.3% on request for high-volume merchants) and 0% Paymos withdrawal commission (disclosed subsidised network fee only) ([Pricing](https://paymos.io/pricing)).
- See the [Paymos Privacy Policy](https://paymos.io/privacy) for details on payment data processing.

## Setup

1. Install via OctoPrint's Plugin Manager or pip from [Paymos-labs/octoprint-paymos](https://github.com/Paymos-labs/octoprint-paymos).
2. Create a merchant project at [paymos.io](https://paymos.io) (self-serve Sandbox and Production with no KYC/KYB gating at sign-up) and generate a Payments API key (`pk_test_*` or `pk_live_*`) plus secret.
3. Open **OctoPrint Settings → Paymos Crypto Payments**, enter your Project ID, API key, API secret, and webhook signing secret, and click **Test Connection**.
4. Configure your webhook endpoint in Paymos Dashboard to point to `https://<your-octoprint-host>/plugin/paymos/webhook`.
