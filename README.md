# winlayout

Save and restore macOS window positions per app, from the command line.

Built for the case where macOS forgets which display an app was on after you
unplug/replug external monitors and your windows scatter across the wrong
screens. Save a known-good layout once, restore it in a second.

No tiling WM, no SIP changes, no kernel extensions — just `osascript` driving
`System Events`.

## Install

```bash
mkdir -p ~/bin
cp winlayout ~/bin/winlayout
chmod +x ~/bin/winlayout
# make sure ~/bin is on PATH (zsh):
echo 'export PATH="$HOME/bin:$PATH"' >> ~/.zshrc && source ~/.zshrc
```

Layouts are stored as plain TSV files in `~/.config/winlayout/layouts/`.

## Usage

```text
winlayout displays                        list connected displays + their bounds
winlayout save <name> [app...]            save layout (all visible apps, or only listed ones)
winlayout restore <name>                  restore positions/sizes from <name>
winlayout list                            list saved layouts
winlayout show <name>                     print a saved layout (TSV with header)
winlayout delete <name>                   delete a saved layout
```

Short aliases: `d` (displays), `s` (save), `r` (restore), `ls` (list), `rm` (delete).

### Examples

```bash
# inspect your monitors
winlayout displays
# Displays (top-left origin, System Events coords):
#   1. DELL U3223QE [PRIMARY]
#      x=0 y=0 w=2560 h=1440
#   2. Built-in Retina Display
#      x=-1512 y=458 w=1512 h=982
#   3. DELL P3424WEB
#      x=2560 y=96 w=2855 h=1195

# snapshot your current arrangement
winlayout save dock-mode

# only certain apps
winlayout save coding-only "Code" "Google Chrome" "ghostty"

# restore after macOS scrambles your windows
winlayout restore dock-mode

# manage saved layouts
winlayout list
winlayout show dock-mode
winlayout delete old-layout
```

### Storage format

Each layout is a TSV file: `~/.config/winlayout/layouts/<name>.tsv`

```text
<app>\t<windowIndex>\t<title>\t<x>\t<y>\t<w>\t<h>
```

Hand-editable. Coordinates use the macOS top-left-origin screen coordinate
system (same as AppleScript `System Events`). The primary display's top-left
is `(0,0)`; displays to its left have negative X.

## Privileges

`winlayout` runs as your **normal user**. No `sudo`, no root, no admin group
membership required. It does need one macOS *privacy permission*:

### Accessibility (required)

The terminal app that invokes `winlayout` (Ghostty / Terminal / iTerm /
VS Code's terminal / etc.) must be granted **Accessibility** access:

> System Settings → Privacy & Security → Accessibility → enable your terminal

This is what allows `System Events` to read and set window positions. Without
it, `winlayout save` returns 0 windows and `restore` silently no-ops.

The permission is **per-app**, not per-user — if you later run `winlayout`
from a different terminal app, grant that one too.

### What it does NOT need

- root / `sudo`
- Full Disk Access
- Screen Recording
- SIP modifications (unlike tiling WMs such as `yabai`)
- Any kernel extension or background daemon

### Files it touches

All under your home directory:

- the script itself: `~/bin/winlayout`
- saved layouts: `~/.config/winlayout/layouts/*.tsv`

Nothing else is created or modified.

## Caveats

- **Window matching is by index** (`window 1`, `window 2` per app). If you
  close/reopen windows between save and restore, the order can shift and
  restore will set whatever is at that index now. For the "I just replugged
  my monitors" case this is fine; for long-term stability, restore right
  after launching the same app set.
- **Some Electron apps** (Slack popup notifications, Teams toast windows)
  ignore `set position`. Those show up as `miss:` lines on restore — safe to
  ignore.
- **Spaces / Desktops are not captured.** Only X/Y/W/H per window. macOS
  decides which Space a window opens into based on its own rules.
- **Windows with size 0×0** (sheets, transient helpers) are filtered out at
  save time.

## Requirements

- macOS (tested on Apple Silicon, Darwin 25)
- `bash`, `osascript`, `awk` — all stock on macOS
- `swift` (only for `winlayout displays`) — ships with Xcode Command Line
  Tools (`xcode-select --install`)
