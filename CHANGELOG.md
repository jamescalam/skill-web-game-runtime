# Changelog

All notable changes to this skill are documented in this file. Keep each release short: at most 6 bullets.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this skill adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.1.0] - 2026-12-30

### Added

- Choosing a renderer: TSL and `WebGPURenderer` from day one for a new three.js game, and a measured move for an existing one.

## [1.0.1] - 2026-12-23

### Added

- An explainer space, shown on the skill's page: live demos of a freeze, a cold start, frame timing and a signed difference.

## [1.0.0] - 2026-12-17

### Added

- Getting to the first playable frame: cold loads, staged startup, backend and fallback checks.
- Stable movement: input sampling, fixed-step catch-up and resume handling.
- A method for diagnosing a slow view: pinned builds, alternating timing pairs, p99 and draw counts.
- Reproducible comparisons: one GPU queue, a quiet host, bundle checks per port, positive controls.
- Bisecting a render bug with URL switches and signed on/off diffs, and splitting code from assets.
- Headless WebGPU notes: a null first adapter, black screenshots, and timing gated on submitted work.

[unreleased]: https://github.com/jamescalam/skill-web-game-runtime/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/jamescalam/skill-web-game-runtime/compare/v1.0.1...v1.1.0
[1.0.1]: https://github.com/jamescalam/skill-web-game-runtime/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/jamescalam/skill-web-game-runtime/releases/tag/v1.0.0
