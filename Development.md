# Development

## Layout

```
src/
  lib.rs              exports the two library modules
  micropython.rs      raw REPL, device filesystem, execution
  sync.rs             directory diff and transfer
  main.rs             the `rupico` CLI
  bin/rupico_gui.rs   the desktop app
tests/
  cli_smoke.rs        integration tests against the built binary
```

The library is the only place that speaks the wire protocol and the only place
that implements sync. Both front ends choose options, render results, and
delegate. If you find yourself writing serial bytes or diff logic in a binary,
it belongs in the library instead.

## Commands

```bash
cargo run -- --help                        # the CLI
cargo run --features gui --bin rupico_gui  # the desktop app
cargo test --all-features                  # everything
cargo test --test cli_smoke                # integration tests only
cargo test strip_ok_banner                 # any substring of a test name
cargo fmt
cargo clippy --all-targets --all-features
```

The desktop app is behind the `gui` feature, so remember `--features gui` (or
`--all-features`) when building or testing anything that touches it. CI checks
both shapes: the default CLI-only build that `cargo install rupico` produces,
and the full build that release archives are made from.

## Testing without hardware

`cargo test` needs no board.

`src/micropython.rs` contains a scripted in-memory serial port (`mod fake`)
implementing `serialport::SerialPort`. It emulates the raw-REPL banner,
raw-paste negotiation in all three of its outcomes (supported, declined, not
understood), and the `\x04` stdout/stderr framing. Tests drive a real
`MicroPythonDevice` against it:

```rust
let (mut dev, _port) = fake::device(Some(Paste::Supported), vec![("OKAY\n", "")]);
let res = dev.run_snippet("print('OKAY')").unwrap();
assert_eq!(res.stdout, "OKAY\n");
```

The fake also records everything the host wrote, so tests can assert on the
Python actually transmitted:

```rust
let sent = port.written_text();
assert!(sent.contains("print('null')"));
```

### What the fake cannot test

The fake replies with canned frames, so **it cannot see the Python that runs on
the board**. Changing a device-side snippet will not fail a fake-device test.

That gap is partly covered by asserting on the transmitted program, as above —
which is why several tests check the generated source rather than a response.
But it is only a proxy. **The embedded snippets are verified for real only
against hardware.** Bear that in mind when changing anything inside a
`concat!(...)` Python block.

### Verify tests actually fail

A test that passes on correct code proves nothing on its own. When adding one
for a bug, reintroduce the bug and confirm the test fails. Several tests here
were written that way, and it caught two that were silently vacuous.

## Things worth knowing before you change them

**Never run raw-paste output through the `OK` banner strip.** Only the classic
protocol has that banner. Stripping it in raw-paste eats real program output.
There is a test pinning this.

**`list_tree_hashed` returns `Option`.** `None` is "root does not exist";
`Some(vec![])` is "exists and is empty". Collapsing them makes
`sync-from-device --delete` erase the local tree.

**Escape every interpolated value in a device snippet.** Operations are Python
source built with `format!`. An unescaped hole is a correctness and safety bug.

**Bound fixed-size protocol exchanges with `handshake_timeout`, not
`read_timeout`.** `--timeout 0` disables the latter; a handshake that waits
forever hangs the tool on firmware that never answers.

**`SyncAction::op` values are a stable contract** for `--json`. Add fields
rather than renaming ops.

**egui's default font covers far less than you would expect.** `⇄`, `→`, `⌫`,
`⌄` and `⌃` are all absent and render as empty boxes — this shipped three
separate times before being caught. `ui_labels_use_only_confirmed_glyphs` scans
the GUI source's widget labels and fails on any non-ASCII character not in
`VISUALLY_CONFIRMED`. Add to that list only after seeing the character render
in the real window.

`Fonts::has_glyph` is *not* a usable substitute: it reports `▶`, `⚡`, `●` and
`⚠` as missing even though they render, because it does not consult the emoji
fallback font.

## Testing against a board

Some behaviour can only be confirmed on hardware — anything inside a device
snippet, and anything about real timing. A useful sequence:

```bash
P=/dev/cu.usbmodem101

# protocol: output beginning with "OK" must survive raw-paste
rupico -q -p $P run-snippet "print('OKAY')"     # expect: OKAY
rupico -q -p $P run-snippet "print('OK')"       # expect: OK

# chunked transfer round trip
head -c 48000 /dev/urandom > /tmp/blob.bin
rupico -p $P put /tmp/blob.bin /tmp_blob.bin
rupico -p $P get /tmp_blob.bin /tmp/blob_back.bin
cmp /tmp/blob.bin /tmp/blob_back.bin && echo "round trip ok"
rupico -p $P rm /tmp_blob.bin

# exit codes
rupico -q -p $P run-snippet "print('fine')";        echo "expect 0: $?"
rupico -q -p $P run-snippet "raise ValueError('x')" >/dev/null 2>&1; echo "expect 3: $?"
```

> [!CAUTION]
> Do destructive testing — deletes, `--delete` syncs, `flash-main` — against a
> scratch directory you created, never against real project files on the board.
> `flash-main` in particular overwrites `/main.py`.

Always clean up afterwards, and check the board is back to its original
contents with `rupico -p $P ls -R /`.

## Driving the GUI programmatically

On macOS, egui exposes an accessibility tree, so the main window's widgets can
be clicked by name once Terminal has Accessibility permission:

```bash
osascript -e 'tell application "System Events" to tell process "rupico_gui" \
  to click button "Connect" of group 1 of window 1'
```

Two caveats found the hard way:

- **`egui::Window` contents are not exposed** — the sync panel has to be
  clicked by screen coordinate.
- **Synthetic keystrokes do not reach egui text widgets.** Clicks work;
  `keystroke` does not. Anything requiring typed input has to be tested by
  hand.

`screencapture -x` works for screenshots once Screen Recording permission is
granted. Note that a window captured mid-open-animation appears skewed — wait
for it to settle before drawing conclusions from a screenshot.

## Style

Match the surrounding code: doc comments on public items, and comments that
explain *why* rather than restating *what*. Several of the non-obvious
decisions in this codebase exist because a subtle bug was found the hard way —
where that is so, the comment says which bug.
