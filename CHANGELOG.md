# Changelog

All notable changes to this project are documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/).

## [1.0.1] - 2026-12-03

### Fixed
- Standings failed with `HTTP 410` because the MotoGP API retired the v1 standings endpoint. The module now uses the v2 `world-standings` endpoint and its response format (riders under `classification.rider`, team in `team_name`).
- A season whose standings are `null` is now treated as "no standings yet" instead of failing.

### Changed
- Error messages now include the explanation returned by the API (for example deprecation notices), which makes future API changes much easier to diagnose.

**Update note:** no configuration changes are needed. Run `git pull` and restart MagicMirror.

## [1.0.0] - 2026-11-05

Initial public release.

### Added
- Standings table for the MotoGP, Moto2, Moto3 and MotoE categories, with the category chosen by the `category` option.
- Automatic selection of the current (or latest) championship season.
- Full view (Pos, Rider, Nation, Team, Points) and compact view (Pos, Rider, Points), selected with `viewMode`.
- National flags in the Nation column (bundled SVGs from flag-icons), switchable to ISO codes with `showFlags`.
- `maxRows` option to limit the number of riders shown, with a `fadeOut` option that fades the last two visible rows.
- White highlight for position, rider name, nation and team, and bold white points. The rider number keeps the default MagicMirror colour.
- Automatic refresh (`updateInterval`) and retry after errors (`retryDelay`).
- `fallbackToPreviousSeason` option to show the previous season before the first race of a new one.
- Automatic header showing the category and season, overridable with MagicMirror's `header` option.
