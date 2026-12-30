<div align="center">

# HOMAY · هُمای

### Music, your way · موسیقی، به سبک تو

A premium offline music player for Android, inspired by Persian heritage and built with modern Android architecture.

[![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com)
[![Kotlin](https://img.shields.io/badge/Kotlin-1.9%2B-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white)](https://developer.android.com/jetpack/compose)
[![License](https://img.shields.io/badge/License-MIT-D5AE63?style=for-the-badge)](LICENSE)

[Support on Telegram](https://t.me/MRGhesamr) · [Report Bug](https://github.com/hesamCJ/homay/issues) · [Request Feature](https://github.com/hesamCJ/homay/issues)

</div>

---

## 📖 About

**HOMAY** is a fully offline, privacy-first music player for Android. It is designed for people who own their music library and want a beautiful, fast, and reliable way to enjoy it — without accounts, without ads, and without tracking.

Built from scratch with Jetpack Compose, Media3, and a custom design system inspired by Persian art and architecture.

> **Status:** 🚧 In active development. Not yet released. Follow this repository or [Telegram](https://t.me/mrgshoporg) for the first public beta.

---

## ✨ Features

### 🎵 Core Playback
- **100% offline** — no account, no internet required
- **Background playback** via `MediaSessionService`
- **Lock screen controls** and Bluetooth/headset support
- **Gapless playback** and shuffle/repeat modes
- **Sleep timer** and **playback speed** control

### 📚 Library Management
- **MediaStore scan** for automatic library indexing
- **SAF import** for files and folders outside MediaStore
- **Smart metadata extraction** — title, artist, album, genre, artwork, lyrics
- **Duplicate detection** via content hashing
- **Persian search normalization** (ي→ی, ك→ک, Persian/Arabic digits)
- **Paging 3** for libraries with thousands of songs

### 🎨 HOMAY Aura (Visualizer)
- Waveform, spectrum, bass, circular, and minimal visualizers
- Six visual themes: Persian Geometry, Aurora, Wave, Spectrum, Minimal, Classic
- Real FFT from Media3 `AudioProcessor` chain — **no fake data**
- Capped at 30 fps for battery efficiency

### 💜 Smart Experience
- **HOMAY Mood** — local mood-based recommendations
- **HOMAY Insights** — play statistics, top artists, listening trends
- **Smart playlists** — Recently Added, Most Played, Favorites, and more

### 🎼 Lyrics
- Embedded lyrics from file metadata
- Local `.lrc` file support
- Manual lyrics editing
- Optional **LRCLIB** online lookup (opt-in)

### 🎛 Audio Control
- **System equalizer** integration
- **Bass boost** and **balance** control
- **Presets**: Flat, Bass, Vocal, Classical, Electronic, Persian
- **Audio normalization** where supported

### 🔒 Privacy First
- No mandatory account
- No hidden tracking
- No analytics by default
- All data stays on your device
- Optional online services are clearly explained and opt-in

### 🎨 Design
- **Liquid Glass** surfaces with graceful API < 31 fallback
- **Dynamic artwork-based backgrounds** via Palette API
- **Persian-inspired** custom icons and geometric decorations
- Full **RTL** support (Persian) and **LTR** support (English)
- **Reduced motion** support
- **Edge-to-edge** design

### 🔄 Update Checker
- Automatic check (daily via WorkManager)
- Manual check in Settings → About
- SHA-256 verified downloads
- No silent installs — user confirms via system installer

---

## 🚧 Coming Soon (Not in v1.0)

- **Spotify Import** — currently a UI placeholder (Beta — Not Available). Will be implemented only when a legitimate backend and official Spotify API access are available.
- **ALAC / DSD / APE / AIFF** format support — planned via Media3 FFmpeg extension (increases APK size; LGPL compliance required)
- **Backup & Restore** — JSON export/import of library metadata (playlists, favorites, history)

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| **Language** | Kotlin |
| **UI** | Jetpack Compose |
| **Design** | Material 3 (heavily customized) |
| **Architecture** | Clean Architecture + MVVM |
| **DI** | Hilt |
| **Async** | Coroutines + Flow |
| **Database** | Room |
| **Playback** | AndroidX Media3 (ExoPlayer) |
| **Image Loading** | Coil |
| **Background** | WorkManager + MediaSessionService |
| **Navigation** | Navigation Compose |
| **Serialization** | Kotlin Serialization |
| **Testing** | JUnit, AndroidX Test, Compose UI Testing |

---

## 📱 Requirements

- **Android 8.0 (API 26)** or newer
- **~ MB** free space (APK size)
- No Google Play Services required
- No internet connection required (except for optional LRCLIB lyrics)

---

## 🚀 Download
install and enjoy 

📄 License
Distributed under the MIT License. See LICENSE for details.

Vazirmatn font is licensed under the SIL Open Font License 1.1. See OFL_Vazirmatn.txt.

💜 Support
If HOMAY has been useful to you, consider supporting the developer:

Telegram: @MRGhesamr

GitHub Sponsors: (coming soon)

Every contribution — even a star ⭐ — helps keep HOMAY independent and ad-free.

🙏 Credits
Developer: MRGhesam

Font: Vazirmatn by Saber Rastikerdar

Icons: Material Icons Extended + custom HOMAY icons

Inspiration: Persian art, architecture, and music

<div align="center">
HOMAY — موسیقی، به سبک تو

Made with 💜 in Iran

</div>
