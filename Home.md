# places

**A single-binary directory bookmark manager for the command line.** Save directories with shortcut names and jump to them instantly from any terminal — with fuzzy matching, usage tracking, and a desktop app.

Switching between project directories means typing long paths or hunting through `cd` history. `places` lets you save a directory once and jump back to it from anywhere with `p <name>`.

## Feature highlights

- **Instant navigation** — `p api` jumps to your API project from anywhere
- **Fuzzy matching** — `p ap` works too if there's only one match
- **Interactive picker** — just type `p` to browse all places with arrow keys
- **Usage tracking** — per-place stats (use count, last used, date added)
- **Tags** — organize places with tags (`--tag work`), filter with `p list --tag work`, tag badges and filter bar in the desktop app
- **Favorites** — mark places with `p fav`, filter with `p list --fav`, star toggle and filter button in the desktop app
- **Desktop app** — Wails v2 GUI with sorting, action buttons, virtual desktop switching, Claude Code integration, system tray, screenshot mode, and 6 color themes
- **Shell hooks** — transparent `p()` wrapper for Bash, Zsh, PowerShell, and cmd.exe
- **Zero dependencies** — single Go binary, stdlib only (CLI)
- **Cross-platform** — Windows, macOS, Linux

## Quick start

```bash
# Install shell hook (one-time)
places init

# Save your current directory
p add api

# Jump back from anywhere
p api

# Browse interactively
p
```

## Desktop app

`p app` launches a native desktop GUI with:

- Action buttons to open **PowerShell**, **Claude Code**, **cmd**, or **Explorer** at any saved directory
- Sortable place list (by name, most used, last used, date added)
- Add and remove places from the GUI
- Shared config — changes sync with the CLI
- System tray — stays running in the background, double-click to reopen, right-click for quick actions

## Wiki contents

- **[Getting Started](Getting-Started)** — installation, shell setup, first bookmark
- **[Use Cases](Use-Cases)** — real-world workflows and why you'd use places
- **[CLI Reference](CLI-Reference)** — all commands with examples
- **[Desktop App](Desktop-App)** — GUI features and usage
- **[Shell Hooks](Shell-Hooks)** — how the `p` wrapper works, multi-shell setup

## Links

- [GitHub Repository](https://github.com/Mavwarf/places)
- Created by [Thomas Häuser](https://mavwarf.netlify.app/)
