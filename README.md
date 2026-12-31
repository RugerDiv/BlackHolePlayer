# Black Hole Player

Music player for Windows, Linux, iPhone and the web, with synced lyrics and offline playback. Free to use with an access key.

[Website](https://blackholeplayer.pages.dev/) | [Web player](https://blackholeplayer-app.pages.dev/) | [Releases](https://github.com/RugerDiv/BlackHolePlayer/releases) | [Telegram](https://t.me/blackholeplayer)

![Black Hole Player on Windows](images/desktop-classic.jpg)

## Download

| Platform | Version | Download |
| --- | --- | --- |
| Windows 10 and 11, 64-bit | 1.3.28 | [Installer](https://blackholeplayer.pages.dev/downloads/BlackHolePlayer-Setup.exe) (5.64 MB) or [portable](https://blackholeplayer.pages.dev/downloads/BlackHolePlayer-Portable.exe) (16.0 MB) |
| Ubuntu, Debian, Mint | 1.3.28 | [.deb](https://blackholeplayer.pages.dev/downloads/BlackHolePlayer-Linux.deb) (7.75 MB) |
| iPhone and iPad, iOS 15+ | 1.1.5 | [Web app](https://blackholeplayer-app.pages.dev/) or [.ipa](https://blackholeplayer.pages.dev/downloads/BlackHolePlayer-iOS.ipa) (1.24 MB) |
| Android 7+ | 1.4.8 | [APK](https://blackholeplayer.pages.dev/downloads/BlackHolePlayer-arm64.apk) (15.0 MB) or [32-bit APK](https://blackholeplayer.pages.dev/downloads/BlackHolePlayer-armv7.apk) (13.7 MB) |

### Windows

Verify the published SHA-256 checksums on [blackholeplayer.pages.dev](https://blackholeplayer.pages.dev/) before running. Because the app does not have a commercial code-signing certificate yet, Windows SmartScreen may show an unknown publisher notice (**More info**, then **Run anyway**). Do not turn off SmartScreen or Smart App Control globally — if you prefer zero downloads, use the [web player](https://blackholeplayer-app.pages.dev/) in your browser.

### Linux

```bash
sudo dpkg -i BlackHolePlayer-Linux.deb
```

For non-Debian distros, inspect the script first at [install-linux.sh](https://blackholeplayer.pages.dev/install-linux.sh) before running it.

### iPhone and iPad

Open the [web player](https://blackholeplayer-app.pages.dev/) in Safari, tap **Share**, then **Add to Home Screen**. To install the .ipa with SideStore or AltStore, add this source:

```
https://blackholeplayer.pages.dev/altstore.json
```

## Access key

1. In the app, press **Get free key on Telegram**.
2. In [@blackholeplayer_check_bot](https://t.me/blackholeplayer_check_bot), press **Start**.
3. Go back to the app. It signs you in by itself. You can also type the key.

The key is free and works on 5 devices. Legacy Instagram DM activation ended on **December 25, 2026**. **Black Hole Player never asks for your Instagram password, Telegram login code, Apple ID password, or Spotify password.**

## Features

- Synced lyrics with word-by-word timing
- Lyrics in your language: pronunciation in Latin letters and automatic translation in 21 languages. Each language is downloaded once, then works offline on your device
- Theme Store with 11 new themes: 5 for computers and 6 for phones
- Coming soon: nine more lyric themes, already in the store as previews
- Player styles on PC: Classic, Liquid Glass, Cinematic, Stage, Video, and the new Glass Library and Ambient
- Ambient style can circle the lyrics around the album cover
- New phone themes: Instant, Deck, Poster and Crate
- Offline playback for saved songs
- Sound screen with room effects, spatial sound and an equalizer
- Playlist import from a file (Exportify, Apple Music, CSV, text), with "Get all songs" for long Spotify playlists
- Choice of lyrics source: Auto, LRCLIB or YouTube Music
- Local files and online search in one library, with playlists and a queue
- iPhone layout with seven downloadable themes and share cards
- Game Mode on Windows: drops to audio only while a game or app covers the player
- Lyric timing buttons on phones
- Optional music video sound on PC
- Keeps working through a backup server when the main one is down

## Screenshots

### New

Coming soon to the Theme Store:

![Nine lyric themes, coming soon](images/lyric-themes.jpg)

![Glass Library style on Windows](images/desktop-glass-library.jpg)

| Ambient | Ambient with lyrics around the cover |
| --- | --- |
| ![Ambient style](images/desktop-ambient.jpg) | ![Ambient style with circling lyrics](images/desktop-ambient-lyrics.jpg) |

![New phone themes: Instant, Deck, Poster and Crate](images/phone-themes-new.jpg)

### More styles

| Liquid Glass | Cinematic |
| --- | --- |
| ![Liquid Glass style](images/desktop-liquid-glass.jpg) | ![Cinematic style](images/desktop-cinematic.jpg) |

![Stage style](images/desktop-stage.jpg)

![Home and now playing screens on iPhone](images/iphone-screens.jpg)

![iPhone themes](images/iphone-themes.jpg)

![Share cards on iPhone](images/iphone-share-cards.jpg)

## Virus scan proof

VirusTotal, scanned 2026-12-31: the Windows 1.3.28 installer was flagged by **0 of 69** scanners, and the portable file by **1 of 69** (Trapmine, an automatic machine-learning score). In our tests an empty Tauri window with none of the app code in it got the same Trapmine flag, so we believe it is a false positive.

| Installer: 0 of 69 | Portable: 1 of 69 |
| --- | --- |
| [![VirusTotal installer report](https://blackholeplayer.pages.dev/assets/virustotal-setup.webp)](https://www.virustotal.com/gui/file/d4d157460efa8b32351aad0650706892d502ccfad701bccbb00fea6ffa041bb1) | [![VirusTotal portable report](https://blackholeplayer.pages.dev/assets/virustotal-portable.webp)](https://www.virustotal.com/gui/file/9fcab2b3e3f3c2738255317af6289a5708a3e6531bf9ad6a9d5e445583a50a45) |

Checksums for every file: [https://blackholeplayer.pages.dev/security](https://blackholeplayer.pages.dev/security)

## What people say

[Reviews as text, each with its screenshot](https://blackholeplayer.pages.dev/reviews.txt) | [All screenshots](https://blackholeplayer.pages.dev/feedback)

## Support

Message [@NorthDort](https://t.me/NorthDort) on Telegram for help or to have your data deleted. See the [privacy policy](https://blackholeplayer.pages.dev/privacy).

## License

Freeware. Copyright (c) 2026 Ruger Flores, all rights reserved. See [LICENSE](LICENSE). This repository holds releases and documentation; the source code is private.
