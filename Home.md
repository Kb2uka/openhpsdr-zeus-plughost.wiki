# zeus-plughost

> **Out-of-process VST3 / VST 2.4 / CLAP plugin host sidecar for [OpenHPSDR Zeus](https://github.com/brianbruff/openhpsdr-zeus).**

[![License: GPL v2+](https://img.shields.io/badge/license-GPL--2.0--or--later-blue.svg)](https://github.com/Kb2uka/openhpsdr-zeus-plughost/blob/main/LICENSE)
[![Latest release](https://img.shields.io/github/v/release/Kb2uka/openhpsdr-zeus-plughost)](https://github.com/Kb2uka/openhpsdr-zeus-plughost/releases/latest)
[![Linux x86_64: operator-tested](https://img.shields.io/badge/linux--x86__64-operator--tested-brightgreen.svg)](#platform-support)
[![Win / Mac: audio only](https://img.shields.io/badge/win%20%2F%20mac-audio_only-orange.svg)](#platform-support)

zeus-plughost lets ham operators splice general-purpose audio plugins —
EQs, compressors, reverbs, multiband processors, exciters — into the
**TX mic chain** of their Zeus SDR client, before the modulator and the
radio. Plugins run in a separate process, so a buggy plugin crashes the
sidecar and gets restarted automatically — your QSO continues on a clean
chain.

---

## Quick navigation

> 🚀 **Just want to get running?** Jump to the step-by-step end-to-end
> setup on the [Connecting to Zeus](Connecting-to-Zeus#end-to-end-setup)
> page. Pick **Path A** (pre-built tarball, ~2 min) or **Path B**
> (build from source, ~5 min) and follow the numbered checklist.

| Page | What's in it |
|------|--------------|
| 🚀 **[Connecting to Zeus](Connecting-to-Zeus)** | **Step-by-step end-to-end setup**, sidecar resolution order, environment variables, `/api/capabilities` check |
| 🛠️ **[Installation](Installation)** | Pre-built tarball detail, build-from-source detail, dependencies, where the binary lands, updating, uninstalling |
| 🎛️ **[Plugin Guide](Plugin-Guide)** | Supported formats, where Zeus scans for plugins, tested plugins, known plugin issues |
| 🩺 **[Troubleshooting](Troubleshooting)** | "VST Host submenu missing", "editor won't open", "plugin loads but no audio", and more |

---

## How it fits together

```mermaid
flowchart LR
    Mic[🎙️ Mic] --> TxIngest[TxAudioIngest<br/>48 kHz mono]
    TxIngest -->|MOX or Monitor| Wdsp[WdspDspEngine<br/>ProcessTxBlock]
    Wdsp -->|Seam| Net[Zeus.PluginHost<br/>.NET supervisor]
    Net <-->|shm rings + AF_UNIX| Sidecar[(zeus-plughost<br/>this repo)]

    subgraph Sidecar process
        Sidecar --> Chain[PluginChain<br/>8 slots]
        Chain --> S0[VST3]
        Chain --> S1[VST 2.4]
        Chain --> S2[CLAP]
        Chain --> S3[...]
        S0 -.X11.-> Editor[Native plugin<br/>editor windows]
        S1 -.X11.-> Editor
        S2 -.X11.-> Editor
    end

    Wdsp -->|post-plugin mic| Modulator[fexchange2 → CFC → ALC → bandpass]
    Modulator -->|192k IQ| Radio[📡 G2 / HL2 / ANAN]

    style Mic fill:#1f6feb,stroke:#58a6ff,color:#fff
    style Radio fill:#d29922,stroke:#bb8009,color:#fff
    style Sidecar fill:#238636,stroke:#2ea043,color:#fff
    style Editor fill:#8957e5,stroke:#a371f7,color:#fff
```

The sidecar sits between Zeus's mic-chain DSP and the CFC compressor.
With the chain master enabled, your mic audio flows through up to
**8 plugin slots**, each individually bypassable, before Zeus's CFC and
modulator take it the rest of the way to the radio.

---

## Platform support

| Platform              | Audio path | Plugin editors | Status                                                                 |
|-----------------------|:----------:|:--------------:|------------------------------------------------------------------------|
| **Linux x86_64**      |     ✅     |       ✅       | Operator-tested. Pre-built tarball available in [Releases](https://github.com/Kb2uka/openhpsdr-zeus-plughost/releases). |
| Windows x86_64        |     ⚠️     |       ❌       | Sidecar compiles + processes audio. Editor attach (HWND) is the next platform wave. |
| macOS arm64 / x86_64  |     ⚠️     |       ❌       | Sidecar compiles + processes audio. Editor attach (NSView) is the next platform wave. |

If you're on Linux x86_64, the **[Installation](Installation)** page
walks you through both the pre-built tarball install (~30 seconds) and
the build-from-source path. If you're on Windows or macOS, you'll need
to build from source today — see Installation for details, but be aware
that plugin GUIs won't open until those platforms' editor paths land.

---

## Plugin formats

zeus-plughost loads three plugin formats, dispatched by file extension:

| Format    | File extension | Backend                                                | Editors (Linux) |
|-----------|----------------|--------------------------------------------------------|:---------------:|
| **VST3**  | `.vst3` (bundle) | [Steinberg vst3sdk](https://github.com/steinbergmedia/vst3sdk) v3.8.0 (MIT) | ✅              |
| **VST 2.4** | `.so`         | [Vestige](https://github.com/airwave) clean-room headers (no Steinberg VST2 SDK) | ✅              |
| **CLAP**  | `.clap`        | [free-audio/clap](https://github.com/free-audio/clap) v1.2.7 (MIT, vendored) | ✅              |

See **[Plugin Guide](Plugin-Guide)** for where Zeus scans for plugins on
your system and which plugins have been operator-tested.

---

## Why a separate process?

Audio plugins are third-party native code. A segfault inside Zeus.Server
would kill the radio mid-QSO. By running plugins in a separate sidecar
process:

- A buggy plugin only crashes the sidecar — Zeus.Server stays up.
- Zeus's `PluginHostManager` notices the death and restarts the sidecar.
- IPC is framed and length-prefixed, so partial-state corruption between
  Zeus and a misbehaving plugin can't happen.
- The audio thread never blocks on the plugin's GUI thread (parameter
  changes are forwarded with non-blocking, lossy "latest-wins" sends).

---

## Project links

- 📦 **Releases:** https://github.com/Kb2uka/openhpsdr-zeus-plughost/releases
- 📜 **Changelog:** [CHANGELOG.md](https://github.com/Kb2uka/openhpsdr-zeus-plughost/blob/main/CHANGELOG.md)
- 🐛 **Issues:** https://github.com/Kb2uka/openhpsdr-zeus-plughost/issues
- 💡 **Parent project:** [brianbruff/openhpsdr-zeus](https://github.com/brianbruff/openhpsdr-zeus)
- 📝 **Zeus VST Host wiki page:** [openhpsdr-zeus wiki: VST Host](https://github.com/brianbruff/openhpsdr-zeus/wiki/VST-Host)
- 📋 **Roadmap & discussion:** [brianbruff/openhpsdr-zeus#106](https://github.com/brianbruff/openhpsdr-zeus/issues/106)

---

## License

GPL v2 or later. Full text in
[`LICENSE`](https://github.com/Kb2uka/openhpsdr-zeus-plughost/blob/main/LICENSE);
third-party attributions in
[`ATTRIBUTIONS.md`](https://github.com/Kb2uka/openhpsdr-zeus-plughost/blob/main/ATTRIBUTIONS.md);
per-file SPDX-License-Identifier headers on every first-party source
file.

Copyright © 2026 Brian Keating (EI6LF), Douglas J. Cerrato (KB2UKA),
and contributors.
