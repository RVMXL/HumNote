# HumNote 1.0.0 — First release: a mental dictaphone for melodies

[Русский](https://github.com/RVMXL/HumNote/blob/main/docs/RELEASE-1.0.0.ru.md) | English

First release. A mental dictaphone for melodies: hum or whistle — get notes,
a piano roll and MIDI. Runs fully offline.

### Added
- Microphone recording: Web Audio API, speech-range filters (65 Hz–4.5 kHz),
  pitch-detection frames every 40 ms, up to 60 seconds per recording.
- Pitch recognition with the YIN algorithm (de Cheveigné & Kawahara) and
  parabolic interpolation — pure TypeScript, no external dependencies.
- Post-processing: adaptive noise gate, median filter, note segmentation,
  gap splicing, automatic tempo (BPM) estimation from the median inter-note
  interval.
- Quantization to a 1/4 · 1/8 · 1/16 bar grid (default 1/8) with a
  monophonic clamp; tempo is adjusted on the fly with a 40–220 BPM slider.
- Piano roll: canvas visualization with a bar grid, octave labels and a
  playhead without React re-renders (rAF + ref).
- Synthesizer: Sine/Square, playback and offline rendering.
- Export: MIDI (Standard MIDI File, Type-0, PPQ 480) and WAV (PCM16,
  44.1 kHz, rendered on the device via OfflineAudioContext); the system
  Share (Web Share API, on Android — @capacitor/share) with a download
  fallback.
- Sketch history: on-device localStorage (zustand persist), up to 100
  entries — load, quick MIDI export, delete; a demo melody ("Ode to Joy")
  to try it out without a microphone.
- Android build (Capacitor, `ru.rvmxl.humnote`): a serverless WebView,
  microphone recording via RECORD_AUDIO, release signing with a stable
  upload key.
- CI (lint, types, static build, debug APK build) and a release pipeline
  (signed APK + web archive, SHA-256 pins of the key and certificate,
  CHANGELOG as the source of release notes).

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


**Full Changelog**: https://github.com/RVMXL/HumNote/commits/v1.0.0
