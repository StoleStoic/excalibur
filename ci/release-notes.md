Excalibur is a private, open-source web browser for Windows, built on Chromium @CHROMIUM@ with the ungoogled-chromium patches.

## Download

- **`excalibur_@VERSION@_installer_x64.exe`** — installer for 64-bit Windows 10/11.
- `excalibur_@VERSION@_windows_x64.zip` — portable copy; unzip and run `chrome.exe`.
- `SHA256SUMS.txt` — checksums for both files.

The installer is not code-signed yet, so Windows SmartScreen will warn that the publisher is unknown. Choose **More info → Run anyway**.

## What's in it

- No Google sign-in, sync, AI features, telemetry or background requests to Google.
- Third-party cookies blocked, Do Not Track on, HTTPS-Only Mode on, WebRTC limited so it doesn't leak your local IP address.
- Full Chromium DevTools; load your own extensions from `chrome://extensions` with Developer mode on.
- Installs beside Chrome, Edge or Chromium with its own profile and settings.

## Known limitations

- **No automatic updates.** Check this page for new versions and install them by hand.
- No built-in ad blocker yet.
- Menus, the first-run page and the icon still say Chromium / ungoogled-chromium.
- No Safe Browsing (phishing and malware warnings), because it depends on Google.
- Password saving and autofill are off by default; they can be turned on in Settings.
- Installing from the Chrome Web Store needs the extra steps shown on the first-run page.

Built by GitHub Actions: https://github.com/@REPO@/actions/runs/@RUN_ID@
