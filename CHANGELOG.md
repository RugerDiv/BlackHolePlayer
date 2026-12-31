# Changelog

## 2027-01-01

### Windows 1.3.28 and Linux 1.3.28

- Theme Store: 11 new themes with moving previews, unlocked with credits. Themes that were free stay free.
- Nine more lyric themes for computers are coming soon. Watch their previews in the store: Highlighted Text, Orange on Purple, Heart Letters, Big Word Stage, Line Hand-over, Word Wheel, Blue Poster, Packed Words and Mix.
- Crimson Type, Orbit, Redshift, Slate and CD Stack.
- Lyrics language: pronunciation in Latin letters and translation in 21 languages. Download a language once and it works offline.
- New glass styles.
- Get a key with the Telegram button and the app signs you in.
- Windows: drag the notch to the top or a side of the screen.

## 2026-12-26

### Windows 1.3.27, Linux 1.3.27, Android 1.4.8 & iOS 1.1.5
- Windows 1.3.27: removed background scheduled updater tasks; persistent `MachineGuid` device ID so reinstalls match the same slot; Ed25519-signed updates.
- Linux 1.3.27: added AppImage auto-updater (SHA-256 verified), `/etc/machine-id` persistent device ID on reinstall, and tested `.deb`/AppImage/portable builds on Ubuntu 22.04 and 24.04.
- Android 1.4.8: persistent `ANDROID_ID` device ID matching on reinstall (signed release APKs, `versionCode 13`).
- iOS 1.1.5: persistent Keychain device ID matching on reinstall and WKWebView bridge origin hardening.
- Web player: Clear Glass crystal polish, Shot Studio `1:1 Square` and `9:16 Story` spacing fixes, and `Black Hole Chat` helper bot announcement.
- Community & bot: 24/7 helper bot & moderation in `Black Hole Chat`, 8-language support (`EN`, `ES`, `PT`, `ID`, `VI`, `TH`, `AR`, `TL`), and optional `3 → 5` device bonus (`/bonus`).

### Windows 1.3.26
- Fixed an open-and-close restart loop after restarting Windows.

### Linux 1.3.25
- Same Rust playback/search core as Windows 1.3.25, rebuilt on Ubuntu 22.04 for broader compatibility.

### iOS 1.1.4
- One-request sign-in, 25-minute auth cache, and server failover (`main` → `A16` → `CF2`).

### Web player
- Fixed Liquid Glass music video overlay so controls and Stage Clock stay clear.
- Fixed the Suggested song bar overlapping buttons in Glass Library.
- Blocked YouTube songs search your own device first before falling back to a 30-second sample.
- Fixed Poster theme greeting wrapping mid-word on phones.
- Fixed blank top space on iPhone Home.

### Activation
- Switched activation to [@blackholeplayer_check_bot](https://t.me/blackholeplayer_check_bot) on Telegram (legacy Instagram DM activation ended 2026-12-25).

## 2026-12-25

### Windows 1.3.25 and Android 1.4.7
- Playlists keep going by themselves if YouTube or the Wi-Fi stops, and after the app was closed.
- Choice when adding a playlist: Play online or Download to this device.
- Songs in Japanese, Korean and other languages now play the right song.
- Song search on the device itself, and far fewer server requests.

### iOS 1.1.3
- Changes for music to keep playing while the screen is locked.

### Web player and Windows
- Two new PC styles: Glass Library and Ambient.
- Lyrics can circle the album cover in Ambient.

### Phones
- Four new themes: Instant, Deck, Poster and Crate.

## 2026-12-24

### Windows 1.3.24
- Finds songs from your own PC too, so a busy server matters less.
- New mini player window.

### Android 1.4.6
- Updates itself from this version on.
- Cover and seek bar in the notification.
- New phone design with downloadable themes.

### All apps and web player
- New Sound screen: Room, Spatial and Equalizer.
- Playlist import from a file and "Get all songs".
- Choice of lyrics source.

## 2026-12-23

### Windows 1.3.23
- Backup server support.
- Fixed the offline re-check of access.

### Linux 1.3.23
- Backup server support.
- Fixed the offline re-check of access.

### iOS 1.1.2
- Reopens by itself when iOS stops the player because memory is low.
- Music starts again after a call or Siri.

### iOS 1.1.1
- Backup server support.

### All apps and web player
- Lyric timing buttons on phones.
- Optional music video sound on PC.
- No more flash of the player before login.
- Fixed an error in the audio panel with Auto quality.
- Lighter graphics when the app gets very slow.

## 2026-12-22

### Windows 1.3.20
- Lower memory use on PCs with 4 GB of RAM.

### iOS 1.1.0
- New phone layout.
- Seven downloadable themes.
- Share cards.

### Linux 1.3.17
- Game Mode: the player switches to audio only while a game or app covers it.
