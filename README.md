# HumNote

[Русский](README.ru.md) | English

[![CI](https://github.com/RVMXL/HumNote/actions/workflows/ci.yml/badge.svg)](https://github.com/RVMXL/HumNote/actions/workflows/ci.yml) [![Release](https://github.com/RVMXL/HumNote/actions/workflows/release.yml/badge.svg)](https://github.com/RVMXL/HumNote/actions/workflows/release.yml)

**HumNote** — a mental dictaphone for melodies: hum or whistle a melody —
the app recognizes the notes, aligns them to a tempo grid and hands you
**MIDI** or **WAV**. Runs **fully offline**: recording, recognition (YIN),
synthesis, export and history — everything happens on the device. No server,
no accounts, no analytics — data never leaves the device.

## How it works

| Stage | What happens |
|---|---|
| Recording | Big button (Shazam-style): microphone via the Web Audio API, a cascade of HPF 70 Hz (24 dB/oct) + LPF 4.5 kHz, pitch-detection frames every 40 ms, up to 60 seconds. Live: the current note and signal level |
| Recognition | The **YIN** algorithm (de Cheveigné & Kawahara, window 2048, parabolic interpolation) with anti-subharmonic correction — male voices don't drop an octave down; then an adaptive noise gate based on the loudness distribution, a median filter, segmentation with hysteresis and glissando cutoff, gap splicing, two-sided octave correction (down and up) and tempo fitted by grid fitting; quality verified against the Praat reference on real recordings: 92–100% pitch accuracy |
| Tempo | BPM is estimated automatically from the median inter-note interval (folded into 65–190) and adjusted on the fly with a 40–220 slider |
| Quantization | A grid of 1/4 · 1/8 · 1/16 of a bar (default 1/8), monophonic clamp — notes realign to the bar when BPM or the grid changes |
| Result | Piano roll (a canvas with a bar grid and octave labels), player: Sine — an additive timbre with overtones (low notes are audible without distortion on the phone speaker), Square; a position slider; MIDI/WAV export and the system Share |

## Key features

- **Fully self-contained** — not a single network request: recognition,
  synthesis (including offline WAV rendering via OfflineAudioContext) and
  export all run on the device. Sketch history — localStorage (up to 100
  entries).
- **MIDI export** — Standard MIDI File Type-0 (PPQ 480, tempo meta event):
  opens in any DAW or piano roll editor; quick MIDI export right from the
  history.
- **WAV export** — PCM16, 44.1 kHz, the synthesized version is rendered on
  the device.
- **Share** — the system share sheet (Web Share API / @capacitor/share) with
  a fallback to downloading the file.
- **Sketch history** — load, quick MIDI export, delete; names can be edited
  before saving.
- **Demo melody** — "Ode to Joy" in one tap: the piano roll, the player and
  export can be tried without a microphone.
- **Safe microphone** — recording only after explicit permission, raw signal
  without browser NS/AGC (they ruin whistling); filters remove hum and the
  highs beyond the voice range; auto-stop at the 60-second limit.
- **8 UI languages** — English, Русский, Español, Português, Français,
  Deutsch, 中文, 日本語: the language is detected automatically and can be
  switched in the header.
- **Dark and light themes** — a one-tap choice, remembered between launches;
  by default the theme follows the system setting.
- **Back gesture = step back** — the Android system button/gesture and the
  iOS swipe don't minimize the app; instead they cancel the recording or
  return from the result to the recording screen.

## Download

Ready-made builds — in the **[Releases](https://github.com/RVMXL/HumNote/releases)**
section. A single release is built and published by CI on a `v*` tag push.
Version history — in [`CHANGELOG.md`](CHANGELOG.md) and the per-version
release notes in [`docs/`](docs/).

| Artifact | Platform | What it is |
|---|---|---|
| `HumNote-<ver>-android.apk` | Android 8.0+ (ARM64/ARM32/x86_64) | The app, runs fully offline |
| `HumNote-<ver>-web.zip` / `.tar.gz` | any OS | A static site: unpack and deploy on any hosting |

Recording in the web version works in Chrome/Safari over HTTPS (or on
`localhost`).

## Building from source

Requires [Bun](https://bun.sh) 1.2+ (or Node.js 20+ with npm).

```bash
bun install
bun run lint        # eslint
bunx tsc --noEmit   # strict typing
bun run build       # next build → static site in out/
bun run dev         # dev mode at http://localhost:3000
```

The entire audio engine is isolated in `src/lib/audio/` (pure TypeScript,
no React): `yin.ts` — pitch detection, `analysis.ts` — post-processing and
quantization, `midi.ts` — the SMF writer, `synth.ts` — synthesis and WAV
rendering, `recorder.ts` — microphone capture.

Android: `bun run build && bunx cap sync android` → `android/` is built in
Android Studio or with `./gradlew assembleRelease` (signing via
`keystore.properties`, see `.github/workflows/release.yml`).

## Android

- Release APKs are signed with a stable upload key (RSA-4096, valid for
  30 years). **Certificate SHA-256:**
  `07:2D:73:DD:CE:FC:E9:66:8B:B3:81:4C:31:61:0F:43:AA:9B:28:49:5B:46:9B:3C:8C:71:77:19:76:D3:9F:1D`.
  Updates install on top of installed versions; if installation warns about
  the signature — the APK did not come from an official release.
- The key is stored only in the repository's GitHub Secrets; it never gets
  into git (`.gitignore`). In CI the key SHA-256 and the certificate
  fingerprint are verified against pins — a swapped secret breaks the build
  instead of quietly signing the APK with someone else's key. Losing the key
  = being unable to update the app over an installed one, so backing up the
  key is the owner's responsibility.
- Permissions: `RECORD_AUDIO` (recording the melody — the core function) and
  `INTERNET` (a WebView requirement; the app itself never goes online).
- The app works offline: the WebView serves the bundled assets locally.

## Security

See [SECURITY.md](SECURITY.md). In short: an app with no backend and no
authentication, data never leaves the device, signing keys live only in CI
Secrets, dependencies are pinned by `bun.lock`.

## Third-party components

Authors and licenses of the libraries used — in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## License

The repository code — [Apache License 2.0](LICENSE) (© 2026 RVMXL): free to
use, modify and redistribute while keeping the license notice. Ready-made
builds from Releases — same principle: install, use, share.

## Support

If the project turned out to be useful, you can support the author:

* **USDT (TRC-20):** `TCq2uVAyJXj8nhA9vZuE1PPMCVq7zVKUo6`
* **TON / USDT (TON):** `UQCgJWZwDLIZ9DTHslrPIFtrx1grTxR1I9Hm1hlnnlVtkTnG`
* **Solana (SOL / USDT):** `CGEmjACKaVNMVkSmurbz9eNT2jD7eHyuA8qdwLogN5Zz`
* **Monero (XMR):** `47bFVBzXMreKg4TFyFWrS6DPGG762dDnb23a2brw7pXxAHztfBBh1EKjTbCNDmUe4i6TsiLjBVB46b9NYZhJ4hL8QhP5oRy`
* **Bitcoin (BTC):** `bc1qax6cc08q5p0l944de4kapnangzw69nuzd9f53e`
* **Ethereum (ETH):** `0x72f0d50a7b88cc10D48015135215A2b1BD81AD0E`
