# Hillstone v1.0 — verification

## Build
- Package: `com.hillstone.app` (versionName `1.0`, versionCode `1`, minSdk 21, targetSdk 33)
- APK: `Hillstone.apk` (465K), SHA256 `7cdcc779e3277c6cd48ad7a10d96744616dafe602e48d401417a975e7c329508`
- Signed: `apksigner verify --print-certs` → Verifies (DN `CN=Hillstone, OU=Personal, O=Personal, L=NA, ST=NA, C=US`)
- Static guards: `python3 tests/check_sources.py` → `TOTAL: 107/107 passed`

## Install (on-device, ADB)
- Device: itel `itel-P671L` (`P671L-OP`), ADB over Wireless debugging (`127.0.0.1:36403`)
- `adb install -r Hillstone.apk` → `Success`
- Overlay permission granted for test: `adb shell appops set com.hillstone.app SYSTEM_ALERT_WINDOW allow` (app also prompts in-UI via `Settings.ACTION_MANAGE_OVERLAY_PERMISSION`).

## Runtime (on-device)
- Launch: `adb shell am start -n com.hillstone.app/.MainActivity` → topResumed `com.hillstone.app/.MainActivity`
- Target/home URL: `https://www.smp.com.ng/upload_scores.php?bcode=2da7c33b05`
- Page load (logcat `Hillstone:D`): app loaded the target URL; site redirected to login as expected for unauthenticated session (`/index.php` → `/login` → `/login/`). `finished https://www.smp.com.ng/login/` observed. Screenshot: `verification/main-page.png`.

## Manual refresh (on-device)
- Tapped native refresh button (same coordinates as wrapper family).
- Logcat evidence:
  - `DIAG manual refresh url=https://www.smp.com.ng/login/login.php`
  - `DIAG visitedHistory url=... reload=true`
  - `finished https://www.smp.com.ng/login/login.php`

## Floating overlay / same-WebView handoff (on-device)
- Tapped floating trigger.
- Logcat evidence (handoff to overlay): `DIAG overlay adopted live WebView url=https://www.smp.com.ng/index.php` (same live WebView moved, no new WebView/load). MainActivity paused/stopped/saved state while overlay owned the view. Screenshot: `verification/overlay.png`.
- Logcat evidence (return to fullscreen): `expand to full chart` / `DIAG reattached live WebView from overlay; no reload` / `DIAG onResume`. Subsequent navigation inside the same WebView succeeded (`nav https://www.smp.com.ng/view_staff.php`, `finished ...`, `DIAG saveLastUrl WRITE url=https://www.smp.com.ng/view_staff.php`), confirming the live WebView was preserved (no reload). Screenshot: `verification/fullscreen-return.png`.

## Branding / identity
- Official Hillstone Academy logo (sourced from `smp.com.ng/hil_272e8d1e_pictures/logo.jpeg`, Hillstone Academy entry on SchoolsPortal) used for launcher/splash/bubble mark.
- Brand accent blue `#1A4FA0` (sampled from logo). No Deriv/Bybit/TradingView identity remains (guarded).

## Notes
- The target site redirects unauthenticated sessions to login; the wrapper loads the given URL and preserves session/cookies/state. Auth/login URLs are intentionally not persisted as last-URL.
- ADB reconnected during session (`adb-up.sh`).
