# Desktop App

The places desktop app is a native GUI built with Wails v2. It provides a visual dashboard for managing places and launching terminals with one click.

## Launch

```bash
p app
```

This starts the app from the CLI. Requires `places-app.exe` to be next to `places.exe` on your PATH.

## Features

### Place list

All saved places are displayed as rows with:
- **Name** — the bookmark shortcut
- **Path** — full directory path
- **Usage count** — how many times you've visited this place, with relative last-used time (e.g. "5x · 2h ago")
- **Missing badge** — shown when the directory no longer exists

### Sorting

The sort bar at the top lets you order places by:
- **Name** — alphabetical
- **Most used** — highest use count first
- **Last used** — most recently visited first (default)
- **Added** — most recently added first

### Action buttons

Each place has buttons to open the directory in different contexts:

| Button | Action |
|--------|--------|
| **PS** | Open PowerShell at that directory |
| **Claude** | Open PowerShell and start Claude Code (`claude`) |
| **cmd** | Open cmd.exe at that directory |
| **dir** | Open Windows Explorer at that directory |

Buttons only appear for places where the directory exists.

### Add and remove

- **Add** — use the form at the top to add a new place (name + path). Click the **…** button next to the path input to open a native folder picker instead of typing the path manually.
- **Remove** — click the red **✕** button on any row (shows a confirmation prompt)

### System Tray

The app lives in the system tray. Closing the window hides it to the tray instead of exiting — the app stays running for quick access.

- **Double-click** the tray icon to reopen the dashboard
- **Left-click** or **right-click** for the context menu:

| Item | Action |
|------|--------|
| **Open Dashboard** | Show the main window |
| **\<place name\>** | Submenu with PowerShell, Claude, cmd, Explorer actions |
| **Refresh** | Reload places from `places.json` |
| **Quit** | Fully exit the app |

### Color themes

Click the theme toggle button in the top-right corner to cycle through 6 color schemes:

| Theme | Style |
|-------|-------|
| **Dark** | Tokyo Night (default) |
| **Light** | Light backgrounds, dark text |
| **Nord** | Cool blues |
| **Dracula** | Deep purples |
| **Solarized** | Solarized dark |
| **Gruvbox** | Warm retro browns |

Your selection is saved in the browser's localStorage and persists across sessions.

### Shared config

The desktop app reads and writes the same `~/.config/places/places.json` as the CLI. Changes made in the app are immediately visible in the terminal and vice versa.

## Architecture

The app uses the same hybrid architecture as notify-app:

1. A Go HTTP server runs on `127.0.0.1:8822` serving a single-page HTML UI
2. Wails v2 wraps it in a native WebView window
3. The WebView navigates directly to the HTTP server URL (bypasses Wails asset server)

This approach keeps the frontend simple (vanilla HTML/CSS/JS, no framework) while providing native window chrome and taskbar integration.

## Build

```bash
cd cmd/places-app
go build -tags production -o places-app.exe .
```

**Important:** The `-tags production` flag is required. Without it, Wails shows an error dialog instead of launching.

## Configuration

| Flag | Default | Description |
|------|---------|-------------|
| `--port`, `-p` | 8822 | HTTP server port |
