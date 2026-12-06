# HumNote Security Policy

Русский: [SECURITY.ru.md](SECURITY.ru.md)

## Architecture: no server

HumNote is a static app with no backend. Note recognition, synthesis, MIDI/WAV
export and sketch history run **entirely on the device**:

- microphone recording — the Web Audio API inside the page/WebView;
- history — the device's localStorage, data is never sent over the network;
- the app contains no analytics, telemetry, ads or accounts;
- the app makes no network requests (the single Android `INTERNET` permission
  is a WebView system requirement).

## Signing keys

- Release APKs are signed with a stable upload key (RSA-4096, valid for
  30 years).
- The key is stored **only** in the repository's GitHub Secrets; it never
  gets into git (`.gitignore`). In the workflow the key and certificate
  SHA-256 are verified against pins — a swapped secret breaks the build
  instead of quietly signing the APK with someone else's key.
- The signing certificate SHA-256 is published in the README (the "Android"
  section) — verify it after updates.

## Updates on top of installed versions

Updates install on top of older installations because all releases are signed
with the same key. If installation warns about a signature mismatch — the APK
did not come from an official release.

## How to report a vulnerability

Use [Security Advisories](https://github.com/RVMXL/HumNote/security/advisories/new)
or open an issue with the `security` label (for sensitive details — a private
advisory). Please do not publish exploitable examples publicly until a fix is
released.

## Third-party components

Dependencies are pinned by `bun.lock`; their authors and licenses are in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Security updates for
dependencies come through Dependabot.
