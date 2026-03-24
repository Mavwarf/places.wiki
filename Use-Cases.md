# Use Cases

## Jumping between projects

The core use case. You work on multiple projects and need to switch between them frequently.

```bash
# Save your projects once
cd ~/projects/api && p add api
cd ~/projects/frontend && p add frontend
cd ~/projects/infra && p add infra

# Jump between them from anywhere
p api
p frontend
p infra
```

No more typing long paths, searching shell history, or maintaining a mental map of directory structures.

## Monorepo navigation

Large monorepos have deeply nested paths. Bookmark the directories you visit most:

```bash
p add services   ~/work/monorepo/src/services
p add shared     ~/work/monorepo/packages/shared
p add deploy     ~/work/monorepo/infrastructure/deploy
```

## Quick access to config and tool directories

Bookmark directories you need occasionally but can never remember the path to:

```bash
p add ssh        ~/.ssh
p add nvim       ~/.config/nvim
p add hosts      /etc
p add tools      C:\dev\tools\cli
```

## Multi-terminal workflows

When working with microservices, you often need terminals at different project roots. The desktop app (`p app`) makes this fast:

1. Open the dashboard
2. Click **PS** or **cmd** on each service to open terminals at those directories
3. Click **Claude** to start a Claude Code session directly in a project

No typing required — just click.

## Fuzzy matching for speed

Don't bother typing full names. Fuzzy matching resolves unambiguous prefixes:

```bash
p add kubernetes-config
p add kafka-producer

p kub    # jumps to kubernetes-config
p kaf    # jumps to kafka-producer
```

If the prefix is ambiguous, `places` will tell you and list the matches.

## Interactive browsing

Forgot what you saved? Just type `p` with no arguments to browse:

```
  > api          ~/projects/api
    frontend     ~/projects/frontend
    infra        ~/projects/infra
  ↑/↓ navigate, Enter select, Esc cancel
```

Places are sorted by most recent use, so your active projects float to the top.

## Usage tracking

`places` tracks how often and when you visit each directory:

```bash
p stats
```

This helps you see which projects are active and which bookmarks you can clean up.

## Sharing config across tools

Both the CLI and the desktop app read the same `~/.config/places/places.json`. Add a place from the GUI and it's immediately available in the terminal, and vice versa.

## Organizing with tags

When your list of places grows, tags help you filter by context:

```bash
# Tag places by context
p tag api work
p tag frontend work
p tag dotfiles personal
p tag nvim personal

# Filter to just work projects
p list --tag work

# Or browse only personal places
p list --tag personal

# List all tags with counts
p tags
  personal  (2 places)
  work      (2 places)
```

The desktop app shows a tag filter bar and tag badges on each place — click to filter, click **+** to add, click **×** to remove.

## Marking favorites

When you have many places, mark the ones you use most as favorites for quick filtering:

```bash
# Mark your most-used places
p fav api
p fav frontend

# List only favorites
p list --fav

# Unmark when no longer needed
p unfav frontend
```

The desktop app shows a clickable ★/☆ toggle on each place, and a ★ filter button in the sort bar to show only favorites.

## Virtual desktop workflows

If you use Windows virtual desktops to separate contexts (e.g. desktop 1 for browsing, desktop 2 for backend, desktop 3 for frontend), assign desktops to places:

```bash
p desktop api 2
p desktop frontend 3
```

Now when you click **PS**, **cl**, or any action button in the desktop app or system tray, the app switches to the assigned desktop before opening the terminal. This keeps your workspace organized without manual desktop switching.

The desktop app shows a dropdown (—, D1–D4) on each place row for quick assignment, plus a **→** button to jump to that desktop without launching anything. `p list` shows a `[D2]` badge for places with a desktop set.

Press **Win+Alt+P** from anywhere to open the dashboard — if it's on another virtual desktop, you are switched there automatically.

Requires `VirtualDesktopAccessor.dll` next to `places-app.exe`.

## Custom tool launchers

Define custom actions for tools beyond the built-in PS/cmd/Claude/Explorer buttons. Actions are defined once globally and then assigned to individual places — buttons only appear on places they're assigned to.

```bash
# Assign actions to specific places
p action assign boss-api webstorm
p action assign boss-api rider
p action assign notr clion
p action assign eco-game godot
```

Actions with complex commands (paths with spaces, GUI apps) are easiest to define by editing `places.json` directly with `p edit`:

