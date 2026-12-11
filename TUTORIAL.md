# Tutorial

A guided tour through `logcompressor`, from installing it to running advanced searches and serving the web viewer. By the end you will have compressed your first log, run several types of search, plugged it into a `jq` pipeline, and triaged matches in the browser.

> **What this tutorial is.** A practical, copy-pasteable walkthrough.
> **What it is not.** An exhaustive flag-by-flag reference — for that, see [INSTALL.md](INSTALL.md) and the in-CLI `--help`.

---

## Table of contents

1. [Before you start](#1-before-you-start)
2. [Lesson 1 — Your first compression](#2-lesson-1--your-first-compression)
3. [Lesson 2 — Basic search](#3-lesson-2--basic-search)
4. [Lesson 3 — Filtering by time and level](#4-lesson-3--filtering-by-time-and-level)
5. [Lesson 4 — Multiple patterns and case handling](#5-lesson-4--multiple-patterns-and-case-handling)
6. [Lesson 5 — Output formats and pipelines](#6-lesson-5--output-formats-and-pipelines)
7. [Lesson 6 — The web viewer](#7-lesson-6--the-web-viewer)
8. [Lesson 7 — Working with multiple log types](#8-lesson-7--working-with-multiple-log-types)
9. [Lesson 8 — Writing a config for a new log shape](#9-lesson-8--writing-a-config-for-a-new-log-shape)
10. [Lesson 9 — Tuning for big files](#10-lesson-9--tuning-for-big-files)
11. [Lesson 10 — Inspecting, checking and restoring archives](#11-lesson-10--inspecting-checking-and-restoring-archives)
12. [Cheatsheet](#12-cheatsheet)

---

## 1. Before you start

You need:

- `logcompressor` installed and on your `$PATH`. If not, follow [INSTALL.md](INSTALL.md) first — it takes 2 minutes.
- A text log file to play with. If you don't have one handy, generate one:

   ```bash
   mkdir -p logs
   for i in {1..10000}; do
     ts=$(date -v"-${i}M" +"%Y-%m-%dT%H:%M:%S" 2>/dev/null || date -d "${i} minutes ago" +"%Y-%m-%dT%H:%M:%S")
     lvl=$(shuf -e DEBUG INFO INFO WARN ERROR -n1)
     svc=$(shuf -e auth-service user-service payment-gateway -n1)
     uid=$((RANDOM % 9999))
     msg=$(shuf -e "Session expired" "Login failed" "Payment processed" "Connection reset" -n1)
     echo "$ts [$lvl] ($svc) user_id: $uid - $msg" >> logs/demo.log
   done
   wc -l logs/demo.log
   ```

Verify the CLI is reachable:

```bash
logcompressor --help
```

You should see a list of subcommands: `config`, `compress`, `search`, `decompress`, `verify`, `info`, `serve`, `telemetry`, `help`.

## 2. Lesson 1 — Your first compression

### 2.1 Picking a config

`logcompressor` needs to know how to parse your log lines. Configs live as JSON files, typically under `configs/`. A minimal config for our demo log looks like this:

```json
{
  "output": "logs/compressed/demo",
  "parse_rules": {
    "pattern": "^(?<timestamp>\\S+) \\[(?<level>[A-Z]+)\\] \\((?<origin>[^)]+)\\) user_id: (?<user_id>\\d+) - (?<message>.*)$",
    "timestamp_format": "YYYY-MM-DDTHH:mm:ss"
  },
  "columns": [
    { "key": "timestamp", "label": "Date",    "type": "datetime", "sortable": true },
    { "key": "level",     "label": "Level",   "type": "string", "filter": ["DEBUG", "INFO", "WARN", "ERROR"] },
    { "key": "origin",    "label": "Service", "type": "string" },
    { "key": "user_id",   "label": "User",    "type": "number" },
    { "key": "message",   "label": "Message", "type": "text" }
  ],
  "display": {
    "default_sort": "timestamp",
    "default_order": "desc",
    "column_order": ["timestamp", "level", "origin", "user_id", "message"]
  },
  "compression": {
    "include_metadata_keys": ["timestamp", "level", "origin", "user_id"],
    "text_field": "message"
  }
}
```

Save it as `configs/demo.json` and tell the CLI to use it:

```bash
logcompressor config ./configs/demo.json
# → Active configuration updated to: /abs/path/configs/demo.json
```

From now on every subcommand uses this config until you switch.

### 2.2 Running compression

```bash
logcompressor compress --input logs/demo.log
```

You'll see something like:

```
Using configuration: /abs/path/configs/demo.json
Analyzing logs from "/abs/path/logs/demo.log"...
Detected 60 log templates.

Total original size:     0.85 MB | Compressed:     0.09 MB | Space savings: 89.41%
Compression finished in 38.21ms
Archive saved to "/abs/path/logs/compressed/demo/demo.lzar"
```

What just happened:

- **60 log templates** were extracted. The tokenizer collapsed all lines that differ only in their `user_id` / timestamp / level value into a few shared templates.
- The data was Zstd-compressed using a shared dictionary into a single archive file, together with a search index and the original line order.
- The archive is `config.output/<input name>.lzar`. Compressing the same file again creates `demo-2.lzar`, `demo-3.lzar`, …; nothing is overwritten.

### 2.3 Inspect the output

```bash
ls logs/compressed/demo/
```

```
demo.lzar
```

One file per `compress` run: copy it, move it or attach it to a ticket as is. `search` reads every `.lzar` file in `config.output` (and below it).

## 3. Lesson 2 — Basic search

### 3.1 Literal search

```bash
logcompressor search -F "Session expired"
```

`-F` means *fixed string* — no regex magic. The CLI prints a one-line summary:

```
Results printed: 2517 | Files scanned: 60 | Engine time: 4.1ms | ...
Search results saved to: /abs/path/result.json
```

The matches are written to `result.json` in the current directory, as a JSON array.

### 3.2 Regex search

Drop the `-F`:

```bash
logcompressor search "Session (expired|failed)"
```

Same speed, different intent. Anything that the Rust `regex` crate accepts works.

### 3.3 Reading the results

Each match looks like this:

```json
{
  "path": "/abs/path/logs/compressed/demo/demo.lzar",
  "line": "2026-05-12T15:01:05 [ERROR] (auth-service) user_id: 2834 - Session expired",
  "metadata": {
    "timestamp": "2026-05-12T15:01:05",
    "level": "ERROR",
    "origin": "auth-service",
    "user_id": "2834",
    "message": "Session expired"
  }
}
```

`metadata` is filled by your `parse_rules.pattern`. The keys are exactly your named regex groups.

## 4. Lesson 3 — Filtering by time and level

### 4.1 Time ranges

```bash
# An entire day
logcompressor search "." --from 2026-05-12 --to 2026-05-12

# A precise window
logcompressor search "." \
  --from 2026-05-12T08:00:00 \
  --to   2026-05-12T18:00:00
```

Date-only values like `2026-05-12` mean *the whole day*: `--from 2026-05-12` starts at `00:00:00.000`, `--to 2026-05-12` ends at `23:59:59.999`.

You can combine **two disjoint ranges** in one query:

```bash
logcompressor search "panic" \
  --from  2026-05-10T00:00:00 --to  2026-05-10T08:00:00 \
  --from2 2026-05-11T20:00:00 --to2 2026-05-11T23:59:59
```

This is an OR: matches falling into *either* window are returned.

### 4.2 Level filter

```bash
logcompressor search "." --level ERROR
logcompressor search "." --level ERROR --level WARN
```

Repeat `--level` for an OR. Values are upper-cased internally, so `--level error` and `--level ERROR` are equivalent.

### 4.3 Combining filters

```bash
logcompressor search "Session" \
  --level ERROR \
  --from 2026-05-12T12:00:00 --to 2026-05-12T18:00:00
```

All filters AND together: line must contain "Session", be at ERROR level, *and* fall in the time window.

## 5. Lesson 4 — Multiple patterns and case handling

### 5.1 Multiple patterns with `-e`

```bash
logcompressor search -F -e "Session expired" -e "Login failed"
```

Returns the union: lines matching *either* string. You can mix `-F` with multiple `-e` patterns to OR several literals.

### 5.2 Word-boundary matching

```bash
logcompressor search -w "error"
```

Matches `error` and `error:` but not `errorless`.

### 5.3 Case handling

Three modes, from most lenient to strictest:

| Flag | Behaviour |
| --- | --- |
| `-i, --ignore-case` | Always case-insensitive. |
| `-S, --smart-case` | Case-insensitive if your pattern has no uppercase letters; case-sensitive otherwise. |
| (none) | Case-sensitive. |

Examples:

```bash
logcompressor search -i "error"      # matches Error / ERROR / eRRor
logcompressor search -S "error"      # same as -i (no upper in pattern)
logcompressor search -S "Error"      # case-sensitive (pattern has 'E')
```

`-S` is the sane default for interactive use; `-i` is fine for scripts.

## 6. Lesson 5 — Output formats and pipelines

### 6.1 The default: `result.json`

Without any output flag, search writes to `result.json` (a JSON array) in your CWD. This is what the web viewer reads, so you usually leave it alone.

### 6.2 Custom file

```bash
logcompressor search "panic" --output reports/2026-05-12-panics.json
```

If the extension is `.json`, the file is written as a self-extending JSON array (valid at every moment). Anything else gets NDJSON (one object per line).

```bash
logcompressor search "panic" --output reports/panics.ndjson
```

### 6.3 Stream to stdout

```bash
logcompressor search "panic" --stdout
```

NDJSON straight to stdout — perfect for pipelines:

```bash
logcompressor search "Session expired" --stdout \
  | jq -r '.metadata | "\(.timestamp) [\(.origin)] user=\(.user_id)"' \
  | head -10
```

```
2026-05-12T15:01:05 [auth-service] user=2834
2026-05-12T14:58:11 [auth-service] user=129
2026-05-12T14:55:39 [user-service] user=7783
...
```

For pretty-printed JSON arrays:

```bash
logcompressor search "panic" --stdout --pretty
```

### 6.4 Counting matches without storing them

```bash
logcompressor search "ERROR" --stdout | wc -l
```

NDJSON: one JSON object = one line, so `wc -l` is your hit count.

## 7. Lesson 6 — The web viewer

The CLI is great for scripts. For interactive triage, the viewer is faster.

### 7.1 Launch

```bash
logcompressor serve --port 8081
```

You'll see:

```
Local HTTP server ready at http://127.0.0.1:8081/
Search directory: "logs/compressed/demo"
```

It auto-opens your browser. If it doesn't, navigate manually to `http://127.0.0.1:8081/`. On a machine without a browser, add `--no-open`.

### 7.2 What you get

- A search bar (regex by default).
- Date pickers for `from` / `to`.
- Level checkboxes (built from the `filter` array in your config's `level` column).
- Filters for any other column you declared (`origin`, `user_id`, etc.).
- A paginated results table.

### 7.3 Live editing

The config is read **once** at startup. If you edit `configs/demo.json` while the server is running, you must restart `serve` for the changes to apply:

```
Ctrl-C
logcompressor serve --port 8081
```

If the results table shows rows with empty cells, your `parse_rules.pattern` no longer matches. Quick diagnostic:

```bash
curl -s 'http://127.0.0.1:8081/api/search?q=.&page_size=1' | jq '.hits[0].metadata'
```

If you see `{}`, fix the regex and restart.

## 8. Lesson 7 — Working with multiple log types

Different log shapes need different configs. Drop one JSON per log shape under `configs/` and switch with:

```bash
logcompressor config nginx     # → configs/nginx.json
logcompressor config app       # → configs/app.json
logcompressor config /etc/logcompressor/prod.json
```

To see the current active config:

```bash
logcompressor config
# → Active configuration: /abs/path/configs/nginx.json
```

Each config has its own `output` directory, so the compressed archives stay independent. A common layout:

```
configs/
├── app.json          → logs/compressed/app
├── nginx.json        → logs/compressed/nginx
└── postgres.json     → logs/compressed/postgres
```

Switching is instant — no recompression needed. `search` and `serve` always operate on the active config's `output`.

## 9. Lesson 8 — Writing a config for a new log shape

Walking through one full example. Suppose your log looks like:

```
[2026-05-12 10:23:45.123] WARN  router=api-v2 latency_ms=128 status=499 path=/v1/users/9821
[2026-05-12 10:23:45.456] INFO  router=api-v2 latency_ms=12  status=200 path=/health
```

### Step 1 — Identify the parts

| Part | Name | Example |
| --- | --- | --- |
| `[...]` | timestamp | `2026-05-12 10:23:45.123` |
| word after `]` | level | `WARN`, `INFO` |
| `router=...` | router | `api-v2` |
| `latency_ms=...` | latency_ms | `128` |
| `status=...` | status | `499` |
| `path=...` | path | `/v1/users/9821` |

### Step 2 — Write the regex

Named groups for every part:

```regex
^\[(?<timestamp>[^\]]+)\] (?<level>\w+)\s+router=(?<router>\S+) latency_ms=(?<latency_ms>\d+) status=(?<status>\d+) path=(?<path>\S+)$
```

Test it on the [Rust regex playground](https://rustexp.lpil.uk/) or with `logcompressor search` after compressing a small sample.

### Step 3 — Assemble the config

```json
{
  "output": "logs/compressed/api",
  "parse_rules": {
    "pattern": "^\\[(?<timestamp>[^\\]]+)\\] (?<level>\\w+)\\s+router=(?<router>\\S+) latency_ms=(?<latency_ms>\\d+) status=(?<status>\\d+) path=(?<path>\\S+)$",
    "timestamp_format": "YYYY-MM-DD HH:mm:ss.SSS"
  },
  "columns": [
    { "key": "timestamp",  "label": "Date",    "type": "datetime", "sortable": true },
    { "key": "level",      "label": "Level",   "type": "string", "filter": ["DEBUG", "INFO", "WARN", "ERROR"] },
    { "key": "router",     "label": "Router",  "type": "string" },
    { "key": "status",     "label": "Status",  "type": "number", "sortable": true },
    { "key": "latency_ms", "label": "Latency", "type": "number", "sortable": true },
    { "key": "path",       "label": "Path",    "type": "string" }
  ],
  "display": {
    "default_sort": "timestamp",
    "default_order": "desc",
    "column_order": ["timestamp", "level", "status", "latency_ms", "router", "path"]
  },
  "compression": {
    "include_metadata_keys": ["timestamp", "level", "router", "status"],
    "text_field": "path"
  }
}
```

### Step 4 — Activate and compress

```bash
logcompressor config ./configs/api.json
logcompressor compress --input logs/api.log --level 5
```

If the `Detected N log templates` number is much higher than the actual variety of your messages (say, hundreds instead of dozens), the tokenizer is leaving identifiers as literals. Two fixes:

1. **Add a `variables` rule** for identifiers without digits:

   ```json
   "parse_rules": {
     "pattern": "...",
     "variables": [
       { "name": "uuid_like", "regex": "[a-f0-9]{8}-[a-f0-9]{4}-[a-f0-9]{4}-[a-f0-9]{4}-[a-f0-9]{12}" }
     ]
   }
   ```

2. **Override `delimiters`** if your log uses exotic separators (rare):

   ```json
   "parse_rules": {
     "pattern": "...",
     "delimiters": " \t,;|()[]{}\"<>=~"
   }
   ```

Both are optional. The defaults cover ~95% of real-world logs.

## 10. Lesson 9 — Tuning for big files

### 10.1 Compression level

```bash
logcompressor compress --input logs/big.log --level 19
```

| Level | Speed | Ratio | When to use |
| --- | --- | --- | --- |
| `1`–`5` | Fast | Good | Daily / hot data. **Default is 5.** |
| `9`–`12` | Medium | Better | Weekly archives. |
| `19`–`22` | Slow | Best | Long-term cold storage. |

The range is `-7..=22` (negative levels are very fast / low ratio).

### 10.2 Threads

```bash
logcompressor --threads 8 compress --input logs/big.log
```

`--threads` is a **global** flag (it goes before the subcommand) and applies to both compression and search. On a quad-core laptop, `--threads 4` is usually optimal.

For Zstd's own internal parallelism per encoder:

```bash
logcompressor compress --input logs/big.log --level 19 --encoder-workers 4
```

Only worth using at `--level >= 19` with large blocks.

### 10.3 Search at scale

`search` is already parallelised over `.zidx` files. The pruning logic (time range, level, bloom) skips entire blocks before decompressing, so a search over 5 GB compressed often touches only a few hundred MB of actual data.

If a query returns millions of rows, the bottleneck is **serialisation**, not search. Two tricks:

```bash
# Stream to /dev/null to measure raw engine speed
logcompressor search "." --stdout > /dev/null

# Page the results explicitly
logcompressor search "ERROR" --output /tmp/errors.json
jq 'length' /tmp/errors.json
```

## 11. Lesson 10 — Inspecting, checking and restoring archives

An archive is not a one-way street: everything you compress can be described, checked and turned back into the original file. None of these commands needs the active configuration (the archive carries its own copy), and none of them changes the archive.

### 11.1 What is in an archive: `info`

```bash
logcompressor info logs/compressed/demo/demo.lzar --templates 3
```

```
Archive:      logs/compressed/demo/demo.lzar
Format:       1.0 (written by logcompressor 0.4.0 on 2026-12-10T16:32:22Z)
Source:       demo.log
Size:         253,293 bytes (253.29 KB) -> 137,039 bytes (137.04 KB) (1.85x, 45.90% saved)
Lines:        3,000
Templates:    301 (301 streams, 301 blocks)
Time range:   2025-10-01T00:05:50Z -> 2025-10-29T22:26:24Z
Dictionary:   0x68b0d443
Line order:   recorded (can be decompressed)

Top 3 templates by lines:
       lines           bytes  template
          18           1,476  [DEBUG] (user-service) user_id: {} - Order shipment delayed
          17           1,445  [DEBUG] (payment-gateway) user_id: {} - Background job started
          17           1,309  [DEBUG] (user-service) user_id: {} - New order created
```

`--templates N` is a quick way to get to know a log you have never seen: the templates with the most lines are usually the noise you want to filter out, or the errors you are looking for. Times are in UTC. Add `--json` to get the same as one JSON object, e.g. `logcompressor info demo.lzar --json | jq .line_count`.

### 11.2 Is it intact? `verify`

```bash
logcompressor verify logs/compressed/demo/*.lzar
```

```
OK      logs/compressed/demo/demo.lzar (3,000 lines, 301 blocks, 253,293 bytes rebuilt and matched)
```

`verify` checks every checksum in each archive and rebuilds the log in memory to compare it with the checksum of the original, without writing anything. A damaged or truncated archive prints `FAILED` and the reason; the command checks the remaining archives and then exits with code 1, so it fits in a cron job or a CI step after archiving. `--quick` checks the checksums only, without rebuilding the log (much faster on big archives).

### 11.3 Getting the original back: `decompress`

```bash
logcompressor decompress logs/compressed/demo/demo.lzar               # writes logs/compressed/demo/demo.log
logcompressor decompress logs/compressed/demo/demo.lzar -o demo.log   # anywhere you like
logcompressor decompress logs/compressed/demo/demo.lzar -o - | less   # to stdout
```

The output is identical to the file you compressed, byte for byte: line endings (`\r\n` too), blank lines, bytes that are not valid UTF-8 and a missing final newline are all kept. `decompress` compares the result with the checksum stored in the archive; if they differ it exits with code 1 and deletes what it wrote. It refuses to overwrite an existing file unless you add `--force`. Piping into `head` or `grep -m 1` is fine: when the reader stops, `decompress` stops quietly.

Archives written by logcompressor 0.x (timestamped folders of `.lzstd` files) did not record the line order. `search` still reads them, but `decompress`, `verify` and `info` refuse them with a message saying so: compress the original log again to get an archive you can restore.

## 12. Cheatsheet

```bash
# Setup
logcompressor config ./configs/myapp.json    # switch active config
logcompressor config                         # print active config

# Compress
logcompressor compress --input logs/app.log                          # default level 5
logcompressor compress --input logs/app.log --level 19 --threads 8   # max compression

# Search — literal
logcompressor search -F "Session expired"
logcompressor search -F -e "Session expired" -e "Login failed"       # OR of literals

# Search — regex
logcompressor search "user_id: \d{4,}"
logcompressor search -S "panic"                                      # smart-case

# Search — filters
logcompressor search "." --level ERROR --level WARN
logcompressor search "." --from 2026-05-01 --to 2026-05-12
logcompressor search "." --from 2026-05-12T10:00:00 --to 2026-05-12T18:00:00

# Search — output
logcompressor search "panic" --stdout                                # NDJSON to stdout
logcompressor search "panic" --stdout --pretty                       # indented JSON array
logcompressor search "panic" --output report.json                    # JSON array file
logcompressor search "panic" --output report.ndjson                  # NDJSON file
logcompressor search "panic" --stdout | jq '.metadata'               # pipe to jq

# Web viewer
logcompressor serve --port 8081

# Archives
logcompressor info logs/compressed/app.lzar --templates 10           # what is inside
logcompressor verify logs/compressed/*.lzar                          # check for damage
logcompressor decompress logs/compressed/app.lzar -o app.log         # original file back
logcompressor decompress logs/compressed/app.lzar -o - | grep panic  # to stdout
```

That's all you need for 95% of daily work. For internals, edge cases and the full configuration reference, the in-CLI `--help` on every subcommand is your friend:

```bash
logcompressor search --help
logcompressor compress --help
```

Happy compressing.
