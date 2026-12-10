# Privacy and telemetry

Starting with v0.2.0, `logcompressor` sends anonymous usage statistics. This page lists exactly what is sent, what never is, how it is stored, and how to turn it off.

**Short version:** a random ID, the command you ran, whether it worked, and rough size/time ranges. Never paths, file names, search queries, log contents or anything that identifies you or your machine. Turn it off with `logcompressor telemetry off`.

## Why it exists

`logcompressor` is built and maintained by one person. Without telemetry there is no way to know whether anyone uses it, on which platforms, whether it fails, or how much space it actually saves. These numbers decide what gets fixed and which platforms keep getting builds. Nothing is sold or shared, and there are no ads or tracking for marketing.

## When it runs

- **First run:** prints a short notice to stderr and **sends nothing**. Nothing from that run is recorded.
- **Later runs:** after each `compress`, `search`, `serve` or `config` command, one event is written to a local queue file. Queued events are sent at the start of a later run, from a background thread.
- It never prints to stdout, never changes the exit code and never slows the command down: the program waits at most 200 ms for the upload when it exits, then gives up. Network errors are ignored silently and the events stay queued (at most 100; older ones are dropped).
- `generate` and `telemetry` send nothing.

## New-version notice

When telemetry is on, the server's reply to an upload includes the latest released version number, and `logcompressor` saves it in `telemetry.json`. If it is newer than the version you run, a later run prints one line to stderr, at most once a day:

```
logcompressor 0.3.0 is available (you have 0.2.0): https://github.com/InigoRomero/logzstd-Log-Compressor/releases/latest
```

It is never printed to stdout, nor when stderr is not a terminal (pipes, scripts, CI). It needs no extra request and sends nothing extra: it rides on the upload described above. With telemetry off there is no upload, so there is no notice either.

## What is collected

One event per command, with these fields and nothing else:

| Field | What it is | Possible values |
| --- | --- | --- |
| `eventId` | Random ID for this event, so a retried upload is not counted twice | random UUID |
| `installKey` | Random ID created on your machine the first time. Not derived from your hardware, user or anything else | random UUID |
| `telemetrySchemaVersion` | Format version of the event | `2` |
| `appVersion` | `logcompressor` version | e.g. `0.2.0` |
| `os` | Operating system | `linux`, `windows`, `macos`, `unknown` |
| `arch` | CPU architecture | `x86_64`, `aarch64`, `unknown` |
| `isCi` | Whether the `CI` environment variable is set, so automated runs can be told apart | `true`, `false` |
| `eventName` | Kind of event | `command` |
| `command` | Command you ran | `compress`, `search`, `serve`, `config` |
| `status` | Whether it worked | `success`, `error` |
| `errorCode` | Only on errors: a fixed category, never the error message | `INPUT_NOT_FOUND`, `DICT_MISSING`, `CONFIG_NOT_FOUND`, `INVALID_CONFIG`, `PERMISSION_DENIED`, `PORT_IN_USE`, `IO_ERROR`, `INTERNAL` |
| `durationBucket` | How long it took, as a range | `<100ms`, `100ms-1s`, `1s-10s`, `10s-60s`, `1m-10m`, `10m+` |
| `inputSizeBucket` | Only for a successful `compress`: input size, as a range | `<1MB`, `1MB-10MB`, `10MB-100MB`, `100MB-1GB`, `1GB-10GB`, `10GB-100GB`, `100GB+` |
| `compressionRatioBucket` | Only for a successful `compress`: space saved, as a range | `<50%`, `50-60%`, `60-70%`, `70-80%`, `80-90%`, `90%+` |
| `savedBytesBucket` | Only for a successful `compress`: bytes saved, as a range | `<10MB`, `10MB-100MB`, `100MB-1GB`, `1GB-10GB`, `10GB-100GB`, `100GB+` |

Every range includes its lower bound and excludes its upper one (`1MB-10MB` means at least 1 MB and less than 10 MB). Sizes are never sent exactly.

