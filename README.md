<img src="assets/icon.png" alt="BTG Karaoke Logo" width="88" align="left" style="margin-right: 18px; border-radius: 16px;" />

# BTG Karaoke

**Dual-Screen Windows Karaoke Host Suite with Instant Search, CD+G & Video Playback, Key Shift, Singer Rotation & Zero-App QR Mobile Songbook.**

[![Platform](https://img.shields.io/badge/Platform-v1.0%20%E2%80%A2%20Windows%2010/11-0ea5e9?style=for-the-badge)](#system-requirements)
[![License Model](https://img.shields.io/badge/License-Perpetual%20%28Zero%20Subscription%29-10b981?style=for-the-badge)](https://beardedtechnicalgroup.ca/apps/btg-showqueue-pro.html)
[![Price](https://img.shields.io/badge/Price-%24199.99%20one-time-6366f1?style=for-the-badge)](https://buy.stripe.com/aFa14ofh33ykbM5cCj5EY02)
[![Official Site](https://img.shields.io/badge/Website-beardedtechnicalgroup.ca-0284c7?style=for-the-badge)](https://beardedtechnicalgroup.ca/apps/btg-showqueue-pro.html)

<br clear="left"/>

---

## Quick Links

- **Official Product Page & Technical Specs:** [https://beardedtechnicalgroup.ca/apps/btg-showqueue-pro.html](https://beardedtechnicalgroup.ca/apps/btg-showqueue-pro.html)
- **Instant License Purchase (2 Seats Included):** [Buy BTG Karaoke License ($199.99 one-time)](https://buy.stripe.com/aFa14ofh33ykbM5cCj5EY02)
- **Browse Full BTG Software Catalog & Customer Reviews:** [https://beardedtechnicalgroup.ca/apps.html](https://beardedtechnicalgroup.ca/apps.html)

---

![BTG Karaoke Main Interface](screenshots/screenshot-01.png)


## Overview

Set yourself above the rest with this Karaoke software. BTG Karaoke is a dual-screen karaoke host suite designed for fast live shows. It combines instant full-library search, CD+G and video playback, key shifting, dual-display lyrics & QR songbook requests, singer rotation management, background music with auto-fade, and a built-in file renamer.

If you’re looking for a fast, self-contained karaoke hosting suite for live shows, bars, or private events, here is
how BTG Karaoke (v1.0.0) by Bearded Technical Group works from setup to showtime—and why it’s built to replace  clunky, multi-app setups.
### ### 1. Zero-Subscription, All-in-One Architecture

BTG Karaoke runs locally on Windows (x64) with an embedded SQLite database and a built-in web server. There are no  cloud subscriptions, no external database servers, and no internet requirement to run a show. Everything installs  from a single Windows installer that automatically handles the WebView2 and Visual C++ 2015–2022 runtime  prerequisites.

### ### 2. Instant Library Management & Broad Format Support

Organize by "Cases": Group your catalog into separate books (Main Book, Holiday, 80s, or dedicated BGM background  music cases).
- • Fast Incremental Scanning: Point it at your folders and it indexes your tracks in seconds. Rescanning skips files already in the database and only imports new additions.
- • Plays Virtually Everything:
- • CD+G Pairs: .cdg + .mp3, .wav, .flac, .ogg, .m4a, .wma
- • ZIP Archives: .zip containing .cdg + audio
- • Video Karaoke: .mp4, .mkv, .avi, .mov, .wmv, .webm, .mpg, .mpeg, .flv
- • Audio-Only (BGM): .mp3, .wav, .wma, .flac, .ogg, .m4a
- • Instant Search: Filter across artist, title, disc ID, or filename across pages of 2,500 tracks.

### ### 3. The Host Command Center & Live Audio Engine

Everything you touch during a show lives on one customizable screen (screenshot):
- • Player Deck: Drag-and-drop any song onto the deck, double-click to queue, or click Play. Includes a >25%
remaining safety confirmation if you accidentally try to switch tracks mid-song.
- • Key Shift (- / +): Adjust pitch in semitone steps on the fly.
- • CD+G Sync (- / +): Nudge lyrics forward or backward in 0.1s steps if a track's graphics drift from the audio.
- • MPX (O / L / R): Toggle multiplex vocal channels (Off, Left, Right) for multiplex karaoke tracks.
- • Mulligan Button: Resets the active song to 00:00, pauses it ready to restart, and flashes a 3-second "MULLIGAN!"  celebration on the audience screen.
- • Background Music (BGM) with Auto-Fade: Plays music from your BGM case between singers and automatically ducks the volume over a smooth 0.8s ramp when a karaoke track starts.
- • 8-Pad Zero-Latency Soundboard: Built-in Clapping, Cheer + Clap, Air Horn, Drum Roll, Fanfare, Rimshot, Stage Bell, and Sad Trombone—or load your own custom clips (up to 5 seconds each).

### ### 4. Smart Singer Rotation & Fairness

Switch between 4 rotation modes anytime from the queue header (screenshot):
- • Strict FIFO: First-in, first-out.
- • Round-Robin: Interleaves singers by round (everyone's 1st song, then everyone's 2nd, etc.).
- • New Singers First: First-time singers tonight jump ahead of returning singers.
- • Fair Rotation: Prioritizes singers with the fewest songs sung tonight.

### ### 5. Dedicated Audience Display (Screen 2)

Connect a TV or projector and toggle Screen 2 (Ctrl+Shift+F1) between Closed → Windowed → Fullscreen (screenshot):
- • During Songs: Fullscreen synced CD+G lyrics or HD video.
- • Between Songs: Displays your custom Venue Background Image, the Up Next singer lineup (6 configurable positions), a QR Code for mobile requests, and a customizable Scrolling Ticker.

### ### 6. Zero-App Mobile Songbook & QR Requests
Your patrons don't need to download an app. They scan the QR code on Screen 2 (or on a printed table tent exported right from Settings) to open the Mobile Songbook in their phone's browser (screenshot):
- • 3 Control Modes: Off (Private), Read Book Only, or Read + Request Song.
- • Queue Protection: Patrons can only hold 1 active song in the queue at a time, and they can Swap their song anytime without losing their spot.
- • No Repeats (4-Hour Cooldown): Optionally greys out and blocks songs already sung in the last 4 hours.
- • Local Wi-Fi or Public Tunnel: Works on your venue's local Wi-Fi out of the box, with an optional cloudflared Public Tunnel if patrons are on cellular data.

### ### 7. Singer Profiles, Wishlists & Booth Security
- • Singers & History Database (screenshot): Tracks each singer's song history, key shifts, notes, and times_up count. Configure your SMTP email once to email singers their personal song lists.
- • Songs to Get (screenshot): Patrons can request songs missing from your book; requests are tallied by vote count so you know what to buy next, and you can email the list to yourself in one click.
- • Drunk Lock & Custom Themes: Lock the host interface with a password whenever you step away from the booth, and choose from 5 UI Themes (Midnight Pro, Stage Split, Club Compact, High Contrast Dark, High Contrast Light) and 10 Accent Colors.

### ### 8. Built-In Library Cleanup (Smart Naming & BTG Karaoke Renamer)
Messy filenames are flagged during scans so you can fix artist/title/disc ID metadata inside Smart Naming
(screenshot) with online lookup (iTunes / MusicBrainz), or launch the included BTG Karaoke Renamer (karaoke-renamer.exe) to batch-rename verified files on disk with full JSON undo manifests.

---

## License Entitlements

- **2-System Hardware-Locked License**
- **Offline Key Retention Included**
- **Free Minor Version Updates**

- **Instant Delivery:** Upon purchase confirmation, your installer download link and unique license key are delivered automatically via email.
- **Offline-First Activation:** Cryptographically signed Ed25519 local lease files let you run in air-gapped venues, barns, shops, or live events without mandatory cloud check-ins.

---

## System Requirements

### ### System Requirements Summary   • OS: Windows 10 or Windows 11 (64-bit / x64)   • CPU / RAM: Dual-core x64, 4 GB RAM minimum (Quad-core x64, 8 GB+ RAM recommended for HD video + live mobile   server)   • Display: 1024×700 minimum (1380×860+ Host display + secondary HDMI/DisplayPort TV or projector recommended)   • Storage: ~100 MB for the app & SQLite database, plus space for your local media library  • Network: Optional (Local Wi-Fi for Mobile Songbook; Internet for Online Metadata Verification, SMTP Email, and optional cloudflared Public Tunnel)

---

## Screenshot Gallery

### Screenshot 2
![BTG Karaoke Screenshot 2](screenshots/screenshot-02.png)

### Screenshot 3
![BTG Karaoke Screenshot 3](screenshots/screenshot-03.png)

### Screenshot 4
![BTG Karaoke Screenshot 4](screenshots/screenshot-04.png)

### Screenshot 5
![BTG Karaoke Screenshot 5](screenshots/screenshot-05.png)

### Screenshot 6
![BTG Karaoke Screenshot 6](screenshots/screenshot-06.png)

### Screenshot 7
![BTG Karaoke Screenshot 7](screenshots/screenshot-07.png)

### Screenshot 8
![BTG Karaoke Screenshot 8](screenshots/screenshot-08.png)

### Screenshot 9
![BTG Karaoke Screenshot 9](screenshots/screenshot-09.png)

### Screenshot 10
![BTG Karaoke Screenshot 10](screenshots/screenshot-10.png)

### Screenshot 11
![BTG Karaoke Screenshot 11](screenshots/screenshot-11.png)

---

## Support, Feedback & Custom Engineering

Developed and supported by **Bearded Technical Group**.
- **Website:** [https://beardedtechnicalgroup.ca](https://beardedtechnicalgroup.ca)
- **Software Catalog & Reviews:** [https://beardedtechnicalgroup.ca/apps.html](https://beardedtechnicalgroup.ca/apps.html)
- **Issues & Feature Requests:** Open an issue in this repository or leave a review directly on our [Apps Portal](https://beardedtechnicalgroup.ca/apps.html).
