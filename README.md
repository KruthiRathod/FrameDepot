# FrameDepot v0.1.0

A standalone, local, read-only media inventory tool by Kruthik Rathod. Part of the planned PreserveFrame media ecosystem; it is distinct from transfer (FrameSafe), backup and synchronization tools.

**What works:** scan only explicitly selected directories; record video, audio and image paths, byte lengths, modified times, full SHA-256 fingerprints, exact duplicate groups, and (where FFprobe can decode the media) duration, codecs, dimensions, frame rate, audio sample rate and channel count. Optional PNG previews contain the real first decoded video/image frame. Save a portable JSON inventory and spreadsheet-ready CSV; search an existing inventory without rescanning.

**Safety:** FrameDepot does not move, edit, rename, overwrite or delete source media or duplicate candidates. Outputs must be outside every selected source tree. It skips symbolic links and Windows reparse points/junctions. Existing report files are refused rather than replaced. A source that changes while being scanned is flagged and excluded from checksum groups. All processing is local; there is no telemetry, upload, cloud login or network transfer. Reports contain full local paths and hashes: review before sharing them.

## Run

Requires Python 3.10+. No third-party Python packages. FFprobe and FFmpeg on PATH are optional; without them file inventory and checksums still work, but metadata and previews are unavailable. Raw/camera proprietary formats may have limited decoder support. For desktop, Python needs a working Tk installation and display.

Extract this repository, open a terminal in its directory, and run:

```sh
python -m framedepot --version
python -m framedepot gui
```

Windows users with Python and Tk installed can double-click `Launch_FrameDepot.bat`. The app is source code, not a native executable/installer. In the optional desktop interface, select your folders, optionally choose a separate thumbnail directory, scan, search/filter, select a result for its thumbnail and hash, then save JSON or export filtered rows as CSV. The desktop can also open existing FrameDepot JSON reports.

CLI examples (replace paths with real folders; the report parent must exist and be outside the scanned roots):

```sh
python -m framedepot scan "D:/CameraCard/DCIM" "E:/Footage" --output "C:/Reports/Inventory.json" --csv "C:/Reports/Inventory.csv" --thumb-dir "C:/Reports/Thumbnails"
python -m framedepot search "C:/Reports/Inventory.json" --duplicates
python -m framedepot search "C:/Reports/Inventory.json" "C0145" --kind video
python -m framedepot search "C:/Reports/Inventory.json" --errors --format csv -o "C:/Reports/Errors.csv"
```

On macOS/Linux use ordinary absolute paths, e.g. `/Volumes/CAMERA/DCIM`, `~/Reports/Inventory.json`. `--no-checksum` skips hashing, which also disables duplicate detection. `--no-metadata` skips FFprobe. Default behavior reads every byte of every recognized media file for SHA-256; large volumes can take time. `Ctrl+C` cancels scanning, with no complete report exported by the interrupted scan. Generated thumbnails already written remain separate. Scan exit codes: `0` no recorded file/traversal errors (warnings may exist), `1` report created with one or more file/traversal errors, `2` invalid input/output, `130` cancelled. No output folder is auto-created except the explicitly requested thumbnail directory.

## Scope and limitations

- A checksum group means equal file lengths and SHA-256 fingerprints, not necessarily redundant creative assets. No automatic deduplication/deletion. Cryptographic collision probability is negligible but not mathematical proof of equality.
- The inventory uses an extension allowlist. It does not identify extensionless footage, deep camera-package semantics, cloud-only placeholders or files that are unavailable/unreadable. Windows reparse-point files are skipped conservatively. Media decoder failures appear in each record; directory/read failures appear in `scan_errors`.
- A failed scan can leave newly created thumbnail files or a partial new report after an I/O error; existing files are never intentionally replaced. Reports are point-in-time snapshots, not live watching. Metadata for images may report a nominal frame rate; use type and stream data appropriately. The preview is the first decoded frame, not an intelligently selected representative moment, and may be black.
- A scan detects common file changes through size, identity, mtime and ctime checks, not a filesystem snapshot. Do not scan actively changing volumes when completeness matters. This tool is not designed to defend against malicious concurrent filesystem/symlink replacement; choose trusted local media and destinations. Ordinary OS reads can update access timestamps. FFmpeg/FFprobe decode selected media with network protocols disabled, but are not a sandbox; use updated binaries and trusted files.
- CSV values potentially interpreted as spreadsheet formulas are prefixed with an apostrophe. JSON preserves exact path text.
- No full physical memory-card or multi-device hardware validation, native OS installer, database, or cloud catalogue in this release. GUI source is included; interactive desktop validation is pending unless explicitly documented in test results.

## Test

```sh
python -m unittest discover -s tests -v
```

Tests use generated temporary fixtures only, including synthetic video and silent WAV where FFmpeg/FFprobe are installed. CI config runs the suite on Windows and Ubuntu with Python 3.10/3.12; FFmpeg-dependent tests skip when unavailable.

## Rights

Copyright © 2027 Kruthik Rathod. No open-source licence has been granted in this source package. A repository being visible publicly does not itself grant redistribution or modification rights.
