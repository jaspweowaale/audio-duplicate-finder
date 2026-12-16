# Changelog

## v0.2.7 — Native macOS application

- **Native macOS application** (Apple Silicon): a Swift/AppKit desktop
  shell hosting the same engine and interface as Windows — own window,
  own Dock icon, not a browser tab. Native folder/file dialogs,
  single-instance enforcement (a second launch brings the running
  window to the front), light/dark appearance, clean shutdown.
- Real hard-link-aware recoverable-storage accounting on macOS
  (previously Windows-only).
- Ad-hoc signed only for this beta (no Apple Developer ID, no
  notarization) — see the Gatekeeper note in `README.md`.

## v0.2.6 — Folder navigation, library management and comparison

- **Folder navigation sidebar**, shared across the Media Library and
  Duplicates views: an expandable folder tree with per-folder file and
  confirmed-duplicate counts, search, and multi-folder selection.
  Selecting a folder filters the current view immediately — it never
  triggers a rescan.
- **Copies column** on the Duplicates table: shows how many files
  share a row's confirmed match across the entire scanned inventory,
  regardless of the current folder filter — click it to open a panel
  listing every copy with its path, folder, format, size and bitrate.
- Three ways to view duplicates: Entire Library, Selected Folders (the
  sidebar), and a new **Compare Two Folders** dialog — pick any two
  folders (or Virtual Collections), with an In Both / Only in A / Only
  in B / Unverified breakdown. A file with no confirmed SHA-256 match
  yet is always shown as Unverified, never guessed as unique to one
  side.
- **Virtual Collections**: group existing scanned folders under a name
  (e.g. "High Resolution") without moving anything — create, rename,
  edit, delete; use a collection anywhere a real folder selection
  works.

## v0.2.5-beta — Public Beta release packaging

No functional changes from v0.2.5. Release-prep only:

- Real application icon (`icons/mdu.ico`): the gold tadpole mark,
  replacing the placeholder colored circle (`#E8B923` fill, `#7A5C00`
  outline).
- "Public Beta" badge added next to the app name in the UI header, and to
  the exe's own file description/product name (`winres.json`), which was
  also bumped from a stale `0.2.1.0` to match the real `0.2.5` release.
- Added `LICENSE` (proprietary/freeware notice — source stays private) and
  a "Windows SmartScreen warning" + "Privacy" section in `README.md`.
  This build is unsigned; SmartScreen's first-launch warning is expected,
  not a defect — documented rather than suppressed.

## v0.2.5 — Simple Mode usability

Focused on the Duplicates (Results) table and on being honest about what
"duplicate" verification has and hasn't actually confirmed.

- **Results table overhaul.** Columns auto-size to content within sensible
  min/max widths on first render, then stay put; drag a column boundary to
  resize manually, or double-click it to auto-fit again. Drag-and-drop
  column reordering (the Selection and Actions columns stay pinned).
  Compact/Standard/Comfortable row density (Compact by default) via a new
  header control. Column order, manual widths, visibility, and density all
  persist per user; "Restore Defaults" now resets all of them, not just
  visibility. Default visible columns: Selection, Filename, Format, Size,
  Duration, Bitrate, Sample Rate, Bit Depth, Duplicate Status, Folder —
  Title/Artist/Album/other metadata are now optional (hidden by default,
  available via Columns…). Sticky headers and persistent sort arrows were
  already in place and are unchanged.
- **Natural numeric filename sorting** ("Track 2" before "Track 10"),
  handling leading track numbers with or without a following space, while
  leaving filenames, punctuation, decimals, musical keys, and
  capitalisation completely untouched — sorting changed, nothing about the
  displayed name did.
- **Removed inferred titles from the Title column.** It now shows only
  real embedded metadata (or an em dash) — no more silent "(inferred)"
  fallback blurring the line between real tag data and a guess.
- **Exact-duplicate verification now has five distinguishable states**
  instead of one implied by omission: Not verified, Verifying, Confirmed
  duplicate, No identical file found (within the verified scope), and
  Verification failed — shown as a new Duplicate Status column, and
  clicking a confirmed file's status (or Match ID) filters the table to
  just that match group. **Fixed:** the Duplicates tab's summary tiles and
  the Statistics tab could show "0" for duplicate-related figures before
  any verification had ever run, indistinguishable from "verified, none
  found" — they now read "Not verified" until a Verify Exact Duplicates
  pass has actually completed for the current scan. The Scan tab's button
  is now labelled Quick Scan with explanatory copy distinguishing it from
  Verify Exact Duplicates (which reads full file contents and can take
  significantly longer, especially over a network).
