# Syncing

Keeping a folder on your machine and a directory on the board in step. This is
the loop most people want: **edit locally, sync, run.**

There are three ways in, all built on the same engine:

| | Conflict detection | Best for |
|---|---|---|
| `rupico sync` (workspace) | **yes** | day-to-day work on a project |
| `rupico sync-to-device` / `sync-from-device` | no | one-off transfers, scripts |
| The GUI's Sync panel | no | occasional pushes without the terminal |

---

## Workspace sync

Put a `.rupico.toml` in your project root:

```toml
# Local directory, relative to this file
local_root = "src"

# Directory on the device that should mirror it
remote_root = "/app"
```

Then, from anywhere inside the project:

```bash
rupico -p $P sync                # upload  src/ -> /app
rupico -p $P sync --from-device  # download /app -> src/
```

rupico walks up from the current directory to find `.rupico.toml`, so you do
not have to be at the root.

### Flags

| Flag | Effect |
|---|---|
| `--dry-run` | Plan everything, change nothing. Always worth running first. |
| `-v, --verbose` | Print each decision as it is made. |
| `--delete` | Mirror mode: remove destination entries absent from the source. |
| `--ignore PATTERN` | Extra ignore pattern; repeatable. |
| `--force` | Overwrite conflicting files instead of skipping them. |
| `--json` | Machine-readable summary. |

### A typical session

```bash
$ rupico -p $P sync --dry-run
DRY RUN: would upload /home/me/proj/src/app.py -> /app/app.py
DRY RUN: would upload /home/me/proj/src/lib/util.py -> /app/lib/util.py

$ rupico -p $P sync -v
sync-to-device: uploading /home/me/proj/src/app.py -> /app/app.py
sync-to-device: uploading /home/me/proj/src/lib/util.py -> /app/lib/util.py

# edit one file, then:
$ rupico -p $P sync -v
sync-to-device: skipping unchanged /app/lib/util.py
sync-to-device: uploading /home/me/proj/src/app.py -> /app/app.py
```

Only what actually changed moves. Directories are created as needed.

---

## How sync decides

**Content hashes, never timestamps.** A Pico has no battery-backed real-time
clock, so its file modification times are meaningless — often all identical, or
stuck at some epoch from when the firmware was built. Any tool that diffs by
mtime on such a board is guessing.

rupico instead compares sha256 hashes. The whole device tree — paths, sizes and
hashes — arrives in a **single round trip**, so a sync over a slow serial link
costs one exec rather than one per directory.

If the firmware has no sha256 (neither `hashlib` nor `uhashlib`), rupico falls
back to comparing file sizes. That is weaker — a same-size edit will be missed
— but it is the best available on that firmware.

---

## Ignore rules

Three sources, combined:

