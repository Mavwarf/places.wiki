# Desktop App

The places desktop app is a native GUI built with Wails v2. It provides a visual dashboard for managing places and launching terminals with one click.

## Launch

```bash
p app
```

This starts the app from the CLI. Requires `places-app.exe` to be next to `places.exe` on your PATH.

## Features

### Place list

All saved places are displayed as rows with aligned columns:

| Column | Width | Contents |
|--------|-------|----------|
| **Name** | 120px fixed | Bookmark shortcut (click to rename inline; long names truncated with ellipsis). Click → input appears → type new name → **Enter** saves, **Escape** cancels, clicking outside saves |
| **Path / Note** | flexible | Path on line 1 (click to edit inline, same Enter/Escape/blur behavior as name). Note on line 2 (truncated with ellipsis; hover over empty area to see "add note" prompt; click to edit). Missing badge shown inline when directory doesn't exist |
| **Stats** | 70px fixed | Usage count + relative last-used time (e.g. "5x" / "2h ago") |
| **Git + Tags** | 240px fixed | Git status badge + refresh button on row 1, tag badges + add-tag button on row 2 |
| **Actions** | 260px fixed | Custom + built-in action buttons, right-aligned with wrapping |

Auto-refresh (every 3 seconds) is paused while any inline input, dropdown, or select is active, so edits are never interrupted.

**Git status** — on startup, git status is automatically fetched for all places in parallel. The colored badge appears to the left of the **git** button (green ✓ for clean, yellow ● for dirty, red for errors like non-git directories). Click the **git** button to refresh a single place. Results are cached client-side and persist across auto-refreshes until page reload. The bulk **Update git** button in the filter bar refreshes all currently visible (filtered) places.

**Multi-repo places** — if a place directory isn't itself a git repo but contains sub-repos (up to 2 levels deep), the badge shows an aggregate like "2 repos: 1 clean, 1 dirty". The tooltip lists each sub-repo with its branch and changed files. The health dot and git dirty filter work for both single-repo and multi-repo places.

### Sorting

The sort bar at the top lets you order places by:
- **Name** — alphabetical
- **Most used** — highest use count first
- **Last used** — most recently visited first (default)
- **Added** — most recently added first
- **Frecency** — frequency × recency combined; frequently used places that were also used recently rank highest, while old favorites gradually decay (~1 week half-life)
- **Desktop** — grouped by virtual desktop assignment (D1, D2, ...) with section headers; unassigned places at the bottom

When places have equal sort values (e.g. never-used places sorted by "last used"), they are sorted alphabetically by name as a tiebreaker, so the order stays stable across auto-refreshes.

The **Pin ★** toggle in the sort bar (on by default) floats favorites above non-favorites in all sort modes except desktop sort. Click to disable for pure sort order. State persists across restarts.

### Favorites

Each place has a clickable star icon (★/☆) to toggle its favorite status. The ★ chip in the filter bar lets you show only favorite places.

- Click the ☆ to mark a place as favorite (turns ★ yellow)
- Click the ★ to unfavorite
- Click the ★ chip in the filter bar to filter to favorites only; click again to show all
- The ★ filter combines with tag filters (AND) — show favorites that also match selected tags
- The **Pin ★** chip (in the sort bar) pins favorites to the top regardless of sort order — on by default, click to toggle

### Action buttons

Each place has buttons to open the directory in different contexts:

| Button | Action |
|--------|--------|
| **★/☆** | Toggle favorite status |
| **D1–D*N*** | Assign a virtual desktop (count detected automatically from Windows) |
| **→** | Switch to the assigned virtual desktop (only shown when a desktop is set) |
| **cl** | Continue last Claude session (Shift+click for fresh session, Ctrl/Cmd+click for YOLO mode with `--dangerously-skip-permissions`) — tab titled "claude \<name\>" (+ "YOLO" suffix in YOLO mode) |
| **dir** / **📁** | Open Explorer (Windows) or Finder (macOS) at that directory |
| **VS** | Open VS Code at that directory |
| **PS** / **>_** | Open PowerShell/cmd (Windows) or Terminal/iTerm2 (macOS) at that directory |
| *custom* | User-defined action buttons (only on assigned places) |
| *custom* | User-defined action buttons (only on assigned places) |
| **⋯** | Place menu — toggle built-in/custom action visibility, remove place |

Built-in action buttons (cl, dir, VS, PS, >_) only appear for places where the directory exists and the action is not hidden. Places pointing to missing directories are highlighted with a red left border and reduced opacity. A **health dot** before each place name shows git status at a glance: green (clean), yellow (dirty), red (missing dir), hidden for non-git places. Right-click any built-in action button to hide it from that place. The star toggle, desktop selector, → button, and ⋯ menu are always shown. Clicking any action button shows a toast notification confirming the launch.

