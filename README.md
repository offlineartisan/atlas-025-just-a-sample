# atlas-025-just-a-sample

**Turning point** · Play a pitched loop with crossfades and reverse.

![Atlas 025 Turning point Scandinavian Portable CLAP editor with Tune, Drift, Attack and Release controls](docs/screenshot.png)

[More in Samplers and loops](https://github.com/offlineartisan/gedk-atlas#samplers-and-loops) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [BOBONA/Just-a-Sample](https://github.com/BOBONA/Just-a-Sample) (MIT) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Scandinavian Portable UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Modern open-source audio sampler plugin

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-025-just-a-sample/releases) page:

- **Linux (`x86_64`)**: `atlas-025-just-a-sample-linux-x86_64.clap.tar.gz` — extract `atlas-025-just-a-sample.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-025-just-a-sample-macos-arm64.clap.tar.gz` — extract `atlas-025-just-a-sample.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Editor

The **Scandinavian Portable** panel uses GEDK’s native controls. Drag vertically to adjust a macro, hold Shift for finer changes, scroll to step, or right-click to restore its default.

## Build from Source

Use Rust 1.95+ and the [Atlas build kit](https://github.com/offlineartisan/gedk-atlas/tree/6544bfecb5038a3be0ee7e4e5ea670ba800785c5/build-kit) for the matching GEDK controls, DSP and fonts. From this checkout, run

```bash
git clone --depth 1 https://github.com/offlineartisan/gedk-atlas.git ../gedk-atlas
bash ../gedk-atlas/build-kit/build.sh .
```

The native CLAP file or Apple Silicon bundle is written to `dist/`. Mac builds are ad hoc signed.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
