<p align="center">
  <img src="icons/icon-192.png" width="104" height="104" alt="Melo app icon">
</p>

<h1 align="center">Melo</h1>

<p align="center">
  <strong>Your music, on your device.</strong><br>
  A local-first music player that installs from your browser.<br>
  No account. No uploads. No tracking.
</p>

<p align="center">
  <a href="https://moh23rd.github.io/Melo/"><img src="https://img.shields.io/badge/Open_Melo-%E2%86%92-fa2d48?style=for-the-badge" alt="Open Melo"></a>
  <a href="#install"><img src="https://img.shields.io/badge/Install_on_your_device-blue?style=for-the-badge" alt="Install on your device"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/local--first-yes-brightgreen?style=flat-square" alt="Local-first">
  <img src="https://img.shields.io/badge/install-from_your_browser-blue?style=flat-square" alt="Installs like an app">
  <img src="https://img.shields.io/badge/account_%26_uploads-none-lightgrey?style=flat-square" alt="No account and no uploads">
  <img src="https://img.shields.io/badge/offline-app_shell-green?style=flat-square" alt="Offline app shell">
</p>

Melo plays the music you already own. Pick songs from your phone or computer and
the browser plays them straight from your device. Install Melo as an app, open it
from your home screen or dock, and listen without an account or a cloud.

## A look inside

Ten screens from one session, in order: browse, discover, search, open an artist
and a mix, press play, check your stats, then tune the app to your taste.

<p align="center">
  <img src="docs/screenshots/01-home.webp" width="152" alt="Home screen: My Supermix, mixes, For you picks and recently played">
  <img src="docs/screenshots/02-discover.webp" width="152" alt="Discover screen: featured album and more picks">
  <img src="docs/screenshots/03-library.webp" width="152" alt="Library screen: Songs, Playlists and Recent tabs with the song list">
  <img src="docs/screenshots/04-search.webp" width="152" alt="Search screen: search field, hot picks and browse categories">
  <img src="docs/screenshots/05-artist.webp" width="152" alt="Artist page: top album and top songs">
</p>

<p align="center">
  <sub><b>Home</b> · <b>Discover</b> · <b>Library</b> · <b>Search</b> · <b>Artist</b></sub>
</p>

<p align="center">
  <img src="docs/screenshots/06-supermix.webp" width="152" alt="My Supermix page with 12 songs, play and shuffle buttons">
  <img src="docs/screenshots/07-now-playing-artwork.webp" width="152" alt="Full player with a blurred artwork background">
  <img src="docs/screenshots/08-now-playing-mesh.webp" width="152" alt="Full player with an artwork card on a color mesh background">
  <img src="docs/screenshots/09-listening-stats.webp" width="152" alt="Listening stats with totals, streaks and an artist breakdown">
  <img src="docs/screenshots/10-settings.webp" width="152" alt="Settings screen with profile and grouped options">
</p>

<p align="center">
  <sub><b>Supermix</b> · <b>Now playing</b> (artwork blur) · <b>Now playing</b> (color mesh) · <b>Listening stats</b> · <b>Settings</b></sub>
</p>

## What's inside

- **Home that follows your listening.** My Supermix, mixes made for you, For you
  picks, recently played, heavy rotation, favorites, top artists and albums.
  Show or hide sections in Settings → Home.
- **Discover and search.** Browse For you, Charts, Albums, Artists, New and
  Favorites. Search finds songs, artists and albums as you type, with Hot picks
  and category tiles one tap away.
- **Artist, album and mix pages.** Open any artist, album, playlist or mix for
  its songs, artwork color, and play or shuffle buttons.
- **A player that fits your screen.** Compact mini player and full player,
  blurred artwork or color mesh backgrounds, swipe on the artwork to change
  songs, queue, lyrics, crossfade, speed control, sleep timer and system media
  controls.
- **Library and listening stats.** Songs, playlists, favorites and history, plus
  a stats page with listening time, plays, unique songs and artists, streaks and
  an artist breakdown for today, a week, a month, 3 months, a year or all time.
- **Private by design.** No account, no uploads and no analytics. Songs are read
  from your device, and your library data stays in your browser.

