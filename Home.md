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
- **Notes** — attach descriptions to places (`p note api "billing API"`), shown as subtitles in the dashboard
- **Custom actions** — define shell command templates and assign to specific places; buttons appear in the dashboard and tray
- **Desktop app** — Wails v2 GUI with one-click terminal launching, inline editing, git status, sorting, filtering, drag-and-drop, custom actions, virtual desktop switching, import/export, Claude Code integration, system tray, screenshot mode, global hotkey, and 6 color themes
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

- **Action buttons** — open PowerShell, Claude Code, cmd, VS Code, or Explorer at any saved directory
- **Custom actions** — user-defined buttons per place (e.g. JetBrains IDEs, Godot)
- **Sorting** — by name, most used, last used, date added, or frecency
- **Filtering** — tag chips (left-click include, right-click exclude), ★ favorites, Git dirty, text search, and Clear button
- **Git status** — auto-fetches on startup; green/yellow/red badges per place
- **Inline editing** — click a name, path, or note to edit it directly
- **Notes** — text descriptions shown as subtitles below the path
- **Drag-and-drop** — drop folders from Explorer to add places
- **Import/Export** — one-click backup and restore from the sort bar
- **Virtual desktops** — assign places to desktops; tools launch on the correct desktop
- **Status bar** — place count, build version, and author links always visible
- **System tray** — stays running in the background; double-click to reopen, right-click for quick actions
- **Global hotkey** — Win+Alt+P opens the dashboard from anywhere
- **Always-on-top** — pin button to keep the window above all others
- **Screenshot mode** — anonymize names and paths for sharing
- **6 color themes** — Dark, Light, Nord, Dracula, Solarized, Gruvbox
- **Shared config** — changes sync with the CLI

## Wiki contents

- **[Getting Started](Getting-Started)** — installation, shell setup, first bookmark
- **[Use Cases](Use-Cases)** — real-world workflows and why you'd use places
- **[CLI Reference](CLI-Reference)** — all commands with examples
- **[Desktop App](Desktop-App)** — GUI features and usage
- **[Shell Hooks](Shell-Hooks)** — how the `p` wrapper works, multi-shell setup

## Links

- [GitHub Repository](https://github.com/Mavwarf/places)
- Created by [Thomas Häuser](https://mavwarf.netlify.app/)
