# Hillstone v1.3 — verification

## Build
- Package: `com.hillstone.app` (versionName `1.3`, versionCode `4`, minSdk 21, targetSdk 33)
- APK: `Hillstone.apk` (465K), SHA256 `a8b6febaaf74cde131d4192ed976122ea840f17cf2d857576df936f696eb018c`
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

## v1.1 fix
- Fixed HTML `<select>` dropdowns not opening: WebView now uses Activity context (`new WebView(this)`) instead of application context, and is explicitly focusable. Overlay window no longer uses `FLAG_NOT_FOCUSABLE` so form controls work in overlay.
- Static guards added: `webview_activity_context`, `webview_focusable_for_selects`, `overlay_focusable_for_selects`.

## v1.2 update
- Added a desktop/mobile view toggle button (bottom-right, left of refresh). Persists choice (`hillstone_desktop_mode`).
- Desktop mode sets desktop UA + wide viewport/overview mode and injects `width=1280` viewport meta on page finish so responsive pages render in desktop layout.
- v1.2 installed on connected device (itel P671L, adb `127.0.0.1:45461`) and relaunched after install. Toggle presence confirmed via UI dump (content-desc switches between "Switch to desktop view" / "Switch to mobile view").

## v1.3 update
- Removed overlay floating button/function from MainActivity (no overlay trigger/handoff from main UI).
- Replaced separate refresh/desktop buttons with one movable menu button. Tap shows options: Refresh, and Switch to desktop/mobile view (label reflects current mode).
- Kept existing features intact (restore state, keep-alive, uploads, splash, manual refresh, desktop mode).
