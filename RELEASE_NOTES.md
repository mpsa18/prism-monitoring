# Prism Monitoring 0.2.0

First public release.

## Downloads

| Platform | File |
|---|---|
| Windows 10/11 x64 | `prism-monitoring-windows-x86_64.tar.gz` |
| Linux x64 (X11/Wayland, glibc 2.35+) | `prism-monitoring-linux-x86_64.tar.gz` |
| Linux arm64 (X11/Wayland, glibc 2.35+) | `prism-monitoring-linux-aarch64.tar.gz` |

Each archive contains the executable, `config/monitoring.toml`, `LICENSE`,
`README.md`, the documentation and configuration examples. The runnable tour
and the instance skeleton each carry a copy of the binary next to their own
`config/`. Linux binaries are built on Ubuntu 22.04 and require glibc 2.35+.
A macOS build is planned.

## Highlights

- Native trends, tag relationships (X-Y, regression) and spectrum (FFT) pages.
- Prism Control API source with auto-discovery of running instances, explicit
  config paths and `instance_name` selection.
- OPC UA, MQTT and built-in demo sources; local alarm threshold rules.
- Built-in SQLite historian with downsampling, retention and per-tag recording.
- Alarm journal with active state, filters, details and a local **Clear log**
  action that does not modify the SCADA journal.
- Preset dashboards with 1-3 columns, per-line colors, normalization, alarm
  markers and per-tag left/right Y-axis assignment.
- Theme editor, Russian and English UI, background recorder mode and
  configurable window size with fullscreen support.
- English tour configuration compatible with the Prism tour project.

## Getting started

1. Extract the archive to a writable folder.
2. Edit the bundled `config/monitoring.toml` next to the executable.
3. Configure the data source and start the application.

The utility is read-only towards the SCADA: it never writes tags, acknowledges
alarms or changes the Prism configuration. History starts at the first launch.

The binaries are not code-signed; Windows SmartScreen may show a warning on the
first start.

## Checksums

```text
367d588b81a043f74f82718eac41ca63d6fa403c3e7d99a90978919e96aea3de *prism-monitoring-windows-x86_64.tar.gz
688ccf40f4b5e0b5bb0ea412dbc69713a558cacf6f668232c9f9cc175860e101 *prism-monitoring-linux-x86_64.tar.gz
b496f0c61c3a2dbbeda5e217d2798bebd24a575af5522b6933371c4a6112f6ec *prism-monitoring-linux-aarch64.tar.gz
```
