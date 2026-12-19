# Contributing to Melo

Thanks for taking a look. This guide covers the practical bits.

## Reporting bugs

Open an issue with the bug report template. Include:

- what you expected and what happened instead,
- the steps that reproduce it,
- your browser, OS and device,
- the audio format (MP3, FLAC, M4A…) if playback is involved.

Please remove personal information from logs and screenshots.

## Suggesting features

Open a feature request describing the problem you want solved. Melo aims to stay
small and local-first, so proposals that add accounts, uploads or tracking are
unlikely to fit.

## Development

Melo is a static site with no build step. Serve the project folder over HTTP:

```bash
python3 -m http.server 3000
# or
npx serve .
```

Then open <http://localhost:3000>. Keep changes working without a bundler.

## Code style

- Plain modern JavaScript, with no framework and no bundler.
- Two-space indentation, semicolons, double quotes.
- Keep the app in `index.html` unless a change needs its own file.
- Match the naming and structure of the surrounding code.

## Pull requests

- Keep a pull request scoped to one change.
- Describe the change, how you tested it, and which browsers/devices you tried.
- Link the related issue where there is one.
- Do not commit secrets, personal data, or large media files.

## Releases

Melo is published from version tags. The `Release` workflow in
`.github/workflows/release.yml` runs when a tag that starts with `v` is pushed.
It reads the matching section of `CHANGELOG.md`, builds a zip of the static app
files, and creates a GitHub Release with the changelog text as the release notes.

To cut a release:

1. Set the version: update `VER` in `index.html`, and bump `CACHE` in `sw.js`
   whenever the app shell changes.
2. In `CHANGELOG.md`, move the entries under `## [Unreleased]` into a new section
   named after the version, for example `## [0.9.2] - 2026-12-20`. The heading
   must match the tag without the `v`.
3. Commit to `main`, then tag and push:
   ```bash
   git tag v0.9.2
   git push origin v0.9.2
   ```
4. Watch the `Release` workflow under Actions. Tags with a hyphen, such as
   `v0.9.2-beta.1`, are marked as pre-releases.

The live app stays at <https://moh23rd.github.io/Melo/>. The release zip is a
copy of the static files, not the install source.

## Commits

Write short, imperative commit subjects, for example:

```text
Add keyboard shortcuts to the player
Fix duration shown for variable bitrate files
```

## License

By contributing, you agree that your contributions are licensed under the
project's GPL-3.0 license.
