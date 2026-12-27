# atlas-019-six-sines

6-operator free-matrix PM/AM/FM cross-modulation synth

## Background

Built from [baconpaul/six-sines](https://github.com/baconpaul/six-sines) (MIT) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-019-six-sines/releases) page:

- **Linux (`x86_64`)**: `atlas-019-six-sines-linux-x86_64.clap.tar.gz` — extract `atlas-019-six-sines.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-019-six-sines-macos-arm64.clap.tar.gz` — extract `atlas-019-six-sines.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=19 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_019_six_sines.so` to `atlas-019-six-sines.clap`.
On macOS, package `target/release/libatlas_019_six_sines.dylib` into `atlas-019-six-sines.clap/Contents/MacOS/atlas-019-six-sines`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
