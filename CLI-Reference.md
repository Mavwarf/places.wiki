# CLI Reference

All commands work through the `p` shell wrapper or directly via `places`.

## Commands

### `p add [name] [path] [--tag <tag>...]`

Save a directory bookmark.

```bash
p add api              # Save current directory as "api"
p add api ~/projects   # Save a specific path as "api"
p add                  # Save current directory, using its basename as the name
p add api --tag work --tag backend   # Save with tags
```

- If `name` is omitted, the directory's basename is used
- If `path` is omitted, the current working directory is used
- Names must use letters, numbers, hyphens, underscores, or dots (max 64 chars, must not start with a dash)
- Paths are resolved to absolute paths
- `--tag` is repeatable — attach multiple tags on creation

### `p <name>`

Jump to a saved place.

```bash
p api       # cd to the "api" directory
p ap        # fuzzy match — works if unambiguous
```

- Supports fuzzy prefix matching
- If multiple places match, lists them and exits with an error
- Records a use (increments counter, updates last-used timestamp)

### `p` / `p select`

Browse all places interactively with arrow keys.

```
  > api          ~/projects/api
    frontend     ~/projects/frontend
  ↑/↓ navigate, Enter select, Esc cancel
```

- Sorted by most recent use
- Press Enter to cd to the selected place
- Press Esc or `x` to cancel

### `p fav <name>`

Mark a place as favorite.

```bash
p fav api
```

### `p unfav <name>`

Unmark a place as favorite.

```bash
p unfav api
```

### `p list [--json] [--tag <tag>] [--fav]`

List all saved places with usage stats. Alias: `p ls`.

```bash
p list
  ★ api       ~/projects/api       (added Mar 1, 5 uses, last: Mar 1 14:10) [backend, work]
    frontend  ~/projects/frontend  (added Mar 1, 2 uses, last: Mar 1 13:50)

p list --fav         # Show only favorites
p list --tag work    # Filter by tag
p list --json        # Machine-readable JSON output
p list --json --fav  # Favorites as JSON
p list --json --tag work   # Filtered JSON
```

- Favorite places show a ★ marker before the name
- `--fav` filters to only favorite places
- Tags are shown as dim badges `[tag1, tag2]` after stats
- `--tag` filters to only places with that tag

### `p rm <name>`

Remove a saved place.

```bash
p rm api
```

### `p rename <old> <new>`

Rename a place, preserving its path and stats. Alias: `p mv`.

```bash
p rename api backend
```

### `p tag <name> <tag>`

Add a tag to an existing place.

```bash
p tag api work
p tag api backend
```

- Tags are lowercase, trimmed, deduplicated, and sorted alphabetically

### `p untag <name> <tag>`

Remove a tag from a place.

```bash
p untag api backend
```

### `p tags`

List all tags with a count of how many places use each.

```bash
p tags
  backend  (2 places)
  work     (5 places)
```

### `p stats`

Show a usage summary across all places.

```bash
p stats
```

### `p desktop <name> <0-4>`

Set the virtual desktop for a place. When launching a tool (PS, Claude, cmd, VS Code, Explorer) from the desktop app or system tray, the app switches to that desktop first.

```bash
p desktop api 2       # assign to desktop 2
p desktop api 0       # clear desktop assignment
```

- `0` clears the assignment (no desktop switch)
- `1`–`4` assigns a specific virtual desktop
- Requires `VirtualDesktopAccessor.dll` next to the executable
- The `[Dn]` badge appears in `p list` for places with a desktop set

### `p code <name>`

Open a place in VS Code. Supports fuzzy matching.

```bash
p code api       # opens VS Code at the api directory
p code ap        # fuzzy match works too
```

### `p shell <name>`

Open a new terminal at a place. No shell hook needed — spawns a new window directly.

```bash
p shell api      # opens PowerShell (Windows) or $SHELL (Unix) at the api directory
```

### `p where`

Print the place name for the current directory. Exits with code 1 if the directory is not bookmarked.

```bash
cd ~/projects/api
p where        # prints: api
```

### `p exists <name>`

Check if a place exists. Exits 0 if it does, 1 if it doesn't. Useful in scripts.

```bash
p exists api && echo "api is bookmarked"
```

### `p prune`

Remove all places where the directory no longer exists on disk.

```bash
p prune
Removed old-project (directory missing)
Pruned 1 place(s).
```

### `p autostart [on|off]`

Enable or disable starting the tray app on login (Windows only). Uses the Windows registry (`HKCU\...\Run`).

```bash
p autostart          # Show current status
p autostart on       # Enable autostart
p autostart off      # Disable autostart
```

### `p note <name> [text...]`

Set, view, or clear a note on a place.