### Custom actions

Places can have user-defined action buttons beyond the built-in cl/dir/VS/PS/>_ buttons. Custom actions are defined globally with `p action add` and then assigned to individual places.

- Custom action buttons appear before the built-in buttons, only on places they're assigned to
- Click a custom action button to execute its shell command at that place's directory
- Right-click a custom action button to unassign it from that place
- Click the **⋯** menu to assign or unassign custom actions (checkmarked items are assigned)
- The `{path}` placeholder is replaced with the directory, `{name}` with the place's shortcut name
- Custom actions also appear in the system tray submenu for each place

Custom actions can also be defined from the dashboard via **⚙ → Manage actions**. The **…** button next to the command input opens a native file picker that auto-fills the command template (e.g. `start "" "C:\...\app.exe" "{path}"`) and suggests a name and label from the executable filename.

See **[CLI Reference](CLI-Reference)** for `p action add/rm/list/assign/unassign` commands.

### Virtual desktop

Each place has a dropdown to assign a virtual desktop (D1–D4). When launching any tool (PS, Claude, cmd, VS Code, Explorer) from the dashboard or system tray, the app switches to that desktop first.

- Select **—** to clear the assignment (stays on current desktop)
- Select **D1**–**D4** to assign a specific desktop
- Click the **→** button next to the dropdown to switch to that desktop without launching anything
- The **→** button only appears when a desktop is assigned
- The setting is saved immediately and shared with the CLI
- Requires `VirtualDesktopAccessor.dll` next to `places-app.exe`

### Import/Export

The sort bar includes **Export** and **Import** buttons for backing up and restoring places:

- **Export** — downloads a `places-export.json` file containing all places and actions
- **Import** — opens a file picker to select a JSON file; merges into the existing config (skips duplicates); shows a toast with counts of added/skipped places and actions

The export format matches `places.json`, making it trivially round-trippable. You can also use the CLI: `p export > backup.json` / `p import backup.json`.

### Tags

Places can be organized with tags. The app provides full tag management:

- **Tag badges** — each place shows its tags as accent-colored chips
- **Remove tag** — click the **×** on a tag badge to remove it
- **Add tag** — click the **+** button on a place to add a tag via custom dialog
- **Filter bar** — shown above the sort bar. The ★ chip filters to favorites; the top 5 most-used tag chips are shown directly, with remaining tags in a **...** overflow menu (inline toggle keeps menu open). Left-click to include, right-click to exclude (red + strikethrough). The **Git dirty** chip shows only places with uncommitted changes. A **text filter** input lets you search by name, path, or note (case-insensitive). Multiple active tags use **AND** logic — places must match all selected tags. A **Clear** button is always visible (dimmed when inactive). The bulk **Update git** button on the right refreshes git status for all currently visible places.
- **Tags on add** — the add form includes a comma-separated tags input field

Tags are lowercase, deduplicated, and sorted alphabetically. Changes sync with the CLI (same `places.json`).

### Session history

Click the **Sessions** button in the header (or press **F3**) to switch to a time tracking view. This shows a timeline of all recorded sessions (requires "Detect running sessions" to be enabled in preferences):

- **Day / Week toggle** — switch between single-day and full-week views
- **◀ / ▶ navigation** — step by day or week; **Today** button jumps back to current day
- **Day mode** — day-by-day sections with time-of-day bar scaling; each day header shows start time, end time, and project count
- **Week mode** — single Mon–Sun timeline bar with day labels; tooltips include date+time
- **"All" combined row** — merges overlapping sessions across places, showing actual working time without double-counting parallel sessions
- **De-overlapped totals** — grand total, day totals, and "All" row all exclude overlapping time
- **Summary cards** per place showing accumulated time (compact layout with action breakdown in tooltip)
- **Timeline bars** grouped by place, color-coded by action type
- Nearby sessions (within 5 minutes) are merged into single bars
- Sessions shorter than 60 seconds are filtered out
- Detailed tooltips on bars show action, time range, duration, and merge count
- Hides the sort/filter/recent/compact UI while active

### Draggable columns

Column widths in both normal and compact mode can be adjusted by dragging the dividers between columns. Drag handles are always visible as subtle lines. Widths are saved in localStorage and persist across restarts. Paired inverse resize on right columns prevents layout shift.

### Compact mode

Click the **Compact** button in the header to toggle a dense single-line view. Each place shows: favorite star, desktop selector, name, tags, stats (use count + last used), and action buttons. Path, notes, and git status are hidden. State persists in localStorage.

