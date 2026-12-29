# atlas-093-downspout

**Twin syrinx** · Couple two birdlike voices through a shared airway.

![Atlas 093 Twin syrinx CLAP editor with Trill, Syrinx, Chirp and Whistle controls](docs/screenshot.png)

[More in Voices and winds](https://github.com/offlineartisan/gedk-atlas#voices-and-winds) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [danja/downspout](https://github.com/danja/downspout) (MIT) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Huge experimental C++/DPF lab (~100 VST3s: syrinx, Turing, DDSP, SAM, Game of Life)

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-093-downspout/releases) page:

- **Linux (`x86_64`)**: `atlas-093-downspout-linux-x86_64.clap.tar.gz` — extract `atlas-093-downspout.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-093-downspout-macos-arm64.clap.tar.gz` — extract `atlas-093-downspout.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=93 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_093_downspout.so` to `atlas-093-downspout.clap`.
On macOS, package `target/release/libatlas_093_downspout.dylib` into `atlas-093-downspout.clap/Contents/MacOS/atlas-093-downspout`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
