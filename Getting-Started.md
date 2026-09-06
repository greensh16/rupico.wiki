# Getting Started

## Requirements

- A recent Rust toolchain (`rustup` recommended). rustc **1.95 or newer** is
  required and enforced via `rust-version` in `Cargo.toml`.
- A board flashed with MicroPython — a Raspberry Pi Pico, or anything else
  exposing a MicroPython raw REPL over serial.
- A USB cable that carries data. A surprising number of cables are
  charge-only, and a charge-only cable looks exactly like a dead board: no
  port appears at all.

## Install

Prebuilt binaries for macOS, Linux and Windows are attached to every
[release](https://github.com/greensh16/rupico/releases); each archive contains
both `rupico` and `rupico_gui`.

From crates.io:

```bash
cargo install rupico                    # CLI only
cargo install rupico --features gui     # CLI plus the desktop app
```

The desktop app sits behind the `gui` feature because it pulls in a graphics
stack that more than doubles the dependency count — most people installing the
CLI do not want to compile it.

Or from a clone:

```bash
git clone https://github.com/greensh16/rupico
cd rupico
cargo install --path .                    # CLI only
cargo install --path . --features gui     # both

cargo run -- --help                       # without installing
cargo run --features gui --bin rupico_gui # the desktop app
```

## Finding your board

```bash
rupico ports
```

```
[mp] /dev/cu.usbmodem101
[mp] /dev/tty.usbmodem101
/dev/cu.Bluetooth-Incoming-Port
```

Ports marked `[mp]` look like MicroPython boards. **This detection is passive**:
rupico classifies a port by its USB vendor ID and never opens or writes to it.
That keeps unrelated serial hardware safe, and it is why detection is by vendor
ID rather than by asking each port what it is.

Two vendor IDs are recognised: `0x2E8A` (Raspberry Pi) and `0xF055` (the
generic MicroPython/pyboard VID).

### If your board isn't marked

A board behind a generic USB-serial bridge — CP210x, CH340, FTDI — has the
bridge's vendor ID, which says nothing about what is on the other end. For
those, opt in to active probing:

```bash
rupico ports --probe
```

`--probe` opens **every** port and runs a small identification snippet. It
writes a few bytes to each one, so only use it when you know what else is
plugged in.

### macOS: pick the `cu.` node, not `tty.`

macOS exposes each USB serial device twice. Use `/dev/cu.*` — the "callout"
node. `/dev/tty.*` blocks waiting for carrier detect and will appear to hang.

```bash
rupico -p /dev/cu.usbmodem101 ls /     # right
rupico -p /dev/tty.usbmodem101 ls /    # may hang
```

The GUI picks the `cu.` node automatically.

## First commands

Every device command needs `--port` (or `-p`):

```bash
P=/dev/cu.usbmodem101

rupico -p $P ls /                    # list the device filesystem
rupico -p $P ls -R -l /              # recursive, with sizes and times
rupico -p $P cat /main.py            # print a file
rupico -p $P run-snippet "import sys; print(sys.implementation)"
```

That last one is the quickest confidence check that everything works:

```
(name='micropython', version=(1, 27, 0), _machine='Raspberry Pi Pico with RP2040')
```

## Moving code onto the board

For a single file:

```bash
rupico -p $P put ./blink.py /blink.py
rupico -p $P run /blink.py
```

To iterate on a local file without leaving it on the board:

```bash
rupico -p $P run-local ./blink.py
```

This uploads to a temporary path, runs it, and removes it afterwards — even if
the script raised.

To make it the program the board runs at power-on:

```bash
rupico -p $P flash-main ./blink.py   # writes /main.py
rupico -p $P run-main                # soft reboot so boot.py / main.py run
```

For a whole project directory, see [Syncing](Syncing).

## Starter projects

```bash
rupico init blink          # creates ./blink/blink.py
rupico init button
rupico init uart
```

Templates are purely local; no device required. Each writes a single `.py`
file into a new (or existing but empty) directory.

## Stopping a runaway program

```bash
rupico -p $P stop
```

Sends Ctrl-C to interrupt whatever is running. If a program is printing
continuously and ignoring interrupts, see
[Troubleshooting](Troubleshooting#a-command-hangs-or-times-out).

## Next

- [CLI Reference](CLI-Reference) — every command and flag
- [Syncing](Syncing) — keeping a folder and the board in step
- [The GUI](The-GUI) — the desktop app
