# Screenshots

This folder hosts the images embedded in the public-facing `README.md`. Recommended specs:

| File | Used in | Recommended size | Notes |
| --- | --- | --- | --- |
| `web-viewer.png` | Hero image and demo section | 1600×900 px, PNG | Capture of `logcompressor serve` showing a populated results table. Dark theme preferred. |

## Capture tips

- macOS: `Cmd+Shift+5` → "Capture Selected Window" → check **Show Mouse Cursor** off.
- Use a font like *JetBrains Mono* or *Fira Code* with 14–16pt for terminal captures.
- For the web viewer, run on `1440×900` viewport and zoom out to 90% so more columns fit.
- Strip personal data — paths under `/Users/<name>/...` are usually fine to keep, but redact tokens / emails.

## Optional extras

- `architecture.svg` — high-level diagram (timestamp → tokenizer → block writer → search engine).
- `benchmark.png` — a small chart of compression ratios across sample logs.

Both are referenced in `README.md` only if present; absence won't break anything.
