# Installation

This page covers two install paths:

1. **[Pre-built tarball](#pre-built-tarball-linux-x86_64-recommended)** —
   download the official Linux x86_64 release, install the binary, done in
   ~30 seconds. **Recommended for most operators.**
2. **[Build from source](#build-from-source)** — clone the repo, run CMake,
   compile. Required on Windows and macOS, useful on Linux for development
   or if you're tracking `main`.

After installing, head to **[Connecting to Zeus](Connecting-to-Zeus)** to
make sure Zeus picks up the binary.

---

## Pre-built tarball (Linux x86_64, recommended)

> 📦 **Latest release:** https://github.com/Kb2uka/openhpsdr-zeus-plughost/releases/latest

Each release ships:

- `zeus-plughost-vX.Y.Z-linux-x86_64.tar.gz` — the binary + `LICENSE` +
  `ATTRIBUTIONS.md` + `INSTALL.txt`
- `zeus-plughost-vX.Y.Z-linux-x86_64.tar.gz.sha256` — checksum

### Step-by-step

```bash
# 1. Pick a working directory
cd /tmp

# 2. Download the latest tarball + checksum (replace VERSION as needed)
VERSION=v0.1.0
curl -LO "https://github.com/Kb2uka/openhpsdr-zeus-plughost/releases/download/${VERSION}/zeus-plughost-${VERSION}-linux-x86_64.tar.gz"
curl -LO "https://github.com/Kb2uka/openhpsdr-zeus-plughost/releases/download/${VERSION}/zeus-plughost-${VERSION}-linux-x86_64.tar.gz.sha256"

# 3. Verify the checksum
sha256sum -c "zeus-plughost-${VERSION}-linux-x86_64.tar.gz.sha256"
# → zeus-plughost-v0.1.0-linux-x86_64.tar.gz: OK

# 4. Unpack
tar xzf "zeus-plughost-${VERSION}-linux-x86_64.tar.gz"
cd "zeus-plughost-${VERSION}-linux-x86_64"

# 5. Install the binary system-wide
sudo install -m 755 zeus-plughost /usr/local/bin/

# 6. Verify it runs
zeus-plughost --help
```

### What you get

The binary lands at `/usr/local/bin/zeus-plughost`, which is on every
standard Linux user's `PATH`. Zeus's `SidecarLocator` falls back to
`PATH` as its last resort, so this install is "set and forget."

If you'd rather not install system-wide, you can copy `zeus-plughost`
anywhere you like and point Zeus at it explicitly with the
`ZEUS_PLUGHOST_BIN` environment variable — see
**[Connecting to Zeus → ZEUS_PLUGHOST_BIN](Connecting-to-Zeus#1-zeus_plughost_bin-environment-variable)**.

---

## Build from source

### Prerequisites

| Platform     | Required                                                                                  |
|--------------|-------------------------------------------------------------------------------------------|
| **Linux**    | `build-essential`, `cmake` ≥ 3.25, `libx11-dev`, `git`                                    |
| **Windows**  | Visual Studio 2022 (Desktop C++), CMake ≥ 3.25, Git                                       |
| **macOS**    | Xcode Command Line Tools, CMake ≥ 3.25, Git                                               |

C++17 is required across all platforms. The Steinberg vst3sdk arrives
as a git submodule, so the clone needs `--recurse-submodules` (or a
post-clone `git submodule update --init`).

#### Linux: install build deps

```bash
# Debian / Ubuntu
sudo apt-get install -y build-essential cmake libx11-dev git

# Fedora
sudo dnf install -y gcc-c++ make cmake libX11-devel git

# Arch
sudo pacman -S --needed base-devel cmake libx11 git
```

> **Note on minimum CMake:** the project requires **CMake ≥ 3.25**.
> Ubuntu 22.04 ships CMake 3.22 in `apt`. If your distro is older,
> grab a recent CMake from [https://cmake.org/download/](https://cmake.org/download/)
> or use the Kitware APT repository.

### Build steps

```bash
# 1. Clone with submodules
git clone --recurse-submodules https://github.com/Kb2uka/openhpsdr-zeus-plughost.git
cd openhpsdr-zeus-plughost

# (If you forgot --recurse-submodules:)
# git submodule update --init

# 2. Configure
cmake -S . -B build -DCMAKE_BUILD_TYPE=RelWithDebInfo

# 3. Compile (parallel)
cmake --build build -j"$(nproc)"
```

When the build finishes, the binary lands at:

```
openhpsdr-zeus-plughost/build/zeus-plughost          # Linux + macOS
openhpsdr-zeus-plughost/build/zeus-plughost.exe      # Windows
```

> **Tip:** if you clone this repo as a sibling of `openhpsdr-zeus`
> (i.e. both directories share a parent), Zeus will find the binary
> automatically via its sibling-checkout walk. No extra configuration
> needed. See **[Connecting to Zeus → Sibling-checkout convention](Connecting-to-Zeus#2-sibling-checkout-walk-the-developer-default)**.

### Build types

`CMAKE_BUILD_TYPE` defaults to `RelWithDebInfo` (optimized + symbols).
Other useful values:

- `Release` — fully optimized, no symbols. What CI builds for releases.
- `Debug` — no optimization, asserts enabled, easy to GDB.
- `RelWithDebInfo` *(default)* — optimized but debuggable.

### Verifying the build

```bash
./build/zeus-plughost --help
# zeus-plughost — VST3/CLAP/VST2 host sidecar for OpenHPSDR Zeus
# Usage: ...

./build/zeus-plughost --idle &
# Should emit "plughost idle pid=N tick=N" once a second on stderr.
kill %1
```

The `--idle` flag is a test-only mode used by Zeus's `Zeus.PluginHost.Tests`
project to validate SIGKILL recovery. It's also the simplest sanity check
that your build runs.

---

## Where the binary lands (summary)

| Install path           | Location of `zeus-plughost`                            | How Zeus finds it           |
|------------------------|--------------------------------------------------------|-----------------------------|
| Pre-built tarball      | `/usr/local/bin/zeus-plughost`                         | `PATH` lookup (last resort) |
| Source build, sibling  | `<parent>/openhpsdr-zeus-plughost/build/zeus-plughost` | Sibling-checkout walk       |
| Source build, custom   | wherever you put it                                    | `ZEUS_PLUGHOST_BIN` env var |

Continue to **[Connecting to Zeus](Connecting-to-Zeus)** to verify Zeus
picks up the binary you just installed.

---

## Updating

### Tarball install

Re-run steps 2–5 above with the new `VERSION`. The new binary overwrites
the old one in `/usr/local/bin/`.

### Source build

```bash
cd openhpsdr-zeus-plughost
git pull
git submodule update --init   # in case the SDK pin moved
cmake --build build -j"$(nproc)"
```

### Pin matched versions

> ⚠️ **Pre-1.0 caveat.** The control-pipe wire format may still drift
> between Zeus and the sidecar before 1.0. **If you upgrade either side,
> upgrade the other side too.** A mismatched pair will fail the IPC
> handshake and the **VST Host** submenu in Zeus will report `available = false`.

---

## Uninstalling

```bash
sudo rm -f /usr/local/bin/zeus-plughost
```

That's it. The sidecar binary is the only file installed; there's no
configuration directory, no system service, no log files of its own.
Zeus's chain configuration (which plugins are loaded in which slots,
parameter values, search paths) lives in Zeus's LiteDB and is unaffected
by an uninstall — reinstall the sidecar and your chain comes back.
