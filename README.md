# Hillstone (Android WebView wrapper)

A small signed Android wrapper for the Hillstone SchoolsPortal scores page (`https://www.smp.com.ng/upload_scores.php?bcode=2da7c33b05`).

## What it does

- Opens the Hillstone score-upload portal in a native WebView.
- **Official Hillstone logo** (Hillstone Academy logo from SchoolsPortal) used for splash/launcher/bubble.
- **Restore state**: restores WebView state and the last visited (non-auth) URL; keeps session cookies.
- **Floating overlay**: moves the *same* live WebView into a draggable/resizable overlay (no reload, no second WebView). Minimize to a bubble and expand back.
- **Manual refresh**: refresh button in full screen and in the overlay (no auto-retry loop).
- **Uploads**: native file chooser so file uploads work.
- **Keep-alive**: low-importance foreground service.

## Identity

| Field | Value |
|---|---|
| App label | Hillstone |
| Package | `com.hillstone.app` |
| Version | 1.2 (versionCode 3) |
| Min / target SDK | 21 / 33 |
| Home URL | `https://www.smp.com.ng/upload_scores.php?bcode=2da7c33b05` |

## Build

```sh
./build.sh
# outputs Hillstone.apk
```

Static guards:

```sh
python3 tests/check_sources.py
```

## Verify (on-device)

```sh
adb install -r Hillstone.apk
adb shell am start -n com.hillstone.app/.MainActivity
```

See `verification/RESULTS.md` for on-device evidence (install, page load, refresh, overlay same-WebView handoff/return, screenshots).

## Release artifact

- `Hillstone.apk` — signed release APK
- `SHA256SUMS` — SHA-256 of the APK

## Notes

- Unofficial wrapper, not affiliated with Hillstone/SchoolsPortal.
- The site requires login; the wrapper loads the given URL and preserves session state. Auth/login URLs are intentionally not persisted as the last-URL restore target.