- **Fixed:** clicking the "Confirmed byte-identical groups" / "Potential
  recoverable storage" summary tiles set an active-filter indicator but
  did not actually filter the default flat Results table (only the
  alternate expandable-groups view) — both views now honor it.
- **Selection:** a note now appears when some currently-selected files are
  not shown under the active filters, instead of silently undercounting
  what's visible.
- **Performance:** a real, measured backend bottleneck was found and fixed
  — `RecoverableBytes`' hard-link check issued a live filesystem syscall
  per file in every confirmed duplicate group, on every `/api/stats`
  request (polled every ~700ms while the Duplicates/Statistics tab is
  open). At a 10,000-file synthetic benchmark this cost ~346ms per call;
  caching hard-link identity by path (safe given this app never modifies
  files in place) cut it to under 1ms on repeat calls. Verified via
  `go test -bench` at 3,400 and 10,000 synthetic in-memory records (no
  personal media or disk I/O involved in the benchmark itself).
- Library search input is now debounced (150ms) to avoid a full re-filter
  on every keystroke at large library sizes.
- Reviewed and confirmed unchanged: filenames are never altered for
  display, duplicate detection still uses SHA-256 exclusively (never
  filename/title/artist/album), hard-link-aware recoverable-storage
  accounting, and the existing CSV export/import/saved-scan/checkpoint
  implementation — full regression suite re-verified, no defects found
  there this release.

## v0.2.4 — export, CSV import, and saved scans

Large collections take time to scan; this release lets you keep and reuse
results instead of always starting over.

- **Full + custom CSV export.** Every internal field (29 columns,
  including ones not shown in the UI) is exportable; a two-panel
  drag-and-drop column picker lets you build a custom, reorderable subset
  and save it as a named, reusable template. Comma/semicolon/tab
  delimiters, UTF-8 or Excel-compatible UTF-8-with-BOM, correct RFC 4180
  quoting/escaping (via `encoding/csv`, not hand-rolled), and spreadsheet
  formula-injection protection (a cell starting with `=`/`+`/`-`/`@`/tab/CR
  is defused with a leading quote). Export scope: all files, the current
  filtered view, your selection, confirmed duplicates, or files with
  issues — a live 10-row preview reflects the actual choice before you
  export. A one-time privacy notice explains the file will contain your
  own filenames/metadata/network paths.
- **Save and open complete scan snapshots.** A versioned, documented
  `.adfscan` JSON format (distinct from CSV) preserves the full scan —
  inventory, technical properties, errors, companion files, duplicate
  relationships, and your active filters/sort/selection — so you can
  reopen it later with zero rescanning and no access to the original
  drive/share required. A persistent banner always makes clear when
  you're viewing saved (or imported) data rather than a live scan, and
  nothing you view this way is ever treated as proof of the files'
  current state without an explicit Refresh.
- **Refresh a saved scan.** Rescans the original locations and classifies
  every file as new, modified, unchanged, or missing — critically, a
  location that's offline/unreachable is reported as such, never as "all
  its files were deleted."
- **Automatic scan checkpoints.** A long scan is checkpointed periodically
  so an app crash or power loss doesn't lose all progress; on next launch
  you're offered to resume or discard the interrupted scan.
- **Import a previously exported CSV**, with delimiter/header
  auto-detection, a manual column-mapping step before anything is
  committed, and a preview. Imported data is explicitly never trusted as
  current fact — a "Duplicate Status" column from an old export cannot
  reach a real duplicate classification; only file identity/technical/
  metadata fields are importable at all. Import never touches media files
  and never connects to any network location found in the file.
- **Two real, pre-existing UI bugs found and fixed during this release's
  live verification**: the selection toolbar and the Columns… dropdown
  menu were both always rendered (visible) regardless of their intended
  hidden state, due to a CSS specificity conflict between an explicit
  `display` rule and the browser's own `[hidden]` styling. Same fix
  applied to the two new banners this release adds.
