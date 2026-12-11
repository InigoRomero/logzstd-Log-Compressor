# Changelog

All notable changes to `logcompressor` are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.4.0] — 2026-12-11

### Added

- **`decompress`: get the original log back, byte for byte.** `logcompressor decompress app.lzar` writes `app.log` next to the archive; `-o FILE` writes elsewhere and `-o -` streams to stdout (`logcompressor decompress app.lzar -o - | grep timeout`). Line endings, blank lines, bytes that are not UTF-8 and a missing final newline all come back exactly as they were. The result is checked against a checksum of the original stored in the archive; if it does not match, the command fails with exit code 1 and the partial output is deleted. An existing file is never overwritten unless you pass `--force`. Memory use stays bounded whatever the size of the log.
- **`verify`: check archives without writing anything.** `logcompressor verify archives/*.lzar` checks every checksum in each archive and rebuilds each log in memory to compare it with the original's checksum, then prints `OK` or `FAILED` per archive and exits with 1 if any failed (handy in cron or CI after archiving). `--quick` skips the rebuild.
- **`info`: what an archive holds.** Original and compressed size, ratio, line and template counts, time range, format and app version, dictionary. `--templates N` also lists the N templates with the most lines; `--json` prints the same as one JSON object.
- `decompress`, `verify` and `info` read everything they need from the archive, so they work without an active configuration and do not print `Using configuration: …`. They exit with 0 on success and 1 on any error. They do not send telemetry.

### Changed

- **One file per `compress` run.** `compress` now writes a single archive, `<input-name>.lzar`, in the output directory (`app.log` → `app.lzar`; `app-2.lzar`, `app-3.lzar`, … if the name is taken, so nothing is ever overwritten) instead of a timestamped folder with two files per log template. It is one thing to copy, move, share or delete, and small logs take far less disk space (often half).
- The archive now also records the original line order, so the original log can be rebuilt byte for byte with `decompress`, and checksums for every part of it, so damage is detected instead of silently returning fewer results. On logs with a very irregular line order this makes archives somewhat larger (about 6 % on our synthetic benchmark; under 1 % on real AWS Lambda logs).
- The reported compressed size and space savings are now those of the whole archive file, index included.
- **Logs with thousands of distinct message templates compress fast and well.** Frequent templates still get grouped on their own; rare ones now share a few larger groups instead of being cut into tiny pieces. On a 1 GB log with 20,000 templates, `compress` goes from about 10 minutes to 16 seconds, the archive from 755 MB to 164 MB (84.7 % saved instead of 29.7 %), and `decompress` from 83 seconds and 3.3 GB of memory to 1.5 seconds and 235 MB. Logs with fewer than about 450 templates are compressed exactly as before.
- `decompress`, `verify` and `info` no longer load the parts of the archive index that only `search` uses, so they start faster and need less memory on large archives.
- Each archive keeps a copy of the configuration it was written with (without the output directory) and the input file's name (without its directory). `search` reads each archive with its own configuration, so changing or switching the active configuration no longer affects archives you already have.
- `search` and `serve` read every `.lzar` archive in the output directory and below it. A run interrupted by Ctrl-C or a crash leaves an `<name>.lzar.partial` file, which is never read and is safe to delete.

### Compatibility

- Archives written by 0.x (timestamped folders of `.lzstd` and `.zidx` files) are still searched by `search` and `serve`, alone or in the same output directory as new `.lzar` archives. They cannot be decompressed, verified or described by `info`, because 0.x did not record the line order: those commands say so and exit with 1. Compress the original logs again to get an archive that can. Archives written by this release cannot be read by 0.x.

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