1. **Built-in:** `.git`, `__pycache__`, `.venv`, `target`, and `.rupico-tmp-*`
   (rupico's own staging files).
2. **`.rupicoignore`** at the local root of the sync.
3. **`--ignore PATTERN`**, repeatable.

### Pattern syntax

- A pattern **without** `/` matches any path *component* equal to it.
  `target` ignores `target/` anywhere, but not `mytarget/`.
- A pattern **with** `/` matches that relative path and everything inside it.
  `lib/vendor` ignores `lib/vendor/**` but not `other/lib/vendor`.
- `*` and `?` are wildcards in either form.
- A leading `/` is stripped — patterns are always relative to the sync root.

> [!IMPORTANT]
> Matching is per component, **not** substring. A bare `.pyc` matches a file
> *named* `.pyc` and nothing else. If you mean the extension, write `*.pyc`.

Example `.rupicoignore`:

```
*.pyc
*.bak
tests/
docs/
```

### First download into an empty folder

On a first `sync-from-device` the local folder has no `.rupicoignore` yet — the
only copy is on the device. rupico reads it from there, so the very first sync
still honours the project's rules instead of dragging down everything they
exist to exclude.

---

## Conflicts

Only workspace `sync` tracks a baseline, so only it can detect conflicts.

After each successful sync, rupico records a per-file hash manifest in
`.rupico-state.json` beside your `.rupico.toml`. On the next run, a file whose
**local copy, remote copy and recorded baseline all differ** has been edited on
both sides.

When that happens rupico:

- leaves **both** copies untouched,
- keeps the *old* baseline, so the conflict is reported again next run rather
  than being silently adopted,
- prints a warning,
- and exits with code **2**.

```
sync-to-device: WARNING: both local and remote changed since last sync for /app/app.py (skipped)
1 file(s) changed on both sides and were left untouched. Inspect them, then
re-run with --force to overwrite, or copy the side you want across by hand.
```

To resolve, either copy the version you want across by hand, or overwrite:

```bash
rupico -p $P sync --force
```

`--force` exits `0` — it resolved the conflicts you told it to resolve.

> [!NOTE]
> The low-level `sync-to-device` / `sync-from-device` commands and the GUI panel
> keep no baseline. They never report conflicts and always overwrite the
> destination.

### `.rupico-state.json`

```json
{
  "last_sync_to_device": 1733551000,
  "last_sync_from_device": null,
  "files": {
    "app.py": "ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad"
  }
}
```

It is written atomically (temp file plus rename), so an interrupted run cannot
leave it truncated. Deleting it is safe — you lose only conflict detection
until the next successful sync rebuilds it.

---

## `--delete` (mirror mode)

Without `--delete`, sync only adds and updates; anything already on the
destination stays. With it, entries absent from the source are removed.

Two behaviours worth knowing:

**A directory that still holds ignored files cannot be removed.** rupico warns
and carries on rather than aborting a sync that has already deleted other
things:

```
sync-to-device: WARNING: could not delete remote directory /app/leftover (skipped): OSError: 39
```

(`OSError: 39` is `ENOTEMPTY`.)

**A missing source path is an error, not an empty tree.** If you point
`sync-from-device` at a device path that does not exist, rupico refuses:

```
device error:
remote path '/aap' does not exist on the device
```

This guard matters: without it, "the device has no files there" combined with
`--delete` would mean "delete every local file", and a single typo would empty
your project directory.

---

## Symlinks

- Symlinks **to files** are followed, so a linked-in shared module syncs.
- Symlinks **to directories** are skipped with a warning. Following them risks
  a link pointing at an ancestor and an endless walk.
- Broken symlinks are skipped with a warning.

They are never silently ignored — you always get a line on stderr.

---

## JSON output

`--json` emits a summary instead of running text:

```json
{
  "direction": "to_device",
  "local_root": "/home/me/proj/src",
  "remote_root": "/app",
  "actions": [
    { "op": "upload", "local": "/home/me/proj/src/app.py", "remote": "/app/app.py", "dry_run": false },
    { "op": "skip_upload", "local": "/home/me/proj/src/util.py", "remote": "/app/util.py", "dry_run": false }
  ]
}
```

Operations you may see: `upload`, `download`, `skip_upload`, `skip_download`,
`ensure_dir`, `delete_remote_file`, `delete_remote_dir`, `delete_local_file`,
`delete_local_dir`, `skip_delete_*` (with a `note`), `remove_stale_staging`,
`conflict`, `warning`.

`op` values are a stable contract. New fields may be added; existing ops will
not be renamed.

---

## One-off syncs

When you do not want a config file:

```bash
rupico -p $P sync-to-device ./src /app --delete -v
rupico -p $P sync-from-device /app ./backup
```

Both take **positional** paths with the source first:
`sync-to-device <LOCAL> <REMOTE>`, `sync-from-device <REMOTE> <LOCAL>`.

They accept `--delete`, `--dry-run`, `-v`, `--ignore` and `--json`, but not
`--force` — with no baseline there is nothing to force past.

---

## Syncing from the GUI

See [The GUI](The-GUI#the-sync-panel). Briefly: the **Sync** toolbar button
opens a panel where you pick a direction, choose a local folder with a native
dialog, type the device folder, **Preview**, then apply. Both folders are
remembered between launches. It has no conflict detection.