```json
{
  "actions": {
    "webstorm": { "label": "WS", "cmd": "start \"\" \"C:\\Program Files\\JetBrains\\WebStorm 2025.2\\bin\\webstorm64.exe\" \"{path}\"" },
    "rider":    { "label": "JR", "cmd": "start \"\" \"C:\\Program Files\\JetBrains\\Rider\\bin\\rider64.exe\" \"{path}\"" },
    "clion":    { "label": "CL", "cmd": "start \"\" \"C:\\Program Files\\JetBrains\\CLion 2025.3\\bin\\clion64.exe\" \"{path}\"" },
    "godot":    { "label": "GD", "cmd": "start \"\" \"C:\\dev\\tools\\godot\\4.6.1\\Godot_v4.6.1-stable_win64.exe\" -e --path \"{path}\"" }
  }
}
```

Tips:
- Use the **⋯** menu to assign/unassign custom actions, or right-click a custom action button to unassign it
- Right-click any built-in action button (cl, dir, VS, PS, >_) to hide it from that place; re-show via the **⋯** menu
- GUI apps on Windows need `start ""` to launch properly from the background
- `{path}` expands to the place directory, `{name}` to the place shortcut name
- Godot needs `-e --path "{path}"` to open the editor directly (skipping the project selector); the place directory must contain a `project.godot` file
- PowerShell mangles embedded quotes when passing to external programs — use `p edit` for complex commands

## Adding context with notes

Attach descriptions to places so you remember what each project is about:

```bash
p note api "billing REST API — Go + PostgreSQL"
p note frontend "React dashboard for admin panel"
p note infra "Terraform configs for AWS"
```

Notes appear as subtitles below the path in the desktop app dashboard (truncated with ellipsis when too long), making it easy to scan your place list. Click a note in the dashboard to edit it inline.

## Backup and sync across machines

Export your places and actions to a JSON file for backup or to set up a new machine:

```bash
# On machine A — export
p export > places-backup.json

# On machine B — import (only adds new places, skips existing)
p import places-backup.json
```

The export format matches `places.json`, so you can also just copy the config file directly if you prefer. The import command uses a merge strategy — existing places and actions are never overwritten.

The desktop app has **Export** and **Import** buttons in the sort bar for one-click backup/restore.

## Pairing with Claude Code

The desktop app has a dedicated **cl** button that continues the last Claude Code session at a directory (`claude --continue`). Shift+click starts a fresh session (with a confirmation dialog to prevent accidents). Ctrl+click starts a YOLO session with `--dangerously-skip-permissions` (no tool approval prompts). Tab title is "claude \<name\>" with a "YOLO" suffix in YOLO mode.

This is useful when you manage multiple Claude Code sessions across projects — one click to resume where you left off, Ctrl+click when you want full autonomy.

## Dashboard: inline editing

The dashboard lets you edit place names, paths, and notes directly without leaving the app:

- **Rename** — click a place name to turn it into an input field. Type the new name and press **Enter** to save, or **Escape** to cancel. Clicking outside the input also saves. The name updates instantly in the list.
- **Edit path** — click a path to edit it inline. This is useful when a project moves to a different directory — update the path without removing and re-adding the place.
- **Edit note** — click an existing note to modify it. If a place has no note, hover over the note area to see an "add note" prompt, then click to create one. Notes appear as subtitles below the path and are truncated with ellipsis when too long.

Auto-refresh (every 3 seconds) is paused while any inline input is active, so your edits are never interrupted.

## Dashboard: sorting strategies

Different sort modes suit different workflows:

- **Last used** (default) — your active projects float to the top. Best for daily work where you cycle between the same few projects.
- **Most used** — your most-visited places stay at the top regardless of when you last visited. Good for seeing which projects dominate your workflow.
- **Frecency** — combines frequency and recency with a ~1 week half-life. Frequently used places that you also used recently rank highest, while old favorites gradually decay. Best for power users who want "smart" ordering without manual curation.
- **Name** — alphabetical. Useful when you know the name and want to scan visually.
- **Added** — newest places on top. Useful right after adding several new projects.

When places have equal sort values (e.g. never-used places sorted by "last used"), they are sorted alphabetically by name as a stable tiebreaker — no shuffling on auto-refresh.

## Dashboard: filter combinations

The filter bar between the sort bar and the place list lets you combine multiple filters to narrow down what you see:

- **Tag chips** — left-click one or more tags to show only places matching **any** of the active tags (OR logic). For example, activating both "work" and "personal" shows places tagged with either. Right-click a tag to **exclude** it instead — places with that tag are hidden (shown in red with strikethrough). A tag can only be in one state: inactive, included, or excluded.
- **★ chip** — show only favorites. Combines with tags via AND — activating ★ and "work" shows only favorite places that are also tagged "work".
- **Git dirty chip** — show only places where git status has been fetched and the working directory has uncommitted changes. Combines with other filters via AND.
- **Text filter** — type in the search input to filter places by name, path, or note (case-insensitive substring match). Combines with all other filters via AND.
- **Clear** — appears when any filter is active. Resets all filters (including the text input) back to showing everything.

