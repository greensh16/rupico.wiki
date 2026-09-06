# The GUI

A desktop app over the same library the CLI uses.

```bash
cargo run --features gui --bin rupico_gui
```

The GUI is behind the `gui` Cargo feature, so a plain `cargo install rupico`
does not build it. Release archives contain it already; to install it from
source use `cargo install rupico --features gui`.

## Installing the desktop app

**macOS.** The release archive contains `rupico.app`. Drag it to
`/Applications` and launch it like any other app — no terminal window appears.

The app is ad-hoc signed but **not notarised**, so the first launch is blocked
by Gatekeeper with "cannot be opened because the developer cannot be verified".
Right-click the app and choose **Open**, then confirm; macOS remembers the
choice. Equivalently:

```bash
xattr -d com.apple.quarantine /Applications/rupico.app
```

Notarising properly would need a paid Apple Developer account and signing
secrets in CI.

**Linux.** The archive includes `rupico.desktop`. Put `rupico_gui` on your
`PATH` and copy the desktop entry into `~/.local/share/applications/` to get
the app in your launcher.

**Windows.** Run `rupico_gui.exe` directly — release builds detach the console,
so no command window appears alongside it.

**Running the app's binary from a terminal** (macOS) is still possible:

```bash
/Applications/rupico.app/Contents/MacOS/rupico_gui
```

> [!NOTE]
> The GUI is still experimental. Device I/O runs on the UI thread, so the
> window briefly freezes during long operations. For bulk transfers the CLI is
> the better tool.

## Layout

```
┌──────────────────────────────────────────────┐
│ ● usbmodem101   ▶ Run  ■ Stop  ⚡Flash  ⟲   │  toolbar
├─────────────┬────────────────────────────────┤
│ DEVICE    ⟳ │ main.py ●   blink.py           │  tabs
│ ▶ sensors   ├────────────────────────────────┤
│   config.py │ 1  from machine import Pin     │
│   main.py   │ 2  led = Pin("LED", Pin.OUT)   │  editor
│   radio.py  │ 3  while True:                 │
├─────────────┴────────────────────────────────┤
│ OUTPUT  [All][stdout][stderr]  Clear   Hide  │  output dock
├──────────────────────────────────────────────┤
│ Connected · /main.py · unsaved               │  status bar
└──────────────────────────────────────────────┘
```

**Toolbar** — connection indicator, port picker, connect/disconnect, then
Run / Stop / Flash / Reboot and the Sync panel.

**Device rail** — the board's filesystem. Directories sort before files, both
alphabetically, and start collapsed.

**Editor** — tabs with Python syntax highlighting, a line-number gutter, and a
dot on the tab when there are unsaved changes.

**Output dock** — stdout and stderr from the last run, filterable, collapsible.

**Status bar** — connection state, current file, and the last thing that
happened.

## Connecting

The port picker preselects a board when it can find one, using the same passive
vendor-ID detection as `rupico ports` — boards sort to the top and are tagged
`· board`. On macOS it prefers the `/dev/cu.*` node over its `/dev/tty.*` twin,
because opening the `tty` node blocks waiting for carrier detect.

The port you last used is remembered between launches.

## Working with files

| Action | How |
|---|---|
| Open a file | Double-click it, or right-click → **Open** |
| Rename | Right-click → **Rename…**, edit in place, Enter |
| Delete | Right-click → **Delete**, then confirm |
| New file | The **+** in the DEVICE header, or right-click a directory → **New file here** |
| Refresh | The **⟳** in the DEVICE header |

Rename and create are edited inline in the tree — Enter commits, Escape
cancels. Delete is the one action behind a confirmation dialog.

Deleting a file that is open does **not** close its tab. The tab is unbound
from the path and marked unsaved, because its contents may be the only
surviving copy.

## Keyboard shortcuts

| Shortcut | Action |
|---|---|
| `⌘R` | Run the active tab |
| `⌘S` | Save the active tab to its device path |
| `⌘N` | New buffer |
| `⌘W` | Close tab |
| `⌘J` | Toggle the output dock |

## Running code

**Run** executes the active tab. A tab bound to a device path is saved first if
dirty, then run from that path; an unbound buffer is run as a snippet without
being written anywhere.

**Stop** interrupts whatever is running on the board.

**Flash** writes the active tab to `/main.py`.

**Reboot** soft-reboots so `boot.py` and `main.py` run. Since that leaves the
board outside the raw REPL, the connection is dropped — reconnect to carry on.

Output lands in the dock, with stderr in red and a filter for viewing either
stream alone.

## The Sync panel

The **Sync** toolbar button opens a panel for mirroring a folder between your
machine and the board.

1. Choose a direction — **Upload to Pico** or **Download from Pico**.
2. **Choose folder…** opens a native dialog for the host side.
3. Type the device folder, e.g. `/app`.
4. **Preview** lists exactly what would change, writing nothing.
5. **Upload now** / **Download now** applies it.

Both folders are remembered between launches, in
`~/.config/rupico/gui.json`.

The same engine and the same ignore rules as the CLI apply — see
[Syncing](Syncing). Only files whose contents differ are copied.

> [!IMPORTANT]
> The panel keeps no last-sync baseline, so it **does not detect conflicts** and
> always overwrites the destination. If you need conflict detection, use the
> CLI's workspace `sync`.

The "Delete files on the destination that are not on the source" checkbox is
mirror mode — the same as `--delete`.

## Updates

The version button at the right of the toolbar opens the **Updates** dialog.
**Check for updates** queries GitHub Releases; if something newer exists,
**Download and install** fetches it, verifies it against the release's
`SHA256SUMS`, and replaces the running application. Restart to use it.

The check runs on a worker thread, so the window stays responsive — unlike
device I/O, which is still on the UI thread.

Only the desktop app is updated here. The command-line tool updates separately
with `rupico update`.

## Error handling

Device errors appear as a dismissible banner above the editor.

A raw-REPL failure usually means the protocol desynced partway through a frame,
so rupico re-interrupts and re-enters the raw REPL to get back to a known
state. If that also fails the connection is dropped, so you get an honest
"disconnected" rather than a dead connection that still looks healthy.

## Known limitations

- Device I/O is on the UI thread; long operations freeze the window.
- The sync panel does not detect conflicts.
- There is no undo in the editor beyond the text widget's own.
- Deleting a directory requires it to already be empty.
