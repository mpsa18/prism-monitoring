# Prism Monitoring

A cross-platform companion utility for SCADA: tag trends, tag relationship
charts and an alarm journal in one native application. One binary, no browser,
no server-side install and no lock-in to a particular SCADA.

**[Download the latest release](https://github.com/mpsa18/prism-monitoring/releases/latest)**

![Prism Monitoring presets dashboard](docs/screenshot-en.png)

## Features

- **Time trends.** Several tags on one chart, live ranges from 5 minutes to
  6 hours; history for a day, a month or a year; pause; normalization of
  different units to 0-100 %; two Y axes with per-tag **L/R** assignment; alarm
  markers on the time axis.
- **Tag relationships.** Joint distribution of two values (X-Y), a regression
  line, Pearson correlation, slope and the mean Y/X ratio.
- **Spectrum (FFT).** Amplitude spectrum of several tags from history with
  frequency and amplitude peaks.
- **Alarms.** Active alarms and the transition journal with search, filters,
  details and a local **Clear log** action that leaves the SCADA journal
  untouched.
- **Built-in historian.** SQLite under `data/`; history does not depend on the
  SCADA historian and starts at the utility's first launch.
- **Preset dashboards.** Named dashboards with a 1-3 column grid, per-chart
  tags, ranges, colors, normalization and alarm markers.
- **Background recorder.** `--hidden` starts without a window and keeps writing
  history; `--show` raises the same process; `--quit` stops it.
- **Russian and English UI** with runtime switching, a light/dark theme editor
  and configurable window size for small industrial panels.

The utility is **read-only** towards the SCADA: it never writes tags,
acknowledges alarms or changes the Prism configuration.

## Downloads

| Platform | Archive |
|---|---|
| Windows 10/11 x64 | `prism-monitoring-windows-x86_64.tar.gz` |
| Linux x64 (X11/Wayland, glibc 2.35+) | `prism-monitoring-linux-x86_64.tar.gz` |
| Linux arm64 (X11/Wayland, glibc 2.35+) | `prism-monitoring-linux-aarch64.tar.gz` |

The archives are attached to the [Releases](https://github.com/mpsa18/prism-monitoring/releases)
page. Each archive contains the executable, a `config/monitoring.toml` template,
`README.md`, `LICENSE`, the documentation and configuration examples. The
`examples/tour/` and `instances/base/` folders each contain a copy of the
binary next to their own `config/`. A macOS build is planned.

> GitHub also generates "Source code" archives for every public release.
> They contain this documentation repository, not the application source;
> the application source stays private. Use the binary archives above.

Verify a download with the `SHA256SUMS.txt` asset:

```bash
sha256sum -c SHA256SUMS.txt
```

## Getting started

1. Extract the archive to a writable folder.
2. The archive already contains `config/monitoring.toml` next to the
   executable; edit it for your source. For a custom layout, keep the config in
   `config/` or put it next to the binary.
3. Set the data source in `monitoring.toml` (Prism Control API, OPC UA, MQTT or
   the built-in demo) and adjust the tag list if needed.
4. Start `prism-monitoring.exe` (Windows) or `prism-monitoring` (Linux).

The application creates `data/` next to the configuration and starts recording
history on the first run. See the [deployment guide](docs/deployment.md) for the
instance layout, Prism integration and update procedure.

## Requirements

- Windows 10/11 x64, or Linux x64/arm64 with glibc 2.35+ and X11 or Wayland;
- an OpenGL-capable GPU driver;
- a writable `data/` directory next to the configuration;
- for Prism integration: the Control API enabled in the Prism instance and read
  access to its alarm journal.

## Documentation

- [Operator guide](docs/operator-guide.md) - pages, charts, presets, alarms
- [Deployment guide](docs/deployment.md) - layout, Prism integration, updates
- [Troubleshooting](docs/troubleshooting.md) - offline source, stale process
- [Changelog](CHANGELOG.md)

## License

Proprietary software. See [LICENSE](LICENSE). The source code is not
distributed. The binaries are not code-signed; Windows SmartScreen may show a
warning on the first start.
