# XPWave

<p align="center">
  <img src="xpwave_logo.png" alt="XPWave Logo" width="128" height="128" />
</p>

**XPWave** is a lightweight, native C99 Win32 desktop music streaming client for **[Navidrome](https://www.navidrome.org/)** (Subsonic API), built specifically for **Windows XP SP3 (32-bit)** and 2006-era hardware (tested for **Intel Core Duo T2250** and **1.5 GB RAM**), featuring a custom GDI interface modeled after **Windows Media Player 11**.

---

## Features

- **Windows Media Player 11 Aesthetic (Pure GDI, No GPU Overhead)**
  - **Now Playing view**: silky blue-cyan aurora wave stage, large album cover with glass reflection, track metadata.
  - **Library view**: classic bright/ice-blue WMP 11 interior with breadcrumb navigation, instant search box, left navigation tree, **stacked CD-case Album Cover Grid** (asynchronous background loading), and virtual sortable track table (`LVS_OWNERDATA`).
  - **Transport bar**: wave-shaped dark chrome bezel, glossy blue Play/Pause orb, vector icons (Shuffle, Repeat, Stop, Prev, Next, Mute), and **draggable Seek & Volume sliders** with live preview.
  - **Mini-Player & System Tray**: always-on-top compact floating bar + Windows XP tray icon menu.
- **Native Windows XP Audio Engine**
  - Direct **`winmm.dll` (`waveOutOpen`)** 16-bit PCM playback (`44100 Hz` / `48000 Hz` auto-fallback) paired with [`miniaudio`](https://github.com/mackron/miniaudio) (`MA_NO_DEVICE_IO` decoder-only mode for MP3, FLAC, WAV).
  - Configurable streaming ring buffer (`256 / 512 / 1024 KB`) + `512 KB` rewindable header lookback cache for progressive HTTP streaming.
  - Optional server-side MP3 transcoding (`Original`, `128`, `192`, `320 kbps`) and `timeOffset` seeking.
- **Subsonic / Navidrome API (`v1.16.1`)**
  - Salted MD5 token authentication (`t = md5(password + salt)`).
  - Supports `ping`, `getAlbumList2`, `getArtists`, `getArtist`, `getAlbum`, `getPlaylists`, `getPlaylist`, `search3`, `stream`, `getCoverArt`, and `scrobble` (Now Playing + automatic submission at 50% or 4 minutes).
- **Low Footprint & Local Caching**
  - **~14–28 MB RAM** during active streaming, **< 3% CPU** on Core Duo T2250.
  - Disk + 48-slot RAM LRU cover art cache (`%APPDATA%\XPWave\covers\`) with automatic size cap (`32 MB`) and TTL pruning (`7 days`), decoded via [`stb_image.h`](https://github.com/nothings/stb).
  - Optional local credential persistence encrypted with Windows XP **DPAPI (`CryptProtectData`)** in `%APPDATA%\XPWave\config.ini`.
- **Bilingual UI (English / Italiano)**
  - Auto-detects Windows XP UI language on first launch; switchable in real time from **Settings / Connessione**.

---

## HTTPS / TLS on Windows XP

Windows XP SP3's built-in SChannel stack only supports up to **TLS 1.0** and fails handshakes against modern HTTPS (TLS 1.2 / 1.3) reverse proxies. XPWave detects `https://` URLs and provides clear guidance:

1. **LAN HTTP (Recommended on trusted local networks)**:  
   Connect directly to your Navidrome instance over HTTP (e.g. `http://192.168.1.10:4533`).
2. **Remote HTTPS via Local Tunnel (`stunnel` / LAN Reverse Proxy)**:  
   Run a local `stunnel` client (or LAN proxy) listening on `http://127.0.0.1:4533` that wraps outbound traffic in TLS 1.2/1.3 toward your remote Navidrome domain.

---

## Project Structure

```text
xpwave/
├── Makefile                 # MinGW-w64 cross-compile Makefile (Windows XP x86)
├── build_tdm.bat            # One-click build script for TDM-GCC (32/64-bit)
├── xpwave.rc                # Embeds icon & XP Common Controls v6 manifest
├── xpwave.manifest          # Windows XP Visual Styles manifest
├── xpwave.ico               # Multi-res 32-bit uncompressed DIB icon (48/32/16px)
├── xpwave_logo.png          # 256x256 project logo
├── include/
│   ├── miniaudio.h          # Single-header audio decoder (v0.11+)
│   └── stb_image.h          # Single-header JPEG/PNG/BMP image decoder
└── src/
    ├── common.h             # XP target defines (_WIN32_WINNT=0x0501), types, UTF-8 helpers
    ├── i18n.h               # English / Italian UI localization table
    ├── md5.h / md5.c        # RFC 1321 MD5 for Subsonic token auth
    ├── json.h / json.c      # Zero-dependency recursive-descent JSON DOM parser
    ├── http_client.h / .c   # Winsock2 HTTP/1.1 client (chunked + progressive streaming)
    ├── subsonic.h / .c      # Subsonic / Navidrome REST API client
    ├── config.h / .c        # INI persistence + Windows XP DPAPI password encryption
    ├── cache.h / .c         # Cover art disk + RAM LRU cache with TTL & fallback art
    ├── audio_player.h / .c  # Streaming ring buffer + miniaudio decoder + WinMM waveOut
    ├── ui_login.h / .c      # Server connection, transcoding, buffer & language dialog
    ├── ui_main.h / .c       # WMP 11 GDI interface, album grid, seek/volume, mini-player
    └── main.c               # WinMain entry point
```
Building from Source
Prerequisites

    Option 1 (Windows): TDM-GCC (tdm64-gcc or tdm-gcc 32-bit)

    Option 2 (Linux / WSL / MSYS2): i686-w64-mingw32-gcc (mingw-w64) + make

Download the two required single-header libraries into include/ (if not already present):
Bash
```
mkdir -p include
curl -L -o include/miniaudio.h https://raw.githubusercontent.com/mackron/miniaudio/master/miniaudio.h
curl -L -o include/stb_image.h https://raw.githubusercontent.com/nothings/stb/master/stb_image.h
```
Build with TDM-GCC (Windows)

Run from the xpwave\ directory:

build_tdm.bat

(Automatically detects TDM64 vs TDM32, adds -m32 and -F pe-i386 when needed, links statically, and sets PE subsystem 5.01 for Windows XP).
Build with MinGW-w64 (Linux / WSL / MSYS2)
Bash

make

Critical linker/compiler flags used for Windows XP SP3 + Core Duo compatibility:

    -march=pentium-m -msse2 -mfpmath=sse (safe for 32-bit Yonah CPUs without SSE4/AVX)

    -D_WIN32_WINNT=0x0501 -DWINVER=0x0501 (strictly targets Windows XP APIs)

    -static -static-libgcc (zero external runtime DLLs required on a clean XP install)

    -Wl,--subsystem,windows:5.01 (marks PE header as XP-compatible)

Configuration & Troubleshooting

    Config file: %APPDATA%\XPWave\config.ini

    Cover cache: %APPDATA%\XPWave\covers\

    Audio diagnostic log: %APPDATA%\XPWave\audio.log

    Live telemetry: Displayed in the library sub-bar (e.g. Play (waveOut 44100Hz) | RX: 420 KB | Buf: 96%).

    M4A / AAC / Opus tracks: miniaudio natively decodes MP3, FLAC, and WAV. If your library contains AAC/M4A or Opus files, keep Transcoding set to MP3 192 kbps (recommended) or 128 kbps in Settings so Navidrome transcodes on the fly.
