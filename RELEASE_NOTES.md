# Prism Monitoring 0.2.0

First public release.

## Downloads

| Platform | File |
|---|---|
| Windows 10/11 x64 | `prism-monitoring-windows-x86_64.tar.gz` |
| Linux x64 (X11/Wayland) | `prism-monitoring-linux-x86_64.tar.gz` |

Each archive contains the executable, a `monitoring.toml` template, `LICENSE`,
`README.md`, the documentation and configuration examples. A macOS build is
planned.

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
2. Put `monitoring.toml` next to the executable, or create
   `config/monitoring.toml` and place the file there.
3. Configure the data source and start the application.

The utility is read-only towards the SCADA: it never writes tags, acknowledges
alarms or changes the Prism configuration. History starts at the first launch.

The binaries are not code-signed; Windows SmartScreen may show a warning on the
first start.

## Checksums

```text
205975548f6c01dbcc2779daafe842dc1e2f91f5017c5f159ad204fbb5f57f87 *prism-monitoring-linux-x86_64.tar.gz
b44208f75a057d0c550ddac0a64cebd84219d2cabe0910ba1276525df78b2516 *prism-monitoring-windows-x86_64.tar.gz
```
