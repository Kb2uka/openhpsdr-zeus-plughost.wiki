# Plugin Guide

This page covers:

- [Where Zeus scans for plugins](#where-zeus-scans-for-plugins)
- [Adding your own plugin folders](#adding-your-own-plugin-folders)
- [Tested plugins (operator-confirmed)](#tested-plugins)
- [Known plugin issues](#known-plugin-issues)
- [Stereo plugins on a mono mic chain](#stereo-plugins-on-a-mono-mic-chain)
- [Where to find good plugins](#where-to-find-good-plugins)

---

## Where Zeus scans for plugins

Zeus's `PluginScanner` (in `Zeus.PluginHost`, parent repo) walks
**OS-standard plugin directories automatically**, plus any user-added
search paths you configure in the UI. You don't need to copy plugins
into a special Zeus directory.

### Linux default scan paths

| Format    | Auto-scanned                                                      |
|-----------|-------------------------------------------------------------------|
| **VST3**  | `~/.vst3/`<br>`/usr/lib/vst3/`<br>`/usr/local/lib/vst3/`          |
| **VST 2.4** | `~/.vst/`<br>`/usr/lib/vst/`<br>`/usr/local/lib/vst/`           |
| **CLAP**  | `~/.clap/`<br>`/usr/lib/clap/`<br>`/usr/local/lib/clap/`          |

Most Linux audio-plugin packages install into `/usr/lib/<format>/` (the
`apt` packages, `pacman` packages, AUR `*-bin` wrappers all use this
convention), or `~/.<format>/` for per-user installs (which is where
JUCE / DPF / iPlug2 build scripts drop them by default).

### Windows / macOS

The scanner uses each OS's standard locations as well — `%PROGRAMFILES%\Common Files\VST3\`
on Windows, `~/Library/Audio/Plug-Ins/VST3/` on macOS, etc. **Plugins
will load and process audio on these platforms in this release; what's
not yet wired up is the editor GUI attach.**

---

## Adding your own plugin folders

If you keep plugins in a non-standard location (e.g. `~/Audio/Plugins/`,
or a shared network mount), add the folder via Zeus's UI:

1. Open **TX Audio Tools → VST Host** in Zeus.
2. Open the **Search paths** editor.
3. **Add folder** → browse to your folder → save.

The new folder is persisted in Zeus's LiteDB and re-scanned on every
Zeus restart. The OS-standard paths are always scanned, so adding a
custom folder *extends* the search rather than replacing it.

---

## Tested plugins

These were operator-tested end-to-end on Linux x86_64 — load → process
real TX audio → open native editor → adjust parameters → audio still
clean:

| Plugin                   | Format     | Notes                                     |
|--------------------------|:----------:|-------------------------------------------|
| **ZamGEQ31**             | VST2 / VST3 / CLAP | 31-band graphic EQ                |
| **ZamVerb**              | VST2 / VST3 / CLAP | Convolution reverb                 |
| **LSP Parametric EQ**    | VST2 / VST3 / CLAP | Multi-band parametric (mono + stereo variants) |
| **MB Expander** (LSP)    | VST2 / VST3 / CLAP | Multiband expander / gate          |

This is far from an exhaustive list — it's the four plugins that
`zeus-plughost` was actively tested against during development. Most
well-behaved Linux audio plugins should work; the [troubleshooting page](Troubleshooting)
covers the common failure modes.

---

## Known plugin issues

### LSP Parametric Equalizer x16 mono — hangs in unload

> ⚠️ **Do not load `LSP Parametric Equalizer x16 Mono` in this release.**

When the sidecar tries to unload this specific LSP variant, the plugin
hangs in its own teardown path (`effClose`). The sidecar's unload runs
on the control thread, so the hang freezes parameter changes and chain
edits across all slots until the sidecar is killed and restarted.

**Workaround:** use `LSP Parametric Equalizer x16 Stereo` or any of the
smaller `x4` / `x8` / `x12` variants instead — those unload cleanly.

**Root cause:** the LSP framework expects the host to call its `effClose`
from a worker thread it's allowed to block on. Our control thread can't
block. The framework-level fix is to dispatch sidecar unload onto a
detached thread; that work is queued for the next cut.

---

## Stereo plugins on a mono mic chain

Zeus's mic chain is **mono** (48 kHz, single-channel). Many popular
plugins are stereo-only — LSP's stereo builds, ZAM stereo plugins, MB
Expander L/R, etc. zeus-plughost handles the format mismatch
automatically:

```
Mono mic in →  duplicate to L+R  →  plugin processes stereo  →  average L+R back to mono  →  Mono out
```

The L+R scratch buffers are pre-allocated when the plugin loads, so the
audio thread stays allocation-free. **Mono plugins keep their zero-copy
fast path** — the upmix/downmix only kicks in when a plugin reports
2× input/output channels.

> 💡 **What this means for you:** if a plugin you want to use only ships
> as stereo on Linux, that's fine. It loads, runs, processes your mic
> audio, opens its editor, and your TX audio comes out the other side
> as mono. You won't notice the upmix.

---

## Where to find good plugins

A short, opinionated list of free / open-source Linux audio plugin
packages that are known to be well-behaved and ham-radio-relevant
(EQ, dynamics, exciters, reverb):

### From your distro's package manager

```bash
# Debian / Ubuntu
sudo apt install -y \
  zam-plugins \
  lsp-plugins \
  calf-plugins \
  x42-plugins \
  dragonfly-reverb

# Fedora
sudo dnf install -y zam-plugins lsp-plugins calf x42-plugins

# Arch
sudo pacman -S zam-plugins-lv2 lsp-plugins calf
```

These install into `/usr/lib/<format>/`, which Zeus auto-scans, so they
appear in the plugin browser without further configuration.

### Independent / GitHub builds

| Project                                                            | Formats          | What it's good for                                      |
|--------------------------------------------------------------------|------------------|---------------------------------------------------------|
| [Airwindows](https://github.com/airwindows/airwindows)             | VST3 / CLAP      | Console emulations, harmonic exciters, character        |
| [DragonflyReverb](https://github.com/michaelwillis/dragonfly-reverb) | VST2 / VST3 / CLAP | Algorithmic reverbs (room, hall, plate)              |
| [Surge XT Effects](https://surge-synthesizer.github.io/)           | VST3 / CLAP      | Distortions, EQs, dynamics, modulation                  |
| [LSP Plugins](https://lsp-plug.in/)                                | VST2 / VST3 / LV2 / CLAP | Industry-grade EQs, comps, gates, MB processors  |

### What's **not** going to work

- **JUCE-based plugins that ship Linux binaries with a private libstdc++**
  may segfault on load if their bundled C++ runtime conflicts with the
  system one. Prefer distro packages or build from source.
- **Plugins that require JACK or PipeWire as a client** — zeus-plughost
  is the audio host, not a JACK/PipeWire client. The plugin should
  process buffers handed to it, not open its own audio device.
- **AU (Audio Unit) plugins** are macOS-only and not supported by this
  sidecar in any release. Use VST3 or CLAP versions of the same plugin
  if available.

---

## Continue

- ❓ Something not working? See **[Troubleshooting](Troubleshooting)**.
- 🔌 Need to confirm Zeus is talking to the sidecar? See
  **[Connecting to Zeus → Verifying](Connecting-to-Zeus#verifying-zeus-found-the-sidecar)**.
- 📋 Roadmap, including remote-adjustment support and Win/Mac editor
  attach: [brianbruff/openhpsdr-zeus#106](https://github.com/brianbruff/openhpsdr-zeus/issues/106).
