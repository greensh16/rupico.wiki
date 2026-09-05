# How It Works

Why rupico behaves the way it does. Useful if you are extending it, debugging
something odd, or wondering why a decision was made.

## The raw REPL

MicroPython boards expose a *raw REPL* over serial: a mode where the host sends
Python source, the board compiles and runs it, and the results come back in a
framed response. rupico drives that protocol and builds everything else on top.

Every device operation is therefore **a small Python program sent to the
board**. Listing a directory sends a script that walks it and prints JSON;
reading a file sends one that base64-encodes it in chunks. There is no special
file-transfer protocol on the wire — just code and its output.

That has a consequence worth internalising: anything rupico can do, you could
do by hand with `run-snippet`. And anything the board cannot do in Python,
rupico cannot do either.

### Two execution protocols

| | Framing | Used for |
|---|---|---|
| **Classic raw REPL** | `OK` banner, then `<stdout>\x04<stderr>\x04` | filesystem helpers |
| **Raw-paste** | flow-controlled upload, then `\x04<stdout>\x04<stderr>\x04` | running user code |

Raw-paste is the faster path with built-in flow control, supported by newer
firmware. rupico probes for it once per connection and caches the answer,
falling back to classic where the board declines or does not understand the
request.

The critical difference: **classic has an `OK` banner, raw-paste does not.**
Stripping a leading `OK` from raw-paste output would eat real program output —
`print("OKAY")` would come back as `AY`, and `print("OK")` as nothing at all.

### Timeouts

Two independent budgets:

- **Handshake timeout** — always finite, so a dead or non-MicroPython port
  fails fast instead of hanging. Applies to entering the raw REPL and to the
  fixed-size raw-paste negotiation.
- **Read timeout** — an *idle* deadline that resets whenever bytes arrive, so
  long transfers and chatty programs are never cut off. `--timeout 0` disables
  it entirely.

Keeping these separate is what lets `--timeout 0` be safe: your program can run
forever, but a board that never answers the handshake still errors out.

## File transfers

**Both directions are chunked.** A Pico has roughly 192 KB of RAM, and base64
expands data by a third. Holding a whole file *and* its encoded form at once
fails with `MemoryError` long before the flash fills up. So:

- Reads stream 1536-byte chunks (a multiple of 3, so the concatenated base64
  has no interior padding and stays decodable as one string).
- Writes send 2048-byte chunks.

Both still cost a single round trip.

**Writes are staged.** `write_file` uploads into a sibling `.rupico-tmp-<name>`
and renames it over the target only once every chunk has landed. Writing
directly would truncate the target on the first chunk, so a timeout partway
through a `flash-main` would leave a half-written `main.py` that the board then
tries to run at the next reset.

The rename removes any existing destination first, because `os.rename` refuses
an existing target on FAT filesystems.

If the process is killed outright (`SIGKILL`), the staging file survives. It is
in the built-in ignore list so sync never picks it up, and `sync-to-device`
sweeps stale ones it finds.

## Why content hashes, not timestamps

Boards like the Pico have no battery-backed real-time clock. File modification
times are whatever the board believed at write time — frequently all identical,
or fixed at some epoch. Diffing by mtime on such a device is guesswork.

rupico compares sha256 hashes instead. `list_tree_hashed` walks the whole
remote tree and returns paths, sizes and hashes in **one exec**, which matters
over a 115200-baud link where per-directory round trips dominate.

Where the firmware has no sha256 at all (neither `hashlib` nor `uhashlib`),
hashes come back as null and comparison falls back to file size.

### Missing versus empty

`list_tree_hashed` distinguishes "this path does not exist" from "this
directory is empty" — the former returns `None`, the latter an empty list.

That distinction is load-bearing. Conflating them means a mistyped remote path
reads as "the device has no files", which combined with `--delete` on a
download means "delete every local file". Uploading to a missing path is fine —
it gets created — so only the download direction treats it as an error.

Similarly, a file the walk cannot read is skipped individually rather than
aborting; a partial listing reported as complete would make `--delete` remove
everything after the failure point.

## Escaping

Because operations are Python source built by string interpolation, any
user-controlled value spliced into a snippet is escaped and quoted. A path
containing a quote or backslash would otherwise break the program or, worse,
execute something unintended.

If you extend the device-side snippets, run every interpolated value through
the escaping helper.

## Error taxonomy

`MicroPythonError` separates causes that need different responses:

| Variant | Meaning |
|---|---|
| `Serial`, `Io`, `Utf8` | Transport and decoding failures |
| `HandshakeTimeout` | The board never entered the raw REPL |
| `ExecTimeout` | It stopped responding mid-execution |
| `Remote` | The *device* raised — a Python traceback came back on stderr |
| `Protocol` | rupico's own framing desynced |

The distinction between `Remote` and `Protocol` is the useful one: the first is
your code's problem, the second is rupico's.

## Layering

```
        ┌──────────────┐   ┌──────────────┐
        │  rupico CLI  │   │  rupico_gui  │
        └──────┬───────┘   └──────┬───────┘
               └────────┬─────────┘
                ┌───────▼────────┐
                │  rupico::sync  │   directory diff + transfer
                └───────┬────────┘
          ┌─────────────▼──────────────┐
          │  rupico::micropython       │   raw REPL, files, exec
          └─────────────┬──────────────┘
                   serial port
```

The library is the only place that speaks the wire protocol and the only place
that implements sync. Both front ends are thin: they choose options, render
results, and otherwise delegate. Presentation never leaks downward — the sync
engine reports decisions through a callback and never prints.
