# Changelog

All notable changes to this skill are documented in this file. Keep each release short: at most 6 bullets.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this skill adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.3] - 2026-12-23

### Added

- An explainer space, shown on the skill's page: a two-player demo and what the skill prevents.

## [1.0.2] - 2026-12-18

### Changed

- Renamed the skill's title to "Multiplayer" (was "Spacesheep multiplayer"). Its install name stays `multiplayer-skill`.

## [1.0.1] - 2026-12-17

### Added

- Check that the page's visibility supports rooms before deploying: multiplayer doesn't run on a Public page.

## [1.0.0] - 2026-12-17

### Added

- Rooms: plain links share one default room; `?room=` for private matches; invite links from inside an embedded frame.
- Relay protocol, pose cadence at low frame rates, late-join snapshots, host handoff and reconnects.
- Rendering remote players: lit avatars, a preallocated remote light, name range, and fading a torch beam seen end-on.
- Two-player frame-time checks with a pose-only ghost client, and a p99 comparison against the live build before deploying.
- Debugging a remote-light fault one piece at a time with URL switches, on the target GPU.

[unreleased]: https://github.com/spacesheep-dev/skill-multiplayer/compare/v1.0.3...HEAD
[1.0.3]: https://github.com/spacesheep-dev/skill-multiplayer/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/spacesheep-dev/skill-multiplayer/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/spacesheep-dev/skill-multiplayer/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/spacesheep-dev/skill-multiplayer/releases/tag/v1.0.0
