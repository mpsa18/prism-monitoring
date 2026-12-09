# Deployment guide

This guide covers installing Prism Monitoring on a workstation, integrating it
with Prism and packaging it for a customer. Everyday use is described in the
[operator guide](operator-guide.md).

## Requirements

- Windows 10/11 x64, Linux x64 or aarch64 (glibc 2.35+, X11 or Wayland)
  or macOS;
- a GPU/OpenGL driver capable of hardware-accelerated egui rendering;
- a writable `data/` directory next to the configuration;
- for Prism integration: the Control API enabled in the Prism instance and
  read access to its alarm journal (`data/alarms.csv`).

The application is a single native binary. No runtime, browser or server-side
installation is required. On Linux the X11/Wayland and OpenGL libraries are
loaded at runtime; a desktop installation normally provides them.

## Instance layout

Use the same layout as Prism:

```
plant/
  prism-monitoring.exe          application (Windows; .exe optional elsewhere)
  config/
    monitoring.toml             instance configuration
    presets.toml                shipped dashboards (optional)
  data/                         created at runtime
    history.db                  local SQLite history
    presets.toml                user dashboards (after the first save)
    theme.toml                  user palette (after the first save)
```

Start `instances/base` as a template: copy it to the target directory, put the
binary next to `config/` and adjust `monitoring.toml`. A launch without
arguments reads the config next to the binary.

The config lookup order is:

1. `--config <path>` (`-c`);
2. `PRISM_MONITORING_CONFIG`;
3. `monitoring.toml`, then `config/monitoring.toml` in the working directory;
4. `monitoring.toml`, then `config/monitoring.toml` next to the executable;
5. auto-detected running Prism;
6. the built-in demo.

Relative paths in TOML are resolved against the instance root (the config
directory, or its parent for `config/monitoring.toml`).

## Prism integration

### 1. Enable the Control API

In the Prism instance `config/00_core/00_app.toml`:

```toml
[debug]
enabled = true
listen  = "127.0.0.1:7200"
token   = ""            # empty is acceptable on loopback
```

The alarm journal path is read from `[alarms].history_path`; no separate
configuration is needed.

### 2. Point the monitoring config at Prism

The explicit path is the most deterministic option:

```toml
[source]
kind    = "prism"
poll_ms = 1000

[source.prism]
config            = "../.."   # instance root, config/ or 00_app.toml
journal           = ""         # empty = [alarms].history_path
catalog_refresh_s = 30
timeout_ms        = 2000
```

If `config` is empty, the utility discovers a running Prism through its
presence file. With several instances, set `instance_name`:

```toml
[source.prism]
instance_name = "oil-fuel-stand"
```

The utility is read-only: it never writes tags, acknowledges alarms or changes
the Prism configuration.

### 3. Start the recorder with Prism

Start the application hidden from the Prism init script and raise it from the
SCADA frontend. A minimal Rhai lifecycle script:

```rhai
fn on_init() {
    // Background recorder: no window, history is written continuously.
    spawn_managed("user/prism-monitoring/prism-monitoring.exe", ["--hidden"]);
}
```

The SCADA "Graphs" button runs the same binary with `--show`:

```python
QProcess.startDetached(exe, ['--show'], working_dir)
```

Behavior:

- `--hidden` starts the recorder without a window and without stealing focus;
- `--show` signals the existing process (or starts it visible when it is not
  running) and brings the window to the foreground;
- closing the window hides the recorder and keeps recording;
- **Exit** in the header or `--quit` stops the process;
- a second `--hidden` launch is ignored when the instance is already running;
- on Windows, Prism's job object terminates the recorder when Prism itself is
  killed; a graceful Prism shutdown stops all managed applications.

The monitoring instance is keyed by its executable directory, so several
recorders (one per Prism instance) can coexist.

## Window size and fullscreen

The initial and minimum window sizes come from `[app]`:

```toml
[app]
width      = 1280
height     = 800
min_width  = 560
min_height = 400
fullscreen = false
```

- Defaults target a 1366×768 laptop.
- For a 600×480 industrial panel use `width = 600`, `height = 480`,
  `min_width = 480`, `min_height = 360` and preferably 100 % display scaling.
- `fullscreen = true` starts borderless. **F12** toggles fullscreen at runtime;
  in fullscreen the header has a **Windowed mode** button next to **Exit**.
- On narrow windows the tag panel shrinks, the page tabs collapse into a page
  picker, and preset grids fall back to one column.

## Data, backup and retention

Everything the operator produces is under `data/`:

| File | Contents |
|---|---|
| `history.db` | SQLite history: samples and the alarm journal |
| `presets.toml` | user dashboards, created on the first preset save |
| `theme.toml` | user palette, created on the first theme save |

- `history.db` uses WAL mode; copy the database with the application stopped,
  or include `history.db-wal` and `history.db-shm` in the backup.
- `history.retention_days` prunes both samples and alarm rows; `0` keeps them
  forever.
- **Clear log** on the Alarms page removes only the local alarm rows and records
  a cutoff so a journal tail re-read does not bring them back.
- To move to another PC, copy `config/` and `data/` together.

## Updating

1. Stop Prism (and therefore the managed recorder).
2. Make sure no `prism-monitoring` process remains (closing its window only
   hides it; an old process keeps the old executable image).
3. Replace the binary and, if necessary, update `monitoring.toml`.
4. Start Prism again. `--version` and `--check-config` verify the binary and the
   configuration without opening a window.

If Prism itself is not restarted, a stale hidden process can keep running the
previous build. `taskkill /F /IM prism-monitoring.exe` removes it on Windows
before starting Prism.

## Security

- Keep the Control API on loopback (`127.0.0.1`) and set a token if it is
  reachable over the network.
- The application never sends write commands; OPC UA is read-only and MQTT is
  subscribed without publishing.
- The local database contains process values and alarm text; protect the
  workstation and backups accordingly.
- The binary is not code-signed by default. Sign it in the customer's build
  pipeline if the site requires it.

## Logs and diagnostics

- The application logs to stderr using `env_logger`. Set `RUST_LOG=info` (or
  `debug`) when starting it from a terminal.
- `--check-config` validates the TOML and prints warnings without a window.
- `--probe` connects to the source once and prints the catalog size, values and
  active alarms; it is the first check for a connection problem.
- Prism logs the managed process start/stop in its own `logs/prism.log`.
- There is no log file in `data/`; for a support case, start the recorder from a
  console with `RUST_LOG=debug` and capture stderr.

## Customer package

A delivery only needs:

```
prism-monitoring(.exe)
config/monitoring.toml
config/presets.toml      # optional, shipped dashboards
data/                    # created automatically
```

The release archives add the README, `docs/` and `examples/` for reference.
Source code is not part of the customer package.