### Search-as-you-type

Typing anywhere in the dashboard (when not in an input field) auto-focuses the filter input, so you can start filtering immediately without clicking the search box first.

### Sticky header

The header section (title bar, sort bar, filter bar) stays fixed at the top of the window while the place list scrolls independently underneath. A full-width border separates the header from the scrollable area, matching the status bar border at the bottom.

### Add and remove

- **Add** — click the **+** button in the header row to expand the add form. Fill in name, path, optional tags, and optional note. Click the **…** button next to the path input to open a native folder picker, or drag a folder from Explorer onto the window to fill in the path. The form auto-collapses after a successful add.
- **Remove** — click **⋯** → **Remove place** on any row (shows a confirmation prompt)

### Place menu (⋯)

Each place has a **⋯** button that opens a menu combining several management actions:

- **Built-in action toggles** — checkmarked actions (cl, dir, VS, PS, >_) are visible; click to toggle visibility. You can also right-click a built-in action button directly to hide it.
- **Custom action toggles** — shown in cyan; checkmarked actions are assigned to this place, click to assign or unassign
- **Setup notify hooks** — shown in yellow; creates `.claude/settings.json` with Stop/Notification hooks for the notify tool (prompts for a speakable profile name)
- **Remove place** — shown in red at the bottom; opens a confirmation prompt

Hidden defaults are stored per place in `places.json` (`hidden_defaults` field) and persist across restarts. Tray menu actions are not affected — they always show all options.

### Preferences (gear menu)

The **⚙** button in the header opens a dropdown organized into sections:

**Claude:**
- **Shell** — Windows: toggle between `cmd` (default) and `powershell`; macOS: toggle between iTerm2 (if detected) and Terminal.app
- **Custom tab title** — when on, the terminal tab keeps "claude \<name\>"; when off (default), Claude shows status indicators (Windows only)
- **Confirm fresh session** — when on, Shift+click on CL shows a confirmation dialog before starting a fresh session
- **Effort level** — set the default Claude effort (low/medium/high/max); medium is the default. Per-place overrides are available in each place's **⋯** menu

**Actions:**
- **Manage custom actions** — define, edit, delete custom actions; configure default built-in and custom actions for new places; browse for executables with native file picker

**Monitoring:**
- **Detect running sessions** — when on, scans for active sessions every 5 seconds for all action types: Claude, VS Code, PowerShell, cmd, Explorer, and custom actions. Running sessions show a green glow on action buttons, recent chips, and favorite chips. Tooltip shows which desktop the session is on, elapsed time (e.g. "2h 14m"), and today's total. Session times are recorded in a SQLite database (`~/.config/places/sessions.db`) with crash recovery. Off by default to avoid background process scanning

**Integration:**
- **Notify path** — path to `notify.exe` for Claude Code hook setup
- **Open config folder** — opens `~/.config/places/` in the file explorer

### Recent actions

Click the **Recent** button in the header to toggle a bar docked to the bottom of the window (above the status bar) showing the last 8 place+action launches (e.g. `places·CL`, `notify·PS`). Click any chip to replay that exact action. Right-click a chip to remove it. Both built-in and custom actions are tracked, including Claude mode (YOLO/fresh).

**Ctrl+click** a recent chip to pin it as a **favorite action** (★). Favorites appear to the right of recents with a yellow tint and star icon. They are permanent — never pushed out by new recent entries. Right-click a favorite to remove it.

Both recent and favorite actions are synced to the server and appear in the system tray ("Favorites" and "Recent" submenus).

### Window controls

The header includes **Sessions** and **+** on the left side; **Recent**, **Compact**, **🎨** (theme picker), **⚙** (preferences), **🌐** (all desktops, Windows only), and **📌** (pin on top, Windows only) on the right side. macOS hides Windows-only buttons.

| Button | Action |
|--------|--------|
| **🌐** | Show on all virtual desktops (like Discord) — persisted across restarts |
| **📌** | Toggle always-on-top — window stays above all other windows |

The pin button turns accent-colored when active; the state is saved in localStorage and restored automatically on restart. Closing the window (title bar X) fully exits the app.

The window remembers its position and size between sessions (saved to `~/.config/places/window.json`). On first launch it uses the default 1100×600 size. The minimum width is 700px.

### System Tray

The app runs in the system tray with a context menu.

- **Double-click** the tray icon to reopen the dashboard
- **Left-click** or **right-click** for the context menu:

