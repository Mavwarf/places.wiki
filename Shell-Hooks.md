# Shell Hooks

## Why shell hooks?

A child process cannot change the parent shell's working directory. This is an OS-level limitation, not a `places` limitation. The solution is a thin shell function `p()` that:

1. Calls `places go <name>` or `places select` to get a path
2. Performs the actual `cd` / `Set-Location` in the current shell

## Installation

### Auto-detect (recommended)

```bash
places init
```

This detects your shell automatically:
- Windows → installs PowerShell hook + cmd.exe `p.bat`
- Linux/macOS → installs Bash hook

### Per-shell

```bash
places shell-hook install --shell bash
places shell-hook install --shell zsh
places shell-hook install --shell powershell
places shell-hook install --shell cmd
```

### Uninstall

```bash
places shell-hook uninstall
places shell-hook uninstall --shell bash
```

## How it works

### Bash / Zsh

The hook appends a `p()` function to `~/.bashrc` or `~/.zshrc`, wrapped in marker comments:

```bash
# BEGIN places shell-hook
p() {
  # ... wrapper logic
}
# END places shell-hook
```

The function handles three cases:
1. **No args or `select`** — runs `places select`, captures the path, `cd`s to it
2. **Known commands** (`add`, `rm`, `list`, etc.) — passes through to `places` directly
3. **Anything else** — treats it as a place name, runs `places go <name>`, `cd`s to the result

### PowerShell

Same pattern, appended to your `$PROFILE` script:

```powershell
# BEGIN places shell-hook
function p {
    # ... wrapper logic
}
# END places shell-hook
```

**Note:** PowerShell requires execution policy to allow profile loading:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

### cmd.exe

Creates a `p.bat` batch file next to `places.exe`. Uses a temp file for `select` mode (since cmd.exe can't capture output to a variable as easily).

## Supported shells

| Shell | Config file | Hook type |
|-------|------------|-----------|
| Bash | `~/.bashrc` | Function in rc file |
| Zsh | `~/.zshrc` | Function in rc file |
| PowerShell (pwsh) | `$PROFILE` (auto-detected) | Function in profile |
| Windows PowerShell | `$PROFILE` (auto-detected) | Function in profile |
| cmd.exe | `p.bat` next to `places.exe` | Batch file |

## The `p` wrapper

After installation, the `p` command becomes your primary interface:

```bash
p                  # Interactive select + cd
p api              # Go to "api" + cd
p add myproject    # Passthrough to places add
p list             # Passthrough to places list
p app              # Passthrough to places app
```

All known subcommands are passed through directly to `places`. Unknown arguments are treated as place names.

## Troubleshooting

### `p: command not found`

The hook isn't loaded. Restart your shell or source your config:

```bash
source ~/.bashrc       # Bash
source ~/.zshrc        # Zsh
. $PROFILE             # PowerShell
```

### PowerShell: profile not loading

Ensure execution policy allows it:

```powershell
Get-ExecutionPolicy -Scope CurrentUser
# Should be RemoteSigned or Unrestricted
```

### Hook conflicts

If you have another `p` function or alias, it will conflict. The `places` hook uses marker comments (`# BEGIN/END places shell-hook`) for clean install/uninstall — removing it won't leave traces.
