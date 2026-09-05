# Library API

`rupico` is a library first; the CLI and GUI are both thin front ends over it.
Two modules:

- **`rupico::micropython`** — the device: raw REPL, filesystem, execution.
- **`rupico::sync`** — directory diff and transfer between host and device.

```toml
[dependencies]
rupico = { git = "https://github.com/greensh16/rupico" }
```

---

## Talking to a device

```rust
use rupico::micropython::{MicroPythonDevice, Result};

fn main() -> Result<()> {
    let mut dev = MicroPythonDevice::connect("/dev/cu.usbmodem101")?;
    dev.enter_raw_repl()?;

    let res = dev.run_snippet("print('hello from the board')")?;
    println!("stdout: {}", res.stdout);
    println!("stderr: {}", res.stderr);

    dev.exit_raw_repl()?;
    Ok(())
}
```

`connect` uses sensible defaults (115200 baud, 3-second timeout). For control
over both, use `open`:

```rust
use std::time::Duration;

let mut dev = MicroPythonDevice::open("/dev/cu.usbmodem101", 115_200, Duration::from_secs(3))?;
dev.set_read_timeout(None); // wait forever — for long-running programs
```

`set_read_timeout(None)` disables the *idle* read timeout only. The raw-REPL
handshake keeps its own finite budget, so a dead port still fails fast.

### Connection and REPL control

| Method | Purpose |
|---|---|
| `connect(path)` / `open(path, baud, timeout)` | Open a port |
| `enter_raw_repl()` / `exit_raw_repl()` | Enter and leave raw REPL |
| `recover()` | Re-interrupt and re-enter raw REPL after a desync |
| `interrupt()` / `stop_current_program()` | Send Ctrl-C |
| `soft_reboot()` / `run_main()` | Reboot so `boot.py` / `main.py` run |
| `set_read_timeout(Option<Duration>)` | Change the idle timeout |

`recover()` is what you want in an error handler. A raw-REPL failure usually
means the protocol desynced partway through a frame, and continuing on that
connection produces confusing failures. Recover, or drop the handle.

### Execution

| Method | Returns |
|---|---|
| `run_snippet(code)` | `ExecResult { stdout, stderr }` |
| `run_file(path)` | `ExecResult` — runs a file already on the device |
| `flash_main_script(source)` | writes `/main.py` |
| `exec_raw(code)` | raw-paste where supported, else classic |
| `exec_raw_classic(code)` | classic raw REPL only |

`exec_raw` is the general path; the filesystem helpers deliberately use
`exec_raw_classic`. A non-empty `stderr` means the device raised — it is not an
`Err`, because a traceback is a legitimate result of running code.

> [!IMPORTANT]
> The raw-REPL protocol delimits stdout and stderr with a literal `0x04` byte.
> Code that prints a raw `0x04` will desync the framing. Transport binary data
> base64-encoded, as the file helpers do.

### Filesystem

| Method | Notes |
|---|---|
| `list_dir(path)` | `Vec<RemoteEntry>` — name, is_dir, size, optional mtime |
| `list_tree_hashed(root)` | `Option<Vec<RemoteTreeEntry>>` — whole tree with sha256, one round trip |
| `read_file(path)` / `read_text_file(path)` | chunked; binary-safe |
| `write_file(path, &[u8])` / `write_text_file(path, &str)` | chunked and **staged** |
| `remove` / `mkdir` / `rmdir` / `rename` | |

Two subtleties that matter:

**`list_tree_hashed` returns `Option`.** `None` means the root does not exist;
`Some(vec![])` means it exists and is empty. Conflating them is how a mirroring
tool deletes everything — see
[Missing versus empty](How-It-Works#missing-versus-empty).

**`write_file` is atomic-ish.** It stages into a sibling `.rupico-tmp-<name>`
and renames into place, so an interrupted write leaves the previous contents
rather than a truncated file.

### Port discovery

```rust
use rupico::micropython::vid_looks_micropython;

for port in serialport::available_ports()? {
    if vid_looks_micropython(&port.port_type) {
        println!("board: {}", port.port_name);
    }
}
```

Passive — vendor ID only, nothing written. `MICROPYTHON_USB_VIDS` holds the
recognised IDs.

---

## Syncing

```rust
use rupico::{micropython::MicroPythonDevice, sync};
use std::path::Path;

let mut dev = MicroPythonDevice::connect("/dev/cu.usbmodem101")?;
dev.enter_raw_repl()?;

let opts = sync::SyncOptions {
    delete: false,
    dry_run: true,          // plan only
    ignore: vec!["*.pyc".into()],
    force: false,
};

let outcome = sync::to_device(
    &mut dev,
    Path::new("./src"),
    "/app",
    &opts,
    None,                    // no baseline: no conflict detection
    None,                    // no progress callback
)?;

println!("{} would be uploaded", outcome.count("upload"));
for action in &outcome.actions {
    println!("{:>14}  {}", action.op, action.remote.as_deref().unwrap_or(""));
}
```

`sync::from_device` is the mirror image, taking the remote root first.

### Reporting progress

Pass a `Reporter` to see decisions as they happen rather than at the end:

```rust
let mut report = |a: &sync::SyncAction| {
    if a.op == "upload" {
        println!("uploading {}", a.remote.as_deref().unwrap_or(""));
    }
};

let outcome = sync::to_device(
    &mut dev, Path::new("./src"), "/app", &opts, None, Some(&mut report),
)?;
```

The engine never prints anything itself — all presentation is the caller's.

### Conflict detection

Pass the manifest from the previous sync as the baseline. A file whose local
copy, remote copy and baseline all differ is reported as a `conflict`, left
untouched, and counted in `outcome.conflicts`:

```rust
let (root, cfg) = sync::find_workspace_config(&std::env::current_dir()?)?;
let mut state = sync::load_workspace_state(&root);

let outcome = sync::to_device(
    &mut dev,
    &root.join(&cfg.local_root),
    &cfg.remote_root,
    &opts,
    Some(&state.files),      // the baseline
    None,
)?;

if outcome.conflicts > 0 {
    eprintln!("{} conflicting file(s); left untouched", outcome.conflicts);
} else if !opts.dry_run {
    state.files = outcome.manifest;
    state.last_sync_to_device = sync::now_secs();
    sync::save_workspace_state(&root, &state)?;
}
```

Note the ordering: only record the new manifest when you actually applied the
sync. `outcome.manifest` deliberately keeps the *old* baseline hash for
conflicted files, so the conflict is detected again next run instead of being
silently adopted.

### Ignore helpers

`build_ignore_patterns(root, extra)` assembles built-ins, `.rupicoignore` and
your extras. `parse_ignore_file(contents)` parses ignore-file text. Pattern
semantics are described in [Syncing](Syncing#pattern-syntax).

---

## Errors

Everything returns `rupico::micropython::Result<T>`, over `MicroPythonError`:

```rust
use rupico::micropython::MicroPythonError;

match dev.list_dir("/nope") {
    Err(MicroPythonError::Remote(msg)) => eprintln!("the board raised:\n{msg}"),
    Err(MicroPythonError::Protocol(msg)) => eprintln!("rupico desynced: {msg}"),
    Err(MicroPythonError::HandshakeTimeout) => eprintln!("not a MicroPython board?"),
    Err(e) => eprintln!("{e}"),
    Ok(entries) => println!("{} entries", entries.len()),
}
```

`Remote` means your code or the device is at fault; `Protocol` means rupico is.
Treat the second as a bug worth reporting.
