# DR Meter Plugin Technical Specification (`fyplugin_drmeter`)

## 1. Scope & Goal
Offline Dynamic Range (`TT DR14`) scanner plugin for Fooyin `0.16.0`, matching the measurement behavior, log format, and results dialog layout of Foobar2000's `foo_dr_meter v1.0.8`.

- **Source of Truth:** `foo_dr_meter v1.0.8` reference behavior (DR14 block windowing, AES17 RMS, 80-character `foo_dr.txt` layout, and results dialog columns).
- **Out of Scope:** Real-time playback meter widget (offline TT DR14 analysis only).

---

## 2. Architecture

### 2.1. `drmeter_core` (Static Library, Pure C++23)
No `Fooyin::*`, Qt, or codec library dependencies.
- `DrAnalyzer`: Streaming per-channel DR14, AES17 RMS ($\sqrt{2}$ / `+3.0103 dB` factor), and sample peak calculator (`process(std::span<const double> interleaved, size_t frameCount)` + `finish()`).
- Result structs (`drtypes.h`): Per-channel metrics (`drDb`, `rmsDb`, `peakDb`, `channelLabel`), track result (`trackDrInt`, `trackDrFloat`, `peakDb`, `rmsDb`, `totalFrames`, `durationSec`, format metadata), and album result (`officialDr`, track list).
- `DrLogFormatter`: Generates `foo_dr.txt` logs, core TSV tables (`formatResultsTable()`), and UTF-8-safe text sanitization (`sanitizeText()`).

### 2.2. `drmeter_plugin_logic` (Static Library, Non-GUI Plugin Logic)
Links `drmeter_core`, `Fooyin::Core`, and `Fooyin::Utils`.
- `DrScanner` / `DrWorker`: `QThread` + `QtConcurrent::map` + `std::stop_token`, decoding via `AudioLoader::loadDecoderForTrack(track, options)` and `Audio::convert(buffer, f64Format)`. Uses `AudioDecoder::NoLooping | AudioDecoder::NoInfiniteLooping` for bounded or offset segments (e.g., CUE subsongs) and `AudioDecoder::NoSeeking | AudioDecoder::NoInfiniteLooping` for standard full-file tracks.
- `DrAlbumGrouper`: Groups tracks using Fooyin's `ScriptParser` with default pattern `%album artist% | %date% | %album% | %discnumber%`.
- `DrLogExporter`: Collects valid albums, plans per-directory log writes with overwrite detection, and performs atomic UTF-8 file writes via `QSaveFile`.
- `DrResultsModel` / `DrResultsSortFilterProxyModel`: `QAbstractTableModel` exposing track/album DR, dynamic per-channel metrics (`verbose` toggle), typed `SortRole`, numerical proxy sorting with invalid/missing entries pinned at the bottom, and TSV serialization helpers (`formatRowsAsTsv`, `collectValidRows`).
- `DrTagWriter`: Extra-tag writer for `DYNAMIC RANGE` and `ALBUM DYNAMIC RANGE`.
- `DrSettings`: Reads and writes plugin settings through `SettingsManager::fileValue()` / `fileSet()` and registers them in `GuiPluginContext::advancedSettingsRegistry` under `Tools / DR Meter`.

### 2.3. `fyplugin_drmeter` (Fooyin Plugin Module, `create_fooyin_plugin`)
Links `drmeter_plugin_logic`, `Fooyin::Core`, `Fooyin::Gui`, and `Fooyin::Utils`; implements `CorePlugin` + `GuiPlugin`.
- `DrMeterPlugin`: Context menu registration (`TrackSelectionController` / `ActionManager`) and scan/dialog lifecycle management.
- `DrProgressDialog`: Non-modal scan progress and cancellation dialog.
- `DrResultsDialog`: Results dialog presenting `DrResultsModel` in a `QTableView` with tag-write, log-export, and clipboard actions.

---

## 3. DSP & Math Specification (`TT DR14` / `foo_dr_meter v1.0.8`)