- Everything above stays strictly local and read-only toward your media —
  no telemetry, no remote calls, no file modification.

## v0.2.3 — real-world usability corrections and duplicate detection rules

Real collection testing found a "high confidence" duplicate group of 22
files with durations 3:04, 3:38, and 4:25 — proof the filename/tag-based
matching rules were classifying unrelated recordings as duplicates.

- **Removed filename/artist/album/title matching as duplicate-detection
  criteria, entirely.** `FindDuplicates` now groups exclusively by
  confirmed-matching SHA-256; file size is a candidate-bucketing
  optimization for the hash pass only, never a classification. There is
  no more "possible"/"high" confidence tier — a file is either in a
  confirmed group or it isn't a duplicate. Names/tags remain display,
  search, and filter attributes. New regression tests
  (`TestIdenticalFilename_DifferentContent_NeverGrouped`,
  `TestSimilarMetadata_DifferentDurations_NeverGrouped`) assert the
  reported failure mode directly; also verified live against both the
  synthetic test fixtures and, opportunistically, a real 165-file network
  library (0 pre-hash groups either way — read-only, nothing modified).
- **Continuous sortable results table is now the default Duplicates-tab
  view**, replacing mandatory expandable groups. Full column sort
  (numeric/duration-aware, always-visible grey arrows, active-direction
  highlight), sort across the whole filtered set, sticky headers,
  resizable and user-hideable columns, non-destructive selection that
  survives sort/filter, and a new Match ID column (the confirming
  group's short SHA-256 prefix). An optional "Group matching files"
  toggle switches back to the expandable-group presentation.
- **Dynamic column visibility**: DSD Rate, Bit Depth, Sample Rate,
  Bitrate, Channels, and Format Issue columns hide entirely when no row
  in the current result set has an applicable value, instead of
  rendering blank. A Columns control lets users show/hide any column and
  restore defaults; the choice persists in `settings.json`.
- **Interactive results tabs**: All files / Exact duplicates (confirmed
  SHA-256 groups only) / File issues (metadata or format-identification
  problems) / Selected files, with accurate live counts and active-tab
  highlighting. No placeholder tab exists for unimplemented matching
  methods (acoustic/decoded-audio).
- **File identification from content headers, not just extension.**
  Every format with a confidently-known signature now classifies a
  `FormatIssue` when the real header doesn't match the extension's claim
  — "extension-mismatch" (read fine, wrong header) or "unreadable"
  (couldn't open/read enough bytes). Formats with no confidently-known
  signature (bare AAC, TAK, DTS) are never flagged — no check was
  performed, so nothing is claimed. New `probe_test.go` covers all three
  outcomes directly, including the "never flag what was never checked"
  guarantee.
- **Shared frontend table engine**: new `portable-ui/shared-table.js`,
  a generic sort/column-visibility/resize/selection engine with zero
  audio-specific knowledge, used by both the Library tab and the new
  Duplicates flat table — the frontend half of the same shared-core/
  app-specific split already in place on the Go side.
- Dynamic format selector (section 4) was audited and found already
  correct from v0.2.0/v0.2.1 — no changes needed.

Regression suite: 30 automated Go tests across `internal/audio` (17,
up from 11) and `internal/corefs` (13, unchanged), all pass except the
one pre-existing admin-privilege symlink skip. Full build via
`build-dev.ps1` succeeds, 11,940,864 bytes. Sorting/column-visibility/
selection-persistence (client-side JS) has no automated test — no
Node/browser-automation tooling in this environment, consistent with
this project's standing policy — verified instead by direct, careful
live-UI inspection (one real screenshot of the rebuilt Duplicates tab).

No new dependencies. No website changes, no public release, no GitHub
push — local commits only.

## v0.2.2 — v0.2.1 review fixes

A review of the v0.2.1 report against the actual code found one real,
unfixed defect and one genuinely accurate claim that was framed
backwards, plus confirmed two items as accurate and one as a real,
documented gap:

- **Fixed, not just re-verified: the WebView2Loader.dll silent-fallback
  defect.** v0.2.1's changelog entry below says go-webview2 "falls back
  to its embedded loader... and the fallback renders correctly" — that
  was the wrong framing. Silent fallback to the unofficial in-memory
  loader is itself the defect, contradicting the standing decision to
  ship the real Microsoft-signed `WebView2Loader.dll` deliberately
  (v0.1.4). `webview2loader_check.go` now validates the on-disk DLL
  (exists, loads by its exact path, exports the required entry point,
  passes Authenticode verification) before `webview2.NewWithOptions` is
  ever called; any failure shows a clear error dialog and exits instead.
  All three paths (valid / missing / corrupted DLL) tested against the
  real built exe in isolated copies.
- **Closed a residual gap in the v0.2.1 stalled-network-root fix**:
  `runRoot` still called an unguarded `os.Stat(root)` immediately before
  the timeout-bounded `ProbePath` check, which could itself hang on a
  genuinely wedged UNC root. `ProbePath` now returns the `FileInfo` it
  already fetched, so only one, always-bounded stat call remains.
- **Implemented hard-link-aware recoverable storage** — v0.2.1 had
  documented this as an explicit, unimplemented gap
  (`TestScanner_HardLinks`'s own comment). `platform.FileLinkIdentity`
  (Windows: `GetFileInformationByHandle`'s volume-serial+file-index;
  other: no-op) lets `RecoverableBytes` collapse hard-linked paths within
  a confirmed group to one physical copy, computed lazily only for files
  already in a confirmed group.
- **Re-verified as accurate, not overstated**: macOS arm64 compilation of
  the core packages (re-ran `go build`/`go vet` fresh, both exit 0), and
  the 5 `unsafe.Pointer` sites (fresh `go vet ./...` flags the same 5,
  each with an existing in-code justification).
- **Confirmed as a real, still-open gap**: shared reusable *frontend*
  interface components were never attempted in v0.2.1 (only the Go
  backend was package-extracted) — `portable-ui/app.js`/`app.css` remain
  monolithic. Left open, same as `nativewindow.go`, pending a second
  product's frontend to validate a real shared seam against.

Regression suite: 21 automated Go tests (2 new since v0.2.1's reported
25 — the discrepancy was not re-investigated further, this count is the
one actually produced by `go test ./... -v` today), 20 pass, 1 skip
(symlink creation needs admin privilege, same as before), 0 fail.
Executable size 11,934,208 bytes (+6.6KB over v0.2.1).

## v0.2.1 — Shared Holistic Data Core

Extracted reusable infrastructure into `internal/` packages within this
same repo (no new repos/modules): `internal/corefs` (media-agnostic
scanning/hashing engine, generic over a `Scanner[T]`), `internal/audio`
(the audio-specific module — formats, tag readers, duplicate analysis),
`internal/platform` (OS adapters — folder picker, registry), `internal/
appsettings` (generic settings persistence), `internal/sqlitereader`
(portable SQLite reader) — internal packages only, not part of this
public release's published assets.

Fixed the previously-noted stalled-network-root + cancellation
limitation as part of the scanner extraction: roots now walk
concurrently (bounded, default 4) with a timeout-bounded reachability
probe before each one, and Stop() marks a scan done/stopped immediately
instead of waiting for a hung filesystem call to unwind.

Resolved empirically (not just asserted) whether go-webview2 falls back
to its embedded loader when `WebView2Loader.dll` is missing: it does,
and the fallback renders correctly — tested against an isolated copy of
the real build. Reviewed every `unsafe.Pointer` site go vet flags (5
total): all are genuine false positives (COM/OS-native memory, not Go
heap), documented inline, none rewritten without cause.

`internal/corefs` and `internal/audio` both compiled under `GOOS=darwin
GOARCH=arm64` at the time (verified) — the native macOS application
itself followed later, see v0.2.7 above.

User-visible behavior, settings path, and the HTTP API's JSON shapes are
all unchanged — this is a refactor, verified byte-for-byte against the
same test fixtures used for v0.2.0 (same file counts, same metadata
results, same duplicate groups, same confirmed-group escalation after
hashing). Executable size +~57KB (~0.5%), startup time unchanged within
measurement noise (~1.1s both versions).

Regression suite: 25 automated Go tests (`go test ./...`) covering the
non-audio-scanner proof, overlapping roots, exclusions, symlink/junction
loops (skipped without privilege, not failed), Unicode/Vietnamese
filenames, long paths, hard links, cancellation+restart, files modified
mid-scan, renamed-identical files, same-name-different-content, dedup
accounting, and recoverable-storage math — 24 pass, 1 skip, 0 fail.

No website changes, no public release, no new dependencies, no macOS
app — all local commits only, per explicit instruction.

Earlier version history (v0.1.0 through v0.1.4) predates this file — see
`README.md`'s "Known limitations"/project history and `git log` for that
period. This file starts with v0.2.0.

## v0.2.0 — Simple Mode improvements

Renamed to **Audio Duplicate Finder** (user-visible only — module name,
exe filename, AppUserModelID, and settings path are unchanged for
compatibility).

**Format support audit and expansion**: recognized formats grew from 16
to 25 (WAV, AIFF/AIF, FLAC, ALAC, MP3, AAC, M4A, M4B, OGG, Opus, WMA, APE,
WavPack, TAK, TTA, MPC, MP2, DSF, DSDIFF, AU, CAF, MKA, AC3, E-AC3, DTS),
each tracked across five independent capability tiers (discovery, codec
verification, technical info, metadata, comparison) instead of one
implied "supported" flag — see `formats.go` and the new
`/api/format-capabilities` endpoint / Statistics tab panel. DXD is
handled as a PCM-rate classification on WAV/AIFF, not a separate format;
SACD ISO and CUE sheets are tracked as companion files, never parsed as
audio.

**Technical info** (sample rate, channels, bit depth, duration) added for
AIFF (including an 80-bit IEEE extended float decoder), DSF, DSDIFF, AU,
and CAF; extended for FLAC (channels/bit depth) and MP3 (now also MP2,
plus channel count).

**Metadata status overhaul**: replaced the single MetadataMissing bool
with six states (complete/partial/untagged/unsupported-reader/
read-error/filename-derived). Root-caused and fixed the specific
136-WAV-files/136-missing-results question from the brief: `dhowden/tag`
has no WAV support at all, confirmed by reading its source — every WAV
was reporting missing metadata regardless of real content. Added native
WAV (RIFF INFO, embedded ID3 chunk, BWF "bext") and AIFF (NAME/AUTH,
embedded ID3 chunk) readers; verified end-to-end against a WAV/AIFF
fixture with real embedded tags.

**SHA-256 exact-duplicate verification**: optional, user-triggered,
groups by file size first, streams in bounded 256 KiB chunks with
progress and mid-file cancellation. Confirmed-identical groups
immediately upgrade to "confirmed" confidence the next time duplicates
are read — no separate merge step.

**Duplicate comparison engine**: group-level confidence (confirmed/high/
possible), format list, folder scope (same/different), and combined
storage computed server-side. Comparison filters (same/different format,
3+ formats, same/different folder, specific format pairs) are generated
live from whatever the current scan actually contains — none hardcoded.

**Statistics**: distinct-files-in-groups, files-with-no-match, confirmed-
identical count, metadata-issue count, companion-file count, recoverable
storage (confirmed groups only — never counts a merely-possible match),
per-format duplicate involvement, a non-exclusive quality/classification
breakdown (Lossless/Lossy/Uncompressed/DSD/Unknown plus High-resolution
and Multichannel tags), metadata-status breakdown, dynamically-derived
format-pair co-occurrence counts, and a matching-method breakdown.

**UI**: dynamic checkbox-based format selector with select all/none/
invert; interactive, clickable results-summary tiles that open their
corresponding filtered view with a visible active-filter indicator and
Reset; expandable/collapsible duplicate groups with the full per-file
technical column set; selection management (select-extra-copies-for-
review, invert, clear, expand/collapse all) with a persistent, non-
destructive selection toolbar; Metadata Status column/filter on the
Library tab. No "AI"/"Smart" marketing terms anywhere.

**Testing**: expanded `testdata/generate-testdata.ps1` with tagged WAV/
AIFF fixtures (the direct proof for the metadata fix above), a BWF-only
WAV, companion files, 10 more placeholder format extensions, and a
same-filename-different-content pair that must stay "possible" even
after a full hash pass. Verified live via the loopback API against
regenerated fixtures (not just unit-level claims).

**Scope held**: strictly read-only (no delete/move/rename/tag-write
anywhere); no new third-party dependency added; no acoustic
fingerprinting, decoded-audio comparison, local ML/analysis models, or
cleanup tooling — all explicitly deferred to a future stage.