An example event, in exactly the form it is sent, after compressing a 250 MB log:

```json
{
  "eventId": "0b7c6a52-6f0e-4d0a-9a4e-3f1c2d8e5b71",
  "installKey": "e3a1f2d4-8c5b-4e7a-b9d0-1f2e3a4b5c6d",
  "telemetrySchemaVersion": 2,
  "appVersion": "0.2.0",
  "os": "linux",
  "arch": "x86_64",
  "isCi": false,
  "eventName": "command",
  "command": "compress",
  "status": "success",
  "durationBucket": "10s-60s",
  "inputSizeBucket": "100MB-1GB",
  "compressionRatioBucket": "80-90%",
  "savedBytesBucket": "100MB-1GB"
}
```

Events are sent over HTTPS to `https://telemetry.logcompressor.com/v1/events` as `{"events": [...]}`. The only other thing in the request is the `User-Agent: logcompressor/<version>` header. You can read the pending events yourself in the queue file (see [Local files](#local-files)).

## What is never collected

None of this ever leaves your machine:

- file paths or file names
- search queries or patterns
- log contents
- the contents of your config
- hostname, user name, MAC address or any other machine identifier
- exact sizes
- error messages (only the fixed category above)

## How it is stored

- **Your ID stays pseudonymous.** The server never stores `installKey` as sent: it keeps only `HMAC-SHA256(installKey, secret)`, a keyed hash that cannot be turned back into your ID without the server's secret.
- **No IP addresses.** Your IP is not stored in the database, and request logging that would record it is turned off on the server.
- **13 months.** Events older than 13 months are deleted automatically every day, and so is the per-install summary (first/last seen, first/last version, OS, architecture) of any install not seen for 13 months.
- **Where.** The service runs on Cloudflare Workers with a Cloudflare D1 database. Only the maintainer has access to the data, and only aggregated numbers (installs, commands, platforms, error rates, space saved) are looked at.

## How to turn it off

Any one of these is enough:

| Method | Effect |
| --- | --- |
| `logcompressor telemetry off` | Turns it off for this user and deletes the events still queued. `logcompressor telemetry on` turns it back on. |
| `LOGCOMPRESSOR_TELEMETRY=0` | Turns it off for any run where the variable is set (`1` turns it on, overriding the setting above). |
| `DO_NOT_TRACK=1` | Turns it off, and wins over everything else. |

`logcompressor telemetry status` shows whether it is on, why, where the local files are and how many events are pending.

### Local files

Telemetry keeps two files next to the `logcompressor` settings (`config-state.json`):

| Platform | Folder |
| --- | --- |
| macOS / Linux | `~/.config/logzstd-cli/` (or `$XDG_CONFIG_HOME/logzstd-cli/`) |
| Windows | `%APPDATA%\logzstd-cli\` |

- `telemetry.json`: your random `installId`, whether telemetry is on, and the latest version the server reported (with when it was received and when the notice was last shown).
- `telemetry-queue.ndjson`: events not sent yet, one JSON object per line.

`LOGZSTD_STATE_DIR` or `LOGZSTD_STATE_FILE` move them along with the settings. `logcompressor telemetry status` prints their exact paths.

Deleting both files resets telemetry: the next run shows the notice again and creates a new random ID, with no link to the old one. To stop sending, turn telemetry off as above rather than deleting the files.

## Questions and deletion

Open an issue at [github.com/InigoRomero/logzstd-Log-Compressor/issues](https://github.com/InigoRomero/logzstd-Log-Compressor/issues).

To have your data deleted, include the `installId` from your `telemetry.json` in the issue. It is a random number that says nothing about you, so posting it publicly is safe. Every event and summary stored for it will be deleted. Then run `logcompressor telemetry off`, or delete both local files to start over with a new ID.

## Changes to this policy

Any change to what is collected will be listed in [CHANGELOG.md](CHANGELOG.md), and this page updated, in the release that ships it.
