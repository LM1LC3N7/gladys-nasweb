# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.3] - 2026-12-08

### Changed

- Trademark notice for NASweb in the README, docs and third-party notices

## [0.1.2] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.1] - 2026-10-24

### Added

- A NASweb module (nasWebio) over its local HTTPS API, without any cloud:
  relay outputs, inputs (active, fault or tamper) and the temperature probe.
- The states pushed by the module to a receiver sub-container (`nasweb-push`,
  same image, one port published by Gladys): a secret URL per installation,
  exact method and path, bounded bodies and rate; the source address and the
  serial number of the module checked by the integration.
- Relay outputs become switches only when declared safe; the others are
  read only. Commands are off by default, decided after a fresh read of the
  identity of the module, confirmed only by a pushed status.
- The certificate of the module pinned at the first connection; a changed
  certificate or serial number refused until trusted in two clicks.
- A refused login stops everything (persisted), without automatic retry.
- "Test the connection" and "Trust the device now answering" buttons.

[Unreleased]: https://github.com/LM1LC3N7/gladys-nasweb/compare/v0.1.3...HEAD
[0.1.3]: https://github.com/LM1LC3N7/gladys-nasweb/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-nasweb/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-nasweb/releases/tag/v0.1.1
