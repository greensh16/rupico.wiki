# rupico

A Rust library, CLI and desktop app for working with MicroPython boards — the
Raspberry Pi Pico and anything else that speaks the raw REPL over serial.

The everyday loop it exists for: **edit code on your machine, put it on the
board, run it, see the output.**

```bash
rupico ports                                   # find the board
rupico -p /dev/cu.usbmodem101 ls /             # look around
rupico -p /dev/cu.usbmodem101 sync             # push your project
rupico -p /dev/cu.usbmodem101 run /main.py     # run it
```

---

## Where to go

| If you want to… | Read |
|---|---|
| Install it and talk to a board for the first time | [Getting Started](Getting-Started) |
| Look up a command or a flag | [CLI Reference](CLI-Reference) |
| Keep a local folder and the board in step | [Syncing](Syncing) |
| Use the desktop app | [The GUI](The-GUI) |
| Understand *why* it behaves as it does | [How It Works](How-It-Works) |
| Call rupico from your own Rust code | [Library API](Library-API) |
| Fix something that is going wrong | [Troubleshooting](Troubleshooting) |
| Hack on rupico itself | [Development](Development) |

---

## What it gives you

**A reliable raw-REPL core.** Connecting, executing code, reading and writing
files, soft reboots, interrupting a runaway program. It negotiates
MicroPython's fast "raw-paste" protocol where the firmware supports it and
falls back to classic raw REPL where it doesn't.

**A CLI** for device discovery, browsing the device filesystem, uploading and
downloading, running scripts, and syncing a project directory. Machine-readable
`--json` output and meaningful [exit codes](CLI-Reference#exit-codes) for
scripting.

**A desktop app** with a file tree, a Python editor, run/stop controls, an
output pane, and a sync panel. See [The GUI](The-GUI).

**A Rust library** — `rupico::micropython` for the device protocol,
`rupico::sync` for directory sync. Both front ends are built on exactly these,
so anything the CLI can do, your code can do. See [Library API](Library-API).

---

## Design commitments

These are deliberate, and worth knowing before you are surprised by one.

**Nothing is written to a serial port unless you ask.** `rupico ports`
classifies ports by USB vendor ID alone and never opens them, so unrelated
hardware — CNC controllers, printers, UPSes — is left strictly alone. `--probe`
is the explicit opt-in that does write. See
[Finding your board](Getting-Started#finding-your-board).

**Change detection uses content hashes, never timestamps.** A Pico has no
battery-backed clock, so its file timestamps are meaningless. Sync compares
sha256 hashes instead. See [How sync decides](Syncing#how-sync-decides).

**Overwrites are staged.** Writing a file uploads to a temporary sibling and
renames it into place, so an interrupted transfer leaves the previous contents
intact rather than a half-written file the board might try to boot from.

**A missing remote path is an error, not an empty directory.** This matters
enormously with `--delete`: treating "that path doesn't exist" as "the device
has no files" would make a typo delete your local tree.

**Conflicts are surfaced, not resolved.** If a file changed on both sides since
the last sync, rupico leaves both alone and tells you. See
[Conflicts](Syncing#conflicts).

---

## Status

The CLI is the supported interface and is the right tool for bulk transfers.
The GUI is usable but still labelled experimental — its device I/O runs on the
UI thread, so the window briefly freezes during long operations.

Requires a recent Rust toolchain (rustc **1.95+**, enforced by `rust-version`
in `Cargo.toml`).
