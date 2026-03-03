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

The desktop app has a dedicated **cl** button that continues the last Claude Code session at a directory (`claude --continue`). Shift+click starts a fresh session instead. Tab titles distinguish them: "Claude Code - \<name\> - cont" vs "Claude Code - \<name\> - fresh".

This is useful when you manage multiple Claude Code sessions across projects — one click to resume where you left off.
