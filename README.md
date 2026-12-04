# Large Controls Player

Large Controls Player is a music and live radio player for Raspberry Pi OS. Its large touch controls and portrait layout are designed for small screens. This repository provides the signed Debian installers and screenshots.

- [Download the latest installer](https://github.com/chrisdamonpoe-byte/Large-Controls-Player-Releases/releases/latest)
- Install the latest version once with Raspberry Pi OS's Default Package Installer, then reopen the player.
- Using Raspberry Pi OS Lite? Follow the [command-line install and boot setup](RASPBERRY-PI-OS-LITE.md).
- Future releases appear automatically under **Settings > App updates**. No GitHub account or token is needed on the Pi.
- For a manual transfer, copy the .deb and matching .deb.sig into Downloads and choose **Install from Downloads** in the player.

## Features in the latest source

- **Now Playing** has large playback, volume and seek controls, shuffle and repeat, album artwork, and an optional live spectrum. After a close or reboot, the last track and position return paused. Tap the speaker icon to mute or restore the previous level on Now Playing, Live Radio, and the Android Auto panel.
- **Live Radio** is built in, with station logos, search, genre filters, and favorites. Gold stars mark favorites, Previous and Next cycle through them first, and **Media** returns to the music screen. The selected station and favorite button sit above the station grid, with a wide volume slider below it.
- **Music library** combines local, USB, and shared folders. Search the library, rescan for new music, safely eject a configured USB drive, and optionally download missing album covers.
- **Playlists** can be created, renamed, reordered, and deleted. Import M3U, M3U8, or PLS files, or use **+ Playlist** beside a song to add it to an existing playlist.
- **Equalizer** provides ten bands, built-in and named presets, a Preamp from -12 to +6 dB, and a Limiter switch. Named presets save the EQ bands and Preamp gain.
- **Display and touch** include Dark and E-Paper themes, screen rotation, three on-screen keyboard sizes, and a customizable clock color. Use the original Victory logo, choose a 282 x 154 pixel PNG, or hide the logo. Double-tap **PLAYER** to hold a tab and tap again to resume the auto-return timer.
- **Clock and weather** show the date, time, local conditions, and humidity. Tap the temperature to refresh. Colored indicators show Wi-Fi and Bluetooth connections.
- **Android Auto** runs through LIVI with wired and wireless setup. The embedded panel fits the available space and keeps **Maps**, **Audio**, and **Media** in the bottom bar. Fullscreen launch is also available.
- **Raspberry Pi controls** include Wi-Fi and Bluetooth management, optional Start at login, Close app, Shutdown, and Reboot.
- **Updates** include Raspberry Pi OS package updates and signed app updates. Pulsing red dots signal available updates. App updates can be downloaded from GitHub or installed from Downloads.

## Album artwork ideas

- **TheAudioDB** as a second artist-and-album search when MusicBrainz finds no confident match. Evaluate API access and artwork caching terms before integration. [TheAudioDB API terms](https://www.theaudiodb.com/docs_terms_of_use.php)
- **Fanart.tv** as a cover fallback when MusicBrainz identifies an album but Cover Art Archive has no image. Match the MusicBrainz release group ID and verify API key and artwork requirements before integration. [Fanart.tv API documentation](https://api.fanart.tv/)
- **Discogs** as an optional release lookup for vinyl, singles, and compilations. Use release details to distinguish editions and link to the matching Discogs entry. Discogs classifies cover images as restricted content and limits caching. [Discogs API terms](https://support.discogs.com/hc/en-us/articles/360009334593-API-Terms-of-Use)

## Screenshots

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
