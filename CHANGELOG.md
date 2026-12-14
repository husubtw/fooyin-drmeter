# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.4.0] - 2026-12-14

### Added
- Native Windows x64 support: MSVC C++23 compiler flags (`/utf-8 /Zc:__cplusplus /W4`), `WIN32` `NOMINMAX` / `WIN32_LEAN_AND_MEAN` definitions, and prebuilt Windows x64 `.fyplugin` release bundles built against the fooyin `0.16.0` SDK / Qt `6.12` (MSVC) and verified against the fooyin `0.16.2` runtime.
- `CMakeLists.txt`: GoogleTest `FetchContent` fallback (`v1.16.0`, `INSTALL_GTEST OFF`, `BUILD_GMOCK OFF`, `gtest_force_shared_crt ON` on MSVC) when `find_package(GTest QUIET)` finds no system package, plus `DISCOVERY_MODE PRE_TEST` on `gtest_discover_tests`.
- `DrSettings` / `DrLogExporter`: Windows-safe `DrMeter/LogFileName` validation rejecting `<`, `>`, `"`, `|`, `?`, `*`, trailing dots or spaces, and Windows reserved device names (`CON`, `PRN`, `AUX`, `NUL`, `COM1`..`COM9`, `LPT1`..`LPT9`, case-insensitive, with or without extensions), and LF (`\n`) log output across platforms.
- `DrAlbumGrouper` / `DrLogExporter`: Windows case-insensitive directory deduplication (`Q_OS_WIN`) preserving original cleaned paths for display and log output.
- CI / Release workflows: `windows-sdk` job in `.github/workflows/ci.yml` (MSVC build, `ctest` against fooyin `0.16.2` portable runtime, standalone core tests, `.fyplugin` layout check, `dumpbin /dependents` import allowlist, and `NativeLibrary::Load` Qt plugin export verification) and refactored `.github/workflows/release.yml` publishing combined Linux and Windows x64 `.fyplugin` bundles with a unified `SHA256SUMS.txt`.

### Changed
- `DrAnalyzer` (`foo_dr_meter v1.0.8` parity): normalize trailing partial blocks by actual frame count instead of zero-padding, compute whole-track channel RMS as the equal-weighted quadratic mean of block RMS values, average all channels (including `LFE` and `LFE2`) in multichannel Track DR calculations, and use `FC` as the default mono channel label.
- `DrLogFormatter` (`foo_dr_meter v1.0.8` parity): format durations `>= 60 min` as `h:mm:ss`, `Dd h:mm:ss`, and `Wwk Dd h:mm:ss`, append a single trailing `Hz` on mixed `Samplerate:` footers, and sort mixed numeric footer lists (`Samplerate`, `Channels`, `Bits per sample`) in ascending order.
- CI / Release / Docs: upgrade workflow actions to Node 24 (`actions/checkout@v7`, `actions/upload-artifact@v7`, `actions/download-artifact@v8`, `softprops/action-gh-release@v3`), generalize fooyin compatibility wording to `0.16.x`, and document Windows x64 `.fyplugin` installation and SDK source builds in `README.md`.

### Fixed
- `DrAnalyzer` (`foo_dr_meter v1.0.8` parity): fall back to the highest block peak (`p_(1)`) on sparse tracks where the second-highest block peak is zero, and exclude zero-RMS blocks from the `top20Rms` denominator while sizing the top-20% block count from total blocks.

## [0.3.0] - 2026-12-13

### Changed
- Target Fooyin `0.16.0` (`FOOYIN_MIN_VERSION = 0.16.0`) in `CMakeLists.txt`, CI workflows (Arch Linux, Ubuntu 24.04 Linux SDK, Fedora 45), release bundle workflow, issue template, `README.md`, and `docs/DR_SPEC.md`.
- `DrTagWriter`: add defensive `!track.isVirtual()` guard to `isTrackTagWritable()` and document why CUE tracks remain skipped on Fooyin `0.16.0` (CUE `REM` field names disallow spaces, rejecting `DYNAMIC RANGE` and `ALBUM DYNAMIC RANGE`).
- `DrScanner`: avoid capturing `this` across threads in `DrScanner::startScan()` (`QMetaObject::invokeMethod` captures `DrWorker*`).
- `tests/integration_scanner_test.cpp`: isolate `XDG_CONFIG_HOME` (`QTemporaryDir`) and enable `QStandardPaths::setTestModeEnabled(true)` in `main()`, and expand `DrTagWriterTest` with real on-disk `.cue` files and multi-track CUE batch coverage for Fooyin `0.16.0`.
- Derive `FOOYIN_SDK_VERSION` and `FOOYIN_QT_VERSION` from workflow `env` variables in `.github/workflows/ci.yml` and `.github/workflows/release.yml`, add `workflow_dispatch` to `release.yml`, add `unzip` `.fyplugin` layout verification to both workflows, document fooyin `0.16.0` / `0.16.1` SDK ABI compatibility (`org.fooyin.fooyin.plugin/2`) in `release.yml` and `README.md`, and align `README.md` with the plugin repository blueprint (core `rgscanner`/`vumeter` boundary, settings table, related plugins table, and separate `.fyplugin` vs source uninstall instructions).