## Good to know

- **Music folder sync (Chrome and Edge on desktop).** Choose a music folder
  once. Melo looks for new songs in it and can remove songs you deleted there
  (off by default). If the option is not available in your browser, use
  **Add music**.
- **Backups.** Save or share a backup file with your settings, favorites,
  playlists, history, profile and artist photos. Restore it later from
  Settings → Library → Back up.
- **Audio formats.** Add MP3, M4A, AAC, FLAC, WAV, OGG and Opus files. Playback
  depends on the codecs your browser supports.
- **Offline app shell.** A service worker caches the page, icons and manifest, so
  Melo can open without a connection. Your songs stay on your device and are read
  when you add them.
- **Motion and look.** Animation speed runs from Slow to Fast under
  Settings → Appearance → Motion. Performance mode turns off blur and shadows.
- **Keyboard shortcuts.** <kbd>Space</kbd> play or pause · <kbd>←</kbd> <kbd>→</kbd>
  seek 5 seconds · <kbd>Shift</kbd> + <kbd>←</kbd> / <kbd>→</kbd> previous or next
  song · <kbd>L</kbd> lyrics · <kbd>Q</kbd> queue · <kbd>F</kbd> full player ·
  <kbd>/</kbd> search · <kbd>Esc</kbd> back or close.

## Install

Open **[moh23rd.github.io/Melo](https://moh23rd.github.io/Melo/)** in Chrome, Edge
or Safari.

**Chrome and Edge on a computer, or Chrome on Android**

1. Open the link above.
2. Use the install icon in the address bar, or open the browser menu and look for
   **Install app** or **Add to Home screen**.
3. Melo opens in its own window and gets an icon on your device.

**iPhone and iPad**

1. Open the link in Safari.
2. Tap **Share**, then **Add to Home Screen**.

<p>
  <img src="icons/icon-192.png" width="36" height="36" alt="Melo app icon">
  <strong>Look for this icon</strong> in your app list or on your home screen once
  Melo is installed.
</p>

The app always lives at the link above. Updates to `main` go live there; open
Melo while online to pick up the new version. Each
[GitHub Release](https://github.com/Moh23rd/Melo/releases) also attaches a zip of
the static app files and the changelog for safekeeping.

## Run it locally

Melo is one static page with no build step and no dependencies. Serve the folder
over HTTP:

```bash
python3 -m http.server 3000
# or
npx serve .
```

Then open <http://localhost:3000>. Features that need a secure context, such as
Music folder sync, need `localhost` or HTTPS.

## Project layout

```text
.
├── index.html            # the app: markup, styles and logic
├── manifest.webmanifest  # app name, icons and install settings
├── sw.js                 # service worker: offline app shell
├── icons/                # app icons and the iOS home screen icon
├── docs/
│   └── screenshots/      # the ten screens in the tour above
├── .github/              # CI, release workflow, Pages deploy, templates
├── CHANGELOG.md          # release notes, copied into each GitHub Release
├── CONTRIBUTING.md       # how to report bugs, send changes and cut releases
├── LICENSE               # GPL-3.0
└── README.md
```

## Browser notes

- **Install as an app.** Chrome and Edge on a computer and Chrome on Android can
  install Melo as an app. On iPhone and iPad, use Add to Home Screen.
- **Music folder sync.** Needs the File System Access API, which Chrome and Edge
  on desktop provide. If it is unavailable, add songs with Add music.
- **Playback.** Melo uses the browser's audio player. A file plays when your
  browser supports its format.

## Contributing

Bug reports and feature ideas are welcome. Open an issue with the templates, or
read [CONTRIBUTING.md](CONTRIBUTING.md) before you send a pull request. Pull
requests run the **Static checks** workflow, and every push to `main` deploys to
Pages. See [CHANGELOG.md](CHANGELOG.md) for what changed and
[CONTRIBUTING.md](CONTRIBUTING.md#releases) for how releases are tagged.

## License

Melo is free software under the
[GNU General Public License v3.0](LICENSE).

<p align="center">
  <sub>Melo — your music, on your device.</sub>
</p>
