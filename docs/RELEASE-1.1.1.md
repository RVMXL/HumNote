# HumNote 1.1.1 — Male voice: YIN anti-octave correction

[Русский](https://github.com/RVMXL/HumNote/blob/main/docs/RELEASE-1.1.1.ru.md) | English

The male voice no longer drops an octave (and no longer "farts" in the phone
speaker).

### Fixed
- **Octave-down error on male voices** — the main cause of "notes that are
  too low": on a low voice with a raspy/impulsive glottal wave, YIN found a
  deeper minimum at 2·T and read the note an octave (sometimes two) below
  what was sung. An anti-subharmonic correction has been added: if there is
  a plausible minimum around T/2, the estimate is raised an octave; below
  the human floor E2 (≈ 82 Hz) frames are not discarded but folded back into
  the vocal register (discarding fragmented the phrase).
- **Low notes became audible and stopped distorting the speaker**: a small
  phone speaker physically cannot reproduce a pure sine below ~C3 — the note
  kept disappearing or "puffing". The Sine timbre is now additive
  (fundamental + 2nd and 3rd harmonics); for low notes the octave overtone
  component is boosted and the fundamental level slightly reduced — the
  pitch is unchanged, but the speaker has something to reproduce without
  clipping.
- A cascade of two high-pass filters (24 dB/oct, 70 Hz cutoff) on capture:
  hum from tables/wind/hands no longer pulls YIN into subharmonics; the top
  of the recognition range has been raised to 3200 Hz for high whistling.

### Changed
- The `scripts/check-remote.sh` script (`bun run sync:check|pull|push|restore`)
  — verification of the local state against GitHub and local backup layers
  before and after any work; protects against losing time after a sandbox
  rollback.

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


**Full Changelog**: https://github.com/RVMXL/HumNote/compare/v1.1.0...v1.1.1
