# BTG Karaoke — Complete Feature List

**Version 1.0.1** · **Bearded Technical Group (EST. 2026)**

Every feature listed below is implemented directly in the BTG Karaoke Rust/Tauri/React codebase.

---

## 1. Media Library, Scanning & Catalog Management
- **SQLite WAL + FTS5 Catalog Engine** stored locally at `%LOCALAPPDATA%\BTGKaraoke\karaoke.db` with full-text prefix indexing (`unicode61 remove_diacritics 2`) and BM25 relevance ranking across artist, title, disc ID, genre, and filename.
- **Multi-Case Organization** with built-in *Karaoke Songs* and *Background Music* cases plus custom user-created cases and a case selector filter showing live track counts.
- **High-Speed Recursive Folder Scanner** (`WalkDir` with symlink following) importing tracks in 5,000-row SQLite transactions with live directory-by-directory progress updates in the host status bar.
- **Incremental Rescanning** that automatically skips files already indexed in the database and imports only newly added tracks.
- **Broad Media Format Support:**
  - Paired CD+G tracks (`.cdg` + `.mp3`, `.wav`, `.flac`, `.ogg`, `.m4a`, `.wma`).
  - Compressed `.zip` archives containing a `.cdg` + audio pair (verified during scan and streamed directly from memory without extracting to disk).
  - Video karaoke containers (`.mp4`, `.webm`, `.mkv`, `.mpg`, `.mpeg`, `.avi`, `.wmv`, `.mov`, `.flv`).
  - Audio-only tracks for Background Music (`.mp3`, `.wav`, `.wma`, `.flac`, `.ogg`, `.m4a`).
- **Automatic Metadata Extraction** reading ID3 tags from `.mp3` files and falling back to intelligent filename convention parsing (`Artist - Title - DiscID`, `DiscID - Artist - Title`, `Artist - Title`).
- **Type-Anywhere Search** where typing any printable character automatically focuses and populates the search bar (while respecting modals, inputs, and modifier shortcuts), with a 20-second inactivity auto-clear and a quick-clear button.
- **Scalable Paging & Search Caps** supporting 2,500-track paginated browsing (`Prev 2,500` / `Next 2,500`) and up to 1,500 instant FTS5 search hits.
- **Customizable Library Grid:**
  - `Shift+Click` column sorting (`Type`, `Artist`, `Title`, `Disc ID`, `Genre`, `Filename`) using natural numeric collation.
  - Drag-resizable column widths and toggleable column visibility (via header or row right-click menu), persisted in SQLite.
  - Drag-resizable split pane between Library and Singer Rotation, persisted in SQLite.
- **Multi-Select & Batch Catalog Operations:**
  - `Ctrl+Click` and `Shift+Click` range selection on library rows.
  - Right-click context menu supporting single or batch **Swap Artist ↔ Title**, **Swap Artist ↔ Disc ID**, and **Swap Title ↔ Disc ID**.
  - Inline **Edit Entry** modal for Artist, Title, Disc ID, and Genre.
  - One-click single or batch **Approve for Renamer** tagging.
  - **Remove from Library** (database only) or **Delete from Hard Drive** (with security confirmation listing exact audio and paired `.cdg` file paths).
  - **Wipe Library** in Settings Danger Zone protected by typing `WIPE` (clears database tracks and queue without touching media files on disk).

---

## 2. Dual-Deck Audio Engine, Playback & Graphics
- **Custom CD+G Subcode Decoder & Renderer (`CdgPlayer`)** decoding 24-byte CD+G packets at 300 packets/second (`300×216` pixel grid) supporting memory preset, border preset, 16-color low/high palettes, tile block, tile block XOR, scroll preset, and scroll copy instructions.
- **HTTP 206 Partial Content Range Streaming** for local audio, video, and in-memory `.zip` audio extraction so seeking and scrubbing remain instant and accurate.
- **On-the-Fly Non-Native Video Transcoding** invoking `ffmpeg` (`libx264 ultrafast zerolatency` + `aac` fragmented MP4) automatically for `.mkv`, `.mpg`, `.mpeg`, `.avi`, `.wmv`, `.mov`, and `.flv` tracks.
- **Real-Time Tempo-Preserving Key Shift (`AudioWorklet`)** using a custom stereo WSOLA (Waveform Similarity Overlap-Add) + 4-point Catmull-Rom cubic resampler (`btg-pitch-shifter`) with smooth wet/dry crossfading:
  - Host controls from `-6` to `+6` semitones (engine supports `-12` to `+12`), preserving exact `1.0x` playback rate and CD+G/video sync.
  - Right-click the key indicator to reset immediately to `0`.
  - Automatically saves key shifts to the active queue item and restores preferred keys when re-queuing from Singer Profiles.
