# VideoTagWriter Changelog

All notable changes to the VideoTagWriter project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## VideoTagWriter [0.2.2] - 2026-12-11 0127 CST

### Added
- **Linux System Menu entry and `vtw` command**: `./install-desktop.sh` adds
  "Video Tag Writer" to the System Menu (`~/.local/share/applications/vtw.desktop`,
  registered for MP4/M4V/MPEG files) and links `~/.local/bin/vtw` to `run.sh`, so
  `vtw [file]` works from any directory. `--uninstall` removes both.

### Changed
- `run.sh` finds its real location through symlinks, and makes file arguments
  absolute before changing into the project folder (`vtw ./clip.mp4` works).
- The app sets its desktop file name (`vtw`), so the taskbar and Wayland match the
  window to the menu entry and its icon.
- `assets/VTW.desktop` uses an `@PROJECT_DIR@` placeholder instead of a hard-coded
  home path; `install-desktop.sh` fills it in, honours `XDG_DATA_HOME`, and refuses
  a project path containing `|`. The entry is listed once, under Sound & Video.

## VideoTagWriter [0.2.1] - 2026-11-12 1034 CST

### Changed
- **New app icon**: a 3D film reel (photo cutout) with the Tag Writer pencil writing
  on the film, replacing the flat indigo reel. `tools/cut_reel.py` makes the cutout;
  `tools/gen_icon.py` draws the pencil over it.
- The EXE no longer adds `~/Projects/ThemeManager` or `~/Projects/Icon_Manager_Module`
  to its import path; it uses only its bundled copies. On the build machine that
  fallback could hide a module missing from the EXE (as in ATW v0.7.14a).
- The EXE self-test now also checks that each runtime-imported module loads from
  inside the EXE, and that README/CHANGELOG are in the bundle itself.
- `build_exe.ps1`: a startup crash during the self-test (PyInstaller's error dialog)
  no longer hangs the build; it fails after 120 s and the process is closed.

### Fixed
- `run.sh` is executable (`./run.sh` works), and its venv check no longer
  mis-evaluates `A && B || C` or strips spaces inside the Python path.

## VideoTagWriter [0.2.0] - 2026-11-11 2145 CST

### Added
- **Movie mode**: Title, Director, Cast, Producer, Studio, Release Date, Genre,
  Description, Synopsis, Keywords, Copyright.
- **Music mode** (music videos): Song Title, Artist, Album, Album Artist, Track,
  Composer, Director, Year, Genre, Record Label, Lyrics, Comment, Copyright.
- Every field in both modes is written as an iTunes-style tag plus an XMP alias, so
  MPG/MPEG sidecars keep it. The exceptions are Producer and Album Artist, which have
  no XMP equivalent and are MP4-only.
- **Media type**: Movie, Music and TV Episode now silently record what the video is
  ("Movie", "Music Video", "TV Show"). It goes in the MP4 media-type atom (used by
  Apple TV/iTunes) and in `XMP-dc:Type`.
- **Value-based auto-detect**: a detection rule can be `Group:Tag=Value`, with `|`
  separating alternatives. Movie and Music files, and MPG files with a sidecar, are
  now recognised on load.
- **Track field**: accepts `3`, `3 of 12` or `3/12`. MP4 stores `3 of 12`; XMP stores
  the track number as an integer.

### Changed
- TV Episode is also detected by its media type, which makes TV MPG sidecars detectable.
- Saved configurations from 0.1.0 get the new detection rules automatically, with
  Movie and Music checked before General.

### Notes
- Record Label uses `ItemList:Publisher`: ExifTool 12.60 silently drops
  `ItemList:RecordLabelName` (found in a probe write).
- The "Harry S. Truman Library" creator tag remains specific to Archival Video.

---

## VideoTagWriter [0.1.0] - 2026-11-11 2015 CST

### Added
- **Initial scaffold**, modeled on audio-tag-writer (ATW) v0.7.14a: the same main-window
  classes (Navigation, FileOps, Menu, Theme, Help, Window), the mode/field-spec system
  with aliases, auto-detect, Manage Modes, JSON export/import, View All Tags, Rename,
  recent files/directories, the single-instance guard, ThemeManager themes and zoom.
- **ExifTool metadata engine** (PyExifTool, one persistent `-stay_open` process),
  replacing ATW's Mutagen layer. The backend was chosen after a tool comparison and
  probe test — see `notes/TOOL_COMPARISON_mutagen-vs-ffmpeg-vs-exiftool-video.md`.
- **MP4 / M4V**: metadata written inside the file as iTunes-style `ItemList` atoms
  (shown by players and Windows Explorer) plus XMP aliases (archival schemas).
- **MPG / MPEG**: metadata written to a `<name>.xmp` sidecar, because MPEG Program
  Stream cannot hold descriptive tags. The video file itself is never modified. Fields
  with no XMP tag are greyed out for these files.
- **Three built-in modes**: Archival Video (HSTL profile; default), General, and
  TV Episode.
- **Video panel**: embedded cover art, or a poster frame extracted by ffmpeg on a
  background thread, plus storage status, Play / Show in Folder, Set/Remove Cover Art
  (MP4), and a technical table (container, duration, codecs, resolution, frame rate,
  scan type, audio, bitrates). Data comes from ffprobe when present, else ExifTool.
- **Date handling**: ISO `YYYY` / `YYYY-MM` / `YYYY-MM-DD` input is validated and
  converted per tag. `©day` accepts only a raw year or a full timestamp, so full dates
  are written as local midnight with the UTC offset, and the calendar date never shifts.
- **Integer field validation** (TV season/episode) — ExifTool would otherwise
  silently read `abc` as hex (2748).
- **Tools ▸ Keep Backup on Save** (ExifTool `*_original` files; off by default) and
  **Tools ▸ Tool Locations** (which ExifTool / ffmpeg / ffprobe are in use).
- **Windows EXE build**: `build_exe.ps1` + `video-tag-writer.spec` +
  `generate_version_info.py`. ExifTool is bundled, and ffmpeg/ffprobe can be added with
  `-IncludeFFmpeg`. A test gate runs before the build, and afterwards the built EXE runs
  `--self-test` (shared-module imports, bundled ExifTool, version resource, bundled docs,
  Qt main window). Output: `dist\VTW.exe`, ~41 MB.
- **App icon**: an indigo film reel with film unspooling, and a pencil writing on the
  film, in the Tag Writer family style. It is generated by `tools/gen_icon.py` (with
  `--from-source` for GIMP edits) and embedded in the EXE, with the window/taskbar icon
  set going to `resources/icons/` via the Icon Manager Module. The EXE self-test now
  also checks that the app icon loads.
- Test suite: 51 tests, including end-to-end ExifTool round-trips on ffmpeg-generated
  MP4 and MPG clips (skipped automatically when the tools are absent).

### Changed (relative to ATW)
- **Rename** no longer makes a full-file backup copy before renaming (video files can be
  many GB); `os.rename` within one directory is atomic. Any XMP sidecar is renamed
  along with the video.
- **Manage Modes** keeps aliases, options (date/list/int) and hidden-field `auto_value`
  on OK. ATW's dialog drops every spec key except label, tag, widget and max_chars.
- Saving or switching modes reloads the file **without** re-running auto-detect, so a
  manually chosen mode is not overridden.