### 3.1. Blocking & RMS Definitions (`foo_dr_meter v1.0.8` Aligned)
- **Input:** Normalized interleaved `double` samples (nominal `[-1.0, +1.0]`; lossy/float sources may exceed `1.0` and are never clipped to `1.0`).
- **Block size:** Non-overlapping ~3-second blocks matching `foo_dr_meter v1.0.8` across all sample rates:
  - `blockFrames = max(1, floor(sampleRate * (132480.0 / 44100.0)))` (`3.0040816326530613` s):
    - `44100 Hz` → `132480`, `88200 Hz` → `264960`, `176400 Hz` → `529920`, `352800 Hz` → `1059840`
    - `48000 Hz` → `144195`, `96000 Hz` → `288391`
- **Trailing partial block:**
  - When remaining frames exist at EOF (`m_currentBlockFrames > 0`), include the trailing partial block as final block $B - 1$ and normalize it by its actual frame count $N_{B-1} = \text{m\_currentBlockFrames}$ (never zero-padded to `blockFrames`), matching `foo_dr_meter v1.0.8`.
  - When the track ends on an exact multiple of `blockFrames` (`m_currentBlockFrames == 0`), do not append a zero block.
- **Whole-Track Peak & RMS (for table and `foo_dr.txt`):**
  - Computed across all $B$ submitted blocks (including any non-empty trailing partial block).
  - Per-channel sample peak: $P_c = \max_i \vert{}x_{c,i}\vert{}$, $\text{Peak}_c = 20 \log_{10}(P_c)\text{ dBFS}$.
  - Per-channel AES17 RMS (with $\sqrt{2}$ / `+3.0103 dB` factor, matching `foo_dr_meter v1.0.8` equal-weighted window mean):
    - $R_c = \sqrt{\frac{1}{B} \sum_{b=0}^{B-1} r_{c,b}^2}$, $\text{RMS}_c = 20 \log_{10}(R_c)\text{ dBFS}$, where $r_{c,b}^2 = \frac{2}{N_b} \sum_{i \in b} x_{c,i}^2$.
  - Track peak: $\max_c \text{Peak}_c$.
  - Track RMS (power average across channels): $10 \log_{10}\!\left(\frac{1}{C} \sum_{c=1}^{C} R_c^2\right)\text{ dBFS}$.
