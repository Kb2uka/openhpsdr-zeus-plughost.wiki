# Troubleshooting

A first-triage guide for the most common failure modes operators hit.
Each entry starts with the **symptom**, gives the most common **cause**,
and points to the **fix**.

> 🔍 **Always start at `/api/capabilities`.** Zeus's capabilities endpoint
> is the single source of truth for whether the sidecar is reachable.
> Most "VST host doesn't work" reports resolve themselves once you read
> `vstHost.reason` in the response. See
> **[Connecting to Zeus → Verifying](Connecting-to-Zeus#verifying-zeus-found-the-sidecar)**.

---

## VST Host submenu is missing in the Zeus UI

**Symptom:** **TX Audio Tools → VST Host** does not appear in the panel.

**Why:** Zeus only surfaces the submenu when the backend reports
`vstHost.available = true` from `/api/capabilities`. If it's `false`,
the submenu is hidden.

**Fix:** read the `reason` field — it tells you exactly which gate
failed. The two most common reasons are below.

---

## `vstHost.available` is `false`

### Reason: *"VST host is only supported on Linux in this release."*

You're on Windows or macOS. The sidecar binary compiles and processes
audio on those platforms today, **but the editor GUI attach paths
(HWND on Windows, NSView on macOS) aren't wired up yet**, and the gate
disables the feature server-side until they are.

**Track progress:** [brianbruff/openhpsdr-zeus#106](https://github.com/brianbruff/openhpsdr-zeus/issues/106).

### Reason: *"Sidecar binary 'zeus-plughost' was not found via ZEUS_PLUGHOST_BIN, sibling checkout, or PATH."*

You're on Linux but Zeus can't find the binary. Walk through the four
lookup paths in **[Connecting to Zeus → Sidecar resolution order](Connecting-to-Zeus#sidecar-resolution-order)**:

1. **Did you set `ZEUS_PLUGHOST_BIN`?** If yes, does the path exist?
   ```bash
   echo "$ZEUS_PLUGHOST_BIN"
   ls -l "$ZEUS_PLUGHOST_BIN"
   ```
   If the env var resolves to a missing file, Zeus logs a warning and
   falls through to the next lookup. Set it to a valid path or unset
   it.

2. **Are you using a sibling checkout?** Zeus walks up to 8 levels from
   its own running directory looking for `openhpsdr-zeus-plughost/build/zeus-plughost`.
   ```bash
   # From inside the Zeus repo, check that the sibling exists
   ls -l ../openhpsdr-zeus-plughost/build/zeus-plughost
   ```
   If the binary isn't there, you haven't built the sidecar yet — see
   **[Installation → Build from source](Installation#build-from-source)**.

3. **Is the binary on `PATH`?** If you tarball-installed:
   ```bash
   which zeus-plughost
   # → /usr/local/bin/zeus-plughost
   ```
   If `which` returns nothing, the install didn't land. Re-run the
   tarball install steps.

### Reason: any other text

Zeus exposes the resolved `sidecarPath` and the failure `reason` on the
capabilities response. Paste both into a GitHub issue:
[Kb2uka/openhpsdr-zeus-plughost/issues](https://github.com/Kb2uka/openhpsdr-zeus-plughost/issues).

---

## Sidecar starts but audio is silent

**Symptom:** plugin loads, slot lights up green, no audio reaches the
radio (or TX monitor is silent).

**Most common cause #1 — chain master is off.**

The chain has a master enable on top of per-slot bypass. With the master
off, the path is a bit-identical pass-through and the plugin chain
doesn't run. Toggle the master enable in the **VST Host** submenu.

**Most common cause #2 — TX monitor is off and you're not keyed.**

The plugin chain only runs when MOX is on (you're transmitting) **or**
TX monitor is on. With both off, there's no audio flowing through the
chain to listen to. Turn TX monitor on if you're auditioning.

**Less common — plugin is stereo and reports 0 channels at activate**

A handful of stereo plugins fail to advertise their output bus correctly.
Check the sidecar's stderr for a message like
`"plugin reported 0 output channels — falling back to pass-through"`.

---

## Plugin's editor window won't open

**Symptom:** clicking **Edit** on a slot does nothing, or returns an
error.

### On Windows / macOS

Editors only work on Linux x86_64 in this release. `SlotShowEditor`
returns `platform-not-supported`. You can still drive plugin parameters
via the slot's parameter sliders in Zeus's UI.

### On Linux, but no editor appears

- **No `DISPLAY` set?** The sidecar needs an X11 `DISPLAY` to attach the
  editor to. If you're running Zeus headless via SSH, set up X11
  forwarding (`ssh -X`) or a VNC session. The plugin's editor opens on
  the **server's** display, not the remote browser.
  ```bash
  echo "$DISPLAY"
  # → :0   (or :10.0 etc. for forwarded sessions)
  ```
- **Plugin doesn't advertise an editor.** Some headless / utility
  plugins ship without a GUI. The slider parameter view in Zeus is
  still functional.
- **Native editor window opens then immediately closes.** This used to
  happen with CLAP plugins (DPF / pugl) due to an Xlib teardown ordering
  bug. **The fix shipped in v0.1.0** — if you're on a pre-v0.1.0 build,
  upgrade the sidecar.

---

## Plugin loaded, but parameter sliders don't respond

**Symptom:** moving a slider in the plugin's native editor window
doesn't change Zeus's UI sliders, or vice versa.

The lossy `ParamChanged` path is intentional — slider drags fire many
events per second, and a slow consumer would back-pressure the plugin's
GUI thread. zeus-plughost uses non-blocking sends with **latest-wins**
semantics, so brief drags update Zeus eventually rather than every tick.

If the sliders are completely unsynchronized after the drag has
**ended**, that's a bug — file an issue with the plugin name, format,
and Zeus version. Possible causes are gaps in the parameter bridge for
specific plugin frameworks (LSP, JUCE, DPF, iPlug2 each have edge
cases).

---

## Sidecar crashes repeatedly

**Symptom:** Zeus restarts the sidecar over and over, and the chain
flickers.

zeus-plughost is supervised by Zeus's `PluginHostManager`, which catches
the SIGCHLD and respawns. If the same plugin is crashing the sidecar on
load, the cycle is:

```
sidecar starts → load plugin X → segfault → respawn → load plugin X → segfault → ...
```

**Fix:**

1. **Bypass the offending slot** in the **VST Host** submenu so the
   plugin doesn't load on the next sidecar respawn. The sidecar then
   stays up.
2. **Find the plugin in the sidecar's stderr** — Zeus pipes it to the
   server log. Search for the last `loading plugin: <path>` line before
   the death. That plugin is the culprit.
3. **File the crash** with the plugin name, format (.vst3 / .so / .clap),
   and the stderr tail to the
   [issue tracker](https://github.com/Kb2uka/openhpsdr-zeus-plughost/issues).

---

## "I rebuilt Zeus and the chain disappeared"

**Symptom:** chain layout, plugin selection, parameter values are gone
after a Zeus update.

The chain configuration lives in **Zeus's** LiteDB store, not in the
sidecar. If your Zeus DB was reset (e.g. you deleted
`Zeus.Server/App_Data/zeus-prefs.db`, or moved to a fresh checkout),
you'll need to rebuild the chain. The sidecar binary itself is
configuration-free — there's nothing to migrate on the sidecar side.

---

## Build fails: `CMake Error: CMake 3.25 or higher is required`

You're on a distro shipping CMake older than 3.25 (e.g. Ubuntu 22.04
ships 3.22). Install a newer CMake:

```bash
# Easiest — pip
pip install --user cmake
# Or via the Kitware APT repo:
# https://apt.kitware.com/

# Or — download a fresh binary from cmake.org/download
```

Confirm:

```bash
cmake --version
# cmake version 3.28.x or newer
```

---

## Build fails: `X11/Xlib.h: No such file or directory`

You're missing X11 development headers. On Linux this is the only
non-trivial system dependency:

```bash
# Debian / Ubuntu
sudo apt-get install -y libx11-dev

# Fedora
sudo dnf install -y libX11-devel

# Arch
sudo pacman -S libx11
```

Re-run `cmake --build build`.

---

## Pinning matched versions

> ⚠️ **Pre-1.0 caveat (worth repeating).** The control-pipe wire format
> may still drift between Zeus and the sidecar before 1.0. **If you
> upgrade either side, upgrade the other side too.** A mismatched pair
> will fail the IPC handshake and the **VST Host** submenu will disappear
> from the UI.

If you suspect a wire-format mismatch, check the sidecar's stderr — a
handshake failure logs a `Hello/HelloAck mismatch — expected vN, got vM`
line. File the version mismatch in the
[issue tracker](https://github.com/Kb2uka/openhpsdr-zeus-plughost/issues).

---

## Still stuck?

- 🐛 **Open an issue** with the output of `curl -s http://localhost:6060/api/capabilities | jq .features.vstHost`,
  the sidecar's stderr (last ~100 lines), and the plugin name + format
  if a specific plugin is involved:
  [Kb2uka/openhpsdr-zeus-plughost/issues](https://github.com/Kb2uka/openhpsdr-zeus-plughost/issues).
- 💬 **Talk to a human** — the parent project has an active
  [Discord / discussion thread](https://github.com/brianbruff/openhpsdr-zeus/issues/106).
- 📚 **Re-read** [Connecting to Zeus](Connecting-to-Zeus) — most reports
  turn out to be a missing env var or a sibling checkout that isn't
  where Zeus thinks it is.