Example workflow: click ★ to see your favorites, then click "work" to narrow to just work favorites, then click "Git dirty" to find which of those have uncommitted changes. Or type "api" in the text filter to quickly find all API-related places.

## Dashboard: git status workflow

Git status helps you track which projects have uncommitted changes without leaving the dashboard:

1. **Auto-fetch on startup** — when the dashboard opens, git status is fetched for all places in parallel. Badges appear within seconds: green ✓ (clean), yellow ● (dirty), red (error, e.g. not a git repo).
2. **Filter to dirty** — click the **Git dirty** chip in the filter bar to show only places with uncommitted changes. This gives you a quick "what needs attention?" view.
3. **Fix issues** — click **PS** or **cl** on a dirty place to open a terminal there and commit your changes.
4. **Refresh** — click the **Update git** button in the filter bar to re-fetch all visible places, or click the **git** button on a single place to refresh just that one.

Results are cached client-side and persist across auto-refreshes. A full page reload re-fetches everything.

## Dashboard: drag-and-drop

Instead of typing a path when adding a new place, click the **+** button in the header to expand the add form, then drag a folder from Windows Explorer directly onto the dashboard window. The path input fills in automatically. Type a name and click **Add** — the form auto-collapses after adding.

This is especially useful for deeply nested directories where typing the full path would be tedious.

## Dashboard: screenshot mode

Press **S** (when not focused on an input) to toggle screenshot mode. A yellow **"screenshot"** badge appears in the header.

- **All places** — names are replaced with fantasy names (aurora, nebula, cascade, etc.)
- **Work-tagged places** — directory paths are also anonymized (keeps the `C:\dev\repos\` prefix, replaces the rest)
- **Non-work places** — paths shown as-is
- **Notes** — work-tagged place notes are replaced with fake descriptions

Mappings are stored in localStorage, so the same real name always maps to the same fake name across reloads. This is useful when sharing screenshots of the dashboard without exposing real project names.

## Dashboard: always-on-top

Click the **pin** button (📌) in the header to keep the dashboard above all other windows. This is useful when you want the dashboard visible alongside your editor or terminal — click an action button without switching windows.

The pin state persists in localStorage, so the dashboard stays pinned across restarts.

## Dashboard: system tray and background availability

The desktop app runs in the system tray. Closing the window hides it instead of exiting — the app stays running for instant access.

- **Double-click** the tray icon to reopen the dashboard
- **Right-click** (or left-click) for a context menu with each saved place as a submenu — launch PowerShell, Claude, cmd, or Explorer directly from the tray without opening the dashboard
- **Refresh** reloads places from config if you changed `places.json` externally
- **Quit** fully exits the app

This means you can close the dashboard to save screen space and still have one-click access to all your places from the tray.

## Dashboard: themes

Click the theme toggle button (top-right corner) to cycle through 6 color schemes: Dark (Tokyo Night, default), Light, Nord, Dracula, Solarized, and Gruvbox. Your choice is saved in localStorage.

All UI elements (backgrounds, text, borders, badges, buttons) adapt to the selected theme via CSS variables — no hard-coded colors.

## Dashboard: import/export from the UI

The sort bar includes **Export** and **Import** buttons:

- **Export** — downloads a `places-export.json` file containing all places and custom actions. The format matches `places.json`, so it can be directly used as a config file on another machine.
- **Import** — opens a file picker. The selected JSON file is merged into the existing config: new places and actions are added, existing ones are skipped. A toast shows the counts (e.g. "3 places added, 2 skipped").

This makes it easy to set up a new machine or share your places with someone — no CLI needed.

## Dashboard: per-place action hiding

Not every place needs every built-in button. Right-click any built-in action button (cl, dir, VS, PS, >_) to hide it from that place. For example, you might hide the **VS** button on a Go project where you use a JetBrains IDE instead.

To re-show a hidden button, click the **⋯** menu — hidden actions appear unchecked and can be toggled back on. Hidden defaults are stored per place in `places.json` and persist across restarts.

## Scripting with places

The CLI is designed for scriptability:

```bash
# Check if a place exists before acting on it
p exists api && echo "api is bookmarked"

# Get the path for a place (for use in scripts)
places go api    # prints the path to stdout

# Get the current place name
places where     # prints name if cwd is bookmarked

# Machine-readable output
p list --json                  # all places as JSON
p list --json --fav            # filtered
p list --json --tag work       # filtered by tag

# Clean up stale bookmarks
p prune          # removes places where the directory no longer exists
```

Stdout is reserved for machine-readable output (`go` and `select` print only paths), while interactive UI goes to stderr. This separation is what makes the `p()` shell wrapper work.
