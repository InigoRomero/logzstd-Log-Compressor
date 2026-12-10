# Changelog

All notable changes to `logcompressor` are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.3.0] — 2026-12-10

### Added

- **One file to install.** The compression dictionary and the web viewer are now built into the binary, so `logcompressor` is the only file you need. A `global.dict` left next to the binary by an earlier install is ignored and can be deleted. Releases still include `global.dict` so older install instructions keep working, but nothing needs it.
- Archives record which dictionary they were compressed with. Reading blocks compressed with a dictionary this version does not have now fails with a clear error and exit code 1 (`N of M blocks were compressed with an unknown dictionary (id 0x…)`), instead of returning wrong or no results.
- `--dict <FILE>` (or `LOGCOMPRESSOR_DICT=<FILE>`) on `compress`, `search` and `serve`, for advanced users with their own Zstd dictionary: `compress` uses it instead of the built-in one, and `search`/`serve` can read archives made with it as well as the usual ones.
- `serve --no-open` starts the viewer without opening a browser.
- **New-version notice.** With telemetry on, a run prints one line to stderr when a newer release exists, at most once a day and only when stderr is a terminal: `logcompressor 0.3.0 is available (you have 0.2.0): <link>`. It never touches stdout and needs no extra request. `logcompressor telemetry status` shows the latest release seen. Details in [PRIVACY.md](PRIVACY.md#new-version-notice).

### Changed

- The `Using configuration: …` line is now printed to stderr instead of stdout, for every command.
- `--help` placeholders are now in English (`search --from <START> --to <END>`, `-e <PATTERN>`, `config [TARGET]`).
- `compress --help` no longer lists a separate `--threads`: it is the global `--threads` option, which `compress` already used.

### Fixed

- **`serve` showed a 404 page instead of the viewer** when installed from a release, because the viewer page was not shipped. It is now built in and served at `http://127.0.0.1:8081/` (`/template.html` still works).
- **`search` could silently miss matching lines.** Earlier versions skipped whole blocks based on an index that only knew a block's template words and its first 50 lines. As a result, phrases (`"connection refused"`), values that vary per line (`db7`, IDs, IPs) and partial words returned nothing, and `--from`/`--to`, `--level` and field filters missed lines past the 50th line of a template. The index now covers every line, and a block is skipped only when it certainly has no match: `search` returns exactly what a full scan would.
- Archives written by 0.2 and earlier are still searched, and now completely, but their index can no longer be trusted to skip blocks, so every block is decompressed. Compress the original logs again to get the faster index. New archives cannot be read by 0.2.
- A `compress` run that fails or is interrupted (Ctrl-C) no longer leaves a half-written run directory that `search` then reads. Runs are written to `<timestamp>.partial/` and renamed when complete; `search` ignores `*.partial` directories, which are safe to delete. Two runs that finish in the same second now get separate directories (`<timestamp>-2/`) instead of sharing one.
- `search` no longer hides blocks it could not read. If a block's index is missing or damaged, or the block itself is damaged, it still prints the results it found, lists the skipped blocks on stderr and exits with code 1 (`N of M blocks could not be searched`), instead of exiting with 0. Warnings no longer use emojis.
- `compress` no longer aborts on input that is not valid UTF-8 (Latin-1 text, stray binary bytes). Lines are stored byte for byte as they were read; `search` matches and prints them with invalid bytes shown as `�`.
- `search --stdout` now writes only NDJSON to stdout, so it can be piped into `jq` and other tools (the first line used to be `Using configuration: …`).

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