### Fixed
- `DrResultsDialog`: heap-allocate parented modal `QDialog` / `QFileDialog` / `QMenu` (`QPointer`) during `.exec()`, open status `QMessageBox` notifications with `Qt::WA_DeleteOnClose` + `open()`, and guard `this` with `QPointer<DrResultsDialog>` across nested modal event loops in `onWriteLog()` to prevent stack-object double-free or use-after-free if plugin shutdown closes the dialog.
- `DrAnalyzer`: guard `DrAnalyzer::process()` against `frameCount * channels` unsigned integer overflow (`frameCount > interleaved.size() / chCount`).
- `DrLogExporter`: reject empty or whitespace-only file paths in `writeSingleLogFile()`.
- `CMakeLists.txt`: pass `FILES README.md` and `LICENSE_FILES LICENSE` to `create_fooyin_plugin_bundle()` so `LICENSE` lands in `licenses/LICENSE` inside `.fyplugin` bundles.

## [0.2.0] - 2026-11-27

### Added
- Fooyin `Settings → Advanced → Tools → DR Meter` settings UI via `AdvancedSettingsRegistry` (`Album grouping pattern`, `Log file name`, `Verbose results dialog`, `Write ALBUM DYNAMIC RANGE for single-track albums`).
- `DrMeter/VerboseDialog` toggle to switch `DrResultsDialog` between compact 3-column and full per-channel views.
- Tri-state numeric column sorting (`Ascending → Descending → Original scan order`) in `DrResultsDialog` with `Error` rows and empty channel cells pinned to the bottom.
- `Ctrl+C` and table context-menu `Copy` for selected rows (TSV in visible order), and order-aware `Copy Results`.
- Single-source generated `core/drversion.h` header from CMake `PROJECT_VERSION` and `FOOYIN_MIN_VERSION`.
- GitHub Release workflow (`.github/workflows/release.yml`) publishing explicitly ABI-tagged Ubuntu 24.04 (`Fooyin 0.15.1` / `Qt 6.4`) `.fyplugin` bundles and `SHA256SUMS.txt`.
- LeakSanitizer check for standalone `drmeter_core_tests` in Arch CI.

### Fixed
- `DrSettings` / `DrLogExporter`: reject path separators, `:`, `.`, `..`, and control characters in `DrMeter/LogFileName` and refuse directory targets in `writeSingleLogFile()`.
- `DrAlbumGrouper` / `DrLogExporter`: prevent remote, virtual, malformed archive, or empty paths from falling back to `QDir::currentPath()` during multi-album log export; filter out `Track::isVirtual()` tracks before scanning.
- `DrResultsModel`: sanitize channel labels and failed track names consistently with `DrLogFormatter::sanitizeText()`.

## [0.1.2] - 2026-11-26

### Added
- Expanded integration and unit tests covering CUE sector slicing (`_CUE_INDEX01_SECTOR` / `_CUE_END_SECTOR`), bounded `offset + duration` seeking, 0-frame EOF failure exclusion, partial-failure album DR averaging, `channelLayoutFromAudioFormat()` (`LFE`/`LFE2`), `DrSettings` defaults/fallbacks/`writeAlbumDrForSingleTrack`, and UTF-8-safe log/TSV sanitization.
- Strict ASan/UBSan (`ASAN_OPTIONS=detect_leaks=0`, `UBSAN_OPTIONS=halt_on_error=1:print_stacktrace=1`) and `clang-tidy --warnings-as-errors='*'` gates in the Arch Linux CI job.
- Example `foo_dr.txt` log (`docs/foo_dr_example.txt`), collapsible log preview, badges, and quick-reference build/install table in `README.md`.

### Changed
- Removed unused `DrMeter/VerboseDialog` setting (`SettingKeys::VerboseDialog` and `DrSettings` accessors) and synced `docs/DR_SPEC.md` accordingly.
- Updated `.github/ISSUE_TEMPLATE/bug_report.yml` (`fooyin-drmeter` name and `Fedora 45` example).

