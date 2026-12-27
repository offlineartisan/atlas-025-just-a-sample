# atlas-025-just-a-sample

Modern open-source audio sampler plugin

## Background

Built from [BOBONA/Just-a-Sample](https://github.com/BOBONA/Just-a-Sample) (MIT) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-025-just-a-sample/releases) page:

- **Linux (`x86_64`)**: `atlas-025-just-a-sample-linux-x86_64.clap.tar.gz` — extract `atlas-025-just-a-sample.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-025-just-a-sample-macos-arm64.clap.tar.gz` — extract `atlas-025-just-a-sample.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=25 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_025_just_a_sample.so` to `atlas-025-just-a-sample.clap`.
On macOS, package `target/release/libatlas_025_just_a_sample.dylib` into `atlas-025-just-a-sample.clap/Contents/MacOS/atlas-025-just-a-sample`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
