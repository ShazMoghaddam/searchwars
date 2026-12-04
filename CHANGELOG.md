# Changelog

All notable changes to this project are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## Unreleased

## 1.0.1 - 2026-12-04

### Fixed
- Global leaderboard: scores now reach Firebase. A backslash before every `$` in the leaderboard code meant the database address was never filled in, so every request failed and the leaderboard stayed empty.
- Firebase rules now accept the `countryCode` and `weekKey` fields the app sends, so the weekly board and country flags work.

### Security
- Leaderboard entries can only be added, never changed or deleted. Before, anyone could overwrite or delete any entry.
- Removed long-press to delete a leaderboard entry, which let any player remove anyone's score.

### Changed
- New README with a banner, features, categories, how it's built and how to add questions.
- Guides moved to `docs/` and store images to `store/`.

### Added
- CI that runs `flutter analyze` and checks links, plus a social preview, Dependabot for GitHub Actions and this changelog.

## 1.0.0 - 2026-10-26

### Added
- First public release: 3,187 questions in 11 categories, 3 lives, Daily Challenge, 2-player mode, leaderboard, stats and score sharing.
