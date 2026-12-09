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
2e011137157ee688246857aea396ff7c6ac69f563c85a8faa81c2a9ea1ce88a0 *prism-monitoring-linux-x86_64.tar.gz
224fc98adcbddf1f7d6e2f234ba2d9ba117a660b8028bfee37d2af99025d0d53 *prism-monitoring-windows-x86_64.tar.gz
```
