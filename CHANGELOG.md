# Changelog

All notable changes to Melo are listed in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Release tags start with `v`, for example `v0.9.2` or `v0.9.2-beta.1`. The
release workflow uses the section whose heading matches the tag without the `v`
as the GitHub Release notes.

## [Unreleased]

### Changed

- Adding many songs now runs in batches, shows a progress count with a Cancel
  button, and redraws the list once per batch.

## [0.9.1-beta.14] - 2026-12-19

### Added

- Home with My Supermix, mixes made for you, For you picks, recently played,
  heavy rotation, favorites, top artists and albums.
- Discover with For you, Charts, Albums, Artists, New and Favorites.
- Search for songs, artists and albums as you type, with Hot picks and browse
  categories.
- Artist, album, playlist and mix pages with artwork color, play and shuffle.
- Library with songs, playlists, favorites and history.
- Full player with artwork blur and color mesh backgrounds, swipe on the artwork
  to change songs, slim sliders, lyrics, queue, crossfade, speed control, sleep
  timer and system media controls.
- Listening stats with today, week, month, 3-month, year and all-time ranges,
  streaks and an artist breakdown.
- Music folder sync on Chrome and Edge (desktop).
- Backups: save, share or restore settings, favorites, playlists, history,
  profile and artist photos as a JSON file.
- Animation speed and Performance mode in Settings.
- Installable app with an offline app shell.

### Changed

- Settings now open from the profile picture on Home.

### Fixed

- Music folder no longer asks for permission on its own, and failures show the
  reason.
- Files that cannot be played are no longer added as empty songs.
- Artwork no longer flashes when the player opens.
- Escape closes the player in one press on desktop.
