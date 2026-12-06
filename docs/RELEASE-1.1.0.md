# HumNote 1.1.0 — 8 UI languages and a rebuilt recognition pipeline

[Русский](https://github.com/RVMXL/HumNote/blob/main/docs/RELEASE-1.1.0.ru.md) | English

An interface for the whole world and noticeably more accurate recognition.

### Added
- **8 UI languages** (English, Русский, Español, Português, Français,
  Deutsch, 中文, 日本語) with automatic detection from the system language,
  a switcher in the header and a remembered choice; everything is localized —
  menus, toasts, microphone errors, date formats and plurals.
- **Dark and light themes** with a switcher in the header: the choice is
  remembered, by default it follows the system setting; the theme is applied
  before the first frame (no flash) and syncs the status bar color.
- **Back gesture = step back**: the Android system button/gesture and the
  iOS swipe no longer minimize the app — back cancels the current recording
  or returns from the result to the recording screen (in-app navigation
  history via the History API).

### Fixed
- **Dropdown readability** in the dark theme: the app did not set the `dark`
  class on `<html>`, so Radix components (quantization, timbre) rendered
  light tokens on a dark background — nearly invisible items. Now all
  components are moved to theme tokens.
- The "New recording" button is highlighted with the UI accent color — it
  became noticeable on the result screen.

### Changed
- **Reworked the note recognition pipeline** — less "mush" and fewer
  spurious notes, whistling is recognized correctly:
  - the microphone hands over the raw signal (browser noise suppression and
    AGC are off — they crushed whistling and "pumped up" the volume in the
    middle of a note);
  - YIN no longer discards weak frames but honestly reports the confidence,
    which the pipeline filters (continuity across note transitions);
  - an adaptive noise gate based on the recording's loudness distribution
    (breath and room noise are cut off, quiet singing stays);
  - segmentation with hysteresis: a note change is accepted only after two
    stable frames — vibrato and pitch slides no longer split a note into
    pieces;
  - a median filter inside the "runs" between pauses removes single octave
    outliers; octave "sandwiches" (X · X±12 · X) collapse;
  - minimum note duration 100 ms, MIDI range 36–96.

---

Self-contained builds: the internet and a server are NOT needed — recording,
note recognition, synthesis and export run right on the device.

**Android** — the app (APK), fully offline.
**Web** — a static site: unpack and deploy on any hosting (nginx, Caddy,
GitHub Pages, Cloudflare Pages). Microphone recording requires HTTPS (or
localhost).

SHA-256 checksums — in the `SHA256SUMS.txt` file in the release.
Android is signed with a stable key: the certificate SHA-256 is in the README
("Android" section).


**Full Changelog**: https://github.com/RVMXL/HumNote/compare/v1.0.0...v1.1.0