### Fixed
- `DrScanner`: mark 0-frame EOF decodes (`analyzer.totalFrames() == 0`) as failed (`"No audio frames decoded"`) so empty/broken streams are excluded from Official Album DR, logs, and tag writes.
- `DrMeterPlugin`: clear `Qt::WA_DeleteOnClose` before closing and synchronously delete surviving `DrResultsDialog` and `DrProgressDialog` instances in `shutdown()`.
- `DrLogFormatter`: distinguish `+inf`, `-inf`, and `nan` in `formatNumericDb()`, sanitize ASCII control characters (`\r`/`\n`/`\t` → space, strip `< 0x20` / `0x7F` via `unsigned char` so UTF-8 bytes are preserved), and trim leading/trailing ASCII spaces on metadata strings so control-only values fall back cleanly.

## [0.1.1] - 2026-11-26

### Added
- `CMakePresets.json` with `release`, `dev`, and `asan` configure/build/test presets.
- `DRMETER_BUILD_PLUGIN` CMake option to allow standalone `drmeter_core` builds without Fooyin installed.
- `DRMETER_PLUGIN_INSTALL_DIR` CMake cache variable for cross-distro user-local installs (e.g., overriding Fedora's `lib64/fooyin/plugins` default to `lib/fooyin/plugins` under `~/.local`).
- Opt-in `DRMETER_PACKAGE_BUNDLE` CMake option (`package_plugin` target) to build `.fyplugin` bundles for Fooyin's GUI installer, AppImage, and Flatpak.
- `.clang-tidy` configuration, 3-distro GitHub Actions CI workflow (Arch Linux, Ubuntu 24.04 via official Fooyin 0.15.1 Linux SDK, Fedora 45), `CONTRIBUTING.md`, and issue templates.

### Changed
- Default `BUILD_TESTING` to `OFF` so end users can build the plugin without GoogleTest installed.
- Require Fooyin `>= 0.15.1` in `find_package(Fooyin 0.15.1 REQUIRED)` and explicitly link `Fooyin::Utils`.
- Updated `README.md` with cross-distro Linux build/install instructions and aligned `docs/DR_SPEC.md` with the codebase.

### Fixed
- `DrTagWriter`: report failure instead of false success when `MusicLibrary::writeTrackMetadata()` returns an invalid `QFuture`, and guard `QFutureWatcher::result()` on empty results.
- `DrResultsDialog` / `DrTagWriter`: disconnect `m_tagWriter` on dialog close/reject and disconnect `m_watcher` on cancel so queued or un-cancellable completions cannot open a `QMessageBox` on a closing dialog.
- `DrAnalyzer`: skip non-finite (`NaN`, `±Inf`, or square-overflow) floating-point samples in `process()` to prevent accumulator poisoning and strict-weak-ordering UB in `std::ranges::sort`.
- `DrScanner`: omit `Bits per sample` for lossy tracks and un-probed floating-point decodes instead of falling back to `decodedFormat.bitdepth()` (`32`).
- `DrScanner` / `DrMeterPlugin`: suppress `scanFinished` and emit `scanCancelled` if a queued scan completion arrives after cancellation, preventing `DrResultsDialog` from opening after the user clicks Cancel.
- `DrScanner`: declare `stopGuard` strictly before `std::stop_callback` after `decoder->start()` so `~stop_callback()` finishes before `decoder->stop()` runs, preventing a concurrent `CarrierDecoder::interruptRead()` data race / UAF.

## [0.1.0] - 2026-11-26

### Added
- Initial release of `fyplugin_drmeter` for Fooyin 0.15.1.
- Pure C++23 `drmeter_core` library implementing TT DR14 measurement (`foo_dr_meter v1.0.8` parity) and 80-column `foo_dr.txt` / tabular clipboard formatting.
- Multi-threaded offline `DrScanner` supporting standard lossless/lossy PCM, sample-exact CUE subsong slicing, and DSF/DSD64 decoding via Fooyin's `AudioLoader`.
- `DrResultsDialog`, `DrProgressDialog`, multi-album directory log export (`DrLogExporter`), and safe `DYNAMIC RANGE` / `ALBUM DYNAMIC RANGE` tag writing (`DrTagWriter`).

[Unreleased]: https://github.com/husubtw/fooyin-drmeter/compare/v0.4.0...HEAD
[0.4.0]: https://github.com/husubtw/fooyin-drmeter/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/husubtw/fooyin-drmeter/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/husubtw/fooyin-drmeter/compare/v0.1.2...v0.2.0
[0.1.2]: https://github.com/husubtw/fooyin-drmeter/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/husubtw/fooyin-drmeter/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/husubtw/fooyin-drmeter/releases/tag/v0.1.0
