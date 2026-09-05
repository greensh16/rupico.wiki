# Troubleshooting

## No ports appear at all

`rupico ports` lists nothing, or not your board.

- **Check the cable.** Charge-only USB cables are common and look identical to
  data cables. This is the single most frequent cause.
- **Check the board is running MicroPython**, not sitting in bootloader
  (`BOOTSEL`) mode. A Pico in bootloader mode mounts as a USB drive and exposes
  no serial port.
- **Try `--probe`.** Passive detection uses USB vendor ID; a board behind a
  CP210x, CH340 or FTDI bridge has the bridge's ID. `rupico ports --probe`
  opens every port and asks. It writes a few bytes to each, so know what else
  is plugged in first.

## `Device or resource busy`

Something else already holds the port. Usual suspects: a `screen` or `minicom`
session, Thonny, the Arduino IDE, another rupico process, or **the rupico GUI**
— it holds the connection while connected.

Close the other program, or disconnect in the GUI, then retry.

## A command hangs, or times out

**If it hangs on macOS**, check you are using the `/dev/cu.*` node rather than
`/dev/tty.*`. The `tty` node blocks waiting for carrier detect.

```bash
rupico -p /dev/cu.usbmodem101 ls /    # right
```

**`timed out entering raw REPL`** means the board never got into the raw REPL.
Either it is not running MicroPython, or a program is producing output fast
enough to drown out the handshake. Try:

```bash
rupico -p $P stop        # Ctrl-C the running program
rupico -p $P ls /
```

If a program survives Ctrl-C — a bare `except:` inside a printing loop will —
the only reliable fix is a power cycle, or re-flashing so `main.py` does not
run at boot.

**`timed out waiting for the device to finish executing code`** means execution
started but the board went quiet. The timeout is an *idle* one, resetting each
time bytes arrive, so this means genuine silence. For a legitimately long
operation, wait forever:

```bash
rupico -p $P --timeout 0 run /long_job.py
```

## `MemoryError` on the device

The board ran out of RAM. Both file transfer directions are chunked
specifically to avoid this, so if you see it during `cat`, `get` or `put`,
that is worth reporting.

More often it comes from *your* code — a Pico has roughly 192 KB. Check with:

```bash
rupico -p $P run-snippet "import gc; gc.collect(); print(gc.mem_free())"
```

## Sync copies a file that hasn't changed

Two likely causes:

**The firmware has no sha256.** rupico then falls back to comparing file sizes.
Check:

```bash
rupico -p $P run-snippet "
try:
    import hashlib; print('hashlib', hasattr(hashlib, 'sha256'))
except ImportError: print('no hashlib')
try:
    import uhashlib; print('uhashlib', hasattr(uhashlib, 'sha256'))
except ImportError: print('no uhashlib')"
```

**Line endings differ.** A file saved CRLF locally and LF on the device is
genuinely different content and will copy every time.

## Sync ignores a file it shouldn't (or vice versa)

Ignore patterns match **path components, not substrings**. A bare `.pyc`
matches a file *named* `.pyc` and nothing else — write `*.pyc` for the
extension. Full rules: [Pattern syntax](Syncing#pattern-syntax).

Check what is actually being excluded with a dry run:

```bash
rupico -p $P sync --dry-run -v
```

## `remote path '...' does not exist on the device`

`sync-from-device` refuses a device path that is not there. This is deliberate:
treating a missing path as an empty directory, with `--delete`, would mean
"delete every local file".

Check the path:

```bash
rupico -p $P ls /
```

## "Both local and remote changed since last sync"

A conflict — the file was edited on both sides. rupico leaves both copies
alone and exits `2`. Compare them, then either copy the version you want across
by hand or overwrite with `rupico -p $P sync --force`.

Full detail: [Conflicts](Syncing#conflicts).

## A `.rupico-tmp-*` file appeared on the device

That is a staging file from an interrupted upload. rupico normally cleans up
after itself; one survives only if the process was killed outright (`SIGKILL`,
or a crash).

It is harmless — the built-in ignore rules skip it, and `sync-to-device` sweeps
stale ones. To remove it by hand:

```bash
rupico -p $P rm /path/.rupico-tmp-yourfile.py
```

The presence of one means that upload did **not** complete. The original file
is intact — that is the point of staging — but the new content never landed.

## `internal protocol error in rupico`

rupico's framing desynced from the device. Usually one of:

- Code that printed a raw `0x04` byte, which is the stream delimiter.
- Another program writing to the same port concurrently.
- A genuine bug.

Reconnecting resets the state. If it reproduces from a specific snippet,
that is worth an issue.

## Output from `run` is missing its first characters

Fixed, but worth knowing if you are on an older build: raw-paste mode has no
`OK` banner, and stripping one anyway ate real output — `print("OKAY")` came
back as `AY`. If you see this, you are running a build from before that fix.

## The GUI freezes during a transfer

Expected. Device I/O runs on the UI thread, so the window stops redrawing until
the operation finishes. Nothing is wrong; use the CLI for bulk work.

## The GUI shows boxes instead of icons

A missing glyph in egui's default font. There is a test that guards against
this on labels in the shipped source, so if you see it, please report which
control.

## Getting more detail

`--verbose` on sync commands prints every decision. `--json` gives the full
action list including notes on skipped deletes:

```bash
rupico -p $P sync --dry-run --json | jq '.actions[] | select(.op | startswith("skip") | not)'
```

For device-side questions, `run-snippet` is the direct route:

```bash
rupico -p $P run-snippet "import os; print(os.statvfs('/'))"   # free space
rupico -p $P run-snippet "import sys; print(sys.implementation)"
```
