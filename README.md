# Audio Duplicate Finder

Publisher: Holistic Data &middot; Version: 0.2.7 &middot; **Public Beta**

A portable **desktop application** (not a browser tab) for Windows and
macOS, for finding potential duplicate audio files across local drives,
external drives, mapped network drives, UNC paths, and mounted network
volumes. **Strictly read-only** towards media files: no delete, move,
rename, tag-write, or conversion exists anywhere in this application,
in any version to date.

**Duplicate verification identifies byte-identical files using SHA-256
content hashing.** This confirms two files are exact copies of each
other — it does not detect different encodes, bitrates, or masterings
of the same recording (see "Duplicate detection" below for why).
Filenames, artists, albums, and titles are display/search/filter
attributes only; they are never used to classify files as duplicates.

> **Source code is not published.** This repository hosts release
> binaries and documentation only. See `LICENSE`.

## Download

See the [Releases](../../releases) page for the latest Windows and
macOS builds, their SHA-256 checksums, and full release notes.

- **Windows x64**: available now.
- **macOS (Apple Silicon)**: available now.

## Running it

**Windows** — extract the ZIP and run the executable, **both files
together**, same folder:

```
mediaduplicateutility.exe
WebView2Loader.dll
```

No install, no admin rights, no files written outside the app's own
folder and
`%LOCALAPPDATA%\Holistic Data\Media Duplicate Utility\`.

### Windows SmartScreen warning on first launch

This beta is not code-signed, so Windows SmartScreen will show "Windows
protected your PC" the first time you run the downloaded exe — this is
standard behavior for any unsigned app from a new publisher, not a sign
of a problem with the app itself. Click **More info**, then **Run
anyway**. SmartScreen only prompts like this on the first run of a
given build.

**macOS** — extract the ZIP and move `Audio Duplicate Finder.app`
wherever you like (e.g. `/Applications`), then open it. No install, no
admin rights, no files written outside the app's own folder and
`~/Library/Application Support/Holistic Data/Media Duplicate Utility/`.

### macOS Gatekeeper warning on first launch

This beta is signed with an ad-hoc signature only — no Apple Developer
ID, no notarization — so Gatekeeper will initially refuse to open it.
**Right-click (or Control-click) the app and choose Open**, then
confirm in the dialog that appears. This is Apple's standard override
for apps distributed outside the App Store/notarization pipeline, not
a sign of a problem with the app itself, and only prompts on the first
launch of a given build.

### Privacy

Audio Duplicate Finder makes no network requests of any kind, sends no
telemetry or analytics anywhere, and only ever binds to `127.0.0.1` (never
reachable from the network). It is strictly read-only towards your media
files — no delete, move, rename, tag-write, or conversion exists anywhere
in this application, in any version to date.

## What's new in v0.2.7

- **Native macOS application**, alongside the existing Windows app —
  same engine, same interface, same privacy guarantees.
- **Folder navigation sidebar**, shared across the Media Library and
  Duplicates views: an expandable folder tree with per-folder file and
  confirmed-duplicate counts, search, and multi-folder selection.
  Selecting a folder filters the current view immediately — it never
  triggers a rescan.
- **Virtual Collections** — group existing scanned folders under a
  name (e.g. "High Resolution") without moving anything; use a
  collection anywhere a real folder selection works.
- **Compare Two Folders** — pick any two folders (or collections) and
  see an In Both / Only in A / Only in B / Unverified breakdown. A file
  with no confirmed SHA-256 match yet is always shown as Unverified,
  never guessed as unique to one side.
- A clickable **Copies** column on the Duplicates table opens a panel
  listing every confirmed copy of a file across your entire scanned
  collection, regardless of the current folder filter.

## Settings persistence

Theme, default folder, favourite locations, previous scan locations,
virtual collections, and dismissed suggestions are stored in a real
settings file on disk, written atomically (temp file + rename) —
`%LOCALAPPDATA%\Holistic Data\Media Duplicate Utility\settings.json` on
Windows, `~/Library/Application Support/Holistic Data/Media Duplicate
Utility/settings.json` on macOS.

## Detected Media Libraries

A collapsible section under Scan Locations, populated automatically and
asynchronously on load. Strictly read-only and suggestion-only: nothing
is ever scanned, launched, or modified automatically — every suggestion
requires an explicit "Add to Scan" click. On Windows this checks the
Music known folder, the Windows Music Library, foobar2000's own
library database, and (less certainly) iTunes; on macOS this currently
checks the default `~/Music` folder only.

## Recognized audio formats

25 formats are recognized by extension: WAV, AIFF/AIF, FLAC, ALAC, MP3,
AAC, M4A, M4B, OGG, Opus, WMA, APE, WavPack, TAK, TTA, MPC, MP2, DSF,
DSDIFF (.dff), AU, CAF, MKA, AC3, E-AC3, and DTS (DTS is discovery-only —
its codec-verification check did not reliably confirm real fixtures and
was left off rather than report unreliably).

**No format is claimed as "supported" from its extension alone.** Every
format is tracked across five independent tiers — discovery, codec
verification (real header/magic bytes checked, not assumed), technical
info (exact / approximate / none), metadata support, and comparison — see
the live in-app "Format Support Details" panel (Statistics tab) for the
exact, current, per-format breakdown and the specific reason behind every
gap. Audio Duplicate Finder never plays audio in any format, in any
version to date (one global note, not a per-format claim).

**Exact header-derived (or near-exact) technical info** — sample rate,
channel count, bit depth, and duration — is implemented for WAV, AIFF,
FLAC, MP3/MP2 (approximate, first-frame-based), DSF and DSDIFF (with
DSD-rate classification), AU, and CAF (sample rate/channels/bit depth
only; duration needs CAF's variable-length packet table, not
implemented). Every other recognized format gets codec-signature
verification where a signature is confidently known, and discovery-only
otherwise.

**Metadata**: native WAV (RIFF INFO, embedded ID3 chunk, BWF "bext"
Description) and AIFF (NAME/AUTH, embedded ID3 chunk) readers — neither
format is covered by the general-purpose tag library this app otherwise
uses. FLAC/OGG/Opus (Vorbis comment), MP4-family (M4A/M4B/ALAC container,
MP4 atoms), and DSF (embedded ID3v2) are also read. Every file gets one of
six MetadataStatus values — complete, partial, untagged,
unsupported-reader, read-error, or filename-derived — kept strictly
separate from a filename-based title guess, which is never written into
the real Title/Artist fields.

**DXD**: not a distinct container — DXD-rate PCM (&ge;352.8kHz) inside a WAV
or AIFF file is detected and classified under the existing
"High-resolution" quality tag, since that's what it actually is at the
file-format level. **SACD ISO / CUE sheets**: `.iso` and `.cue` are
recognized and tracked as companion files (visible in the Scan tab, never
silently dropped) but are explicitly **not** parsed as audio recordings —
reading an ISO9660/UDF disc filesystem or splitting a CUE+image pair into
virtual per-track entries is out of scope for this version, and doing
either unreliably would risk presenting guessed data as fact.

## Duplicate detection, comparison, and exact verification

**SHA-256 content hashing is the only thing that can classify files as
duplicates.** Filenames, artists, albums, and titles are display/search/
filter attributes only, never a duplicate-detection signal. File size is
used only as a candidate-bucketing optimization — never itself a
classification. A file is either in a **confirmed** group (every member
shares one SHA-256) or it isn't a duplicate at all; there is no
"possible"/"high" tier, and no "identical decoded audio" or "acoustic
match" category exists yet either, since those features aren't
implemented.

Every file that lands in a confirmed group gets a short **Match ID**
(the group's SHA-256, truncated for display) so related files stay
identifiable even when the results table is sorted by an unrelated
column, and a **Copies** count showing how many confirmed copies exist
across the entire scanned collection.

**Results presentation**: the Duplicates tab's default view is a
continuous, sortable table of every scanned file (not just duplicates) —
full column sort (ascending/descending, numeric/duration-aware, always-
visible sort arrows), sticky headers, resizable and user-hideable
columns (persisted), and non-destructive selection that survives sorting
and filtering. Four category tabs (All files / Exact duplicates / File
issues / Selected files) filter it with live counts, and the folder
navigation sidebar adds a fifth dimension — filter to one or more
folders, a Virtual Collection, or compare two folders directly. An
optional "Group matching files" toggle switches to the previous
expandable-group presentation for anyone who prefers it.

The Duplicates tab's comparison filters (same/different format, 3+
formats, same/different folder, specific format-pair chips) are all
**derived live from whatever the current scan actually contains** — none
are hardcoded, and a pairing that doesn't exist in the data never
appears as a filter option.

**SHA-256 verification** is optional and user-triggered, never
automatic: it groups candidates by file size first, streams each file in
bounded 256 KiB chunks with live progress and mid-file cancellation, and
writes results back onto the in-memory scan state — nothing is uploaded,
and no checksum or media byte ever leaves the machine.

**Recoverable storage** is calculated only from confirmed groups, and
further excludes hard-linked paths to the same physical data — deleting a
hard link frees zero bytes, not a full copy's worth.

## File identification from content, not just extension

Where a format has a verifiable magic-number/header signature (most of
the 25 recognized formats do), the real header is checked against what
the file's extension claims, not assumed from the extension alone. A
mismatch is classified as a Format Issue: **extension-mismatch** (the
file opened and read fine, but its header doesn't match the claimed
format — e.g. a `.wav` file that isn't actually RIFF/WAVE) or
**unreadable** (couldn't open the file, or couldn't read enough bytes to
check at all). Neither is ever claimed for a format this app has no
confidently-known signature for (bare AAC, TAK, DTS) — no check was
performed, so nothing is reported, rather than guessing. A format issue
is surfaced as its own column/filter, feeding the "File issues" category
tab — it is never treated as a duplicate-detection signal, and corruption
is never claimed without a genuinely malformed header as evidence
(unreadable metadata alone is a metadata issue, not corruption).

## Native application window

Independent window (own taskbar/Dock entry, title bar, icon) hosting an
embedded renderer — Microsoft Edge WebView2 on Windows, WKWebView on
macOS. Single-instance enforcement (a second launch brings the running
window to the front instead of opening a duplicate), remembered window
position/size, a sensible minimum window size, and a scan-in-progress
confirmation on close. Light and dark appearance follow your system
theme or the app's own in-app toggle. No permanent always-on-top
behavior anywhere.

## Known limitations

- No acoustic fingerprinting or decoded-audio comparison — duplicate
  detection is SHA-256 content-hash based only, explicitly deferred to a
  future stage.
- AAC bare elementary streams (.aac outside an MP4 container), TAK, and
  DTS are discovery-only — no codec-signature check is claimed for these.
- No tag reader for WMA, APE, WavPack, TAK, TTA, MPC, MP2, DSDIFF, AU,
  CAF, MKA, AC3, or E-AC3 — codec-verified where listed above, but no
  metadata extraction implemented for any of these yet.
- CAF duration is not computed (needs the variable-length "pakt" packet
  table chunk).
- AC-3 vs E-AC-3 sub-type is read from the file extension, not
  distinguished from the bitstream itself.
- SACD ISO and CUE+image collections are recognized as companion files,
  not parsed into individual tracks.
- No charts/treemaps — Statistics tab is interactive tables by design.
- Single scan at a time; starting a new scan replaces the previous results.
- Both builds are unsigned betas: Windows SmartScreen and macOS
  Gatekeeper each show a one-time warning on first launch (see above) —
  not a defect.
- macOS: Automatic Media Library Discovery currently checks `~/Music`
  only (Windows also checks foobar2000/iTunes).
- iTunes `iTunes Library.xml` parsing is implemented against the
  documented Apple plist-XML structure but not empirically tested against
  a real file. MediaMonkey, MusicBee, Spotify, and the Microsoft Store
  Apple Music app are detected as installed only, library path unknown.

## Export, import & saved scans

- **CSV export** — a full export (all internal fields, including ones
  not shown in the UI) or a custom export via a drag-and-drop two-panel
  column picker, saved as a named, reusable template. Scope: all files,
  the current filtered view, your selection, confirmed duplicates, or
  files with issues. Comma/semicolon/tab delimiter, plain UTF-8 or
  Excel-compatible UTF-8-with-BOM, and spreadsheet formula-injection
  protection.
- **CSV import** — delimiter auto-detection, a manual column-mapping step
  with a preview before anything is committed, and tolerant handling of
  unfamiliar or missing columns (never fabricated). Imported "duplicate"
  information is never trusted as current fact: Match ID, Duplicate
  Status, and Verification Status are not even offered as mappable
  columns on import — only real file identity/technical/metadata fields
  are. Import never touches a media file and never connects to any
  network path found inside the CSV.
- **Save / Open scan snapshots** — a versioned scan-file format that
  preserves the complete scan (inventory, technical properties, errors,
  companion files, duplicate relationships, your active filters/sort/
  selection, and whether the scan was complete). Opening one requires no
  access to the original drive/share. A persistent banner always states
  when you're viewing a saved or imported scan instead of a live one.
- **Refresh** — re-scans a saved scan's original locations and classifies
  every file as new/modified/unchanged/missing. An unreachable location is
  reported as unreachable, never as "every file in it was deleted."
- **Automatic checkpoints** — a running scan is checkpointed to disk every
  15 seconds and cleared on any clean end (finished or user-stopped); only
  a crash or power loss leaves one behind, which the app offers to resume
  or discard on next launch.

## Backlog (recorded, not implemented)

- Code signing and notarization for both Windows and macOS — both betas
  ship unsigned/ad-hoc signed.
- Acoustic fingerprinting and decoded-audio quality comparison.
- Optional, locally-installed analysis components beyond the current
  Simple Mode.
- Safe cleanup and recovery (backup/quarantine before any destructive
  operation) — this version remains strictly read-only.

## License

Proprietary freeware — free to use, source not published. See `LICENSE`.

## Support Development

If you find our utilities useful, you can support continued development
through Ko-fi. Contributions are entirely optional.

https://ko-fi.com/holisticdataprojects
