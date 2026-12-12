# Large Controls Player

Large Controls Player is a music and live radio player for Raspberry Pi OS. Its large touch controls support portrait and landscape displays. This repository provides the signed Debian installers and screenshots.

- [Download the latest installer](https://github.com/chrisdamonpoe-byte/Large-Controls-Player-Releases/releases/latest)
- Install the latest version once with Raspberry Pi OS's Default Package Installer, then reopen the player.
- Using Raspberry Pi OS Lite? Follow the [command-line install and boot setup](RASPBERRY-PI-OS-LITE.md).
- Future releases appear automatically under **Settings > App updates**. No GitHub account or token is needed on the Pi.
- For a manual transfer, copy the .deb and matching .deb.sig into Downloads and choose **Install from Downloads** in the player.

## Android Bluetooth remote

[Download the Android APK](https://github.com/chrisdamonpoe-byte/Large-Controls-Player-Releases/releases/tag/android-v0.2.6). Large Controls Remote 0.2.6 requires Android 12 or later and pairs directly with Large Controls Player on the Pi over Bluetooth. Use it to see cover art and track details, control playback and volume, browse songs and playlists, and adjust the Pi's ten-band equalizer, preamp, limiter and presets. For the Equalizer page, use Pi player 0.9.96 or later.

Tap the version under the clock in the Android app to check for updates. A red dot indicates a newer Android APK.

Turn on Bluetooth on both devices. On the Pi, go to **Settings → Android Remote → Pair Remote**. In the phone app, tap **Connect**, grant Nearby devices access and enter the six-digit code from the Pi. If prompted for a Bluetooth passkey, check that it matches on both screens and confirm on both devices. Install APK updates over the existing Android app to keep its pairing.

[See the Android Remote screenshots](#android-remote-screenshots).

## FAQ

### Does the Android Remote work with other music players?

The Android Remote works exclusively with Large Controls Player running on a Raspberry Pi. Pair it over Bluetooth to control playback, browse the music library on the Pi, and adjust the equalizer. It cannot play music on its own.

## Features

- **Now Playing** has large playback, volume and seek controls, shuffle and repeat, album artwork, and an optional live spectrum. After a close or reboot, the last track and position return paused. Tap the speaker icon to mute or restore the previous level on Now Playing, Live Radio, and the Android Auto panel.
- **Landscape dashboard** has a large GPS speedometer with a needle and numeric MPH, album artwork and track details, and larger previous, play, next, and Power controls. The gear, fuel, voltage, turn signals, and warning lights are display elements awaiting live vehicle data.
- **Optional second-screen portrait remote** shares playback with the main player. It has album or station artwork, a clock and weather strip, a configurable logo, volume and mute, seek, and large transport controls. Its own Library shows songs and playlists with large touch targets. Power opens a local shutdown and reboot confirmation.
- **Live Radio** is built in, with station logos, search, genre filters, and favorites. Gold stars mark favorites, Previous and Next cycle through them first, and **Media** returns to the music screen. Landscape Radio puts navigation and playback on the left, volume on the right, and a wider station grid in the center. Portrait keeps a horizontal volume slider below the grid.
- **Music library** combines local, USB, and shared folders. Search the library, rescan for new music, safely eject a configured USB drive, and optionally download missing album covers.
- **Playlists** can be created, renamed, reordered, and deleted. Import M3U, M3U8, or PLS files, or use **+ Playlist** beside a song to add it to an existing playlist.
- **Equalizer** provides ten bands, built-in and named presets, a Preamp from -12 to +6 dB, and a Limiter switch. Named presets save the EQ bands and Preamp gain.
- **Display and touch** include Dark and E-Paper themes, screen rotation, three on-screen keyboard sizes, and a customizable clock color. Use the original Victory logo, choose a 282 x 154 pixel PNG, or hide the logo. Double-tap **PLAYER** to hold a tab and tap again to resume the auto-return timer.
- **Clock and weather** show the date, time, local conditions, and humidity. Tap the temperature to refresh. Colored indicators show Wi-Fi and Bluetooth connections.
- **Android Auto** runs through LIVI with wired and wireless setup. The embedded panel fits the available space and keeps **Maps**, **Audio**, and **Media** in the bottom bar. Fullscreen launch is also available.
- **Raspberry Pi controls** include Wi-Fi and Bluetooth management, optional Start at login, Close app, Shutdown, and Reboot.
- **Updates** include Raspberry Pi OS package updates and signed app updates. Pulsing red dots signal available updates. App updates can be downloaded from GitHub or installed from Downloads.

## Bluetooth handlebar remote

Large Controls Player 0.9.111 supports Play/Pause, track navigation and volume from the SmartRemote DQX-Q16. Tap **Pair SmartRemote** first, then wake the remote during the countdown. See the [SmartRemote pairing and troubleshooting steps](RASPBERRY-PI-OS-LITE.md#pair-a-smartremote-dqx-q16).

## Optional second screen

On a dual-display Raspberry Pi, add `LARGECONTROLS_CONTROLS_OUTPUT=HDMI-A-2` to `/etc/default/largecontrols` if that is the name of the portrait display. Restart the player. If the portrait panel is upside down, set `LARGECONTROLS_CONTROLS_ROTATION=270` or `90` to match the mount. Labwc may require a window placement rule for **Large Controls Remote** and a separate touch-to-output mapping for each USB touchscreen.

## Album artwork ideas

- **TheAudioDB** as a second artist-and-album search when MusicBrainz finds no confident match. Evaluate API access and artwork caching terms before integration. [TheAudioDB API terms](https://www.theaudiodb.com/docs_terms_of_use.php)
- **Fanart.tv** as a cover fallback when MusicBrainz identifies an album but Cover Art Archive has no image. Match the MusicBrainz release group ID and verify API key and artwork requirements before integration. [Fanart.tv API documentation](https://api.fanart.tv/)
- **Discogs** as an optional release lookup for vinyl, singles, and compilations. Use release details to distinguish editions and link to the matching Discogs entry. Discogs classifies cover images as restricted content and limits caching. [Discogs API terms](https://support.discogs.com/hc/en-us/articles/360009334593-API-Terms-of-Use)

## Screenshots

### Landscape dashboard and RPM indicator

Large Controls Player 0.9.101, rendered at 1600 × 900 with sample readings. The **RPM indicator** fills from the bottom up the left rim of the speedometer. The number at the top reports engine RPM. The screenshots show **3,250 RPM**, with green active segments in Dark and black active segments in E-Paper. The bike telemetry shown here is demo data.

| Dark | E-Paper |
| --- | --- |
| [![Dark landscape dashboard showing 3,250 RPM and green segments along the left rim](screenshots/dashboard-0.9.101-dark.png)](screenshots/dashboard-0.9.101-dark.png) | [![E-Paper landscape dashboard showing 3,250 RPM and black segments along the left rim](screenshots/dashboard-0.9.101-e-paper.png)](screenshots/dashboard-0.9.101-e-paper.png) |

### Portrait


Captured in Large Controls Player 0.9.42 with sample music.

| Now Playing | Equalizer |
| --- | --- |
| <img src="screenshots/now-playing.png" width="220" alt="Now Playing with album artwork, weather, and touch controls"> | <img src="screenshots/equalizer.png" width="220" alt="Ten-band equalizer with Preamp and Limiter controls"> |

| Music Library | App updates |
| --- | --- |
| <img src="screenshots/library.png" width="220" alt="Searchable song library with Add to Playlist controls"> | <img src="screenshots/app-updates.png" width="220" alt="App updates dialog with update checks and installation from Downloads"> |

### Landscape

Captured in Large Controls Player 0.9.62 at 1280 × 800 with screen rotation set to 0°.

| Now Playing | Equalizer | Music Library |
| --- | --- | --- |
| <img src="screenshots/landscape-now-playing.png" width="320" alt="Now Playing in landscape with weather, speaker mute and playback controls"> | <img src="screenshots/landscape-equalizer.png" width="320" alt="Ten-band equalizer in landscape"> | <img src="screenshots/landscape-library.png" width="320" alt="Music Library in landscape with song and playlist controls"> |

### E-Paper landscape

Captured in Large Controls Player 0.9.62 at 1280 × 800 using the Windows demo.

| Now Playing | Equalizer | Music Library |
| --- | --- | --- |
| <img src="screenshots/e-paper-landscape-now-playing.png" width="320" alt="Landscape Now Playing in the E-Paper theme"> | <img src="screenshots/e-paper-landscape-equalizer.png" width="320" alt="Landscape Equalizer in the E-Paper theme"> | <img src="screenshots/e-paper-landscape-library.png" width="320" alt="Landscape Music Library in the E-Paper theme"> |

### E-Paper theme

| Now Playing | Equalizer | Music Library |
| --- | --- | --- |
| <img src="screenshots/e-paper-now-playing.png" width="220" alt="Now Playing in the E-Paper theme"> | <img src="screenshots/e-paper-equalizer.png" width="220" alt="Equalizer in the E-Paper theme"> | <img src="screenshots/e-paper-library.png" width="220" alt="Music Library in the E-Paper theme"> |

### Live Radio

Browse stations by genre, search by name, and tap the star to save a favorite. Starred station cards show a gold badge, and the large Previous and Next buttons cycle through those stations first. The large Play button controls radio, and **Media** returns to local music.

| Dark | E-Paper |
| --- | --- |
| <img src="screenshots/radio-favorites.png" width="240" alt="Live Radio station logos and gold favorite stars in Dark theme"> | <img src="screenshots/e-paper-radio-favorites.png" width="240" alt="Live Radio station logos and gold favorite stars in E-Paper theme"> |

### Android Remote screenshots

Large Controls Remote 0.2.6 on Android, shown with sample music and EQ settings.

| Now Playing | Library | Equalizer |
| --- | --- | --- |
| [<img src="screenshots/android-remote-0.2.6-now-playing.png" width="240" alt="Android Remote Now Playing with album artwork, playback buttons, and volume slider">](screenshots/android-remote-0.2.6-now-playing.png) | [<img src="screenshots/android-remote-0.2.6-library.png" width="240" alt="Android Remote song library with Songs and Playlists tabs">](screenshots/android-remote-0.2.6-library.png) | [<img src="screenshots/android-remote-0.2.6-equalizer.png" width="240" alt="Android Remote equalizer with preset, preamp, limiter, and band controls">](screenshots/android-remote-0.2.6-equalizer.png) |
