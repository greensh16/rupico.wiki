# CLI Reference

## Global flags

These apply to every subcommand.

| Flag | Meaning |
|---|---|
| `-p, --port <PORT>` | Serial port for commands that talk to a device. Required by everything except `ports`, `init` and `help`. |
| `-q, --quiet` | Suppress non-essential output. Errors and primary results are still printed. |
| `--json` | Machine-readable JSON. Supported by `ports`, `ls` and the sync commands. |
| `--baud <RATE>` | Serial baud rate (default `115200`). |
| `--timeout <SECS>` | Idle read timeout (default `3`). See below. |

### `--timeout` is an *idle* timeout

The timer resets every time the device sends data, so a long transfer or a
chatty program never trips it — only genuine silence does.

`--timeout 0` waits forever, which is what you want when running a program that
loops:

```bash
rupico -p $P --timeout 0 run /blink.py
```

The raw-REPL handshake keeps its own finite timeout regardless, so a dead or
non-MicroPython port still fails fast instead of hanging.

### Exit codes

| Code | Meaning |
|---|---|
| `0` | Success. |
| `1` | rupico or the device failed — bad port, timeout, remote error. |
| `2` | A workspace `sync` found files changed on both sides and skipped them. |
| `3` | Code run with `run`, `run-local` or `run-snippet` raised on the device. |

Exit code `3` is worth wiring into CI: without it, a script cannot tell a clean
run from a traceback.

In `--quiet` mode the device's stdout goes to stdout and its stderr goes to
stderr, so the two can be redirected separately:

```bash
rupico -q -p $P run /main.py > out.txt 2> err.txt
```

---

## Discovery

### `ports`

```bash
rupico ports
rupico ports --only-micropython
rupico ports --probe
rupico ports --json
```

Detection is passive by default — classification by USB vendor ID, with nothing
written to any port. `--probe` opts into opening **every** port and running an
identification snippet, which is how you find a board behind a generic
USB-serial bridge. `--only-micropython` filters to detected boards.

JSON output:

```json
[
  { "port": "/dev/cu.usbmodem101", "is_micropython": true },
  { "port": "/dev/cu.Bluetooth-Incoming-Port", "is_micropython": false }
]
```

---

## Device filesystem

All of these require `--port`.

### `ls [PATH]`

```bash
rupico -p $P ls              # defaults to "/"
rupico -p $P ls /app
rupico -p $P ls -R /         # recursive
rupico -p $P ls -l /         # type, size, modified time
rupico -p $P ls --json /app
```

| Flag | |
|---|---|
| `-R, --recursive` | Recurse into subdirectories |
| `-l, --long` | Show type, size and modification time |
| `--json` | JSON instead of text |

Note that modification times come from the device, which on a board without a
battery-backed clock are not meaningful. Do not build tooling on them — see
[How sync decides](Syncing#how-sync-decides).

JSON output (non-recursive):

```json
[
  {
    "path": "/main.py",
    "name": "main.py",
    "is_dir": false,
    "size": 123,
    "modified": 1733550000
  }
]
```

### `cat PATH`

Prints a file to stdout. Text only — it decodes as UTF-8 and will fail on
binary. Use `get` for binary files.

### `put LOCAL REMOTE`

Uploads a host file to the device.

```bash
rupico -p $P put ./blink.py /blink.py
```

The transfer is staged: data goes to a temporary sibling file and is renamed
into place only once every chunk has landed. An interrupted upload therefore
leaves the previous contents intact rather than a truncated file.

### `get REMOTE LOCAL`

Downloads a device file to the host. Binary-safe.

### `rm PATH` / `mkdir PATH`

Remove a file; create a directory. `rm` does not remove directories — use the
device's own `os.rmdir` via `run-snippet` for that, or the GUI's tree.

---

## Running code

### `run REMOTE_PATH`

Executes a file already on the device.

```bash
rupico -p $P run /main.py
```

Normal output is split into labelled `--- stdout ---` and `--- stderr ---`
sections, colourised when stdout is a TTY. With `--quiet` the labels are
dropped and the two streams go to the host's stdout and stderr respectively.

### `run-local LOCAL_PATH`

Uploads a host file to a temporary device path, runs it, and removes it —
even if the script raised. Good for iterating without leaving artefacts.

The temporary path includes the process id, so two rupico processes driving
the same board do not overwrite each other.

### `run-snippet CODE`

Runs an inline snippet.

```bash
rupico -p $P run-snippet "import gc; print(gc.mem_free())"
```

### `flash-main LOCAL_PATH` / `run-main`

`flash-main` writes a host script to `/main.py`. `run-main` triggers a soft
reboot so `boot.py` and `main.py` run.

After `run-main` the board is outside the raw REPL, so the connection is
deliberately dropped; reconnect for further commands.

### `stop`

Sends Ctrl-C to interrupt a running program.

---

## Syncing

`sync-to-device`, `sync-from-device` and `sync` have their own page:
**[Syncing](Syncing)**.

Note that the two low-level commands take **positional** paths, and the source
comes first in both:

```bash
rupico -p $P sync-to-device ./src /app      # <LOCAL> <REMOTE>
rupico -p $P sync-from-device /app ./src    # <REMOTE> <LOCAL>
```

---

## `init TEMPLATE [DEST]`

Scaffolds a starter project locally; no device needed.

```bash
rupico init blink            # creates ./blink/blink.py
rupico init blink my-blink   # creates ./my-blink/blink.py
```

Templates: `blink`, `button`, `uart`. The target directory must either not
exist, or exist and be empty.

---

## `update`

```bash
rupico update --check    # report only
rupico update            # download, verify and replace this executable
```

Checks GitHub Releases for a newer version, downloads the archive for your
platform, verifies it against the release's published `SHA256SUMS`, and
replaces the running executable.

**It fails closed.** If the release publishes no `SHA256SUMS`, or the listing
does not cover the archive, or the digest does not match, nothing is
installed. A malformed version tag is never treated as newer.

Only the binary you invoked is replaced. If you use both `rupico` and the
desktop app, update each one — the GUI has its own **Check for updates** in the
version button on its toolbar.

Nothing happens automatically: there is no background check and no network
traffic unless you run this command.

If the executable lives somewhere you cannot write (a system-wide install, or
one managed by a package manager), the update fails with a message saying so —
update it the way you installed it instead.

---

## `repl`

A bare-bones terminal bridge to the device REPL.

```bash
rupico -p $P repl
```

- Reads lines from stdin and forwards them; prints device output continuously.
- **Ctrl-C is forwarded to the device** to interrupt whatever is running there;
  it does not quit the proxy.
- Exit with Ctrl-D (EOF on stdin).

This is line-based, not a full terminal emulator — no tab completion, no
history, no raw-mode key handling. For anything more, use a dedicated terminal
program.