```bash
p note api "billing REST API"   # Set a note
p note api                      # Print the current note
p note api --rm                 # Clear the note
```

- Notes are included in `p list --json` output
- In the desktop app, notes appear as subtitles below the path (truncated with ellipsis when too long) — click to edit inline

### `p export`

Export all places and actions as JSON to stdout.

```bash
p export > backup.json
```

The output format matches `places.json` — the same structure, making it round-trippable.

### `p import <file>`

Import places and actions from a JSON file. Uses a merge strategy: only adds places and actions that don't already exist.

```bash
p import backup.json
Places:  3 added, 2 skipped
Actions: 1 added, 0 skipped
```

### `p action add <name> --label <label> --cmd <cmd>`

Define a custom action. The command template supports `{path}` (place directory) and `{name}` (place shortcut name) placeholders.

- `--label` is the short button text shown in the dashboard and tray (e.g. "WS", "JR", "GD")
- `--cmd` is the shell command to execute (`cmd /c` on Windows, `sh -c` on Unix)
- Action names follow the same rules as place names (letters, numbers, hyphens, underscores, dots)
- On Windows, GUI apps need `start ""` to launch properly from the background

For simple commands without spaces in paths, the CLI works:

```bash
p action add mytest --label "T" --cmd "echo {name} at {path}"
```

**Important:** PowerShell mangles embedded quotes when passing them to external programs. For commands with quoted paths (e.g. `"C:\Program Files\..."`), edit `places.json` directly with `p edit` instead. The `actions` section uses this format:

```json
{
  "actions": {
    "rider": {
      "label": "JR",
      "cmd": "start \"\" \"C:\\Program Files\\JetBrains\\Rider\\bin\\rider64.exe\" \"{path}\""
    },
    "webstorm": {
      "label": "WS",
      "cmd": "start \"\" \"C:\\Program Files\\JetBrains\\WebStorm 2025.2\\bin\\webstorm64.exe\" \"{path}\""
    },
    "godot": {
      "label": "GD",
      "cmd": "start \"\" \"C:\\dev\\tools\\godot\\4.6.1\\Godot_v4.6.1-stable_win64.exe\" -e --path \"{path}\""
    }
  }
}
```

### `p action rm <name>`

Remove a custom action. Also unassigns it from all places.

```bash
p action rm git
```

### `p action list`

List all defined actions with their labels and commands. Alias: `p action ls`.

```bash
p action list
  git   label=git   cmd=cmd /c start powershell -NoExit -Command "Set-Location '{path}'; git status"
```

### `p action assign <place> <action>`

Assign a custom action to a place. The action's button will appear on that place in the dashboard and system tray.

```bash
p action assign api git
```

### `p action unassign <place> <action>`

Remove a custom action from a place.

```bash
p action unassign api git
```

### `p app`

Launch the desktop app (places dashboard). Requires `places-app.exe` to be next to `places.exe` on PATH.

```bash
p app
```

### `p edit [editor]`

Open `places.json` in your editor.

```bash
p edit           # Uses $EDITOR, falls back to notepad/vi
p edit code      # Open in VS Code
```

### `p init`

One-command setup. Auto-detects your shell, installs the `p` hook, and on Windows also creates `p.bat` for cmd.exe.

```bash
places init
```

### `p help`

Show the help message.

### `places shell-hook install`

Install the `p()` shell function. See **[Shell Hooks](Shell-Hooks)** for details.

```bash
places shell-hook install                  # Auto-detect shell
places shell-hook install --shell bash     # Specific shell
places shell-hook install --shell cmd      # cmd.exe (creates p.bat)
```

### `places shell-hook uninstall`

Remove the `p()` function from your shell config.

```bash
places shell-hook uninstall
places shell-hook uninstall --shell bash
```

## Output conventions

- **stdout** is reserved for machine-readable output — `go` and `select` print only the path
- **stderr** is used for interactive UI (menus, prompts, error messages)
- This separation is what allows the `p()` shell wrapper to capture the path and `cd` to it

## Storage

Places are stored in `~/.config/places/places.json`:

```json
{
  "actions": {
    "git": {
      "label": "git",
      "cmd": "cmd /c start powershell -NoExit -Command \"Set-Location '{path}'; git status\""
    }
  },
  "places": {
    "api": {
      "path": "/home/user/projects/api",
      "added_at": "2026-03-01T13:50:17+01:00",
      "use_count": 5,
      "last_used_at": "2026-03-01T14:10:42+01:00",
      "tags": ["backend", "work"],
      "desktop": 2,
      "actions": ["git"],
      "note": "billing REST API",
      "hidden_defaults": ["cmd"]
    }
  }
}
```

The config directory and file are auto-created on first use.
