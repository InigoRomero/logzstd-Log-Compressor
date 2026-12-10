# Changelog

All notable changes to `logcompressor` are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.2.0] — 2026-12-10

### Added

- **Anonymous, opt-out usage telemetry.** Each `compress`, `search`, `serve` and `config` run records its command, success or error category, and time and size ranges; never paths, file names, queries or log contents. The first run only shows a notice and sends nothing. Uploads happen in the background and never slow a command down or change its exit code. Turn it off with `logcompressor telemetry off`, `LOGCOMPRESSOR_TELEMETRY=0` or `DO_NOT_TRACK=1`. Details in [PRIVACY.md](PRIVACY.md).
- **`telemetry` subcommand.** `logcompressor telemetry status | on | off` shows or changes the telemetry setting.

### Changed

- A missing `global.dict` next to the binary is now an error: `compress` exits with code 1 instead of printing a message and exiting with 0, so scripts and CI notice the failure.

## [0.1.0] — 2026-06-02

Initial public release: `config`, `compress`, `search`, `serve`, `generate` subcommands; Zstd-with-dictionary streaming compression; bloom-filtered block indexes; embedded web viewer.

### Added

- **Universal tokenizer.** A token is now considered a variable if it contains at least one digit *or* matches a regex declared in `parse_rules.variables`. Eliminates the previous "one template per timestamp / decimal / UUID variant" failure mode.
- **Configurable delimiters.** New optional `parse_rules.delimiters` lets you override the default token splitter (whitespace + `,;|()[]{}"<>=`). Useful for logs with exotic separators.
- **Timestamp extraction before templating.** The named capture group `(?<timestamp>...)` is stripped from each line before the tokenizer runs, preventing every unique timestamp from creating its own template.
- **Bounded encoder pool.** Up to 512 Zstd encoders may be active at once; older ones are evicted to disk under LRU and re-opened as `_partN.lzstd` if their template reappears. Memory is now flat regardless of input.
- **Web viewer diagnostics.** New documented `curl /api/search?q=...&page_size=1` flow to confirm the parser is filling metadata correctly.

### Fixed

- Out-of-memory crash on AWS CloudWatch exports (10k+ records → ~1 GB RSS → OOM). The same workload now consumes ~17 MB and reaches a 73.8% compression ratio.
- Decimals (`19.01`), times (`09:44:29.342`), CSV-quoted fields (`,"REPORT`), and timestamps with a space separator were being treated as literals, exploding the template count.

### Changed

- `Tokenizer` is now constructed from the active `LogzstdConfig` (`Tokenizer::from_config`). The previous parameter-less constructor is preserved for tests via `Default`.
- Compressed block filenames may now carry a `_partN` suffix when the encoder pool rotates a long-running template. `search` recognises and joins them transparently.

[Unreleased]: https://github.com/InigoRomero/logzstd-Log-Compressor/compare/v0.2.0...HEAD
[0.2.0]: https://github.com/InigoRomero/logzstd-Log-Compressor/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/InigoRomero/logzstd-Log-Compressor/releases/tag/v0.1.0
