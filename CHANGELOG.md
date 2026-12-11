# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Deprecated

- `pylon-cxx` is deprecated. The author-supported successor is
  [pylon-shimload](https://github.com/strawlab/pylon-shimload), which loads
  Pylon at runtime via a C ABI shim and has a mostly compatible API.

## [0.4.4] - 2025-06-23

### Added

- async stream support on windows ([#21](https://github.com/strawlab/pylon-cxx/issues/21))

### Changes

- Fix drop order of Pylon library link to prevent segfaults ([#22](https://github.com/strawlab/pylon-cxx/issues/22))

[0.4.4]: https://github.com/strawlab/pylon-cxx/releases/tag/0.4.4
