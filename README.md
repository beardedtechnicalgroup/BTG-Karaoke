# BTG Karaoke

![Version](https://img.shields.io/badge/version-1.0.1-blue?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Windows%20x64-0078D6?style=flat-square&logo=windows)
![Backend](https://img.shields.io/badge/Rust-Tauri%20v2-orange?style=flat-square&logo=rust)
![Frontend](https://img.shields.io/badge/React%2018-TypeScript-61DAFB?style=flat-square&logo=react)
![Database](https://img.shields.io/badge/SQLite-FTS5-003B57?style=flat-square&logo=sqlite)
![Publisher](https://img.shields.io/badge/Bearded%20Technical%20Group-EST.%202026-1e293b?style=flat-square)

**Dual-screen karaoke hosting suite engineered for fast, zero-friction live shows.**

BTG Karaoke combines a Rust/SQLite FTS5 catalog engine with a dual-deck WebAudio player, real-time tempo-preserving pitch shifting, hardware-free CD+G & video playback, a dedicated Audience Display (**Screen 2**), a zero-app **QR Mobile Songbook**, fair singer rotation algorithms, crowdsourced wishlist tracking, and an atomic batch file renamer (**BTG Karaoke Renamer**).

> Looking for the complete feature inventory? See **[FEATURES.md](FEATURES.md)** for a full itemized breakdown of every implemented capability.

---

## Screenshot Showcase

### Host Command Center — Midnight Pro & Stage Split
Everything a KJ needs on a single high-contrast surface: scaling Player Deck, resizable Host Monitor Preview, Background Music (BGM) with Auto-Fade & Ticker editor, instant SQLite FTS5 Library Search, Singer Rotation queue, and an 8-pad WebAudio Soundboard.

| Midnight Pro (Library Left / Rotation Right) | Stage Split (Rotation Left / Library Right — Emerald Accent) |
| :---: | :---: |
| ![BTG Karaoke Host Command Center — Midnight Pro](Promo/screenshots/01-host-midnight-pro.png) | ![BTG Karaoke Host Command Center — Stage Split](Promo/screenshots/02-host-stage-split.png) |

### Screen 2 — Dedicated Audience Display
Independent audience window (`Closed → Windowed → Fullscreen`, toggled via top bar or `Ctrl+Shift+F1`) displaying synced CD+G lyrics or fullscreen HD video during songs, and custom venue branding, Up Next lineup, Auto-Karaoke countdown, QR code, and scrolling news ticker between songs.

![BTG Karaoke Screen 2 Audience Display](Promo/screenshots/03-screen2-audience.png)

### Zero-App QR Mobile Songbook & Host Controls
Built-in Axum HTTP server (`port 4190`) serves a fast mobile web songbook on local Wi-Fi—or over any cellular network via optional Cloudflare Quick Tunnel (`cloudflared`)—with queue protection, in-place song swapping, 4-hour repeat cooldown, and printable full-page 300 DPI QR posters.

| Mobile Songbook, Cooldown & QR Export Settings | Patron Mobile Songbook Web App |
| :---: | :---: |
| ![Mobile Songbook Settings](Promo/screenshots/04-settings-mobile-qr.png) | ![Mobile Songbook Web App](Promo/screenshots/10-mobile-songbook.png) |

### Singer Profiles, History, Email & Crowdsourced Wishlist
Track every singer's history and saved key shifts, email personal song lists or missing-song shopping lists via persistent SMTP settings, and manage patron-submitted **Songs to Get** with vote tallying.

| Singers Database & Song History | Songs to Get (Crowdsourced Wishlist) |
| :---: | :---: |
| ![Singers Database and History](Promo/screenshots/07-singers-history.png) | ![Songs to Get Wishlist](Promo/screenshots/08-songs-to-get-wishlist.png) |

### Customization, Screen 2 Controls & Smart Library Hygiene
Switch between 5 UI themes, 10 accent colors, and 4 rotation modes, customize every Screen 2 overlay position, lock the booth with **Drunk Lock**, and clean messy catalogs with online **iTunes / MusicBrainz** metadata verification plus the bundled **BTG Karaoke Renamer**.

| Screen 2, Auto-Karaoke & Ticker Settings | Themes, Accent Colors & Rotation Modes |
| :---: | :---: |
| ![Screen 2 and Ticker Settings](Promo/screenshots/05-settings-screen2-ticker.png) | ![Themes and Colors Settings](Promo/screenshots/06-settings-themes-colors.png) |

![Smart Naming Convention Checker & Online Verifier](Promo/screenshots/09-smart-naming.png)

---

## Key Capabilities

- **High-Speed Catalog & Search:** SQLite WAL + `FTS5` prefix search with BM25 relevance ranking, 5,000-track batch scanning, ID3 tag & filename convention parsing, multi-case organization, 2,500-track paging, type-anywhere search, and multi-select batch metadata editing.
- **Dual-Deck Pro Audio & Graphics Engine:**
  - Native `300×216` CD+G subcode decoder (`300 packets/sec`), `.zip` CD+G extraction with HTTP 206 Range seeking, browser-native video playback, and on-the-fly FFmpeg remux/transcoding for `.mkv`/`.mpg`/`.avi`/`.wmv`/`.mov`/`.flv`.
  - Custom real-time stereo **WSOLA + Catmull-Rom** `AudioWorklet` pitch shifter (`-6` to `+6` semitones) that preserves tempo and lyric sync.
  - **CD+G / Video Sync** trim (`0.1s` steps), **MPX** vocal channel isolation (`O` / `L` / `R`), **Mulligan** restart with 3-second Screen 2 celebration overlay, and **0.8s BGM Auto-Fade** ducking.
  - **8-Pad Soundboard** with built-in WebAudio synthesis and per-pad custom audio file overrides.
- **Fair Singer Rotation:** Switch live between **Strict FIFO**, **Round-Robin**, **New Singers First**, and **Fair Rotation**, reorder with drag-and-drop, replace top-10 slot tracks via drag-and-drop, and enforce the **10-Second Sung Rule** before logging to history.
- **Audience Display (Screen 2):** Multi-monitor memory, custom venue background images, 6 configurable Up Next lineup positions, 3 lineup display modes, Auto-Karaoke countdown timer, corner/full-screen QR code, persistent always-on-top QR overlay toggle, and customizable scrolling ticker.
- **Zero-App Mobile Songbook:** Local Wi-Fi or optional Cloudflare Quick Tunnel access with 3 access modes (*Off*, *Read Book Only*, *Read + Request Song*), 1-active-song Queue Protection with live song swapping, 4-hour No Repeats cooldown, patron personal queue & favorites, and missing-song suggestions.
- **Smart Naming & Standalone Renamer:** Automatic naming convention checker (`{artist} - {title} - {id}`), online verification via **iTunes** & **MusicBrainz**, and bundled `karaoke-renamer.exe` (CLI & local GUI) with atomic `.mp3+.cdg` renaming and JSON undo manifests.
- **Booth Security & Persistent Email:** **Drunk Lock** host screen lock (`Ctrl+Shift+F2` emergency unlock), persistent SMTP email delivery for singer lists and Songs to Get, and exit-time wishlist email reminder.

---

## Architecture & Tech Stack

| Layer | Technology | Responsibility |
| :--- | :--- | :--- |
| **Core Library** | Rust (`crates/karaoke-core`) | SQLite WAL + FTS5 database, recursive library scanner (`walkdir`, `id3`, `zip`), naming convention parser, online metadata verifier (`itunes` / `musicbrainz` + Jaro-Winkler), atomic renamer with undo manifests, and Ed25519 licensing engine (`ring`, `winreg`, `zeroize`). |
| **Desktop Host** | Tauri v2 (`apps/host/src-tauri`) | Native multi-window orchestration (`main`, `screen2`, `splash`, `activation`), 50+ IPC commands, embedded Axum HTTP server (`port 4190`) for Mobile Songbook & HTTP 206 media streaming, optional `cloudflared` tunnel lifecycle, PowerShell SMTP mailer, and SHA-512 IIS auto-updater. |
| **Host Frontend** | React 18, TypeScript, Vite 6 | Host Command Center UI, 5 themes / 10 accents, `DualAudioEngine`, custom WSOLA `AudioWorklet`, `CdgPlayer` canvas renderer, `SoundboardEngine`, Screen 2 renderer, and management modals. |
| **Companion Sidecar** | Rust (`apps/renamer`) | Bundled `karaoke-renamer.exe` offering both CLI (`--dry-run`, `--apply`, `--undo`) and standalone browser/Edge app GUI (`http://127.0.0.1:4195`) for verified batch file renaming. |

### Supported Media Formats

| Category | Supported Extensions |
| :--- | :--- |
| **CD+G Pairs** | `.cdg` paired with `.mp3`, `.wav`, `.flac`, `.ogg`, `.m4a`, `.wma` |
| **ZIP Archives** | `.zip` containing a `.cdg` + audio pair (`.mp3`, `.wav`, `.ogg`, `.m4a`) |
| **Video Karaoke** | `.mp4`, `.webm` (native streaming); `.mkv`, `.mpg`, `.mpeg`, `.avi`, `.wmv`, `.mov`, `.flv` (on-the-fly FFmpeg transcoding) |
| **Audio-Only (BGM)** | `.mp3`, `.wav`, `.wma`, `.flac`, `.ogg`, `.m4a` |

---

## Installation (Single-File Installer)

BTG Karaoke ships as a self-contained **Windows x64 per-machine NSIS installer**:

- **Installer:** `BTG-Karaoke-Setup-v1.0.1.exe`
- **Bundled Prerequisites:** Automatically checks and silently installs **Visual C++ 2015–2022 Redistributable (x64)** and **Microsoft Edge WebView2 Runtime** (with bundled offline fallback payloads so venue laptops without internet install cleanly).
- **Bundled Sidecar:** Installs `karaoke-renamer.exe` alongside `BTG Karaoke.exe` so the Daughter Renamer launches directly from the host UI.

### System Requirements

| Component | Minimum | Recommended (Live Shows) |
| :--- | :--- | :--- |
| **OS** | Windows 10 (64-bit / x64) | Windows 10 or Windows 11 (64-bit / x64) |
| **CPU** | Dual-core x64 (2.0 GHz+) | Quad-core x64 (2.5 GHz+) for HD video, CD+G & mobile server |
| **RAM** | 4 GB | 8 GB+ |
| **Display** | 1024 × 700 primary display | 1380 × 860+ Host display + Secondary HDMI/DP TV or Projector (Screen 2) |
| **Storage** | 150 MB for application & SQLite DB | Local SSD/HDD for karaoke & BGM media library |
| **Network** | None required for local offline shows | Local Wi-Fi/LAN for Mobile Songbook; Internet for activation/refresh, metadata lookup, SMTP, auto-updates & optional `cloudflared` tunnel |

---

## Licensing & Auto-Updates

### BTG Ed25519 Offline-Capable Licensing
- **Product ID:** `btg-karaoke`
- **Activation & Deactivation Endpoints:** `https://license.beardedtechnicalgroup.ca/api/activate` and `/api/deactivate`
- **Hardware Binding:** Computes a deterministic 64-character SHA-256 Hardware ID (HWID) from Windows Registry hardware identifiers (`MachineGuid`, `HardwareConfig\LastConfig`, BaseBoard info, and CPU identifiers).
- **Cryptographic Verification:** Verifies signed 30-day leases locally using an embedded Ed25519 public key (split, XOR-masked, and rotated into 4 compile-time shards and zeroized immediately after use). Signature verification runs on exact raw UTF-8 `lease_json` bytes prior to JSON parsing.
- **Offline Operation:** Stores the verified lease at `%APPDATA%\BeardedTechnicalGroup\btg-karaoke\license.dat` for up to **30 days offline**, silently refreshing at startup and every 6 hours while online.
- **Seat Management:** Hosts can inspect lease expiration, manually refresh the 30-day lease, or **Deactivate This PC** from **Settings → Manage License** to free the activation slot for another machine.

### Automatic IIS Release Updates
- **Update Feed:** `https://beardedtechnicalgroup.ca/downloads/Karaoke/latest.yml`
- **Integrity Verification:** Streams the update installer to `%LOCALAPPDATA%\BTGKaraoke\updates\` while verifying **SHA-512** against `latest.yml` before finalizing.
- **Update Cadence:** Automatically checks 8 seconds after launch and every 4 hours in release builds, plus manual **Check for Updates** in **Settings → About**. When ready, an in-app banner offers **Restart & Install**, cleanly closing Screen 2, any active tunnel, and the Renamer before launching the setup executable.

---

## Building from Source & Deployment

### Prerequisites
- [Rust toolchain](https://rustup.rs/) (`stable`, MSVC x64 target) + Windows 10/11 SDK (`rc.exe`)
- [Node.js](https://nodejs.org/) 20+ & npm
- Tauri v2 Windows build prerequisites (Visual Studio C++ Build Tools, WebView2)

### Development Mode

```powershell
# Run Rust workspace tests (DB, Scanner, Renamer, Licensing)
cargo test --workspace

# Start Tauri host app in hot-reload dev mode
cd apps/host
npm install
npm run tauri dev
```

### Production Single-File Installer & IIS Release Deployment

```powershell
# 1. Build karaoke-renamer sidecar, React frontend, Tauri NSIS installer & latest.yml (with SHA-512)
.\scripts\build-installer.ps1

# Output artifacts in target\release\bundle\nsis\:
#   - BTG-Karaoke-Setup-v1.0.1.exe
#   - latest.yml

# 2. Deploy atomically to IIS downloads share (copies web.config & installer BEFORE latest.yml)
.\scripts\deploy-update.ps1
```

---

## Project Structure

```text
Karaoke/
├── Cargo.toml                         # Rust workspace (LTO release profile)
├── README.md                          # Project documentation & embedded User Guide
├── FEATURES.md                        # Complete itemized feature inventory
├── crates/
│   └── karaoke-core/                  # Shared Rust engine
│       └── src/
│           ├── db.rs                  # SQLite WAL + FTS5 schema, rotation algorithms, history, wishlist
│           ├── license.rs             # BTG Ed25519 offline lease & HWID verification
│           ├── naming.rs              # Naming convention parser & issue detector
│           ├── online.rs              # iTunes & MusicBrainz online metadata lookup
│           ├── renamer.rs             # Conflict-checked atomic renamer + JSON undo manifests
│           └── scanner.rs             # Recursive CD+G/ZIP/video/audio scanner + ID3 reader
├── apps/
│   ├── host/                          # Tauri v2 desktop application
│   │   ├── src/
│   │   │   ├── App.tsx                # Host Command Center, Library, Queue, BGM & Soundboard UI
│   │   │   ├── components/            # Screen2, SettingsModal, SingerDbModal, SmartNamingModal,
│   │   │   │                          # WishlistModal, DrunkLock, ActivationWindow, MobileShareModal
│   │   │   └── engine/                # DualAudioEngine, WSOLA pitchShifterWorklet, CdgPlayer, Soundboard
│   │   └── src-tauri/
│   │       ├── tauri.conf.json        # Tauri v2 & offline NSIS bundler config
│   │       ├── nsis/hooks.nsh         # Pre-install VC++ & WebView2 prerequisite hooks
│   │       └── src/
│   │           ├── lib.rs             # Tauri IPC commands, window lifecycle, SMTP, cloudflared tunnel
│   │           ├── server.rs          # Embedded Axum Mobile Songbook & HTTP 206 media server
│   │           └── updater.rs         # IIS latest.yml polling & SHA-512 verified updater
│   └── renamer/                       # Standalone karaoke-renamer CLI & local web GUI sidecar
├── scripts/
│   ├── build-installer.ps1            # End-to-end release build + latest.yml SHA-512 generator
│   ├── deploy-update.ps1              # Atomic IIS release publisher
│   └── iis-updates.web.config         # IIS MIME types (.yml/.blockmap) & no-cache headers
└── Promo/
    └── screenshots/                   # Product screenshots
```

---

## Publisher & License

**BTG Karaoke** — Engineered and published by **Bearded Technical Group** *(EST. 2026)*.  
Proprietary commercial software. Licensed per machine via Bearded Technical Group's Ed25519 activation system. All rights reserved.
