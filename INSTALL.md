# Installation guide

`logcompressor` ships as a single executable plus a small `global.dict` file. Pick the section for your platform — the one-liner in [README.md](README.md) is enough for most people; this guide expands every step in case something doesn't go smoothly.

> **Where do the binaries live?** Every release publishes them as assets on the [GitHub Releases page](https://github.com/InigoRomero/logzstd-Log-Compressor/releases/latest).

---

## macOS

### Option A — quick install (recommended)

```bash
mkdir -p ~/.local/bin

# Download the binary that matches your chip:
#   Apple Silicon (M1/M2/M3/M4) → logcompressor-macos-arm64
#   Intel                       → logcompressor-macos-x86_64
curl -L -o ~/.local/bin/logcompressor \
  https://github.com/InigoRomero/logzstd-Log-Compressor/releases/latest/download/logcompressor-macos-arm64

curl -L -o ~/.local/bin/global.dict \
  https://github.com/InigoRomero/logzstd-Log-Compressor/releases/latest/download/global.dict

chmod +x ~/.local/bin/logcompressor

# Remove macOS quarantine flag so Gatekeeper does not block it
xattr -d com.apple.quarantine ~/.local/bin/logcompressor 2>/dev/null || true

# Add ~/.local/bin to PATH (zsh is default since macOS 10.15)
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
exec $SHELL

logcompressor --help
```

### Option B — install system-wide

Same as above but use `/usr/local/bin` instead of `~/.local/bin`. You'll need `sudo`:

```bash
sudo curl -L -o /usr/local/bin/logcompressor \
  https://github.com/InigoRomero/logzstd-Log-Compressor/releases/latest/download/logcompressor-macos-arm64
sudo curl -L -o /usr/local/bin/global.dict \
  https://github.com/InigoRomero/logzstd-Log-Compressor/releases/latest/download/global.dict
sudo chmod +x /usr/local/bin/logcompressor
sudo xattr -d com.apple.quarantine /usr/local/bin/logcompressor 2>/dev/null || true

logcompressor --help
```

`/usr/local/bin` is on the default `PATH`, so no shell config edits are needed.

> Telemetry: `logcompressor` sends anonymous usage statistics ([PRIVACY.md](PRIVACY.md)). Turn them off with `logcompressor telemetry off`.

### Which Mac do I have?

```bash
uname -m
# arm64  → Apple Silicon → use logcompressor-macos-arm64
# x86_64 → Intel         → use logcompressor-macos-x86_64
```

### "logcompressor cannot be opened because the developer cannot be verified"

The `xattr` command in the install script removes the quarantine flag. If you missed it or want to do it later:

```bash
xattr -d com.apple.quarantine $(which logcompressor)
```

---

## Windows

Open **PowerShell** (not the legacy `cmd.exe`).

### Option A — per-user install (recommended)

```powershell
$InstallDir = "$env:LOCALAPPDATA\Programs\logcompressor"
New-Item -ItemType Directory -Force -Path $InstallDir | Out-Null

Invoke-WebRequest `
  -Uri "https://github.com/InigoRomero/logzstd-Log-Compressor/releases/latest/download/logcompressor-windows-x86_64.exe" `
  -OutFile "$InstallDir\logcompressor.exe"

Invoke-WebRequest `
  -Uri "https://github.com/InigoRomero/logzstd-Log-Compressor/releases/latest/download/global.dict" `
  -OutFile "$InstallDir\global.dict"

# Add the install folder to the user PATH (persistent)
$user = [Environment]::GetEnvironmentVariable("Path", "User")
if ($user -notlike "*$InstallDir*") {
    [Environment]::SetEnvironmentVariable("Path", "$user;$InstallDir", "User")
}

Write-Host "Done. Open a new terminal and run: logcompressor --help"
```

> ⚠️ The `PATH` change applies to **new** terminals. Close and reopen PowerShell before running `logcompressor`.

### Option B — system-wide install (requires Administrator)

Open PowerShell **as Administrator** and use a folder under `Program Files`:

```powershell
$InstallDir = "$env:ProgramFiles\logcompressor"
New-Item -ItemType Directory -Force -Path $InstallDir | Out-Null

Invoke-WebRequest -Uri "https://github.com/InigoRomero/logzstd-Log-Compressor/releases/latest/download/logcompressor-windows-x86_64.exe" -OutFile "$InstallDir\logcompressor.exe"
Invoke-WebRequest -Uri "https://github.com/InigoRomero/logzstd-Log-Compressor/releases/latest/download/global.dict" -OutFile "$InstallDir\global.dict"

# Add to the system PATH
$machine = [Environment]::GetEnvironmentVariable("Path", "Machine")
if ($machine -notlike "*$InstallDir*") {
    [Environment]::SetEnvironmentVariable("Path", "$machine;$InstallDir", "Machine")
}
```

> Telemetry: `logcompressor` sends anonymous usage statistics ([PRIVACY.md](PRIVACY.md)). Turn them off with `logcompressor telemetry off`.

### "Windows protected your PC" (SmartScreen)

The first run can be blocked by SmartScreen. Click **More info → Run anyway**, or right-click the file → **Properties** → tick **Unblock** → OK.

---

## Linux

```bash
mkdir -p ~/.local/bin

curl -L -o ~/.local/bin/logcompressor \
  https://github.com/InigoRomero/logzstd-Log-Compressor/releases/latest/download/logcompressor-linux-x86_64
curl -L -o ~/.local/bin/global.dict \
  https://github.com/InigoRomero/logzstd-Log-Compressor/releases/latest/download/global.dict

chmod +x ~/.local/bin/logcompressor
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
exec $SHELL

logcompressor --help
```

The Linux binary is statically linked (musl), so it runs on any x86_64 distribution without extra dependencies.

> Telemetry: `logcompressor` sends anonymous usage statistics ([PRIVACY.md](PRIVACY.md)). Turn them off with `logcompressor telemetry off`.

---

## Verify the install

In a new terminal:

```bash
logcompressor --help
```

You should see the list of subcommands (`config`, `compress`, `search`, `serve`, `help`). If the command is not found, your `PATH` was not picked up — open a **new** terminal window. If that still fails, see [Troubleshooting](#troubleshooting) below.

## Your first run

```bash
# 1) Create a minimal config (see TUTORIAL.md for a walkthrough)
cat > ~/myapp.json <<'EOF'
{
  "output": "compressed",
  "parse_rules": {
    "pattern": "^(?<timestamp>\\S+) (?<level>[A-Z]+) (?<message>.*)$",
    "timestamp_format": "YYYY-MM-DDTHH:mm:ss"
  },
  "columns": [
    { "key": "timestamp", "label": "Date",    "type": "datetime" },
    { "key": "level",     "label": "Level",   "type": "string" },
    { "key": "message",   "label": "Message", "type": "text" }
  ],
  "compression": {
    "include_metadata_keys": ["timestamp", "level"],
    "text_field": "message"
  }
}
EOF

# 2) Activate it
logcompressor config ~/myapp.json

# 3) Compress your log
logcompressor compress --input /path/to/your.log

# 4) Search
logcompressor search "error" --level ERROR

# 5) Launch the web viewer
logcompressor serve --port 8081
```

Open <http://127.0.0.1:8081/template.html> to browse the results. For a full walkthrough see [TUTORIAL.md](TUTORIAL.md).

---

## Updating

Re-run the same install one-liner from [README.md](README.md). It overwrites the binary in place; your configs and compressed archives are untouched.

## Uninstall

### macOS

```bash
rm "$HOME/.local/bin/logcompressor" "$HOME/.local/bin/global.dict"
# Or, if you used the system-wide install:
sudo rm /usr/local/bin/logcompressor /usr/local/bin/global.dict
```

### Windows (PowerShell)

```powershell
Remove-Item "$env:LOCALAPPDATA\Programs\logcompressor" -Recurse -Force
# Or, for the system-wide install (as Administrator):
Remove-Item "$env:ProgramFiles\logcompressor" -Recurse -Force
```

### Clean residual state (both platforms)

`logcompressor` persists the path of your active config so subsequent commands remember it, and keeps its telemetry settings and queue in the same folder. To remove them completely:

- **macOS / Linux**: `rm -rf ~/.config/logzstd-cli`
- **Windows**: `Remove-Item "$env:APPDATA\logzstd-cli" -Recurse -Force`

---

## Troubleshooting

### `command not found: logcompressor` (macOS) or `'logcompressor' is not recognized` (Windows)

`PATH` was not refreshed. Try:

1. Close every terminal window and open a new one.
2. Confirm the install folder is in `PATH`:
   ```bash
   echo $PATH | tr ':' '\n' | grep -i logcompressor   # macOS / Linux
   $env:PATH -split ';'                                # Windows PowerShell
   ```
3. If missing, re-run the `PATH` step from the matching install section above.

### `"<dir>/global.dict" was not found`

The dictionary lives next to the binary, not next to your config. Make sure both files share a folder:

```bash
ls "$(dirname "$(which logcompressor)")"
# Should list: logcompressor  global.dict
```

If `global.dict` is missing, run only the dictionary download line from the install script.

### macOS Gatekeeper still complains after `xattr -d`

Some macOS versions need an explicit allow from System Settings → Privacy & Security → "Allow Anyway". Try running the binary once to trigger the prompt, then click Allow.

### Downloaded binary has 0 bytes or doesn't run

Either the release URL changed or your network blocked the download. Visit the [Releases page](https://github.com/InigoRomero/logzstd-Log-Compressor/releases/latest) directly and download the asset that matches your platform manually, then drop it into the install folder and set `chmod +x` (macOS).
