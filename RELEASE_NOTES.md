# Prism Monitoring 0.2.0

First public release.

## Downloads

| Platform | File |
|---|---|
| Windows 10/11 x64 | `prism-monitoring-windows-x86_64.tar.gz` |
| Linux x64 (X11/Wayland, glibc 2.35+) | `prism-monitoring-linux-x86_64.tar.gz` |
| Linux arm64 (X11/Wayland, glibc 2.35+) | `prism-monitoring-linux-aarch64.tar.gz` |

Each archive contains the executable, a `monitoring.toml` template, `LICENSE`,
`README.md`, the documentation and configuration examples. Linux binaries are
built on Ubuntu 22.04 and require glibc 2.35+. A macOS build is planned.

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
3af59eafa56eedadaeecf864adc6b4f2353d8a53e0360f7d2eca537b3f281828 *prism-monitoring-windows-x86_64.tar.gz
fb207b92e71f332fd32746f9476c83609c5e60a94a1934db17225845531f186f *prism-monitoring-linux-x86_64.tar.gz
41ab8e43a3fcc92b7bbbe48b3577a8f883164d476c344540a1ab6b9c6bba2e63 *prism-monitoring-linux-aarch64.tar.gz
```
