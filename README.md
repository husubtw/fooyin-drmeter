# fooyin-drmeter

[![CI](https://github.com/husubtw/fooyin-drmeter/actions/workflows/ci.yml/badge.svg)](https://github.com/husubtw/fooyin-drmeter/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/husubtw/fooyin-drmeter)](https://github.com/husubtw/fooyin-drmeter/releases/latest)
[![Fooyin 0.16.x](https://img.shields.io/badge/Fooyin-0.16.x-blue.svg)](https://github.com/fooyin/fooyin)
[![License: GPL-3.0-or-later](https://img.shields.io/badge/License-GPL--3.0--or--later-blue.svg)](LICENSE)

Offline Dynamic Range (`TT DR14`) scanner plugin for [fooyin](https://github.com/fooyin/fooyin) `0.16.x`, matching foobar2000 `foo_dr_meter v1.0.8` measurements, dialog columns, and 80-column `foo_dr.txt` logs for `dr.loudness-war.info`. Fooyin core handles ReplayGain loudness scanning (`rgscanner`) and real-time level meters (`vumeter`); `fooyin-drmeter` adds offline TT DR14 analysis, log export, and DR tag writing.

![DR Meter Results dialog displaying per-track and per-channel TT DR14, RMS, and Peak values](docs/example_dr_table.png)

*DR Meter Results dialog scanning Kimiko Ishizaka's Open Goldberg Variations (CC0, 24-bit/96 kHz FLAC), captured on fooyin `0.15.1`. Full log: [docs/foo_dr_example.txt](docs/foo_dr_example.txt).*

## Features

- Per-track and Official Album TT DR14 calculation grouped by album tags, falling back to directory path for untagged tracks.
- Per-channel DR, AES17 RMS, and unclipped sample peak (including `> 0 dBFS` float peaks) for mono, stereo, and multichannel tracks, averaging all channels (including `LFE` and `LFE2`) to match `foo_dr_meter v1.0.8`.
- Interactive `DR Meter Results` dialog with 3-state numeric column sorting (`Ascending → Descending → Unsorted`, pinning `Error` rows and empty channel cells at the bottom) and `Ctrl+C` or right-click **Copy** for selected rows.
- Native fooyin settings under **Settings → Advanced → Tools → DR Meter** for album grouping pattern, default log file name with path-safety validation, single-track `ALBUM DYNAMIC RANGE` tag writing, and verbose table columns.
- Sample-exact CUE subsong analysis (external `.cue` and embedded cuesheets) and DSF/DSD decoding through fooyin's `AudioLoader`.
- Single- and multi-album `foo_dr.txt` export with directory grouping and overwrite confirmation, plus clipboard export for logs and TSV tables.
- Extra-tag writing for `DYNAMIC RANGE` and `ALBUM DYNAMIC RANGE`.

See [docs/DR_SPEC.md](docs/DR_SPEC.md) for algorithm math and formatting rules.

## Compatibility & Requirements

- **Tested platforms:** Linux with fooyin `0.16.x` (Arch Linux, Fedora 45, Ubuntu 24.04 SDK) and Windows x64 (`fooyin 0.16.0` SDK with Qt `6.12` / MSVC, verified against `fooyin 0.16.2` runtime).
- **Plugin ABI:** Native C++ binaries bind to the fooyin plugin IID (`org.fooyin.fooyin.plugin/2`) and Qt 6 ABI. Rebuild or reinstall after fooyin upgrades.
- **Prebuilt releases:** GitHub Release `.fyplugin` bundles ship for Ubuntu 24.04 x64 (`ubuntu24.04-fooyin0.16.0-qt6.4-x64`) and Windows x64 (`windows-x64-fooyin0.16.0-qt6.12`). Both target fooyin `0.16.x` (`org.fooyin.fooyin.plugin/2`). Build from source on Arch Linux, Fedora, or Flatpak. Windows ARM64 has no prebuilt bundle because upstream fooyin does not publish a Windows ARM64 SDK.
- **Build dependencies:** C++23 compiler with `<format>` (GCC 13+, Clang, or MSVC; Debian 12 GCC 12 lacks `<format>`), CMake `>= 3.21`, Ninja, Qt 6 (`>= 6.4` on Linux, `6.12` matching the Windows SDK), and fooyin `0.16.x` headers or SDK. Enabling tests (`-DBUILD_TESTING=ON`) uses GoogleTest via `find_package` or falls back to `FetchContent` (`v1.16.0`).
- **Untested platforms:** FreeBSD and Windows ARM64 remain untested (PRs welcome).

## Install

| Method / Platform | Instructions |
| --- | --- |
| Prebuilt `.fyplugin` (Ubuntu 24.04 x64) | [Prebuilt `.fyplugin` (Ubuntu 24.04 x64)](#prebuilt-fyplugin-ubuntu-2404-x64) |
| Prebuilt `.fyplugin` (Windows x64) | [Prebuilt `.fyplugin` (Windows x64)](#prebuilt-fyplugin-windows-x64) |
| Arch Linux | [Arch Linux](#arch-linux) |
| Fedora 45+ | [Fedora 45+](#fedora-45) |
| Ubuntu 24.04 (fooyin SDK) | [Ubuntu 24.04 (fooyin SDK)](#ubuntu-2404-fooyin-sdk) |
| Windows x64 (fooyin SDK) | [Windows x64 (fooyin SDK)](#windows-x64-fooyin-sdk) |
| `.fyplugin` Bundle | [Build a `.fyplugin` Bundle](#build-a-fyplugin-bundle) |
| Uninstall | [Uninstall](#uninstall) |

### Prebuilt `.fyplugin` (Ubuntu 24.04 x64)

> [!IMPORTANT]
> Linux release `.fyplugin` bundles target Ubuntu 24.04 / Qt 6.4 (`x86_64`). Bundles built against the `fooyin0.16.0` SDK (`org.fooyin.fooyin.plugin/2`) work on fooyin `0.16.x`. They do not load on Arch Linux, Fedora, or Flatpak; build from source on those systems.

1. Download `fooyin-drmeter-<tag>-ubuntu24.04-fooyin0.16.0-qt6.4-x64.fyplugin` and `SHA256SUMS.txt` from [GitHub Releases](https://github.com/husubtw/fooyin-drmeter/releases/latest).
2. Verify the checksum: `sha256sum -c --ignore-missing SHA256SUMS.txt`
3. Install in fooyin via **Settings → Plugins → Install...** (or drag and drop onto the Plugins page) and restart fooyin.

### Prebuilt `.fyplugin` (Windows x64)

> [!IMPORTANT]
> Windows release `.fyplugin` bundles target Windows x64 / Qt `6.12` (MSVC), built against the `fooyin0.16.0` SDK (`org.fooyin.fooyin.plugin/2`) for fooyin `0.16.x` (verified against `fooyin 0.16.2`). Windows ARM64 has no prebuilt bundle because upstream fooyin does not publish a Windows ARM64 SDK.

1. Download `fooyin-drmeter-<tag>-windows-x64-fooyin0.16.0-qt6.12.fyplugin` and `SHA256SUMS.txt` from [GitHub Releases](https://github.com/husubtw/fooyin-drmeter/releases/latest).
2. Verify the SHA-256 checksum in PowerShell against the matching line in `SHA256SUMS.txt`:

   ```powershell
   Get-FileHash -Algorithm SHA256 .\fooyin-drmeter-<tag>-windows-x64-fooyin0.16.0-qt6.12.fyplugin
   Get-Content .\SHA256SUMS.txt
   ```

3. Install in fooyin via **Settings → Plugins → Install...** (or drag and drop onto the Plugins page) and restart fooyin.

### Arch Linux

```bash
sudo pacman -S --needed fooyin cmake ninja base-devel
git clone https://github.com/husubtw/fooyin-drmeter.git
cd fooyin-drmeter
cmake --preset release
cmake --build --preset release
cmake --install build-release --prefix ~/.local
```

This installs `fyplugin_drmeter.so` to `~/.local/lib/fooyin/plugins/fyplugin_drmeter.so`.

### Fedora 45+

```bash
sudo dnf install gcc-c++ cmake ninja-build qt6-qtbase-devel fooyin-devel
git clone https://github.com/husubtw/fooyin-drmeter.git
cd fooyin-drmeter
cmake --preset release -DDRMETER_PLUGIN_INSTALL_DIR=lib/fooyin/plugins
cmake --build --preset release
cmake --install build-release --prefix ~/.local
```

Fedora `fooyin-devel` sets `FOOYIN_PLUGIN_INSTALL_DIR` to `lib64/fooyin/plugins` for system installs (`--prefix /usr`). User installs under `~/.local` need `-DDRMETER_PLUGIN_INSTALL_DIR=lib/fooyin/plugins` because fooyin scans `~/.local/lib/fooyin/plugins`.

### Ubuntu 24.04 (fooyin SDK)

```bash
sudo apt-get update
sudo apt-get install -y --no-install-recommends \
  build-essential cmake ninja-build pkg-config ca-certificates curl xz-utils \
  qt6-base-dev libqt6svg6 libqt6sql6-sqlite \
  libavcodec60 libavfilter9 libavformat60 libavutil58 libswresample4 \
  libicu74 libtag1v5 libarchive13t64 zlib1g libqcoro6core0t64 libqcoro6network0t64

git clone https://github.com/husubtw/fooyin-drmeter.git
cd fooyin-drmeter

curl --fail --location --output fooyin-sdk.tar.xz \
  https://github.com/fooyin/fooyin/releases/download/v0.16.0/fooyin-sdk-0.16.0-linux-x64-qt6.4.tar.xz
echo "4387040034e5dfb99c2bb3b91673b63974a27cf9f9011992da39b6d619fa32e0  fooyin-sdk.tar.xz" | sha256sum -c -
mkdir -p fooyin-sdk
tar -xJf fooyin-sdk.tar.xz -C fooyin-sdk --strip-components=1

cmake --preset release -DCMAKE_PREFIX_PATH="$PWD/fooyin-sdk"
cmake --build --preset release
cmake --install build-release --prefix ~/.local
```

Builds against the `0.16.0` SDK (`org.fooyin.fooyin.plugin/2`) target fooyin `0.16.x`. These package names and SDK tarball match Ubuntu 24.04 (`noble`) SONAMEs. Debian 13 and other derivatives need matching distro packages or a local fooyin build.

### Windows x64 (fooyin SDK)

Open an MSVC x64 Developer PowerShell (or run `vcvars64.bat` before launching PowerShell) with CMake `>= 3.21`, Ninja, and Qt `6.12` (`msvc2022_64`, with `QT_ROOT_DIR` pointing to the Qt installation):

```powershell
git clone https://github.com/husubtw/fooyin-drmeter.git
cd fooyin-drmeter

curl.exe --fail --location --output fooyin-sdk.zip `
  https://github.com/fooyin/fooyin/releases/download/v0.16.0/fooyin-sdk-0.16.0-windows-x64-msvc-qt6.12.zip
(Get-FileHash -Algorithm SHA256 fooyin-sdk.zip).Hash.ToLowerInvariant() -eq `
  '7cab6c55c7a725c7f0f9f0b5d2096362f20e6eb138ad015746d1285cc40eec01'
Expand-Archive -Path fooyin-sdk.zip -DestinationPath . -Force
$sdkDir = "$PWD/fooyin-sdk-0.16.0-windows-x64-msvc-qt6.12"

# Development build + tests (RelWithDebInfo, /MD)
cmake --preset dev `
  "-DCMAKE_PREFIX_PATH=$sdkDir" `
  "-DQt6_DIR=$env:QT_ROOT_DIR/lib/cmake/Qt6"
cmake --build --preset dev

# Release .fyplugin bundle
cmake -S . -B build-bundle -G Ninja `
  -DCMAKE_BUILD_TYPE=Release `
  -DBUILD_TESTING=OFF `
  -DDRMETER_PACKAGE_BUNDLE=ON `
  "-DCMAKE_PREFIX_PATH=$sdkDir" `
  "-DQt6_DIR=$env:QT_ROOT_DIR/lib/cmake/Qt6"
cmake --build build-bundle --target package_plugin
```

Use `Release` or `RelWithDebInfo` (`/MD` CRT) to match the Release fooyin SDK; MSVC `Debug` (`/MDd`) builds fail against Release fooyin and Qt DLLs. CMake writes `build-bundle\fooyin-drmeter-windows-x64.fyplugin`. To run `ctest --preset dev --output-on-failure`, prepend the fooyin runtime directory (`fooyin_core.dll`) and `$env:QT_ROOT_DIR\bin` to `$env:PATH`.

### Build a `.fyplugin` Bundle

```bash
cmake -S . -B build-bundle -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DBUILD_TESTING=OFF \
  -DDRMETER_PACKAGE_BUNDLE=ON
cmake --build build-bundle --target package_plugin
```

Pass `-DCMAKE_PREFIX_PATH="$PWD/fooyin-sdk"` when building against the SDK tarball.

CMake writes `build-bundle/fooyin-drmeter-linux-x64.fyplugin` on Linux (or `build-bundle/fooyin-drmeter-windows-x64.fyplugin` on Windows). Install it through **Settings → Plugins → Install...** on native packages or AppImage matching the host fooyin and Qt 6 ABI. Host-built bundles do not load in Flatpak, which requires building inside the matching `org.kde.Sdk` runtime.

### Uninstall

- **`.fyplugin` bundle:** Open **Settings → Plugins**, select **DR Meter**, click **Remove**, and restart fooyin.
- **Source install (`~/.local`):** Delete the shared library and restart fooyin:

  ```bash
  rm -f ~/.local/lib/fooyin/plugins/fyplugin_drmeter.so
  ```

## Usage & Settings

1. Select one or more tracks or albums in fooyin.
2. Right-click and choose **Dynamic Range Meter** (bindable in fooyin Shortcuts as `DrMeter.MeasureDynamicRange`).
3. Review track and per-channel DR, RMS, and Peak values:
   - Click any column header to cycle sorting (`Ascending → Descending → Unsorted`); `Error` rows and missing channel cells stay pinned at the bottom.
   - Select rows and press `Ctrl+C` (or right-click **Copy**) to copy selected rows as TSV without a header.
   - Click **Update File Tags**, **Write Log**, **Copy Log**, or **Copy Results** (copies valid rows with a header in the active sort order and column layout).

Configure plugin options under **Settings → Advanced → Tools → DR Meter**:

| Setting | Key | Options / Validation | Default |
| --- | --- | --- | --- |
| Album grouping pattern | `DrMeter/AlbumGroupingPattern` | Fooyin title formatting string (empty reverts to default) | `%album artist% \| %date% \| %album% \| %discnumber%` |
| Log file name | `DrMeter/LogFileName` | Plain filename (no `/`, `\`, `:`, `<`, `>`, `"`, `\|`, `?`, `*`, control chars, trailing `.` or space, `.`, `..`, or Windows reserved device names) | `foo_dr.txt` |
| Write ALBUM DYNAMIC RANGE for single-track albums | `DrMeter/WriteAlbumDrForSingleTrack` | Checkbox (`true` / `false`) | `true` |
| Verbose results dialog | `DrMeter/VerboseDialog` | Checkbox (`true` / `false`) | `true` |

<details>
<summary>Example foo_dr.txt output (captured on fooyin 0.15.1 / v0.2.0)</summary>

```text
fooyin 0.15.1 / DR Meter v0.2.0
log date: 2026-11-27 22:58:46

--------------------------------------------------------------------------------
Analyzed: Kimiko Ishizaka / J.S. Bach: "Open" Goldberg Variations, BWV 988 (Piano)
--------------------------------------------------------------------------------

DR         Peak           RMS       Duration Track
--------------------------------------------------------------------------------
DR13      -8.55 dBFS   -26.57 dBFS      5:00 01-Aria
DR12      -0.43 dBFS   -16.81 dBFS      1:55 02-Variatio 1 a 1 Clav.
DR11      -7.25 dBFS   -22.58 dBFS      2:04 03-Variatio 2 a 1 Clav.
DR11      -3.01 dBFS   -19.43 dBFS      1:57 04-Variatio 3 a 1 Clav. Canone all Unisuono
DR12      -1.68 dBFS   -17.87 dBFS      1:09 05-Variatio 4 a 1 Clav.
DR12      -2.25 dBFS   -17.67 dBFS      1:34 06-Variatio 5 a 1 ovvero 2 Clav.
DR12      -5.62 dBFS   -23.12 dBFS      1:38 07-Variatio 6 a 1 Clav. Canone alla Seconda
DR13      -5.13 dBFS   -24.07 dBFS      2:12 08-Variatio 7 a 1 ovvero 2 Clav.
DR11      -2.14 dBFS   -16.76 dBFS      1:57 09-Variatio 8 a 2 Clav.
DR11      -8.02 dBFS   -23.41 dBFS      2:06 10-Variatio 9 a 1 Clav. Canone alla Terza
DR12      -2.75 dBFS   -19.44 dBFS      1:46 11-Variatio 10 a 1 Clav. Fughetta
DR12      -3.92 dBFS   -18.99 dBFS      2:09 12-Variatio 11 a 2 Clav.
DR11      -3.43 dBFS   -18.12 dBFS      2:16 13-Variatio 12 Canone alla Quarta
DR11      -8.58 dBFS   -24.20 dBFS      4:14 14-Variatio 13 a 2 Clav.
--------------------------------------------------------------------------------

Number of tracks:  14
Official DR value: DR12

Samplerate:        96000 Hz
Channels:          2
Bits per sample:   24
Bitrate:           2179 kbps
Codec:             FLAC
================================================================================
```

Raw file: [docs/foo_dr_example.txt](docs/foo_dr_example.txt)

</details>

## Known Limitations & Host Notes

- **Tag writing:** **Update File Tags** writes `DYNAMIC RANGE` and `ALBUM DYNAMIC RANGE` as plain integers (for example, `13`) and preserves other tags.
- **CUE and read-only safety:** Tag writes skip CUE subsongs (external and embedded), archive entries, remote streams, virtual tracks, and read-only formats. Fooyin `0.16.x` supports CUE metadata editing, but its CUE `REM` field validator allows `[A-Za-z0-9_]` characters and rejects space-separated `DYNAMIC RANGE` and `ALBUM DYNAMIC RANGE` tags.
- **Lossy formats:** MP3, Opus, Ogg, and AAC entries omit the `Bits per sample:` line in `foo_dr.txt`.
- **DSF / DSD:** Fooyin decodes DSD tracks to PCM before analysis. DR values stay within `±1 DR` of `foo_dr_meter`, while absolute dBFS peak and RMS values vary with DSD-to-PCM filter gain.

## Development & Testing

```bash
# Development build + unit and integration tests
cmake --preset dev && cmake --build --preset dev && ctest --preset dev --output-on-failure

# AddressSanitizer + UndefinedBehaviorSanitizer build & test
cmake --preset asan && cmake --build --preset asan && ctest --preset asan --output-on-failure

# Standalone core library build & tests (no fooyin required)
cmake -B build-core -G Ninja -DDRMETER_BUILD_PLUGIN=OFF -DBUILD_TESTING=ON
cmake --build build-core && ctest --test-dir build-core --output-on-failure

# Run against a local build without installing
FOOYIN_PLUGIN_PATH="$PWD/build-release" fooyin
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for formatting and lint checks and [docs/DR_SPEC.md](docs/DR_SPEC.md) for the technical specification.

## Related fooyin Plugins

| Plugin | Scope |
| --- | --- |
| [fooyin-sacdiso](https://github.com/husubtw/fooyin-sacdiso) | Scarletbook SACD `.iso` (DSD64/DST) input plugin with `foo_input_sacd` XML metabase |
| [fooyin-dvda](https://github.com/husubtw/fooyin-dvda) | DVD-Audio (`.iso`, `AUDIO_TS.IFO`, `.aob`, `.mlp`, `.thd`) input plugin with CPPM/CPRM and `dvda_metabase` |
| [fooyin-drmeter](https://github.com/husubtw/fooyin-drmeter) | Offline Dynamic Range (TT DR14) scanner with `foo_dr.txt` logs and DR tag writing |

## License & Acknowledgments

- **License:** `GPL-3.0-or-later`. See [LICENSE](LICENSE).
- **Fooyin:** Built against [fooyin](https://github.com/fooyin/fooyin) (`GPL-3.0-or-later`, Copyright © Luke Taylor). `src/plugin/drscanner.cpp` adapts CUE/segment frame slicing helpers, channel position label mapping, and the scanner worker pattern from fooyin; `.clang-format` comes from fooyin.
- **Compatibility:** `fooyin-drmeter` is an independent open-source implementation targeting TT DR14 measurement conventions and foobar2000 `foo_dr_meter v1.0.8` / `dr.loudness-war.info` log compatibility. Neither Pleasurize Music Foundation nor the authors of `foo_dr_meter` endorse or affiliate with this project.
