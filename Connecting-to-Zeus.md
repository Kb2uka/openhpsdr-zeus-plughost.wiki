# Connecting to Zeus

Once `zeus-plughost` is installed, Zeus needs to be able to find it. This
page explains:

- [How Zeus locates the sidecar](#sidecar-resolution-order) (resolution order)
- [Each lookup path in detail](#1-zeus_plughost_bin-environment-variable)
- [How to verify Zeus picked it up](#verifying-zeus-found-the-sidecar) (the `/api/capabilities` check)
- [The TX Audio Tools → VST Host submenu](#the-vst-host-submenu)

> 🔗 **See also:** the parent Zeus project's wiki page on the host —
> [openhpsdr-zeus wiki: VST Host](https://github.com/brianbruff/openhpsdr-zeus/wiki/VST-Host)
> — covers the operator-facing UI side. This page is the install-and-launch
> side.

---

## Sidecar resolution order

Zeus's `Zeus.PluginHost.Native.SidecarLocator` checks four locations in
order. **The first one that hits wins.**

```mermaid
flowchart TD
    Start[Zeus.Server starts] --> Q1{ZEUS_PLUGHOST_BIN<br/>env var set?}
    Q1 -- yes, file exists --> Done1[✅ Resolved]
    Q1 -- yes, but on PATH --> Done1
    Q1 -- no / unresolved --> Q2{Sibling checkout?<br/>walks up 8 levels<br/>looking for<br/>openhpsdr-zeus-plughost/build/zeus-plughost}
    Q2 -- found --> Done2[✅ Resolved]
    Q2 -- not found --> Q3{$HOME/Projects/<br/>openhpsdr-zeus-plughost/<br/>build/zeus-plughost?}
    Q3 -- exists --> Done3[✅ Resolved]
    Q3 -- not found --> Q4{zeus-plughost<br/>on PATH?}
    Q4 -- found --> Done4[✅ Resolved]
    Q4 -- not found --> Fail[❌ vstHost.available = false]

    style Done1 fill:#238636,stroke:#2ea043,color:#fff
    style Done2 fill:#238636,stroke:#2ea043,color:#fff
    style Done3 fill:#238636,stroke:#2ea043,color:#fff
    style Done4 fill:#238636,stroke:#2ea043,color:#fff
    style Fail fill:#da3633,stroke:#f85149,color:#fff
```

The lookup is non-spawning: `SidecarLocator` only resolves a path. The
sidecar is launched by `PluginHostManager` once an operator interacts
with the chain.

---

### 1. `ZEUS_PLUGHOST_BIN` environment variable

The override. Use this when you've installed the binary somewhere
non-standard, or when you have multiple builds and want to pin a
specific one.

The value can be:

- An **absolute path** to the binary
- A **PATH-resolvable bare name** (e.g. just `zeus-plughost`)

**Example — absolute path, systemd user service:**

```ini
# ~/.config/systemd/user/zeus.service
[Service]
Environment="ZEUS_PLUGHOST_BIN=/opt/zeus-plughost/build/zeus-plughost"
ExecStart=/usr/bin/dotnet /opt/zeus/Zeus.Server.dll
```

**Example — shell, ad-hoc:**

```bash
export ZEUS_PLUGHOST_BIN=/home/op/builds/plughost-experimental/zeus-plughost
dotnet run --project Zeus.Server
```

**Example — paired with a development checkout:**

```bash
export ZEUS_PLUGHOST_BIN="$HOME/work/openhpsdr-zeus-plughost/build/zeus-plughost"
```

### 2. Sibling-checkout walk (the developer default)

Zeus walks up from its own running-binary directory **up to 8 levels**,
looking for the path:

```
<some-ancestor-dir>/openhpsdr-zeus-plughost/build/zeus-plughost
```

The 8-level walk is generous on purpose — it covers nested paths like
`bin/Debug/net10.0/...` plus a worktree wrapper above the repo root.

**The clean layout that "Just Works":**

```
~/Projects/
├── openhpsdr-zeus/                 # Brian's Zeus, or your fork
│   └── Zeus.Server/bin/Debug/net10.0/Zeus.Server     ← Zeus walks up from here
└── openhpsdr-zeus-plughost/        # this repo, cloned alongside
    └── build/
        └── zeus-plughost           ← Zeus finds it here
```

If both repos live under a common parent and you've run the build, no
configuration is needed. This is what every developer running locally
will land on.

### 3. `$HOME/Projects/openhpsdr-zeus-plughost/build/zeus-plughost`

A second sibling-walk fallback specifically for the `~/Projects/` layout
many Linux operators use, regardless of where Zeus was started from.
It's checked after the relative sibling walk fails.

### 4. `zeus-plughost` on `PATH`

The final resort. Triggers when you've done a `sudo install` (e.g. the
tarball install puts it in `/usr/local/bin`, which is on every standard
user's `PATH`).

On Windows, the binary name becomes `zeus-plughost.exe`.

---

## Verifying Zeus found the sidecar

After starting Zeus, hit the capabilities endpoint. This is the same
endpoint Zeus's frontend reads to decide whether to surface the
**VST Host** submenu.

```bash
curl http://localhost:6060/api/capabilities | jq .
```

### Successful resolution looks like:

```json
{
  "host": "server",
  "platform": "linux",
  "architecture": "x64",
  "version": "0.6.0+local",
  "features": {
    "vstHost": {
      "available": true,
      "reason": null,
      "sidecarPath": "/usr/local/bin/zeus-plughost"
    }
  }
}
```

The `sidecarPath` field is the resolved path — handy for confirming
*which* binary Zeus is actually using when you have several around.

### Sidecar not found looks like:

```json
{
  "features": {
    "vstHost": {
      "available": false,
      "reason": "Sidecar binary 'zeus-plughost' was not found via ZEUS_PLUGHOST_BIN, sibling checkout, or PATH.",
      "sidecarPath": null
    }
  }
}
```

If you see this, head to **[Troubleshooting → vstHost.available is false](Troubleshooting#vsthostavailable-is-false)**.

### Non-Linux platform looks like:

```json
{
  "features": {
    "vstHost": {
      "available": false,
      "reason": "VST host is only supported on Linux in this release.",
      "sidecarPath": null
    }
  }
}
```

The platform check is server-side and gates the feature without consulting
the frontend's OS-support matrix.

---

## The VST Host submenu

When `vstHost.available` is `true`, Zeus surfaces a **VST Host** entry
inside the **TX Audio Tools** panel (sibling to the **CFC** submenu).
From there you get:

- 🎛️ **The chain** — drag plugins between slots, bypass individual slots,
  toggle the master enable
- 🔍 **Plugin browser** — pick from the plugins discovered on your system
- 📁 **Search paths editor** — add or remove folders to scan
- 🎚️ **Per-slot parameter view** — sliders for every plugin parameter
- 🪟 **Edit** button per slot — opens the plugin's native GUI as an X11
  window on the server's display

> 🌐 **Remote operation:** Zeus's web UI reaches the VST host fine over
> the network — but in this release **chain edits and plugin tweaking
> need to happen at the server**. The plugin GUI in particular is
> server-local by design (it's an X11 window on the server's display).
> A future cut will close the remote-adjustment gap. Track it in
> [brianbruff/openhpsdr-zeus#106](https://github.com/brianbruff/openhpsdr-zeus/issues/106).

---

## Insertion point in the TX path

The plugin chain runs on Zeus's TX audio path, **after** Zeus's own DSP
(EQ, compression, leveler, noise gate) and **before** the CFC (Continuous
Frequency Compressor):

```
Mic → Zeus DSP → ┌─────────────────┐ → CFC → ALC → bandpass → Modulator → Radio
                 │  Plugin chain   │
                 │  (this sidecar) │
                 └─────────────────┘
```

CFC always runs last in the chain. If you turn the chain master off or
bypass every slot, the path is a bit-identical pass-through with no
measurable overhead.

### TX monitor (audition off-air)

Zeus exposes a **TX monitor** that lets you audition the post-chain TX
audio off-air. With monitor on, the plugin chain runs even when MOX is
off, so you can tune a plugin's settings against your own voice without
keying the radio.

---

## Pinning matched versions

> ⚠️ **Pre-1.0 caveat.** The control-pipe wire format may still drift
> between Zeus and the sidecar before 1.0. **If you upgrade either side,
> upgrade the other side too.** A mismatched pair will fail the IPC
> handshake — Zeus will keep retrying, and the **VST Host** submenu will
> report `available = false` with an IPC-level reason.

The wire spec lives at `docs/proposals/vst-host-phase2-wire.md` in the
[parent Zeus repo](https://github.com/brianbruff/openhpsdr-zeus).

---

## Next: pick your plugins

Continue to **[Plugin Guide](Plugin-Guide)** for where Zeus scans for
plugins on your system, which plugins have been operator-tested, and a
known-issues list.