- **Lyric / Graphics Sync Trim** in `0.1s` steps (`-` / `+`) synchronized across Host Preview and Screen 2.
- **Multiplex (MPX) Vocal Channel Toggle** (`O` stereo, `L` left channel routed to both speakers, `R` right channel routed to both speakers) via WebAudio channel splitter/merger graph.
- **Responsive Scaling Player Deck & Resizable Host Monitor Preview** with drag handles on the preview's left and bottom edges (dimensions persisted) and dynamic `ResizeObserver` scaling of deck typography, scrubber, and buttons.
- **Drag-and-Drop Deck Loading** (loads paused; prompts for confirmation if a track is already playing).
- **Mulligan Button** resetting the current song to `00:00` paused and triggering a flashy 3-second animated **"MULLIGAN! Take it from the top!"** celebration overlay on Screen 2.
- **Smart "Load Next Singer" Safety Guard** prompting for confirmation if more than 25% of the current track remains unplayed.
- **Persistent Playback Volume Slider & Mute Toggle** remembering last non-zero volume across restarts.
- **10-Second Sung Rule** ensuring songs are only logged to Played History and counted toward a singer's `Times Up` if played in the deck for more than 10 seconds.

---

## 3. Background Music (BGM) & 8-Pad Soundboard
- **Integrated Background Music Deck** playing from the dedicated *Background Music* case with Play/Pause, Next, persistent **Shuffle** toggle, and option to show/hide the BGM box in Settings.
- **Smooth 0.8-Second BGM Auto-Fade Ducking** automatically lowering BGM gain to 12% when karaoke playback starts and ramping smoothly back up when paused, stopped, or ended (toggleable and persisted).
- **Live Screen 2 Ticker Editor** embedded directly in the BGM panel for quick mid-show venue announcements.
- **Zero-Latency 8-Pad WebAudio Soundboard:**
  - Built-in synthesized stage effects: **Clapping**, **Cheer + Clap**, **Air Horn**, **Drum Roll**, **Fanfare**, **Rimshot**, **Stage Bell**, and **Sad Trombone**.
  - Right-click any pad to assign a custom audio file (`.mp3`, `.wav`, `.ogg`, `.m4a`, `.flac`, `.aac`; automatically capped at 5 seconds max duration) or reset to the built-in default.
  - Right-click the Soundboard titlebar for a persistent master Soundboard Volume slider (`0–100%`).

---

