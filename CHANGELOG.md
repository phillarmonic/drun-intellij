# Changelog

All notable changes to this project will be documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

### Changed

### Deprecated

### Removed

### Fixed

### Security

## [1.7.0] - 2026-12-02

### Added

- Highlighting for the process and cleanup statements: `create temp dir as $dir`, `readlink "<link>" as $var`, and `create symlink "<target>" at "<link>"`.
- `readlink` is lexed as a file action, and `sudo`, `symlink`, and `temp` as statement nouns.
- `{arch}` is highlighted as an interpolation built-in.

### Changed

### Deprecated

### Removed

### Fixed

### Security

## [1.6.0] - 2026-09-03

### Added
Support for Drun 2.30

### Changed

### Deprecated

### Removed

### Fixed

### Security

## [1.5.0] - 2026-09-01

### Added
Support for Drun 2.28

### Changed

### Deprecated

### Removed

### Fixed
LSP: Properly load the LSP on Windows hosts.

### Security

## [[1.4.0]] - 2026-08-10

Support for Drun v2.27.x

## [[1.3.0]] - 2026-07-21

### Added

- Added syntax highlighting support for drun v2.25.0, including inherited `requires tools` task sources and protected branch policy keys.

## [1.2.0] - 2026-07-15

### Added

- Added new syntax highlighting statements from drun v2.24.0

### Fixed

- Missing macro implementation was applied
- Tools syntax highlighting in bare mode was fixed

### Changed

- Modified the extension local drun pipeline for extra goodies

[Unreleased]: https://github.com/phillarmonic/drun-intellij/compare/v1.5.0...HEAD
[1.5.0]: https://github.com/phillarmonic/drun-intellij/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/phillarmonic/drun-intellij/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/phillarmonic/drun-intellij/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/phillarmonic/drun-intellij/commits/v1.2.0
