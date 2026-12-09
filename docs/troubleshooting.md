# Troubleshooting

Start with the built-in checks; they never open a window:

```bash
prism-monitoring --check-config --config config/monitoring.toml
prism-monitoring --probe --config config/monitoring.toml
prism-monitoring --version
```

`--check-config` prints the resolved source, history path, tag count and
warnings. `--probe` connects once and prints the catalog, values and alarm
counts.

## Prism still shows an old version after an update

**Cause:** the recorder is hidden, and an older process may still be running the
previous executable image. Closing its window only hides it.

**Fix:** stop Prism, then remove any remaining process:

```bat
taskkill /F /IM prism-monitoring.exe
```

Start Prism again. Verify the file and the connection:

```bat
certutil -hashfile prism-monitoring.exe SHA256
prism-monitoring.exe --version
```

If Prism starts a copy from another directory, check the process location in
Task Manager (`prism-monitoring.exe` → **Open file location**) and update that
copy as well.

## `PRISM: OFFLINE` / connection timed out

- `[debug].enabled` is `false` in the Prism instance config;
- the `listen` address or `token` differs from `monitoring.toml`;
- the endpoint is behind a firewall or a different loopback address;
- several Prism instances are running and the wrong one was chosen.

Check the endpoint in the status bar and run `--probe`. A token can be read from
`config/00_core/00_app.toml`; explicit `endpoint`/`token` values in
`monitoring.toml` override the config.

## The instance picker appears

Without an explicit `config` path the utility discovers running Prism
instances. When several are found, the GUI asks which one to use and `--probe`
lists them. Set `instance_name` or `config` in `[source.prism]` to make the
choice permanent.

## Alarm journal is empty or starts “now”

- `[alarms].history_path` is empty or points to a missing file;
- the Prism user has no read access to `data/alarms.csv`;
- the journal was rotated or cleared;
- the instance is an older Prism build without a presence file, so the journal
  path could not be derived automatically.

Set `journal` explicitly in `[source.prism]`. Without a journal, only active
alarms from the Control API are available and the history starts at the current
moment.

## Trends are empty

- the tag was not polled yet (wait one poll interval);
- the tag has `record = false` or history is disabled (`history.enabled`);
- the selected range contains no stored samples (the historian starts at the
  first launch, it does not import SCADA history);
- the source is offline: check the status bar and `--probe`;
- a manual zoom moved the view outside the data: press **Reset zoom**.

## `history.db` is locked / cannot write

Another process (a second recorder or a backup tool) holds the database. One
instance per executable directory is enforced, but two different deployments
can point at the same `history.db`. Use one file per instance, stop the other
process, or restore from a backup. Check that `data/` is writable.

## The application does not start

- read the error dialog/message: config errors include the file and line;
- run `--check-config` in a terminal;
- run with `RUST_LOG=debug` to see the source and window initialization;
- on Linux, install the X11/Wayland/OpenGL development libraries listed in the
  CI workflow when building from source.

## The window is too large for a 600×480 panel

Set the window size and lower the minimum:

```toml
[app]
width      = 600
height     = 480
min_width  = 480
min_height = 360
fullscreen = true
```

Use 100 % display scaling. At high DPI the same physical screen provides fewer
logical pixels, and the layout has a practical minimum below which labels and
tables are clipped.

## Fullscreen leaves a dark title bar / F12 does nothing

- A very old build may keep the system title bar theme; update and restart the
  entire Prism (not only the monitoring window).
- F12 is handled by the application window; click the window first if another
  application has focus.
- In the AF-SCADA frontend, F12 toggles its own fullscreen; the monitoring
  window has its own shortcut.

## `--show` does nothing

- the process is not running: launch the binary without arguments once;
- another instance exists in a different directory, so the signal went to a
  different named object;
- the window is on another virtual desktop or behind the SCADA; use the
  taskbar/Alt+Tab. `--show` also restores from minimized.

## High disk usage

The local historian keeps one point per `history.sample_ms` per recorded tag.
At 1 s and hundreds of tags this can be several GB per year. Increase
`sample_ms`, reduce `retention_days`, or exclude noisy tags with `record =
false`. `data/history.db` can be deleted when the application is stopped, but
that also removes the local alarm journal.

## Cleared alarms come back

**Clear log** deletes the local rows and stores a cutoff timestamp; a journal
tail re-read after a restart does not re-import older transitions. If old alarms
appear again:

- the events have a timestamp newer than the clear operation (the SCADA
  re-emitted them);
- a different database file is in use (check the history path in
  `--check-config`);
- the SCADA journal was replaced by another file with new content.

The Prism alarm journal itself is never modified by the clear action.

## Tag labels are not translated

The English UI uses `name_en`/`group_en`/`description_en` when present and falls
back to `name`/`group`/`description`. If a label stays Russian in English mode,
add the `*_en` fields or set `language = "ru"` if that is intended.

## A console window flashes on Windows

The binary hides a console created for a double-click launch, but keeps a
console shared with a terminal visible. When started by Prism, no console is
shown. If a window still appears, check that the deployed build is current.
