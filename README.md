<div align="center">

<img src="./images/icon.png" alt="Black Hole Player Icon" width="96">

# Black Hole Player

**A spatial music player with kinetic synced lyrics, offline IndexedDB vaults, and ultra-lightweight native apps for Windows, Android, iOS, and Web.**

[![Website](https://img.shields.io/badge/Website-blackholeplayer.netlify.app-ff453a?style=for-the-badge&labelColor=09070a)](https://blackholeplayer.netlify.app/)
[![Windows](https://img.shields.io/badge/Windows-v1.3.2_EXE-f5f5f7?style=for-the-badge&labelColor=09070a)](https://blackholeplayer.netlify.app/downloads/BlackHolePlayer-Setup.exe)
[![Android](https://img.shields.io/badge/Android-v1.4.4_APK-34d399?style=for-the-badge&labelColor=09070a)](https://blackholeplayer.netlify.app/downloads/BlackHolePlayer-arm64.apk)
[![iOS](https://img.shields.io/badge/iOS-v1.0.0_IPA_%2B_PWA-60a5fa?style=for-the-badge&labelColor=09070a)](https://blackholeplayer.netlify.app/downloads/BlackHolePlayer-iOS.ipa)

[Download Now](https://blackholeplayer.netlify.app/#download) · [Launch Web / iOS PWA](https://blackholeplayer.netlify.app/app/) · [SideStore / AltStore Source](https://blackholeplayer.netlify.app/altstore.json) · [Screenshots](#screenshots)

<br>

<img src="./images/website-hero.png" alt="Black Hole Player official website and spatial music player" width="100%">

</div>

---

## Official Downloads

All official builds connect to the live edge backend so lyrics, search, playlists, and visual upgrades stay current automatically.

| Platform | Version | Architecture / Format | Direct Download |
| :--- | :--- | :--- | :--- |
| **Windows Installer** | `v1.3.2` | 64-bit NSIS Setup (`.exe`, Rust host) | [BlackHolePlayer-Setup.exe](https://blackholeplayer.netlify.app/downloads/BlackHolePlayer-Setup.exe) |
| **Windows Portable** | `v1.3.2` | Standalone Portable (`.exe`) | [BlackHolePlayer-Portable.exe](https://blackholeplayer.netlify.app/downloads/BlackHolePlayer-Portable.exe) |
| **Android (Modern Phones)** | `v1.4.4` | `arm64-v8a` Signed APK (`15.6 MB`) | [BlackHolePlayer-arm64.apk](https://blackholeplayer.netlify.app/downloads/BlackHolePlayer-arm64.apk) |
| **Android (Older 32-bit)** | `v1.4.4` | `armeabi-v7a` Signed APK (`14.3 MB`) | [BlackHolePlayer-armv7.apk](https://blackholeplayer.netlify.app/downloads/BlackHolePlayer-armv7.apk) |
| **iOS (SideStore / AltStore)** | `v1.0.0` | Unsigned `.ipa` (`1.28 MB`) | [BlackHolePlayer-iOS.ipa](https://blackholeplayer.netlify.app/downloads/BlackHolePlayer-iOS.ipa) |
| **iPhone Safari PWA & Web** | Live | Zero-install Progressive Web App | [blackholeplayer.netlify.app/app/](https://blackholeplayer.netlify.app/app/) |

> **iPhone AltStore / SideStore Repo URL:**
> ```text
> https://blackholeplayer.netlify.app/altstore.json
> ```

---

## Screenshots

| Spatial Stage & Lyric Typography | Smart Synced Lyrics & Presets |
| :---: | :---: |
| <img src="./images/stage-showcase.jpg" alt="Black Hole Player stage with floating Liquid Glass controls and kinetic lyrics" width="100%"> | <img src="./images/website-lyrics.png" alt="Smart synced lyrics and customizable typography fonts" width="100%"> |

| Liquid Glass Invite & Access Request | Multi-Platform Download Center |
| :---: | :---: |
| <img src="./images/login-liquid-glass.png" alt="Liquid Glass access screen with invite code and access request form" width="100%"> | <img src="./images/website-downloads.png" alt="Black Hole Player downloads page for Windows, Android, and iOS" width="100%"> |

---

## Key Features

- **3 Spatial Stages + Party Mode**: Switch between *Classic*, *Cinematic*, and *Stage* views, or trigger *Party* physics mode. Built-in hardware profiling automatically scales visual density cleanly on 2 GB–4 GB RAM Android phones without dropping desktop fidelity.
- **Kinetic Synced Lyrics**: Duration-matched line and word timing with custom fonts, clean explicit/shout markers, and editable shared LRC sync.
- **Offline Audio Vault**: Save individual tracks or entire imported playlists offline in your browser vault with zero network playback lag.
- **Lightweight Rust Native Shells**: Windows runs with a `~13.1 MB` native Rust host instead of bloated wrappers; Android ships split `arm64-v8a` / `armeabi-v7a` binaries with R8 shrinking and native libraries; iOS bundles a compiled static core for responsive `WKWebView` playback.
- **Protected Access & Device Binding**: Hardware-bound Ed25519 keys protect API leases. Request an invite code straight inside the Liquid Glass login screen if you are new.

<div align="center">
  <img src="./images/ram-comparison.png" alt="Memory usage benchmark showing Black Hole Player native Rust footprint" width="85%">
</div>

---

## Quick Install Guides

### iPhone / iPad (Option A — No Computer Needed, Safari PWA)
1. Open [blackholeplayer.netlify.app/app/](https://blackholeplayer.netlify.app/app/) in **Safari**.
2. Tap **Share** (`□↑`) → **Add to Home Screen**.
3. Open **Black Hole** from your home screen and enter your invite code (or tap **Request Invite Code**).

### iPhone / iPad (Option B — Native `.ipa` via SideStore or AltStore)
1. Open SideStore or AltStore → **Sources** → tap **`+`** and add `https://blackholeplayer.netlify.app/altstore.json` (or open [`BlackHolePlayer-iOS.ipa`](https://blackholeplayer.netlify.app/downloads/BlackHolePlayer-iOS.ipa) directly).
2. Install **Black Hole Player** (`iOS 15.0+`).

### Android (`v1.4.4`)
1. Download the `arm64-v8a` APK (most phones built since 2018) or `armeabi-v7a` APK (older 32-bit devices).
2. Allow installing from your browser/files app when prompted, open **Black Hole Player**, and sign in with your code or request access.

### Windows (`v1.3.2`)
1. Run `BlackHolePlayer-Setup.exe` (with automatic silent updates) or `BlackHolePlayer-Portable.exe`.
2. If Windows SmartScreen asks for confirmation on first launch, choose **More info → Run anyway**.

---

*This public repository hosts release links, screenshots, and installation guides for Black Hole Player. Application source code and backend infrastructure remain private.*
