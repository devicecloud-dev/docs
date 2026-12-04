---
description: "The devices, OS versions, Maestro versions, report formats, runner types, API endpoints and upload formats DeviceCloud is retiring, when, and what to move to, plus what was removed recently."
---

# Deprecations & Removals

Before we remove a device, an OS version, a Maestro version, a report format, a runner type or an API endpoint, we mark it as deprecated and set a target date for its removal. This page lists what's deprecated now, and what was removed recently.

## Upcoming

Removal dates are targets, subject to change based on usage.

| Item | Kind | Target date | Move to |
|------|------|-------------|---------|
| `html-detailed` and `allure` | Report formats | 7 December 2026 | `--report html` or `--report junit`. See [Report formats](../artifacts/artifacts.md#report-formats) for what happens to runs that still pass them |
| iPhone 16 Pro (`iphone-16-pro`) | iOS device | 7 December 2026 | `iphone-16` (the default), `iphone-17`, `iphone-air`, `iphone-18-pro` or `iphone-18-pro-max` |
| Pixel 7 (`pixel-7`) | Android device | 14 December 2026 | `pixel-8` or `pixel-10` (`pixel-6` for API level 33). On Google Play, `pixel-8` keeps API level 34 |
| Maestro 2.2.0 | Maestro version | 14 December 2026 | 2.6.1 or newer |
| Google Play on `cpu1` | Runner type change | 14 December 2026 | Nothing: Google Play runs move to `m1` on their own. Test your app on `m1` first, see [Moving to Apple Silicon](../configuration/google-play-apis.md#moving-to-apple-silicon-m1) |
| `POST /uploads/flow`, the flow upload that `dcd` CLI 4.x uses | REST API endpoint | 1 March 2027 | The latest `dcd` CLI: `npm install -g @devicecloud.dev/dcd@latest`. If your CI pins a 4.x version, update the pin too |
| `GET /results/:uploadId/html-report` and `POST /results/:uploadId/download` | REST API endpoints | 1 March 2027 | `report-bundle` and `artifacts-bundle`, see [Download ZIPs through the CDN](../api/results.md#download-zips-through-the-cdn). The `dcd` CLI already uses them |

`dcd live` is deprecated too, with no removal date set. Use [`dcd device`](../cli/dcd-device.md) instead.

Uploads without envelope encryption are deprecated, with no date set yet for refusing them. That means any upload the CLI doesn't encrypt before sending: one from an out-of-date `dcd` CLI run with `--no-encrypt` or `DCD_ENCRYPT=0`, or from a CLI that doesn't apply envelope encryption at all. The current CLI always applies it and ignores both settings. Runs that upload without it print a warning that says so. Upgrade the CLI (`npm install -g @devicecloud.dev/dcd@latest`), and update the pin if your CI pins a version. See [Data Encryption](../security/security-overview.md#data-encryption).

## Recently removed

| Date | Removed |
|------|---------|
| 24 November 2026 | iOS 17. iPhone 14 runs iOS 18 |
| 9 November 2026 | The `gpu1` runner type. Android runs that still pass it run on `cpu1`, see [Runner Types](../configuration/runner-type.md) |
| 9 November 2026 | iPhone 16 Pro Max |
| 2 November 2026 | iPhone 15, iPhone 16 Plus and iPad Pro (6th Generation) |
| 26 October 2026 | Pixel 6 Pro, Pixel 7 Pro and Generic Tablet on API level 33 |
| 19 October 2026 | Android API levels 29-31 (Android 10-12) |
| 19 October 2026 | Maestro 2.0.4, 2.0.9, 2.1.0, 2.5.0, 2.5.1 and 2.6.0 |

## Support policy

When something is deprecated, and when it can be removed, is set out in our [Support Policy](support-policy.md).
