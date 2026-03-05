# Getting Started

## Installation

### From source

```bash
git clone https://github.com/Mavwarf/places.git
cd places

# CLI
cd cmd/places && go build -o places.exe .

# Desktop app (optional)
cd cmd/places-app && go build -tags production -ldflags "-X main.version=$(git describe --tags --always) -X 'main.buildTime=$(date -u '+%Y-%m-%d %H:%M UTC')' -H windowsgui" -o places-app.exe .
```

Copy both binaries somewhere on your `PATH`:

```bash
cp places.exe C:\dev\tools\cli\     # Windows
cp places.exe /usr/local/bin/        # Linux/macOS
```

If using the desktop app, place `places-app.exe` next to `places.exe`.

### Requirements

- Go 1.24+ (to build from source)
- Bash, Zsh, PowerShell, or cmd.exe

## Shell setup

`places` cannot change your shell's directory directly (child process limitation). The shell hook installs a `p` wrapper function that calls `places` and performs the actual `cd`.

### Quick setup (recommended)

```bash
places init
```

This auto-detects your shell, installs the `p` hook, and on Windows also creates `p.bat` for cmd.exe. Follow the printed instructions to reload your profile.

### Manual setup by shell

**Bash / Zsh:**
```bash
places shell-hook install
source ~/.bashrc    # or source ~/.zshrc
```

**PowerShell** (requires one-time execution policy):
```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
places shell-hook install
. $PROFILE
```

**cmd.exe:**
```
places shell-hook install --shell cmd
```

### Multiple shells

Install for specific shells using `--shell`:

```bash
places shell-hook install --shell bash
places shell-hook install --shell powershell
places shell-hook install --shell cmd
```

## Your first bookmark

```bash
# Navigate to a project
cd ~/projects/my-api

# Save it with a name
p add api

# Go somewhere else
cd /tmp

# Jump back instantly
p api
```

That's it. The directory is saved permanently in `~/.config/places/places.json`.

## What's next

- **[Use Cases](Use-Cases)** — see how places fits into real workflows
- **[CLI Reference](CLI-Reference)** — all available commands
- **[Desktop App](Desktop-App)** — launch the GUI with `p app`
