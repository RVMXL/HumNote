# Changelog

[Русский](CHANGELOG.ru.md) | English

All notable changes to HumNote are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versions follow [Semantic Versioning](https://semver.org/). Each version's
section is the source of the release notes: a `vX.Y.Z` tag requires a
non-empty `## [X.Y.Z]` section in this file (the release gate checks for its
presence and does not publish a release without notes).

## [1.1.2] — 2026-10-31

Recognition has been verified against a reference pitch track (Praat) on real
recordings of humming and whistling — and brought up to 92–100% correct note
pitches.

### Fixed
- **Floating-point phrase-splitting bug**: three 40 ms frames give a gap of
  0.120000000001 s — comparing against the 0.12 threshold without a tolerance
  cut the phrase into pieces, and single transitional frames became "notes"
  (the source of extra notes and octave jumps inside a melody).
- **Upward octave errors** on voices with a weak first harmonic (whistling
  timbre): the YIN scan picked up a half-period dip that passed the
  threshold. A symmetric guard has been added: if the dip at 2·T is
  decisively deeper (<45% of the current one), the period is doubled; the
  downward guard requires a non-zero dip, the upward one requires 4× the
  quality — so clean frames are not broken.
- **Glissandi are no longer split into fake notes**: a run where the pitch
  drifts continuously (median shift >0.35 semitone per frame) produces no
  notes at all; a segment stretched by more than 5 semitones inside is
  treated as a transition and dropped — a wrong note in the sequence is
  worse than a gap.
- **Tempo is fitted by grid fitting**: the seed from the median interval is
  refined by searching ±60% — whose 1/8 grid lands best on the note attacks.
  At equal quality the slower candidate wins (a waltz at ~86 BPM is not
  shown as 173).
- **Softer noise gate** (noise×1.8, loudness×0.05 instead of ×2.2/×0.06): on
  recordings with crowd/background noise, quiet singing no longer drops out
  entirely.
- Short notes (<0.22 s) pass an elevated confidence threshold (median
  probability ≥0.72) — transitional junk is filtered out, fast clean notes
  remain.

### Added
- **DSP regression in CI** (`bun run test:dsp`): a synthetic corpus — voice,
  whistling, vibrato-legato, raspy bass (an octave-down trap), weak first
  harmonic (an octave-up trap), subharmonic junk, glissandi, noise.
- Evaluation on real recordings (Wikimedia Commons: female humming, whistled
  "La donna è mobile", "Happy Birthday" sung against street noise) against
  an independent Praat reference: note pitch 92–100% correct (±70 cents),
  octave errors ≤4%, the note sequence is unchanged by quantization, attack
  shift on the 1/8 grid — 33–63 ms.

### Known limitation
- Polyphony (singing/whistling over an accompaniment, historical recordings
  from 1904) is recognized only partially — the engine is monophonic by
  design.

## [1.1.1] — 2026-10-26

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

## [1.1.0] — 2026-10-26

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

## [1.0.0] — 2026-10-26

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
