# HumNote 1.1.2 — 92–100% pitch accuracy against the Praat reference

[Русский](https://github.com/RVMXL/HumNote/blob/main/docs/RELEASE-1.1.2.ru.md) | English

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


**Full Changelog**: https://github.com/RVMXL/HumNote/compare/v1.1.1...v1.1.2