## 4. Singer Rotation & Queue Management
- **Four Live Rotation Modes** switchable anytime from the Singer Rotation header or Settings:
  - **Strict FIFO:** First-in, first-out submission order.
  - **Round-Robin:** Interleaves singers round by round (everyone's 1st song, then 2nd, etc.).
  - **New Singers First:** First-time singers tonight (12-hour window) jump ahead of returning singers.
  - **Fair Rotation:** Prioritizes singers with the fewest songs sung tonight (12-hour window).
- **Drag-and-Drop Queue Interactions:**
  - Reorder waiting singers directly with a glowing insertion indicator line.
  - Drag a track from the Library onto the Rotation panel to enqueue a singer.
  - Drag a track from the Library directly onto any **top-10** queued singer card to swap their assigned song in place.
- **Rotation Context Menu** for **Move to Top**, **Bump Singer (Down 1)**, and **Remove Singer**.
- **Mobile Request Badges (`[MOBILE]`)** visually distinguishing patron phone submissions from host-entered tracks.
- **Crash-Safe Queue Recovery** automatically returning any orphaned `playing` items to `waiting` on database open so singers are never locked out.

---

## 5. Screen 2 — Dedicated Audience Display
- **3-State Display Cycle** (`Closed → Windowed → Fullscreen → Closed`) triggered via the top-bar **Screen 2** button or `Ctrl+Shift+F1`.
- **Multi-Monitor Memory** automatically targeting Display 2 by default and remembering the last monitor where Screen 2 was positioned.
- **Low-Overhead Synchronization** separating static state updates (`screen2-sync`) from throttled ~15Hz playback ticks (`screen2-time`) to keep host and audience lyrics tightly synced with minimal IPC overhead.
- **Fullscreen Lyric & Video Presentation** rendering crisp CD+G canvas frames or muted HD video (audio stays anchored to the host deck).
- **Idle / Between-Songs Show Screen:**
  - Custom venue background image (`PNG`, `JPG`, `JPEG`, `WebP`, `GIF`, `BMP`) with readability scrim overlay.
  - **Up Next Lineup** displaying up to 5 upcoming singers in **Singer + Song Title/Artist**, **Just Singer Name**, or **Don't Show** modes across 6 screen placements (**Top Left**, **Top Center**, **Top Right**, **Left**, **Center**, **Right**).
  - **Auto-Karaoke Countdown** automatically starting the next queued singer after a configurable `3–300s` wait, with optional timer reset when a new singer joins the queue.
  - **Audience QR Code Overlay** configurable to any corner, **Full Screen** (when the Up Next list is hidden), or hidden—plus a one-click top-bar **QR On** toggle to keep a persistent bottom-left QR code visible even over active lyrics.
  - **Bottom Scrolling News Ticker** displaying `NOW SINGING: <Singer>` alongside custom venue text (toggleable on/off).

---

## 6. Mobile Songbook & QR Remote Requests
- **Zero-App Embedded Web Server** (`axum` on `0.0.0.0:4190`) serving a responsive dark-mode mobile songbook directly from the host PC.
- **Three Host Access Modes:** *Off (Private)*, *Read Book Only*, and *Read + Request Song*.
- **Catalog Deduplication** grouping duplicate versions of the same `(artist, title)` into clean single entries for mobile patrons.
- **Queue Protection & In-Place Swapping:** Enforces 1 active song per singer (tracked by both singer name and persistent browser token) while allowing patrons to **Swap** their queued song anytime before it plays without losing their place in line.
- **No Repeats (4-Hour Cooldown):** Optional toggle that greys out and blocks mobile requests or swaps for any song sung within the last 4 hours.
- **Patron Mobile Features:** Instant search, **My List** reorderable personal queue (`localStorage`), **Favorites** (`★`), live active-position banner, and a **"Request a song not in book"** suggestion form.
- **Optional Cloudflare Quick Tunnel (`cloudflared`):** One-click toggle to generate a public `trycloudflare.com` HTTPS URL so guests on cellular data / 5G can browse and request without joining venue Wi-Fi—while explicitly blocking raw `/media/*` file downloads over proxied Cloudflare headers.
- **Printable 300 DPI QR Poster Export** generating a full-page `8.5" × 11"` (`2550 × 3300 px`) JPEG flyer containing the QR code and songbook URL.

---

## 7. Singers Database, History, Wishlist & SMTP Email
- **Singers & History Manager (`SingerDbModal`):**
  - Alphabetical singer directory with instant search filter and `Ctrl`/`Shift` multi-select.
  - Tracks `Times Up` count, notes, inline auto-saving email address, and each singer's complete song history with disc ID, date, and key shift.
  - **One-Click Re-Queue** re-adding any historical song to the rotation with the singer's saved key shift automatically applied.
  - **Reset Queue / Unlock Mobile** clearing any stuck waiting/playing slots for selected singer(s).
  - **Played History Tab** showing the last 250 sung tracks with artist, title, disc ID, filename, key shift, and timestamp, plus delete-entry and confirmed **Clear History** actions.
- **Songs to Get (Crowdsourced Wishlist):**
  - Captures missing-song suggestions from both the Mobile Songbook and the Host (`Shift+Click` top bar button for instant quick-add, or `+ Add Song` inside the modal).
  - Automatically deduplicates open suggestions by `(artist, title)` and increments the **Votes** counter.
  - Host workflow to **Approve**, **Deny**, or **Remove** wishlist entries.
  - **Close-App Wishlist Reminder** prompting the host to email open song suggestions before exiting the application.
- **Persistent SMTP Email Integration** storing SMTP host, port, username/from-email, password/app-password, and SSL/TLS setting in SQLite to send formatted **Singer Song Lists** (single or multi-selected) and **Songs to Get** shopping lists directly from Windows.

---

## 8. Smart Naming Checker & Standalone Daughter Renamer
- **Smart Naming Convention Checker (`SmartNamingModal`):**
  - Audits tracks against `{artist} - {title} - {id}`, flagging missing artist/title/disc ID, underscores, filename mismatches, and filler phrases (*"In The Style Of"*, *"Karaoke Version"*, *"Instrumental"*).
  - **Online Metadata Verification** querying the **iTunes Search API** and **MusicBrainz API** and ranking candidate matches via Jaro-Winkler similarity confidence scores.
  - **Host Approval Gate:** Only tracks explicitly marked **Verify & Approve** become eligible for disk renaming.
- **Bundled BTG Karaoke Renamer (`karaoke-renamer.exe`):**
  - Launches directly from the Host app (and terminates automatically when the Host app closes) or runs standalone via CLI (`--db`, `--pattern`, `--dry-run`, `--apply`, `--undo`, `--gui`).
  - Built-in local web GUI (`http://127.0.0.1:4195`, opened in Microsoft Edge app mode) with dry-run preview table and conflict detection (duplicate targets or existing destination files).
  - **Atomic Paired Renaming** moving `.mp3` + `.cdg` pairs together (automatically rolling back the primary file if the paired `.cdg` rename fails), `.zip` archives, and video files while updating SQLite paths in sync.
  - **Full Batch Undo** saving timestamped `rename_undo_YYYYMMDD_HHMMSS.json` manifests to `%LOCALAPPDATA%\BTGKaraoke\rename_manifests\` for one-click rollback.

---

## 9. Themes, Accessibility, Security & Lifecycle
- **5 Built-In UI Themes:** *Midnight Pro*, *Stage Split* (swaps Rotation Left / Library Right), *Club Compact* (dense rows), *High Contrast Dark*, and *High Contrast Light*.
- **10 Accent Color Schemes:** *Electric Blue*, *Neon Cyan*, *Emerald*, *Amber Gold*, *Crimson Red*, *Royal Purple*, *Hot Pink*, *Sunset Orange*, *Lime Punch*, and *Silver Slate*.
- **Drunk Lock (Host Screen Lock):** Password-protected full-screen booth lock (prompts to create a password if none is set) with `Ctrl+Shift+F2` emergency unlock.
- **Draggable Settings Modal** and embedded **User Guide (README)** viewer under **Settings → About**.
- **Persistent Window State** saving and restoring main window dimensions, monitor position, and maximized state across restarts.
- **Branded Startup Splash Screen** (3-second borderless transparent splash on primary monitor for activated installs).

---

## 10. Licensing, Installer & Auto-Updates
- **BTG Ed25519 Offline Licensing (`btg-karaoke`):**
  - Activation & deactivation via `https://license.beardedtechnicalgroup.ca/api/activate` and `/api/deactivate`.
  - Compile-time sharded & XOR-masked Ed25519 public key (zeroized in memory after verification) validating exact raw `lease_json` UTF-8 bytes.
  - 64-char SHA-256 Windows Registry HWID binding and 30-day offline lease stored at `%APPDATA%\BeardedTechnicalGroup\btg-karaoke\license.dat`.
  - Runtime `LicenseGuard` with process-nonce SHA-256 integrity sealing gating core host actions and mobile server endpoints.
  - Silent startup + 6-hour periodic online lease refresh with immediate remote revocation enforcement (deletes local lease, stops playback, closes Screen 2, and opens Activation window).
  - In-app **Manage License** tab with masked/revealable key display, HWID copy button, expiration countdown, manual 30-day lease refresh, and **Deactivate This PC**.
- **IIS Generic Auto-Updater:**
  - Polls `https://beardedtechnicalgroup.ca/downloads/Karaoke/latest.yml` 8 seconds after startup and every 4 hours (plus manual check in **Settings → About**).
  - Streams installer updates with live percentage progress banner and verifies **SHA-512** checksums before finalizing.
  - One-click **Restart & Install** safely shuts down Screen 2, Cloudflare tunnel, and Renamer before launching the verified NSIS installer.
- **Offline-Ready Single-File NSIS Installer:** Per-machine x64 installer bundling `karaoke-renamer.exe`, offline WebView2 Runtime, and Visual C++ 2015–2022 x64 Redistributable with automatic pre-install process cleanup and icon cache refresh.