| Item | Action |
|------|--------|
| **Open Dashboard** | Show the main window |
| **Recent** | Submenu with last 8 launched place+action pairs (synced from dashboard) |
| **Places** | Submenu with all places, each with Claude, Explorer, PS, cmd actions |
| **Refresh** | Reload places and recent from `places.json` |
| **Quit** | Fully exit the app |

### Global hotkey

Press **Win+Alt+P** from anywhere to open the places dashboard. If the window is hidden in the system tray it reappears; if the dashboard is on a different virtual desktop, you are switched to that desktop first.

- Works system-wide, even when the dashboard is not focused
- Requires `VirtualDesktopAccessor.dll` for desktop switching (without it, the dashboard still shows but won't switch desktops)
- If another app has already registered Win+Alt+P, the hotkey silently fails and the app continues without it

### Color themes

Click the **🎨** palette button to open a multi-column theme picker grouped by category (Dark, Warm, Light) with live preview on hover. 31 themes available:

**Dark (14):** High Contrast, Ayu Dark, Flexoki, Vesper, GitHub Dark, Night Owl, Cobalt2, Rose Pine, Dark, Tokyo Night, Poimandres, Horizon, Catppuccin, Kanagawa
**Warm (12):** Material, Monokai, Gruvbox, Dracula, One Dark, Synthwave, Palenight, Solarized, Everforest, Nord, Zenburn
**Light (12):** Light, High Contrast Light, GitHub Light, Catppuccin Latte, Rose Dawn, Everforest Light, Flexoki Light, Solarized Light, One Light, Quiet Light, Alabaster, Ayu Light
| **Everforest** | Earthy greens, dark |
| **Everforest Light** | Earthy greens, light |
| **Monokai** | Classic Sublime Text |

Your selection is saved in the browser's localStorage and persists across sessions.

### Screenshot mode

Press **F2** to toggle screenshot mode. A yellow **"screenshot"** badge appears in the header when active — click it to exit.

| What | Behavior |
|------|----------|
| **All places** | Names are replaced with fantasy names (aurora, nebula, cascade, etc.) |
| **Work-tagged places** | Directory paths are also anonymized — keeps the `C:\dev\repos\` prefix but replaces the rest with fake project names |
| **Non-work places** | Paths are shown as-is |

Mappings are stored in localStorage so the same real name always maps to the same fake name. Press **F2** again or click the badge to toggle off.

### Status bar

A fixed bar at the bottom of the window shows author/GitHub/Wiki links on the left, a place count in the center (e.g. "5 / 12 places" when filtered, or "12 places" when unfiltered), and the build version (e.g. "v0.3.4") on the right. Always visible regardless of scroll position. Links open in the system default browser instead of navigating inside the app window.

### Shared config

The desktop app reads and writes the same `~/.config/places/places.json` as the CLI. Changes made in the app are immediately visible in the terminal and vice versa.

## Architecture

The app uses the same hybrid architecture as notify-app:

1. A Go HTTP server runs on `127.0.0.1:8822` serving a single-page HTML UI
2. Wails v2 wraps it in a native WebView window
3. The WebView navigates directly to the HTTP server URL (bypasses Wails asset server)

This approach keeps the frontend simple (vanilla HTML/CSS/JS, no framework) while providing native window chrome and taskbar integration.

## macOS Support

The desktop app runs natively on macOS with OS-aware adaptations:

- **Action buttons** adapt to macOS: 📁 (Finder) instead of dir, >_ (Terminal/iTerm2) instead of PS/cmd
- **iTerm2** auto-detected; preference toggle to switch between iTerm2 and Terminal.app
- **Cmd+click** for YOLO mode (instead of Ctrl+click on Windows)
- **Running session detection** uses `ps` + `lsof` instead of Windows wmic
- **Hidden Windows-only UI**: virtual desktop selector, system tray, pin-on-top, pin-all-desktops, global hotkey
- **Custom dialogs** replace native `confirm()`/`prompt()` which don't work in Wails WebView on macOS

## Build

**Windows:**
```bash
cd cmd/places-app
go build -tags production -ldflags "-X main.version=$(git describe --tags --always) -X 'main.buildTime=$(date -u '+%Y-%m-%d %H:%M UTC')' -H windowsgui" -o places-app.exe .
```

**macOS:**
```bash
make mac
```

The Makefile builds both CLI and app, installs to `~/.local/bin`, and creates a `.app` bundle.

**Important:** The `-tags production` flag is required. Without it, Wails shows an error dialog instead of launching. The `-ldflags` flag injects the version string and build timestamp shown in the status bar; without them, the version displays as "dev".

## Configuration

| Flag | Default | Description |
|------|---------|-------------|
| `--port`, `-p` | 8822 | HTTP server port |
