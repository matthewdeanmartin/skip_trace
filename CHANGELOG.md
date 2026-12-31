# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0] - 2026-12-31
### Added
- `who-owns --for-pypi-profile` flag to emit a PyPI profile exchange JSON document
- `schema pypi-profile` subcommand to print the JSON schema for the pypi-profile export format
- PyPI profile export module with `build_exchange` helper
- Python 3.15 support.

### Changed
- Replace direct HTTPX clients with HTTPX2; HTTPS now uses the operating system trust store.
- Refactor `run_who_owns` into a reusable `analyze_package` function
- Requires Python 3.14 or newer; Python 3.13 is no longer supported.

### Fixed
- Installing with pip works again. The spaCy model was a required dependency, but it is not on PyPI. Download it once with `python -m spacy download en_core_web_sm` to get person and organization names from text.

## [0.1.1] - 2025-10-12
### Added
- PKG_INFO collector
- URL and home page scanning for contact information

## [0.1.0] - 2025-10-12
### Added
- `skip-trace who-owns` command implemented with basic owner identification functionality

[0.2.0]: https://github.com/matthewdeanmartin/skip_trace/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/matthewdeanmartin/skip_trace/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/matthewdeanmartin/skip_trace/compare/v0.1.0...v0.1.0