- **Per-Channel DR (3-second blocks):**
  - For each block $b \in [0, B)$ and channel $c$:
    - Block peak: $p_{c,b} = \max_{i \in b} \vert{}x_{c,i}\vert{}$.
    - Block AES17 RMS (with $\sqrt{2}$ / `+3.0103 dB` factor):
      $$r_{c,b} = \sqrt{\frac{2}{N_b} \sum_{i \in b} x_{c,i}^2}$$
      where $N_b$ is the actual frame count of block $b$ (`blockFrames` for full blocks, `m_currentBlockFrames` for a trailing partial block).
  - Sort block RMS values $r_{c,b}$ descending per channel using exact `double` floating-point sorting (an intentional precision improvement over `foo_dr_meter`'s 10,001-bin `[-100, 0] dB` clamping histogram and `binary32` narrowing). Take top 20% target $k = \max(1, \lfloor 0.20 \cdot B \rfloor)$ where $B$ includes silent blocks, average only non-zero RMS blocks up to $k$ ($k' = \min(k, \text{nonZeroBlocks})$):
    - $\text{RMS}_{\text{top20}, c} = \sqrt{\frac{1}{k'} \sum_{j=1}^{k'} r_{c,(j)}^2}$ (or `0.0` if $k' = 0$).
  - Second-highest block peak: sort block peaks descending in `double` precision (no centi-dB arrival-order tie-breaking) and pick $p_{c,(2)}$ when $B \ge 2$ and $p_{c,(2)} > 0$, otherwise fall back to $p_{c,(1)}$.
  - Channel DR:
    $$\text{DR}_c = 20 \log_{10}\!\left(\frac{p_{c,(2)}}{\text{RMS}_{\text{top20}, c}}\right)$$
    (If $\text{DR}_c < 0$, recompute using $p_{c,(1)}$; clamp final result to $\ge 0.0$.)
- **Track DR & Album DR:**
  - All channels participate equally in the unweighted arithmetic mean for Track DR (including `LFE`, `LFE2`, and silent channels), matching `foo_dr_meter v1.0.8` default mode.
  - Track DR (float): arithmetic mean of all channels' $\text{DR}_c$ in `double` precision.
  - Track DR (int): `static_cast<int>(std::lround(trackDrFloat))`.
  - Official Album DR: `static_cast<int>(std::lround(mean(trackDrFloat)))`, taking the arithmetic mean of unrounded `trackDrFloat` values across valid tracks in the album group and rounding to the nearest integer (matching `foo_dr_meter v1.0.8`).

### 3.2. Edge Cases
- **Tracks shorter than 3 seconds ($B = 1$, 0 full blocks):** Evaluate the single partial block normalized by actual frame count $N$ ($p_{(1)}$ and single-block AES17 RMS); never emit `NaN`.
- **Zero-frame decodes (`analyzer.totalFrames() == 0`):** Marked failed (`"No audio frames decoded"`) and excluded from Official Album DR, logs, and tag writes so empty/broken EOF streams cannot drag down album averages.
- **Silent track or silent channel:** Guard against $\log_{10}(0)$; yield `DR = 0.0` and Peak/RMS `-inf`, never `NaN`. Non-finite dB values format distinctly as `+inf`, `-inf`, or `nan`.
- **Non-finite samples:** `NaN`, `±Inf`, and finite samples whose square overflows `double` (`!std::isfinite(sample * sample)`) are skipped during accumulation in `DrAnalyzer::process()` while preserving frame counts and block boundaries, preventing `NaN` propagation and strict-weak-ordering UB in `std::ranges::sort`.
- **Duration rounding & formatting:** Round seconds with `std::llround(totalFrames / static_cast<double>(sampleRate))` and format as `m:ss` (`< 1 h`), `h:mm:ss` (`< 1 d`), `Dd h:mm:ss` (`< 1 wk`), or `Wwk Dd h:mm:ss` (`>= 1 wk`), matching `foo_dr_meter v1.0.8`.
- **Negative zero:** Values with `-0.005 < v <= 0.0` format as `0.00 dBFS`, never `-0.00 dBFS`. Positive dBFS values format without a leading `+` (for example, `3.01 dBFS`).
- **Reference Signal Expectations (AES17 RMS convention matching `foo_dr_meter v1.0.8`):**
  - Full-scale 0 dBFS sine wave (1 kHz, 12 s, stereo): `Peak = 0.00 dBFS`, `RMS = 0.00 dBFS`, `DR = 0`.
  - Full-scale 0 dBFS square wave: `Peak = 0.00 dBFS`, `RMS = 3.01 dBFS`, `DR = 0`.
  - Known crest-factor pulse signal: matches expected DR within ±0.01 dB.

### 3.3. Reference Parity Criteria (`foo_dr_meter v1.0.8`)
- **Standard lossless PCM (e.g., 44.1 kHz / 16-bit stereo FLAC):** Exact integer Track DR and Official Album DR; track and per-channel Peak/RMS within ±0.01 dB; per-channel DR within ±0.01–0.025 dB. Exact `double` top-20% sorting and peak comparison intentionally avoid `foo_dr_meter`'s 10,001-bin `[-100, 0] dB` RMS histogram clipping, centi-dB peak tie-breaking, and `binary32` narrowing.
- **Single-file image + CUE sheet (multi-subsong):** Sample-exact CUE subsong slicing via `_CUE_INDEX01_SECTOR` / `_CUE_END_SECTOR` (75 CD sectors/sec) with fallback to `seek(offset)` + `duration`; full-scale peaks formatted as `0.00 dBFS` (never `-0.00 dBFS`); all CUE subsongs skipped during tag writes.
- **DSF / DSD64 tracks:** Decoded through Fooyin's `AudioLoader` (`SampleFormat::F64` conversion); Track and Official DR consistent within ±1 DR of `foo_dr_meter` (absolute dBFS levels may differ due to DSD→PCM filter/gain differences); ID3v2 tag writing supported via TagLib 2+.

---

## 4. Album Grouping & Tag Writing

### 4.1. Album Grouping
- Default grouping pattern: `%album artist% | %date% | %album% | %discnumber%` evaluated via Fooyin's `ScriptParser`.
- Fallback key when all fields are empty: parent directory path (case-folded on Windows while preserving the original cleaned path for display and output).
- Parent directory resolution: uses the archive file's parent directory for valid `unpack://` tracks with an absolute `archivePath()`, and returns an empty directory (never `QDir::currentPath()`) for remote, virtual, malformed archive, or non-absolute tracks so later valid tracks in the same group can populate `group.directory`.
- Each album group computes its own `Official DR value`.

### 4.2. Tag Writing (`Update File Tags`)
- Extra tag keys (uppercase, plain integer string without `"DR"` prefix):
  - `DYNAMIC RANGE` = `"13"`
  - `ALBUM DYNAMIC RANGE` = `"13"`
- Single-track scans write both `DYNAMIC RANGE` and `ALBUM DYNAMIC RANGE` by default (controlled by `DrMeter/WriteAlbumDrForSingleTrack`).
- **Write Filter:**
  `!track.hasCue() && !track.isInArchive() && !track.isRemote() && !track.isVirtual() && audioLoader->canWriteMetadata(track)`
  - CUE tracks (both external `.cue` and embedded cuesheets) remain skipped on Fooyin `0.16.0` because Fooyin's CUE `REM` editor restricts field names to `[A-Za-z0-9_]` (whitespace is disallowed in CUE `REM` keys), which unconditionally rejects standard `DYNAMIC RANGE` and `ALBUM DYNAMIC RANGE` extra tag names.
- Update only these two fields via `Track::replaceExtraTag(...)`; preserve all other existing tags.
- Commit via `MusicLibrary::writeTrackMetadata(tracksToWrite)` and monitor `WriteRequest::finished` (`QFuture<WriteResult>`).
- **Failure & cancellation behavior:**
  - If `writeTrackMetadata()` returns an invalid `WriteRequest` (`!finished.isValid()`) or a non-cancelled future finishes with no result, all targeted tracks are reported as `failed` (`updated = 0`), never as success.
  - Calling `DrTagWriter::cancel()` disconnects the `QFutureWatcher` from `DrTagWriter`, and closing or rejecting `DrResultsDialog` disconnects `DrTagWriter` from the dialog before cancelling any in-flight write, so queued or un-cancellable completions cannot display a `QMessageBox` on a closing dialog.
- Display a completion summary (e.g., `"Updated 7 files"` or `"Updated 0 files, skipped 8 (CUE/read-only)"`).

---

## 5. Log Format & `Write Log` Behavior

### 5.1. `foo_dr.txt` Format
80-character separator layout compatible with `foo_dr_meter v1.0.8` and `dr.loudness-war.info` (C-locale, `.` decimal separator):

```text
fooyin <fooyin_version> / DR Meter v<plugin_version>
log date: YYYY-MM-DD HH:MM:SS

--------------------------------------------------------------------------------
Analyzed: <Album Artist> / <Album>
--------------------------------------------------------------------------------

DR         Peak           RMS       Duration Track
--------------------------------------------------------------------------------
DR11      -2.23 dBFS   -16.35 dBFS     10:43 01-Track One
DR13       0.00 dBFS   -15.91 dBFS      4:22 02-Track Two
--------------------------------------------------------------------------------

Number of tracks:  2
Official DR value: DR12

Samplerate:        44100 Hz
Channels:          2
Bits per sample:   16
Bitrate:           750 kbps
Codec:             FLAC
================================================================================
```
- **Track label format:** Zero-padded 2-digit track number + hyphen + title (`01-Track One`); fall back to `<Title>` alone if track number is missing/zero.
- **Bit-depth reporting (`buildTrackMetadata()`):** Lossy tracks (`track.encoding()` equal to `"Lossy"`, case-insensitive) and unprobed floating-point streams (`SampleFormat::F32`, `SampleFormat::F64`, or `SampleFormat::Unknown` with `track.bitDepth() <= 0`) set `bitsPerSample = 0`, so `foo_dr.txt` omits the `Bits per sample:` line. Non-lossy tracks use `track.bitDepth()` when `> 0`; fallback to `decodedFormat.bitdepth()` applies only to integer PCM formats (`U8`, `S16`, `S24In32`, `S32`).
- If an album contains mixed sample rates, channel counts, bit depths, or codecs, sort unique numeric sets (`Samplerate`, `Channels`, `Bits per sample`) in ascending order, append ` Hz` once at the end of `Samplerate:` (for example, `44100, 96000 Hz`), list unique codecs comma-separated, and report average bitrate in kbps.
- **Metadata sanitization:** Metadata strings (`albumArtist`, `album`, `title`, `codec`, `channelLabel`) written to `foo_dr.txt` and `Copy Results` sanitize ASCII control characters via `DrLogFormatter::sanitizeText()` (`\r`, `\n`, `\t` → single space; other bytes `< 0x20` and `0x7F` stripped via `unsigned char` comparison so UTF-8 bytes `>= 0x80` are preserved untouched) and trim resulting leading/trailing ASCII spaces.
- For multi-album logs written to the same file/clipboard, concatenate album blocks separated by a blank line after `================================================================================`.

### 5.2. `Write Log` Behavior
- **Single album:** Open `QFileDialog::getSaveFileName` defaulting to `<album_dir>/foo_dr.txt` (using the normalized `DrMeter/LogFileName`).
- **Multiple albums:**
  - Group album blocks by target directory after normalizing `DrMeter/LogFileName` via `DrSettings::normalizeLogFileName()` (case-folding directory lookup keys on Windows while preserving the original cleaned path for output).
  - Albums without a valid absolute local directory (empty, relative, remote, virtual, or malformed archive paths) are skipped from automatic multi-directory planning instead of falling back to `QDir::currentPath()` (CWD).
  - If multiple albums/discs share the same directory, concatenate their blocks into one log file so they do not overwrite each other.
  - Show a single confirmation dialog listing all target log paths (explicitly flagging any existing files that will be overwritten). Upon confirmation, write all files atomically via `QSaveFile` as UTF-8 with LF (`\n`) line endings across all platforms, rejecting empty/whitespace-only paths and directory targets (`QFileInfo::isDir()`), and report successes and per-file errors.

---

## 6. User Interface Specification

### 6.1. Entry Point
- Register `Dynamic Range Meter` action in the track selection context menu (`TrackSelectionController` / `ActionManager`, following `rgscanner`).
- **Scan Filter:** Exclude non-local tracks (`!track.isRemote() && !track.isVirtual()`) both in selection validation (`hasScannableTracks`) and before launching `DrScanner::startScan()`.

### 6.2. Progress Dialog
- Shows progress count (`3 / 7`), current track name, progress bar, and `Cancel` button.
- Clicking `Cancel` triggers `std::stop_source::request_stop()` and closes without opening the results dialog. If a queued `DrWorker::scanFinished` arrives after cancellation, `DrScanner` suppresses `scanFinished` and emits `scanCancelled`.

### 6.3. `DR Meter Results` Dialog (`foo_dr_meter v1.0.8` Layout)
- **Table Columns (`QTableView` + `DrResultsSortFilterProxyModel` + `DrResultsModel`):**
  - `Name`, `Track DR`, `Album DR`
  - When `DrMeter/VerboseDialog` is `true` (default), dynamic per-channel columns derived from `AudioFormat::channelLayout()` (e.g., `FL`, `FR` for stereo):
    - `DR (FL)`, `DR (FR)`, ... (`12.92 dB`)
    - `RMS (FL)`, `RMS (FR)`, ... (`-20.16 dBFS`)
    - `Peak (FL)`, `Peak (FR)`, ... (`-1.92 dBFS` / `0.00 dBFS`)
  - When `DrMeter/VerboseDialog` is `false`, only the 3 base columns (`Name`, `Track DR`, `Album DR`) are shown and the preferred dialog width clamps to `560–680 px`.
  - Both channel labels and failed-track `Name` values in `DrResultsModel` are sanitized with `DrLogFormatter::sanitizeText()` so table display and channel matching remain consistent with `DrLogFormatter::formatResultsTable()`.
- **Sorting & Clipboard Actions:**
  - Clicking a column header cycles through **Ascending → Descending → Unsorted** (`sort(-1)` restores original scan order and hides the sort indicator).
  - Numerical columns (`col >= 1`) sort by typed `DrResultsModel::SortRole` (`int` for DR, `double` for channel metrics with `-inf` smallest), pinning `Error` rows and missing channel cells at the bottom in both ascending and descending order and preserving original source row order on ties. Column `0` (`Name`) sorts case-insensitively (`Qt::CaseInsensitive`).
  - `Ctrl+C` (`QKeySequence::Copy`) and right-click context menu **Copy** copy unique selected rows in current visual order as TSV without a header (`formatRowsAsTsv(..., false)`), disabled when selection is empty.
  - **Copy Results** copies all valid (`ok`) rows in current visual/sorted order and active verbose/compact column layout with a header (`formatRowsAsTsv(..., true)`).
- **Bottom Bar:**
  - Left: `Measured in: M:SS.mmm, speed: XXXX.XXx` (wall-clock elapsed time and total audio duration / elapsed time ratio).
  - Right Buttons: `Update File Tags`, `Write Log`, `Copy Log`, `Copy Results`, `Close`.

---

## 7. Settings (`DrSettings`)
Settings are persisted in Fooyin's `SettingsManager` (`fileValue()` / `fileSet()`) and exposed in Fooyin's **Settings → Advanced → Tools → DR Meter** via `GuiPluginContext::advancedSettingsRegistry` under the following keys and defaults:
- `DrMeter/AlbumGroupingPattern`: `"%album artist% | %date% | %album% | %discnumber%"` (`LineEdit`, trims whitespace and reverts empty values to default)
- `DrMeter/LogFileName`: `"foo_dr.txt"` (`LineEdit`)
  - Validated (`DrSettings::validateLogFileName()`) in the Advanced settings UI and normalized (`DrSettings::normalizeLogFileName()`) on read, write, and defensively in `DrLogExporter::planDirectoryLogWrites()`: after trimming whitespace, empty values revert to `"foo_dr.txt"`, and `.`, `..`, trailing `.` or space, path separators (`/`, `\`), Windows-forbidden characters (`:`, `<`, `>`, `"`, `|`, `?`, `*`), Windows reserved device names (`CON`, `PRN`, `AUX`, `NUL`, `COM1`..`COM9`, `LPT1`..`LPT9`, case-insensitive, with or without extensions), or ASCII control characters (`< 0x20` or `0x7F`) are rejected in UI validation and fall back to `"foo_dr.txt"`.
- `DrMeter/WriteAlbumDrForSingleTrack`: `true` (`CheckBox`)
- `DrMeter/VerboseDialog`: `true` (`CheckBox`, toggles per-channel DR/RMS/Peak columns in `DR Meter Results`)

---

## 8. Release & Plugin ABI Policy
- `.github/workflows/release.yml` builds and attaches prebuilt `.fyplugin` bundles (`fooyin-drmeter-<tag>-ubuntu24.04-fooyin0.16.0-qt6.4-x64.fyplugin` and `fooyin-drmeter-<tag>-windows-x64-fooyin0.16.0-qt6.12.fyplugin`) paired with a combined `SHA256SUMS.txt` on pushed `v*` tags using the pinned Fooyin `0.16.0` Linux and Windows x64 SDKs.
- Because Fooyin plugins are native C++ binaries bound to the Fooyin plugin IID (`org.fooyin.fooyin.plugin/2`) and Qt 6 ABI, the Linux bundle targets **Ubuntu 24.04 / Fooyin 0.16.0 / Qt 6.4 (`x86_64`)** (and is incompatible with Arch Linux, Fedora, or Flatpak, which build from source), and the Windows bundle targets **Windows x64 / Fooyin 0.16.0 / Qt 6.12 (MSVC)** for Fooyin `0.16.x`.
